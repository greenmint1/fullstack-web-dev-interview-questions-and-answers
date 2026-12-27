# Elasticsearch and OpenSearch Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions with answers: 50 easy, 50 moderate and 50 advanced. It covers both Elasticsearch and OpenSearch, because the two share most of their history and a lot of their APIs. Where they differ, the answer says so.

The answers target Elasticsearch 9.x and OpenSearch 3.x. The Node.js examples use the official clients `@elastic/elasticsearch` (9.x) and `@opensearch-project/opensearch` (3.x). Check the release notes of the version you run, because both projects change their APIs from one release to the next.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Elasticsearch?](#1-what-is-elasticsearch)
- [2: What is OpenSearch and where did it come from?](#2-what-is-opensearch-and-where-did-it-come-from)
- [3: Is OpenSearch fully compatible with Elasticsearch?](#3-is-opensearch-fully-compatible-with-elasticsearch)
- [4: What is a document?](#4-what-is-a-document)
- [5: What is an index?](#5-what-is-an-index)
- [6: What is a mapping?](#6-what-is-a-mapping)
- [7: What is the difference between a primary shard and a replica shard?](#7-what-is-the-difference-between-a-primary-shard-and-a-replica-shard)
- [8: What is a node and what is a cluster?](#8-what-is-a-node-and-what-is-a-cluster)
- [9: What is an inverted index?](#9-what-is-an-inverted-index)
- [10: What is the difference between the text and keyword field types?](#10-what-is-the-difference-between-the-text-and-keyword-field-types)
- [11: What is an analyzer?](#11-what-is-an-analyzer)
- [12: How do you index a document with the Node.js Elasticsearch client?](#12-how-do-you-index-a-document-with-the-nodejs-elasticsearch-client)
- [13: How do you index a document with the Node.js OpenSearch client?](#13-how-do-you-index-a-document-with-the-nodejs-opensearch-client)
- [14: How do you get a document by its ID?](#14-how-do-you-get-a-document-by-its-id)
- [15: How do you run a simple full-text search in Node.js?](#15-how-do-you-run-a-simple-full-text-search-in-nodejs)
- [16: What is the Query DSL?](#16-what-is-the-query-dsl)
- [17: What are the clauses of a bool query?](#17-what-are-the-clauses-of-a-bool-query)
- [18: What is the difference between query context and filter context?](#18-what-is-the-difference-between-query-context-and-filter-context)
- [19: What is the source field in a search result?](#19-what-is-the-source-field-in-a-search-result)
- [20: What is the ID of a document?](#20-what-is-the-id-of-a-document)
- [21: Why is Elasticsearch called near real time?](#21-why-is-elasticsearch-called-near-real-time)
- [22: What is the Bulk API and why should you use it?](#22-what-is-the-bulk-api-and-why-should-you-use-it)
- [23: What is the difference between index and update?](#23-what-is-the-difference-between-index-and-update)
- [24: How do you delete documents?](#24-how-do-you-delete-documents)
- [25: How do from and size work for pagination?](#25-how-do-from-and-size-work-for-pagination)
- [26: Why is search_after better than from for deep pages?](#26-why-is-search_after-better-than-from-for-deep-pages)
- [27: What is an alias?](#27-what-is-an-alias)
- [28: What is the difference between a match query and a term query?](#28-what-is-the-difference-between-a-match-query-and-a-term-query)
- [29: How do you search for a range of values?](#29-how-do-you-search-for-a-range-of-values)
- [30: What is a multi_match query?](#30-what-is-a-multi_match-query)
- [31: How does fuzzy matching work?](#31-how-does-fuzzy-matching-work)
- [32: What is highlighting?](#32-what-is-highlighting)
- [33: How do you sort search results?](#33-how-do-you-sort-search-results)
- [34: How do you check the health of a cluster?](#34-how-do-you-check-the-health-of-a-cluster)
- [35: Why does a single-node cluster show yellow status?](#35-why-does-a-single-node-cluster-show-yellow-status)
- [36: What is an aggregation?](#36-what-is-an-aggregation)
- [37: What is the difference between a bucket aggregation and a metric aggregation?](#37-what-is-the-difference-between-a-bucket-aggregation-and-a-metric-aggregation)
- [38: What is a data stream?](#38-what-is-a-data-stream)
- [39: What is the difference between Kibana and OpenSearch Dashboards?](#39-what-is-the-difference-between-kibana-and-opensearch-dashboards)
- [40: What tools are used to send data into Elasticsearch and OpenSearch?](#40-what-tools-are-used-to-send-data-into-elasticsearch-and-opensearch)
- [41: Which ports does Elasticsearch use?](#41-which-ports-does-elasticsearch-use)
- [42: How do you connect the Node.js client to a cluster with several nodes?](#42-how-do-you-connect-the-nodejs-client-to-a-cluster-with-several-nodes)
- [43: What does the hits.total value look like?](#43-what-does-the-hitstotal-value-look-like)
- [44: What is a snapshot?](#44-what-is-a-snapshot)
- [45: What is an index template?](#45-what-is-an-index-template)
- [46: How does document versioning work?](#46-how-does-document-versioning-work)
- [47: What does the dynamic mapping setting do?](#47-what-does-the-dynamic-mapping-setting-do)
- [48: How do you check the version of the server from Node.js?](#48-how-do-you-check-the-version-of-the-server-from-nodejs)
- [49: What is the cat API?](#49-what-is-the-cat-api)
- [50: What are the main differences between Elasticsearch and OpenSearch?](#50-what-are-the-main-differences-between-elasticsearch-and-opensearch)

### Moderate Questions (51-100)

- [51: How do you add a field to an existing mapping?](#51-how-do-you-add-a-field-to-an-existing-mapping)
- [52: What are multi-fields?](#52-what-are-multi-fields)
- [53: How do you choose the number of primary shards?](#53-how-do-you-choose-the-number-of-primary-shards)
- [54: What is oversharding and why is it a problem?](#54-what-is-oversharding-and-why-is-it-a-problem)
- [55: How do you change the number of replicas?](#55-how-do-you-change-the-number-of-replicas)
- [56: What are the split and shrink APIs for?](#56-what-are-the-split-and-shrink-apis-for)
- [57: How do you reindex data in Node.js?](#57-how-do-you-reindex-data-in-nodejs)
- [58: How do you reindex with no downtime?](#58-how-do-you-reindex-with-no-downtime)
- [59: How do you bulk index a large dataset with the Elasticsearch client?](#59-how-do-you-bulk-index-a-large-dataset-with-the-elasticsearch-client)
- [60: How do you handle partial failures in a bulk request?](#60-how-do-you-handle-partial-failures-in-a-bulk-request)
- [61: How do you update a document with a script?](#61-how-do-you-update-a-document-with-a-script)
- [62: What is an upsert?](#62-what-is-an-upsert)
- [63: When should you use refresh: true?](#63-when-should-you-use-refresh-true)
- [64: What is the match_phrase query?](#64-what-is-the-match_phrase-query)
- [65: What do boosts do?](#65-what-do-boosts-do)
- [66: What is a function_score query?](#66-what-is-a-function_score-query)
- [67: What is the difference between a query filter and a post_filter?](#67-what-is-the-difference-between-a-query-filter-and-a-post_filter)
- [68: How do you paginate through all results with a point in time?](#68-how-do-you-paginate-through-all-results-with-a-point-in-time)
- [69: Why is the scroll API discouraged now?](#69-why-is-the-scroll-api-discouraged-now)
- [70: How do you build autocomplete?](#70-how-do-you-build-autocomplete)
- [71: How do you add synonyms?](#71-how-do-you-add-synonyms)
- [72: What does a stemmer do?](#72-what-does-a-stemmer-do)
- [73: How do you make an exact, case-insensitive keyword match?](#73-how-do-you-make-an-exact-case-insensitive-keyword-match)
- [74: Why do date fields cause problems?](#74-why-do-date-fields-cause-problems)
- [75: What is a mapping explosion?](#75-what-is-a-mapping-explosion)
- [76: How do you create a composable index template with component templates?](#76-how-do-you-create-a-composable-index-template-with-component-templates)
- [77: What is index lifecycle management?](#77-what-is-index-lifecycle-management)
- [78: How does rollover work?](#78-how-does-rollover-work)
- [79: How do roles and users work in Elasticsearch and OpenSearch?](#79-how-do-roles-and-users-work-in-elasticsearch-and-opensearch)
- [80: How do you do a vector search in Elasticsearch?](#80-how-do-you-do-a-vector-search-in-elasticsearch)
- [81: How do you do a vector search in OpenSearch?](#81-how-do-you-do-a-vector-search-in-opensearch)
- [82: What is hybrid search?](#82-what-is-hybrid-search)
- [83: What is reciprocal rank fusion?](#83-what-is-reciprocal-rank-fusion)
- [84: How do you debug a slow search?](#84-how-do-you-debug-a-slow-search)
- [85: What does the explain API do?](#85-what-does-the-explain-api-do)
- [86: What is the analyze API for?](#86-what-is-the-analyze-api-for)
- [87: How do you find out why a shard is unassigned?](#87-how-do-you-find-out-why-a-shard-is-unassigned)
- [88: How much heap memory should a node have?](#88-how-much-heap-memory-should-a-node-have)
- [89: What are circuit breakers?](#89-what-are-circuit-breakers)
- [90: What are data tiers?](#90-what-are-data-tiers)
- [91: What is cross-cluster search?](#91-what-is-cross-cluster-search)
- [92: What retry and timeout options does the Node.js Elasticsearch client have?](#92-what-retry-and-timeout-options-does-the-nodejs-elasticsearch-client-have)
- [93: How do you check that the Node.js client can reach the cluster?](#93-how-do-you-check-that-the-nodejs-client-can-reach-the-cluster)
- [94: How do you trust a self-signed certificate in the Node.js client?](#94-how-do-you-trust-a-self-signed-certificate-in-the-nodejs-client)
- [95: What is the difference between must and filter for scoring?](#95-what-is-the-difference-between-must-and-filter-for-scoring)
- [96: What causes a mapper_parsing_exception?](#96-what-causes-a-mapper_parsing_exception)
- [97: What is the max result window error?](#97-what-is-the-max-result-window-error)
- [98: Can you change a field type after the index is created?](#98-can-you-change-a-field-type-after-the-index-is-created)
- [99: When should you not use Elasticsearch as your main database?](#99-when-should-you-not-use-elasticsearch-as-your-main-database)
- [100: How do you keep a search index in sync with the primary database?](#100-how-do-you-keep-a-search-index-in-sync-with-the-primary-database)

### Advanced Questions (101-150)

- [101: How does a write reach disk in Elasticsearch?](#101-how-does-a-write-reach-disk-in-elasticsearch)
- [102: What are Lucene segments and why do they get merged?](#102-what-are-lucene-segments-and-why-do-they-get-merged)
- [103: What is force merge and when should you use it?](#103-what-is-force-merge-and-when-should-you-use-it)
- [104: How does the cluster decide where to put a shard?](#104-how-does-the-cluster-decide-where-to-put-a-shard)
- [105: What are disk watermarks?](#105-what-are-disk-watermarks)
- [106: What is the master node and why do you need three of them?](#106-what-is-the-master-node-and-why-do-you-need-three-of-them)
- [107: How does modern Elasticsearch prevent split brain?](#107-how-does-modern-elasticsearch-prevent-split-brain)
- [108: How do you size a cluster?](#108-how-do-you-size-a-cluster)
- [109: How does BM25 scoring work?](#109-how-does-bm25-scoring-work)
- [110: How does track_total_hits affect performance?](#110-how-does-track_total_hits-affect-performance)
- [111: Why are leading wildcard queries expensive?](#111-why-are-leading-wildcard-queries-expensive)
- [112: What are doc values and why are they used?](#112-what-are-doc-values-and-why-are-they-used)
- [113: What is fielddata and why is it disabled on text?](#113-what-is-fielddata-and-why-is-it-disabled-on-text)
- [114: What are global ordinals?](#114-what-are-global-ordinals)
- [115: What is index sorting?](#115-what-is-index-sorting)
- [116: How do rolling upgrades work?](#116-how-do-rolling-upgrades-work)
- [117: How do you handle multi-tenancy?](#117-how-do-you-handle-multi-tenancy)
- [118: How do you set up time-based indices with rollover in Node.js?](#118-how-do-you-set-up-time-based-indices-with-rollover-in-nodejs)
- [119: What is an ingest pipeline?](#119-what-is-an-ingest-pipeline)
- [120: How do you handle out-of-order updates from a source system?](#120-how-do-you-handle-out-of-order-updates-from-a-source-system)
- [121: How does sniffing work in the Node.js Elasticsearch client?](#121-how-does-sniffing-work-in-the-nodejs-elasticsearch-client)
- [122: What is a search thread pool rejection?](#122-what-is-a-search-thread-pool-rejection)
- [123: How do you investigate high CPU on a node?](#123-how-do-you-investigate-high-cpu-on-a-node)
- [124: How does the request cache work?](#124-how-does-the-request-cache-work)
- [125: How does the Node.js client handle retries for writes?](#125-how-does-the-nodejs-client-handle-retries-for-writes)
- [126: How does security work in Elasticsearch and OpenSearch?](#126-how-does-security-work-in-elasticsearch-and-opensearch)
- [127: What is the difference between the k-NN engines in OpenSearch?](#127-what-is-the-difference-between-the-k-nn-engines-in-opensearch)
- [128: What is quantization for vector search?](#128-what-is-quantization-for-vector-search)
- [129: What do m and ef_construction do in HNSW?](#129-what-do-m-and-ef_construction-do-in-hnsw)
- [130: How do you run a filtered kNN search?](#130-how-do-you-run-a-filtered-knn-search)
- [131: How would you design a log pipeline for about 1 TB of logs per day?](#131-how-would-you-design-a-log-pipeline-for-about-1-tb-of-logs-per-day)
- [132: How would you design product search for an online store?](#132-how-would-you-design-product-search-for-an-online-store)
- [133: Query latency jumped after a deploy. What do you check?](#133-query-latency-jumped-after-a-deploy-what-do-you-check)
- [134: The cluster status turned red after a node was lost. What now?](#134-the-cluster-status-turned-red-after-a-node-was-lost-what-now)
- [135: You need to change the type of a field on 500 million documents. How do you do it?](#135-you-need-to-change-the-type-of-a-field-on-500-million-documents-how-do-you-do-it)
- [136: What causes hot shards and how do you fix them?](#136-what-causes-hot-shards-and-how-do-you-fix-them)
- [137: What is custom routing and what are its risks?](#137-what-is-custom-routing-and-what-are-its-risks)
- [138: How do you debug an ILM or ISM policy that is stuck?](#138-how-do-you-debug-an-ilm-or-ism-policy-that-is-stuck)
- [139: What is the difference between the Elasticsearch and OpenSearch license models?](#139-what-is-the-difference-between-the-elasticsearch-and-opensearch-license-models)
- [140: How do you run Elasticsearch or OpenSearch on Kubernetes?](#140-how-do-you-run-elasticsearch-or-opensearch-on-kubernetes)
- [141: How do you measure search relevance?](#141-how-do-you-measure-search-relevance)
- [142: How does the Node.js client handle the OpenSearch request body for search?](#142-how-does-the-nodejs-client-handle-the-opensearch-request-body-for-search)
- [143: How do you connect the OpenSearch Node.js client to Amazon OpenSearch Service with SigV4?](#143-how-do-you-connect-the-opensearch-nodejs-client-to-amazon-opensearch-service-with-sigv4)
- [144: What is the difference between Amazon OpenSearch Service and Amazon OpenSearch Serverless?](#144-what-is-the-difference-between-amazon-opensearch-service-and-amazon-opensearch-serverless)
- [145: How do you upgrade the Node.js client from an old major version?](#145-how-do-you-upgrade-the-nodejs-client-from-an-old-major-version)
- [146: How do you handle deep sorting over many shards?](#146-how-do-you-handle-deep-sorting-over-many-shards)
- [147: What is the dfs_query_then_fetch search type?](#147-what-is-the-dfs_query_then_fetch-search-type)
- [148: What are the trade-offs between object, nested and flattened fields?](#148-what-are-the-trade-offs-between-object-nested-and-flattened-fields)
- [149: How do you store old data cheaply but keep it searchable?](#149-how-do-you-store-old-data-cheaply-but-keep-it-searchable)
- [150: What should you check before you choose Elasticsearch or OpenSearch for a new project?](#150-what-should-you-check-before-you-choose-elasticsearch-or-opensearch-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is Elasticsearch?

Elasticsearch is a distributed search and analytics engine. It stores JSON documents and lets you search them in near real time. It is built on Apache Lucene and written in Java. Teams use it for site search, log analysis, metrics and application search.

## 2: What is OpenSearch and where did it come from?

OpenSearch is a search and analytics engine that was forked from Elasticsearch 7.10.2 and Kibana 7.10.2. Amazon started it in 2021, after Elastic changed the license of its products. OpenSearch is licensed under Apache 2.0 and is now governed by the OpenSearch Software Foundation under the Linux Foundation.

## 3: Is OpenSearch fully compatible with Elasticsearch?

No. The two were compatible at the point of the fork, which was 7.10.2. Since then they have added different features and changed their APIs in different ways. Most core search and index calls still look alike, so many apps can move from one to the other with some changes. Clients are not interchangeable, though. The `@elastic/elasticsearch` and `@opensearch-project/opensearch` packages each talk to their own server.

## 4: What is a document?

A document is the basic unit of data in Elasticsearch and OpenSearch. It is a JSON object, for example a product or a log line. You store documents in an index and search for them with queries.

```json
{
  "name": "Blue mug",
  "price": 9.5,
  "tags": ["kitchen", "ceramic"]
}
```

## 5: What is an index?

An index is a collection of documents that are stored and searched together. It is a logical name, like `products` or `logs-2026.12.09`. An index is not the same as a database index in SQL. Each index is split into shards, and the shards are spread across the nodes in the cluster.

## 6: What is a mapping?

A mapping defines the fields of the documents in an index. It sets the data type of each field and how the field is indexed. If you do not set a mapping, Elasticsearch and OpenSearch guess the types from the first document they see. This is called dynamic mapping.

```js
await client.indices.create({
  index: "products",
  mappings: {
    properties: {
      name: { type: "text" },
      price: { type: "double" },
      tags: { type: "keyword" },
    },
  },
});
```

## 7: What is the difference between a primary shard and a replica shard?

A primary shard holds part of the data in an index. A replica shard is a copy of a primary shard. Replicas keep the data safe if a node fails, and they can also serve search requests. The number of primary shards is fixed when the index is created. The number of replicas can be changed at any time.

## 8: What is a node and what is a cluster?

A node is one running server instance of Elasticsearch or OpenSearch. A cluster is a group of nodes that work together and share the same cluster name. The nodes share the data, the shards and the cluster state. You can send a request to any node, and that node routes the work to the right place.

## 9: What is an inverted index?

An inverted index is the data structure that makes full-text search fast. It maps each word, called a term, to the list of documents that contain it. When you search for a word, the engine looks up the term and gets the matching documents right away. It does not scan every document.

## 10: What is the difference between the text and keyword field types?

A `text` field is analyzed. It is split into terms, and the terms are lowercased and often stemmed. You use it for full-text search. A `keyword` field is stored as one exact value. You use it for filters, sorting, aggregations and exact matches such as IDs, status codes and tags.

## 11: What is an analyzer?

An analyzer turns text into terms for the inverted index. It has three parts. Character filters change the raw text, the tokenizer splits the text into tokens, and token filters change the tokens, for example by lowercasing them or removing stop words. The same analyzer should be used at index time and at search time.

```js
await client.indices.create({
  index: "articles",
  settings: {
    analysis: {
      analyzer: {
        my_english: {
          type: "custom",
          tokenizer: "standard",
          filter: ["lowercase", "english_stop", "porter_stem"],
        },
      },
      filter: {
        english_stop: { type: "stop", stopwords: "_english_" },
      },
    },
  },
  mappings: {
    properties: {
      body: { type: "text", analyzer: "my_english" },
    },
  },
});
```

## 12: How do you index a document with the Node.js Elasticsearch client?

Call `client.index()` with the index name, an optional `id` and the `document`. If you leave out the `id`, Elasticsearch creates one for you.

```js
const { Client } = require("@elastic/elasticsearch");

const client = new Client({
  node: "https://localhost:9200",
  auth: { apiKey: process.env.ES_API_KEY },
});

const res = await client.index({
  index: "products",
  id: "1",
  document: { name: "Blue mug", price: 9.5 },
});

console.log(res.result); // "created" or "updated"
```

## 13: How do you index a document with the Node.js OpenSearch client?

The OpenSearch client uses the older `body` parameter for the document. The response is an object that has a `body` property. Read the result from `res.body`.

```js
const fs = require("fs");
const { Client } = require("@opensearch-project/opensearch");

const client = new Client({
  node: "https://localhost:9200",
  auth: { username: "admin", password: process.env.OS_PASSWORD },
  ssl: { ca: fs.readFileSync("./root-ca.pem") },
});

const res = await client.index({
  index: "products",
  id: "1",
  body: { name: "Blue mug", price: 9.5 },
  refresh: true,
});

console.log(res.body.result); // "created" or "updated"
```

## 14: How do you get a document by its ID?

Use the get API with the index name and the ID. The Elasticsearch client returns the stored JSON in `_source`. Use the `get` call and not `search` when you know the ID, because it is faster and simpler.

```js
const res = await client.get({ index: "products", id: "1" });
console.log(res._source); // { name: 'Blue mug', price: 9.5 }
```

## 15: How do you run a simple full-text search in Node.js?

Call `search` with a `query` object. A `match` query runs the query text through the field's analyzer, so `mug` will match `Blue mug`.

```js
const res = await client.search({
  index: "products",
  query: {
    match: { name: "mug" },
  },
});

for (const hit of res.hits.hits) {
  console.log(hit._id, hit._score, hit._source.name);
}
```

## 16: What is the Query DSL?

The Query DSL is the JSON language used to write searches in Elasticsearch and OpenSearch. A query can be a single clause, like `match` or `term`, or a `bool` query that combines several clauses. Many examples in this file use the DSL, so it is worth learning its main parts.

## 17: What are the clauses of a bool query?

A `bool` query has four clauses. `must` means the document has to match and it affects the score. `filter` means the document has to match, but it does not affect the score, and results can be cached. `should` adds to the score when it matches. `must_not` excludes matching documents.

```js
const res = await client.search({
  index: "products",
  query: {
    bool: {
      must: [{ match: { name: "mug" } }],
      filter: [{ range: { price: { lte: 20 } } }],
      must_not: [{ term: { color: "red" } }],
    },
  },
});
```

## 18: What is the difference between query context and filter context?

In query context, the engine asks how well a document matches, and it calculates a relevance score. In filter context, the engine only asks yes or no. Filters are faster, and their results can be cached. Use filter context for exact conditions like a status, a date range or a category.

## 19: What is the source field in a search result?

`_source` is the original JSON that you sent when you indexed the document. It is stored as it was sent. Search results return it by default. You can limit the fields it returns with the `_source` option, and you can turn it off, but turning it off means you cannot reindex from that index.

## 20: What is the ID of a document?

The `_id` is the unique ID of a document within an index. You can set it yourself, or Elasticsearch generates a random string. Setting your own ID is useful when your source database already has an ID, because re-indexing the same ID updates the document instead of creating a duplicate.

## 21: Why is Elasticsearch called near real time?

A new document is not searchable right away. The engine writes it to a new in-memory segment, and that segment becomes searchable after a refresh. By default a refresh runs about once per second. That delay is why the search is called near real time, not real time.

## 22: What is the Bulk API and why should you use it?

The Bulk API sends many index, update or delete operations in one request. It is much faster than sending one request per document, because it cuts the network round trips and the overhead per request. Each line of the bulk body is one operation.

```js
const operations = docs.flatMap((doc) => [
  { index: { _index: "products", _id: doc.id } },
  doc,
]);

const res = await client.bulk({ operations });

if (res.errors) {
  // At least one operation failed. Check res.items for details.
}
```

## 23: What is the difference between index and update?

An index call on an existing ID replaces the whole document. An update call changes only the fields you send. Under the hood, Elasticsearch reads the old document, merges your changes and writes a new one. Documents are never changed in place, so an update still creates a new version of the document.

```js
await client.update({
  index: "products",
  id: "1",
  doc: { price: 8.99 },
});
```

## 24: How do you delete documents?

Use `delete` to remove one document by its ID. Use `deleteByQuery` to remove every document that matches a query. Deleted documents are marked as deleted first and are removed from disk later, during a segment merge.

```js
await client.delete({ index: "products", id: "1" });

await client.deleteByQuery({
  index: "products",
  query: { range: { price: { lt: 1 } } },
});
```

## 25: How do from and size work for pagination?

`from` is the number of hits to skip, and `size` is the number of hits to return. Page 3 with 10 hits per page is `from: 20, size: 10`. By default, `from + size` cannot be larger than 10,000, which is set by `index.max_result_window`. For deeper pages, use `search_after` or a point in time.

```js
const res = await client.search({
  index: "products",
  from: 20,
  size: 10,
  query: { match_all: {} },
});
```

## 26: Why is search_after better than from for deep pages?

`from` makes the server collect and sort all the skipped hits, so deep pages get slower and cost more memory. `search_after` takes the sort values of the last hit on the previous page and starts after them. The cost stays about the same on every page. It needs a sort that gives a stable order, so add a unique field as a tiebreaker.

```js
const res = await client.search({
  index: "products",
  size: 10,
  sort: [{ price: "asc" }, { _id: "asc" }],
  search_after: [9.5, "1"], // sort values of the last hit on the previous page
});
```

## 27: What is an alias?

An alias is another name for one or more indices. Apps search and write through the alias, so you can switch the real index behind it without changing the app. This makes zero-downtime reindexing possible. You can also use a filtered alias to show only some documents to a user.

## 28: What is the difference between a match query and a term query?

A `match` query analyzes the search text first, so it works on `text` fields. A `term` query looks for the exact value you give, with no analysis. Use `term` on `keyword` fields and numbers, and use `match` on `text` fields. A `term` query for `Blue mug` on a `text` field will often find nothing, because the stored terms are lowercase words.

```js
await client.search({
  index: "products",
  query: { term: { status: "active" } },
});
```

## 29: How do you search for a range of values?

Use a `range` query with operators like `gte`, `gt`, `lte` and `lt`. It works for numbers, dates and keyword ranges. For dates you can use date math like `now-7d/d`.

```js
const res = await client.search({
  index: "orders",
  query: {
    range: {
      created_at: { gte: "now-7d/d", lt: "now/d" },
    },
  },
});
```

## 30: What is a multi_match query?

A `multi_match` query runs the same search text across several fields at once. You can boost a field with the caret operator, so a match in the title counts more than a match in the body.

```js
await client.search({
  index: "articles",
  query: {
    multi_match: {
      query: "running shoes",
      fields: ["title^3", "description", "tags"],
    },
  },
});
```

## 31: How does fuzzy matching work?

A fuzzy query matches terms that are close to the search term, measured in edit distance. The `fuzziness` option sets how many edits are allowed. With `AUTO`, words of 1 or 2 characters allow no typos, words of 3 to 5 characters allow one, and longer words allow two. Fuzzy queries catch typos, but they are more expensive than exact queries.

```js
await client.search({
  index: "products",
  query: {
    match: { name: { query: "mgu", fuzziness: "AUTO" } },
  },
});
```

## 32: What is highlighting?

Highlighting returns short snippets of the text with the matching words marked. Apps use it to show the user why a result matched. You ask for it with a `highlight` section in the search body. The default tags are `<em>` and `</em>`.

```js
const res = await client.search({
  index: "articles",
  query: { match: { body: "vector search" } },
  highlight: { fields: { body: {} } },
});

console.log(res.hits.hits[0].highlight.body);
```

## 33: How do you sort search results?

Use the `sort` option with a field and a direction. When you sort by a field, the relevance score is not used unless you add `_score` to the sort list. The sort field should be a `keyword`, number or date field. Sorting a `text` field is not allowed by default.

```js
await client.search({
  index: "products",
  query: { match_all: {} },
  sort: [{ price: "asc" }, { _score: "desc" }],
});
```

## 34: How do you check the health of a cluster?

Use the cluster health API. It returns a status of `green`, `yellow` or `red`. Green means all primary and replica shards are assigned. Yellow means all primary shards are assigned, but some replicas are not. Red means some primary shards are not available, so some data cannot be searched.

```js
const health = await client.cluster.health();
console.log(health.status); // "green", "yellow" or "red"
```

## 35: Why does a single-node cluster show yellow status?

Replica shards cannot be placed on the same node as their primary shard. On a single node, the replicas stay unassigned, and the health is yellow. For a development setup, you can set `number_of_replicas` to `0` on the index. Production clusters should have at least three nodes.

## 36: What is an aggregation?

An aggregation groups and summarizes the matching documents. It works like `GROUP BY` and the aggregate functions in SQL. You can count documents per category, get the average price, or build a histogram of dates. Aggregations run in the same request as the search.

```js
const res = await client.search({
  index: "products",
  size: 0,
  aggs: {
    by_category: {
      terms: { field: "category" },
    },
    avg_price: {
      avg: { field: "price" },
    },
  },
});

console.log(res.aggregations.by_category.buckets);
```

## 37: What is the difference between a bucket aggregation and a metric aggregation?

A bucket aggregation groups documents into buckets, like `terms`, `date_histogram` or `range`. A metric aggregation calculates a number from the documents in a bucket, like `avg`, `sum`, `min`, `max` or `cardinality`. You often nest a metric inside a bucket to get a number for each group.

## 38: What is a data stream?

A data stream is a named set of time-based indices for append-only data, like logs or metrics. You write to the stream name, and the stream sends the data to its current backing index. Each backing index is a hidden index that is created by rollover. Data streams are a good fit for log and metric data, but not for data that you update often.

## 39: What is the difference between Kibana and OpenSearch Dashboards?

Kibana is the visualization and management UI for Elasticsearch. OpenSearch Dashboards is the UI for OpenSearch. They started from the same code, so they look alike. The two have different plugins and features now, and the newest versions of each have moved in their own directions.

## 40: What tools are used to send data into Elasticsearch and OpenSearch?

Elastic has Beats, Elastic Agent and Logstash. OpenSearch works well with Logstash, Fluent Bit, and its own Data Prepper. Both projects accept data from custom code too, which is often the simplest choice for a Node.js app. Many teams also use an ingest pipeline inside the cluster to clean up the data.

## 41: Which ports does Elasticsearch use?

Elasticsearch uses port 9200 for the HTTP REST API. It uses port 9300 for node-to-node communication, which is called the transport layer. OpenSearch also uses 9200 for HTTP and 9300 for transport, so the defaults are the same in both.

## 42: How do you connect the Node.js client to a cluster with several nodes?

Pass an array of node URLs to the client. The client sends requests to the nodes in turn, and it skips nodes that do not respond. You can also pass a `cloud` option when you use Elastic Cloud.

```js
const client = new Client({
  node: [
    "https://es-1.example.com:9200",
    "https://es-2.example.com:9200",
    "https://es-3.example.com:9200",
  ],
  auth: { apiKey: process.env.ES_API_KEY },
});
```

## 43: What does the hits.total value look like?

In recent versions, `hits.total` is an object with a `value` and a `relation`. The relation is `eq` when the count is exact, and `gte` when the real count is larger than the count returned. For performance, the engine stops counting at 10,000 by default. Set `track_total_hits: true` to get the exact count.

```js
const res = await client.search({
  index: "products",
  track_total_hits: true,
  query: { match_all: {} },
});

console.log(res.hits.total); // { value: 4213, relation: 'eq' }
```

## 44: What is a snapshot?

A snapshot is a backup of one or more indices. It is stored in a snapshot repository, such as a shared file system or an object store like Amazon S3. Snapshots are incremental, so each one only stores the data that changed since the last snapshot. You restore an index from a snapshot when data is lost.

## 45: What is an index template?

An index template sets the settings and mappings for new indices whose names match a pattern. You create the template once, and each new index that matches it gets the same mapping. Composable templates are the current form. They also use component templates, which are reusable building blocks.

```js
await client.indices.putIndexTemplate({
  name: "logs-template",
  index_patterns: ["logs-*"],
  template: {
    settings: { number_of_shards: 1 },
    mappings: {
      properties: {
        message: { type: "text" },
        level: { type: "keyword" },
      },
    },
  },
});
```

## 46: How does document versioning work?

Each time a document changes, its `_version` number goes up by one. You can use this for optimistic concurrency. Send `if_seq_no` and `if_primary_term` with an update, and the write fails if another write happened first. The engine returns a 409 conflict error in that case, and the app can read the document again and retry.

## 47: What does the dynamic mapping setting do?

The `dynamic` setting decides what happens when a document has a field that is not in the mapping. `true` adds the new field to the mapping. `false` keeps the field in `_source` but does not index it. `strict` rejects the whole document. Use `strict` in production so that typos in field names are caught early.

## 48: How do you check the version of the server from Node.js?

Call the info API. It returns the cluster name, the node name and the version number of the server. Use it at startup to check that your app talks to the expected version of the server.

```js
const info = await client.info();
console.log(info.version.number);
```

## 49: What is the cat API?

The cat API returns human-readable tables about the cluster, like the list of indices, the shard layout or the node memory use. It is meant for people at a terminal. For code, use the normal JSON APIs. You can add `?v` to a cat call from the command line to get column headers.

```sh
curl -s 'https://localhost:9200/_cat/indices?v'
```

## 50: What are the main differences between Elasticsearch and OpenSearch?

Both have the same core search features, like Lucene, the Query DSL, aggregations and shards. The biggest differences are the license, the feature set and the APIs around them. OpenSearch is Apache 2.0 and has a free security plugin, alerting, and its own SQL and PPL query languages. Elasticsearch has ES|QL, Elastic Agent and an ILM feature for index lifecycle. Elasticsearch uses ILM for lifecycle and OpenSearch uses ISM. Their Node.js clients are also different packages with different options, like `document` in Elastic and `body` in OpenSearch.

# Moderate Questions (51-100)

## 51: How do you add a field to an existing mapping?

You can add new fields to an existing mapping with the put mapping API. You cannot change the type of a field that already exists, and you cannot change its analyzer in most cases. To change those, create a new index with the new mapping and reindex the data into it.

```js
await client.indices.putMapping({
  index: "products",
  properties: {
    brand: { type: "keyword" },
  },
});
```

## 52: What are multi-fields?

A multi-field lets you index the same value in more than one way. For example, a `title` field can be `text` for full-text search and also have a `keyword` sub-field for sorting and exact matches. The sub-field is named with `fields`, and you query it with the dot path, like `title.raw`.

```js
const mappings = {
  properties: {
    title: {
      type: "text",
      fields: {
        raw: { type: "keyword" },
      },
    },
  },
};
```

## 53: How do you choose the number of primary shards?

Pick the number based on the amount of data and how you will grow. Many teams aim for shards of roughly 10 to 50 GB each, but the right size depends on the workload. You cannot change the number of primary shards later without a split, shrink or reindex. Start with a number that fits your data for the next year or so, and do not guess high.

## 54: What is oversharding and why is it a problem?

Oversharding means having many small shards. Each shard uses heap memory and CPU for its own segments, caches and metadata. A cluster with thousands of tiny shards can slow down, and the master node has to track all the shards in the cluster state. Fewer, larger shards are usually better, up to the size limits your workload allows.

## 55: How do you change the number of replicas?

Update the `number_of_replicas` setting on the index. This is a dynamic setting, so you can change it on a live index. Adding replicas costs disk space and extra work for writes, but it adds read capacity and failover.

```js
await client.indices.putSettings({
  index: "products",
  settings: { number_of_replicas: 2 },
});
```

## 56: What are the split and shrink APIs for?

Split and shrink change the number of primary shards of an existing index. Shrink lowers the count, and split raises it. Both need the index to be read-only first, and both create a new index. They are useful when you started with too few or too many shards, and a full reindex is too slow.

## 57: How do you reindex data in Node.js?

Use the reindex API. It copies documents from a source index to a destination index on the server, so the data does not travel through your app. For big jobs, set `wait_for_completion` to `false`. The call then returns a task ID, which you can use to check progress.

```js
const { task } = await client.reindex({
  source: { index: "products_v1" },
  dest: { index: "products_v2" },
  wait_for_completion: false,
});

const status = await client.tasks.get({ task_id: task });
console.log(status.completed, status.task.status);
```

## 58: How do you reindex with no downtime?

Create the new index with the new mapping, and reindex the old data into it. Keep writing new documents to the old index while the copy runs. When the copy is done, use an alias to switch reads and writes to the new index in one atomic call. Then delete the old index. A small gap can still exist, so either copy the late writes or write to both indices for a while.

```js
await client.indices.updateAliases({
  actions: [
    { remove: { index: "products_v1", alias: "products" } },
    { add: { index: "products_v2", alias: "products" } },
  ],
});
```

## 59: How do you bulk index a large dataset with the Elasticsearch client?

The `helpers.bulk` function in `@elastic/elasticsearch` takes a data source, builds the bulk requests, and retries failed batches. It sends the data in batches by size with `flushBytes`, and it runs several batches at once with `concurrency`. It is simpler and safer than building the bulk body by hand.

```js
const result = await client.helpers.bulk({
  datasource: products, // an array or an async iterable
  onDocument(doc) {
    return { index: { _index: "products", _id: doc.id } };
  },
  flushBytes: 5 * 1024 * 1024,
  concurrency: 4,
  refreshOnCompletion: "products",
});

console.log(result.successful, result.failed);
```

## 60: How do you handle partial failures in a bulk request?

A bulk request returns HTTP 200 even when some items fail. Check the top-level `errors` flag, then loop over `items` to find the failed ones. Each item has its own status code and error. Retry the failed documents only, and log the rest, so that one bad document does not stop the whole batch.

```js
const res = await client.bulk({ operations });

if (res.errors) {
  const failed = res.items
    .map((item, i) => ({ item: item.index, doc: docs[i] }))
    .filter((x) => x.item && x.item.error);

  console.log(`${failed.length} documents failed`);
}
```

## 61: How do you update a document with a script?

Use a Painless script for updates that depend on the current value of the document. Painless is the scripting language used by both Elasticsearch and OpenSearch. Pass the parameters in `params`, and not in the script source, so the script can be cached and reused.

```js
await client.update({
  index: "products",
  id: "1",
  script: {
    source: "ctx._source.views += params.n",
    params: { n: 1 },
  },
});
```

## 62: What is an upsert?

An upsert updates a document if it exists and creates it if it does not. Use `doc_as_upsert` to say that the `doc` should be used as the new document when none exists. Or use `upsert` to give a different document for the create case, which is useful with scripts.

```js
await client.update({
  index: "products",
  id: "sku-42",
  doc: { price: 12 },
  doc_as_upsert: true,
});
```

## 63: When should you use refresh: true?

`refresh: true` makes a write visible to search right away. It is useful in tests, where you write a document and search for it on the next line. In production it is costly, because each refresh creates a new segment. Use `refresh: 'wait_for'` if you need to wait for visibility without forcing a refresh.

## 64: What is the match_phrase query?

A `match_phrase` query finds documents where the terms appear in the same order and next to each other. The `slop` option allows a number of positions between the terms. Use it for exact phrases like product names, where `running shoes` should not match `shoes for running`.

```js
await client.search({
  index: "products",
  query: {
    match_phrase: {
      name: { query: "running shoes", slop: 1 },
    },
  },
});
```

## 65: What do boosts do?

A boost gives a field or a query more weight in the relevance score. A title match can count three times as much as a body match. Boosts are set with the caret syntax in `multi_match` or with a `boost` option in a single query. Boosts tune the ranking, and they do not filter results.

## 66: What is a function_score query?

A `function_score` query changes the score of a query with extra functions. You can boost by a numeric field with `field_value_factor`, favor recent documents with a decay function, or add a random score. It is the usual tool for ranking products by popularity, freshness or distance.

```js
await client.search({
  index: "articles",
  query: {
    function_score: {
      query: { match: { body: "search" } },
      functions: [
        {
          field_value_factor: {
            field: "views",
            modifier: "log1p",
            missing: 1,
          },
        },
      ],
      boost_mode: "multiply",
    },
  },
});
```

## 67: What is the difference between a query filter and a post_filter?

A `query` filter, like one in a `bool.filter` clause, limits the results and the aggregations. A `post_filter` only limits the hits. Aggregations still see the full set of matching documents. Use `post_filter` for faceted search when the counts for the other facets should not change after a user picks one.

## 68: How do you paginate through all results with a point in time?

Open a point in time (PIT). It holds a consistent view of the index for a set time, so the pages do not shift when documents change. Then use `search_after` with a stable sort and close the PIT when done.

```js
const pit = await client.openPointInTime({
  index: "products",
  keep_alive: "1m",
});

let searchAfter;
for (;;) {
  const res = await client.search({
    pit: { id: pit.id, keep_alive: "1m" },
    size: 100,
    sort: [{ price: "asc" }],
    ...(searchAfter ? { search_after: searchAfter } : {}),
  });

  if (res.hits.hits.length === 0) break;
  // process res.hits.hits here
  searchAfter = res.hits.hits.at(-1).sort;
}

await client.closePointInTime({ id: pit.id });
```

## 69: Why is the scroll API discouraged now?

The scroll API keeps a snapshot open on the server for a set time, and it uses a lot of resources for long-running exports. The docs now recommend point in time with `search_after` for most cases. Scroll is still available, but use it only for old code that already depends on it.

## 70: How do you build autocomplete?

There are several ways. A `search_as_you_type` field works well for simple prefix matching. An `edge_ngram` analyzer splits each word into prefixes at index time. The `completion` suggester is fast, but it is a separate feature with its own data structure. Pick one based on how much data you have and how fresh the suggestions need to be.

```js
await client.indices.create({
  index: "cities",
  settings: {
    analysis: {
      analyzer: {
        prefix_index: {
          type: "custom",
          tokenizer: "standard",
          filter: ["lowercase", "prefix_filter"],
        },
      },
      filter: {
        prefix_filter: { type: "edge_ngram", min_gram: 2, max_gram: 10 },
      },
    },
  },
  mappings: {
    properties: {
      name: {
        type: "text",
        analyzer: "prefix_index",
        search_analyzer: "standard",
      },
    },
  },
});
```

## 71: How do you add synonyms?

Add a `synonym_graph` token filter with the synonyms list, and use it in a search analyzer. Using it only at search time avoids reindexing when the list changes. The synonym filter should come after the lowercase filter, so that it matches the normalized terms.

```js
await client.indices.create({
  index: "products",
  settings: {
    analysis: {
      filter: {
        my_synonyms: {
          type: "synonym_graph",
          synonyms: ["sneakers, trainers", "tv, television"],
        },
      },
      analyzer: {
        search_syn: {
          type: "custom",
          tokenizer: "standard",
          filter: ["lowercase", "my_synonyms"],
        },
      },
    },
  },
});
```

## 72: What does a stemmer do?

A stemmer reduces words to a base form, so `running`, `runs` and `ran` can match the same term. Stemming makes search recall higher, but it can also match words that do not mean the same thing. The `english` analyzer includes stemming, and the `porter_stem` filter does the work.

## 73: How do you make an exact, case-insensitive keyword match?

Use a `normalizer` on a `keyword` field. A normalizer is like an analyzer, but it outputs one token, so you can lowercase the value and still use it for exact matches, sorting and aggregations.

```js
await client.indices.create({
  index: "users",
  settings: {
    analysis: {
      normalizer: {
        lower_norm: {
          type: "custom",
          filter: ["lowercase"],
        },
      },
    },
  },
  mappings: {
    properties: {
      email: { type: "keyword", normalizer: "lower_norm" },
    },
  },
});
```

## 74: Why do date fields cause problems?

Dates often fail because the format in the data does not match the mapping. The default format accepts ISO 8601 and epoch milliseconds, but not formats like `12/09/2026`. Time zones are another source of bugs. Set the `format` option in the mapping, and send dates in ISO 8601 with a time zone offset when you can.

## 75: What is a mapping explosion?

A mapping explosion happens when the number of fields keeps growing. This often comes from dynamic keys, like user IDs or product attributes used as field names. Each field adds to the cluster state and makes the mapping slower. The `index.mapping.total_fields.limit` setting caps the number of fields, and `dynamic: strict` stops new fields from appearing. For arbitrary keys, use a `flattened` field or a nested list of key-value pairs.

## 76: How do you create a composable index template with component templates?

Put shared settings and mappings in component templates, then combine them in an index template. This keeps the common parts in one place. Each component template is created with `putComponentTemplate`, and the index template lists them in `composed_of`.

```js
await client.cluster.putComponentTemplate({
  name: "common-timestamps",
  template: {
    mappings: {
      properties: { "@timestamp": { type: "date" } },
    },
  },
});

await client.indices.putIndexTemplate({
  name: "app-logs",
  index_patterns: ["app-logs-*"],
  composed_of: ["common-timestamps"],
  priority: 200,
  template: {
    mappings: {
      properties: { level: { type: "keyword" } },
    },
  },
});
```

## 77: What is index lifecycle management?

Index lifecycle management moves an index through phases, such as hot, warm, cold, frozen and delete, based on age or size. In Elasticsearch this is ILM. A typical policy keeps new data on fast nodes, moves old data to cheaper nodes, and deletes it after a set time. OpenSearch has the same idea under the name ISM, Index State Management.

```js
await client.ilm.putLifecycle({
  name: "logs-policy",
  policy: {
    phases: {
      hot: {
        actions: {
          rollover: { max_age: "7d", max_primary_shard_size: "50gb" },
        },
      },
      delete: {
        min_age: "90d",
        actions: { delete: {} },
      },
    },
  },
});
```

## 78: How does rollover work?

Rollover creates a new index and moves the write alias or data stream to it when a condition is met. The conditions can be the age of the index, its document count, or its size. Rollover is how time-based data gets its new indices without manual work. The old index stays and is handled by lifecycle rules.

## 79: How do roles and users work in Elasticsearch and OpenSearch?

Both use role-based access control. A role lists the cluster and index privileges, like `read` or `write` on a set of index names. A user gets one or more roles. Elasticsearch has its own security features in the Elastic Stack, while OpenSearch has the Security plugin. The names and the setup steps differ, so check the docs for the version you run.

## 80: How do you do a vector search in Elasticsearch?

Map the vector field as `dense_vector`, with the number of dimensions and a similarity. Then send a top-level `knn` option with the query vector. The `k` value is the number of results. `num_candidates` is how many candidates each shard looks at, and a bigger value gives better recall with more cost.

```js
await client.indices.create({
  index: "docs",
  mappings: {
    properties: {
      text: { type: "text" },
      embedding: {
        type: "dense_vector",
        dims: 384,
        index: true,
        similarity: "cosine",
      },
    },
  },
});

const res = await client.search({
  index: "docs",
  knn: {
    field: "embedding",
    query_vector: queryVector, // array of 384 numbers
    k: 10,
    num_candidates: 100,
  },
});
```

## 81: How do you do a vector search in OpenSearch?

OpenSearch uses a `knn_vector` field in the mapping, and the k-NN plugin must be enabled in the index settings. The method block sets the algorithm, which is usually HNSW, and the distance type. The query goes in a `knn` clause with the field name, the vector and `k`.

```js
await client.indices.create({
  index: "docs",
  body: {
    settings: { "index.knn": true },
    mappings: {
      properties: {
        embedding: {
          type: "knn_vector",
          dimension: 384,
          method: { name: "hnsw", space_type: "cosinesimil", engine: "lucene" },
        },
      },
    },
  },
});

const { body } = await client.search({
  index: "docs",
  body: {
    size: 10,
    query: { knn: { embedding: { vector: queryVector, k: 10 } } },
  },
});
```

## 82: What is hybrid search?

Hybrid search combines keyword search, like BM25, with vector search. Keyword search is good at exact words and product codes, and vector search is good at meaning. You run both and merge the two result lists into one ranking. Elasticsearch uses the `rrf` retriever for this. OpenSearch uses a search pipeline with a normalization processor.

## 83: What is reciprocal rank fusion?

Reciprocal rank fusion, or RRF, merges several ranked lists without needing their scores to be on the same scale. Each document gets a score of `1 / (k + rank)` in each list, and the scores are added. The `k` constant is usually around 60. RRF is simple and works well as a default for hybrid search.

## 84: How do you debug a slow search?

Start with the `profile` option. It shows the time spent in each query component on each shard. Then check whether the query uses filters or scoring, whether it sorts or aggregates on large text fields, and whether the index has too many shards. Slow log settings can also record queries over a time limit.

```js
const res = await client.search({
  index: "products",
  profile: true,
  query: { match: { name: "mug" } },
});

console.log(res.profile.shards[0].searches[0].query);
```

## 85: What does the explain API do?

The explain API tells you why one document does or does not match a query, and how its score was calculated. You give the index, the document ID and the query. It is useful when a result is missing or ranked too low, and you need to see the scoring details.

```js
const res = await client.explain({
  index: "products",
  id: "1",
  query: { match: { name: "mug" } },
});

console.log(res.matched, res.explanation.value);
```

## 86: What is the analyze API for?

The analyze API shows the tokens that an analyzer makes from a text. Use it to check how a word is split and lowercased, and why a search does or does not match. It is the fastest way to debug an analyzer that gives surprising results.

```js
const res = await client.indices.analyze({
  index: "articles",
  analyzer: "my_english",
  text: "The Runners were running",
});

console.log(res.tokens.map((t) => t.token));
```

## 87: How do you find out why a shard is unassigned?

Use the cluster allocation explain API. It explains for one shard why it is not assigned, and which rule blocks it. Common reasons are not enough disk space, a node that is full of shards, or a replica that cannot go on the same node as its primary. The result tells you which setting to change.

```js
const res = await client.cluster.allocationExplain({
  index: "products",
  shard: 0,
  primary: false,
});

console.log(res.allocate_explanation);
```

## 88: How much heap memory should a node have?

The JVM heap should be set to about half of the RAM on the machine, and the rest is left for the operating system and the Lucene file cache. Keep the heap below about 30 GB, because above that size the JVM uses larger object pointers, and you get less memory for the same data. Set the minimum and maximum heap to the same value.

## 89: What are circuit breakers?

Circuit breakers are limits that stop a request before it uses too much memory. When a request would go above a limit, the node rejects it with a circuit breaker error. This protects the node from running out of heap. If you see these errors often, look for large aggregations, deep pagination or big bulk requests.

## 90: What are data tiers?

Data tiers group nodes by how fast and expensive they are. Hot nodes handle new writes and frequent searches. Warm nodes hold older data that is searched less often. Cold and frozen tiers hold data that is rarely searched, often using searchable snapshots. The data tier roles are set in the node settings, and lifecycle policies move indices between tiers.

## 91: What is cross-cluster search?

Cross-cluster search lets one cluster search indices on another cluster. You use the remote cluster name as a prefix on the index name, like `eu-west:logs-*`. The local cluster sends the request and merges the results. It is useful for data that stays in different regions or teams, but it adds network delay.

```js
const res = await client.search({
  index: "eu-west:logs-*,logs-*",
  query: { match: { level: "error" } },
});
```

## 92: What retry and timeout options does the Node.js Elasticsearch client have?

The client has `maxRetries`, which is how many times a failed request is retried, and `requestTimeout`, which is the time to wait for one request. It retries on connection errors and on some status codes. Set these values when you create the client, and keep the timeout lower than the timeout of your own web request.

```js
const client = new Client({
  node: "https://localhost:9200",
  auth: { apiKey: process.env.ES_API_KEY },
  maxRetries: 3,
  requestTimeout: 10000,
});
```

## 93: How do you check that the Node.js client can reach the cluster?

Call `client.ping()`. It returns `true` when the cluster answers and throws or returns `false` when it does not. Run it at startup or in a health check endpoint, so you know early when the connection is broken.

```js
const ok = await client.ping();
console.log(ok ? "Cluster is up" : "Cluster is down");
```

## 94: How do you trust a self-signed certificate in the Node.js client?

In `@elastic/elasticsearch`, use the `tls` option and pass the CA certificate. In `@opensearch-project/opensearch`, the same option is called `ssl`. Avoid turning off certificate checks with `rejectUnauthorized: false` in production, because that allows man-in-the-middle attacks.

```js
const fs = require("fs");

const esClient = new Client({
  node: "https://localhost:9200",
  auth: { apiKey: process.env.ES_API_KEY },
  tls: { ca: fs.readFileSync("./ca.crt") },
});
```

## 95: What is the difference between must and filter for scoring?

Both must match, but `must` adds to the relevance score and `filter` does not. Use `filter` for yes or no conditions, like a category or a date range. Use `must` for the text the user typed, where the score matters. Filters are also cached more often, so using them where you can makes queries faster.

## 96: What causes a mapper_parsing_exception?

This error means a document does not match the field types in the mapping. A common case is a string sent to a numeric field, or a date in a format the mapping does not accept. The error message names the field and the value. Fix the data, or change the mapping if the type is wrong.

## 97: What is the max result window error?

This error means a search asks for `from + size` above `index.max_result_window`, which is 10,000 by default. Do not raise the limit to get around it. Use `search_after` with a point in time for deep pages, or reconsider the UI, because users rarely page past the first few pages.

## 98: Can you change a field type after the index is created?

No. You cannot change the type of an existing field in place, because the data is already indexed with the old type. Create a new index with the correct mapping and reindex the data into it. Use an alias so that the app does not have to change its index name.

## 99: When should you not use Elasticsearch as your main database?

Elasticsearch is not a good main database for data that needs strong transactions. Writes are near real time, and there is no multi-document transaction across indices. It is best kept as a search index that is filled from the real database. If the source data is lost, you need a way to rebuild the index from the source.

## 100: How do you keep a search index in sync with the primary database?

The usual pattern is to write to the database first, then send an update to the search index. For reliability, use an outbox table or change data capture, so that changes are not lost when a request fails. Make the index writes idempotent. Use the database ID as the document ID, and send the version number so that old updates cannot overwrite new ones.

# Advanced Questions (101-150)

## 101: How does a write reach disk in Elasticsearch?

A write goes to an in-memory buffer and is added to the translog, which is a write-ahead log on disk. The translog is synced according to the durability settings. A refresh turns the buffer into a new searchable Lucene segment. A flush writes the segments to disk and trims the translog. This split is why search is near real time and writes are still durable after a crash.

## 102: What are Lucene segments and why do they get merged?

Lucene segments are immutable. Each refresh creates a new small segment, and deletes are marked in a separate file, not removed from the segment. Over time, the number of segments grows and searches get slower. A background merge policy combines small segments into larger ones and drops the deleted documents during the merge.

## 103: What is force merge and when should you use it?

Force merge merges segments down to a set number, and it removes deleted documents. It is expensive, and it blocks the shards while it runs. Use it only on indices that no longer get writes, such as old daily logs, where it can cut the number of segments and speed up searches. Do not run it on an active index.

```js
await client.indices.forcemerge({
  index: "logs-2026.11.01",
  max_num_segments: 1,
});
```

## 104: How does the cluster decide where to put a shard?

The master node runs the allocator. It uses allocation deciders, which are rules that check each candidate node. The rules cover disk space, shard count per node, awareness attributes like zones, and filters. The allocator picks a node that passes every rule and keeps the load balanced. Replicas are placed on a different node from their primary.

## 105: What are disk watermarks?

Disk watermarks are thresholds for how full a node's disk can get. The low watermark stops new shards from going to the node. The high watermark moves shards off the node. The flood stage makes indices read-only when the disk is nearly full. The default values are about 85, 90 and 95 percent. You can set them as percentages or as absolute sizes.

## 106: What is the master node and why do you need three of them?

The master node manages the cluster state. This includes the list of indices, the mappings and the shard locations. Master-eligible nodes elect one active master through a voting configuration. Three master-eligible nodes give a majority that survives the loss of one node. Dedicated master nodes keep the control work apart from search and indexing load.

## 107: How does modern Elasticsearch prevent split brain?

Older versions used the `discovery.zen.minimum_master_nodes` setting to avoid two masters. Modern versions use a voting configuration that the cluster manages itself. A new master needs votes from a majority of the voting nodes. This stops two groups of nodes from each electing their own master during a network split.

## 108: How do you size a cluster?

Start from the data volume, the number of replicas and the growth rate. Then look at the query load, the indexing rate and the cost of the heaviest queries. Keep the heap, CPU and disk for each node in a range that the workload can use. The most reliable way to size is a benchmark with real data and real queries. Elastic provides Rally for that, and OpenSearch provides OpenSearch Benchmark.

## 109: How does BM25 scoring work?

BM25 is the default similarity in Elasticsearch and OpenSearch. It scores a term higher when the term appears often in a document, and lower when the term is common across all documents. It also normalizes by document length, so a short field with the term scores higher. The `k1` and `b` parameters tune how much term frequency and length matter.

```js
await client.indices.create({
  index: "articles",
  settings: {
    index: {
      similarity: {
        tuned_bm25: { type: "BM25", k1: 1.2, b: 0.75 },
      },
    },
  },
  mappings: {
    properties: {
      body: { type: "text", similarity: "tuned_bm25" },
    },
  },
});
```

## 110: How does track_total_hits affect performance?

Counting every matching document means the engine must visit them all, which costs time on large indices. By default the count stops at 10,000. Setting `track_total_hits` to `true` gives an exact count and can slow the query a lot. Set it to a number for a custom limit, and turn it off when the UI only needs the top results.

## 111: Why are leading wildcard queries expensive?

A query like `*shoe` cannot use the sorted order of the terms in the inverted index, so the engine has to check many terms. Leading wildcards and regular expressions can be very slow on big fields. Use an `edge_ngram` analyzer, a `wildcard` field type, or a `search_as_you_type` field for prefix and suffix matching.

## 112: What are doc values and why are they used?

Doc values are a column-oriented store on disk, built at index time. They are used for sorting, aggregations and scripts on `keyword`, numeric, date and boolean fields. They keep the heap free, because the data is read from the disk cache and not loaded into memory. Most fields have doc values turned on by default.

## 113: What is fielddata and why is it disabled on text?

Fielddata loads the terms of a `text` field into the heap, so the field can be sorted or aggregated. It is very memory hungry. Because of that, it is disabled by default. The fix is a `keyword` sub-field, which uses doc values instead.

## 114: What are global ordinals?

Global ordinals map each term of a `keyword` field to a number that is the same across all shards. A terms aggregation can then count by number, which is much faster than comparing strings. The data is built once per refresh on the first aggregation, so it adds some cost after a refresh.

## 115: What is index sorting?

Index sorting stores the documents of a new index in a sorted order on each shard. You set it with `index.sort.field` when the index is created. It helps when queries often sort on the same field and stop early, and it can speed up range queries. It must be set at creation time, and it adds a small cost to writes.

```js
await client.indices.create({
  index: "events",
  settings: {
    index: {
      sort: { field: ["timestamp"], order: ["desc"] },
    },
  },
  mappings: {
    properties: { timestamp: { type: "date" } },
  },
});
```

## 116: How do rolling upgrades work?

A rolling upgrade updates one node at a time, so the cluster stays up. Before you start, take a snapshot and check the deprecation log. Disable shard allocation for a short time, stop a node, upgrade it, start it, and wait for the cluster to go green before you go on. Replicas keep the data available during each step. Some major version jumps need a full restart or a reindex, so check the upgrade guide first.

## 117: How do you handle multi-tenancy?

There are three common patterns. One is an index per tenant, which gives strong isolation but creates many shards. Another is a shared index with a tenant field and a filtered alias for each tenant, which is cheap but needs care. A third is document-level security, which both products support with roles. Pick the pattern based on the number of tenants and how strict the isolation must be.

## 118: How do you set up time-based indices with rollover in Node.js?

Create an index with a write alias that has `is_write_index` set, then call `rollover` with the conditions. Most teams do this from a scheduled job or through ILM. A data stream is simpler, because the rollover happens inside the stream.

```js
await client.indices.create({
  index: "logs-000001",
  aliases: {
    "logs-write": { is_write_index: true },
  },
});

const res = await client.indices.rollover({
  alias: "logs-write",
  conditions: { max_age: "1d", max_primary_shard_size: "30gb" },
});

console.log(res.rolled_over, res.new_index);
```

## 119: What is an ingest pipeline?

An ingest pipeline runs processors on each document before it is indexed. Processors can set fields, parse dates, split strings, drop fields or call a script. Pipelines are good for small transforms close to the data. Heavy enrichment is better in a stream processor like Logstash or Data Prepper, because pipeline work takes CPU from the indexing nodes.

```js
await client.ingest.putPipeline({
  id: "add-timestamp",
  processors: [
    { set: { field: "ingested_at", value: "{{_ingest.timestamp}}" } },
    { lowercase: { field: "level" } },
  ],
});

await client.index({
  index: "logs",
  pipeline: "add-timestamp",
  document: { level: "ERROR", message: "disk full" },
});
```

## 120: How do you handle out-of-order updates from a source system?

Use external versioning. The version number comes from the source, like an update timestamp or a row version. With `version_type: 'external'`, Elasticsearch accepts a write only when its version is higher than the stored one. An older event is rejected with a conflict, and the newer data stays in place. Use `external_gte` if the same version can be sent twice.

```js
await client.index({
  index: "products",
  id: "sku-42",
  version: 1718000000123,
  version_type: "external",
  document: { name: "Blue mug", price: 9.5 },
});
```

## 121: How does sniffing work in the Node.js Elasticsearch client?

Sniffing asks the cluster for its list of nodes and uses that list for future requests. It helps when nodes are added or removed often. The client has sniff options such as `sniffOnStart` and `sniffInterval`. In a private network or behind a load balancer, sniffing can be wrong, because the node addresses it returns may not be reachable from the client. Then turn it off and use the load balancer address.

## 122: What is a search thread pool rejection?

A rejection happens when a node has more requests than its thread pool queue can hold. The error is `es_rejected_execution_exception`, and the status is 429. It means the node is overloaded. The fix is to slow the client down with backoff, reduce the number of requests in flight, or add nodes. Do not just increase the queue size, because that hides the load and adds delay.

## 123: How do you investigate high CPU on a node?

Use the hot threads API. It shows the threads that use the most CPU, and a stack trace for each one. Combine it with the node stats API for thread pool queues, heap use and the number of segments. Hot threads often point to heavy aggregations, leading wildcard queries or force merges running at the wrong time.

```js
const res = await client.nodes.hotThreads({ threads: 3 });
console.log(res);
```

## 124: How does the request cache work?

The shard request cache stores the results of search requests on a shard. By default, it caches only requests with `size: 0`, which means aggregations and counts, and the cache is cleared on each refresh. The query cache stores filter results per segment. Both caches help most on read-heavy indices with repeated filters. Check the hit rate before you tune them.

## 125: How does the Node.js client handle retries for writes?

The client retries on connection errors and some status codes, so a write can be sent twice. This is safe only when the write is idempotent. Use an explicit document ID, or an external version, so a second write has the same result as the first. Otherwise a retry can create duplicate documents.

## 126: How does security work in Elasticsearch and OpenSearch?

Both support TLS for node and client traffic, authentication with users, API keys or SAML and OIDC, and role-based access control. Both also support document-level and field-level security, which limit what a user can read inside an index. The OpenSearch Security plugin is free. Some of the same features in Elastic are part of paid subscriptions.

## 127: What is the difference between the k-NN engines in OpenSearch?

The k-NN plugin supports several engines, such as Lucene, Faiss and nmslib, and each one has its own index format and tuning options. The Lucene engine is built into the search engine and works well with filters. The Faiss engine has more index types and quantization options. Check the current docs for which engines are supported in your version, because the list has changed.

## 128: What is quantization for vector search?

Quantization stores vectors with fewer bits per dimension, so the index needs less memory. Scalar quantization uses int8 values, and binary quantization uses one bit per dimension. The trade-off is a small loss in recall. Elasticsearch and OpenSearch both offer some form of quantization, and you should measure recall before and after you turn it on.

## 129: What do m and ef_construction do in HNSW?

`m` is the number of links each vector keeps in the graph. `ef_construction` is the size of the candidate list while the graph is built. Higher values give better recall and a larger index, and they make indexing slower. `ef_search` or `num_candidates` controls the same trade-off at query time. Tune these with a test set of queries.

## 130: How do you run a filtered kNN search?

A filter can be applied before the search, which is the approximate kNN with a filter inside the search, or after it, which can miss results. Elasticsearch applies the filter during the kNN search, so the `k` results still match. In a post-filter, you can end up with fewer than `k` results. Check that your filter does not remove most of the candidates, because very strict filters can make the search slow.

```js
const res = await client.search({
  index: "docs",
  knn: {
    field: "embedding",
    query_vector: queryVector,
    k: 10,
    num_candidates: 100,
    filter: { term: { language: "en" } },
  },
});
```

## 131: How would you design a log pipeline for about 1 TB of logs per day?

Use data streams with daily or size-based rollover, and ILM or ISM for the lifecycle. Put a queue, like Kafka, between the shippers and the cluster, so bursts do not overload the cluster. Use hot, warm and cold tiers for older data. Keep the mapping strict, set a sensible number of shards per index, and use a retention period that matches the business need. Monitor the rejection rate and the disk watermarks.

## 132: How would you design product search for an online store?

Use a `text` field with an analyzer for the product name and description, with keyword sub-fields for filters, sorting and facets. Add synonyms and typo tolerance. Use `function_score` or a learning-to-rank step to rank by sales, stock and relevance. Use aggregations for the facets, and a `post_filter` for the selected facets. Keep the catalog in the database, and sync the index with an outbox or change data capture.

## 133: Query latency jumped after a deploy. What do you check?

First compare the query shape in the deploy with the old one, and check the profile output for the slow query. Look for a new sort on a text field, a larger `size`, a wildcard, an extra aggregation or a change in `track_total_hits`. Then check the cluster for heap pressure, merges and rejected requests. If the query is correct, roll back the change and fix it in a test.

## 134: The cluster status turned red after a node was lost. What now?

Red means at least one primary shard is not available. First check which indices are red with the cat or health API, and look at why the shards are unassigned with the allocation explain API. If the node will not come back, and no replica exists, restore the index from the latest snapshot. Do not delete the index before you know what can be recovered.

## 135: You need to change the type of a field on 500 million documents. How do you do it?

Create the new index with the new mapping. Start a reindex with a script that converts the values, using `wait_for_completion: false` and a task ID to watch progress. Reindex in slices to run in parallel. Keep the app writing to the old index through an alias. Once the new index has caught up, switch the alias, and keep the old index until you check the new data.

## 136: What causes hot shards and how do you fix them?

A hot shard gets much more traffic or data than the others. This often happens when a routing key is popular, or when all new documents go to one time-based shard. Fix it by changing the routing key, adding a random part to the key, or using more shards. Check the per-shard stats to see which shard is hot.

## 137: What is custom routing and what are its risks?

Custom routing sends all documents with the same routing value to the same shard, so a search with that routing value only hits one shard. It can make queries much faster. The risk is that uneven routing values can create hot shards. You must also send the same routing value on every read and write for those documents.

## 138: How do you debug an ILM or ISM policy that is stuck?

Use the explain API for the index. ILM uses `ilm.explainLifecycle`, and it shows the current phase, the action and the step that failed. Fix the cause, like a missing alias or a read-only block, and then call the retry API. OpenSearch ISM has its own explain and retry APIs under the plugins path. Check both the step and the error in the output.

```js
const res = await client.ilm.explainLifecycle({ index: "logs-000001" });
console.log(res.indices["logs-000001"].step);

await client.ilm.retry({ index: "logs-000001" });
```

## 139: What is the difference between the Elasticsearch and OpenSearch license models?

Elasticsearch is available under the AGPLv3 license as an option since 2024, and under the Elastic License and the Server Side Public License before that. Some features are under a paid subscription. OpenSearch is under the Apache 2.0 license, and its core features are free to use. The licensing affects how you can host the software and which features you can use without paying.

## 140: How do you run Elasticsearch or OpenSearch on Kubernetes?

Both have operators. The Elastic Cloud on Kubernetes operator, called ECK, manages Elasticsearch and Kibana resources. OpenSearch has its own Kubernetes operator. The operator handles the rolling updates, the certificates and the storage. Give each node a persistent volume, and set the pod memory limit above the JVM heap so the process does not get killed.

## 141: How do you measure search relevance?

Build a set of test queries with human-graded results. Give each result a grade, then measure the ranking with a metric such as nDCG or precision at k. Use these numbers to compare changes to boosts, analyzers and ranking functions. Online tests, like A/B tests with clicks and sales, check how the ranking works for real users.

## 142: How does the Node.js client handle the OpenSearch request body for search?

In `@opensearch-project/opensearch`, the query and other parameters go in a `body` property. The response is an object, and the data is in `response.body`. The Elasticsearch client uses flat parameters and returns the data directly. When you move code from one client to the other, change the parameter names and the way you read the results.

## 143: How do you connect the OpenSearch Node.js client to Amazon OpenSearch Service with SigV4?

Use the `AwsSigv4Signer` from the client package and pass it the region, the service name and a function that returns AWS credentials. Use `es` for managed domains and `aoss` for OpenSearch Serverless. With AWS SDK v3, import from the `aws-v3` path. The credentials come from the standard AWS provider chain.

```js
const { Client } = require("@opensearch-project/opensearch");
const { AwsSigv4Signer } = require("@opensearch-project/opensearch/aws-v3");
const { defaultProvider } = require("@aws-sdk/credential-provider-node");

const client = new Client({
  ...AwsSigv4Signer({
    region: "us-east-1",
    service: "es",
    getCredentials: defaultProvider(),
  }),
  node: "https://my-domain.us-east-1.es.amazonaws.com",
});
```

## 144: What is the difference between Amazon OpenSearch Service and Amazon OpenSearch Serverless?

Amazon OpenSearch Service runs managed domains. You pick the instance types, the number of nodes and the storage, and you pay for the running instances. OpenSearch Serverless uses collections and scales by OpenSearch Compute Units. You do not manage nodes, but you must set up its own access policies and encryption policies. The SigV4 service name is different in the two cases.

## 145: How do you upgrade the Node.js client from an old major version?

Read the client's migration guide for the target version. Most changes are in the parameter names, like `body` and `document`, and in the response shape. Use a client major version that matches the major version of your server, because the two are released together. Update the tests, and run them against a test cluster before you change production.

## 146: How do you handle deep sorting over many shards?

Each shard returns its top results, and the coordinating node merges them. The cost grows with the number of shards and the `size`. Keep the `size` small, use `search_after` for deep pages, and avoid sorting on expensive fields. If many shards are queried, check whether the query can be routed to fewer shards.

## 147: What is the dfs_query_then_fetch search type?

By default, each shard calculates its own term statistics for scoring. The `dfs_query_then_fetch` search type first collects the term frequencies from all shards, and then scores with the global values. This gives more accurate scores when the data is small or unevenly spread across shards. It costs an extra round trip, so use it only when the scores look wrong.

```js
const res = await client.search({
  index: "products",
  search_type: "dfs_query_then_fetch",
  query: { match: { name: "mug" } },
});
```

## 148: What are the trade-offs between object, nested and flattened fields?

An object field flattens its inner fields, so an array of objects can match across items in a wrong way. A `nested` field keeps each object separate, so queries can match one item at a time. Nested fields cost more, because each one is a hidden document. A `flattened` field stores arbitrary keys as one field, which avoids mapping explosions but supports fewer query types.

## 149: How do you store old data cheaply but keep it searchable?

Use cold or frozen tiers with searchable snapshots, which keep the data in a snapshot repository and load only the parts needed for a query. In Amazon OpenSearch Service, UltraWarm and cold storage play a similar role for older data. The trade-off is slower queries on the old data. Use them for data that is rarely searched and must stay available for audits or history.

## 150: What should you check before you choose Elasticsearch or OpenSearch for a new project?

Check the license and the features you need, such as security, machine learning, alerting and vector search, and whether they are free in each product. Check where you will run it, like self-hosted, a managed cloud service or Kubernetes, and what support you get. Check the client libraries and the version that your team knows. Finally, run a short proof of concept with your own data and queries before you decide.
