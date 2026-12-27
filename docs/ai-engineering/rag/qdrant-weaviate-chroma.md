# Qdrant / Weaviate / Chroma Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The three vector databases are covered side by side, with the Qdrant, Weaviate and Chroma JavaScript and Node.js clients shown in the code. Qdrant answers target the `@qdrant/js-client-rest` client and the Query API. Weaviate answers target the v3 `weaviate-client` TypeScript client with the `collections` API. Chroma answers target the `chromadb` npm client (the v3 line).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a vector database?](#1-what-is-a-vector-database)
- [2: What is an embedding?](#2-what-is-an-embedding)
- [3: What is a collection in Qdrant?](#3-what-is-a-collection-in-qdrant)
- [4: What is a point in Qdrant?](#4-what-is-a-point-in-qdrant)
- [5: What is a payload in Qdrant?](#5-what-is-a-payload-in-qdrant)
- [6: How do you insert points into a Qdrant collection?](#6-how-do-you-insert-points-into-a-qdrant-collection)
- [7: What does the wait option do in a Qdrant write?](#7-what-does-the-wait-option-do-in-a-qdrant-write)
- [8: How do you run a basic similarity search in Qdrant?](#8-how-do-you-run-a-basic-similarity-search-in-qdrant)
- [9: What does the limit parameter do?](#9-what-does-the-limit-parameter-do)
- [10: Which distance metrics does Qdrant support?](#10-which-distance-metrics-does-qdrant-support)
- [11: How do you filter search results in Qdrant?](#11-how-do-you-filter-search-results-in-qdrant)
- [12: How do you start Qdrant locally?](#12-how-do-you-start-qdrant-locally)
- [13: What is a payload index and why would you create one?](#13-what-is-a-payload-index-and-why-would-you-create-one)
- [14: What is a named vector in Qdrant?](#14-what-is-a-named-vector-in-qdrant)
- [15: What is a sparse vector in Qdrant?](#15-what-is-a-sparse-vector-in-qdrant)
- [16: What is Weaviate?](#16-what-is-weaviate)
- [17: What is a collection in Weaviate?](#17-what-is-a-collection-in-weaviate)
- [18: How do you connect to a local Weaviate server with the v3 TypeScript client?](#18-how-do-you-connect-to-a-local-weaviate-server-with-the-v3-typescript-client)
- [19: How do you connect to Weaviate Cloud?](#19-how-do-you-connect-to-weaviate-cloud)
- [20: What is a vectorizer module in Weaviate?](#20-what-is-a-vectorizer-module-in-weaviate)
- [21: How do you insert objects into a Weaviate collection?](#21-how-do-you-insert-objects-into-a-weaviate-collection)
- [22: What is a keyword search in Weaviate?](#22-what-is-a-keyword-search-in-weaviate)
- [23: What is hybrid search in Weaviate?](#23-what-is-hybrid-search-in-weaviate)
- [24: What is a Chroma collection?](#24-what-is-a-chroma-collection)
- [25: How do you start a Chroma server locally?](#25-how-do-you-start-a-chroma-server-locally)
- [26: How do you connect to a local Chroma server from Node.js?](#26-how-do-you-connect-to-a-local-chroma-server-from-nodejs)
- [27: What is an embedding function in Chroma?](#27-what-is-an-embedding-function-in-chroma)
- [28: How do you create a Chroma collection with an embedding function?](#28-how-do-you-create-a-chroma-collection-with-an-embedding-function)
- [29: How do you add records to a Chroma collection?](#29-how-do-you-add-records-to-a-chroma-collection)
- [30: How do you query a Chroma collection with text?](#30-how-do-you-query-a-chroma-collection-with-text)
- [31: What is the where filter in Chroma?](#31-what-is-the-where-filter-in-chroma)
- [32: What is whereDocument in Chroma?](#32-what-is-wheredocument-in-chroma)
- [33: What is Chroma Cloud?](#33-what-is-chroma-cloud)
- [34: What does distance space mean in Chroma?](#34-what-does-distance-space-mean-in-chroma)
- [35: What is HNSW?](#35-what-is-hnsw)
- [36: What does a score mean in Qdrant results?](#36-what-does-a-score-mean-in-qdrant-results)
- [37: How do you read points by id in Qdrant?](#37-how-do-you-read-points-by-id-in-qdrant)
- [38: How do you delete points in Qdrant?](#38-how-do-you-delete-points-in-qdrant)
- [39: What is the Query API in Qdrant?](#39-what-is-the-query-api-in-qdrant)
- [40: How does Weaviate store metadata compared to Qdrant and Chroma?](#40-how-does-weaviate-store-metadata-compared-to-qdrant-and-chroma)
- [41: What does the upsert call do in Chroma?](#41-what-does-the-upsert-call-do-in-chroma)
- [42: How do you count records in a Chroma collection?](#42-how-do-you-count-records-in-a-chroma-collection)
- [43: What license do Qdrant, Weaviate and Chroma use?](#43-what-license-do-qdrant-weaviate-and-chroma-use)
- [44: What is multi-tenancy in a vector database?](#44-what-is-multi-tenancy-in-a-vector-database)
- [45: What is a tenant in Weaviate?](#45-what-is-a-tenant-in-weaviate)
- [46: What is the difference between a dense and a sparse vector?](#46-what-is-the-difference-between-a-dense-and-a-sparse-vector)
- [47: Why is the vector size fixed in a collection?](#47-why-is-the-vector-size-fixed-in-a-collection)
- [48: What is an id in a Chroma record?](#48-what-is-an-id-in-a-chroma-record)
- [49: What is the difference between Weaviate and Chroma in one sentence?](#49-what-is-the-difference-between-weaviate-and-chroma-in-one-sentence)
- [50: What is the difference between Qdrant and Weaviate in one sentence?](#50-what-is-the-difference-between-qdrant-and-weaviate-in-one-sentence)

### Moderate Questions (51-100)

- [51: What is a prefetch in the Qdrant Query API?](#51-what-is-a-prefetch-in-the-qdrant-query-api)
- [52: How do you run hybrid search in Qdrant with two prefetches?](#52-how-do-you-run-hybrid-search-in-qdrant-with-two-prefetches)
- [53: What is Reciprocal Rank Fusion?](#53-what-is-reciprocal-rank-fusion)
- [54: What is DBSF and how does it differ from RRF?](#54-what-is-dbsf-and-how-does-it-differ-from-rrf)
- [55: How do you rerank results with a second vector in Qdrant?](#55-how-do-you-rerank-results-with-a-second-vector-in-qdrant)
- [56: What is scalar quantization in Qdrant?](#56-what-is-scalar-quantization-in-qdrant)
- [57: What is binary quantization and when would you use it?](#57-what-is-binary-quantization-and-when-would-you-use-it)
- [58: Which payload index types does Qdrant support?](#58-which-payload-index-types-does-qdrant-support)
- [59: How do you update payload fields without re-uploading the vector?](#59-how-do-you-update-payload-fields-without-re-uploading-the-vector)
- [60: What does scroll do in Qdrant?](#60-what-does-scroll-do-in-qdrant)
- [61: How do you choose which payload fields come back in Qdrant results?](#61-how-do-you-choose-which-payload-fields-come-back-in-qdrant-results)
- [62: How do you set search parameters such as hnsw_ef in Qdrant?](#62-how-do-you-set-search-parameters-such-as-hnsw_ef-in-qdrant)
- [63: How do you set HNSW settings when you create a Qdrant collection?](#63-how-do-you-set-hnsw-settings-when-you-create-a-qdrant-collection)
- [64: How do you keep vectors on disk in Qdrant?](#64-how-do-you-keep-vectors-on-disk-in-qdrant)
- [65: How do you set shards and replicas for a Qdrant collection?](#65-how-do-you-set-shards-and-replicas-for-a-qdrant-collection)
- [66: How do you do multitenancy in Qdrant with one collection?](#66-how-do-you-do-multitenancy-in-qdrant-with-one-collection)
- [67: When do you create a separate collection per tenant instead?](#67-when-do-you-create-a-separate-collection-per-tenant-instead)
- [68: How do multi-tenancy and isolation work in Weaviate?](#68-how-do-multi-tenancy-and-isolation-work-in-weaviate)
- [69: How do you query one tenant in Weaviate?](#69-how-do-you-query-one-tenant-in-weaviate)
- [70: How do you run hybrid search in Weaviate with alpha?](#70-how-do-you-run-hybrid-search-in-weaviate-with-alpha)
- [71: What does alpha mean in Weaviate hybrid search?](#71-what-does-alpha-mean-in-weaviate-hybrid-search)
- [72: How do you change the fusion method in a Weaviate hybrid query?](#72-how-do-you-change-the-fusion-method-in-a-weaviate-hybrid-query)
- [73: How do you run a vector search with a filter in Weaviate?](#73-how-do-you-run-a-vector-search-with-a-filter-in-weaviate)
- [74: How do you run a keyword search with a filter in Weaviate?](#74-how-do-you-run-a-keyword-search-with-a-filter-in-weaviate)
- [75: How do you delete objects by a filter in Weaviate?](#75-how-do-you-delete-objects-by-a-filter-in-weaviate)
- [76: How do you insert a large batch into Weaviate?](#76-how-do-you-insert-a-large-batch-into-weaviate)
- [77: How do you use the Weaviate vectorizer with a collection?](#77-how-do-you-use-the-weaviate-vectorizer-with-a-collection)
- [78: What are the two kinds of filter operators in Chroma?](#78-what-are-the-two-kinds-of-filter-operators-in-chroma)
- [79: How do you get records without a vector search in Chroma?](#79-how-do-you-get-records-without-a-vector-search-in-chroma)
- [80: How do you update and delete records in Chroma?](#80-how-do-you-update-and-delete-records-in-chroma)
- [81: Why must you use the same embedding function on every call in Chroma?](#81-why-must-you-use-the-same-embedding-function-on-every-call-in-chroma)
- [82: How do you tune the index of a Chroma collection?](#82-how-do-you-tune-the-index-of-a-chroma-collection)
- [83: How do you connect to Chroma Cloud from Node.js?](#83-how-do-you-connect-to-chroma-cloud-from-nodejs)
- [84: What is the difference between add and upsert in Chroma?](#84-what-is-the-difference-between-add-and-upsert-in-chroma)
- [85: How do you choose a batch size for inserts?](#85-how-do-you-choose-a-batch-size-for-inserts)
- [86: When do you pick Qdrant over Weaviate?](#86-when-do-you-pick-qdrant-over-weaviate)
- [87: When is Chroma the right choice?](#87-when-is-chroma-the-right-choice)
- [88: How do you move data from one vector database to another?](#88-how-do-you-move-data-from-one-vector-database-to-another)
- [89: What do you do when you change the embedding model?](#89-what-do-you-do-when-you-change-the-embedding-model)
- [90: How do you avoid downtime when you re-index a collection?](#90-how-do-you-avoid-downtime-when-you-re-index-a-collection)
- [91: How do you test code that uses a vector database?](#91-how-do-you-test-code-that-uses-a-vector-database)
- [92: What causes a dimension mismatch error and how do you fix it?](#92-what-causes-a-dimension-mismatch-error-and-how-do-you-fix-it)
- [93: How do you handle errors from a batch write in Qdrant?](#93-how-do-you-handle-errors-from-a-batch-write-in-qdrant)
- [94: How do you keep duplicate documents out of a vector store?](#94-how-do-you-keep-duplicate-documents-out-of-a-vector-store)
- [95: Why should you normalize vectors before using Dot or ip?](#95-why-should-you-normalize-vectors-before-using-dot-or-ip)
- [96: What is the difference between cosine and dot for normalized vectors?](#96-what-is-the-difference-between-cosine-and-dot-for-normalized-vectors)
- [97: How do you know if a payload index is helping a filter?](#97-how-do-you-know-if-a-payload-index-is-helping-a-filter)
- [98: What is the effect of a very broad filter on vector search?](#98-what-is-the-effect-of-a-very-broad-filter-on-vector-search)
- [99: How do you paginate search results in Weaviate?](#99-how-do-you-paginate-search-results-in-weaviate)
- [100: How do you decide between Weaviate's built-in vectorizer and your own embeddings?](#100-how-do-you-decide-between-weaviates-built-in-vectorizer-and-your-own-embeddings)

### Advanced Questions (101-150)

- [101: How does HNSW trade recall for latency, and which knobs control it?](#101-how-does-hnsw-trade-recall-for-latency-and-which-knobs-control-it)
- [102: How do you measure recall for an approximate index?](#102-how-do-you-measure-recall-for-an-approximate-index)
- [103: How does Qdrant choose between a filter-first and a graph-first plan?](#103-how-does-qdrant-choose-between-a-filter-first-and-a-graph-first-plan)
- [104: What is quantization rescoring and why does it matter?](#104-what-is-quantization-rescoring-and-why-does-it-matter)
- [105: How do you size memory for a Qdrant collection?](#105-how-do-you-size-memory-for-a-qdrant-collection)
- [106: What does a Qdrant shard do internally?](#106-what-does-a-qdrant-shard-do-internally)
- [107: How do segments and optimization work in Qdrant?](#107-how-do-segments-and-optimization-work-in-qdrant)
- [108: How do you handle replication and consistency in Qdrant?](#108-how-do-you-handle-replication-and-consistency-in-qdrant)
- [109: How does a Qdrant node recover after a crash?](#109-how-does-a-qdrant-node-recover-after-a-crash)
- [110: What is a Qdrant snapshot and how do you use it?](#110-what-is-a-qdrant-snapshot-and-how-do-you-use-it)
- [111: How does Weaviate's hybrid search fuse results when the fusion type is RelativeScore?](#111-how-does-weaviates-hybrid-search-fuse-results-when-the-fusion-type-is-relativescore)
- [112: How does Weaviate's HNSW index store objects, and what does a shard mean in Weaviate?](#112-how-does-weaviates-hnsw-index-store-objects-and-what-does-a-shard-mean-in-weaviate)
- [113: What does the replication factor do in Weaviate?](#113-what-does-the-replication-factor-do-in-weaviate)
- [114: How do tenants in Weaviate affect the cluster resources?](#114-how-do-tenants-in-weaviate-affect-the-cluster-resources)
- [115: How do you migrate a Weaviate collection to a new schema?](#115-how-do-you-migrate-a-weaviate-collection-to-a-new-schema)
- [116: How do you tune Weaviate's HNSW or flat index settings?](#116-how-do-you-tune-weaviates-hnsw-or-flat-index-settings)
- [117: How does Weaviate handle a vectorizer call that fails during import?](#117-how-does-weaviate-handle-a-vectorizer-call-that-fails-during-import)
- [118: What is the cost of running generative modules and reranking in Weaviate?](#118-what-is-the-cost-of-running-generative-modules-and-reranking-in-weaviate)
- [119: How does Chroma store data on disk?](#119-how-does-chroma-store-data-on-disk)
- [120: How does Chroma handle concurrency in the local server?](#120-how-does-chroma-handle-concurrency-in-the-local-server)
- [121: How do you choose between Chroma's local client, server and Chroma Cloud?](#121-how-do-you-choose-between-chromas-local-client-server-and-chroma-cloud)
- [122: How do Chroma embedding functions handle batching and retries?](#122-how-do-chroma-embedding-functions-handle-batching-and-retries)
- [123: What is the risk of mixing embedding functions in a Chroma collection?](#123-what-is-the-risk-of-mixing-embedding-functions-in-a-chroma-collection)
- [124: How do Chroma where filters use indexes?](#124-how-do-chroma-where-filters-use-indexes)
- [125: How do you design a retrieval pipeline that uses more than one vector database?](#125-how-do-you-design-a-retrieval-pipeline-that-uses-more-than-one-vector-database)
- [126: How do you guard a multi-tenant Qdrant collection against cross-tenant leaks?](#126-how-do-you-guard-a-multi-tenant-qdrant-collection-against-cross-tenant-leaks)
- [127: How do you guard a multi-tenant Weaviate collection against cross-tenant leaks?](#127-how-do-you-guard-a-multi-tenant-weaviate-collection-against-cross-tenant-leaks)
- [128: What are the main security settings for a Qdrant server?](#128-what-are-the-main-security-settings-for-a-qdrant-server)
- [129: What are the main security settings for Weaviate?](#129-what-are-the-main-security-settings-for-weaviate)
- [130: What are the security risks with Chroma Cloud and local Chroma?](#130-what-are-the-security-risks-with-chroma-cloud-and-local-chroma)
- [131: How do you store embeddings for personal data and handle deletion requests?](#131-how-do-you-store-embeddings-for-personal-data-and-handle-deletion-requests)
- [132: How do you choose the distance metric for a new Qdrant collection?](#132-how-do-you-choose-the-distance-metric-for-a-new-qdrant-collection)
- [133: How do you handle very large batch writes in Qdrant without hurting search?](#133-how-do-you-handle-very-large-batch-writes-in-qdrant-without-hurting-search)
- [134: How do you design a sparse plus dense hybrid index in Qdrant?](#134-how-do-you-design-a-sparse-plus-dense-hybrid-index-in-qdrant)
- [135: How does multi-vector search work in Qdrant and when do you use it?](#135-how-does-multi-vector-search-work-in-qdrant-and-when-do-you-use-it)
- [136: How do you add a reranker step in a RAG pipeline?](#136-how-do-you-add-a-reranker-step-in-a-rag-pipeline)
- [137: How do you measure retrieval quality in a production RAG system?](#137-how-do-you-measure-retrieval-quality-in-a-production-rag-system)
- [138: How do you run a zero-downtime blue-green index swap?](#138-how-do-you-run-a-zero-downtime-blue-green-index-swap)
- [139: How do you back up and restore each of the three databases?](#139-how-do-you-back-up-and-restore-each-of-the-three-databases)
- [140: How do you plan capacity for a Chroma or Qdrant node?](#140-how-do-you-plan-capacity-for-a-chroma-or-qdrant-node)
- [141: What happens to search results when a replica is down in Qdrant?](#141-what-happens-to-search-results-when-a-replica-is-down-in-qdrant)
- [142: How do you monitor a vector database in production?](#142-how-do-you-monitor-a-vector-database-in-production)
- [143: How do you debug a query that returns fewer results than expected?](#143-how-do-you-debug-a-query-that-returns-fewer-results-than-expected)
- [144: How would you design a search for an app with millions of tenants?](#144-how-would-you-design-a-search-for-an-app-with-millions-of-tenants)
- [145: How would you migrate from Chroma in development to Qdrant in production?](#145-how-would-you-migrate-from-chroma-in-development-to-qdrant-in-production)
- [146: How would you choose a database for a RAG app with strict latency targets?](#146-how-would-you-choose-a-database-for-a-rag-app-with-strict-latency-targets)
- [147: How would you handle schema evolution for payloads in Qdrant?](#147-how-would-you-handle-schema-evolution-for-payloads-in-qdrant)
- [148: How would you design an ingestion pipeline that keeps the vector store in sync with the source database?](#148-how-would-you-design-an-ingestion-pipeline-that-keeps-the-vector-store-in-sync-with-the-source-database)
- [149: How would you test a hybrid search change before shipping it?](#149-how-would-you-test-a-hybrid-search-change-before-shipping-it)
- [150: Which vector database would you pick for a new team building a search feature, and why?](#150-which-vector-database-would-you-pick-for-a-new-team-building-a-search-feature-and-why)

---

# Easy Questions (1-50)

## 1: What is a vector database?

A vector database stores embeddings (arrays of numbers that represent the meaning of text, images or other data) and finds the stored vectors that are closest to a query vector. Qdrant, Weaviate and Chroma all do this, and they also store extra data next to each vector so you can filter results. The search is usually approximate, which makes it fast on large sets.

## 2: What is an embedding?

An embedding is a list of floating point numbers produced by a model. Items with similar meaning get vectors that are close to each other in the vector space. A text embedding model might return an array of 384, 768 or 1536 numbers. All vectors in one collection must have the same size.

## 3: What is a collection in Qdrant?

A collection is a named set of points that share the same vector configuration, such as vector size and distance metric. You create it once and then add points to it. A collection is the closest equivalent to a table in a relational database.

```js
import { QdrantClient } from "@qdrant/js-client-rest";

const client = new QdrantClient({ url: "http://localhost:6333" });

await client.createCollection("products", {
  vectors: { size: 384, distance: "Cosine" },
});
```

## 4: What is a point in Qdrant?

A point is the basic record in Qdrant. It has an id, one or more vectors, and an optional payload (a JSON object with metadata). The id can be an unsigned integer or a UUID string.

## 5: What is a payload in Qdrant?

A payload is the JSON object attached to a point. You use it to store fields such as a title, price or category, and you use those fields in filters. The payload is not used for vector math. It is returned with search results when you ask for it.

## 6: How do you insert points into a Qdrant collection?

Call `upsert` with a list of points. Upsert inserts new points and overwrites points that already have the same id.

```js
await client.upsert("products", {
  wait: true,
  points: [
    {
      id: 1,
      vector: [0.12, 0.45, 0.91 /* ...384 numbers in total */],
      payload: { name: "Desk lamp", price: 35, brand: "acme" },
    },
  ],
});
```

## 7: What does the wait option do in a Qdrant write?

When `wait` is `true`, the call returns after the change is applied and visible to searches. When it is `false` or left out, the write is accepted and processed in the background. Use `wait: true` in tests and in code that reads its own writes right away.

## 8: How do you run a basic similarity search in Qdrant?

Use the Query API with a vector, a limit and optionally a filter. Qdrant returns the closest points with their scores.

```js
const result = await client.query("products", {
  query: queryVector,
  limit: 5,
  with_payload: true,
});

for (const point of result.points) {
  console.log(point.id, point.score, point.payload);
}
```

## 9: What does the limit parameter do?

`limit` sets the maximum number of results to return. It is the top-k value. A search with `limit: 5` returns at most five points, sorted from the best match to the worst.

## 10: Which distance metrics does Qdrant support?

Qdrant supports `Cosine`, `Dot`, `Euclid` and `Manhattan`. Cosine and Dot work well for normalized text embeddings. Euclid is the usual choice for raw distance in spatial data. Pick the metric the embedding model was trained for. The metric is set when the collection is created.

## 11: How do you filter search results in Qdrant?

Pass a `filter` object with `must`, `should` or `must_not` conditions. Each condition checks a payload key.

```js
const result = await client.query("products", {
  query: queryVector,
  limit: 5,
  filter: {
    must: [
      { key: "brand", match: { value: "acme" } },
      { key: "price", range: { lte: 100 } },
    ],
  },
});
```

## 12: How do you start Qdrant locally?

Run the official Docker image. Port 6333 serves the REST API and the dashboard, and port 6334 serves gRPC.

```bash
docker run -p 6333:6333 -p 6334:6334 -v "$(pwd)/qdrant_storage:/qdrant/storage" qdrant/qdrant
```

## 13: What is a payload index and why would you create one?

A payload index is a secondary index on a payload field. Without it, a filter on that field scans the stored payloads. With it, Qdrant can narrow the candidate set quickly. Create indexes for fields you filter on often, such as `brand` or `price`.

## 14: What is a named vector in Qdrant?

A named vector lets one point hold more than one vector, for example an image vector and a text vector. You define each name when you create the collection, and you pick the name in the query with `using`.

```js
await client.createCollection("catalog", {
  vectors: {
    image: { size: 512, distance: "Cosine" },
    text: { size: 384, distance: "Cosine" },
  },
});
```

## 15: What is a sparse vector in Qdrant?

A sparse vector stores only the non-zero dimensions as pairs of index and value. Keyword weights from BM25 or SPLADE are sparse vectors. They are good for exact term matches. Qdrant stores sparse vectors in a separate space from dense vectors, and you declare them with `sparse_vectors` when you create the collection.

## 16: What is Weaviate?

Weaviate is an open source vector database written in Go. It stores objects in collections, can vectorize data on insert through vectorizer modules, and supports vector search, keyword search (BM25) and hybrid search in one query API.

## 17: What is a collection in Weaviate?

A collection is a schema for a group of objects, with named properties and a vectorizer setting. In the v3 TypeScript client, you get a collection handle with `client.collections.use(name)`. Older Weaviate versions called this a class.

## 18: How do you connect to a local Weaviate server with the v3 TypeScript client?

Install the `weaviate-client` package, then call `connectToLocal`. The returned client is used for every call.

```js
import weaviate from "weaviate-client";

const client = await weaviate.connectToLocal();

console.log(await client.isReady());
```

## 19: How do you connect to Weaviate Cloud?

Use `connectToWeaviateCloud` with the cluster URL and an API key credential.

```js
import weaviate from "weaviate-client";

const client = await weaviate.connectToWeaviateCloud(process.env.WEAVIATE_URL, {
  authCredentials: new weaviate.ApiKey(process.env.WEAVIATE_API_KEY),
});
```

## 20: What is a vectorizer module in Weaviate?

A vectorizer module is a plugin that turns object text into a vector when the object is inserted. Examples include `text2vec-openai`. If you choose a vectorizer, Weaviate calls the model for you. If you bring your own vectors, you insert them yourself and the collection does not need a module.

## 21: How do you insert objects into a Weaviate collection?

Get the collection handle and call `data.insert` for one object or `data.insertMany` for a batch. Properties are passed as a plain object.

```js
const articles = client.collections.use("Article");

await articles.data.insert({
  title: "Vector search basics",
  body: "Embeddings map text to points in space.",
});
```

## 22: What is a keyword search in Weaviate?

A keyword search uses BM25, a term-frequency ranking method. It finds objects that contain the query words. It is exact on words and does not understand meaning. Use it for product codes, names and rare words.

```js
const articles = client.collections.use("Article");

const result = await articles.query.bm25("embedding", { limit: 3 });
```

## 23: What is hybrid search in Weaviate?

Hybrid search runs a vector search and a keyword search and merges their results. The `alpha` parameter sets the balance. An alpha of 1 is pure vector search and an alpha of 0 is pure keyword search.

## 24: What is a Chroma collection?

A Chroma collection is a group of records. Each record has an id, an embedding, an optional document (the original text) and optional metadata. You create or open a collection by name with the client.

## 25: How do you start a Chroma server locally?

Install the npm package and run the Chroma CLI. The server listens on port 8000 by default and stores data in the path you pass.

```bash
npm install chromadb @chroma-core/default-embed
npx chroma run --path ./chroma-data
```

## 26: How do you connect to a local Chroma server from Node.js?

Create a `ChromaClient`. With no arguments it connects to the default local address.

```js
import { ChromaClient } from "chromadb";

const client = new ChromaClient();
const heartbeat = await client.heartbeat();
```

## 27: What is an embedding function in Chroma?

An embedding function is an object that turns documents into vectors. Chroma calls it on add and on query when you pass text. You can set it on the collection, so you never have to pass raw vectors yourself. If you do not set one, Chroma uses its default.

## 28: How do you create a Chroma collection with an embedding function?

Pass the embedding function and an optional distance space in the configuration.

```js
import { OpenAIEmbeddingFunction } from "@chroma-core/openai";

const collection = await client.createCollection({
  name: "articles",
  embedding_function: new OpenAIEmbeddingFunction({
    model_name: "text-embedding-3-small",
  }),
  configuration: { hnsw: { space: "cosine" } },
});
```

## 29: How do you add records to a Chroma collection?

Call `add` with ids and either documents or embeddings. Metadata is optional and is an array of objects, one per record.

```js
await collection.add({
  ids: ["a1", "a2"],
  documents: ["First article text", "Second article text"],
  metadatas: [{ author: "Ana" }, { author: "Ben" }],
});
```

## 30: How do you query a Chroma collection with text?

Call `query` with `queryTexts` and `nResults`. Chroma embeds the text with the collection's embedding function and returns the nearest records.

```js
const result = await collection.query({
  queryTexts: ["how do embeddings work"],
  nResults: 5,
});
```

## 31: What is the where filter in Chroma?

`where` filters records by metadata. It takes an object keyed by metadata field, with operators such as `$eq`, `$in`, `$gte` and `$lte`. Combine conditions with `$and` and `$or`.

## 32: What is whereDocument in Chroma?

`whereDocument` filters records by the text of the document. The main operators are `$contains` and `$not_contains`. It does not do vector search. It only keeps records whose document text matches.

## 33: What is Chroma Cloud?

Chroma Cloud is the hosted version of Chroma. You connect to it with `CloudClient` and an API key, tenant and database. It removes the need to run and back up your own Chroma server.

## 34: What does distance space mean in Chroma?

Distance space is the metric used by the index of a collection. Chroma supports `l2`, `cosine` and `ip` (inner product). The default is `l2`. You set it in the collection configuration when you create the collection, and you cannot change it later.

## 35: What is HNSW?

HNSW stands for Hierarchical Navigable Small World. It is a graph index where each vector links to some neighbors across several layers. A search starts at the top layer and walks down to find close vectors quickly. Qdrant, Weaviate and Chroma all use HNSW or a variant of it for their main vector index.

## 36: What does a score mean in Qdrant results?

The score depends on the metric. For Cosine and Dot, a higher score means a closer match. For Euclid and Manhattan, a lower distance means a closer match. Do not compare scores across collections with different metrics.

## 37: How do you read points by id in Qdrant?

Use `retrieve` with a list of ids. It returns the points without running a search.

```js
const points = await client.retrieve("products", {
  ids: [1, 2],
  with_payload: true,
  with_vector: false,
});
```

## 38: How do you delete points in Qdrant?

Call `delete` with a list of ids, or with a filter to delete every point that matches it.

```js
await client.delete("products", {
  wait: true,
  filter: { must: [{ key: "brand", match: { value: "old-brand" } }] },
});
```

## 39: What is the Query API in Qdrant?

The Query API is the single endpoint for all search in Qdrant. It takes a query (a dense vector, a sparse vector, text for inference, or a fusion method), an optional list of prefetch steps, a filter, and a limit. It replaces older search calls and is the place where hybrid search and multi-stage queries are built.

## 40: How does Weaviate store metadata compared to Qdrant and Chroma?

Weaviate stores metadata as typed properties declared in the collection schema. Qdrant stores it as a free-form JSON payload on each point. Chroma stores it as a flat metadata object on each record, with simple value types.

## 41: What does the upsert call do in Chroma?

`upsert` adds records whose ids do not exist yet and updates records whose ids already exist. It is the safe choice when you do not know if a record is already stored.

## 42: How do you count records in a Chroma collection?

Call `count` on the collection. It returns the number of records as a number.

```js
const total = await collection.count();
```

## 43: What license do Qdrant, Weaviate and Chroma use?

Qdrant and Chroma use the Apache License 2.0. Weaviate uses the BSD 3-Clause license. All three can be self-hosted, and each also has a managed cloud service.

## 44: What is multi-tenancy in a vector database?

Multi-tenancy lets one collection hold data for many customers or users, with each tenant's data separated from the others. Queries run against one tenant at a time. It keeps data isolated without creating a new collection for every customer.

## 45: What is a tenant in Weaviate?

A tenant is a named partition of a multi-tenant collection. Each tenant has its own shard. You add tenants to the collection, then pass the tenant name when you query or insert.

## 46: What is the difference between a dense and a sparse vector?

A dense vector has a value for every dimension, usually a few hundred to a few thousand floats from a neural model. A sparse vector has only a few non-zero values, often keyword weights. Dense vectors capture meaning, and sparse vectors capture exact terms.

## 47: Why is the vector size fixed in a collection?

Every vector in a collection goes into the same index, and the index needs all vectors to have the same number of dimensions to compare them. If you change the embedding model to one with a different size, you have to create a new collection and re-index the data.

## 48: What is an id in a Chroma record?

The id is a string you provide. It must be unique in the collection. Chroma uses it to update, upsert and delete records, so pick stable ids such as a database primary key or a document slug.

## 49: What is the difference between Weaviate and Chroma in one sentence?

Weaviate is a full database server with schemas, modules and multi-tenancy built in for production search at scale, while Chroma is a lightweight embedding store that is quick to start with and works well for prototypes and small to medium apps.

## 50: What is the difference between Qdrant and Weaviate in one sentence?

Qdrant is focused on fast vector search with flexible payload filtering and a strong query API, and Weaviate puts schema-based objects, vectorizer modules and hybrid search at the center of its design.

# Moderate Questions (51-100)

## 51: What is a prefetch in the Qdrant Query API?

A prefetch is a sub-query that runs first and returns a candidate set. The outer query then runs on those candidates or merges them with other prefetches. You use prefetch to combine two different vectors, such as a sparse keyword vector and a dense meaning vector, or to rerank a broad first result with a more exact vector.

## 52: How do you run hybrid search in Qdrant with two prefetches?

Send two prefetch steps, each with its own `using` name and `limit`, and set the outer `query` to a fusion method. The example below fuses a sparse keyword search and a dense search with Reciprocal Rank Fusion.

```js
const results = await client.query("articles", {
  prefetch: [
    { query: { text: "space exploration" }, using: "keywords", limit: 25 },
    { query: denseVector, using: "dense", limit: 25 },
  ],
  query: { rrf: {} },
  limit: 5,
  with_payload: true,
});
```

## 53: What is Reciprocal Rank Fusion?

Reciprocal Rank Fusion (RRF) scores each result by adding 1 divided by (k plus its rank) from every list it appears in. A result that ranks high in several lists gets the top score. RRF ignores the raw scores, so it works even when the two lists use different score scales.

## 54: What is DBSF and how does it differ from RRF?

Distribution-Based Score Fusion (DBSF) normalizes the scores of each list using its mean and standard deviation, then adds them. Unlike RRF, it uses the actual score values. Use it when the score gaps in each list carry meaning.

```js
const results = await client.query("articles", {
  prefetch: [
    { query: { text: "space exploration" }, using: "keywords", limit: 25 },
    { query: denseVector, using: "dense", limit: 25 },
  ],
  query: { fusion: "dbsf" },
  limit: 5,
});
```

## 55: How do you rerank results with a second vector in Qdrant?

Use a prefetch to gather a larger candidate set with a cheap or small vector, then run the outer query with a more precise vector on those candidates. This keeps the expensive search small. The outer query's `query` is the precise vector and the prefetch is the broad net.

## 56: What is scalar quantization in Qdrant?

Scalar quantization stores each float as a smaller integer, usually int8. This cuts the vector memory by about four times. Search uses the compressed vectors first, and the full vectors are only used for rescoring if you ask for it. You trade a small loss in recall for lower memory and faster search.

```js
await client.updateCollection("articles", {
  quantization_config: {
    scalar: {
      type: "int8",
      quantile: 0.99,
      always_ram: true,
    },
  },
});
```

Newer Qdrant releases replace `always_ram` with a `memory` setting, and the old flag still works but is deprecated. Check the docs for your server version before you copy this config.

## 57: What is binary quantization and when would you use it?

Binary quantization stores each dimension as one bit. It gives the largest memory and speed gains of the quantization methods in Qdrant. It works best with high-dimensional embeddings that are trained to keep their meaning across dimensions. Test recall on your own data before using it, because small embedding sizes lose a lot of accuracy.

## 58: Which payload index types does Qdrant support?

Qdrant supports keyword, integer, float, bool, datetime, text (full text), uuid and geo indexes. You create them with `createPayloadIndex`. The keyword type covers exact matches on strings, and integer and float cover range filters.

```js
await client.createPayloadIndex("products", {
  field_name: "brand",
  field_schema: "keyword",
});

await client.createPayloadIndex("products", {
  field_name: "price",
  field_schema: {
    type: "integer",
    lookup: false,
    range: true,
  },
});
```

## 59: How do you update payload fields without re-uploading the vector?

Use `setPayload` to merge fields into the payload of selected points. Use `overwritePayload` to replace the whole payload. Both leave the vector unchanged, so this is cheaper than an upsert when only metadata changes.

```js
await client.setPayload("products", {
  wait: true,
  payload: { on_sale: true },
  points: [1, 2, 3],
});
```

## 60: What does scroll do in Qdrant?

`scroll` walks through all points that match a filter in pages, without a vector query. It returns a `next_page_offset` value to pass into the next call. Use it for exports, backfills and cleanup jobs.

```js
let offset = null;
do {
  const page = await client.scroll("products", {
    filter: { must: [{ key: "brand", match: { value: "acme" } }] },
    limit: 100,
    offset,
    with_payload: true,
  });
  // process page.points here
  offset = page.next_page_offset;
} while (offset);
```

## 61: How do you choose which payload fields come back in Qdrant results?

Set `with_payload` to `true` for all fields, `false` for none, or an object with `include` or `exclude` lists. Returning only the fields you need keeps responses small.

## 62: How do you set search parameters such as hnsw_ef in Qdrant?

Pass a `params` object with the query. `hnsw_ef` controls how many candidates the HNSW graph explores at search time. A higher value improves recall and costs more time. Set `exact: true` to skip the index and run a brute-force search, which is useful to measure recall.

```js
const result = await client.query("products", {
  query: queryVector,
  limit: 10,
  params: { hnsw_ef: 128, exact: false },
});
```

## 63: How do you set HNSW settings when you create a Qdrant collection?

Pass `hnsw_config` with `m` and `ef_construct`. `m` sets how many links each node keeps, and `ef_construct` sets how wide the index build search is. Higher values give better recall and use more memory and build time.

```js
await client.createCollection("articles", {
  vectors: { size: 768, distance: "Cosine" },
  hnsw_config: { m: 16, ef_construct: 100 },
});
```

## 64: How do you keep vectors on disk in Qdrant?

Set `on_disk: true` in the vector config. Qdrant then keeps the vectors in a memory-mapped file instead of RAM. This suits large collections where RAM is tight, but search is slower when data is not in the page cache.

## 65: How do you set shards and replicas for a Qdrant collection?

Pass `shard_number` and `replication_factor` when you create the collection. Shards split the points across nodes, and each shard can have replicas for availability. These values are fixed at creation time for the shard count.

```js
await client.createCollection("events", {
  vectors: { size: 384, distance: "Dot" },
  shard_number: 3,
  replication_factor: 2,
});
```

## 66: How do you do multitenancy in Qdrant with one collection?

Add a tenant field such as `tenant_id` to every point's payload. Create a keyword payload index on it with `is_tenant: true`, and filter every query by that tenant. Qdrant groups the data of each tenant together, so the filtered search stays fast.

```js
await client.createPayloadIndex("docs", {
  field_name: "tenant_id",
  field_schema: { type: "keyword", is_tenant: true },
});
```

## 67: When do you create a separate collection per tenant instead?

Use a separate collection when tenants need different vector sizes, metrics, or strict isolation for compliance. It also suits a small number of large tenants. For many small tenants, one shared collection with a tenant index is cheaper to run.

## 68: How do multi-tenancy and isolation work in Weaviate?

Weaviate turns on multi-tenancy per collection, and each tenant gets its own shard. Tenant data is kept apart in the storage layer, so one tenant's queries never scan another tenant's objects. You manage the tenant list with the collection's `tenants` API.

```js
import weaviate from "weaviate-client";

const client = await weaviate.connectToLocal();

await client.collections.create({
  name: "Notes",
  multiTenancy: weaviate.configure.multiTenancy({ enabled: true }),
});

const notes = client.collections.use("Notes");

await notes.tenants.create([{ name: "tenantA" }, { name: "tenantB" }]);
```

## 69: How do you query one tenant in Weaviate?

Call `withTenant` on the collection handle, then run the query on the returned handle. The query only sees that tenant's objects.

```js
const notes = client.collections.use("Notes");
const tenantA = notes.withTenant("tenantA");

const result = await tenantA.query.fetchObjects({ limit: 5 });
```

## 70: How do you run hybrid search in Weaviate with alpha?

Use `query.hybrid` with the query text and an `alpha` value. The alpha value sets the weight of the vector score against the keyword score.

```js
const jeopardy = client.collections.use("JeopardyQuestion");

const result = await jeopardy.query.hybrid("food", {
  alpha: 0.25,
  limit: 3,
});

for (const object of result.objects) {
  console.log(JSON.stringify(object.properties, null, 2));
}
```

## 71: What does alpha mean in Weaviate hybrid search?

Alpha sets the blend between the two rankings. Alpha 1 uses only the vector search, alpha 0 uses only the BM25 keyword search, and values in between mix them. A low alpha such as 0.25 favors exact words, and a high alpha favors meaning. Tune it with a set of test queries, since the best value depends on your data.

## 72: How do you change the fusion method in a Weaviate hybrid query?

Pass `fusionType` to `query.hybrid`. The documented values are `RelativeScore` and `Ranked`. `RelativeScore` keeps the score sizes of each list, and `Ranked` uses only the positions.

```js
const jeopardy = client.collections.use("JeopardyQuestion");

const result = await jeopardy.query.hybrid("food", {
  limit: 2,
  fusionType: "RelativeScore",
});
```

## 73: How do you run a vector search with a filter in Weaviate?

Pass a `vector` to `query.nearVector` and a `filters` value built with `weaviate.filter`. The filter runs on the properties of the objects.

```js
import weaviate from "weaviate-client";

const articles = client.collections.use("Article");

const result = await articles.query.nearVector(queryVector, {
  limit: 5,
  filters: weaviate.filter.byProperty("lang").equal("en"),
});
```

## 74: How do you run a keyword search with a filter in Weaviate?

Use `query.bm25` and pass the same `filters` option. The keyword match and the filter both apply to the result set.

```js
const articles = client.collections.use("Article");

const result = await articles.query.bm25("embeddings", {
  limit: 5,
  filters: weaviate.filter.byProperty("year").greaterThan(2023),
});
```

## 75: How do you delete objects by a filter in Weaviate?

Use `data.deleteMany` with a filter. The call removes every object that matches. Check the result to see how many objects were deleted.

```js
const articles = client.collections.use("Article");

const result = await articles.data.deleteMany(
  weaviate.filter.byProperty("lang").equal("de"),
);
```

## 76: How do you insert a large batch into Weaviate?

Use `data.insertMany` with an array of objects. The client sends them in batches and reports per-object errors in the result. Check the error list, because some objects can fail while others succeed.

## 77: How do you use the Weaviate vectorizer with a collection?

Set the vectorizer when you create the collection. The vectorizer then runs on insert and on text queries such as `nearText`. The module needs its own API key in the environment of the Weaviate server. Vectors you supply yourself skip the vectorizer.

## 78: What are the two kinds of filter operators in Chroma?

`where` filters on metadata fields and `whereDocument` filters on the document text. Both can be used in the same query. Operators such as `$and` and `$or` combine conditions inside each one.

```js
const result = await collection.query({
  queryTexts: ["search text"],
  nResults: 10,
  where: {
    $and: [{ page: { $gte: 5 } }, { page: { $lte: 10 } }],
  },
  whereDocument: { $contains: "embedding" },
});
```

## 79: How do you get records without a vector search in Chroma?

Call `get` with ids or a `where` filter. You can add `limit` and `offset` to page through results. `get` does not compute similarity.

```js
const page = await collection.get({
  where: { author: "Ana" },
  limit: 50,
  offset: 0,
  include: ["documents", "metadatas"],
});
```

## 80: How do you update and delete records in Chroma?

Call `update` with the ids and the fields to change. It only changes fields you pass. Call `delete` with ids or a filter to remove records.

```js
await collection.update({
  ids: ["a1"],
  metadatas: [{ author: "Ana", reviewed: true }],
});

await collection.delete({ where: { author: "Ben" } });
```

## 81: Why must you use the same embedding function on every call in Chroma?

Vectors from different models live in different spaces, so comparing them is meaningless. If you add with one model and query with another, the scores are wrong. Set the embedding function on the collection once, so every add and query uses it.

## 82: How do you tune the index of a Chroma collection?

Set `hnsw` options in the collection configuration when you create it. `ef_construction` controls build quality, and `space` sets the distance. These settings are fixed after the collection exists.

```js
const collection = await client.createCollection({
  name: "articles",
  configuration: {
    hnsw: { space: "cosine", ef_construction: 200 },
  },
});
```

## 83: How do you connect to Chroma Cloud from Node.js?

Create a `CloudClient` with the API key, tenant and database name. Keep the key in an environment variable and never commit it.

```js
import { CloudClient } from "chromadb";

const client = new CloudClient({
  apiKey: process.env.CHROMA_API_KEY,
  tenant: process.env.CHROMA_TENANT,
  database: process.env.CHROMA_DATABASE,
});
```

## 84: What is the difference between add and upsert in Chroma?

`add` fails or skips when an id already exists, depending on the version, and is meant for new records. `upsert` inserts new records and updates existing ones with the same id. Use `upsert` in sync jobs that run many times over the same data.

## 85: How do you choose a batch size for inserts?

Keep batches small enough to avoid timeouts and large request bodies, and large enough to avoid one request per record. Many teams use 100 to 1000 records per batch and measure from there. Check the client's maximum batch size first, because the server rejects batches above its limit.

## 86: When do you pick Qdrant over Weaviate?

Pick Qdrant when you need fine control over the vector query, such as multi-stage prefetch pipelines, named vectors, custom sparse setups, and strong payload filtering. Pick Weaviate when you want the vectorizer modules, the built-in hybrid search and tenant management as part of the schema. Both are reasonable for production, so the team's comfort with the API often decides.

## 87: When is Chroma the right choice?

Chroma is a good fit for prototypes, local development, notebooks and small to medium apps where you want a simple API and an embedding function built in. For large production workloads with strict latency and high availability needs, Qdrant or Weaviate usually fit better. Chroma Cloud closes part of this gap for managed hosting.

## 88: How do you move data from one vector database to another?

Read every record from the source with its id, vector, and payload, then write it to the target in batches. Keep the ids the same so you can compare the two. Verify counts and a sample of search results before you cut over the application.

## 89: What do you do when you change the embedding model?

Create a new collection for the new model, since the vector size and space may differ. Re-embed the source text and write it there. Switch the app to the new collection once the results look right, and delete the old collection later.

## 90: How do you avoid downtime when you re-index a collection?

Write to the new collection in parallel with the old one, then point the application at the new one through a stable name, such as an alias or a config value. Keep the old collection until you are sure the new one works. This avoids a window where the search returns nothing.

## 91: How do you test code that uses a vector database?

Run the database in Docker for integration tests, using a fresh collection per test run. Use small fixed vectors instead of a real model so the results are repeatable. Assert on ids and order, not on exact scores, since scores can change with index settings.

## 92: What causes a dimension mismatch error and how do you fix it?

It happens when a vector has a different length from the size the collection was created with. The usual cause is a model change or a bad config value. Check the embedding model's output size, then either recreate the collection with that size or switch back to the model used before.

## 93: How do you handle errors from a batch write in Qdrant?

Check the response status and retry only the transient failures, such as timeouts and 5xx responses. Keep the points in the batch deterministic by id, so a retry does not create duplicates. Upsert semantics make a full batch retry safe.

## 94: How do you keep duplicate documents out of a vector store?

Build the point id or Chroma record id from a stable value, such as a hash of the source URL and the chunk number. Then a re-run of the import overwrites the old entry instead of adding a second copy. A random UUID on each run would create duplicates.

## 95: Why should you normalize vectors before using Dot or ip?

Dot and inner product depend on vector length as well as direction. If your embeddings are not normalized, longer vectors get higher scores for reasons unrelated to meaning. Normalizing each vector to unit length makes Dot and cosine give the same ranking.

## 96: What is the difference between cosine and dot for normalized vectors?

For unit-length vectors, cosine similarity and dot product give the same order of results. Dot is a little cheaper to compute. Most text embedding models document which metric they expect, so follow the model's guidance.

## 97: How do you know if a payload index is helping a filter?

Compare query latency with and without the index on a realistic dataset. In Qdrant, the collection info endpoint lists the payload indexes, and load tests show whether filtered queries are faster. Do not add indexes to every field, because each one uses memory and slows writes.

## 98: What is the effect of a very broad filter on vector search?

A filter that matches most of the collection barely changes the work, since the index search does most of the job. A filter that matches very few points can make the index search miss results, so the engine may switch to scanning the filtered set. Check the recall of your filtered queries when the filter is very selective.

## 99: How do you paginate search results in Weaviate?

Use `limit` and `offset` on the query. Offset pagination works for small pages, but deep offsets get slow. For large exports, use the cursor API, which walks the objects in order without re-scanning the earlier pages.

## 100: How do you decide between Weaviate's built-in vectorizer and your own embeddings?

Use the built-in vectorizer when the team wants one place for the model config and the schema, and the model is hosted by a supported provider. Use your own embeddings when you need a model that is not supported, want control over the model version and cost, or run the embedding step in a separate pipeline anyway.

# Advanced Questions (101-150)

## 101: How does HNSW trade recall for latency, and which knobs control it?

HNSW search walks a graph from an entry point and keeps a candidate list. The width of that list (`hnsw_ef` in Qdrant, `ef` in Weaviate and the search-time setting in Chroma) sets how much work each query does. A wider list finds more true neighbors but costs more distance calculations. Build-time settings such as `m` and `ef_construction` set the quality of the graph itself, so they cannot be fixed by a search-time change.

## 102: How do you measure recall for an approximate index?

Run a sample of queries twice, once with the approximate index and once with an exact search (`exact: true` in Qdrant). Compare the top k ids from both runs and count the overlap. Average that overlap across the sample, and track it per filter type, since filtered queries often recall worse than plain ones.

## 103: How does Qdrant choose between a filter-first and a graph-first plan?

Qdrant estimates how many points a filter keeps. If the filter is very selective, it scans the payload index for the matching points and computes exact distances over that small set. If the filter is loose, it walks the HNSW graph and skips points that fail the filter. Payload indexes on filtered fields make the estimate better and the choice faster.

## 104: What is quantization rescoring and why does it matter?

Quantized vectors are small and fast to compare, but their distances are approximate. Rescoring takes the top candidates from the quantized search and recomputes their distances with the full-precision vectors. This recovers most of the lost recall at the cost of reading the original vectors for a small set of candidates.

## 105: How do you size memory for a Qdrant collection?

Estimate raw vector bytes as points times dimensions times 4 for float32. Add the HNSW graph, which is roughly `m` times 2 times 8 bytes per point, plus payload and index overhead. Quantized vectors add a smaller copy. Keep the quantized copy in RAM and the originals on disk when the dataset is larger than memory, then test with a load run before you commit to hardware.

## 106: What does a Qdrant shard do internally?

A shard is a complete, independent index. It owns a subset of the points and runs its own segments, HNSW graph and payload indexes. A search fans out to every shard and merges the top results, so more shards help write throughput and capacity but add merge work to each query.

## 107: How do segments and optimization work in Qdrant?

Qdrant writes new points into small segments and then merges and rebuilds them in the background. Appending is fast, but a segment that is not yet indexed is searched by brute force. The optimizer decides when to build the HNSW index for a segment, so bulk loads should set the indexing threshold high and then let the index build once.

## 108: How do you handle replication and consistency in Qdrant?

Each shard can have replicas on different nodes. Writes go to the leader replica and are propagated, and you can set a write consistency factor so a write succeeds only after several replicas confirm it. Reads can use the consistency option to query more replicas for stronger guarantees, at the cost of latency.

## 109: How does a Qdrant node recover after a crash?

Qdrant keeps a write-ahead log for each shard. On restart, it replays the log entries that were not yet applied to the segments. Replicas that fall behind catch up through snapshot transfer or log replay from the leader. Snapshots of a collection are a separate backup mechanism that you create and restore on demand.

## 110: What is a Qdrant snapshot and how do you use it?

A snapshot is a file archive of one collection, or of the whole storage, at a point in time. You create it through the API, copy it off the node, and restore it on the same or a new cluster. Snapshots are a backup tool, not a fast copy mechanism for live traffic, so schedule them during quiet periods.

## 111: How does Weaviate's hybrid search fuse results when the fusion type is RelativeScore?

RelativeScore normalizes the vector and keyword scores to a common range using each result set's min and max, then combines them weighted by alpha. This keeps the magnitude of the scores, so a strong keyword match can stand out. Ranked uses only positions and ignores score sizes, which is more stable when the two score distributions differ a lot.

## 112: How does Weaviate's HNSW index store objects, and what does a shard mean in Weaviate?

Each shard in Weaviate has its own object store, inverted index for BM25 and filters, and vector index. Objects are placed on shards by a hash of their id, or by tenant name in multi-tenant collections. Adding shards spreads the data and the work, but each shard keeps its own copy of the index structures.

## 113: What does the replication factor do in Weaviate?

Replication factor sets how many copies of each shard the cluster keeps. Reads and writes use a consistency level, such as ONE, QUORUM or ALL, which sets how many replicas must answer. A factor of 3 with QUORUM tolerates one node failure while keeping reads consistent.

## 114: How do tenants in Weaviate affect the cluster resources?

Each active tenant is a shard with its own indexes, so the cluster holds many shards when there are many tenants. Weaviate can offload inactive tenants to cold storage and bring them back when they are used. Plan capacity for the number of active tenants, not the total number of tenants.

## 115: How do you migrate a Weaviate collection to a new schema?

Weaviate does not support every schema change in place. Add new properties, then backfill them by re-importing or updating objects. For changes that need a new vectorizer or index settings, create a new collection, copy the objects in batches, switch the app over, and delete the old collection.

## 116: How do you tune Weaviate's HNSW or flat index settings?

Pick the vector index type when you create the collection, and set its parameters such as `maxConnections`, `efConstruction` and the distance metric. For small tenants, the flat index can be a better choice than HNSW. Benchmark both on real queries before you choose, since a wrong index type costs a full re-index to fix.

## 117: How does Weaviate handle a vectorizer call that fails during import?

The import call reports per-object errors, and objects whose vectorization failed are not stored with a vector. Rate limits and timeouts from the model provider are the usual cause. Retry the failed objects in a smaller batch with backoff, and keep a list of failures so the import can resume.

## 118: What is the cost of running generative modules and reranking in Weaviate?

Generative and reranker modules call an external model for each query or each candidate set. That adds latency and per-call cost that a plain vector query does not have. Set a limit on the candidate set that goes to the reranker and cache results when the same query repeats.

## 119: How does Chroma store data on disk?

Chroma's local storage keeps the records, metadata and index files under the path you pass to the server. The vector index is a file-backed HNSW structure, and the metadata is kept in an embedded SQL store. Back up the whole path while the server is stopped, or use the server's own export options when you need a consistent copy.

## 120: How does Chroma handle concurrency in the local server?

The local server runs one process that serializes writes to its storage and serves reads from the same store. It works well for a single app instance and development, but it does not scale out. For several app instances or high write rates, run Chroma as a server with its own deployment or use Chroma Cloud.

## 121: How do you choose between Chroma's local client, server and Chroma Cloud?

The local persistent client runs in the same process as your code and suits notebooks and tests. A separate Chroma server suits a shared dev or small production setup you run yourself. Chroma Cloud suits production when you want hosting, backups and scaling managed for you. Pick the option that matches who runs the storage and how many writers you have.

## 122: How do Chroma embedding functions handle batching and retries?

The embedding function receives a list of texts and returns a list of vectors. Chroma calls it for each batch of add or query input, so the function should accept lists and return the same count. Provider SDKs usually retry on rate limits, but you should wrap the call with your own backoff when you run large imports.

## 123: What is the risk of mixing embedding functions in a Chroma collection?

If the embedding function changes after records are stored, new vectors and old vectors come from different spaces. Search results then look random for the mixed records. Store the embedding model name in the collection metadata, check it on every startup, and refuse to write when it does not match.

## 124: How do Chroma where filters use indexes?

Chroma filters metadata with an inverted index for equality and range checks on fields. Combined `$and` and `$or` conditions are evaluated against that index before the vector search runs. A filter on a field that many records share does little to narrow the search, so pick fields that split the data well.

## 125: How do you design a retrieval pipeline that uses more than one vector database?

Keep the application code behind one retrieval interface, so each backend is an adapter. Route data by the workload, such as a local Chroma store for dev and Qdrant for production. Keep ids and metadata shapes the same across backends, so the rest of the app does not care which one answered.

## 126: How do you guard a multi-tenant Qdrant collection against cross-tenant leaks?

Never accept a tenant id from the client without checking it against the authenticated user. Build the tenant filter on the server and add it to every query, including scroll, count, and delete calls. Test it with a second tenant's data and assert that no point from that tenant ever comes back.

## 127: How do you guard a multi-tenant Weaviate collection against cross-tenant leaks?

Resolve the tenant name on the server from the user's session and always call `withTenant` with that value. Do not build the tenant name from raw request input. Write tests that query with the wrong tenant and check that it returns nothing from the other tenant.

## 128: What are the main security settings for a Qdrant server?

Turn on API key authentication and use a read-only key for clients that only search. Keep the ports behind a private network or a proxy with TLS. Restrict snapshot and admin endpoints, since they can export all data.

## 129: What are the main security settings for Weaviate?

Enable authentication and authorization for the server, and give each service a role with only the collections and actions it needs. Use TLS for the connection, and keep module API keys in server environment variables. Audit the object and tenant access logs when the data is sensitive.

## 130: What are the security risks with Chroma Cloud and local Chroma?

Chroma Cloud needs an API key that grants access to a tenant and database, so keep it in a secret store and rotate it. Local Chroma has no built-in multi-user access control, so do not expose its port to the internet. Restrict the network path and put any shared server behind your own auth layer.

## 131: How do you store embeddings for personal data and handle deletion requests?

Keep the point or record id linked to the source record, so a deletion request can remove the vector by id or by the tenant filter. Test deletion end to end, including backups and snapshots, since old copies can keep the data. Record the deletion in an audit log.

## 132: How do you choose the distance metric for a new Qdrant collection?

Use the metric the embedding model was trained for, and check its documentation. Cosine is the common choice for text models, and Dot works when the vectors are already normalized and you want the cheapest compare. Verify the choice by comparing recall and ranking quality on a labeled test set, since the wrong metric can look fine on small samples.

## 133: How do you handle very large batch writes in Qdrant without hurting search?

Write in batches with `wait: false` and a steady rate, so the optimizer keeps up. Set a high indexing threshold during the bulk load, then restore it so the index builds once. Watch the optimizer status and pause the load if search latency climbs.

## 134: How do you design a sparse plus dense hybrid index in Qdrant?

Store a sparse vector for keywords and a dense vector for meaning in the same point, under two names. Use a prefetch step for each, fuse them with RRF or DBSF, and add a payload filter in the outer query. Tune each prefetch limit separately, since the sparse list and the dense list need different depth.

## 135: How does multi-vector search work in Qdrant and when do you use it?

Qdrant can store several vectors per point under one name, such as one vector per token or per image patch, and compare them with a multi-vector comparator such as max-sim. This suits late-interaction models like ColBERT. It stores more data per point, so measure the memory cost before you use it.

## 136: How do you add a reranker step in a RAG pipeline?

Fetch a larger set of candidates from the vector database, such as 50 or 100 chunks. Score each one against the query with a cross-encoder or a rerank model, then keep the top few for the prompt. Measure the latency, since reranking runs once per candidate.

## 137: How do you measure retrieval quality in a production RAG system?

Build a labeled set of queries with the chunks that should be returned. Track recall at k and mean reciprocal rank for each release of the index or model. Log real queries and sample them for review, because the labeled set always lags behind real usage.

## 138: How do you run a zero-downtime blue-green index swap?

Build the new index in a new collection while the old one serves traffic. Keep a stable alias or config value that the app reads, and switch it after the new index passes the recall checks. Keep the old collection for a rollback window before deleting it.

## 139: How do you back up and restore each of the three databases?

Qdrant uses collection and full storage snapshots, which you create through the API and restore on a cluster. Weaviate has backup modules that write to object storage, and you restore into a cluster with the same version. Chroma local storage is copied while the server is stopped, and Chroma Cloud backups are managed by the service.

## 140: How do you plan capacity for a Chroma or Qdrant node?

Measure the vector and index size on a sample of your real data, then scale it to the full dataset. Add headroom for growth, the optimizer, and snapshots. Load-test with the expected query rate and filters, since filtered queries use more CPU than plain ones.

## 141: What happens to search results when a replica is down in Qdrant?

If the shard has another healthy replica, queries are answered by that replica, so results stay the same. If a shard has no healthy replica, the query fails or returns partial results, depending on settings. Plan the replication factor for the failure you want to survive.

## 142: How do you monitor a vector database in production?

Track query latency at p50 and p99, error rates, memory use, disk use, and the number of points or objects per collection. Watch the optimizer or indexing queue, since a backlog makes new data invisible to search. Alert on recall drops from your periodic check, not only on system metrics.

## 143: How do you debug a query that returns fewer results than expected?

Check the filter first, since an overly strict payload filter removes most candidates. Then check that the vector size and metric match the collection, and that the new points are indexed. Compare the approximate results with an exact search to see whether the index is the cause.

## 144: How would you design a search for an app with millions of tenants?

Use one shared collection with a tenant key and a tenant index in Qdrant, or Weaviate multi-tenancy with an offload policy for cold tenants. Keep a small set of large tenants in their own collections if they need isolation or different settings. Put the tenant check in the server, and test that cold tenants load fast enough.

## 145: How would you migrate from Chroma in development to Qdrant in production?

Keep the retrieval interface the same and add a Qdrant adapter. Export the Chroma records with ids, vectors and metadata, then import them into Qdrant with the same ids and a mapped payload. Compare the top results for a sample of queries on both backends before you switch traffic.

## 146: How would you choose a database for a RAG app with strict latency targets?

Start with the query shape: pure vector, hybrid with filters, or multi-stage with reranking. Load test each candidate with your real vectors, filters and a realistic concurrency, and compare p99 latency and recall. Pick the one that meets the target with headroom, and keep the adapter layer so you can change it later.

## 147: How would you handle schema evolution for payloads in Qdrant?

Payloads are schemaless, so old and new points can have different fields. Add a `version` field to the payload, and write code that reads both shapes. Backfill old points with `setPayload` in batches when you need the new field in filters.

## 148: How would you design an ingestion pipeline that keeps the vector store in sync with the source database?

Use change data capture or an outbox table to get every insert, update and delete from the source. Apply each change to the vector store with an idempotent upsert or delete by id. Run a periodic reconciliation job that compares ids and counts, since a lost event would otherwise leave stale vectors in search.

## 149: How would you test a hybrid search change before shipping it?

Run the old and new configurations on the same labeled query set, and compare recall at k and ranking metrics. Check that filtered queries and tenant isolation still pass. Use a shadow run on sampled live traffic, then roll out behind a flag so you can switch back quickly.

## 150: Which vector database would you pick for a new team building a search feature, and why?

I would start with the query needs. For a small team that wants the simplest local setup and a prototype within days, Chroma is fast to start. For production with strong filters, named vectors and a rich query API, Qdrant is a solid pick. For a team that wants schema, built-in hybrid search, vectorizer modules and tenant management in one server, Weaviate fits well. I would test two candidates with real data and real filters before I commit, and keep the retrieval code behind an interface so the choice can change.
