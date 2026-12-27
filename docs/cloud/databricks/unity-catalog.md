# Unity Catalog and Data Governance Interview Questions and Answers

_Last updated: December 16, 2026_

This file has 150 interview questions and answers about Unity Catalog in Databricks: 50 easy, 50 moderate and 50 advanced. The answers target the managed Databricks Unity Catalog as it stands in late 2026, and they note where features are in beta, preview or recently generally available, or where the open-source project differs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Unity Catalog in Databricks?](#1-what-is-unity-catalog-in-databricks)
- [2: What is a metastore in Unity Catalog?](#2-what-is-a-metastore-in-unity-catalog)
- [3: How many metastores can an account have, and why does the region matter?](#3-how-many-metastores-can-an-account-have-and-why-does-the-region-matter)
- [4: What are the levels of the Unity Catalog object hierarchy?](#4-what-are-the-levels-of-the-unity-catalog-object-hierarchy)
- [5: What is the three-level namespace?](#5-what-is-the-three-level-namespace)
- [6: What is a catalog in Unity Catalog?](#6-what-is-a-catalog-in-unity-catalog)
- [7: What is a schema in Unity Catalog?](#7-what-is-a-schema-in-unity-catalog)
- [8: What is the difference between a managed table and an external table?](#8-what-is-the-difference-between-a-managed-table-and-an-external-table)
- [9: What is a view in Unity Catalog?](#9-what-is-a-view-in-unity-catalog)
- [10: What is a volume?](#10-what-is-a-volume)
- [11: What is the difference between a managed volume and an external volume?](#11-what-is-the-difference-between-a-managed-volume-and-an-external-volume)
- [12: How do you create a catalog and a schema with SQL?](#12-how-do-you-create-a-catalog-and-a-schema-with-sql)
- [13: What is a storage credential?](#13-what-is-a-storage-credential)
- [14: What is an external location?](#14-what-is-an-external-location)
- [15: What is the hive_metastore catalog?](#15-what-is-the-hive_metastore-catalog)
- [16: What is the difference between a metastore admin and a workspace admin?](#16-what-is-the-difference-between-a-metastore-admin-and-a-workspace-admin)
- [17: What is a privilege in Unity Catalog?](#17-what-is-a-privilege-in-unity-catalog)
- [18: How does GRANT work in Unity Catalog?](#18-how-does-grant-work-in-unity-catalog)
- [19: Why do you need USE CATALOG and USE SCHEMA to read a table?](#19-why-do-you-need-use-catalog-and-use-schema-to-read-a-table)
- [20: What is an account group, and how is it different from a workspace group?](#20-what-is-an-account-group-and-how-is-it-different-from-a-workspace-group)
- [21: What is a service principal?](#21-what-is-a-service-principal)
- [22: What is the owner of a securable object?](#22-what-is-the-owner-of-a-securable-object)
- [23: What is privilege inheritance?](#23-what-is-privilege-inheritance)
- [24: How do you check which privileges a principal or object has?](#24-how-do-you-check-which-privileges-a-principal-or-object-has)
- [25: What is a registered model in Unity Catalog?](#25-what-is-a-registered-model-in-unity-catalog)
- [26: What is a user-defined function in Unity Catalog?](#26-what-is-a-user-defined-function-in-unity-catalog)
- [27: How do you add comments to tables and columns?](#27-how-do-you-add-comments-to-tables-and-columns)
- [28: What is Delta Sharing?](#28-what-is-delta-sharing)
- [29: What is Lakehouse Federation?](#29-what-is-lakehouse-federation)
- [30: What is a foreign catalog?](#30-what-is-a-foreign-catalog)
- [31: What is a connection in Unity Catalog?](#31-what-is-a-connection-in-unity-catalog)
- [32: What is a system table?](#32-what-is-a-system-table)
- [33: What are audit logs in Unity Catalog?](#33-what-are-audit-logs-in-unity-catalog)
- [34: What is data lineage?](#34-what-is-data-lineage)
- [35: What is a share and what is a recipient?](#35-what-is-a-share-and-what-is-a-recipient)
- [36: What are governed tags?](#36-what-are-governed-tags)
- [37: What is a row filter?](#37-what-is-a-row-filter)
- [38: What is a column mask?](#38-what-is-a-column-mask)
- [39: How do you tell whether a table is managed or external?](#39-how-do-you-tell-whether-a-table-is-managed-or-external)
- [40: What happens when you drop a managed table versus an external table?](#40-what-happens-when-you-drop-a-managed-table-versus-an-external-table)
- [41: What is a workspace binding?](#41-what-is-a-workspace-binding)
- [42: What is Databricks Clean Rooms?](#42-what-is-databricks-clean-rooms)
- [43: What is the information_schema in Unity Catalog?](#43-what-is-the-information_schema-in-unity-catalog)
- [44: How do you read and write files in a volume?](#44-how-do-you-read-and-write-files-in-a-volume)
- [45: What is the default catalog and schema for a session?](#45-what-is-the-default-catalog-and-schema-for-a-session)
- [46: Why should you use fully qualified table names?](#46-why-should-you-use-fully-qualified-table-names)
- [47: What does the MANAGE privilege do?](#47-what-does-the-manage-privilege-do)
- [48: What is the Unity Catalog REST API?](#48-what-is-the-unity-catalog-rest-api)
- [49: What is the Iceberg REST catalog endpoint?](#49-what-is-the-iceberg-rest-catalog-endpoint)
- [50: What is open-source Unity Catalog?](#50-what-is-open-source-unity-catalog)

### Moderate Questions (51-100)

- [51: How do you upgrade external tables from the Hive metastore to Unity Catalog?](#51-how-do-you-upgrade-external-tables-from-the-hive-metastore-to-unity-catalog)
- [52: How do you migrate managed Hive tables to Unity Catalog?](#52-how-do-you-migrate-managed-hive-tables-to-unity-catalog)
- [53: How do you plan a phased migration off hive_metastore?](#53-how-do-you-plan-a-phased-migration-off-hive_metastore)
- [54: How do you create a storage credential and external location on AWS?](#54-how-do-you-create-a-storage-credential-and-external-location-on-aws)
- [55: How do you set up storage access on Azure?](#55-how-do-you-set-up-storage-access-on-azure)
- [56: How do you restrict a catalog to one workspace?](#56-how-do-you-restrict-a-catalog-to-one-workspace)
- [57: Why grant privileges to groups instead of users?](#57-why-grant-privileges-to-groups-instead-of-users)
- [58: How does group sync work with SCIM or identity federation?](#58-how-does-group-sync-work-with-scim-or-identity-federation)
- [59: How do you create a row filter?](#59-how-do-you-create-a-row-filter)
- [60: How do you create a column mask?](#60-how-do-you-create-a-column-mask)
- [61: What are the limits of row filters and column masks?](#61-what-are-the-limits-of-row-filters-and-column-masks)
- [62: What is attribute-based access control (ABAC)?](#62-what-is-attribute-based-access-control-abac)
- [63: How do you create an ABAC policy?](#63-how-do-you-create-an-abac-policy)
- [64: How do data classification and ABAC work together?](#64-how-do-data-classification-and-abac-work-together)
- [65: How do you find who queried a table using the audit system table?](#65-how-do-you-find-who-queried-a-table-using-the-audit-system-table)
- [66: How do you query table lineage with system tables?](#66-how-do-you-query-table-lineage-with-system-tables)
- [67: What are the limits of lineage capture?](#67-what-are-the-limits-of-lineage-capture)
- [68: How do you create an external volume and read files from it in Node.js?](#68-how-do-you-create-an-external-volume-and-read-files-from-it-in-nodejs)
- [69: How do you upload a file to a volume from Node.js?](#69-how-do-you-upload-a-file-to-a-volume-from-nodejs)
- [70: How do you query a Unity Catalog table from Node.js?](#70-how-do-you-query-a-unity-catalog-table-from-nodejs)
- [71: How do you read a Unity Catalog table's metadata from Node.js?](#71-how-do-you-read-a-unity-catalog-tables-metadata-from-nodejs)
- [72: How do you create a Delta share and add a table to it?](#72-how-do-you-create-a-delta-share-and-add-a-table-to-it)
- [73: How does a recipient read an open Delta share?](#73-how-does-a-recipient-read-an-open-delta-share)
- [74: What is the difference between open sharing and Databricks-to-Databricks sharing?](#74-what-is-the-difference-between-open-sharing-and-databricks-to-databricks-sharing)
- [75: How do you create a foreign catalog for PostgreSQL?](#75-how-do-you-create-a-foreign-catalog-for-postgresql)
- [76: How do you create a SQL function in Unity Catalog and call it?](#76-how-do-you-create-a-sql-function-in-unity-catalog-and-call-it)
- [77: What are Python UDTFs in Unity Catalog?](#77-what-are-python-udtfs-in-unity-catalog)
- [78: How do you register a model in Unity Catalog and load it?](#78-how-do-you-register-a-model-in-unity-catalog-and-load-it)
- [79: How do you transfer ownership of a schema to a group?](#79-how-do-you-transfer-ownership-of-a-schema-to-a-group)
- [80: How do you find every grant on an object?](#80-how-do-you-find-every-grant-on-an-object)
- [81: How do you add tags to tables and columns with SQL?](#81-how-do-you-add-tags-to-tables-and-columns-with-sql)
- [82: What is the difference between a catalog-level grant and a schema-level grant?](#82-what-is-the-difference-between-a-catalog-level-grant-and-a-schema-level-grant)
- [83: How do you give read access to future tables in a schema?](#83-how-do-you-give-read-access-to-future-tables-in-a-schema)
- [84: How do you authenticate a service principal with OAuth from Node.js?](#84-how-do-you-authenticate-a-service-principal-with-oauth-from-nodejs)
- [85: What are compute access modes and how do they relate to Unity Catalog?](#85-what-are-compute-access-modes-and-how-do-they-relate-to-unity-catalog)
- [86: How do you set up a least-privilege model for a data team?](#86-how-do-you-set-up-a-least-privilege-model-for-a-data-team)
- [87: Who can create catalogs and external locations?](#87-who-can-create-catalogs-and-external-locations)
- [88: What are managed storage locations and how are they assigned?](#88-what-are-managed-storage-locations-and-how-are-they-assigned)
- [89: How do you use managed Iceberg tables?](#89-how-do-you-use-managed-iceberg-tables)
- [90: What is the difference between a clean room and Delta Sharing?](#90-what-is-the-difference-between-a-clean-room-and-delta-sharing)
- [91: How do you share a view or a filtered subset with a partner?](#91-how-do-you-share-a-view-or-a-filtered-subset-with-a-partner)
- [92: How do you control access to secrets used by connections?](#92-how-do-you-control-access-to-secrets-used-by-connections)
- [93: How do you diagnose a PERMISSION_DENIED error in Unity Catalog?](#93-how-do-you-diagnose-a-permission_denied-error-in-unity-catalog)
- [94: Why does a user see a table but get zero rows?](#94-why-does-a-user-see-a-table-but-get-zero-rows)
- [95: How do you handle PII with views instead of row filters and masks?](#95-how-do-you-handle-pii-with-views-instead-of-row-filters-and-masks)
- [96: What is the difference between is_member and is_account_group_member?](#96-what-is-the-difference-between-is_member-and-is_account_group_member)
- [97: How do you handle backups for Unity Catalog data?](#97-how-do-you-handle-backups-for-unity-catalog-data)
- [98: How do you monitor Unity Catalog usage and cost?](#98-how-do-you-monitor-unity-catalog-usage-and-cost)
- [99: How do you find which catalogs a workspace can see?](#99-how-do-you-find-which-catalogs-a-workspace-can-see)
- [100: How do you audit changes to permissions over time?](#100-how-do-you-audit-changes-to-permissions-over-time)

### Advanced Questions (101-150)

- [101: How is Unity Catalog's control plane separated from the data plane?](#101-how-is-unity-catalogs-control-plane-separated-from-the-data-plane)
- [102: How does credential vending work?](#102-how-does-credential-vending-work)
- [103: How does fine-grained access control get enforced on shared compute?](#103-how-does-fine-grained-access-control-get-enforced-on-shared-compute)
- [104: What are the trade-offs between row filters and dynamic views?](#104-what-are-the-trade-offs-between-row-filters-and-dynamic-views)
- [105: How do ABAC policies get evaluated at scale?](#105-how-do-abac-policies-get-evaluated-at-scale)
- [106: How do you design the catalog layout for a multi-team, multi-region organization?](#106-how-do-you-design-the-catalog-layout-for-a-multi-team-multi-region-organization)
- [107: How do you design dev, test and prod isolation?](#107-how-do-you-design-dev-test-and-prod-isolation)
- [108: How do you share data across regions or clouds?](#108-how-do-you-share-data-across-regions-or-clouds)
- [109: How do you avoid ownership problems that break governance?](#109-how-do-you-avoid-ownership-problems-that-break-governance)
- [110: What is the risk of a user owning important tables?](#110-what-is-the-risk-of-a-user-owning-important-tables)
- [111: How does Delta Sharing read data without copying it?](#111-how-does-delta-sharing-read-data-without-copying-it)
- [112: What does the Delta Sharing REST protocol look like on the wire?](#112-what-does-the-delta-sharing-rest-protocol-look-like-on-the-wire)
- [113: How do you secure and rotate open-sharing recipient tokens?](#113-how-do-you-secure-and-rotate-open-sharing-recipient-tokens)
- [114: How does Lakehouse Federation push queries down, and what are its limits?](#114-how-does-lakehouse-federation-push-queries-down-and-what-are-its-limits)
- [115: How is lineage captured, and what are its limits?](#115-how-is-lineage-captured-and-what-are-its-limits)
- [116: How do you build an audit pipeline for compliance evidence?](#116-how-do-you-build-an-audit-pipeline-for-compliance-evidence)
- [117: How do you handle GDPR erasure requests in Delta tables under Unity Catalog?](#117-how-do-you-handle-gdpr-erasure-requests-in-delta-tables-under-unity-catalog)
- [118: How does customer-managed keys relate to Unity Catalog?](#118-how-does-customer-managed-keys-relate-to-unity-catalog)
- [119: Does Unity Catalog support explicit deny?](#119-does-unity-catalog-support-explicit-deny)
- [120: How do you automate grants with the Permissions REST API?](#120-how-do-you-automate-grants-with-the-permissions-rest-api)
- [121: How does the Iceberg REST catalog handle authentication and credentials for external engines?](#121-how-does-the-iceberg-rest-catalog-handle-authentication-and-credentials-for-external-engines)
- [122: When should you choose managed Iceberg tables over Delta tables?](#122-when-should-you-choose-managed-iceberg-tables-over-delta-tables)
- [123: What are catalog-managed commits, and why do they matter?](#123-what-are-catalog-managed-commits-and-why-do-they-matter)
- [124: How do you run a phased migration without breaking consumers?](#124-how-do-you-run-a-phased-migration-without-breaking-consumers)
- [125: How do you treat lineage across external engines?](#125-how-do-you-treat-lineage-across-external-engines)
- [126: How do you choose between row filters and separate catalogs for data residency?](#126-how-do-you-choose-between-row-filters-and-separate-catalogs-for-data-residency)
- [127: How do you prevent credential leaks in connections and external locations?](#127-how-do-you-prevent-credential-leaks-in-connections-and-external-locations)
- [128: How do you test row filters and column masks before rollout?](#128-how-do-you-test-row-filters-and-column-masks-before-rollout)
- [129: How do you spot a privilege escalation risk?](#129-how-do-you-spot-a-privilege-escalation-risk)
- [130: What is the difference between workspace-local and account-level objects?](#130-what-is-the-difference-between-workspace-local-and-account-level-objects)
- [131: How does external location validation work, and why does it fail?](#131-how-does-external-location-validation-work-and-why-does-it-fail)
- [132: How do you design governed views for aggregated access?](#132-how-do-you-design-governed-views-for-aggregated-access)
- [133: What is a catalog commit, and how does it change concurrency?](#133-what-is-a-catalog-commit-and-how-does-it-change-concurrency)
- [134: How do multi-table transactions help governance workloads?](#134-how-do-multi-table-transactions-help-governance-workloads)
- [135: How do you scale tag-based governance across a large estate?](#135-how-do-you-scale-tag-based-governance-across-a-large-estate)
- [136: How do you run a permissions audit across thousands of tables?](#136-how-do-you-run-a-permissions-audit-across-thousands-of-tables)
- [137: How would you respond to an accidental DROP of a managed table?](#137-how-would-you-respond-to-an-accidental-drop-of-a-managed-table)
- [138: How does Unity Catalog support cross-cloud access?](#138-how-does-unity-catalog-support-cross-cloud-access)
- [139: Scenario: an external engine cannot see a Unity Catalog table. How do you debug it?](#139-scenario-an-external-engine-cannot-see-a-unity-catalog-table-how-do-you-debug-it)
- [140: Scenario: a partner needs read access to sales data, but the data has PII. How do you design it?](#140-scenario-a-partner-needs-read-access-to-sales-data-but-the-data-has-pii-how-do-you-design-it)
- [141: Scenario: a contractor must lose access today. What do you do?](#141-scenario-a-contractor-must-lose-access-today-what-do-you-do)
- [142: Scenario: you need to move external data to a new storage account. How do you do it?](#142-scenario-you-need-to-move-external-data-to-a-new-storage-account-how-do-you-do-it)
- [143: How do you enforce that every new table has a classification tag?](#143-how-do-you-enforce-that-every-new-table-has-a-classification-tag)
- [144: How does Unity Catalog govern volumes for unstructured data and AI files?](#144-how-does-unity-catalog-govern-volumes-for-unstructured-data-and-ai-files)
- [145: How do clean rooms protect data and enforce output rules?](#145-how-do-clean-rooms-protect-data-and-enforce-output-rules)
- [146: How quickly do audit and lineage records appear in system tables?](#146-how-quickly-do-audit-and-lineage-records-appear-in-system-tables)
- [147: How does Unity Catalog compare with AWS Glue Data Catalog or Apache Polaris?](#147-how-does-unity-catalog-compare-with-aws-glue-data-catalog-or-apache-polaris)
- [148: How does open-source Unity Catalog differ from the managed Databricks version?](#148-how-does-open-source-unity-catalog-differ-from-the-managed-databricks-version)
- [149: How do you design a governance model for an open lakehouse with many engines?](#149-how-do-you-design-a-governance-model-for-an-open-lakehouse-with-many-engines)
- [150: What would you check first when governance rules are not being enforced?](#150-what-would-you-check-first-when-governance-rules-are-not-being-enforced)

---

# Easy Questions (1-50)

## 1: What is Unity Catalog in Databricks?

Unity Catalog is the governance layer for the Databricks Lakehouse. It gives you one place to define data objects (catalogs, schemas, tables, views, volumes, functions and models), control who can use them, track where data comes from, and audit access. It works across workspaces in the same metastore and across the SQL, Python, Scala and R workloads that run on Databricks.

## 2: What is a metastore in Unity Catalog?

A metastore is the top-level container in Unity Catalog. It holds the metadata for all catalogs, schemas and objects, the storage credentials and external locations, and the access policies. A metastore is tied to a single cloud region, and you attach it to one or more workspaces in that region.

## 3: How many metastores can an account have, and why does the region matter?

An account can have multiple metastores, but Databricks recommends one metastore per region. Data and compute are generally kept in the same region for latency and cost reasons, so a metastore in one region cannot be attached to a workspace in another. If you need to share data across regions, use Delta Sharing instead of trying to share a metastore.

## 4: What are the levels of the Unity Catalog object hierarchy?

From top to bottom: metastore, catalog, schema (also called a database), and then the securable objects inside a schema. Those objects are tables (managed or external), views, volumes, user-defined functions, and registered models. Privileges can be granted at each level, and lower levels inherit them from the levels above.

## 5: What is the three-level namespace?

Every table, view, function or model is addressed as `catalog.schema.name`. For example, `main.sales.orders` is the `orders` table in the `sales` schema of the `main` catalog. Before Unity Catalog, Databricks used only two levels (`schema.table`) inside the single `hive_metastore` catalog, so the third level is what lets one metastore hold many isolated catalogs.

## 6: What is a catalog in Unity Catalog?

A catalog is the top-level container for data inside a metastore, and usually the unit of isolation between teams, environments or business domains. Common patterns are one catalog per environment (`dev`, `test`, `prod`) or one per domain (`finance`, `marketing`). A catalog can have its own default managed storage location.

## 7: What is a schema in Unity Catalog?

A schema sits inside a catalog and groups related tables, views, volumes, functions and models. It is the same idea as a database in other systems. Schemas are a common level for granting access, for example `GRANT USE SCHEMA` and `SELECT` on a schema for an analyst group.

## 8: What is the difference between a managed table and an external table?

A managed table stores its data in a storage location that Unity Catalog controls, either the metastore, catalog or schema managed location. Dropping the table removes its data. An external table points to data at a path you own in cloud storage, registered through an external location. Dropping an external table removes only the metadata, and the files stay in place.

## 9: What is a view in Unity Catalog?

A view is a saved query registered in a schema. It does not store data, so it reads from the underlying tables each time it is queried. Views are often used to expose a subset of columns or rows, or aggregated results, to people who should not see the base table. Permissions on a view are separate from permissions on its underlying tables, which is why views are a common way to hide sensitive columns.

## 10: What is a volume?

A volume is a Unity Catalog object for non-tabular files such as CSV, JSON, images, PDFs or model artifacts. You reference files through a path like `/Volumes/main/raw/landing/orders.csv`. Volumes get the same privileges model as tables (`READ VOLUME` and `WRITE VOLUME`), so file access is governed the same way as table access.

## 11: What is the difference between a managed volume and an external volume?

A managed volume stores files in storage that Unity Catalog manages for the schema. An external volume points to an existing directory in cloud storage that is registered through an external location. Use an external volume when files already live in a bucket or container that other systems write to. Use a managed volume when you want Databricks to handle the storage location.

## 12: How do you create a catalog and a schema with SQL?

Run `CREATE CATALOG IF NOT EXISTS sales_dev;` and then `CREATE SCHEMA IF NOT EXISTS sales_dev.orders;`. You need the `CREATE CATALOG` privilege on the metastore for the first statement and the `CREATE SCHEMA` privilege on the catalog for the second. Add `MANAGED LOCATION 's3://...'` (or the equivalent path for your cloud) if the catalog or schema should use a specific managed storage path.

## 13: What is a storage credential?

A storage credential is a Unity Catalog object that holds the cloud identity Databricks uses to reach cloud storage. On AWS it wraps an IAM role, on Azure it wraps an access connector with a managed identity, and on Google Cloud it wraps a service account. Users never see the underlying role or identity. They only need privileges on the external location that uses the credential.

## 14: What is an external location?

An external location pairs a cloud storage path (for example an S3 bucket prefix or an ADLS container path) with a storage credential. Unity Catalog checks the external location before it lets you create external tables or volumes at that path. Admins control who can create external locations and who can use them, so data landing zones can be locked down without giving each user the cloud role.

## 15: What is the hive_metastore catalog?

`hive_metastore` is the legacy Hive metastore that exists in every Databricks workspace. It is workspace-scoped, not governed by Unity Catalog, and its permissions use the older table access control model. New work should use Unity Catalog catalogs. You can still reach `hive_metastore` tables from a workspace, and migrating them is covered later in this file.

## 16: What is the difference between a metastore admin and a workspace admin?

A metastore admin manages the Unity Catalog metastore: creating catalogs, storage credentials and external locations, and granting top-level privileges. A workspace admin manages workspace settings, compute, users and workspace-level features. The two roles overlap but are separate, and an account admin is a third role that manages the account, users and metastore assignment.

## 17: What is a privilege in Unity Catalog?

A privilege is a permission to do something on a securable object. Examples are `USE CATALOG` (to see inside a catalog), `USE SCHEMA`, `SELECT` (read a table or view), `MODIFY` (write to a table), `CREATE TABLE`, `READ VOLUME`, `WRITE VOLUME`, and `EXECUTE` (run a function or call a model). Privileges are additive. There is no explicit deny in Unity Catalog.

## 18: How does GRANT work in Unity Catalog?

`GRANT` gives a principal (a user, group or service principal) one or more privileges on an object. For example, `GRANT SELECT ON TABLE main.sales.orders TO analysts;`. `REVOKE` removes them. Principals are identified by name, so granting to an account group is the normal pattern rather than granting to individual users.

## 19: Why do you need USE CATALOG and USE SCHEMA to read a table?

To query `main.sales.orders`, a user needs `USE CATALOG` on `main`, `USE SCHEMA` on `main.sales`, and `SELECT` on the table. Without the `USE` privileges the user cannot resolve the names, even with `SELECT`. The `USE` privileges are cheap to grant and are often given to a group at the catalog level, while `SELECT` is given per table or per schema.

## 20: What is an account group, and how is it different from a workspace group?

An account group is defined at the Databricks account level and can be used across all workspaces attached to the same metastore. A workspace group is local to one workspace. Unity Catalog grants should use account groups, because workspace groups can only be used in legacy workspace-level access control and are not shared across workspaces. Groups are usually synced from the identity provider with SCIM or identity federation.

## 21: What is a service principal?

A service principal is a non-human identity for automated workloads, such as jobs, CI pipelines or external applications. It has its own application ID and can authenticate with OAuth machine-to-machine credentials. You grant privileges to a service principal the same way you grant them to a group, and you should prefer it over a personal access token tied to a user who might leave the company.

## 22: What is the owner of a securable object?

The owner is the principal that controls the object. The owner can grant privileges on it, change its properties and drop it. Creating an object makes the creator its owner by default. Changing an owner to a group rather than a person is a common practice, so that access does not depend on one employee's account.

## 23: What is privilege inheritance?

Privileges granted on a catalog or schema apply to the objects below it. For example, `SELECT` granted on schema `main.sales` lets the grantee read every current and future table in that schema. Inheritance means you can manage access at a coarse level and avoid granting the same privilege table by table. It is additive, so a lower-level object cannot remove a privilege granted above it.

## 24: How do you check which privileges a principal or object has?

Use `SHOW GRANTS ON TABLE main.sales.orders` to see who has access to one object, and `SHOW GRANTS TO analysts` to see what one principal has been given. The `information_schema` views in each catalog (for example `information_schema.table_privileges`) and the Permissions REST API return the same information in a form you can query or script.

## 25: What is a registered model in Unity Catalog?

A registered model is an MLflow model stored as a Unity Catalog object with a three-level name, for example `main.ml.churn_model`. Its versions and aliases inherit Unity Catalog governance, so you grant `EXECUTE` to let people or services load or serve a version. Registering models in Unity Catalog lets the same access rules cover data and models. Model serving and MLflow details are covered by other sections of this repo.

## 26: What is a user-defined function in Unity Catalog?

A function registered in a schema, such as `main.utils.normalize_email`, that you can call from SQL or Python in any workspace attached to the metastore. Unity Catalog supports SQL functions and Python functions, and the privilege to run one is `EXECUTE`. Functions are also used to implement row filters and column masks.

## 27: How do you add comments to tables and columns?

Use `COMMENT ON TABLE main.sales.orders IS 'One row per order';` and `ALTER TABLE main.sales.orders ALTER COLUMN amount COMMENT 'Order total in USD';`. Comments show up in Catalog Explorer and the information schema, which makes them the cheapest way to document data for other teams.

## 28: What is Delta Sharing?

Delta Sharing is an open protocol for sharing live data with other organizations, without copying it. The data provider creates a share, adds tables to it and grants it to a recipient. The recipient reads the data with a Delta Sharing client. Unity Catalog provides the provider side, and open-source clients exist for Python, Spark and other tools.

## 29: What is Lakehouse Federation?

Lakehouse Federation lets you query data in external systems, such as PostgreSQL, MySQL, SQL Server, Snowflake or BigQuery, through Unity Catalog without moving the data first. You create a connection to the external system and a foreign catalog on top of it. The external tables then appear in the three-level namespace and can be governed with the same privileges.

## 30: What is a foreign catalog?

A foreign catalog is a Unity Catalog catalog that mirrors the schemas and tables of an external database through a connection. Queries against it are sent to the source system, and Databricks applies the filters and projections it can push down. You create one with `CREATE FOREIGN CATALOG`.

## 31: What is a connection in Unity Catalog?

A connection stores the host, port and credentials needed to reach an external data source. You create it with `CREATE CONNECTION`, and the password or token is best stored as a secret rather than as plain text. A foreign catalog then references the connection. Users need the `USE CONNECTION` privilege to create foreign catalogs with it.

## 32: What is a system table?

A system table is a read-only table in the `system` catalog that Databricks populates with metadata about your account. Common ones are `system.access.audit` for audit events, `system.access.table_lineage` and `system.access.column_lineage` for lineage, and `system.billing.usage` for cost data. You query them with normal SQL and can join them with your own tables.

## 33: What are audit logs in Unity Catalog?

Audit logs record who did what on a Databricks resource, for example reading a table, granting a privilege or creating a catalog. They are available in the `system.access.audit` system table, and can also be delivered as log files to cloud storage. Audit data is what you use to answer questions such as who queried a sensitive table last week.

## 34: What is data lineage?

Lineage shows how data moves between tables, views, notebooks, jobs and dashboards. Unity Catalog captures table-level and column-level lineage automatically for supported workloads and exposes it in Catalog Explorer and in the lineage system tables. It helps with impact analysis, for example finding every downstream table that breaks when a source column changes.

## 35: What is a share and what is a recipient?

A share is a named set of tables, views and volumes that a provider makes available to others through Delta Sharing. A recipient is the consumer that receives the share. You create a share with `CREATE SHARE`, add objects with `ALTER SHARE ... ADD TABLE`, and grant it to a recipient with `GRANT SELECT ON SHARE`.

## 36: What are governed tags?

Governed tags are key-value tags defined at the account level and applied to securable objects such as catalogs, schemas, tables, columns and volumes. Because they are governed, only permitted users can create or apply specific keys and values. They are the input to attribute-based access control, so one tag such as `pii = email` can drive many policies at once.

## 37: What is a row filter?

A row filter is a SQL function attached to a table that decides which rows a querying user can see. The function returns a boolean for each row, and rows that return false are hidden. Row filters are how you give one group access to only its region's rows without creating a separate table. They are set with `ALTER TABLE ... SET ROW FILTER`.

## 38: What is a column mask?

A column mask is a function attached to one column that returns a transformed value, such as the real value for authorized users and a redacted value for everyone else. It is set with `ALTER TABLE ... ALTER COLUMN ... SET MASK`. Masks run at query time, so the stored data does not change.

## 39: How do you tell whether a table is managed or external?

Run `DESCRIBE TABLE EXTENDED main.sales.orders` and check the `Type` row, which shows `MANAGED` or `EXTERNAL`. The `Location` row shows where the data is stored. You can also check the table type in Catalog Explorer or in the `information_schema.tables` view.

## 40: What happens when you drop a managed table versus an external table?

Dropping a managed table removes its metadata and deletes its data files after the retention window, so the data is gone unless you recover it within that window. Dropping an external table removes only the metadata, and the files remain in the external location. Know which type you have before you run a drop in production.

## 41: What is a workspace binding?

A workspace binding limits a catalog or external location to specific workspaces, even though the metastore is shared. For example, a `prod` catalog can be bound only to the production workspace, so a developer working in the dev workspace cannot reach it. Bindings are an isolation control and do not replace privileges.

## 42: What is Databricks Clean Rooms?

Clean Rooms lets two or more parties run approved analysis on their combined data without exposing the raw data to each other. Each party keeps its data in its own environment and grants access to a clean room, where only approved notebooks or queries can run and only approved outputs leave. It is useful for joint marketing measurement and partner analytics.

## 43: What is the information_schema in Unity Catalog?

Each catalog has an `information_schema` schema with views such as `tables`, `columns`, `schemata` and `table_privileges`. You query it with normal SQL to list objects or grants. It only shows objects the caller can access, which makes it a safe way to build discovery tools.

## 44: How do you read and write files in a volume?

Use the path form `/Volumes/<catalog>/<schema>/<volume>/<path>`. In Spark or Python you read with `spark.read` or the standard file APIs, and in SQL you can use `LIST '/Volumes/...'`. From outside Databricks, the Files REST API uses the same path. The caller needs `READ VOLUME` or `WRITE VOLUME` on the volume.

## 45: What is the default catalog and schema for a session?

A session has a current catalog and current schema, which you set with `USE CATALOG` and `USE SCHEMA`. A workspace can have a default catalog that new sessions start in. Relying on the default can cause queries to land in the wrong catalog, so it is better to use fully qualified names in production code.

## 46: Why should you use fully qualified table names?

A fully qualified name such as `prod.sales.orders` removes any dependency on the session's current catalog and schema. It makes the query portable between environments, easier to review, and safer when the same notebook runs in multiple catalogs. A common pattern is to pass the catalog name in as a job parameter.

## 47: What does the MANAGE privilege do?

`MANAGE` lets a principal perform most owner-level operations on an object without owning it, such as changing its comment or granting privileges on it. It is useful for delegating administration of a schema to a team lead without transferring ownership. Ownership still carries extra power, such as dropping the object and changing its owner.

## 48: What is the Unity Catalog REST API?

The Unity Catalog REST API is the HTTP interface for managing metastores, catalogs, schemas, tables, volumes, functions, grants and more. Resource endpoints live under `/api/2.1/unity-catalog/`, for example `/api/2.1/unity-catalog/tables`. Callers authenticate with a bearer token. The same API is what the Terraform provider and the Databricks SDKs use.

## 49: What is the Iceberg REST catalog endpoint?

Unity Catalog exposes an Apache Iceberg REST catalog so engines such as Spark, Trino, Flink and PyIceberg can discover and read Unity Catalog tables without a Databricks runtime. The client points its catalog URI at the Databricks workspace endpoint for Iceberg REST and authenticates with an access token or OAuth. Write support depends on the table type and the current release status, so check the docs for your setup.

## 50: What is open-source Unity Catalog?

Databricks open-sourced Unity Catalog under the Apache 2.0 license. The project has a REST API defined in OpenAPI, a server you can run yourself, and integrations with engines such as Spark and Trino. It is useful for teams that want to run a catalog outside Databricks. The managed Databricks version adds features such as Lakehouse Federation, ABAC, lineage and system tables, and it is what most production Databricks customers use.

# Moderate Questions (51-100)

## 51: How do you upgrade external tables from the Hive metastore to Unity Catalog?

For external tables, use `SYNC TABLE` to register an existing `hive_metastore` table in a Unity Catalog schema without copying its data. For example, `SYNC TABLE main.sales.orders FROM hive_metastore.sales.orders;`. The external location must already cover the table's path. `SYNC SCHEMA` does the same for a whole schema. Test the result on a copy first, because the table is then governed by Unity Catalog.

## 52: How do you migrate managed Hive tables to Unity Catalog?

Managed tables in `hive_metastore` live in workspace-local storage, so they cannot be synced in place. The usual approach is to create a managed table in Unity Catalog with `CREATE TABLE ... AS SELECT` or `DEEP CLONE`, then switch jobs over and retire the old table. `DEEP CLONE` copies data and metadata, which makes it a good choice when you need a faithful copy with history.

## 53: How do you plan a phased migration off hive_metastore?

Start by inventorying tables, views, jobs and permissions in `hive_metastore`, and grouping them by owner and domain. Migrate one domain at a time into its own catalog, sync or clone the tables, recreate grants with account groups, update code to use three-level names, and then cut over. Keep `hive_metastore` readable for a period, and track progress with the system tables.

## 54: How do you create a storage credential and external location on AWS?

Create an IAM role that trusts the Databricks Unity Catalog role in your account and grants read and write access to the bucket prefix. Register it with `CREATE STORAGE CREDENTIAL` using the role ARN, then run `CREATE EXTERNAL LOCATION raw_landing URL 's3://bucket/landing' WITH (STORAGE CREDENTIAL raw_cred);`. Validate the location before you create tables on it. The exact trust policy and steps are in the AWS setup docs.

## 55: How do you set up storage access on Azure?

Create an Azure Databricks access connector with a managed identity, grant that identity the Storage Blob Data Contributor role on the storage account or container, and register the connector as a storage credential. Then create an external location on an `abfss://` path that uses the credential. Azure also supports Entra ID service principals in some setups, but the managed identity route is the common one.

## 56: How do you restrict a catalog to one workspace?

Bind the catalog to the workspace with workspace bindings, so only that workspace can see it. Set the catalog's isolation mode to `ISOLATED` if you want that restriction to be enforced for external access as well. Bindings are how you keep `prod` and `dev` catalogs visible only to their own workspaces while sharing the same metastore.

## 57: Why grant privileges to groups instead of users?

Groups separate who should have access from who currently has it. When a new analyst joins, you add them to the group, and every existing grant applies. Granting to individual users means someone has to hunt for every grant when a person leaves or changes roles. Groups synced from the identity provider also keep audit trails clearer.

## 58: How does group sync work with SCIM or identity federation?

Account groups are created by an identity provider sync (SCIM provisioning) or by identity federation that maps the IdP groups into the account. Membership changes in the IdP flow into Databricks on the next sync. Unity Catalog grants refer to the group name, so no grant needs to change when someone is added or removed.

## 59: How do you create a row filter?

Write a SQL function that returns a boolean, then attach it. For example:

```sql
CREATE FUNCTION main.security.region_filter(region STRING)
RETURN is_account_group_member('global_admins') OR region = 'EU';

ALTER TABLE main.sales.orders SET ROW FILTER main.security.region_filter ON (region);
```

Use `is_account_group_member()` for group checks, because it works with account groups. The filter applies to every query, including those by admins, unless the function allows them through.

## 60: How do you create a column mask?

Write a function that takes the column value and returns either the real value or a redacted one, then attach it to the column:

```sql
CREATE FUNCTION main.security.mask_email(email STRING)
RETURN CASE WHEN is_account_group_member('pii_readers') THEN email ELSE '***@***' END;

ALTER TABLE main.crm.customers ALTER COLUMN email SET MASK main.security.mask_email;
```

The mask's return type must match the column's type. If the mask needs other columns, such as a region, you pass them in with `USING COLUMNS`.

## 61: What are the limits of row filters and column masks?

Row filters and column masks change query results, so some operations that depend on the raw data behave differently. Time travel queries on a table with active filters or masks can fail, and cloning a governed table may be blocked. Check the current limitations page for your workload before you rely on them for a large table, and test queries that use aggregates, joins and streaming.

## 62: What is attribute-based access control (ABAC)?

ABAC lets you write policies once and apply them to every object that carries a matching governed tag. For example, a policy can say that any column tagged `pii = email` is masked for anyone outside the `pii_readers` group. As new tables are added and tagged, the policy applies to them automatically, so you do not need to attach a mask to each table by hand.

## 63: How do you create an ABAC policy?

Define governed tags at the account level, apply them to catalogs, schemas, tables or columns, and then create a policy on a catalog or schema with `CREATE POLICY`. The policy names the function to run (a row filter or column mask), the principals it applies to, and the tags it matches. Check the ABAC docs for the exact syntax in your release, because the clauses are specific to this feature.

## 64: How do data classification and ABAC work together?

Data classification scans tables and suggests sensitivity tags such as PII categories, based on column names and sampled values. You review the suggestions, accept them as governed tags, and ABAC policies pick them up. The result is that classification feeds policy, so new sensitive columns get protected without a manual step for each one.

## 65: How do you find who queried a table using the audit system table?

Query `system.access.audit` and filter on the event and the object. For example:

```sql
SELECT event_time, user_identity.email, action_name
FROM system.access.audit
WHERE service_name = 'unityCatalog'
  AND request_params.full_name_arg = 'main.sales.orders'
  AND event_time >= current_date() - INTERVAL 7 DAYS
ORDER BY event_time DESC;
```

Field names can differ by event type, so check the schema of the table in your workspace before you rely on a query.

## 66: How do you query table lineage with system tables?

Use `system.access.table_lineage` to see upstream and downstream tables. Each row records a source table, a target table, the time, and the entity that created the link. To find everything downstream of a table, filter on `source_table_full_name` and follow the chain recursively in your own tooling. Column-level lineage is in `system.access.column_lineage`.

## 67: What are the limits of lineage capture?

Lineage is captured for supported workloads, such as notebooks, jobs and SQL statements run on Unity Catalog compute. Work done with unsupported engines or with raw file access may not produce lineage. Lineage tables are populated with a delay, so do not use them for real-time alerting. Treat them as a best-effort map for impact analysis.

## 68: How do you create an external volume and read files from it in Node.js?

Create the external volume in SQL with `CREATE EXTERNAL VOLUME main.raw.landing LOCATION 's3://bucket/landing';`, then read files from the Node.js app with the Files API using the volume path. Authenticate with an OAuth token from a service principal. The `GET` request below returns the file bytes:

```js
const host = process.env.DATABRICKS_HOST;
const token = process.env.DATABRICKS_TOKEN;

const res = await fetch(
  `${host}/api/2.0/fs/files/Volumes/main/raw/landing/orders.csv`,
  { headers: { Authorization: `Bearer ${token}` } },
);
if (!res.ok) throw new Error(`Files API returned ${res.status}`);
const csv = await res.text();
```

## 69: How do you upload a file to a volume from Node.js?

Use the Files API with a `PUT` request and send the bytes as the body. The path must start with `/Volumes` and the caller needs `WRITE VOLUME` on the volume. The example writes a small JSON file:

```js
const body = JSON.stringify({ batch: 42, rows: 1200 });

const res = await fetch(
  `${process.env.DATABRICKS_HOST}/api/2.0/fs/files/Volumes/main/raw/landing/batch-42.json?overwrite=true`,
  {
    method: "PUT",
    headers: {
      Authorization: `Bearer ${process.env.DATABRICKS_TOKEN}`,
      "Content-Type": "application/octet-stream",
    },
    body,
  },
);
if (!res.ok) throw new Error(`Upload failed: ${res.status}`);
```

## 70: How do you query a Unity Catalog table from Node.js?

Use the `@databricks/sql` driver to open a session on a SQL warehouse and run a statement. The example authenticates with a token from the environment, but a service principal should use OAuth in production:

```js
const { DBSQLClient } = require("@databricks/sql");

const client = new DBSQLClient();
await client.connect({
  host: process.env.DATABRICKS_SERVER_HOSTNAME,
  path: process.env.DATABRICKS_HTTP_PATH,
  authType: "access-token",
  token: process.env.DATABRICKS_TOKEN,
});

const session = await client.openSession();
const op = await session.executeStatement(
  "SELECT region, count(*) AS orders FROM main.sales.orders GROUP BY region",
  { runAsync: true },
);
const rows = await op.fetchAll();
console.log(rows);

await op.close();
await session.close();
await client.close();
```

## 71: How do you read a Unity Catalog table's metadata from Node.js?

Call the Tables endpoint of the Unity Catalog REST API with the full name. The response includes columns, the table type, storage location and comments, which is useful for building catalog browsers or validation tools:

```js
const fullName = "main.sales.orders";
const res = await fetch(
  `${process.env.DATABRICKS_HOST}/api/2.1/unity-catalog/tables/${encodeURIComponent(fullName)}`,
  { headers: { Authorization: `Bearer ${process.env.DATABRICKS_TOKEN}` } },
);
const table = await res.json();
console.log(
  table.table_type,
  table.columns.map((c) => c.name),
);
```

## 72: How do you create a Delta share and add a table to it?

Create the share, add the table, and grant the share to a recipient:

```sql
CREATE SHARE partner_orders;
ALTER SHARE partner_orders ADD TABLE main.sales.orders;
GRANT SELECT ON SHARE partner_orders TO RECIPIENT acme_corp;
```

The share only includes what you add to it, so you can expose a curated view or a subset of data without giving access to the whole schema.

## 73: How does a recipient read an open Delta share?

For open sharing, you create a recipient with `CREATE RECIPIENT`, which generates an activation link. The recipient downloads a credentials file (`config.share`) that holds the sharing endpoint and a bearer token. They then load it with a Delta Sharing client, such as the open-source Python `delta-sharing` package, and read the tables without access to your workspace.

## 74: What is the difference between open sharing and Databricks-to-Databricks sharing?

Open sharing works with any client that implements the Delta Sharing protocol, and the recipient authenticates with a token from the credentials file. Databricks-to-Databricks sharing is used when both parties run Unity Catalog. The recipient is identified by its metastore, so no token is passed around, and the recipient sees the share as a catalog in its own workspace.

## 75: How do you create a foreign catalog for PostgreSQL?

Create a connection that holds the host and credentials, then create the foreign catalog on top of it:

```sql
CREATE CONNECTION pg_orders TYPE POSTGRESQL
OPTIONS (
  host 'orders-db.internal.example.com',
  port '5432',
  user 'uc_reader',
  password secret('pg', 'orders_password')
);

CREATE FOREIGN CATALOG pg_orders_cat
USING CONNECTION pg_orders
OPTIONS (database 'orders');
```

Store the password in a secret scope, and give the reader account only the privileges it needs in the source database.

## 76: How do you create a SQL function in Unity Catalog and call it?

Create it in a schema with `CREATE FUNCTION`, then call it by its three-level name from any workspace on the metastore that has `EXECUTE` on it:

```sql
CREATE FUNCTION main.utils.net_amount(gross DECIMAL(12,2), tax_rate DECIMAL(5,4))
RETURNS DECIMAL(12,2)
RETURN gross / (1 + tax_rate);

SELECT main.utils.net_amount(120.00, 0.20) AS net;
```

Because the function is governed, you can give analysts `EXECUTE` without giving them access to the underlying tables.

## 77: What are Python UDTFs in Unity Catalog?

A Python user-defined table function returns a set of rows rather than a single value, and you can register it in Unity Catalog so SQL users can call it. Registering Python UDTFs in Unity Catalog became generally available in Databricks Runtime 18, so check the runtime version your compute uses. Governance is the same as for other functions, using `EXECUTE`.

## 78: How do you register a model in Unity Catalog and load it?

Set the MLflow registry URI to Unity Catalog, then log and register the model under a three-level name:

```python
import mlflow

mlflow.set_registry_uri("databricks-uc")
mlflow.register_model("runs:/<run_id>/model", "main.ml.churn_model")
```

Load a version with `models:/main.ml.churn_model@champion` using an alias. Callers need `EXECUTE` on the model.

## 79: How do you transfer ownership of a schema to a group?

Run `ALTER SCHEMA main.sales OWNER TO sales_admins;`. You must be the current owner, a metastore admin, or have the privileges that allow it. Make the owner a group rather than a person, so that the schema is still managed after an employee leaves. Ownership changes do not remove existing grants.

## 80: How do you find every grant on an object?

Use `SHOW GRANTS ON SCHEMA main.sales`, which lists each principal and the privileges it holds on that schema. The result shows direct grants only, so check the parent catalog as well if you want the complete picture. Scripting this with the Permissions REST API makes periodic access reviews repeatable.

## 81: How do you add tags to tables and columns with SQL?

Use `SET TAGS` on the object or column, for example `ALTER TABLE main.crm.customers SET TAGS ('domain' = 'crm', 'contains_pii' = 'true');` and `ALTER TABLE main.crm.customers ALTER COLUMN email SET TAGS ('pii_type' = 'email');`. Tags on objects make them discoverable in Catalog Explorer and the information schema, and they are the input for policies that match on tags.

## 82: What is the difference between a catalog-level grant and a schema-level grant?

A catalog-level grant applies to every schema and object in the catalog, now and in the future. A schema-level grant applies only to the objects in that schema. Use catalog-level grants for teams that own everything inside a catalog, and schema-level grants when different groups own different schemas in the same catalog.

## 83: How do you give read access to future tables in a schema?

Grant `SELECT` on the schema, not on each table. Privilege inheritance means any table created in that schema later is readable by the grantee, provided the grantee also has `USE CATALOG` and `USE SCHEMA`. This avoids the common mistake of granting per table and forgetting to add the new ones.

## 84: How do you authenticate a service principal with OAuth from Node.js?

Use an OAuth machine-to-machine client ID and secret to request a token from the workspace's OIDC token endpoint, then pass the token to the Databricks driver or REST calls. This avoids long-lived personal tokens. Store the secret in a secret manager, and rotate it on a schedule.

```js
const host = process.env.DATABRICKS_HOST;
const body = new URLSearchParams({
  grant_type: "client_credentials",
  scope: "all-apis",
});

const res = await fetch(`${host}/oidc/v1/token`, {
  method: "POST",
  headers: {
    Authorization:
      "Basic " +
      Buffer.from(
        `${process.env.DATABRICKS_CLIENT_ID}:${process.env.DATABRICKS_CLIENT_SECRET}`,
      ).toString("base64"),
    "Content-Type": "application/x-www-form-urlencoded",
  },
  body,
});
const { access_token } = await res.json();
```

## 85: What are compute access modes and how do they relate to Unity Catalog?

Compute access mode controls how a cluster enforces Unity Catalog. Standard mode is for multiple users and enforces Unity Catalog privileges on every query, including fine-grained controls. Dedicated mode is for one user or group and is used for workloads that need features standard mode does not yet support. Pick the mode that matches the workload, because a mode that does not enforce a control can bypass it.

## 86: How do you set up a least-privilege model for a data team?

Create one group per role, such as `sales_readers`, `sales_engineers` and `sales_admins`. Grant `USE CATALOG` and `USE SCHEMA` to all of them, `SELECT` to readers, `MODIFY` and `CREATE TABLE` to engineers, and ownership or `MANAGE` to admins. Keep service principals for jobs and avoid granting `ALL PRIVILEGES` to broad groups.

## 87: Who can create catalogs and external locations?

Creating a catalog requires the `CREATE CATALOG` privilege on the metastore, which metastore admins can grant. Creating external locations requires `CREATE EXTERNAL LOCATION` on the metastore and access to the storage credential. Keep these grants to a small platform team, because they decide where data is stored and which cloud identities reach it.

## 88: What are managed storage locations and how are they assigned?

A managed storage location is the cloud path where managed tables and managed volumes store their files. It can be set at the metastore level, and catalogs or schemas can override it with their own `MANAGED LOCATION`. Choose the location at creation time, because moving managed data later is a migration rather than a setting change.

## 89: How do you use managed Iceberg tables?

Create a table with `USING ICEBERG` (for example `CREATE TABLE main.sales.events (...) USING ICEBERG`) and Unity Catalog manages its files and metadata. External engines can then read it through the Iceberg REST catalog. Managed Iceberg tables became generally available in 2026, so check your runtime version and the feature matrix for writes from other engines.

## 90: What is the difference between a clean room and Delta Sharing?

Delta Sharing gives a recipient read access to data that the provider chooses to share, and the recipient can then do anything with it. A clean room keeps both parties' data where it is and runs only approved code, with output rules that stop raw rows from leaving. Use Delta Sharing for direct distribution, and clean rooms when the parties must not see each other's raw data.

## 91: How do you share a view or a filtered subset with a partner?

Create a view that selects the columns and rows the partner may see, and add the view to the share. This is safer than sharing a base table with a partition filter, because the view defines the exact contract. Partners then read the view as if it were a table, and you can change the logic behind it without changing the share.

## 92: How do you control access to secrets used by connections?

Store the password or token in a Databricks secret scope and reference it with `secret()` inside `CREATE CONNECTION`. Limit who can read the scope with its ACLs, and avoid pasting credentials into notebooks or job parameters. Rotate the source database password and update the secret, so no code change is needed.

## 93: How do you diagnose a PERMISSION_DENIED error in Unity Catalog?

Work down the hierarchy. Check whether the caller has `USE CATALOG` on the catalog and `USE SCHEMA` on the schema, then whether it has the object-level privilege, such as `SELECT`. Check whether a row filter or column mask is hiding data, and whether the compute access mode supports the operation. For external paths, check the external location and the storage credential.

## 94: Why does a user see a table but get zero rows?

The most common cause is a row filter that returns false for the user's groups. Check the table's details in Catalog Explorer or with `DESCRIBE TABLE EXTENDED` to see which filter is attached, then run the function's logic with the user's group membership. A less common cause is a predicate on a column that is `NULL` for those rows, because a `NULL` comparison does not return true.

## 95: How do you handle PII with views instead of row filters and masks?

Before row filters and masks, teams built dynamic views that used `current_user()` or `is_member()` in a `CASE` expression, and granted users access to the view rather than the base table. Dynamic views still work and remain useful for shaping output, but row filters and masks are better for enforcement because they are attached to the table, not to a separate object that someone might bypass.

## 96: What is the difference between is_member and is_account_group_member?

`is_account_group_member()` checks whether the current user belongs to an account group, and it works in Unity Catalog policies across workspaces. `is_member()` checks workspace-local groups, which are not governed by Unity Catalog. Use `is_account_group_member()` in row filters and column masks so the policy works the same way in every workspace.

## 97: How do you handle backups for Unity Catalog data?

Unity Catalog stores data in your cloud storage, so backup is mostly a storage question. Use Delta time travel to query or restore earlier versions of a table within the retention period. For managed tables, recover a dropped table with `UNDROP TABLE` while the retention window is open, and replicate the storage bucket or clone critical tables to a second location for disaster recovery.

## 98: How do you monitor Unity Catalog usage and cost?

Query `system.billing.usage` to see DBU consumption per workspace, SKU and tag, and join it with the audit table to connect usage to users or jobs. Use custom budget tags on compute and jobs so costs can be attributed to teams. Review the table monthly and alert when a team's spend jumps.

## 99: How do you find which catalogs a workspace can see?

Open each catalog's settings in Catalog Explorer to see its workspace bindings, or script the same check with the catalog API. A catalog with no workspace binding is visible in every workspace attached to the metastore. Use bindings for `prod` and `dev` separation, and review them when new workspaces are added.

## 100: How do you audit changes to permissions over time?

Use the audit system table and filter on the actions that change grants, such as the privilege update events for Unity Catalog. Store a daily snapshot of `information_schema.table_privileges` or the Permissions API output in a table of your own, then compare snapshots to see who gained or lost access. Snapshots show the current state, while audit logs show each change.

# Advanced Questions (101-150)

## 101: How is Unity Catalog's control plane separated from the data plane?

The control plane holds metadata, grants, credentials references and audit events. It is run by Databricks and stores its state in the account, not in your cloud storage. The data plane is where queries run and where table files live, in your cloud account. Unity Catalog never needs your data to pass through the control plane, which is why governance decisions are made centrally but data is read directly from storage.

## 102: How does credential vending work?

When a query needs files from cloud storage, Unity Catalog checks the caller's privileges and then issues short-lived, scoped credentials for only the paths needed. The compute uses those temporary credentials to read or write the files. Long-lived cloud keys are not handed to users or clusters, so revoking a privilege also stops future reads, after the current credential expires.

## 103: How does fine-grained access control get enforced on shared compute?

On standard compute, Unity Catalog runs the query inside a governed execution environment that applies row filters, column masks and privileges before results reach the caller. The engine separates user code from the parts that touch data, so a user cannot read the raw files directly. Dedicated compute enforces the same policies for its single principal. Verify the enforcement model for your workload, because some features run only on specific compute modes.

## 104: What are the trade-offs between row filters and dynamic views?

A row filter lives on the table, so every path to the table is filtered, including new views and external reads through a share. A dynamic view depends on each consumer using the view, so a user with `SELECT` on the base table can bypass it. Views are more flexible for reshaping output, and filters are stronger for enforcement. For sensitive data, enforce on the table and use views only for presentation.

## 105: How do ABAC policies get evaluated at scale?

An ABAC policy is stored once at a catalog or schema scope. At query time Unity Catalog matches the policy's tag conditions against the columns and tables involved, then applies the referenced functions. Because matching happens against tags and not against each object, a new table that carries the right tags is covered without a separate deployment step. Test policy changes in a dev catalog first, because one policy can affect many objects.

## 106: How do you design the catalog layout for a multi-team, multi-region organization?

Use one metastore per region, and inside each one use catalogs for environments or domains, depending on the isolation you need. For example, `finance_prod` and `finance_dev` in one region, with bindings to the matching workspaces. Put cross-region sharing in Delta Sharing rather than in a shared metastore. Keep naming consistent so that policies and tags can be written once.

## 107: How do you design dev, test and prod isolation?

Create separate catalogs per environment, bind each to its workspace, and use different storage locations so that a bad job in dev cannot write to prod files. Promote code and jobs through bundles or CI, and point each environment at its own catalog through parameters. Give developers read access to prod only where needed, and never make prod owned by a developer.

## 108: How do you share data across regions or clouds?

Delta Sharing works across metastores, regions and clouds, because the provider creates a share and the recipient reads it through the sharing protocol. For a Databricks recipient in another region, use Databricks-to-Databricks sharing with the recipient's metastore identifier. Copy only what the recipient needs, and be aware of egress cost, since reads cross the network boundary.

## 109: How do you avoid ownership problems that break governance?

Make groups the owners of catalogs and schemas, not individual users or service principals that might be deleted. Ownership controls grants, so an orphaned owner means nobody can change access without a metastore admin. Review owners in an audit, and use the `MANAGE` privilege for day-to-day delegation so ownership stays stable.

## 110: What is the risk of a user owning important tables?

If a person owns a table and leaves the company, the account may be deactivated and the table's grants can no longer be managed by that owner. Other admins can still act as metastore admins, but the process is slower and easy to forget. Transfer ownership to a group as part of offboarding, and check owned objects as a standard step.

## 111: How does Delta Sharing read data without copying it?

Delta Sharing does not move the data through the provider's compute for each read. The sharing server checks the recipient's grant, then returns short-lived pre-signed URLs to the data files in cloud storage along with the table metadata. The recipient's client reads those files directly. This keeps the provider's storage as the single copy of the data.

## 112: What does the Delta Sharing REST protocol look like on the wire?

The protocol is HTTP. A client lists shares with `GET /shares`, lists tables with `GET /shares/{share}/all-tables`, and queries a table with a `POST` to `/shares/{share}/schemas/{schema}/tables/{table}/query`. The query response is newline-delimited JSON. It includes protocol and metadata lines, followed by file lines that contain pre-signed URLs. Clients authenticate with the bearer token from the credentials file.

## 113: How do you secure and rotate open-sharing recipient tokens?

The recipient's token is a bearer credential, so treat the `config.share` file like a password. Give each recipient its own recipient object so you can revoke one without affecting others. Rotate the token by rotating the recipient's credentials, and set an expiration policy where your release supports it. Restrict the recipient to the tables it needs, and review the share regularly.

## 114: How does Lakehouse Federation push queries down, and what are its limits?

For a foreign catalog, Databricks sends the parts of the query it can translate to the source database, such as filters, projections and some aggregates, so only needed rows come back. Anything the source cannot run, or any join across sources, is executed by Databricks compute. Performance depends on the source system's indexes and on network latency, so measure on realistic data. Check the pushdown support matrix for your connector.

## 115: How is lineage captured, and what are its limits?

Unity Catalog captures lineage from supported execution paths when a query reads from and writes to governed tables. Lineage records table and column relationships, along with the entity that produced them, and it is stored in system tables. It does not cover every external process. Files written by code outside supported engines, or logic hidden in unsupported UDFs, may be missing, so treat lineage as strong evidence rather than a complete graph.

## 116: How do you build an audit pipeline for compliance evidence?

Enable a scheduled job that copies the relevant slices of `system.access.audit` into a restricted Delta table in a compliance catalog, and retain them for the period your policy requires. Write reports from that table with fixed queries, such as who accessed PII tables or who changed grants in the last quarter. Restrict access to the evidence table, and keep a record of the job's runs.

## 117: How do you handle GDPR erasure requests in Delta tables under Unity Catalog?

Find the subject's rows with the table's lineage and classification tags, then delete them with `DELETE` or `MERGE` in Delta. Deleting the rows only marks them in the transaction log, so run `VACUUM` after the retention window to remove the old files. Document the process, track it per request, and check that downstream copies and shares are also updated.

## 118: How does customer-managed keys relate to Unity Catalog?

Customer-managed keys let you control encryption keys for data at rest in certain parts of the Databricks platform, such as the workspace storage and managed storage, using your own cloud key service. They are configured at the account and workspace level, and they protect data at rest, not who can read it. Unity Catalog grants and policies still decide access. Use both when compliance requires key control and fine-grained access control.

## 119: Does Unity Catalog support explicit deny?

No. Unity Catalog privileges are additive, so a grant can only add access. To restrict a user, you remove a grant or use a row filter or column mask, which can limit results even when the user has `SELECT`. Design group structure so that the intended users are members of the right groups, rather than relying on a deny rule.

## 120: How do you automate grants with the Permissions REST API?

Send a `PATCH` request to `/api/2.1/unity-catalog/permissions/{securable_type}/{full_name}` with a list of changes that add or remove privileges. This is useful for applying a standard model across many schemas from a script or CI pipeline. Keep the changes in version control, review them like code, and run the script with a service principal that has only the rights it needs.

```js
const fullName = "main.sales";
const res = await fetch(
  `${process.env.DATABRICKS_HOST}/api/2.1/unity-catalog/permissions/schema/${encodeURIComponent(fullName)}`,
  {
    method: "PATCH",
    headers: {
      Authorization: `Bearer ${process.env.DATABRICKS_TOKEN}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      changes: [{ principal: "sales_readers", add: ["USE_SCHEMA", "SELECT"] }],
    }),
  },
);
if (!res.ok) throw new Error(`Permission update failed: ${res.status}`);
```

## 121: How does the Iceberg REST catalog handle authentication and credentials for external engines?

An external engine authenticates to the Unity Catalog Iceberg REST endpoint with a token, typically OAuth for a service principal. Unity Catalog checks the caller's privileges on the table and can vend temporary storage credentials, so the engine reads files without holding the cloud keys. Access is still governed by the same grants, which is why you can share lakehouse tables with Spark, Trino or Flink without copying them.

## 122: When should you choose managed Iceberg tables over Delta tables?

Choose managed Iceberg when external engines are a first-class consumer and you want Iceberg as the table format. Choose Delta when Databricks is the primary engine and you rely on Delta-specific features. Both are governed the same way in Unity Catalog. Check the feature matrix for the operations you need, such as particular write paths or features, because support differs between formats.

## 123: What are catalog-managed commits, and why do they matter?

Catalog-managed commits let Unity Catalog coordinate table commits, so the catalog, not only the object store, decides which commit wins. This improves interoperability between engines writing the same table and enables multi-statement and multi-table transactions. The feature became generally available in 2026, and it changes how you reason about concurrent writers in mixed-engine setups.

## 124: How do you run a phased migration without breaking consumers?

Run the old and new catalogs in parallel for a period, using views in `hive_metastore` that point at the new tables so existing code keeps working. Move consumers one at a time, track their queries in the audit logs, and remove the old views only after no traffic remains. Keep a rollback plan that points the views back at the old tables.

## 125: How do you treat lineage across external engines?

Lineage captured by Unity Catalog covers work done on Databricks. Work done in external engines that read through the Iceberg REST catalog may not appear in the lineage graph in full. Record the engine and job in your own metadata, such as tags or a catalog table, and link those records to the Unity Catalog objects, so impact analysis still reaches across engines.

## 126: How do you choose between row filters and separate catalogs for data residency?

Separate catalogs, and metastores when needed, are the right tool when the rule is about where data lives. Row filters are better when one table serves several groups and the rule is about who sees which rows. For a strict residency rule, such as EU customer data that must stay in an EU region, use a region-specific metastore, because a row filter still stores the data in the same place.

## 127: How do you prevent credential leaks in connections and external locations?

Keep credentials out of notebooks, job definitions and logs. Use secret scopes with restricted ACLs, rotate secrets, and grant `USE CONNECTION` to the smallest group. Check that query history and audit logs do not record secret values. Give the source database a read-only account limited to the schemas that the foreign catalog exposes.

## 128: How do you test row filters and column masks before rollout?

Create the function in a dev catalog and attach it to a copy of the table. Run queries as test principals in each group, or check the function logic with each group's membership. Include edge cases such as `NULL` values, unknown groups and admins, and compare counts with the expected results. Only then apply the filter or mask to production tables.

## 129: How do you spot a privilege escalation risk?

Look for grants of `ALL PRIVILEGES`, `CREATE` on a catalog, ownership by broad groups, and grants to the `account users` group on sensitive objects. Also check who can alter row filters or masks, because changing a filter is a way to widen access without a grant. Review these in a scheduled report and alert when a sensitive object gets a new broad grant.

## 130: What is the difference between workspace-local and account-level objects?

Account-level objects, such as account groups, metastores and their catalogs, are shared across workspaces that are attached to them. Workspace-local objects, such as workspace groups, notebooks, clusters and `hive_metastore`, exist in one workspace. Unity Catalog governance applies to account-level objects, so keep critical data and groups at the account level.

## 131: How does external location validation work, and why does it fail?

When you create or update an external location, Unity Catalog checks that the storage credential can read and write the path. Failures usually come from an IAM role or managed identity missing a permission, a bucket policy that blocks the role, a wrong path, or a path that overlaps another external location. Fix the cloud permission first, then rerun the validation rather than working around it.

## 132: How do you design governed views for aggregated access?

Build a view that exposes only aggregates or pseudonymized columns, and grant `SELECT` on that view to the analyst group without granting access to the base table. Combine it with a row filter on the base table so that the view is safe even if the view logic changes. Document the view's contract in its comment, and version the SQL in source control.

## 133: What is a catalog commit, and how does it change concurrency?

A catalog commit records the table's new version through the catalog, so writers agree on the latest version before they publish. This is stronger than relying only on file-level atomicity when several engines write the same table. Expect more coordination overhead in exchange for correctness across engines. Plan retries for commit conflicts in your writers.

## 134: How do multi-table transactions help governance workloads?

Multi-table transactions let a job update several related tables as one atomic unit. For example, a job can update a fact table and its audit table together, so readers never see one updated without the other. This removes a class of consistency bugs in compliance and finance pipelines. The feature depends on catalog-managed commits, so check the runtime and table requirements first.

## 135: How do you scale tag-based governance across a large estate?

Define a small set of governed tags with clear meanings, such as sensitivity level, domain and owner. Require tags as part of table creation through a template or pipeline check, and use classification to fill in the rest. Then write a few broad ABAC policies rather than many table-level masks. Measure coverage as the share of tables and columns with the required tags.

## 136: How do you run a permissions audit across thousands of tables?

Export grants from the information schema or the Permissions API for every catalog, schema and table, then join them with owner and tag data. Flag objects with broad grants, no owner, or no tags, and send each owner a report to confirm. Track the number of open findings over time so the audit produces a measurable trend.

## 137: How would you respond to an accidental DROP of a managed table?

First stop downstream jobs that would write to the table. Check whether the table can be restored with `UNDROP TABLE` within the retention window, and if not, restore from Delta time travel, a clone, or a backup in another location. Once restored, check grants, comments and tags, because metadata may need to be recreated. Then run a short postmortem and add a guard, such as a `DROP` restriction, for the object.

## 138: How does Unity Catalog support cross-cloud access?

Cross-cloud access usually works through Delta Sharing, Lakehouse Federation or the Iceberg REST catalog. You share data from a metastore on one cloud to a recipient on another, or query a source in another cloud through a connection. Expect cross-cloud egress costs and higher latency, and keep frequently joined data in one cloud where possible.

## 139: Scenario: an external engine cannot see a Unity Catalog table. How do you debug it?

Start with the identity the engine uses, and confirm it is a service principal or user with `USE CATALOG`, `USE SCHEMA` and `SELECT` on the table. Confirm the catalog is reachable from the endpoint and that the engine points at the correct REST path for the metastore's workspace. Check the audit logs for the rejected request, then verify whether the table type is supported by the engine's Iceberg read path.

## 140: Scenario: a partner needs read access to sales data, but the data has PII. How do you design it?

Build a view with the agreed columns, pseudonymize or drop PII fields, and add a row filter if the partner should see only its own region. Share the view through Delta Sharing rather than the base table, so the contract is explicit. Document the review process and set an expiration date on the recipient's access.

## 141: Scenario: a contractor must lose access today. What do you do?

Remove the contractor from their groups in the identity provider, which removes group-based access on the next sync. For direct grants and service credentials the contractor may have, revoke those explicitly. Rotate any shared secrets or tokens they knew, check for personal access tokens and recipient credentials they created, and confirm with the audit logs that no access happened after the cutoff time.

## 142: Scenario: you need to move external data to a new storage account. How do you do it?

Copy the data to the new account, then create a new storage credential and external location that point to the new path. Update tables and volumes to reference the new location, which may mean recreating external tables with the new path or syncing them. Validate reads and writes, switch the old location to read-only for a grace period, and then remove it once no traffic remains.

## 143: How do you enforce that every new table has a classification tag?

Use a pipeline check that rejects table creation when required tags are missing, for example a CI step that reads the table definition or a scheduled job that alerts on untagged tables. Combine it with automatic data classification to suggest tags. Make the check visible to the owning team, and give them a short path to fix the tag, so the rule does not block legitimate work.

## 144: How does Unity Catalog govern volumes for unstructured data and AI files?

Volumes carry the same privileges as tables, so you can give a team `READ VOLUME` on the training file set without exposing other folders. Store the files in a managed or external volume, track their lineage through the jobs that read them, and use tags to classify sensitive content such as scanned documents. This keeps files, tables and models under one access model.

## 145: How do clean rooms protect data and enforce output rules?

Each party keeps its data in its own environment and grants the clean room access to approved tables. Only approved analysis code runs, typically with aggregation thresholds and other output rules that stop small groups from being exposed. The raw rows never leave the room, and outputs are checked before they are released. Review the rules with legal, because they define what counts as an acceptable result.

## 146: How quickly do audit and lineage records appear in system tables?

System tables are populated asynchronously, so events can take some time to show up, and the delay can vary by table and workload. Do not rely on them for real-time blocking decisions. For alerting, use them with a lag window, such as checking the last hour of events on an hourly schedule, and check the current latency documentation for each table.

## 147: How does Unity Catalog compare with AWS Glue Data Catalog or Apache Polaris?

Glue Data Catalog is an AWS metadata catalog with IAM-based access and strong AWS integration, but it does not include Unity Catalog's fine-grained row and column controls or lineage in the same way. Apache Polaris is an open Iceberg REST catalog focused on sharing Iceberg tables across engines. Unity Catalog covers more of the governance stack, including ABAC, lineage and sharing, and it can also federate Glue as a source. Choose based on the governance features you need and the engines you run.

## 148: How does open-source Unity Catalog differ from the managed Databricks version?

The open-source project provides the core catalog server, the REST API and integrations, under Apache 2.0. You run and operate it yourself. The managed Databricks version adds the parts that depend on the platform, including Lakehouse Federation, ABAC, governed tags, lineage capture, system tables, Clean Rooms and workspace-level controls. Feature parity changes over time, so check the release notes for both before you make a decision.

## 149: How do you design a governance model for an open lakehouse with many engines?

Put tables in Unity Catalog and expose them through the Iceberg REST catalog so Spark, Trino, Flink and BI tools read the same objects. Use account groups for access, one set of tags for classification, and Delta Sharing for partners. Keep the audit trail in the platform and document which engines are approved to read each catalog. Test each engine's support for row filters and masks before you allow it on sensitive data.

## 150: What would you check first when governance rules are not being enforced?

Confirm the policy is attached to the object you expect, and that the tag or function name matches exactly. Check the principal's group membership in the account, then the compute access mode and the engine in use. Look at the audit logs for the query and compare it with the policy. Fixing the enforcement point, not adding a workaround, is what keeps governance reliable.
