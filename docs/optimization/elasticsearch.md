# Elasticsearch Optimization Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Elasticsearch performance optimization: 50 easy, 50 moderate and 50 advanced. The answers target Elasticsearch 9.x and the `@elastic/elasticsearch` v9 Node.js client. Code examples use the JSON query DSL and the Node.js client, and the client methods return the response body directly.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a shard in Elasticsearch?](#1-what-is-a-shard-in-elasticsearch)
- [2: What is a replica shard and how does it affect performance?](#2-what-is-a-replica-shard-and-how-does-it-affect-performance)
- [3: What is a refresh?](#3-what-is-a-refresh)
- [4: What is the default refresh interval, and how do you change it?](#4-what-is-the-default-refresh-interval-and-how-do-you-change-it)
- [5: What is the difference between the query context and the filter context?](#5-what-is-the-difference-between-the-query-context-and-the-filter-context)
- [6: What does a bool query look like with a filter clause?](#6-what-does-a-bool-query-look-like-with-a-filter-clause)
- [7: What is the Bulk API and why should you use it?](#7-what-is-the-bulk-api-and-why-should-you-use-it)
- [8: How do you index many documents with the Node.js client?](#8-how-do-you-index-many-documents-with-the-nodejs-client)
- [9: What is the difference between a text field and a keyword field?](#9-what-is-the-difference-between-a-text-field-and-a-keyword-field)
- [10: What is dynamic mapping?](#10-what-is-dynamic-mapping)
- [11: What is the total fields limit?](#11-what-is-the-total-fields-limit)
- [12: What is index.max_result_window?](#12-what-is-indexmax_result_window)
- [13: Why does deep paging with from and size get slow?](#13-why-does-deep-paging-with-from-and-size-get-slow)
- [14: What is track_total_hits?](#14-what-is-track_total_hits)
- [15: How do you return only some fields from _source?](#15-how-do-you-return-only-some-fields-from-_source)
- [16: What is the _source field and can it be disabled?](#16-what-is-the-_source-field-and-can-it-be-disabled)
- [17: What is the node query cache?](#17-what-is-the-node-query-cache)
- [18: What is the shard request cache?](#18-what-is-the-shard-request-cache)
- [19: Which search requests does the request cache store by default?](#19-which-search-requests-does-the-request-cache-store-by-default)
- [20: What is force merge?](#20-what-is-force-merge)
- [21: How do you force merge an index with the Node.js client?](#21-how-do-you-force-merge-an-index-with-the-nodejs-client)
- [22: What is a data stream?](#22-what-is-a-data-stream)
- [23: What is index lifecycle management (ILM)?](#23-what-is-index-lifecycle-management-ilm)
- [24: What is a rollover?](#24-what-is-a-rollover)
- [25: What are data tiers?](#25-what-are-data-tiers)
- [26: What is the hot tier used for?](#26-what-is-the-hot-tier-used-for)
- [27: What is the cluster health API?](#27-what-is-the-cluster-health-api)
- [28: How do you call the cluster health API with the client?](#28-how-do-you-call-the-cluster-health-api-with-the-client)
- [29: What is the _cat API?](#29-what-is-the-_cat-api)
- [30: What is the Profile API?](#30-what-is-the-profile-api)
- [31: How do you turn on profiling for a search?](#31-how-do-you-turn-on-profiling-for-a-search)
- [32: What is the slow log?](#32-what-is-the-slow-log)
- [33: What is the explain API?](#33-what-is-the-explain-api)
- [34: What are doc values?](#34-what-are-doc-values)
- [35: What is fielddata?](#35-what-is-fielddata)
- [36: What is the difference between a primary shard and a replica?](#36-what-is-the-difference-between-a-primary-shard-and-a-replica)
- [37: Can you change the number of primary shards after an index is created?](#37-can-you-change-the-number-of-primary-shards-after-an-index-is-created)
- [38: How do you set replicas to zero during a bulk load?](#38-how-do-you-set-replicas-to-zero-during-a-bulk-load)
- [39: What is an index template?](#39-what-is-an-index-template)
- [40: What is an index alias?](#40-what-is-an-index-alias)
- [41: What is the difference between a term query and a match query?](#41-what-is-the-difference-between-a-term-query-and-a-match-query)
- [42: Why should you avoid leading wildcards in queries?](#42-why-should-you-avoid-leading-wildcards-in-queries)
- [43: What does ignore_above do on a keyword field?](#43-what-does-ignore_above-do-on-a-keyword-field)
- [44: What is the default JVM heap recommendation?](#44-what-is-the-default-jvm-heap-recommendation)
- [45: Where do you set the JVM heap size?](#45-where-do-you-set-the-jvm-heap-size)
- [46: What is the scroll API?](#46-what-is-the-scroll-api)
- [47: What is a point in time (PIT)?](#47-what-is-a-point-in-time-pit)
- [48: How do you check how many documents and bytes an index uses?](#48-how-do-you-check-how-many-documents-and-bytes-an-index-uses)
- [49: What is a circuit breaker in Elasticsearch?](#49-what-is-a-circuit-breaker-in-elasticsearch)
- [50: What is the hot threads API?](#50-what-is-the-hot-threads-api)

### Moderate Questions (51-100)

- [51: How does search_after work?](#51-how-does-search_after-work)
- [52: How do you combine search_after with a point in time?](#52-how-do-you-combine-search_after-with-a-point-in-time)
- [53: What is the _shard_doc tiebreaker?](#53-what-is-the-_shard_doc-tiebreaker)
- [54: What is the difference between a match query and a match_phrase query?](#54-what-is-the-difference-between-a-match-query-and-a-match_phrase-query)
- [55: What is multi_match and when is it slow?](#55-what-is-multi_match-and-when-is-it-slow)
- [56: What is copy_to?](#56-what-is-copy_to)
- [57: What is index sorting?](#57-what-is-index-sorting)
- [58: What is terminate_after?](#58-what-is-terminate_after)
- [59: What is a runtime field and when should you avoid it?](#59-what-is-a-runtime-field-and-when-should-you-avoid-it)
- [60: What is a keyword field with a wildcard field type?](#60-what-is-a-keyword-field-with-a-wildcard-field-type)
- [61: What is the constant_keyword field type?](#61-what-is-the-constant_keyword-field-type)
- [62: How does a terms aggregation work and what are its size and shard_size?](#62-how-does-a-terms-aggregation-work-and-what-are-its-size-and-shard_size)
- [63: How do you page through all buckets of an aggregation?](#63-how-do-you-page-through-all-buckets-of-an-aggregation)
- [64: How accurate is the cardinality aggregation?](#64-how-accurate-is-the-cardinality-aggregation)
- [65: What do eager global ordinals do?](#65-what-do-eager-global-ordinals-do)
- [66: Why are nested fields slower than object fields?](#66-why-are-nested-fields-slower-than-object-fields)
- [67: What is the flattened field type?](#67-what-is-the-flattened-field-type)
- [68: What is the parent and child join field and what does it cost?](#68-what-is-the-parent-and-child-join-field-and-what-does-it-cost)
- [69: What is an edge_ngram analyzer and why is it expensive?](#69-what-is-an-edge_ngram-analyzer-and-why-is-it-expensive)
- [70: What is search_as_you_type?](#70-what-is-search_as_you_type)
- [71: How do synonym updates affect a running cluster?](#71-how-do-synonym-updates-affect-a-running-cluster)
- [72: Why does fuzzy matching cost a lot?](#72-why-does-fuzzy-matching-cost-a-lot)
- [73: What is a function_score query and what is its cost?](#73-what-is-a-function_score-query-and-what-is-its-cost)
- [74: What is the cost of a script in a query?](#74-what-is-the-cost-of-a-script-in-a-query)
- [75: What is rescoring?](#75-what-is-rescoring)
- [76: What is the minimum_should_match setting?](#76-what-is-the-minimum_should_match-setting)
- [77: How do you make a bulk indexing job handle 429 errors?](#77-how-do-you-make-a-bulk-indexing-job-handle-429-errors)
- [78: What are good settings for flushBytes and concurrency?](#78-what-are-good-settings-for-flushbytes-and-concurrency)
- [79: What is the write thread pool?](#79-what-is-the-write-thread-pool)
- [80: What is an update by query?](#80-what-is-an-update-by-query)
- [81: Why should you use the reindex API carefully?](#81-why-should-you-use-the-reindex-api-carefully)
- [82: What is the difference between a partial update and a full document update?](#82-what-is-the-difference-between-a-partial-update-and-a-full-document-update)
- [83: What is custom routing and when does it help?](#83-what-is-custom-routing-and-when-does-it-help)
- [84: What is the preference parameter in search?](#84-what-is-the-preference-parameter-in-search)
- [85: What is adaptive replica selection?](#85-what-is-adaptive-replica-selection)
- [86: How do you move older indexes to cheaper nodes?](#86-how-do-you-move-older-indexes-to-cheaper-nodes)
- [87: What is the shrink action in ILM?](#87-what-is-the-shrink-action-in-ilm)
- [88: What is the best_compression codec?](#88-what-is-the-best_compression-codec)
- [89: What is a searchable snapshot?](#89-what-is-a-searchable-snapshot)
- [90: What is the cluster state and why does its size matter?](#90-what-is-the-cluster-state-and-why-does-its-size-matter)
- [91: What is the cost of many small shards?](#91-what-is-the-cost-of-many-small-shards)
- [92: What is the 1000 shards per node limit?](#92-what-is-the-1000-shards-per-node-limit)
- [93: What is the shard size guidance from Elastic?](#93-what-is-the-shard-size-guidance-from-elastic)
- [94: How can you tell if a query is slow because of the aggregation or the search?](#94-how-can-you-tell-if-a-query-is-slow-because-of-the-aggregation-or-the-search)
- [95: What does the search took value mean?](#95-what-does-the-search-took-value-mean)
- [96: How do you use the request cache for dashboards?](#96-how-do-you-use-the-request-cache-for-dashboards)
- [97: What are the threads and queue settings for search?](#97-what-are-the-threads-and-queue-settings-for-search)
- [98: What is the effect of a large page size on search latency?](#98-what-is-the-effect-of-a-large-page-size-on-search-latency)
- [99: Why should you avoid sorting on text fields?](#99-why-should-you-avoid-sorting-on-text-fields)
- [100: How do you check the disk watermarks?](#100-how-do-you-check-the-disk-watermarks)

### Advanced Questions (101-150)

- [101: How do segments and the merge policy affect search speed?](#101-how-do-segments-and-the-merge-policy-affect-search-speed)
- [102: What is the translog and how does it affect indexing?](#102-what-is-the-translog-and-how-does-it-affect-indexing)
- [103: What does a flush do?](#103-what-does-a-flush-do)
- [104: What is the indexing buffer and what controls it?](#104-what-is-the-indexing-buffer-and-what-controls-it)
- [105: What is the difference between query and fetch phases?](#105-what-is-the-difference-between-query-and-fetch-phases)
- [106: What is query_then_fetch versus dfs_query_then_fetch?](#106-what-is-query_then_fetch-versus-dfs_query_then_fetch)
- [107: How do dedicated coordinating nodes help?](#107-how-do-dedicated-coordinating-nodes-help)
- [108: How do you find a hot spot on one data node?](#108-how-do-you-find-a-hot-spot-on-one-data-node)
- [109: What causes a shard hot spot with custom routing?](#109-what-causes-a-shard-hot-spot-with-custom-routing)
- [110: How do you read the heap pressure signals?](#110-how-do-you-read-the-heap-pressure-signals)
- [111: What are the default circuit breaker limits?](#111-what-are-the-default-circuit-breaker-limits)
- [112: Why can a request trip the request breaker even when the heap looks free?](#112-why-can-a-request-trip-the-request-breaker-even-when-the-heap-looks-free)
- [113: What is search backpressure?](#113-what-is-search-backpressure)
- [114: What is memory locking and why use it?](#114-what-is-memory-locking-and-why-use-it)
- [115: What is the index store type and why does it matter?](#115-what-is-the-index-store-type-and-why-does-it-matter)
- [116: Why does the OS file system cache matter for search speed?](#116-why-does-the-os-file-system-cache-matter-for-search-speed)
- [117: What is the effect of the field data cache on memory?](#117-what-is-the-effect-of-the-field-data-cache-on-memory)
- [118: What is the difference between a per node and a cluster wide limit for shards?](#118-what-is-the-difference-between-a-per-node-and-a-cluster-wide-limit-for-shards)
- [119: How does ILM rollover by max_primary_shard_size help?](#119-how-does-ilm-rollover-by-max_primary_shard_size-help)
- [120: What is the difference between the hot and warm phases in ILM for read cost?](#120-what-is-the-difference-between-the-hot-and-warm-phases-in-ilm-for-read-cost)
- [121: How do you tune kNN search for recall and latency?](#121-how-do-you-tune-knn-search-for-recall-and-latency)
- [122: What do the HNSW parameters m and ef_construction control?](#122-what-do-the-hnsw-parameters-m-and-ef_construction-control)
- [123: How do you define a dense_vector field with quantization?](#123-how-do-you-define-a-dense_vector-field-with-quantization)
- [124: What is oversampling in quantized kNN?](#124-what-is-oversampling-in-quantized-knn)
- [125: How do you combine a kNN query with a filter?](#125-how-do-you-combine-a-knn-query-with-a-filter)
- [126: What is the memory cost of a vector index?](#126-what-is-the-memory-cost-of-a-vector-index)
- [127: How do you combine keyword and vector results?](#127-how-do-you-combine-keyword-and-vector-results)
- [128: What is the cost of a semantic_text field?](#128-what-is-the-cost-of-a-semantic_text-field)
- [129: What is the sparse vector field and when would you use it?](#129-what-is-the-sparse-vector-field-and-when-would-you-use-it)
- [130: How do you profile a slow ES|QL query?](#130-how-do-you-profile-a-slow-esql-query)
- [131: What is the sampler aggregation?](#131-what-is-the-sampler-aggregation)
- [132: What is the cost of significant_terms?](#132-what-is-the-cost-of-significant_terms)
- [133: What is a pipeline aggregation?](#133-what-is-a-pipeline-aggregation)
- [134: Why is a scripted metric aggregation rarely a good idea?](#134-why-is-a-scripted-metric-aggregation-rarely-a-good-idea)
- [135: What is the composite aggregation sort order and why does it matter?](#135-what-is-the-composite-aggregation-sort-order-and-why-does-it-matter)
- [136: How do you handle a spike in p99 latency on a healthy cluster?](#136-how-do-you-handle-a-spike-in-p99-latency-on-a-healthy-cluster)
- [137: How would you reduce the cost of a 5000 shard cluster?](#137-how-would-you-reduce-the-cost-of-a-5000-shard-cluster)
- [138: How do you plan a reindex of a 1 TB index with no downtime?](#138-how-do-you-plan-a-reindex-of-a-1-tb-index-with-no-downtime)
- [139: What is the best way to handle a cluster that is yellow after an upgrade?](#139-what-is-the-best-way-to-handle-a-cluster-that-is-yellow-after-an-upgrade)
- [140: How do you check why a shard is unassigned?](#140-how-do-you-check-why-a-shard-is-unassigned)
- [141: What are the risks of running search and indexing on the same nodes at scale?](#141-what-are-the-risks-of-running-search-and-indexing-on-the-same-nodes-at-scale)
- [142: What do you monitor to know when to add data nodes?](#142-what-do-you-monitor-to-know-when-to-add-data-nodes)
- [143: What is the difference between a refresh and a flush in terms of cost?](#143-what-is-the-difference-between-a-refresh-and-a-flush-in-terms-of-cost)
- [144: How does the wait_for refresh option affect throughput?](#144-how-does-the-wait_for-refresh-option-affect-throughput)
- [145: How do async search and long queries interact?](#145-how-do-async-search-and-long-queries-interact)
- [146: How do you avoid a large stored fields cost?](#146-how-do-you-avoid-a-large-stored-fields-cost)
- [147: What is the risk of a very large bulk request body?](#147-what-is-the-risk-of-a-very-large-bulk-request-body)
- [148: How do you tune the refresh interval for a high volume logging index?](#148-how-do-you-tune-the-refresh-interval-for-a-high-volume-logging-index)
- [149: What trade offs come with replacing dynamic mapping with explicit mapping in a fast moving product?](#149-what-trade-offs-come-with-replacing-dynamic-mapping-with-explicit-mapping-in-a-fast-moving-product)
- [150: How would you design a fast search for a catalog with 500 million products and frequent price changes?](#150-how-would-you-design-a-fast-search-for-a-catalog-with-500-million-products-and-frequent-price-changes)

---

# Easy Questions (1-50)

## 1: What is a shard in Elasticsearch?

An index is split into one or more shards. Each shard is a complete Lucene index that holds a subset of the documents. Shards let Elasticsearch spread data and search work across nodes. The number of primary shards is set when the index is created.

## 2: What is a replica shard and how does it affect performance?

A replica is a copy of a primary shard. Replicas let the cluster serve reads from more than one copy, which helps search throughput, and they keep data safe if a node fails. Every write goes to the primary and then to each replica, so more replicas make indexing slower and use more disk.

## 3: What is a refresh?

A refresh makes newly indexed documents visible to search. Elasticsearch does not make a document searchable until the next refresh finishes. Refreshes create new small segments, so very frequent refreshes add overhead to both indexing and merging.

## 4: What is the default refresh interval, and how do you change it?

The default `index.refresh_interval` is `1s` for most indexes. You can raise it to reduce refresh work for write-heavy workloads, or set it to `-1` during a large initial load and refresh manually afterwards. Here is an example with the Node.js client:

```javascript
await client.indices.putSettings({
  index: "products",
  settings: { refresh_interval: "30s" },
});
```

## 5: What is the difference between the query context and the filter context?

A query clause in the query context calculates a relevance score for each matching document. A filter clause in the filter context only answers yes or no, and it does not score. Filter results can be cached and reused by later requests, so put exact matches such as status, ids, dates and ranges in a `filter` clause whenever you do not need scoring.

## 6: What does a bool query look like with a filter clause?

The `bool` query combines clauses with `must`, `should`, `must_not` and `filter`. Here is a search that scores the title and filters by status:

```json
{
  "query": {
    "bool": {
      "must": [{ "match": { "title": "wireless headphones" } }],
      "filter": [
        { "term": { "status": "in_stock" } },
        { "range": { "price": { "lte": 200 } } }
      ]
    }
  }
}
```

## 7: What is the Bulk API and why should you use it?

The Bulk API sends many index, create, update or delete operations in one HTTP request. Sending one request per document adds a lot of network and thread overhead. In practice you send batches of a few megabytes each and measure the indexing rate to find the best batch size.

## 8: How do you index many documents with the Node.js client?

The client has a `helpers.bulk` method that splits a stream of documents into batches for you. It handles retries and reports how many documents failed. Here is a basic example:

```javascript
const docs = [
  { id: "1", title: "Keyboard" },
  { id: "2", title: "Mouse" },
];

const result = await client.helpers.bulk({
  datasource: docs,
  refreshOnCompletion: "products",
  onDocument(doc) {
    return [{ index: { _index: "products", _id: doc.id } }, doc];
  },
});

console.log(result.successful, result.failed);
```

## 9: What is the difference between a text field and a keyword field?

A `text` field is analyzed, so it is split into tokens for full text search. A `keyword` field is stored as one exact value, which suits sorting, aggregations and exact filters. Mapping an ID or status as `text` wastes memory and makes exact matches unreliable.

## 10: What is dynamic mapping?

Dynamic mapping lets Elasticsearch guess the field type when it first sees a value. It is convenient for prototypes, but it can create the wrong types and too many fields. In production you should define an explicit mapping and set `dynamic` to `strict` or `false` where it fits.

## 11: What is the total fields limit?

The setting `index.mapping.total_fields.limit` caps how many fields an index can hold, and the default is 1000. Each field adds to the cluster state and to memory use. Indexes that grow through dynamic mapping can hit this limit, which is a sign that the mapping needs work.

## 12: What is index.max_result_window?

It is the highest value of `from + size` that a search can return with normal paging. The default is 10000. Going past it is an error, and the fix is usually `search_after` or a point in time rather than raising the limit.

## 13: Why does deep paging with from and size get slow?

Each shard has to collect and sort `from + size` results, and the coordinating node then merges them. The cost grows with the page number, even though the client only receives a few hits. Use `search_after` with a point in time for deep pages.

## 14: What is track_total_hits?

By default Elasticsearch counts matching hits only up to 10000 and reports that the total is a lower bound. Setting `track_total_hits` to `false` skips counting, which is faster when you only need the top results. Setting it to `true` counts every match, which costs more.

## 15: How do you return only some fields from _source?

Use the `_source` option in the search body to include or exclude fields. Smaller responses take less network time and less memory on the client. Here is an example:

```json
{
  "_source": ["title", "price"],
  "query": { "match_all": {} }
}
```

## 16: What is the _source field and can it be disabled?

The `_source` field stores the original JSON of each document. You can turn it off in the mapping to save disk space, but then you cannot return the document body, reindex from it, or use some update features. Disabling it is rare and should be a deliberate choice.

## 17: What is the node query cache?

The node query cache stores the results of filter clauses as bitsets for each segment. It is shared by all shards on a node and it is only used for filter context queries. Frequently used filters on large segments get the most benefit.

## 18: What is the shard request cache?

The request cache stores the full response of a search that has `size: 0`. It is turned on by default for aggregation and count style requests, and it is cleared when the index refreshes. It works best on indexes that change slowly.

## 19: Which search requests does the request cache store by default?

Requests with `size` set to 0 are cached by default, so aggregation dashboards benefit most. You can turn it on for any search with the `request_cache` URL parameter or the client option. Searches that use the current time, such as `now`, are not cached because their results change.

## 20: What is force merge?

Force merge combines the segments of a shard into fewer segments. It can make searches faster on an index that no longer changes. It is expensive, so run it on read-only indexes, such as old logs, and never on an index that is still taking writes.

## 21: How do you force merge an index with the Node.js client?

Call the `forcemerge` method and set `max_num_segments`. Use `1` only for indexes that are no longer written to:

```javascript
await client.indices.forcemerge({
  index: "logs-2026.11.01",
  max_num_segments: 1,
});
```

## 22: What is a data stream?

A data stream is a named resource for time series data, such as logs or metrics. It creates backing indexes automatically and writes new documents to the newest one. Data streams are a good fit for append only data, and they pair well with index lifecycle management.

## 23: What is index lifecycle management (ILM)?

ILM is a policy that moves an index through phases such as hot, warm, cold, frozen and delete. Each phase can roll over the index, force merge it, move it to cheaper nodes or delete it. Automating these steps keeps the cluster from filling up with old data.

## 24: What is a rollover?

A rollover creates a new index when the current one reaches a size, age or document count. Writes then go to the new index, which keeps each index at a manageable shard size. The `rollover` action in ILM or the rollover API does this work.

## 25: What are data tiers?

Data tiers are groups of nodes with different hardware, such as `data_hot`, `data_warm`, `data_cold` and `data_frozen`. New data is written to hot nodes, which have fast SSDs. Older data moves to cheaper nodes, which can hold more data for less money.

## 26: What is the hot tier used for?

The hot tier holds the indexes that receive writes and the most frequent searches. It needs fast storage, enough CPU and enough heap for indexing and queries. Recent logs and active product catalogs usually live here.

## 27: What is the cluster health API?

The `_cluster/health` endpoint reports whether the cluster is green, yellow or red. Green means all primary and replica shards are allocated. Yellow means some replicas are missing, and red means at least one primary shard is missing.

## 28: How do you call the cluster health API with the client?

Use the `cluster.health` method:

```javascript
const health = await client.cluster.health();
console.log(health.status, health.number_of_nodes, health.unassigned_shards);
```

## 29: What is the _cat API?

The `_cat` APIs print tables of cluster information in plain text. They are useful for quick checks, such as `_cat/shards`, `_cat/indices` and `_cat/nodes`. For code, the JSON APIs are easier to read.

## 30: What is the Profile API?

The profile option shows how long each part of a query took on each shard. Set `profile: true` in the search body to get the timings. It helps you find the clause that is slow, but it adds some overhead, so do not leave it on in production.

## 31: How do you turn on profiling for a search?

Add `profile: true` to the search body and read the `profile` section in the response:

```javascript
const res = await client.search({
  index: "products",
  profile: true,
  query: { match: { title: "laptop" } },
});

console.log(res.profile.shards[0].searches[0].query);
```

## 32: What is the slow log?

The slow log records searches and indexing operations that take longer than thresholds you set. The settings are named like `index.search.slowlog.threshold.query.warn`. It is a simple way to find expensive queries in production.

## 33: What is the explain API?

The explain API shows how Elasticsearch scored one document for one query. It is useful when a result ranks lower than expected. It does not show timings, so use profile for speed issues.

## 34: What are doc values?

Doc values are a column style store on disk that Elasticsearch uses for sorting, aggregations and scripts. Most fields have doc values enabled by default. Turning them off saves disk space when you never sort or aggregate on the field.

## 35: What is fielddata?

Fielddata is an in memory structure that lets you sort or aggregate on an analyzed `text` field. It is turned off by default because it can use a lot of heap. Use a `keyword` sub field for sorting and aggregations instead.

## 36: What is the difference between a primary shard and a replica?

A primary shard receives writes first and is the source of truth for its data. A replica is a copy that can answer reads and takes over if the primary is lost. The number of primaries is fixed at creation, but the number of replicas can change at any time.

## 37: Can you change the number of primary shards after an index is created?

Not directly. You can use the split API to increase the count or the shrink API to decrease it, but both need the index to be read only first and both take time. Choosing a good shard count at creation time avoids that work.

## 38: How do you set replicas to zero during a bulk load?

Set `number_of_replicas` to `0` before the load and set it back afterwards. This avoids writing each document twice during the load. Keep in mind that a node failure during the load can lose data, so only do this when you can reload the source.

```javascript
await client.indices.putSettings({
  index: "products",
  settings: { number_of_replicas: 0 },
});
```

## 39: What is an index template?

An index template is a set of settings and mappings that Elasticsearch applies to new indexes whose names match a pattern. Templates keep mappings consistent across many indexes, such as daily log indexes. They are the place to set shard counts and lifecycle policies for new indexes.

## 40: What is an index alias?

An alias is a second name for one or more indexes. Applications can read and write through the alias, so you can swap the real index behind it without changing code. Aliases are the usual way to do zero downtime reindexing.

## 41: What is the difference between a term query and a match query?

A `term` query looks for one exact value in an indexed field, and it does not analyze the input. A `match` query analyzes the input text first, so it works on `text` fields. Use `term` on `keyword` fields and `match` on `text` fields.

## 42: Why should you avoid leading wildcards in queries?

A query like `*phone` has to check every term in the index for that field. That makes it slow on large fields. If you need suffix search, index the reversed value in a separate field or use the `wildcard` field type with care.

## 43: What does ignore_above do on a keyword field?

The `ignore_above` setting skips indexing values longer than a set length, such as 256 characters. Long values are still stored in `_source`. This protects the index from very large terms that cost memory and disk.

## 44: What is the default JVM heap recommendation?

Set the heap to about half of the RAM on the node and keep it below about 31 GB. Above that size the JVM can no longer use compressed object pointers, which wastes memory. The rest of the RAM is used by the operating system file cache, which Lucene relies on.

## 45: Where do you set the JVM heap size?

You set it in the `jvm.options` file or with the `ES_JAVA_OPTS` environment variable, using values such as `-Xms16g` and `-Xmx16g`. Set the minimum and maximum to the same value so the heap does not resize while the node runs.

## 46: What is the scroll API?

The scroll API keeps a snapshot of the search results so you can read a large set in batches. It was the standard way to export data in older versions. The current recommendation is to use a point in time with `search_after` for new code.

## 47: What is a point in time (PIT)?

A point in time is a snapshot of the index state that you can search across repeated requests. It keeps searches consistent while new documents arrive. You open one with `openPointInTime` and close it when you finish.

## 48: How do you check how many documents and bytes an index uses?

Call the `indices.stats` method or read `_cat/indices`. The stats include document counts, store size and segment counts. These numbers help you spot indexes that are too large or have too many small segments.

```javascript
const stats = await client.indices.stats({ index: "products" });
console.log(stats._all.primaries.docs.count);
console.log(stats._all.primaries.store.size_in_bytes);
```

## 49: What is a circuit breaker in Elasticsearch?

Circuit breakers stop a request before it uses more memory than the node can safely handle. A request that would go over the limit gets an error instead of crashing the node. If you see breaker errors, the fix is usually a smaller query or more heap, not a bigger breaker limit.

## 50: What is the hot threads API?

The `_nodes/hot_threads` endpoint shows which threads on a node use the most CPU at the moment you call it. It helps you find a busy query or indexing job. You should call it several times, because one snapshot can be misleading.

# Moderate Questions (51-100)

## 51: How does search_after work?

`search_after` takes the sort values of the last hit on the previous page and returns the hits that come after them. Elasticsearch does not collect and skip earlier pages, so the cost stays flat as you go deeper. Each sort must end with a unique tiebreaker, such as `_id` or a unique field, so no hit is lost or repeated.

## 52: How do you combine search_after with a point in time?

Open a PIT, then send each page with the `pit` option, the sort values from the last hit, and the same sort order. Here is a page loop with the Node.js client:

```javascript
const { id } = await client.openPointInTime({
  index: "orders",
  keep_alive: "1m",
});

let searchAfter;
do {
  const res = await client.search({
    pit: { id, keep_alive: "1m" },
    size: 500,
    sort: [{ created_at: "asc" }, { _shard_doc: "asc" }],
    search_after: searchAfter,
    query: { term: { status: "paid" } },
  });
  const hits = res.hits.hits;
  if (hits.length === 0) break;
  searchAfter = hits[hits.length - 1].sort;
  // process hits here
} while (true);

await client.closePointInTime({ id });
```

## 53: What is the _shard_doc tiebreaker?

`_shard_doc` is a sort value that Elasticsearch adds when you search with a point in time. It is unique for each document within the PIT, so it works as a tiebreaker without you choosing a field. It is the easiest choice when your data has no unique field.

## 54: What is the difference between a match query and a match_phrase query?

A `match` query matches documents that contain the analyzed terms in any order. A `match_phrase` query requires the terms to appear next to each other in the same order. Phrase queries use positions in the index, so the field must store them, which is the default for `text`.

## 55: What is multi_match and when is it slow?

`multi_match` runs the same text against several fields, and it can pick the best field score or combine them. Searching many fields, especially with fuzzy or prefix options, multiplies the work. Use boosting on a few key fields or a `copy_to` field instead of listing dozens of fields.

## 56: What is copy_to?

`copy_to` copies the values of one or more fields into another field at index time. You search the combined field in one clause instead of running many clauses. It increases index size, so use it when the search pattern is fixed.

## 57: What is index sorting?

Index sorting stores the documents of each segment in a chosen field order, set with `index.sort.field` and `index.sort.order` at creation time. Queries that sort on the same field can stop early, and range filters can skip more data. The sort must be set when the index is created.

## 58: What is terminate_after?

`terminate_after` stops collecting hits on each shard after it has counted a given number of documents. It is useful for queries where you only need a sample or an early estimate. The response is marked as terminated early, so do not use it where exact counts matter.

## 59: What is a runtime field and when should you avoid it?

A runtime field computes a value when the query runs instead of at index time. It is flexible for ad hoc fields, but it costs CPU on every search. For a field that many queries use, add a real indexed field to the mapping.

## 60: What is a keyword field with a wildcard field type?

The `wildcard` field type is built for grep style searches on large text such as log lines. It is faster than a `keyword` field for `*pattern*` queries, but it uses more disk. Use it only for the fields that need that kind of search.

## 61: What is the constant_keyword field type?

A `constant_keyword` field has one value for every document in an index, and that value is stored once. It is useful for fields such as the environment or service name in logs. It keeps the mapping explicit while costing almost no storage.

## 62: How does a terms aggregation work and what are its size and shard_size?

A `terms` aggregation returns the top buckets by document count. Each shard returns its own top buckets, which is `shard_size`, and the coordinating node merges them. The results can be approximate when a value is only in the top buckets of some shards. Raise `shard_size` for better accuracy at a higher cost.

## 63: How do you page through all buckets of an aggregation?

Use the `composite` aggregation. It returns buckets in a stable order and gives you an `after_key` to request the next page. This is the correct way to export every bucket, because `terms` only returns the top values.

## 64: How accurate is the cardinality aggregation?

`cardinality` gives an approximate distinct count using the HyperLogLog++ algorithm. The `precision_threshold` option makes counts near that value exact, but it costs memory per bucket. Values below about 3000 are usually exact, and larger counts have a small error.

## 65: What do eager global ordinals do?

Global ordinals map each keyword term to a shared number across the shards of an index. They speed up terms aggregations and sorting on keyword fields. Setting `eager_global_ordinals` to `true` builds them during refresh instead of at the first query, which moves the cost to indexing.

## 66: Why are nested fields slower than object fields?

A `nested` field stores each object as a hidden document, so each query on it joins those hidden documents to the parent. This costs more time and memory than a plain `object`. Use `nested` only when you need to match several fields within the same array item.

## 67: What is the flattened field type?

The `flattened` type stores a whole JSON object as one field, with its leaf values indexed as keywords. It keeps the number of mapped fields low when documents have many unknown keys. The trade off is that you can only do keyword style queries on its values.

## 68: What is the parent and child join field and what does it cost?

The `join` field type lets documents be parents or children of other documents in the same index. Queries that cross the relation, such as `has_child`, are much slower than normal queries. Denormalize the data when read speed matters.

## 69: What is an edge_ngram analyzer and why is it expensive?

An edge ngram analyzer stores every prefix of each token as a separate term, so it powers search as you type. It makes the index bigger and slower to write. Index the prefixes with a separate analyzer only on the field that needs autocomplete, and use a plain analyzer at search time.

## 70: What is search_as_you_type?

The `search_as_you_type` field type builds subfields for shingles and prefixes. It gives you fast autocomplete without custom analyzer setup. It costs more disk than a plain `text` field, so only use it for autocomplete fields.

## 71: How do synonym updates affect a running cluster?

Synonyms used only at search time can be reloaded with the reload search analyzers API without reindexing. Synonyms used at index time need a reindex to take effect. Keep index time analyzers stable and put frequently changed lists at search time.

## 72: Why does fuzzy matching cost a lot?

A fuzzy query compares a term with every term in the field that is within the edit distance. Fuzziness of `AUTO` keeps it reasonable for most input, but a large `max_expansions` or a short prefix length makes it slow. Limit the candidates with `prefix_length` and use it only on the fields that need typo tolerance.

## 73: What is a function_score query and what is its cost?

A `function_score` query changes the score with functions such as field value factor, decay and random. The functions run for every matching document, so complex scripts add latency. Use simple functions in the main query and keep scripts short.

## 74: What is the cost of a script in a query?

Painless scripts run for each document that reaches them. A script that reads `_source` is much slower than one that reads doc values. Move calculations into indexed fields where you can.

## 75: What is rescoring?

Rescoring runs a more expensive scoring step on only the top window of hits. For example, you can rescore the top 100 results with a phrase query. This gives better relevance than running the expensive query on every match.

## 76: What is the minimum_should_match setting?

It sets how many `should` clauses must match in a `bool` query. A high value narrows the results and can reduce scoring work. A missing setting can cause wide matches that are slow and noisy, so set it when a query has many optional terms.

## 77: How do you make a bulk indexing job handle 429 errors?

A 429 response means the node is busy. The client should back off, wait and retry the failed batch with a growing delay. The `helpers.bulk` method in the Node.js client retries 429 responses for you when you set `retries`.

```javascript
await client.helpers.bulk({
  datasource: docs,
  retries: 5,
  wait: 1000,
  flushBytes: 5 * 1024 * 1024,
  concurrency: 4,
  onDocument(doc) {
    return [{ index: { _index: "products" } }, doc];
  },
});
```

## 78: What are good settings for flushBytes and concurrency?

Start with a batch around 5 to 15 MB and a concurrency of 2 to 4, then measure. Too many parallel requests fill the write thread pool and trigger 429 errors. Watch the indexing rate and the rejected count in the node stats to tune them.

## 79: What is the write thread pool?

Each node has a fixed number of threads for bulk and index requests, with a queue behind them. When the queue fills, Elasticsearch rejects new requests with a 429 error. The `_cat/thread_pool` endpoint shows the queue sizes and rejected counts.

## 80: What is an update by query?

`update_by_query` runs an update script or a new version of the document against every match of a query. It is handy for backfills, but it can hit version conflicts and may take a long time. Set `conflicts` to `proceed` and run it with `wait_for_completion: false` for large jobs.

## 81: Why should you use the reindex API carefully?

The reindex API copies documents from one index to another, and it can run an ingest pipeline during the copy. It re-analyzes every document, so it costs the same as indexing again. Use it with a slice count to run parallel copies of a large source.

## 82: What is the difference between a partial update and a full document update?

A partial update sends only the changed fields, and Elasticsearch still rewrites the whole document internally. A full document update sends the full body. Partial updates save network time, but they do not save indexing work, so batch many changes to the same document when possible.

## 83: What is custom routing and when does it help?

Routing decides which shard a document goes to. By default it uses the document ID. If you set a routing value, such as a tenant ID, then searches that include the same routing value touch only one shard. This cuts the work for multi tenant data.

## 84: What is the preference parameter in search?

The `preference` option chooses which shard copies answer the search. Using a session string keeps a user on the same copies, which gives consistent results. It is not a speed setting by default.

## 85: What is adaptive replica selection?

Adaptive replica selection sends each search to the copy that is responding fastest, using measured queue size and response time. It is on by default in recent versions. It helps when some nodes are slow, but it does not fix an overloaded cluster.

## 86: How do you move older indexes to cheaper nodes?

Set the `_tier_preference` index setting, or let ILM's migrate action do it, so the index is allocated to the cold or warm tier. Nodes with the right `data_*` roles then store and serve the data. The index moves without downtime.

## 87: What is the shrink action in ILM?

Shrink reduces the number of primary shards of an index once it is read only. Fewer shards mean fewer segments and less overhead for old data. It needs all shard copies on one node first, so the policy sets that for you.

## 88: What is the best_compression codec?

The `index.codec` setting set to `best_compression` compresses stored fields with a stronger algorithm. It uses less disk, but it costs some CPU on reads and writes. It suits cold logs that are rarely searched.

## 89: What is a searchable snapshot?

A searchable snapshot keeps an index in a snapshot repository, such as S3, and lets you search it without restoring it to local disk. The `data_frozen` tier uses this feature. It saves cost on data that is rarely searched, but it is slower than local storage.

## 90: What is the cluster state and why does its size matter?

The cluster state holds the metadata for all indexes, mappings, templates and shard locations. Each node keeps a copy, and every change sends an update to all of them. Thousands of indexes or huge mappings slow the master node and make startup slow.

## 91: What is the cost of many small shards?

Each shard uses memory for segments, file handles and cluster state. A cluster with thousands of tiny shards is slow to recover and slow to elect a master. Merge small indexes or use rollover with a sensible size to keep the count down.

## 92: What is the 1000 shards per node limit?

The `cluster.max_shards_per_node` setting defaults to 1000 for data nodes. Going past it stops new shards from being allocated. It is a guard rail, and staying well below it leaves room for recovery and rebalancing.

## 93: What is the shard size guidance from Elastic?

Elastic's guidance is to keep shards between about 10 GB and 50 GB, and to keep each shard below about 200 million documents. Very large shards slow recovery and search, and many tiny shards add overhead. Use the size of your own data and queries to pick the number of primaries.

## 94: How can you tell if a query is slow because of the aggregation or the search?

Run the query twice, once with `size: 0` and once with the aggregations removed, and compare the took values. Then use the profile option to see which clause or aggregation takes the time. Profile output can show the slowest step per shard.

## 95: What does the search took value mean?

The `took` value in a response is the time in milliseconds that the search took on the coordinating node, including the work on each shard. It does not include network time from your client. Use it with the profile data and the slow log to find slow searches.

## 96: How do you use the request cache for dashboards?

Keep the dashboard queries at `size: 0` so the request cache can store them. Avoid `now` in the query, because the cache then never matches. Round the time range to a fixed window, such as the start of the hour, so repeated loads hit the cache.

## 97: What are the threads and queue settings for search?

The search thread pool handles query and fetch work, and its queue holds requests waiting for a thread. You can read the sizes in `_cat/thread_pool/search`. Raising the queue hides overload for a while, so fix the query or add nodes instead.

## 98: What is the effect of a large page size on search latency?

Fetching many hits means each shard sends all those documents, and the coordinating node merges them. A large `size` raises memory use and network time. Keep pages small and load more with `search_after`.

## 99: Why should you avoid sorting on text fields?

Sorting needs doc values, and `text` fields do not have them by default. Enabling fielddata on a `text` field loads all its values into heap. Sort on a `keyword` sub field instead.

## 100: How do you check the disk watermarks?

Elasticsearch stops allocating new shards to a node above the low disk watermark, and it moves shards away above the high watermark. It blocks writes at the flood stage. Watch the disk usage per node in `_cat/allocation` so you add capacity before the watermarks are reached.

# Advanced Questions (101-150)

## 101: How do segments and the merge policy affect search speed?

Each refresh writes a new immutable Lucene segment, and a search has to visit every segment of every shard. Too many small segments add per-search overhead. The background merge policy combines segments over time, and you can read the count per shard in the `_cat/segments` output or the index stats.

## 102: What is the translog and how does it affect indexing?

The translog is a write ahead log that records each operation before it is acknowledged. It lets a node recover operations that were not yet flushed to Lucene after a crash. In recent versions the default durability fsyncs the translog on each request, so setting `index.translog.durability` to `async` trades some safety for throughput.

## 103: What does a flush do?

A flush writes the in memory segments to disk and then clears the translog. It runs automatically when the translog gets large. Running manual flushes in a loop adds I/O and rarely helps, so leave it to the automatic policy.

## 104: What is the indexing buffer and what controls it?

The indexing buffer holds new documents in memory before they are written to segments. Its size is set by `indices.memory.index_buffer_size`, which defaults to 10 percent of the heap, shared across all shards on the node. A small buffer causes frequent small refreshes, and a huge one takes heap away from queries.

## 105: What is the difference between query and fetch phases?

In the query phase each shard returns only the matching doc IDs and sort values. In the fetch phase the coordinating node asks only the shards that hold the final hits for their `_source`. Large `size` values make the fetch phase expensive, so keep the page size modest.

## 106: What is query_then_fetch versus dfs_query_then_fetch?

The default `query_then_fetch` scores each shard with its own term statistics, which can skew scores when shards hold uneven data. `dfs_query_then_fetch` first collects global term frequencies, so scores are more consistent. The extra round trip costs latency, so use it only when the scores matter for a small set of queries.

## 107: How do dedicated coordinating nodes help?

A coordinating node merges results and manages the scatter and gather work for each request. Nodes with no data role can handle this without also handling disk I/O. This keeps the merge work away from data nodes that are busy with indexing and queries.

## 108: How do you find a hot spot on one data node?

Check `_cat/nodes` and `_nodes/stats` for uneven CPU, heap and queue numbers. Then use `_cat/shards` to see whether one node holds many large or busy shards. Routing skew, a heavy tenant, or an uneven shard count usually causes it, and the fix is rebalancing or a better routing key.

## 109: What causes a shard hot spot with custom routing?

A routing value with a very large share of documents, such as one big tenant, sends most of the data and queries to a single shard. That shard becomes slower than the others and limits the whole search. Split the big tenant with a composite routing key or give it its own index.

## 110: How do you read the heap pressure signals?

Watch the JVM heap used percentage in `_nodes/stats/jvm` and the old generation garbage collection times. Constant heap above about 75 percent with long old generation pauses means the node is short on memory. The fix is usually fewer shards, smaller queries, or more heap, but never a heap above about 31 GB.

## 111: What are the default circuit breaker limits?

The parent breaker watches the total memory used by all breakers and rejects work before the heap runs out. Child breakers, such as the request breaker for per request memory and the fielddata breaker, each have their own limits. You can read the current limits and trip counts in the nodes stats output. Raising a limit without more heap can cause an out of memory crash.

## 112: Why can a request trip the request breaker even when the heap looks free?

Breakers count the memory that a request will need, such as aggregation buckets, and they check it before the work begins. A large terms aggregation with many buckets can trip the request breaker while the heap is still low. Reduce bucket counts or add `size` limits to fix it.

## 113: What is search backpressure?

Search backpressure cancels the most expensive searches when a node is under heavy load, instead of letting them block the others. It looks at elapsed time, CPU time and heap usage of each task. It is a safety net, and you should still fix the queries that get cancelled.

## 114: What is memory locking and why use it?

Setting `bootstrap.memory_lock` to true asks the operating system to keep the JVM heap in RAM and out of swap. Swapping makes searches and indexing very slow and can cause cluster timeouts. Also set the file descriptor and virtual memory limits as the docs describe.

## 115: What is the index store type and why does it matter?

The `index.store.type` setting chooses how Lucene reads files, such as `mmap` or `hybridfs`. Memory mapped files let the operating system cache the index pages. Lucene depends on the file system cache, so leaving enough RAM outside the heap matters as much as the heap size.

## 116: Why does the OS file system cache matter for search speed?

Lucene reads index files through the operating system page cache, not through its own cache. If the node has less free RAM than the hot data, reads go to disk and latency rises. Keep the hot indexes inside the free RAM of each data node.

## 117: What is the effect of the field data cache on memory?

Fielddata on text fields loads every value for a field into heap on first use, and it stays there. A few sorts on a large text field can take gigabytes of heap. Use `keyword` fields or doc values for sort and aggregation work.

## 118: What is the difference between a per node and a cluster wide limit for shards?

The `cluster.max_shards_per_node` setting applies to each node, so the cluster total grows with the node count. Even under that limit, every shard adds to the cluster state that the master node manages. Monitor the shard count and the cluster state size as you add indexes.

## 119: How does ILM rollover by max_primary_shard_size help?

The rollover condition `max_primary_shard_size` rolls the index when its primary shards reach a set size. This keeps each shard in the target range even when ingest rates change. It is a better control than a document count or a fixed daily index for uneven data.

## 120: What is the difference between the hot and warm phases in ILM for read cost?

Hot nodes serve writes and frequent queries on fast storage. Warm nodes hold older data with fewer writes and cheaper disks. Force merge and shrink often run during the warm phase, after which the index stops receiving writes.

## 121: How do you tune kNN search for recall and latency?

The main knobs are `k`, `num_candidates`, the HNSW parameters `m` and `ef_construction` at index time, and the quantization type. A bigger `num_candidates` improves recall and costs more CPU. Measure recall against an exact search on a sample before changing the defaults.

## 122: What do the HNSW parameters m and ef_construction control?

`m` sets how many links each vector keeps in the HNSW graph, and `ef_construction` sets how wide the search is while building it. Higher values improve recall and raise memory use and indexing time. Changing them needs a reindex.

## 123: How do you define a dense_vector field with quantization?

Set `index_options` on the field. The `int8_hnsw` type stores each dimension as one byte, and the `bbq_hnsw` type uses binary quantization with a rescoring step. Quantized formats cut memory use a lot, so they suit large vector collections.

```json
{
  "mappings": {
    "properties": {
      "embedding": {
        "type": "dense_vector",
        "dims": 768,
        "index": true,
        "similarity": "cosine",
        "index_options": { "type": "int8_hnsw" }
      }
    }
  }
}
```

## 124: What is oversampling in quantized kNN?

Oversampling asks the quantized index for more candidates than you need, then rescores them with the full precision vectors. This recovers most of the recall lost to quantization. Check the kNN reference for your version to see how the rescore option and its oversample factor are set.

## 125: How do you combine a kNN query with a filter?

Pass the filter inside the `knn` section so Elasticsearch applies it during the graph search instead of after it. A post filter on the results can return too few hits. Restrictive filters can make the graph search slow, so newer versions use methods such as ACORN to handle them.

```javascript
const res = await client.search({
  index: "articles",
  knn: {
    field: "embedding",
    query_vector: queryVector,
    k: 10,
    num_candidates: 200,
    filter: { term: { lang: "en" } },
  },
});
```

## 126: What is the memory cost of a vector index?

HNSW graphs and raw vectors use memory outside the Java heap, so a large vector index needs RAM on the data node. The cost is roughly the number of vectors times the dimension times the bytes per value, plus the graph links. Quantization cuts this cost, and a reduced dimension count also helps.

## 127: How do you combine keyword and vector results?

Use a `retriever` with `rrf`, which is reciprocal rank fusion. Each sub retriever returns its own ranked list, and RRF merges them by rank rather than by raw score. This avoids the work of tuning score weights between BM25 and cosine values.

```json
{
  "retriever": {
    "rrf": {
      "retrievers": [
        { "standard": { "query": { "match": { "body": "garden hose" } } } },
        {
          "knn": {
            "field": "embedding",
            "query_vector": [0.1, 0.2],
            "k": 10,
            "num_candidates": 100
          }
        }
      ],
      "rank_window_size": 50,
      "rank_constant": 60
    }
  }
}
```

## 128: What is the cost of a semantic_text field?

A `semantic_text` field runs an inference model at index time and stores the resulting vectors, so writes are slower and need an inference endpoint. Queries also call the model to embed the query text. Plan for the extra latency and the model cost on both sides.

## 129: What is the sparse vector field and when would you use it?

The `sparse_vector` field stores term weights from a learned model, such as ELSER, in a form close to an inverted index. It gives semantic matching with normal term style lookups. The trade off is model inference cost at index and query time.

## 130: How do you profile a slow ES|QL query?

ES|QL queries can return a profile when the request asks for it, and the output shows the time per operator. Filter early with `WHERE` and keep the `KEEP` list short, because each extra column adds work. Check the profile before you add indexes, since a missing filter is a common cause.

## 131: What is the sampler aggregation?

The `sampler` aggregation runs its child aggregations on the top documents of a shard instead of all matches. It makes expensive aggregations such as significant terms cheaper. The results are estimates, so check that the sample is large enough for your question.

## 132: What is the cost of significant_terms?

`significant_terms` compares term frequencies in a foreground set with a background set, which is the whole index by default. Large backgrounds make it slow. Use a filter on the background or the sampler aggregation to narrow the work.

## 133: What is a pipeline aggregation?

A pipeline aggregation runs on the output of other aggregations, such as a moving average over date histogram buckets. It works on the results after collection, so it is cheap compared with the base aggregation. Check that the bucket count is small before you add one.

## 134: Why is a scripted metric aggregation rarely a good idea?

The script runs once per document on each shard, and it can build very large objects in heap. Built in aggregations are optimized in native code and are much faster. Use scripted metrics only when no built in aggregation fits.

## 135: What is the composite aggregation sort order and why does it matter?

The composite aggregation returns buckets sorted by its source keys, and it can stop early when it reaches the page size. It gives stable paging for large bucket sets. The order follows the sources you list, so put the field that matches your access pattern first.

## 136: How do you handle a spike in p99 latency on a healthy cluster?

Check whether the spike matches a slow query in the slow log, a merge or refresh burst, a garbage collection pause, or a shard relocation. Then compare the hot threads, the thread pool queues and the search took values for that time. Usually one expensive query or background task explains the spike.

## 137: How would you reduce the cost of a 5000 shard cluster?

Find the indexes with tiny shards using `_cat/shards` and merge them with reindex, shrink or by changing rollover conditions. Move older data to cheaper tiers and delete what you no longer need. Lower replicas on cold data that can be restored from snapshots.

## 138: How do you plan a reindex of a 1 TB index with no downtime?

Create the new index with the new mapping and shard count, then reindex in slices with the reindex API and a reindex task you can monitor. Write new documents to both indexes or use a pipeline while the copy runs. Switch the alias when the copy catches up, then delete the old index after checks pass.

## 139: What is the best way to handle a cluster that is yellow after an upgrade?

Yellow means some replicas are not allocated. Check the allocation explain output for the unassigned shards to see the reason, such as a node that is still starting or a disk watermark. Fix the reason and let the cluster recover, instead of forcing allocation.

## 140: How do you check why a shard is unassigned?

Call the cluster allocation explain API with the index and shard number:

```javascript
const explain = await client.cluster.allocationExplain({
  index: "orders",
  shard: 0,
  primary: false,
});

console.log(explain.allocate_explanation);
```

## 141: What are the risks of running search and indexing on the same nodes at scale?

Heavy indexing uses the write thread pool, heap for the indexing buffer and disk for merges, and these compete with queries. Latency for both rises under load. Separate hot ingest and search tiers, or use dedicated coordinating nodes, to keep them apart.

## 142: What do you monitor to know when to add data nodes?

Watch the search and write thread pool rejections, the JVM heap pressure, disk usage against the watermarks, and the query latency at the 95th and 99th percentiles. Rising rejections and heap pressure at the same time usually mean the cluster needs capacity. A single node with a problem usually means a hot spot instead.

## 143: What is the difference between a refresh and a flush in terms of cost?

A refresh builds a new segment and makes data searchable, and it costs some CPU and I/O on every run. A flush writes the segments to disk and truncates the translog, and it costs more disk I/O. Tune the refresh interval for indexing rate and let the flush run on its own schedule.

## 144: How does the wait_for refresh option affect throughput?

Setting `refresh` to `wait_for` on an index request makes the request wait until the next refresh makes the document visible. It gives read your writes behavior but slows each request. Use it for tests or rare flows, not for bulk loads.

## 145: How do async search and long queries interact?

The async search API runs a long search in the background and returns an ID you poll for results. It is useful for heavy aggregations that exceed client timeouts. It does not make the search cheaper, so tune the query first.

## 146: How do you avoid a large stored fields cost?

Each document's stored fields are read whenever a hit is returned, so large fields slow the fetch phase. Return only the fields you need with `_source` filtering or `docvalue_fields`, and keep big blobs out of the index. Store large text in an object store and index only a summary.

## 147: What is the risk of a very large bulk request body?

A single request with a huge body uses a lot of heap on the coordinating node and holds a thread for a long time. If it fails, the whole request needs a retry. Keep bulk bodies to a few megabytes and send them with a bounded concurrency.

## 148: How do you tune the refresh interval for a high volume logging index?

Set the interval to 30 seconds or more, and keep the index in the hot tier only as long as searches need it. Use the index sorting or a time based rollover to keep segments balanced. Measure the end to end lag you can accept, because a longer interval means logs appear later in searches.

## 149: What trade offs come with replacing dynamic mapping with explicit mapping in a fast moving product?

Explicit mappings catch type errors, keep the field count low and make searches predictable. They also need a change process and a reindex when the shape of the data changes. Use `dynamic: strict` in production and add a review step for new fields.

## 150: How would you design a fast search for a catalog with 500 million products and frequent price changes?

Partition products into indexes by category or region with aliases, and keep shard sizes in the 10 GB to 50 GB range. Store prices as numeric fields with doc values, use filter clauses for price and stock, and update price fields with bulk partial updates. Cache popular queries with the request cache, page with `search_after` and a point in time, and monitor the tail latency to decide when to add nodes or split an index.
