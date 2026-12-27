# System Design with Elasticsearch Interview Questions and Answers

_Last updated: December 13, 2026_

150 system design questions about Elasticsearch with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The questions focus on architecture, scaling, trade-offs and failure modes rather than query syntax. The answers target Elasticsearch 9.x and its current features, such as data streams, ILM, searchable snapshots, kNN and hybrid retrieval, and the examples use the official `@elastic/elasticsearch` JavaScript client. Where OpenSearch or older 8.x behavior differs, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Elasticsearch and what kind of problem does it solve in a system design?](#1-what-is-elasticsearch-and-what-kind-of-problem-does-it-solve-in-a-system-design)
- [2: How does an inverted index make full-text search fast?](#2-how-does-an-inverted-index-make-full-text-search-fast)
- [3: What are a document, an index and a field, and how do they map to a relational database?](#3-what-are-a-document-an-index-and-a-field-and-how-do-they-map-to-a-relational-database)
- [4: What is a shard and why does Elasticsearch split an index into shards?](#4-what-is-a-shard-and-why-does-elasticsearch-split-an-index-into-shards)
- [5: What is a replica shard and what does it give you?](#5-what-is-a-replica-shard-and-what-does-it-give-you)
- [6: What is the difference between a primary shard and a replica shard during reads and writes?](#6-what-is-the-difference-between-a-primary-shard-and-a-replica-shard-during-reads-and-writes)
- [7: What is a node, and what roles can a node have?](#7-what-is-a-node-and-what-roles-can-a-node-have)
- [8: What is a cluster and how does it stay consistent when nodes fail?](#8-what-is-a-cluster-and-how-does-it-stay-consistent-when-nodes-fail)
- [9: What is the role of the master-eligible node and why should you run three of them?](#9-what-is-the-role-of-the-master-eligible-node-and-why-should-you-run-three-of-them)
- [10: What do the cluster health colors green, yellow and red mean?](#10-what-do-the-cluster-health-colors-green-yellow-and-red-mean)
- [11: What is an analyzer and what are its three parts?](#11-what-is-an-analyzer-and-what-are-its-three-parts)
- [12: What is the difference between text and keyword field types?](#12-what-is-the-difference-between-text-and-keyword-field-types)
- [13: What is a mapping and why does it matter for system design?](#13-what-is-a-mapping-and-why-does-it-matter-for-system-design)
- [14: What is near real-time search and what is the refresh interval?](#14-what-is-near-real-time-search-and-what-is-the-refresh-interval)
- [15: What is the translog and what does it protect against?](#15-what-is-the-translog-and-what-does-it-protect-against)
- [16: What is the difference between a query and a filter context?](#16-what-is-the-difference-between-a-query-and-a-filter-context)
- [17: What is relevance scoring in Elasticsearch, at a high level?](#17-what-is-relevance-scoring-in-elasticsearch-at-a-high-level)
- [18: What is BM25 and why is it the default similarity?](#18-what-is-bm25-and-why-is-it-the-default-similarity)
- [19: What is Elasticsearch's role compared to the primary database in a typical architecture?](#19-what-is-elasticsearchs-role-compared-to-the-primary-database-in-a-typical-architecture)
- [20: What is a document ID and how does routing decide which shard stores a document?](#20-what-is-a-document-id-and-how-does-routing-decide-which-shard-stores-a-document)
- [21: What is an index alias and why should applications query aliases instead of index names?](#21-what-is-an-index-alias-and-why-should-applications-query-aliases-instead-of-index-names)
- [22: What is the bulk API and why is it preferred for ingestion?](#22-what-is-the-bulk-api-and-why-is-it-preferred-for-ingestion)
- [23: What is the difference between scaling up and scaling out for an Elasticsearch cluster?](#23-what-is-the-difference-between-scaling-up-and-scaling-out-for-an-elasticsearch-cluster)
- [24: What is a data stream and when would you use one?](#24-what-is-a-data-stream-and-when-would-you-use-one)
- [25: What is the difference between hot, warm and cold tiers?](#25-what-is-the-difference-between-hot-warm-and-cold-tiers)
- [26: What is Index Lifecycle Management (ILM) and what phases does it have?](#26-what-is-index-lifecycle-management-ilm-and-what-phases-does-it-have)
- [27: What is a search-as-you-type field?](#27-what-is-a-search-as-you-type-field)
- [28: What is the difference between a match query and a term query?](#28-what-is-the-difference-between-a-match-query-and-a-term-query)
- [29: What is pagination in Elasticsearch and what is the basic limit with from and size?](#29-what-is-pagination-in-elasticsearch-and-what-is-the-basic-limit-with-from-and-size)
- [30: What is the difference between from/size and search_after?](#30-what-is-the-difference-between-fromsize-and-search_after)
- [31: What is a snapshot and where does it fit in a backup strategy?](#31-what-is-a-snapshot-and-where-does-it-fit-in-a-backup-strategy)
- [32: What is the difference between a stemmer and a synonym filter?](#32-what-is-the-difference-between-a-stemmer-and-a-synonym-filter)
- [33: What is the index.max_result_window setting?](#33-what-is-the-indexmax_result_window-setting)
- [34: What is dynamic mapping and when should you turn it off?](#34-what-is-dynamic-mapping-and-when-should-you-turn-it-off)
- [35: What is the role of Kibana in an Elasticsearch deployment?](#35-what-is-the-role-of-kibana-in-an-elasticsearch-deployment)
- [36: What is the Elasticsearch Query DSL and how is a bool query structured?](#36-what-is-the-elasticsearch-query-dsl-and-how-is-a-bool-query-structured)
- [37: What is an ingest pipeline?](#37-what-is-an-ingest-pipeline)
- [38: What is the difference between Elasticsearch and OpenSearch at a high level?](#38-what-is-the-difference-between-elasticsearch-and-opensearch-at-a-high-level)
- [39: How do you decide between Elastic Cloud managed hosting and self-hosting?](#39-how-do-you-decide-between-elastic-cloud-managed-hosting-and-self-hosting)
- [40: What is the difference between keyword search and semantic search?](#40-what-is-the-difference-between-keyword-search-and-semantic-search)
- [41: What is a dense_vector field?](#41-what-is-a-dense_vector-field)
- [42: What does the term hybrid search mean?](#42-what-does-the-term-hybrid-search-mean)
- [43: What is a tokenizer and how does the standard tokenizer split text?](#43-what-is-a-tokenizer-and-how-does-the-standard-tokenizer-split-text)
- [44: What is the purpose of the _source field?](#44-what-is-the-purpose-of-the-_source-field)
- [45: What is document versioning and optimistic concurrency control?](#45-what-is-document-versioning-and-optimistic-concurrency-control)
- [46: What is cross-cluster search?](#46-what-is-cross-cluster-search)
- [47: What is a force merge and when is it safe?](#47-what-is-a-force-merge-and-when-is-it-safe)
- [48: What is the difference between an index template and a component template?](#48-what-is-the-difference-between-an-index-template-and-a-component-template)
- [49: What is the _id used for, and how does an update work internally?](#49-what-is-the-_id-used-for-and-how-does-an-update-work-internally)
- [50: When is Elasticsearch the right tool, and when is a database enough?](#50-when-is-elasticsearch-the-right-tool-and-when-is-a-database-enough)

### Moderate Questions (51-100)

- [51: How do you keep Elasticsearch in sync with the primary database using dual writes, and why are they risky?](#51-how-do-you-keep-elasticsearch-in-sync-with-the-primary-database-using-dual-writes-and-why-are-they-risky)
- [52: How does the transactional outbox pattern feed Elasticsearch?](#52-how-does-the-transactional-outbox-pattern-feed-elasticsearch)
- [53: How does change data capture with Debezium feed Elasticsearch?](#53-how-does-change-data-capture-with-debezium-feed-elasticsearch)
- [54: How do you handle deletes when syncing a relational database to Elasticsearch?](#54-how-do-you-handle-deletes-when-syncing-a-relational-database-to-elasticsearch)
- [55: How do you backfill a new index from the primary database without disrupting live sync?](#55-how-do-you-backfill-a-new-index-from-the-primary-database-without-disrupting-live-sync)
- [56: How do you design the document shape, with denormalization or with nested and parent-child fields?](#56-how-do-you-design-the-document-shape-with-denormalization-or-with-nested-and-parent-child-fields)
- [57: What is a nested field and what is the cost of it?](#57-what-is-a-nested-field-and-what-is-the-cost-of-it)
- [58: What is a join field and when is it worth the cost?](#58-what-is-a-join-field-and-when-is-it-worth-the-cost)
- [59: How do you size the number of primary shards for an index?](#59-how-do-you-size-the-number-of-primary-shards-for-an-index)
- [60: How do you choose the number of replicas?](#60-how-do-you-choose-the-number-of-replicas)
- [61: What is the shard size guideline and what goes wrong with too many small shards?](#61-what-is-the-shard-size-guideline-and-what-goes-wrong-with-too-many-small-shards)
- [62: How do you design a typeahead endpoint with the completion suggester or with edge n-grams?](#62-how-do-you-design-a-typeahead-endpoint-with-the-completion-suggester-or-with-edge-n-grams)
- [63: What is the completion suggester and what are its trade-offs?](#63-what-is-the-completion-suggester-and-what-are-its-trade-offs)
- [64: What is an edge n-gram analyzer and when is it used for autocomplete?](#64-what-is-an-edge-n-gram-analyzer-and-when-is-it-used-for-autocomplete)
- [65: How do you handle typos with fuzzy queries, and what is the cost?](#65-how-do-you-handle-typos-with-fuzzy-queries-and-what-is-the-cost)
- [66: How do you implement a synonym list, and where should synonyms be applied?](#66-how-do-you-implement-a-synonym-list-and-where-should-synonyms-be-applied)
- [67: What is the search_analyzer and why would it differ from the index analyzer?](#67-what-is-the-search_analyzer-and-why-would-it-differ-from-the-index-analyzer)
- [68: How do you tune relevance with boosts in a multi_match query?](#68-how-do-you-tune-relevance-with-boosts-in-a-multi_match-query)
- [69: What is function_score and how do you use it for business ranking signals?](#69-what-is-function_score-and-how-do-you-use-it-for-business-ranking-signals)
- [70: How does a recency decay function work in function_score?](#70-how-does-a-recency-decay-function-work-in-function_score)
- [71: How do you evaluate search relevance with judgments, nDCG and click-through data?](#71-how-do-you-evaluate-search-relevance-with-judgments-ndcg-and-click-through-data)
- [72: How do you design a search API for faceted navigation with aggregations?](#72-how-do-you-design-a-search-api-for-faceted-navigation-with-aggregations)
- [73: What is the cost of aggregations on high-cardinality fields, and how do you control it?](#73-what-is-the-cost-of-aggregations-on-high-cardinality-fields-and-how-do-you-control-it)
- [74: How do you handle deep pagination for an infinite scroll feed?](#74-how-do-you-handle-deep-pagination-for-an-infinite-scroll-feed)
- [75: How do you design a bulk indexing job that minimizes load on the cluster?](#75-how-do-you-design-a-bulk-indexing-job-that-minimizes-load-on-the-cluster)
- [76: How do you do zero-downtime reindexing with aliases?](#76-how-do-you-do-zero-downtime-reindexing-with-aliases)
- [77: What is the _reindex API and what are its trade-offs compared with re-ingesting from source?](#77-what-is-the-_reindex-api-and-what-are-its-trade-offs-compared-with-re-ingesting-from-source)
- [78: How do you design one index per tenant versus a shared index with a tenant field?](#78-how-do-you-design-one-index-per-tenant-versus-a-shared-index-with-a-tenant-field)
- [79: How do you implement access control so users only search documents they can see?](#79-how-do-you-implement-access-control-so-users-only-search-documents-they-can-see)
- [80: How does document-level and field-level security work in Elasticsearch?](#80-how-does-document-level-and-field-level-security-work-in-elasticsearch)
- [81: How do you ship application logs into Elasticsearch with Filebeat or an OpenTelemetry collector?](#81-how-do-you-ship-application-logs-into-elasticsearch-with-filebeat-or-an-opentelemetry-collector)
- [82: How do you design a log retention policy with ILM and data streams?](#82-how-do-you-design-a-log-retention-policy-with-ilm-and-data-streams)
- [83: How do you implement a hot-warm-cold architecture with node attributes?](#83-how-do-you-implement-a-hot-warm-cold-architecture-with-node-attributes)
- [84: What are the frozen tier and searchable snapshots?](#84-what-are-the-frozen-tier-and-searchable-snapshots)
- [85: How do you debug a slow query with the profile API and the slow log?](#85-how-do-you-debug-a-slow-query-with-the-profile-api-and-the-slow-log)
- [86: How do you debug a yellow cluster status?](#86-how-do-you-debug-a-yellow-cluster-status)
- [87: How do you handle a "too many shards" error or a cluster that is out of disk?](#87-how-do-you-handle-a-too-many-shards-error-or-a-cluster-that-is-out-of-disk)
- [88: What is the disk watermark setting, and what happens when a node crosses it?](#88-what-is-the-disk-watermark-setting-and-what-happens-when-a-node-crosses-it)
- [89: How do you monitor an Elasticsearch cluster, and which metrics matter most?](#89-how-do-you-monitor-an-elasticsearch-cluster-and-which-metrics-matter-most)
- [90: How do you handle mapping explosion?](#90-how-do-you-handle-mapping-explosion)
- [91: How do you handle a field mapping change that Elasticsearch cannot make in place?](#91-how-do-you-handle-a-field-mapping-change-that-elasticsearch-cannot-make-in-place)
- [92: How do you size the JVM heap, and why should it be at most about half of RAM and below 32 GB?](#92-how-do-you-size-the-jvm-heap-and-why-should-it-be-at-most-about-half-of-ram-and-below-32-gb)
- [93: How do you choose a refresh interval for a write-heavy index?](#93-how-do-you-choose-a-refresh-interval-for-a-write-heavy-index)
- [94: How do you use a percolator or a saved search for alerts?](#94-how-do-you-use-a-percolator-or-a-saved-search-for-alerts)
- [95: How do you build a basic alerting system on top of Elasticsearch queries?](#95-how-do-you-build-a-basic-alerting-system-on-top-of-elasticsearch-queries)
- [96: How do you handle time zones and dates in queries and mappings?](#96-how-do-you-handle-time-zones-and-dates-in-queries-and-mappings)
- [97: What is the difference between terms and match_phrase queries for user input?](#97-what-is-the-difference-between-terms-and-match_phrase-queries-for-user-input)
- [98: How do you handle multilingual content with multiple analyzers?](#98-how-do-you-handle-multilingual-content-with-multiple-analyzers)
- [99: How do you implement highlighting, and what is its cost?](#99-how-do-you-implement-highlighting-and-what-is-its-cost)
- [100: How do you design an audit trail or event store on Elasticsearch, and what should not go there?](#100-how-do-you-design-an-audit-trail-or-event-store-on-elasticsearch-and-what-should-not-go-there)

### Advanced Questions (101-150)

- [101: Design a product search for an e-commerce site with 50 million SKUs. What is the architecture and index design?](#101-design-a-product-search-for-an-e-commerce-site-with-50-million-skus-what-is-the-architecture-and-index-design)
- [102: Design the log analytics platform for 2 TB per day with 30-day retention. What is the architecture and sizing?](#102-design-the-log-analytics-platform-for-2-tb-per-day-with-30-day-retention-what-is-the-architecture-and-sizing)
- [103: Design a hybrid search for a support knowledge base that mixes keyword and semantic retrieval. How does retrieval and ranking work?](#103-design-a-hybrid-search-for-a-support-knowledge-base-that-mixes-keyword-and-semantic-retrieval-how-does-retrieval-and-ranking-work)
- [104: How do you use Reciprocal Rank Fusion to combine BM25 and vector results?](#104-how-do-you-use-reciprocal-rank-fusion-to-combine-bm25-and-vector-results)
- [105: How do you choose between HNSW and quantized vector indexes, and what are the memory trade-offs?](#105-how-do-you-choose-between-hnsw-and-quantized-vector-indexes-and-what-are-the-memory-trade-offs)
- [106: How do you size memory for vector search?](#106-how-do-you-size-memory-for-vector-search)
- [107: What is the role of the coordinating node, and how does a search fan out across shards?](#107-what-is-the-role-of-the-coordinating-node-and-how-does-a-search-fan-out-across-shards)
- [108: How does Elasticsearch merge segments internally, and why does it matter for write amplification?](#108-how-does-elasticsearch-merge-segments-internally-and-why-does-it-matter-for-write-amplification)
- [109: How does the Lucene segment model work with immutable segments, deletes, and soft deletes?](#109-how-does-the-lucene-segment-model-work-with-immutable-segments-deletes-and-soft-deletes)
- [110: What happens during a node failure in terms of shard allocation and recovery?](#110-what-happens-during-a-node-failure-in-terms-of-shard-allocation-and-recovery)
- [111: How does the cluster state work, and what is the cost of a large cluster state?](#111-how-does-the-cluster-state-work-and-what-is-the-cost-of-a-large-cluster-state)
- [112: What is split brain, and how does cluster bootstrapping prevent it?](#112-what-is-split-brain-and-how-does-cluster-bootstrapping-prevent-it)
- [113: How do you handle a cluster-wide failure across two data centers?](#113-how-do-you-handle-a-cluster-wide-failure-across-two-data-centers)
- [114: What is cross-cluster replication, and when would you use it?](#114-what-is-cross-cluster-replication-and-when-would-you-use-it)
- [115: How do you design an index lifecycle with rollover based on size rather than time, and why?](#115-how-do-you-design-an-index-lifecycle-with-rollover-based-on-size-rather-than-time-and-why)
- [116: How do you handle hot shards caused by uneven routing or a skewed key?](#116-how-do-you-handle-hot-shards-caused-by-uneven-routing-or-a-skewed-key)
- [117: What security features matter in production, such as TLS, API keys, RBAC, and field-level security?](#117-what-security-features-matter-in-production-such-as-tls-api-keys-rbac-and-field-level-security)
- [118: How do you secure Elasticsearch against injection through query builders?](#118-how-do-you-secure-elasticsearch-against-injection-through-query-builders)
- [119: How do you encrypt data at rest and in transit?](#119-how-do-you-encrypt-data-at-rest-and-in-transit)
- [120: How do you design multi-tenant isolation for search and avoid a noisy neighbor?](#120-how-do-you-design-multi-tenant-isolation-for-search-and-avoid-a-noisy-neighbor)
- [121: How do you handle a schema migration of a 10 TB index with zero downtime?](#121-how-do-you-handle-a-schema-migration-of-a-10-tb-index-with-zero-downtime)
- [122: How do you design a blue-green deployment of a search index with dual writes and a cutover?](#122-how-do-you-design-a-blue-green-deployment-of-a-search-index-with-dual-writes-and-a-cutover)
- [123: How do Elasticsearch and OpenSearch differ in licensing and feature direction, and how does that affect a choice?](#123-how-do-elasticsearch-and-opensearch-differ-in-licensing-and-feature-direction-and-how-does-that-affect-a-choice)
- [124: How do you reason about the choice between Elasticsearch, OpenSearch, and Postgres full-text search?](#124-how-do-you-reason-about-the-choice-between-elasticsearch-opensearch-and-postgres-full-text-search)
- [125: How do you make a search system resilient when Elasticsearch is down?](#125-how-do-you-make-a-search-system-resilient-when-elasticsearch-is-down)
- [126: How do you handle eventual consistency between the database and the index in user-facing flows, such as read your own writes?](#126-how-do-you-handle-eventual-consistency-between-the-database-and-the-index-in-user-facing-flows-such-as-read-your-own-writes)
- [127: How do you design a generation-based reindex for data that changes during the rebuild?](#127-how-do-you-design-a-generation-based-reindex-for-data-that-changes-during-the-rebuild)
- [128: How do you design a cost-optimized cluster for logs, with cold data on object storage?](#128-how-do-you-design-a-cost-optimized-cluster-for-logs-with-cold-data-on-object-storage)
- [129: How do you use the profile API to find the expensive part of a query and fix it?](#129-how-do-you-use-the-profile-api-to-find-the-expensive-part-of-a-query-and-fix-it)
- [130: How do you implement autocomplete for 100 million terms with personalization?](#130-how-do-you-implement-autocomplete-for-100-million-terms-with-personalization)
- [131: How do you handle heap pressure from fielddata?](#131-how-do-you-handle-heap-pressure-from-fielddata)
- [132: How do you avoid the performance trap of scripts at query time?](#132-how-do-you-avoid-the-performance-trap-of-scripts-at-query-time)
- [133: How do you design rate limiting and backpressure for the bulk ingestion path?](#133-how-do-you-design-rate-limiting-and-backpressure-for-the-bulk-ingestion-path)
- [134: How do you handle very high cardinality metrics, and why is cardinality a risk for aggregations?](#134-how-do-you-handle-very-high-cardinality-metrics-and-why-is-cardinality-a-risk-for-aggregations)
- [135: How would you design a real-time analytics dashboard from clickstream events with Elasticsearch?](#135-how-would-you-design-a-real-time-analytics-dashboard-from-clickstream-events-with-elasticsearch)
- [136: What does a node-level failure drill look like, and what do you verify?](#136-what-does-a-node-level-failure-drill-look-like-and-what-do-you-verify)
- [137: How do you tune thread pools and queue sizes, and when does a rejected execution appear?](#137-how-do-you-tune-thread-pools-and-queue-sizes-and-when-does-a-rejected-execution-appear)
- [138: How do you size a cluster by benchmarking with a representative workload?](#138-how-do-you-size-a-cluster-by-benchmarking-with-a-representative-workload)
- [139: How do you handle geo search with geo_point and geo_shape at scale?](#139-how-do-you-handle-geo-search-with-geo_point-and-geo_shape-at-scale)
- [140: How do you use the machine learning anomaly detection for logs?](#140-how-do-you-use-the-machine-learning-anomaly-detection-for-logs)
- [141: How do you plan a rolling upgrade and manage version compatibility?](#141-how-do-you-plan-a-rolling-upgrade-and-manage-version-compatibility)
- [142: How do you migrate from Elasticsearch to another search engine, and how do you plan the cutover?](#142-how-do-you-migrate-from-elasticsearch-to-another-search-engine-and-how-do-you-plan-the-cutover)
- [143: Why can you not sort on a text field, and how do you handle it?](#143-why-can-you-not-sort-on-a-text-field-and-how-do-you-handle-it)
- [144: How do you handle partial updates versus full re-indexing for performance?](#144-how-do-you-handle-partial-updates-versus-full-re-indexing-for-performance)
- [145: What is the cost model for a search system, in storage, compute, and replicas?](#145-what-is-the-cost-model-for-a-search-system-in-storage-compute-and-replicas)
- [146: Design a search-everything system across multiple sources with permissions. What is the architecture?](#146-design-a-search-everything-system-across-multiple-sources-with-permissions-what-is-the-architecture)
- [147: Design an event-sourced audit log search with immutable data and legal hold.](#147-design-an-event-sourced-audit-log-search-with-immutable-data-and-legal-hold)
- [148: Scenario: search latency doubled after a traffic spike. What do you check?](#148-scenario-search-latency-doubled-after-a-traffic-spike-what-do-you-check)
- [149: Scenario: indexing lag grows during a backfill. How do you diagnose and fix it?](#149-scenario-indexing-lag-grows-during-a-backfill-how-do-you-diagnose-and-fix-it)
- [150: Scenario: a team proposes Elasticsearch as the system of record. What do you say?](#150-scenario-a-team-proposes-elasticsearch-as-the-system-of-record-what-do-you-say)

---

# Easy Questions (1-50)

## 1: What is Elasticsearch and what kind of problem does it solve in a system design?

Elasticsearch is a distributed search and analytics engine built on Apache Lucene. It stores JSON documents, indexes their contents, and answers full-text, filtered, and aggregation queries over large volumes of data in milliseconds. In a system design it sits beside the primary database as a read model that is optimized for search, not as the place where the authoritative data lives.

## 2: How does an inverted index make full-text search fast?

An inverted index maps each term to the list of documents that contain it, the reverse of a row-per-document layout. When a user searches for "red shoes", Elasticsearch looks up two term lists and intersects them instead of scanning every document. Each posting also stores positions, frequencies, and offsets, which is how phrase queries, scoring, and highlighting work.

## 3: What are a document, an index and a field, and how do they map to a relational database?

A document is a JSON object and the unit of storage, roughly like a row. An index is a collection of documents that share a mapping, roughly like a table. A field is a key inside the document, roughly like a column, but fields can be arrays, nested objects, or missing in some documents. The mapping defines the field types, and unlike a table schema it can grow as new fields appear.

## 4: What is a shard and why does Elasticsearch split an index into shards?

A shard is a self-contained Lucene index. Elasticsearch splits each index into one or more primary shards so that data and work can be spread across nodes. More shards mean more parallelism for writes and searches, but each shard also has a fixed overhead, so the shard count is a capacity decision, not a free knob.

## 5: What is a replica shard and what does it give you?

A replica is a copy of a primary shard that lives on a different node. Replicas give you high availability, because a replica can be promoted if its primary node fails, and they add read throughput, because searches can run on either copy. Replicas do not protect against a bad write or a deleted index, so they are not a backup.

## 6: What is the difference between a primary shard and a replica shard during reads and writes?

Writes always go to the primary first. The primary validates the request, applies it, and then forwards it to the in-sync replicas, and the write is acknowledged only after the required copies confirm it. Reads can be served by the primary or any replica, which is why a replica can serve stale data for a short time after a write, since the search only sees changes after a refresh.

## 7: What is a node, and what roles can a node have?

A node is a single running Elasticsearch process. Nodes can hold roles such as master-eligible, data (with tiers like hot, warm, cold, frozen), ingest, machine learning, and coordinating-only. Separating roles lets you size heavy data nodes independently from light coordinating nodes that only route and merge search results.

## 8: What is a cluster and how does it stay consistent when nodes fail?

A cluster is a set of nodes that share a cluster state, which holds the index metadata, mappings, settings, and the shard allocation table. One master-eligible node is elected to publish changes to that state. When a node disappears, the master reallocates its shards to other nodes and promotes replicas, so the cluster keeps serving requests while it recovers.

## 9: What is the role of the master-eligible node and why should you run three of them?

The elected master manages cluster state changes such as index creation, mapping updates, and shard allocation. It does not need to handle data traffic in a large cluster. Three master-eligible nodes give you a voting quorum that survives one node loss, while two nodes would leave you unable to elect a master after a single failure.

## 10: What do the cluster health colors green, yellow and red mean?

Green means every primary and replica shard is allocated. Yellow means all primaries are allocated but at least one replica is not, so data is available but not fully redundant. Red means at least one primary shard is unallocated, so some data cannot be searched or written until the shard comes back.

## 11: What is an analyzer and what are its three parts?

An analyzer turns text into the terms stored in the inverted index. It has zero or more character filters that clean the raw string, exactly one tokenizer that splits it into tokens, and zero or more token filters that lowercase, stem, remove stop words, or add synonyms. The same analyzer should run on indexed text and on query text, or matches will silently fail.

## 12: What is the difference between text and keyword field types?

A text field is analyzed, so it is split into tokens and suits full-text search. A keyword field is stored as one exact, unanalyzed value, so it suits filters, sorting, aggregations, and exact IDs such as a SKU or an email address. Many fields need both, which you can express with a multi-field mapping.

## 13: What is a mapping and why does it matter for system design?

A mapping defines how each field is indexed: its type, analyzer, whether it is searchable, sortable, or stored in doc values. Mappings are the most important design decision in an index, because most changes to an existing field type require a reindex. Designing the mapping from the query patterns first avoids costly rebuilds later.

## 14: What is near real-time search and what is the refresh interval?

Elasticsearch is near real-time because a newly indexed document becomes searchable only after a refresh, which by default happens every second. A refresh turns the in-memory buffer into a searchable segment. Raising the refresh interval for bulk loads trades freshness for indexing throughput.

## 15: What is the translog and what does it protect against?

The translog is a write-ahead log that records every operation before it is acknowledged. If a node crashes between refreshes or flushes, the translog is replayed on restart so that acknowledged writes are not lost. Its durability setting controls whether it is fsynced on every request or periodically, which is a trade-off between safety and speed.

## 16: What is the difference between a query and a filter context?

In a query context, a clause affects the relevance score of documents. In a filter context, a clause only includes or excludes documents, with no scoring, and its results can be cached. Put exact conditions such as status, tenant, or date ranges in filter clauses of a bool query, and keep scored full-text matching in must or should.

```javascript
const res = await client.search({
  index: "products",
  query: {
    bool: {
      must: [{ match: { title: "running shoes" } }],
      filter: [{ term: { in_stock: true } }, { term: { tenant_id: "acme" } }],
    },
  },
});
```

## 17: What is relevance scoring in Elasticsearch, at a high level?

Relevance scoring gives each matching document a number that represents how well it matches the query. By default, the score comes from the similarity of the matched text fields, and the final order also depends on boosts and any function_score logic you add. The score is relative to the query, so it is not comparable across different queries.

## 18: What is BM25 and why is it the default similarity?

BM25 is a probabilistic ranking function that scores a term by its frequency in the document, adjusted for document length, and weighted by how rare the term is across the index. It is the default similarity in current Elasticsearch versions, because it works well on most text without tuning. Its k1 and b parameters can be adjusted per field when the defaults do not fit.

## 19: What is Elasticsearch's role compared to the primary database in a typical architecture?

The primary database is the system of record, handling transactions, constraints, and authoritative writes. Elasticsearch is a derived read model that is built from that data for search, filtering, and analytics. If Elasticsearch is lost, you should be able to rebuild it from the source, and the application should be designed so that a search outage degrades features instead of breaking writes.

## 20: What is a document ID and how does routing decide which shard stores a document?

Each document has an _id, either supplied by you or generated automatically. By default, the shard is chosen by hashing the routing value, which is the _id unless you set a custom routing key. Custom routing, for example by tenant ID, keeps related documents together so that a query can target one shard instead of all of them.

## 21: What is an index alias and why should applications query aliases instead of index names?

An alias is a name that points to one or more indices, and it can be switched atomically to a different index. Applications that query an alias such as products-read never need to change when you rebuild the index behind it. Aliases also let you add filters or route writes to a specific index, which is the basis of zero-downtime reindexing.

## 22: What is the bulk API and why is it preferred for ingestion?

The bulk API sends many index, create, update, or delete operations in one HTTP request. It amortizes network and per-request overhead, and it is much faster than one request per document. A common starting point is a batch of around 5 to 15 MB, tuned by measuring, and a failed item in a bulk response has to be checked and retried individually.

```javascript
const operations = docs.flatMap((doc) => [
  { index: { _index: "products", _id: doc.id } },
  doc,
]);
const res = await client.bulk({ operations, refresh: false });
if (res.errors) {
  const failed = res.items.filter((i) => i.index?.error);
  // retry or send failed items to a dead-letter queue
}
```

## 23: What is the difference between scaling up and scaling out for an Elasticsearch cluster?

Scaling up means giving existing nodes more CPU, RAM, or faster disks. Scaling out means adding nodes so shards spread across more machines. Elasticsearch handles scaling out well through shard rebalancing, but the heap and file cache limits per node mean a few very large nodes can be worse than many moderate ones, so the right mix depends on the workload.

## 24: What is a data stream and when would you use one?

A data stream is an abstraction for append-only, time-series data such as logs, metrics, or traces. You write to a single name, and Elasticsearch creates backing indices behind it and rolls them over automatically. Use data streams for time-based data where documents are rarely updated, and use regular indices with aliases for mutable catalog data.

## 25: What is the difference between hot, warm and cold tiers?

Hot nodes take the newest data, which is written and searched most often, so they need fast SSD storage and plenty of CPU. Warm nodes hold older data that is still searched occasionally, on cheaper disks. Cold nodes hold rarely searched data, often as partially mounted searchable snapshots on low-cost storage. The tiers are assigned through node roles and index allocation settings.

## 26: What is Index Lifecycle Management (ILM) and what phases does it have?

Index Lifecycle Management automates how an index moves through its life. A policy has the phases hot, warm, cold, frozen, and delete, and each phase can trigger actions such as rollover, force merge, shrink, allocation changes, searchable snapshots, and deletion. ILM keeps the cost of time-based data under control without manual scripts.

```javascript
await client.ilm.putLifecycle({
  name: "logs-30d",
  policy: {
    phases: {
      hot: {
        actions: {
          rollover: { max_primary_shard_size: "50gb", max_age: "1d" },
        },
      },
      warm: { min_age: "7d", actions: { forcemerge: { max_num_segments: 1 } } },
      delete: { min_age: "30d", actions: { delete: {} } },
    },
  },
});
```

## 27: What is a search-as-you-type field?

A search_as_you_type field is a mapping type that indexes a value in several prepared forms, including shingles and edge n-grams, so that prefix matching works without custom analyzers. It is a quick way to build simple autocomplete on a text field. It is less flexible than a custom analyzer, so teams with complex ranking needs often build their own.

## 28: What is the difference between a match query and a term query?

A match query analyzes the query text with the field's search analyzer, so "Running Shoes" matches the stored tokens "running" and "shoe". A term query looks for the exact value as stored, with no analysis. Use match for user-entered text on text fields and term for keyword fields, IDs, enums, and filters.

## 29: What is pagination in Elasticsearch and what is the basic limit with from and size?

Basic pagination uses from and size, which tell Elasticsearch to collect from + size hits per shard and then sort and discard the first from results. The cost grows with the page depth, and the index.max_result_window setting, which defaults to 10,000, caps how deep you can go. For anything deeper, use search_after or a point-in-time search.

## 30: What is the difference between from/size and search_after?

From/size is stateless but expensive for deep pages. search_after takes the sort values of the last hit on the previous page and continues from there, so each page costs about the same. It needs a deterministic sort with a unique tiebreaker, such as _id or a unique field, or pages can repeat or skip documents.

## 31: What is a snapshot and where does it fit in a backup strategy?

A snapshot is a point-in-time copy of indices stored in a snapshot repository, usually object storage such as S3, GCS, or Azure Blob. Snapshots are incremental, so repeated snapshots only store new segments. They are the backup mechanism for Elasticsearch, and you should test restores regularly, because a snapshot you never restored is not a proven backup.

## 32: What is the difference between a stemmer and a synonym filter?

A stemmer reduces words to a root form, so "shoes" and "shoe" share a term, which improves recall. A synonym filter maps related terms, such as "laptop" and "notebook", so that a query for one finds documents with the other. Stemming is automatic and language-specific, while synonyms are curated and need maintenance.

## 33: What is the index.max_result_window setting?

It is an index setting that limits the value of from + size in a search, and it defaults to 10,000. It protects the cluster from requests that would make each shard sort and transfer huge result sets. Raising it is usually a sign that the page should use search_after, not that the limit should go up.

## 34: What is dynamic mapping and when should you turn it off?

Dynamic mapping lets Elasticsearch guess a field's type the first time it sees a value. It is convenient in development but risky in production, because one malformed document can create a wrong type, and unbounded new keys can cause mapping explosion. Turn it off with dynamic set to strict or false for any index that accepts data from untrusted or changing sources.

## 35: What is the role of Kibana in an Elasticsearch deployment?

Kibana is the UI for Elasticsearch. Teams use it to explore data in Discover, build dashboards, manage ILM policies, inspect cluster health, and run Dev Tools queries. In system design it is an operational and analysis tool, not part of the data path, so it can be scaled and secured separately from the cluster.

## 36: What is the Elasticsearch Query DSL and how is a bool query structured?

The Query DSL is the JSON language for searches. A bool query combines clauses with must (scored, required), should (scored, optional, boosts the score), must_not (excluded), and filter (required, unscored, cacheable). Most production queries are a bool query with a scored full-text part and filters for everything exact.

## 37: What is an ingest pipeline?

An ingest pipeline is a list of processors that run on documents before they are indexed. Typical processors parse dates, rename or remove fields, grok log lines, enrich documents from another index, or set defaults. Pipelines keep transformation close to the cluster, but heavy or stateful logic is usually better in the application or a stream processor.

## 38: What is the difference between Elasticsearch and OpenSearch at a high level?

Both descend from the same codebase at the 7.10 point, but they have diverged in licensing, features, and release schedule. OpenSearch is an Apache 2.0 licensed fork maintained by AWS and a community. Elasticsearch has continued under Elastic's licensing with its own feature set. Client code and most REST APIs are similar, but the features and roadmap are not identical, so check compatibility for your version.

## 39: How do you decide between Elastic Cloud managed hosting and self-hosting?

Managed hosting removes most operational work, including upgrades, snapshots, scaling, and security defaults, and it costs more per node. Self-hosting gives full control and can be cheaper at large scale, but it needs people who understand shard management, heap tuning, and disaster recovery. Choose managed unless you have a clear cost or compliance reason and the team to run it.

## 40: What is the difference between keyword search and semantic search?

Keyword search matches terms and their variants, so it finds documents that share words with the query. Semantic search compares meaning using vector embeddings, so it can find "how do I reset my password" for a document titled "account recovery steps". Keyword search is precise for names and codes, while semantic search handles paraphrase, and many systems combine both.

## 41: What is a dense_vector field?

A dense_vector field stores a fixed-length array of floats, usually an embedding produced by a model, and it supports approximate nearest neighbor search. The dimension count must be set in the mapping, and the vector length must match the model's output. Vector fields can be indexed for kNN search or used for exact script-based scoring on small sets.

## 42: What does the term hybrid search mean?

Hybrid search runs a keyword query and a vector query on the same corpus, then merges the two result lists into one ranking. The merge is often done with Reciprocal Rank Fusion or a weighted score combination. It is usually more accurate than either method alone, because keyword search handles exact terms and vectors handle paraphrase.

## 43: What is a tokenizer and how does the standard tokenizer split text?

A tokenizer breaks a character stream into tokens. The standard tokenizer splits on Unicode word boundaries and drops most punctuation, so "state-of-the-art" becomes several tokens. Other tokenizers, such as whitespace, keyword, ngram, or pattern tokenizers, suit identifiers, code, or languages without spaces, and the choice changes what can be matched.

## 44: What is the purpose of the _source field?

The _source field stores the original JSON of the document as sent at index time. Elasticsearch returns it in search results and uses it for updates and reindexing. You can disable it or exclude fields to save storage, but reindexing and partial updates depend on it, so disable it only when you are sure you never need to rebuild from it.

## 45: What is document versioning and optimistic concurrency control?

Each document has a sequence number and primary term that change on every write. To avoid lost updates, a client can pass if_seq_no and if_primary_term on an update, and Elasticsearch rejects the write with a conflict if the document changed since it was read. This gives optimistic locking without a separate lock service.

```javascript
await client.update({
  index: "orders",
  id: orderId,
  if_seq_no: current._seq_no,
  if_primary_term: current._primary_term,
  doc: { status: "shipped" },
});
```

## 46: What is cross-cluster search?

Cross-cluster search lets one query run across indices in several remote clusters, using a cluster alias prefix such as remote_eu:logs-*. The local cluster coordinates the request and merges the results. It is useful when data is legally or physically split by region, but latency, partial failures, and security trust between clusters all add operational weight.

## 47: What is a force merge and when is it safe?

Force merge combines many segments into fewer segments, which speeds up searches on data that will no longer change. It is I/O heavy and can create temporary disk usage, so it should only be run on read-only indices, such as warm data after rollover, and never on an index that is still receiving writes.

## 48: What is the difference between an index template and a component template?

An index template matches index names by pattern and applies settings, mappings, aliases, and data stream configuration to new indices. A component template is a reusable building block, such as a common timestamp mapping or a standard shard setting, that index templates can compose. Component templates reduce copy-paste when many index families share the same fields.

## 49: What is the _id used for, and how does an update work internally?

The _id identifies a document within an index, and it determines routing unless you use custom routing. An update in Elasticsearch is not an in-place edit. The old document is marked deleted, and a new version is indexed with the merged content, so frequent partial updates create segment churn and should be batched when possible.

## 50: When is Elasticsearch the right tool, and when is a database enough?

Elasticsearch fits full-text relevance, faceted filtering, autocomplete, log analytics, and high-volume search across many fields. A relational database is enough when queries are exact lookups on indexed columns, the dataset is modest, and consistency with transactions matters more than search quality. Adding Elasticsearch brings a second system to keep in sync, so the case should be clear before adding it.

# Moderate Questions (51-100)

## 51: How do you keep Elasticsearch in sync with the primary database using dual writes, and why are they risky?

A dual write means the application writes to the database and then to Elasticsearch in the same request. It is simple, but the two writes cannot be atomic, so a crash between them leaves the stores disagreeing, and retries can reorder updates. Dual writes work for prototypes, but production systems usually prefer an outbox or CDC so that the database remains the single source of ordering.

## 52: How does the transactional outbox pattern feed Elasticsearch?

In the outbox pattern, the application writes the business row and an outbox row in one database transaction. A relay process reads new outbox rows in order, publishes them to a queue or indexes them directly, and marks them as sent. Because the event and the data commit together, no change is lost, and consumers can retry safely if they make writes idempotent with a stable document ID and version.

## 53: How does change data capture with Debezium feed Elasticsearch?

Change data capture reads the database's write-ahead or binlog and emits an event for every insert, update, and delete. Debezium publishes these to Kafka, and a sink connector or a small consumer applies them to Elasticsearch. CDC does not need application changes, but you must handle schema changes, ordering per key, and the initial snapshot, and make the consumer idempotent.

## 54: How do you handle deletes when syncing a relational database to Elasticsearch?

Deletes are easy to miss, because a row that disappears leaves no data to index. Emit explicit delete events from the outbox or CDC stream and apply them with a delete request by ID. For soft deletes, index the document with a deleted flag and filter it out in queries, then purge it in a background job.

## 55: How do you backfill a new index from the primary database without disrupting live sync?

Create the new index behind a new name, start live sync into it so new writes land there, and then backfill historical rows in batches using keyset pagination on the primary key. Use versioned writes or external versioning so that a backfilled older version cannot overwrite a newer live update. When the backfill catches up, switch the read alias.

```javascript
await client.index({
  index: "products-v2",
  id: row.id,
  version: row.updated_at_epoch_ms,
  version_type: "external",
  document: row,
});
```

## 56: How do you design the document shape, with denormalization or with nested and parent-child fields?

Search documents should usually be denormalized, so that everything needed for a query and display lives in one document. Elasticsearch is not built for joins, so copy the category name or the seller rating into the product document and accept that updates fan out. Use nested or join fields only when the relationship must be queried together and the fan-out cost is worse than the join cost.

## 57: What is a nested field and what is the cost of it?

A nested field stores an array of objects so that each object keeps its own field relationships, for example a variant with its color and size matched together. Internally each nested object is a hidden document, which makes queries and updates more costly and increases document count. Use nested only when cross-field matching within an object is required, because flat arrays are cheaper.

## 58: What is a join field and when is it worth the cost?

A join field models parent and child documents in the same index, so you can query children by parent properties or the other way around. Joins require routing so that a parent and its children land on the same shard, and they add query cost. They are worth it when the child set changes independently and is large, and denormalization would cause frequent large updates.

## 59: How do you size the number of primary shards for an index?

Start from the expected data volume and aim for shard sizes in the range of roughly 10 GB to 50 GB, with a few hundred MB at minimum for small indices. Divide the total expected size by the target shard size, then round to a number that spreads evenly across the data nodes. The shard count is fixed for the index, so you change it by reindexing or using split and shrink, which means over-provisioning is cheaper than under-provisioning.

## 60: How do you choose the number of replicas?

Use one replica as a baseline for high availability, which lets the cluster survive a node loss without data loss. Use two replicas when you need extra read throughput or survive more simultaneous failures. Set replicas to zero only for indices you can rebuild quickly, such as a temporary index during a bulk backfill, and raise them again afterward.

## 61: What is the shard size guideline and what goes wrong with too many small shards?

Every shard has memory overhead for its segments, file handles, and cluster state entries, so thousands of tiny shards waste heap and slow down the master. The common rule of thumb is to keep shard counts per node modest, for example a few hundred shards per GB of heap. Too few large shards cause slow recovery and unbalanced load, so both extremes need attention.

## 62: How do you design a typeahead endpoint with the completion suggester or with edge n-grams?

The completion suggester is an in-memory finite state transducer that returns prefix suggestions very fast, with a weight for ranking. Edge n-grams index every prefix of a term in the inverted index, which gives full query flexibility, including filters and fuzzy matching, at the cost of a larger index. Choose the completion suggester for a fixed set of popular phrases and edge n-grams when suggestions need filters or richer ranking.

## 63: What is the completion suggester and what are its trade-offs?

The completion suggester lives in a special completion field, and it returns prefix matches with very low latency because it works from a compact in-memory structure. It can take a weight and contexts, such as category, to filter suggestions. The trade-offs are that it is prefix-only, it does not support full scoring, and it is more memory heavy, so it fits a bounded vocabulary better than a large open catalog.

## 64: What is an edge n-gram analyzer and when is it used for autocomplete?

An edge n-gram tokenizer emits the prefixes of each token, so "shoe" is indexed as "s", "sh", "sho", "shoe". Autocomplete uses it on the index side only, with a standard analyzer on the search side, so the query "sho" matches the stored prefix without the search itself being expanded into many terms. Keep the min and max gram lengths tight to limit index growth.

```javascript
settings: {
  analysis: {
    analyzer: {
      autocomplete_index: { tokenizer: 'autocomplete_tok', filter: ['lowercase'] },
      autocomplete_search: { tokenizer: 'standard', filter: ['lowercase'] },
    },
    tokenizer: {
      autocomplete_tok: { type: 'edge_ngram', min_gram: 2, max_gram: 15, token_chars: ['letter', 'digit'] },
    },
  },
},
```

## 65: How do you handle typos with fuzzy queries, and what is the cost?

A fuzzy query matches terms within a small edit distance, usually one or two characters, such as "sheos" for "shoes". It is expensive because the engine must expand the term into many candidates, so limit it with prefix_length, max_expansions, or by applying it only after a strict query returns too few results. Suggestion-style typo tolerance is often better handled by a separate suggester index.

## 66: How do you implement a synonym list, and where should synonyms be applied?

Synonyms are defined in a synonym filter, either inline or in a file that can be reloaded with a search analyzer update. Apply them on the search side when the list changes often, because that avoids reindexing. Apply them on the index side only when you need the synonyms in the stored terms, for example for multi-word phrases that must be matched exactly.

## 67: What is the search_analyzer and why would it differ from the index analyzer?

A field can have one analyzer for indexing and a different search_analyzer for queries. The split is useful for autocomplete, where you index prefixes but search with the full token, and for synonym updates, where the search side can change without a reindex. A mismatch that you did not intend is a common cause of queries that return nothing.

## 68: How do you tune relevance with boosts in a multi_match query?

A multi_match query searches several fields at once, and a caret boost such as title^3 makes matches in the title count more than matches in the body. Choose a type such as best_fields or cross_fields based on whether the terms should appear in one field or across several. Start with simple boosts, measure with real judgments, and avoid stacking so many boosts that one field dominates unexpectedly.

## 69: What is function_score and how do you use it for business ranking signals?

function_score wraps a query and multiplies or replaces its score with values from functions, such as field_value_factor for a popularity count, a decay function for freshness, or a weight for a promoted item. It lets product, sales, or editorial signals shape ranking without changing the text match. Keep the functions simple and bounded, because an unbounded multiplier can bury the text relevance.

## 70: How does a recency decay function work in function_score?

A decay function such as gauss, exp, or linear reduces the score based on how far a date or number is from an origin, with a scale and decay value that define the curve. For a news search, set the origin to now, the scale to a few days, and the decay to a small value, so recent documents rank higher while old but strongly matching documents still appear. Tune it against judgments, not intuition.

```javascript
query: {
  function_score: {
    query: { match: { body: userQuery } },
    functions: [{ gauss: { published_at: { origin: 'now', scale: '7d', decay: 0.5 } } }],
    boost_mode: 'multiply',
  },
},
```

## 71: How do you evaluate search relevance with judgments, nDCG and click-through data?

Build a set of real queries with graded relevance labels for the documents they should return, either from human raters or from click logs. Measure ranking quality with metrics such as nDCG at 10, mean reciprocal rank, or precision at k, and run the same set before and after each ranking change. Click-through rate is a useful signal, but it is biased toward items shown at the top, so use it alongside labels.

## 72: How do you design a search API for faceted navigation with aggregations?

Return the hits and an aggregations block in the same response, using terms aggregations for categories and brands, range aggregations for prices, and filters for selected facets. Apply selected facet values as filters and compute the counts of the other facets with those filters applied, so the counts stay useful. Cap the number of facet values returned, and show "more" links that load additional buckets separately.

## 73: What is the cost of aggregations on high-cardinality fields, and how do you control it?

A terms aggregation on a field with millions of distinct values creates large per-shard buckets that must be merged on the coordinating node, which is slow and memory hungry. Control it with a size limit, a shard_size setting, and by avoiding aggregations on free-text fields. For exact counts of very large sets, use the cardinality aggregation, which is approximate and bounded by a precision threshold.

## 74: How do you handle deep pagination for an infinite scroll feed?

Use search_after with a stable sort that ends in a unique tiebreaker, and send the sort values of the last item as the cursor. Combine it with a point-in-time so that the results stay consistent while new documents arrive. Avoid from/size for feeds that scroll past a few pages, because the cost grows with each page.

## 75: How do you design a bulk indexing job that minimizes load on the cluster?

Send bulk requests in batches of a measured size with a bounded number of concurrent requests, and back off on 429 responses. Set refresh_interval to -1 or a large value during the job and restore it afterward, and set replicas to zero if you can rebuild. Use a pool of workers that read from the source in key order, and track progress so the job can resume after a failure.

## 76: How do you do zero-downtime reindexing with aliases?

Create a new index with the new mapping, populate it through a reindex or a backfill, and keep it in sync with live writes. When it is caught up, atomically switch the read alias from the old index to the new one in one updateAliases call, so readers never see a gap. Keep the old index for a rollback window and delete it afterward.

```javascript
await client.indices.updateAliases({
  actions: [
    { remove: { index: "products-v1", alias: "products" } },
    { add: { index: "products-v2", alias: "products" } },
  ],
});
```

## 77: What is the _reindex API and what are its trade-offs compared with re-ingesting from source?

The _reindex API copies documents from one index to another inside the cluster, optionally transforming them with a script. It avoids reading the source database again and keeps the original _source, but it copies whatever is stored, so a bug in the stored data is copied too. Run it with wait_for_completion set to false and poll the task, and throttle it with requests_per_second so it does not starve live traffic.

```javascript
const { task } = await client.reindex({
  source: { index: "products-v1" },
  dest: { index: "products-v2" },
  wait_for_completion: false,
  requests_per_second: 500,
});
// later: await client.tasks.get({ task_id: task });
```

## 78: How do you design one index per tenant versus a shared index with a tenant field?

One index per tenant gives strong isolation, easy deletion, and per-tenant settings, but it costs shards and cluster state, so it suits a few hundred large tenants at most. A shared index with a tenant_id keyword field and a required filter scales to many small tenants, but needs careful filter discipline and routing by tenant to avoid noisy neighbors. Pick by tenant count, size variance, and compliance needs.

## 79: How do you implement access control so users only search documents they can see?

Store the access list on each document, either as groups or user IDs, and add a filter clause with the caller's identity to every query on the server side. Never trust a client-supplied filter. For large ACLs, a terms filter on a list of group IDs is cheaper than per-document checks, and the list must be kept in sync when permissions change.

## 80: How does document-level and field-level security work in Elasticsearch?

Elasticsearch security roles can restrict access to specific indices and, with document-level security, to a query-defined subset of documents, such as tenant equals the user's tenant. Field-level security hides selected fields from the response. These controls run in the cluster, so they are stronger than application-level filters, but they add overhead and must be tested with real roles.

## 81: How do you ship application logs into Elasticsearch with Filebeat or an OpenTelemetry collector?

Agents such as Filebeat or the OpenTelemetry Collector run on each host, tail log files or receive OTLP data, add host and service metadata, and send batches to the cluster. Use an intermediate buffer such as Kafka or a durable queue when you need to survive long outages or fan out to several consumers. Parse and enrich in the agent or an ingest pipeline, and keep the mapping for log fields consistent across services.

## 82: How do you design a log retention policy with ILM and data streams?

Write logs to a data stream per service or environment, with an index template that sets the mapping, shard count, and ILM policy. ILM rolls over on size or age, moves older backing indices to warm and cold tiers, and deletes them after the retention period. Set the retention per compliance rule rather than per convenience, and verify that deletion actually runs, since a stuck ILM policy quietly grows disk use.

## 83: How do you implement a hot-warm-cold architecture with node attributes?

Give nodes tier roles such as data_hot, data_warm, and data_cold, and let ILM move indices between tiers with its allocate or migrate actions. Hot nodes use fast SSDs and more CPU, while warm and cold nodes use larger, cheaper disks and fewer resources. Test the tier transitions in staging, because an index that cannot be allocated to its target tier will stall in its phase.

## 84: What are the frozen tier and searchable snapshots?

A searchable snapshot mounts an index directly from a snapshot repository in object storage, so data can be searched without being fully copied back to local disks. The frozen tier holds such partially mounted indices with a small local cache, which makes very old data cheap to keep. Queries on frozen data are slower and more variable, so they suit compliance or rarely used history.

## 85: How do you debug a slow query with the profile API and the slow log?

The profile option in a search request breaks down time spent per shard, per query clause, and per collector, which shows which clause is costly. The search slow log records requests over a threshold with their source, which helps you find the problem queries in production. Fix the cost you measure, such as an expensive wildcard, a script, or a large aggregation, instead of tuning hardware first.

```javascript
const res = await client.search({
  index: "products",
  profile: true,
  query: { match: { title: "running shoes" } },
});
// inspect res.profile.shards[].searches[].query for the slowest clauses
```

## 86: How do you debug a yellow cluster status?

Yellow means at least one replica shard is unassigned. Check cluster health and the allocation explain API to see why the shard cannot be placed, which is often a node that is out of disk, a replica count higher than the number of nodes, or an allocation filter that matches no node. Fix the cause, then the cluster allocates the replica on its own.

## 87: How do you handle a "too many shards" error or a cluster that is out of disk?

A shards limit error means the cluster has more shards per node than its configured ceiling, so the fix is fewer shards, through consolidation, rollover tuning, or deleting stale indices, not by raising the limit blindly. Out of disk problems need you to free space, shrink or delete old indices, or add data nodes. Both situations should trigger alerts long before they block writes.

## 88: What is the disk watermark setting, and what happens when a node crosses it?

The low watermark stops allocating new shards to a node that is above a disk usage threshold, the high watermark starts moving shards away from it, and the flood-stage watermark makes indices on that node read-only to protect the disk. Defaults are a reasonable starting point, but they should be aligned with your capacity plan, because crossing flood stage stops writes until you clear the block.

## 89: How do you monitor an Elasticsearch cluster, and which metrics matter most?

Watch cluster health, unassigned shards, JVM heap usage and garbage collection time, disk usage per node, search and indexing latency, rejected thread pool counts, and the query and indexing rates per index. Alert on sustained heap pressure, growing rejection counts, and disk trends, because those lead to outages. Use the monitoring features in Kibana or an external collector, and keep the dashboards tied to user-visible latency.

## 90: How do you handle mapping explosion?

Mapping explosion happens when documents add many unique field names, such as user IDs as keys in an object, and the mapping grows past its limit, which the index.mapping.total_fields.limit setting guards against. Fix the data model by storing dynamic keys as values in an array of key-value pairs with a flattened or keyword type, and set dynamic to strict to catch new fields early.

## 91: How do you handle a field mapping change that Elasticsearch cannot make in place?

Most changes to an existing field, such as its type, analyzer, or whether it is indexed, require a new index, because the inverted index and doc values are already written. Create a new index with the corrected mapping, reindex from the old one or the source, and move the alias. Plan mapping changes as a migration with a rollback path, not as a quick edit.

## 92: How do you size the JVM heap, and why should it be at most about half of RAM and below 32 GB?

The heap holds caches, field data, and cluster state, and the rest of RAM is used by the operating system for the file system cache, which Lucene relies on for fast reads. Set the heap to half of RAM, and keep it below about 32 GB so the JVM can use compressed object pointers. A larger heap causes longer garbage collection pauses, which look like random latency spikes.

## 93: How do you choose a refresh interval for a write-heavy index?

A longer refresh interval, such as 30 seconds or more, creates fewer and larger segments, which increases indexing throughput and reduces merge work. Choose it based on how stale the search results can be for the product. For log-style data where a few seconds of delay is fine, a longer interval is usually the right trade-off, while user-facing search that must show new items immediately needs a shorter one.

## 94: How do you use a percolator or a saved search for alerts?

The percolate query flips the usual model by storing queries as documents and checking incoming documents against them. This lets you match a new event against thousands of saved alert conditions efficiently. Use it for user-defined alerts or notifications where the event stream is large and the rules change, and keep each saved query simple, since expensive rules multiply across every incoming document.

## 95: How do you build a basic alerting system on top of Elasticsearch queries?

Run a scheduled query for each rule with a time window, compare the result count or aggregated value to a threshold, and send a notification when the condition is met and the state changes. Store the rule definitions and last-fired state in the primary database, not in the index. Use the Kibana alerting rules if they fit, or a scheduler service if you need custom routing and deduplication.

## 96: How do you handle time zones and dates in queries and mappings?

Store timestamps as the date type in UTC, and convert to the user's time zone only in the presentation layer or in range queries that explicitly set the time_zone parameter. Use the date type with an explicit format, and avoid mixing epoch values with strings in the same field. Date math such as now-1d/d rounds to the start of a day in UTC, which surprises users in other regions if you are not careful.

## 97: What is the difference between terms and match_phrase queries for user input?

A terms query matches exact tokens or keyword values and does no analysis, so it suits filters and IDs. A match_phrase query analyzes the input and requires the tokens to appear in the same order and position, so it suits quoted user searches like "running shoes". Using terms on user text on a text field silently fails, which is a common bug.

## 98: How do you handle multilingual content with multiple analyzers?

Choose a field per language, such as title_en and title_de, each with its own language analyzer, or use a single analyzer for languages that share tokenization rules, such as ICU analysis for Unicode-aware splitting. Detect the document language at ingest and route it to the right field, and search across the language fields with a multi_match query. Keep the list of supported languages explicit, because each language adds fields and index size.

## 99: How do you implement highlighting, and what is its cost?

The highlight option returns snippets with matched terms wrapped in tags, which is useful for showing users why a result matched. It runs on the returned hits only, so the cost is roughly proportional to the page size, but it can be expensive on long fields. Use the unified highlighter for most cases, limit the fragment size, and avoid highlighting very large documents when a plain snippet is enough.

## 100: How do you design an audit trail or event store on Elasticsearch, and what should not go there?

An audit trail can be stored as append-only documents in a data stream, with timestamps, actor, action, and a reference to the entity, and an ILM policy for retention. Elasticsearch is good for searching and investigating those events. It should not be the only copy of data that must be transactional, legally immutable, or used to rebuild business state, because the cluster can lose data during a misconfigured reindex or an unsafe delete.

# Advanced Questions (101-150)

## 101: Design a product search for an e-commerce site with 50 million SKUs. What is the architecture and index design?

Use an alias such as products-read that points to a versioned index, and feed it from the catalog database through an outbox and a stream consumer. Size the index for about 50 million documents with shards in the 10 to 50 GB range, and use two replicas across three availability zones for read capacity. The query layer runs a multi_match over title, brand, and attributes with boosts, applies filters for stock and region, and computes facets. A separate completion index serves autocomplete, and a function_score adds business signals such as sales rank.

## 102: Design the log analytics platform for 2 TB per day with 30-day retention. What is the architecture and sizing?

Ingest through agents into a buffer such as Kafka, then into data streams with hot, warm, and cold tiers managed by ILM. At 2 TB per day with one replica, 30 days of raw data is roughly 60 TB before compression, plus replicas and indexing overhead, so budget disk with headroom for merges and a watermark buffer. Use rollover by size around 50 GB per shard, keep the hot tier small and fast, and move older backing indices to warm and then to searchable snapshots. Load-test ingest at peak, not average, because bursts decide whether the buffer is large enough.

## 103: Design a hybrid search for a support knowledge base that mixes keyword and semantic retrieval. How does retrieval and ranking work?

Index each article in chunks, with a keyword text field and a dense vector field produced by an embedding model. A query runs a BM25 match against the text and a kNN search against the vector, each returning a candidate list. The two lists are merged with Reciprocal Rank Fusion, then optionally reranked by a cross-encoder model on the top 50 candidates. Access control and product filters are applied inside both sub-queries so that no hidden article leaks into the result.

## 104: How do you use Reciprocal Rank Fusion to combine BM25 and vector results?

RRF scores each document by summing 1 divided by (k plus its rank) across each result list, with k usually set to about 60. It needs only ranks, not comparable scores, which is why it works well when BM25 and cosine similarity are on different scales. Elasticsearch supports hybrid retrieval with RRF in its retriever syntax, so you can configure it declaratively. Tune the window size and the k value on judgments, since they change which documents survive the merge.

## 105: How do you choose between HNSW and quantized vector indexes, and what are the memory trade-offs?

HNSW is a graph-based approximate nearest neighbor index that gives high recall and low latency, but it keeps full-precision vectors and graph links in memory, so memory cost grows fast with dimensions and count. Quantized formats such as int8 scalar quantization or binary quantization cut the memory per vector by a large factor, with a small recall loss that you can offset with a rescoring step over full vectors. Choose full precision for small, high-recall needs, and quantization with rescoring for large corpora.

## 106: How do you size memory for vector search?

A rough estimate for a float32 HNSW index is the number of vectors times the dimension times 4 bytes, plus graph overhead that is often a sizable fraction again. For 10 million 768-dimension vectors at float32, the raw vectors alone are about 30 GB, so quantization or more nodes become necessary. Vectors live partly in the off-heap file cache, so the nodes need RAM beyond the JVM heap, and you should measure with a representative sample before committing to a size.

## 107: What is the role of the coordinating node, and how does a search fan out across shards?

The coordinating node receives the request, decides which shards to query, sends the request to one copy of each shard, and collects the per-shard top hits. It then merges and sorts the results, fetches the stored fields for the final page, and returns the response. Because the merge happens on one node, a query that returns many hits per shard or huge aggregations loads that coordinator, which is why dedicated coordinating nodes help under heavy search traffic.

## 108: How does Elasticsearch merge segments internally, and why does it matter for write amplification?

Each refresh writes a small immutable segment, and a background merge policy combines segments into larger ones, removing deleted documents in the process. Merging rewrites data, so every document may be copied several times over its life, which is the write amplification. High update rates and small refresh intervals create more merges, which is why the refresh interval and update frequency affect both disk I/O and CPU.

## 109: How does the Lucene segment model work with immutable segments, deletes, and soft deletes?

A Lucene segment is immutable, so an update or delete does not change the file. Instead, the document is marked as deleted in a live docs bitmap, and the new version is written into a new segment. Soft deletes keep a record of deletions for a retention period so that replicas can catch up without full copies, and merges eventually drop the deleted data. Understanding this explains why deletes do not free disk immediately and why reindexing shows temporary disk growth.

## 110: What happens during a node failure in terms of shard allocation and recovery?

When the master detects that a node has left, it marks its shards as unavailable and promotes an in-sync replica to primary for each one, which keeps the data searchable. It then allocates new replicas on the remaining nodes, which copies data from the new primaries and makes the cluster yellow until finished. Recovery speed depends on the amount of data, network bandwidth, and the recovery throttle settings, so big shards take longer to heal.

## 111: How does the cluster state work, and what is the cost of a large cluster state?

The cluster state holds the metadata for every index, mapping, template, alias, and shard assignment, and the elected master publishes changes to all nodes. Each update must be sent and applied everywhere, so a cluster with huge numbers of indices or shards has slow state updates, slow master failover, and high heap use on every node. Keeping the index and shard count modest is the main way to keep cluster state fast.

## 112: What is split brain, and how does cluster bootstrapping prevent it?

Split brain happens when a network partition leaves two groups of master-eligible nodes that each elect a master, so two clusters accept conflicting writes. Elasticsearch prevents it with a voting configuration that requires a majority of master-eligible nodes to elect a master, so a minority partition cannot make progress. Bootstrapping the cluster with the initial master nodes list is the step that sets the first voting set, and it must be done carefully for new clusters.

## 113: How do you handle a cluster-wide failure across two data centers?

Two data centers cannot give automatic failover with full consistency, because a split leaves one side without a majority of masters. A common pattern is three master-eligible nodes spread across three failure domains, with data replicated across two data centers using cross-cluster replication for a warm standby or a snapshot restored to the second region. Failover is then a controlled, manual decision with a known data loss window measured by the replication lag.

## 114: What is cross-cluster replication, and when would you use it?

Cross-cluster replication, or CCR, continuously copies an index from a leader cluster to a follower cluster by replaying the leader's operations. It gives a warm standby for disaster recovery or a local read copy in another region. It needs a stable network link and sufficient retention of operations on the leader, and a follower can be promoted to accept writes during an outage, which is a deliberate operator action.

## 115: How do you design an index lifecycle with rollover based on size rather than time, and why?

Size-based rollover keeps shards close to the target size no matter how the traffic varies, which keeps the shard count predictable and recovery times consistent. A time-based rollover can create huge shards on a traffic spike and tiny ones in a quiet night. Set max_primary_shard_size to the target shard size and keep a max_age as a backstop, so that quiet indices still roll over and move through the lifecycle.

## 116: How do you handle hot shards caused by uneven routing or a skewed key?

A hot shard appears when many documents or queries share one routing value, such as a very large tenant, so one shard takes most of the load. Fix it by splitting the large tenant across several routing keys, such as tenant plus a bucket number, and querying all of them, or by giving very large tenants their own index. Check per-shard stats after each change, since a hot shard will cap the throughput of the whole index.

## 117: What security features matter in production, such as TLS, API keys, RBAC, and field-level security?

Enable TLS for both transport between nodes and HTTP clients, and use API keys or service accounts instead of shared passwords for applications. Define roles with the least privilege needed, using index-level and field-level restrictions, and use audit logging for sensitive access. Keep the cluster off the public internet, put it behind private networking, and rotate keys on a schedule.

## 118: How do you secure Elasticsearch against injection through query builders?

Never build a query from raw user JSON or string concatenation. Map user input to fixed query shapes in your code, and validate each field name against an allowlist, since a user-controlled field can read data the query was never meant to expose. Keep script execution disabled or limited to stored scripts that you control, because scripts can run arbitrary logic on the node.

## 119: How do you encrypt data at rest and in transit?

Use TLS for transport between nodes and between clients and the cluster, with certificates managed by your CA. For data at rest, rely on disk or volume encryption provided by the cloud or the storage layer, and encrypt snapshot repositories using the object storage's encryption and access controls. Remember that encryption protects the disks and wire, but users with valid credentials still see decrypted data, so access control matters just as much.

## 120: How do you design multi-tenant isolation for search and avoid a noisy neighbor?

Combine logical isolation through tenant filters with resource isolation, for example by routing large tenants to dedicated nodes or indices and small tenants to shared ones. Enforce per-tenant rate limits and query cost limits at the API, and set circuit breakers on the cluster to stop an expensive query from taking the heap. Monitor per-tenant latency, so a single heavy customer shows up before it affects everyone.

## 121: How do you handle a schema migration of a 10 TB index with zero downtime?

Build the new index with the new mapping and shard count, backfill it from the source or reindex from the old index in throttled batches, and keep it in sync with live writes through the outbox or CDC. Validate counts, sample documents, and key query results against the old index, then switch the read alias in one step. Keep the old index for rollback, and budget disk for two copies during the migration, since the reindex can take days at that size.

## 122: How do you design a blue-green deployment of a search index with dual writes and a cutover?

Run the blue index and the green index in parallel, writing to both through the sync pipeline, while reads continue from blue. Once green is complete and verified, shift a small percentage of read traffic to green with a feature flag or a weighted client, watch the relevance and latency metrics, then move all reads to green. Keep blue writable for a rollback window, and then retire it.

## 123: How do Elasticsearch and OpenSearch differ in licensing and feature direction, and how does that affect a choice?

The two products share a history but have diverged in licensing, the feature set, and the release cadence, so a feature available in one may not exist in the other. Licensing decides whether your company can use a feature, offer the software to customers, or meet a compliance requirement, and that can matter more than performance. Check the license terms and the features you depend on, such as vector search or security, against the version you plan to run.

## 124: How do you reason about the choice between Elasticsearch, OpenSearch, and Postgres full-text search?

Postgres full-text search is attractive when the data already lives in Postgres, the corpus is moderate, and transactional consistency with the search index is important, since the index updates inside the same transaction. Elasticsearch or OpenSearch wins for large corpora, advanced relevance tuning, faceting at scale, log analytics, and vector search at scale. The decision should weigh the operational cost of a second system, the expected query load, and the team's experience, not only benchmark numbers.

## 125: How do you make a search system resilient when Elasticsearch is down?

Decide per feature whether search is critical. For a catalog page, fall back to the database with a simpler query and a limited result set, and show a notice when results are degraded. Protect the cluster and the application with timeouts, a circuit breaker that stops calls for a short window, and a cache for popular queries. Writes to the primary database should never depend on the search cluster being available, so the sync pipeline must queue and retry changes until the index recovers.

## 126: How do you handle eventual consistency between the database and the index in user-facing flows, such as read your own writes?

After a user saves a change, a search that runs immediately may not show it, because the index lags the database by a refresh and the sync pipeline. Fix it in the product layer: the write response can carry the new document, the client can merge it into the displayed results, or the query can request a refresh for that index. Show a clear state for recently edited items rather than hiding them, and measure the lag so you know how long the gap lasts.

## 127: How do you design a generation-based reindex for data that changes during the rebuild?

Write each change to both the old and the new generation, or record changes in an outbox with a version number, then replay them into the new index after the bulk copy. Use external versioning on every document so that a stale copy never overwrites a fresh one. Compare counts and checksums of a sample between generations before cutover, and only switch when the lag is near zero.

## 128: How do you design a cost-optimized cluster for logs, with cold data on object storage?

Keep the last few days on hot nodes for fast investigation, move the next weeks to warm nodes, and use searchable snapshots on object storage for long retention. Object storage is cheap per gigabyte, but queries on it are slower and read cache performance depends on the frozen tier's local cache. Use fewer replicas on cold data, since the snapshot already protects it, and measure the cost per query, not just the cost per gigabyte.

## 129: How do you use the profile API to find the expensive part of a query and fix it?

Run the query with profile enabled and sort the shards by time, then drill into the query tree to see which clause consumed the time. A common finding is a leading wildcard or regexp, a script in the scoring path, or an aggregation on a high-cardinality field. Replace the expensive clause with an indexed alternative, such as an edge n-gram field, a keyword with a filter, or a precomputed value, and profile again to confirm the change.

## 130: How do you implement autocomplete for 100 million terms with personalization?

Separate the candidate set from the ranking. Use an edge n-gram or completion index to pull the top few hundred prefix matches cheaply, then re-rank those with a personal score from the user's history stored in a fast key-value store, since per-user data in the index would explode its size. Cache the popular prefixes at the edge, keep the response payload small, and set a strict latency budget, for example under 50 milliseconds at the 99th percentile.

## 131: How do you handle heap pressure from fielddata?

Fielddata is an in-memory structure for sorting or aggregating on a text field, and it can consume a huge share of the heap if it is loaded. Avoid it by mapping the field as keyword for aggregation and sorting, and use a multi-field if you also need text search. If you must keep the old mapping, set a fielddata circuit breaker limit and review queries that sort or aggregate on analyzed text.

## 132: How do you avoid the performance trap of scripts at query time?

Painless scripts run per document in the scoring or filtering path, so a script that looks cheap becomes expensive across millions of hits. Precompute the value at index time with an ingest pipeline or the application, and store it as a numeric field. If a script is unavoidable, restrict it to the top results with rescoring, and keep the script free of allocations and loops over large arrays.

## 133: How do you design rate limiting and backpressure for the bulk ingestion path?

Put a queue between producers and the cluster, and have consumers pull at a rate they can sustain. Watch for 429 responses and rejected bulk requests, and back off with jitter when they appear, instead of retrying immediately. Keep a dead-letter queue for documents that repeatedly fail, so a single bad document does not block the whole pipeline.

## 134: How do you handle very high cardinality metrics, and why is cardinality a risk for aggregations?

High cardinality means a field has a very large number of distinct values, such as a request ID or an unbounded user ID as a dimension. It creates large numbers of buckets, which increases memory use on the coordinator and the shard, and it can inflate the mapping and the index. Keep high-cardinality values out of aggregation keys, record them as stored fields for search only, and use approximations such as cardinality for counts.

## 135: How would you design a real-time analytics dashboard from clickstream events with Elasticsearch?

Ingest events through a stream into a data stream with a time-based rollover, using a mapping with keyword dimensions and numeric measures. Build the dashboard on date histogram and terms aggregations with sensible bucket limits, and cache results for a few seconds when many users open the same view. Pre-aggregate the heaviest views with a transform or a rollup into a summary index, so the dashboard reads small documents instead of raw events.

## 136: What does a node-level failure drill look like, and what do you verify?

Pick a node in a staging or a controlled production environment, stop it, and watch cluster health, shard recovery, and the search and indexing latency during the drill. Verify that replicas are promoted, that searches still return correct counts, and that the recovery finishes within the target window. Record the findings, adjust the replica count or the recovery throttle if needed, and repeat the drill after major changes.

## 137: How do you tune thread pools and queue sizes, and when does a rejected execution appear?

Elasticsearch uses thread pools for search, write, and other work, each with a fixed size and a bounded queue. When the queue is full, new requests are rejected with a 429 error, which shows up as rejected counts in the node stats. The default sizes are tied to the number of CPUs, so raising them rarely helps and can make overload worse, and the right fix is usually fewer or lighter requests, more nodes, or client-side backoff.

## 138: How do you size a cluster by benchmarking with a representative workload?

Capture a sample of real data and real queries, including their mix and concurrency, and replay them against a cluster built from the candidate node sizes. Benchmark tools such as Rally run a standard track or a custom one, and they report indexing throughput, query latency, and resource use. Size for the peak load with headroom for growth and failures, and rerun the benchmark after each significant change in data or queries.

## 139: How do you handle geo search with geo_point and geo_shape at scale?

Map location data as geo_point for point-in-radius and bounding-box queries, which are fast, and use geo_shape for polygons, which are heavier to index and query. Filter by geo distance first, then sort by distance only on the top results, to avoid computing distances for every document. Use geo_shape for areas such as delivery zones, and keep the polygon complexity low, because complex shapes increase index size and query cost.

## 140: How do you use the machine learning anomaly detection for logs?

Elastic's machine learning features can model the normal rate or value of a metric or log field, and flag unusual deviations as anomalies with scores. They suit spikes in error rates, unusual request volumes, or rare categorization of log messages. Treat them as a signal to investigate rather than an automatic alert, and tune the detectors on known incidents, since default models can be noisy on seasonal traffic.

## 141: How do you plan a rolling upgrade and manage version compatibility?

Check the compatibility matrix and deprecation logs first, fix any deprecated settings, and take a snapshot before starting. Upgrade one node at a time, keep the cluster healthy between steps, and upgrade the clients in your applications to versions that match the cluster. Do not mix major versions in one cluster beyond what the official upgrade path allows, and test the whole path in staging with production-like data.

## 142: How do you migrate from Elasticsearch to another search engine, and how do you plan the cutover?

Map the features the application uses, such as analyzers, scoring, and aggregations, to the target engine, and find the gaps before writing code. Build the new index in parallel with dual writes or a replay from the outbox, and compare query results on a shadow read path with a sample of real traffic. Cut over behind a flag by traffic percentage, keep the old cluster available for rollback, and retire it after a stable period.

## 143: Why can you not sort on a text field, and how do you handle it?

Sorting needs one value per document, but a text field is analyzed into many tokens, and its doc values are not kept for it, so Elasticsearch rejects the sort by default. Map a keyword sub-field for sorting, and keep it short and normalized with a lowercase normalizer when case-insensitive sorting matters. Sorting on a long keyword value costs memory, so limit it to the fields that users really sort by.

## 144: How do you handle partial updates versus full re-indexing for performance?

A partial update reads the old document, merges the change, and writes a new version, so it costs about as much as a full index, plus the read. For a large document with a small change, a partial update still rewrites the whole document in the segments. Batch the changes, keep frequently updated fields in a separate small index or a join, and use full re-index when most of the document changes.

## 145: What is the cost model for a search system, in storage, compute, and replicas?

Storage depends on the raw data, the index overhead, the number of replicas, and the retention period, and it often dominates for logs. Compute depends on the query rate, the query complexity, the aggregations, and the indexing rate, and it is driven by the peak load. Replicas multiply storage and add search capacity, so the replica count is a cost and a performance setting at the same time, and the model should be checked against real usage.

## 146: Design a search-everything system across multiple sources with permissions. What is the architecture?

Connectors pull or receive change events from each source, such as the wiki, the ticket system, and the file store, and normalize them into a common document shape with a source type, a title, a body, and an ACL. An indexing pipeline chunks and enriches the content, and writes it to one index per source or one shared index with a source field, using external versioning for updates. Queries run through an API that adds the caller's ACL filter to every request, and results are merged across sources with boosts that reflect how the users work.

## 147: Design an event-sourced audit log search with immutable data and legal hold.

Write events to an append-only store as the source of truth, and index them into a data stream with a clear retention rule that is longer than the legal requirement. Legal hold means data must not be deleted, so the ILM policy must exclude held indices from the delete phase, and the hold must be recorded in the primary store. Restrict access with roles and field-level security, log every query on the audit data, and verify restores from snapshots on a schedule.

## 148: Scenario: search latency doubled after a traffic spike. What do you check?

Start with the metrics that split the problem: query rate, latency per node, thread pool rejections, JVM heap and garbage collection, and disk I/O. Check whether the latency is in the query, the fetch, or the network, using the profile API on a slow query from the slow log. Common causes are heap pressure from fielddata or aggregations, a new expensive query pattern, a hot shard, or a node that is slow because of a disk watermark. Fix the cause you measured, add capacity only after you know the bottleneck, and set alerts for the leading indicators.

## 149: Scenario: indexing lag grows during a backfill. How do you diagnose and fix it?

Check the bulk rejection count and the thread pool queues first, because a full write queue means the cluster cannot keep up. Look at refresh and merge activity, since a short refresh interval and heavy merges can take most of the I/O. Reduce the batch concurrency, raise the refresh interval during the backfill, and check the sync pipeline's consumer lag separately, since the bottleneck may be in the queue or the producer, not in Elasticsearch.

## 150: Scenario: a team proposes Elasticsearch as the system of record. What do you say?

Explain that Elasticsearch is a search engine built for eventual consistency and derived data, and that it is not designed to be the authority for transactional writes. Point out the risks: a bad reindex or an unsafe delete can lose data, the replication and recovery model trades consistency for availability, and there are no multi-document transactions for business rules. Suggest keeping the database as the source of truth, using Elasticsearch as the rebuildable read model, and asking what query or scale problem they are trying to solve so the design can address it directly.
