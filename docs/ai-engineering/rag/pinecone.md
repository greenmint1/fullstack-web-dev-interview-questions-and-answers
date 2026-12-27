# Pinecone Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Pinecone's serverless indexes and the v9 Node.js SDK (`@pinecone-database/pinecone`, API version 2026-07). Pod-based indexes and the older integrated-records calls are labeled as legacy where candidates still meet them in real projects.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Pinecone?](#1-what-is-pinecone)
- [2: What is a vector database and why would you use one?](#2-what-is-a-vector-database-and-why-would-you-use-one)
- [3: What is an embedding?](#3-what-is-an-embedding)
- [4: What is an index in Pinecone?](#4-what-is-an-index-in-pinecone)
- [5: What is a dimension, and why does it matter?](#5-what-is-a-dimension-and-why-does-it-matter)
- [6: Which distance metrics does Pinecone support?](#6-which-distance-metrics-does-pinecone-support)
- [7: What is a namespace?](#7-what-is-a-namespace)
- [8: What is the default namespace?](#8-what-is-the-default-namespace)
- [9: What is a record?](#9-what-is-a-record)
- [10: What rules apply to record IDs?](#10-what-rules-apply-to-record-ids)
- [11: What does upsert mean?](#11-what-does-upsert-mean)
- [12: What happens to metadata when you upsert an existing ID?](#12-what-happens-to-metadata-when-you-upsert-an-existing-id)
- [13: What is a query?](#13-what-is-a-query)
- [14: What is topK?](#14-what-is-topk)
- [15: What does the includeMetadata option do?](#15-what-does-the-includemetadata-option-do)
- [16: What does the includeValues option do?](#16-what-does-the-includevalues-option-do)
- [17: What is fetch?](#17-what-is-fetch)
- [18: What is update?](#18-what-is-update)
- [19: What is delete?](#19-what-is-delete)
- [20: What is a metadata filter?](#20-what-is-a-metadata-filter)
- [21: Which metadata value types are allowed?](#21-which-metadata-value-types-are-allowed)
- [22: What is the metadata size limit?](#22-what-is-the-metadata-size-limit)
- [23: Which metadata filter operators exist?](#23-which-metadata-filter-operators-exist)
- [24: What is the Node.js SDK package called?](#24-what-is-the-nodejs-sdk-package-called)
- [25: How does the SDK find your API key?](#25-how-does-the-sdk-find-your-api-key)
- [26: How do you create the client?](#26-how-do-you-create-the-client)
- [27: What is a serverless index?](#27-what-is-a-serverless-index)
- [28: What is a pod-based index?](#28-what-is-a-pod-based-index)
- [29: Why does the cloud and region matter?](#29-why-does-the-cloud-and-region-matter)
- [30: How do you create a serverless index with the v9 SDK?](#30-how-do-you-create-a-serverless-index-with-the-v9-sdk)
- [31: What does the waitUntilReady option do?](#31-what-does-the-waituntilready-option-do)
- [32: How do you get a handle to an index for data operations?](#32-how-do-you-get-a-handle-to-an-index-for-data-operations)
- [33: What is deletion protection?](#33-what-is-deletion-protection)
- [34: What is a dense vector?](#34-what-is-a-dense-vector)
- [35: What is a sparse vector?](#35-what-is-a-sparse-vector)
- [36: What is hybrid search?](#36-what-is-hybrid-search)
- [37: What is integrated embedding?](#37-what-is-integrated-embedding)
- [38: What is Pinecone Inference?](#38-what-is-pinecone-inference)
- [39: What is reranking?](#39-what-is-reranking)
- [40: What are read units and write units?](#40-what-are-read-units-and-write-units)
- [41: What is storage billing?](#41-what-is-storage-billing)
- [42: What is a backup?](#42-what-is-a-backup)
- [43: How do you read a query score?](#43-how-do-you-read-a-query-score)
- [44: What is Pinecone Assistant?](#44-what-is-pinecone-assistant)
- [45: What is the API version header?](#45-what-is-the-api-version-header)
- [46: Why do some queries return fewer than topK matches?](#46-why-do-some-queries-return-fewer-than-topk-matches)
- [47: What does a query response look like?](#47-what-does-a-query-response-look-like)
- [48: What is a pod-based collection?](#48-what-is-a-pod-based-collection)
- [49: What is BYOC?](#49-what-is-byoc)
- [50: What is an index host?](#50-what-is-an-index-host)

### Moderate Questions (51-100)

- [51: How do you load a large set of records efficiently?](#51-how-do-you-load-a-large-set-of-records-efficiently)
- [52: How should you design metadata for filtering?](#52-how-should-you-design-metadata-for-filtering)
- [53: How do you filter by one value?](#53-how-do-you-filter-by-one-value)
- [54: How do you filter by a list of allowed values?](#54-how-do-you-filter-by-a-list-of-allowed-values)
- [55: How do you combine several conditions?](#55-how-do-you-combine-several-conditions)
- [56: How do you do numeric range filters?](#56-how-do-you-do-numeric-range-filters)
- [57: How do you filter on a missing field?](#57-how-do-you-filter-on-a-missing-field)
- [58: What happens if you put a null value in metadata?](#58-what-happens-if-you-put-a-null-value-in-metadata)
- [59: How do you use namespaces for multi-tenancy?](#59-how-do-you-use-namespaces-for-multi-tenancy)
- [60: When would you use a separate index instead of a namespace?](#60-when-would-you-use-a-separate-index-instead-of-a-namespace)
- [61: How do you delete all records for one tenant?](#61-how-do-you-delete-all-records-for-one-tenant)
- [62: How do you delete records by metadata filter?](#62-how-do-you-delete-records-by-metadata-filter)
- [63: How do you list record IDs in a namespace?](#63-how-do-you-list-record-ids-in-a-namespace)
- [64: How do you keep chunk IDs useful for updates?](#64-how-do-you-keep-chunk-ids-useful-for-updates)
- [65: What is a good chunking approach for RAG indexing?](#65-what-is-a-good-chunking-approach-for-rag-indexing)
- [66: What is the integrated embedding flow in v9?](#66-what-is-the-integrated-embedding-flow-in-v9)
- [67: What is the field map in the legacy integrated index?](#67-what-is-the-field-map-in-the-legacy-integrated-index)
- [68: What does the input type setting mean for an embedding model?](#68-what-does-the-input-type-setting-mean-for-an-embedding-model)
- [69: Why must you use the same embedding model for writes and reads?](#69-why-must-you-use-the-same-embedding-model-for-writes-and-reads)
- [70: How do you do hybrid search with separate dense and sparse values?](#70-how-do-you-do-hybrid-search-with-separate-dense-and-sparse-values)
- [71: How do you add reranking to a RAG search?](#71-how-do-you-add-reranking-to-a-rag-search)
- [72: Why is reranking often better than a larger topK?](#72-why-is-reranking-often-better-than-a-larger-topk)
- [73: How do you retry failed Pinecone calls?](#73-how-do-you-retry-failed-pinecone-calls)
- [74: What causes a dimension mismatch error and how do you fix it?](#74-what-causes-a-dimension-mismatch-error-and-how-do-you-fix-it)
- [75: How do you estimate read and write costs?](#75-how-do-you-estimate-read-and-write-costs)
- [76: How do you reduce read units?](#76-how-do-you-reduce-read-units)
- [77: How do you reduce write units?](#77-how-do-you-reduce-write-units)
- [78: What is a backup and how do you restore one?](#78-what-is-a-backup-and-how-do-you-restore-one)
- [79: Can you restore a backup with dedicated read capacity?](#79-can-you-restore-a-backup-with-dedicated-read-capacity)
- [80: What is dedicated read capacity?](#80-what-is-dedicated-read-capacity)
- [81: What does an on-demand index mean?](#81-what-does-an-on-demand-index-mean)
- [82: How do you import data from object storage?](#82-how-do-you-import-data-from-object-storage)
- [83: What does an import need that an upsert does not?](#83-what-does-an-import-need-that-an-upsert-does-not)
- [84: When should you use an import instead of upserts?](#84-when-should-you-use-an-import-instead-of-upserts)
- [85: How do you handle a query that returns stale results after an upsert?](#85-how-do-you-handle-a-query-that-returns-stale-results-after-an-upsert)
- [86: How do you test Pinecone code without a live index?](#86-how-do-you-test-pinecone-code-without-a-live-index)
- [87: How do you manage separate environments?](#87-how-do-you-manage-separate-environments)
- [88: How do you rotate API keys without downtime?](#88-how-do-you-rotate-api-keys-without-downtime)
- [89: How do you handle a request timeout on a large upsert?](#89-how-do-you-handle-a-request-timeout-on-a-large-upsert)
- [90: What do you check when query results look wrong?](#90-what-do-you-check-when-query-results-look-wrong)
- [91: How do you use the v6-era query call with a filter?](#91-how-do-you-use-the-v6-era-query-call-with-a-filter)
- [92: What is the Assistant file upload flow?](#92-what-is-the-assistant-file-upload-flow)
- [93: How do you use Assistant responses in your app?](#93-how-do-you-use-assistant-responses-in-your-app)
- [94: What is the difference between a vector query and a document search?](#94-what-is-the-difference-between-a-vector-query-and-a-document-search)
- [95: How do you update a document that has many chunks?](#95-how-do-you-update-a-document-that-has-many-chunks)
- [96: How do you keep metadata in sync with your primary database?](#96-how-do-you-keep-metadata-in-sync-with-your-primary-database)
- [97: How do you deal with duplicate content?](#97-how-do-you-deal-with-duplicate-content)
- [98: What is a good way to run a backfill when you change the embedding model?](#98-what-is-a-good-way-to-run-a-backfill-when-you-change-the-embedding-model)
- [99: What is the risk of using very large topK with filters?](#99-what-is-the-risk-of-using-very-large-topk-with-filters)
- [100: What would you check first when Pinecone costs jump?](#100-what-would-you-check-first-when-pinecone-costs-jump)

### Advanced Questions (101-150)

- [101: How does a serverless index separate storage and compute?](#101-how-does-a-serverless-index-separate-storage-and-compute)
- [102: Why can a query on a cold namespace be slower than on a warm one?](#102-why-can-a-query-on-a-cold-namespace-be-slower-than-on-a-warm-one)
- [103: How does approximate nearest neighbor search trade accuracy for speed?](#103-how-does-approximate-nearest-neighbor-search-trade-accuracy-for-speed)
- [104: How would you measure recall for your Pinecone index?](#104-how-would-you-measure-recall-for-your-pinecone-index)
- [105: What is the effect of normalizing vectors before upserting them?](#105-what-is-the-effect-of-normalizing-vectors-before-upserting-them)
- [106: How do filters interact with approximate search?](#106-how-do-filters-interact-with-approximate-search)
- [107: How do you design a multi-tenant system for a large number of tenants?](#107-how-do-you-design-a-multi-tenant-system-for-a-large-number-of-tenants)
- [108: What are the isolation risks in namespace-based multi-tenancy?](#108-what-are-the-isolation-risks-in-namespace-based-multi-tenancy)
- [109: How do you handle very hot tenants?](#109-how-do-you-handle-very-hot-tenants)
- [110: How do you rate limit calls to Pinecone from your app?](#110-how-do-you-rate-limit-calls-to-pinecone-from-your-app)
- [111: What does a write-heavy workload need?](#111-what-does-a-write-heavy-workload-need)
- [112: How do you make the indexing pipeline exactly-once?](#112-how-do-you-make-the-indexing-pipeline-exactly-once)
- [113: How do you handle schema changes to metadata?](#113-how-do-you-handle-schema-changes-to-metadata)
- [114: What is the risk of changing the chunking strategy?](#114-what-is-the-risk-of-changing-the-chunking-strategy)
- [115: How do you run an evaluation for a RAG pipeline that uses Pinecone?](#115-how-do-you-run-an-evaluation-for-a-rag-pipeline-that-uses-pinecone)
- [116: What affects query latency besides the index itself?](#116-what-affects-query-latency-besides-the-index-itself)
- [117: How do HTTP keep-alive and client reuse matter?](#117-how-do-http-keep-alive-and-client-reuse-matter)
- [118: What are the security steps for a Pinecone deployment?](#118-what-are-the-security-steps-for-a-pinecone-deployment)
- [119: What personal data concerns apply to vector stores?](#119-what-personal-data-concerns-apply-to-vector-stores)
- [120: How do you delete a user's data across a RAG system?](#120-how-do-you-delete-a-users-data-across-a-rag-system)
- [121: How do you think about the trade-off between dense and sparse indexes?](#121-how-do-you-think-about-the-trade-off-between-dense-and-sparse-indexes)
- [122: How would you choose the sparse model for hybrid search?](#122-how-would-you-choose-the-sparse-model-for-hybrid-search)
- [123: What happens if the reranker and the vector search disagree?](#123-what-happens-if-the-reranker-and-the-vector-search-disagree)
- [124: How do you choose the candidate count before reranking?](#124-how-do-you-choose-the-candidate-count-before-reranking)
- [125: What is a good approach to schema for document indexes?](#125-what-is-a-good-approach-to-schema-for-document-indexes)
- [126: What cannot be changed after an index is created?](#126-what-cannot-be-changed-after-an-index-is-created)
- [127: How do you migrate from a self-hosted vector store to Pinecone?](#127-how-do-you-migrate-from-a-self-hosted-vector-store-to-pinecone)
- [128: How do you validate that a migration preserved search quality?](#128-how-do-you-validate-that-a-migration-preserved-search-quality)
- [129: What is the operational risk of an index with many small namespaces?](#129-what-is-the-operational-risk-of-an-index-with-many-small-namespaces)
- [130: How do you handle a failed partial import or upsert job?](#130-how-do-you-handle-a-failed-partial-import-or-upsert-job)
- [131: What do you watch in production for a Pinecone-backed service?](#131-what-do-you-watch-in-production-for-a-pinecone-backed-service)
- [132: How do you debug a sudden drop in query quality?](#132-how-do-you-debug-a-sudden-drop-in-query-quality)
- [133: How would you design a disaster recovery plan for Pinecone?](#133-how-would-you-design-a-disaster-recovery-plan-for-pinecone)
- [134: What are the trade-offs of backups versus re-embedding from source?](#134-what-are-the-trade-offs-of-backups-versus-re-embedding-from-source)
- [135: What is BYOC and when would a customer need it?](#135-what-is-byoc-and-when-would-a-customer-need-it)
- [136: Why would a team choose Pinecone over running its own vector store?](#136-why-would-a-team-choose-pinecone-over-running-its-own-vector-store)
- [137: How do you design for vendor lock-in?](#137-how-do-you-design-for-vendor-lock-in)
- [138: How do you choose the batch size for a bulk write?](#138-how-do-you-choose-the-batch-size-for-a-bulk-write)
- [139: What is the effect of very large metadata on cost and speed?](#139-what-is-the-effect-of-very-large-metadata-on-cost-and-speed)
- [140: How do you handle a schema for multiple languages?](#140-how-do-you-handle-a-schema-for-multiple-languages)
- [141: How do you make search results explainable for users?](#141-how-do-you-make-search-results-explainable-for-users)
- [142: How would you test a filter for tenant isolation?](#142-how-would-you-test-a-filter-for-tenant-isolation)
- [143: What is a good way to version embeddings?](#143-what-is-a-good-way-to-version-embeddings)
- [144: How do you handle a model deprecation for an integrated embedding index?](#144-how-do-you-handle-a-model-deprecation-for-an-integrated-embedding-index)
- [145: What is the cost of keeping old data in the index?](#145-what-is-the-cost-of-keeping-old-data-in-the-index)
- [146: How do you design a retrieval API for an internal search product?](#146-how-do-you-design-a-retrieval-api-for-an-internal-search-product)
- [147: What is a common mistake in RAG systems that use a vector database?](#147-what-is-a-common-mistake-in-rag-systems-that-use-a-vector-database)
- [148: How do you decide between an on-demand index and dedicated read capacity?](#148-how-do-you-decide-between-an-on-demand-index-and-dedicated-read-capacity)
- [149: What is your approach to adopting a new Pinecone SDK version?](#149-what-is-your-approach-to-adopting-a-new-pinecone-sdk-version)
- [150: How would you explain Pinecone's architecture in a system design interview?](#150-how-would-you-explain-pinecones-architecture-in-a-system-design-interview)

---

# Easy Questions (1-50)

## 1: What is Pinecone?

Pinecone is a managed vector database. You store embeddings (arrays of numbers that represent meaning) and ask it for the records most similar to a query vector. Pinecone runs the servers, storage and scaling, so you only call its API.

## 2: What is a vector database and why would you use one?

A vector database stores embeddings and finds the nearest ones to a query by distance, not by exact match. It is the usual storage layer for semantic search, retrieval augmented generation (RAG), recommendations and duplicate detection. A normal database cannot rank rows by how close their meaning is to a question.

## 3: What is an embedding?

An embedding is a list of floating point numbers that an embedding model produces from text, images or other data. Inputs with similar meaning produce vectors that sit close together in the space. The model decides the meaning, and the database only measures distance.

## 4: What is an index in Pinecone?

An index is a named container for records. All records in one index share the same dimension and distance metric. You send every upsert and query to one index, and the index is the unit you create, configure, scale and delete.

## 5: What is a dimension, and why does it matter?

The dimension is the number of values in each vector, for example 1024 or 1536. Every record and every query vector in an index must have exactly that many values. If the sizes differ, the request fails, so you have to pick the dimension to match your embedding model when you create the index.

## 6: Which distance metrics does Pinecone support?

Pinecone supports `cosine`, `dotproduct` and `euclidean`. Cosine compares direction and ignores length, dot product also uses length, and euclidean uses straight-line distance. Use the metric the embedding model was trained for, and check the model's docs. Many text models return normalized vectors, where cosine and dot product give the same ranking.

## 7: What is a namespace?

A namespace is a partition inside one index. Records in one namespace are invisible to queries sent to another namespace. Namespaces are a cheap way to split data by tenant, customer, environment or document collection without creating a new index.

## 8: What is the default namespace?

If you do not name a namespace, Pinecone writes and reads the default namespace. In the Node.js SDK its name is the empty string. Most small projects use it, but it is easy to mix data up later, so many teams name every namespace on purpose.

## 9: What is a record?

A record is the basic stored item. It has an `id` (a string), `values` (the dense vector), optional sparse values for keyword-style matching, and optional `metadata` (a small object of key and value pairs). The SDK calls the items you send in an upsert `records`.

## 10: What rules apply to record IDs?

IDs are strings and must be unique within a namespace. Reusing an ID replaces the older record. Choose IDs from your source system, such as a document ID plus a chunk number, so you can find, update and delete the same data later.

## 11: What does upsert mean?

Upsert means "insert or update". If the ID does not exist, Pinecone adds the record. If it does, Pinecone overwrites it. Upserts are the normal way to load and refresh data, and running the same upsert twice leaves the same result.

## 12: What happens to metadata when you upsert an existing ID?

The whole record is replaced, including its metadata. If you send only new metadata, the old values that you did not include are gone. Use `update` when you only want to change some fields of a record.

## 13: What is a query?

A query sends a vector and asks for the `topK` most similar records in one namespace. It returns matches with an `id`, a `score` and, when you ask for it, metadata. The query is the core read operation in Pinecone.

## 14: What is topK?

`topK` is how many matches the query returns. Pinecone allows a maximum of 10,000 per query, but large values cost more time, memory and read units. Most RAG systems ask for 5 to 50 matches and rerank or filter them afterwards.

## 15: What does the includeMetadata option do?

When `includeMetadata` is `true`, each match includes its metadata object. It is off by default, so the response stays small. Turn it on only when your code needs the metadata, and turn off `includeValues` too if you do not need the stored vectors back.

```js
import { Pinecone } from "@pinecone-database/pinecone";

const pc = new Pinecone(); // reads PINECONE_API_KEY from the environment
const index = pc.index({
  host: process.env.PINECONE_INDEX_HOST,
  namespace: "articles",
});

const result = await index.query({
  vector: queryEmbedding, // an array of numbers with the index dimension
  topK: 5,
  includeMetadata: true,
});

for (const match of result.matches) {
  console.log(match.id, match.score, match.metadata?.title);
}
```

## 16: What does the includeValues option do?

It asks Pinecone to return the stored vector for each match. The response gets much larger because every match carries its full array of numbers. Leave it off unless you need to compare vectors in your own code.

## 17: What is fetch?

Fetch reads records by their IDs, so you get the stored values and metadata back without running a similarity search. Use it to check whether a record exists or to read a known item. Fetch is an exact lookup, not a ranked result list.

## 18: What is update?

Update changes one record by its ID. You can change its values, sparse values or metadata without sending the whole record again. It is useful when only the metadata changed, for example when a document is marked as archived.

## 19: What is delete?

Delete removes records from an index. You can delete by a list of IDs, by a metadata filter, or remove every record in a namespace. Deletes are a write operation and are billed by the size of the request.

## 20: What is a metadata filter?

A metadata filter is a condition on the metadata fields, for example `{ genre: { $eq: 'drama' } }`. Pinecone applies it during the search, so only matching records can be returned. Filters let you narrow results by tenant, date, language or status without changing the vectors.

## 21: Which metadata value types are allowed?

Metadata values can be strings, numbers, booleans and lists of strings. Nested objects are not allowed as values, so flatten them, for example `author_name` instead of `author: { name }`. Keep the keys short and consistent, since filters refer to them by name.

## 22: What is the metadata size limit?

Pinecone allows 40 KB of metadata per record. Keep metadata for filtering and display. Store long text, such as a whole document body, in your own database and keep only an ID or a short excerpt in Pinecone.

## 23: Which metadata filter operators exist?

The filter language uses operators with a `$` prefix. The common ones are `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$exists`, `$and` and `$or`. Check the metadata filtering guide for the current list, because operators are added over time.

## 24: What is the Node.js SDK package called?

The package is `@pinecone-database/pinecone`. Install it with `npm install @pinecone-database/pinecone`. It is written in TypeScript and ships its own types, so you do not need separate type packages for normal use.

## 25: How does the SDK find your API key?

`new Pinecone()` reads the `PINECONE_API_KEY` environment variable when you do not pass a key. Keep the key on the server. Do not put it in front-end code, because anyone who loads the page can read it.

## 26: How do you create the client?

```js
import { Pinecone } from "@pinecone-database/pinecone";

const pc = new Pinecone({ apiKey: process.env.PINECONE_API_KEY });
```

The `apiKey` option is optional when the environment variable is set. The client is safe to create once and reuse in your app.

## 27: What is a serverless index?

A serverless index stores data and runs compute on Pinecone's shared infrastructure. You do not choose pods or sizes. You pay for usage (read units, write units and storage), and capacity grows with your data. Serverless is the default choice for new projects.

## 28: What is a pod-based index?

A pod-based index runs on fixed units of capacity called pods. You choose the pod type and count when you create it, and you pay for them per hour. Pod-based indexes are legacy for new work, since serverless covers most cases. You will still see them in older projects.

## 29: Why does the cloud and region matter?

You pick a cloud provider and region when you create a serverless index. The region should be close to your application servers, because each query makes a network round trip. Some features, such as certain embedding models, are only offered in some regions.

## 30: How do you create a serverless index with the v9 SDK?

```js
import { Pinecone } from "@pinecone-database/pinecone";

const pc = new Pinecone();

const model = await pc.indexes.create({
  name: "articles",
  schema: {
    fields: {
      _values: { type: "dense_vector", dimension: 1024, metric: "cosine" },
    },
  },
  deployment: { deploymentType: "managed", cloud: "aws", region: "us-east-1" },
  waitUntilReady: true,
});

console.log(model.host); // the host you use to create the data handle
```

The `schema` and `deployment` objects are the v9 shape. Index names use lowercase letters, numbers and hyphens.

## 31: What does the waitUntilReady option do?

It makes `indexes.create` wait until the index accepts requests. Without it, the call returns while the index is still starting, and your first upsert may fail. If you do not wait, poll the index status before writing.

## 32: How do you get a handle to an index for data operations?

Use the host that the create call returned:

```js
const index = pc.index({ host: model.host, namespace: "articles" });
```

The `namespace` option sets the default namespace for every call on that handle. You can make a separate handle for each tenant or collection.

## 33: What is deletion protection?

Deletion protection is an index setting, `deletion_protection`, that blocks a delete of the whole index while it is on. It is disabled by default. Turn it on for production indexes, so a script with the wrong name cannot remove them by mistake.

## 34: What is a dense vector?

A dense vector has a value for every dimension, and most of the values are non-zero. Embedding models produce dense vectors, and they capture meaning. Dense search is good at finding paraphrases, but it can miss exact product codes and rare names.

## 35: What is a sparse vector?

A sparse vector has a value only for the terms that appear in the text, and most positions are zero. Methods such as BM25 and SPLADE produce them. Sparse vectors capture exact keywords, which makes them good for names, codes and rare words.

## 36: What is hybrid search?

Hybrid search combines a dense score (meaning) and a sparse score (keywords) so you get the strengths of both. You can store both kinds of values on each record, then merge the scores with a fixed weight. Many teams start with dense search and add sparse only when exact terms are missed.

## 37: What is integrated embedding?

Integrated embedding means Pinecone creates the vectors for you. You declare an `embed` setting on a text field when you create the index, then send plain text. Pinecone runs the embedding model at write time and at query time, so your application does not call a separate embedding API.

## 38: What is Pinecone Inference?

Pinecone Inference is the set of hosted models that you call through Pinecone's API. It includes embedding models for integrated embedding and reranking models. You pay for it through the same account, and you do not run the models yourself.

## 39: What is reranking?

A reranker is a model that reads the query and each candidate document together, then gives a better relevance score than vector distance alone. You fetch a larger set with a vector query, such as 50 matches, then keep the top 5 after reranking. Reranking usually improves answer quality in RAG at the cost of one more call.

## 40: What are read units and write units?

Read units (RUs) and write units (WUs) are the billing units for serverless indexes. A query or fetch uses read units, and an upsert, update or delete uses write units based on the size of the request. Storage is billed separately per GB per month. Check the pricing page for current rates.

## 41: What is storage billing?

Storage is billed by the size of your index data, measured in GB per month. It covers all namespaces together. A large number of small records costs about the same as a small number of large records with the same total size, so store only what you search.

## 42: What is a backup?

A backup is a copy of an index at a point in time. You can restore it into a new index, which is useful for recovery and for testing changes. Backups are a serverless feature. The older "collections" feature belongs to pod-based indexes.

## 43: How do you read a query score?

For `cosine` and `dotproduct`, a higher score means more similar. For `euclidean`, a lower score means closer, so the ranking goes the other way. Scores from different metrics cannot be compared directly, and a score is only meaningful inside one index.

## 44: What is Pinecone Assistant?

Pinecone Assistant is a managed RAG service. You upload files, Pinecone chunks, embeds and stores them, and you ask questions through an API that returns an answer with citations. It is a good fit when you want the whole pipeline managed. Teams that need full control over chunking or ranking usually build their own pipeline on the index API.

## 45: What is the API version header?

Pinecone's REST API is versioned by date, for example `2026-07`, and the request sends it in the `X-Pinecone-Api-Version` header. The SDK sends the header for you. Pin the SDK version in `package.json`, so an upgrade does not change behavior without you knowing.

## 46: Why do some queries return fewer than topK matches?

A query can only return records that exist in the namespace and that pass the filter. If the namespace has fewer records than `topK`, or the filter matches only a few records, you get fewer matches. Check the record count and the filter first, because a too-strict filter is the most common cause.

## 47: What does a query response look like?

The response has a `matches` array. Each match has `id` and `score`, plus `metadata` or `values` if you asked for them. Your code reads the matches in the order Pinecone returns them, which is by score.

## 48: What is a pod-based collection?

A collection is a static snapshot of a pod-based index. You can create one from an index, then start a new index from it. Collections are legacy and apply only to pod-based indexes, not to serverless ones.

## 49: What is BYOC?

Bring your own cloud (BYOC) runs the Pinecone data plane inside your own cloud account, so the vector data stays in your environment. Its availability and preview status have changed over time, so check the current release notes before promising it to a customer.

## 50: What is an index host?

The index host is the URL that the data operations go to, for example an `*.svc.*.pinecone.io` address. The control plane creates the index, and the host is where you send upserts and queries. The SDK's `pc.index({ host })` call takes that URL, so store it in configuration instead of building it by hand.

---

# Moderate Questions (51-100)

## 51: How do you load a large set of records efficiently?

Send upserts in batches rather than one record per request. A few hundred records per call is a common starting point, and you should stay under the per-request size limit in the operations limits page. Run a few batches in parallel with a small concurrency limit, and retry the ones that fail. Upserts with the same IDs are safe to repeat.

```js
import { Pinecone } from "@pinecone-database/pinecone";

const pc = new Pinecone();
const index = pc.index({
  host: process.env.PINECONE_INDEX_HOST,
  namespace: "articles",
});

function chunks(list, size) {
  const out = [];
  for (let i = 0; i < list.length; i += size) out.push(list.slice(i, i + size));
  return out;
}

for (const batch of chunks(records, 200)) {
  await index.upsert({ records: batch });
}
```

## 52: How should you design metadata for filtering?

Add only the fields you filter or display on, and give them simple types. Use the same key names across records, such as `tenant_id`, `doc_type` and `published_year`. Store numbers as numbers, not strings, so `$gte` comparisons work. Avoid putting raw text or whole documents in metadata, since the 40 KB limit and cost both grow with it.

## 53: How do you filter by one value?

Use `$eq` with the field name. In the v9 SDK the document search API accepts a `filter` object:

```js
const results = await index.documents.search({
  scoreBy: [{ type: "embed", field: "body", query: "healthy breakfast ideas" }],
  filter: { doc_type: { $eq: "recipe" } },
  topK: 10,
  includeFields: ["body", "doc_type"],
});
```

Check the filtering guide for the exact field shape, because the SDK reference is the source of truth for each call.

## 54: How do you filter by a list of allowed values?

Use `$in` with an array. It matches a record if the field equals any value in the list. For example, `{ lang: { $in: ['en', 'de'] } }` returns records in either language. Each `$in` accepts up to 10,000 values.

## 55: How do you combine several conditions?

Wrap the conditions in `$and` or `$or`. Put tenant checks in `$and` with the other filters, so a bug in one condition cannot leak records from another tenant. Keep the expressions short, because very deep filters are harder to debug and to test.

```js
filter: {
  $and: [
    { tenant_id: { $eq: 'acme' } },
    { published_year: { $gte: 2024 } },
  ],
}
```

## 56: How do you do numeric range filters?

Use `$gt`, `$gte`, `$lt` and `$lte` on number fields. A date stored as a Unix timestamp in seconds works well with these operators. Store dates as numbers instead of ISO strings if you need range queries, because string comparison does not follow calendar order.

## 57: How do you filter on a missing field?

Use `$exists` with `true` or `false`. A record that has no `archived` key does not match `{ archived: { $eq: false } }` in every setup, so write the filter you mean with `$exists` when the field may be missing. Test the exact behavior on a small sample before you ship the filter.

## 58: What happens if you put a null value in metadata?

Pinecone does not store null metadata values. Remove the key from the object instead of sending `null`. In your code, build the metadata object with only the keys that have a value.

## 59: How do you use namespaces for multi-tenancy?

Give each tenant its own namespace, such as `tenant-acme`, and create the index handle with that namespace. Every query, upsert and delete then stays inside the tenant. This is the usual pattern when there are many tenants, and the namespace name must be set by your server, never by the client request.

## 60: When would you use a separate index instead of a namespace?

Use a separate index when tenants need different dimensions, different embedding models, different regions or different deletion and backup rules. Namespaces share one index's settings, so they cannot give each tenant its own metric or model. An index per tenant is much more to manage, so use it only when the difference is real.

## 61: How do you delete all records for one tenant?

Delete the namespace contents with a namespace delete-all call on the namespace handle. This is a single operation, so it is much better than listing every ID and deleting them in batches. Use the SDK reference for the exact method, because the call names have changed between SDK versions.

## 62: How do you delete records by metadata filter?

Use a delete with a filter. It removes every record that matches the condition in the namespace. Test the filter with a query first, since a delete with a wrong filter cannot be undone unless you have a backup.

## 63: How do you list record IDs in a namespace?

Use the list call with an optional prefix and pagination. It returns IDs in pages and gives a token for the next page. Use it to find records by an ID prefix, such as all chunks of one document (`doc-42#`). Listing is for maintenance jobs, not for user-facing reads.

## 64: How do you keep chunk IDs useful for updates?

Build the ID from the source document ID and the chunk position, for example `doc-42#0001`. When the document changes, you can list the old IDs by prefix, delete the ones that no longer exist, and upsert the new chunks. A random ID would leave stale chunks behind after every edit.

## 65: What is a good chunking approach for RAG indexing?

Split documents into chunks of a size that fits your embedding model and your prompt budget, often a few hundred tokens. Overlap neighboring chunks a little so that a sentence cut at a boundary still appears whole in one chunk. Store the source ID, the position and a short title in metadata, so the answer can cite its source.

## 66: What is the integrated embedding flow in v9?

Declare an `embed` setting on a text field when you create the index, then upsert documents with plain text and search with plain text:

```js
const model = await pc.indexes.create({
  name: "support-docs",
  schema: {
    fields: {
      body: { type: "string", embed: { model: "llama-text-embed-v2" } },
    },
  },
  deployment: { deploymentType: "managed", cloud: "aws", region: "us-west-2" },
  waitUntilReady: true,
});

const index = pc.index({ host: model.host, namespace: "help-center" });

await index.documents.upsert({
  documents: [
    {
      _id: "faq-1",
      body: "You can reset your password from the login page.",
      category: "account",
    },
  ],
});

const results = await index.documents.search({
  scoreBy: [
    { type: "embed", field: "body", query: "how do I change my password" },
  ],
  topK: 3,
  includeFields: ["body", "category"],
});
```

The embedding happens inside Pinecone, so your app never handles the vectors for this path.

## 67: What is the field map in the legacy integrated index?

In the legacy integrated index created with `createForModel`, `field_map` maps the key `text` to the name of the document field to embed, for example `{ text: 'chunk_text' }`. It is set when the index is created and cannot be changed later. New work should use the schema with `embed` on a string field, which is the document index model.

## 68: What does the input type setting mean for an embedding model?

Many asymmetric embedding models take a different `input_type` for documents (`passage`) and for queries (`query`). The model uses the flag to build better vectors for each side. Pinecone accepts these as write and read parameters on the embedding config, so documents and queries get the right type without extra code.

## 69: Why must you use the same embedding model for writes and reads?

Vectors from different models live in different spaces, so distances between them mean nothing. If you index with one model and query with another, results look random. When you change models, create a new index or namespace, re-embed all the data and switch over once it is ready.

## 70: How do you do hybrid search with separate dense and sparse values?

Store a dense vector and a sparse vector on each record, then run both in a query and combine the scores. A simple way is to scale the dense vector and the sparse vector by a weight `alpha` between 0 and 1 before the query. You tune `alpha` on a test set of real queries, because the best value depends on your data.

## 71: How do you add reranking to a RAG search?

Run a vector query or document search for a larger candidate set, such as 50 matches. Send the query text and the candidate texts to a reranking model in Pinecone Inference, then keep the top few by the new score. Check the SDK reference for the rerank call in your SDK version, because the method name has changed across releases.

## 72: Why is reranking often better than a larger topK?

A larger topK only gives you more candidates, not better ordering. The vector score is an approximation of relevance, while a reranker reads the query and the text together. A small, reranked set usually gives better answers than a large unsorted one, and it keeps the prompt short.

## 73: How do you retry failed Pinecone calls?

Retry on network errors, timeouts and rate-limit responses (HTTP 429), using exponential backoff with jitter. Do not retry validation errors such as a wrong dimension, because they fail every time. Because upserts with the same ID are idempotent, retrying an upsert is safe.

```js
async function withRetry(fn, attempts = 5) {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.status === 429 || err.status >= 500;
      if (!retryable || i === attempts - 1) throw err;
      const wait = 2 ** i * 200 + Math.random() * 100;
      await new Promise((r) => setTimeout(r, wait));
    }
  }
}
```

## 74: What causes a dimension mismatch error and how do you fix it?

The vector you send has a different number of values than the index dimension. The usual causes are switching embedding models, truncating a vector by mistake or using a model's output size with the wrong option. Check the model output size, compare it with the index's dimension in its description, and recreate the index if the models must change.

## 75: How do you estimate read and write costs?

Estimate the write units from the total size of the records you upsert, plus the number of update and delete calls. Estimate read units from the number of queries, the topK value and the size of the returned data, because each query returns more data with larger metadata or values. Measure a real workload with a small test index, then scale the numbers.

## 76: How do you reduce read units?

Return only what you need: turn off `includeValues`, turn off `includeMetadata` when it is not used, and lower `topK`. Cache repeated query results in your app for a short time when the same questions repeat. Reranking a smaller candidate set also keeps your read volume lower than a large topK.

## 77: How do you reduce write units?

Upsert only the records that changed. Keep the record size small by moving long text out of metadata. Use `update` for metadata-only changes when that is smaller than a full upsert, and batch the writes so the per-request overhead is shared.

## 78: What is a backup and how do you restore one?

A backup is a point-in-time copy of a serverless index. You create the backup from the index, then create a new index from it when you need to recover or test. The restored index has its own name and host, so you point your app at the new host after the restore finishes.

## 79: Can you restore a backup with dedicated read capacity?

The 2026-07 API lets you set a read capacity option when you create an index from a backup. You can choose on-demand capacity or dedicated read nodes at restore time. Check the reference for the current parameter names, since the option is newer than most SDK examples online.

## 80: What is dedicated read capacity?

Dedicated read nodes (DRN) give an index a fixed amount of read capacity, billed per hour, instead of billing read units per query. Reads are not subject to the on-demand read rate limits. Writes use the same path and limits in both modes. Dedicated read nodes suit high, steady query traffic, while on-demand suits spiky or low traffic.

## 81: What does an on-demand index mean?

On-demand means reads and writes are billed per unit, and the index scales with the traffic. There is no fixed hourly cost for read capacity. It is the default for new serverless indexes, and it is the simplest choice to start with.

## 82: How do you import data from object storage?

Put Parquet files in an S3, Google Cloud Storage or Azure Blob location, with the right columns for ID, values and metadata. Create a storage integration that gives Pinecone read access, then start an import that points at the bucket prefix. The import is asynchronous, so you poll its status until it finishes.

## 83: What does an import need that an upsert does not?

An import writes a whole namespace from files, so each namespace needs its own prefix. The import creates a new namespace, so you cannot import into one that already exists. The files must use the Parquet format with the expected column names. Check the import guide for the current requirements, because the supported sources and formats have grown over time.

## 84: When should you use an import instead of upserts?

Use an import for large one-time loads, such as millions of vectors from an existing pipeline. It skips the cost of building many API requests, and it is much faster for bulk data. Use upserts for ongoing changes, since imports only create new namespaces.

## 85: How do you handle a query that returns stale results after an upsert?

Writes are not instant. A record can take a short time to become visible to queries after the upsert returns. Keep this in mind for tests and for user flows, where a write is followed by an immediate read. Add a short wait or a retry in the test, and tell the user that new content appears after a brief delay.

## 86: How do you test Pinecone code without a live index?

Put the Pinecone calls behind a small interface in your code, such as `searchChunks(query, tenant)` and `upsertChunks(chunks)`. Test your logic with a fake that returns fixed matches. Run a few integration tests against a real test index in its own project, and delete its namespaces after each run.

## 87: How do you manage separate environments?

Create one index per environment, such as `articles-dev`, `articles-staging` and `articles-prod`, each with its own API key. Keep the index host in configuration, not in code. Use separate projects in the Pinecone console, so an API key for dev cannot touch production data.

## 88: How do you rotate API keys without downtime?

Create a new key, deploy the app with the new key in configuration, confirm the traffic moved, then delete the old key. Pinecone allows more than one active key per project, which makes this rollout simple. Store keys in your secret manager, not in source control.

## 89: How do you handle a request timeout on a large upsert?

Split the batch into smaller pieces and retry each piece with backoff. An upsert with the same IDs is idempotent, so a retry after a timeout does not create duplicates. Log the failed batch IDs, so you can rerun only that part of the job.

## 90: What do you check when query results look wrong?

Check the namespace first, then the metric, then the embedding model and its input type. Confirm that the filter matches what you expect. Print the top few matches with their scores and metadata, and read the text of each one. Most "bad search" bugs come from the wrong namespace, a filter that is too strict or a mix of models.

## 91: How do you use the v6-era query call with a filter?

Older code often passes the filter in the vector query itself:

```js
const result = await index.query({
  vector: queryEmbedding,
  topK: 5,
  filter: { tenant_id: { $eq: "acme" } },
  includeMetadata: true,
});
```

This is the v6 shape and still shows up in many tutorials. For new code on v9, check the reference for the query options before you copy it.

## 92: What is the Assistant file upload flow?

With Pinecone Assistant, you create an assistant, then upload files to it. Pinecone processes each file into chunks, embeds them and makes them searchable. You check the file status until it is ready, then ask questions through the chat call. Answers include citations that point back to the source files.

## 93: How do you use Assistant responses in your app?

Show the answer with its citations, so users can open the source. Keep the assistant's name and file IDs in your database, so you can list, replace or delete files later. Assistant is a managed pipeline, so review its answers with real questions before you rely on it in production.

## 94: What is the difference between a vector query and a document search?

A vector query takes a vector you computed and returns the nearest records. A document search works on a document index with an `embed` or `sparse_embed` field. It takes text or a score specification, can filter and returns chosen fields. For integrated embedding, the document search is the path to use.

## 95: How do you update a document that has many chunks?

Delete the chunks by their document prefix, then upsert the new chunks. This is simpler than diffing chunk by chunk, but it means a short window where the document has no chunks. If that matters, upsert the new chunks under a new version prefix, switch the query filter and delete the old version later.

## 96: How do you keep metadata in sync with your primary database?

Store the record ID in your database and the metadata in Pinecone as a copy. When the source changes, update the matching record in Pinecone in the same job. Run a periodic reconciliation job that compares counts and IDs, since a crash between the two writes can leave them out of step.

## 97: How do you deal with duplicate content?

Hash the normalized text of each chunk and use the hash as the ID or in metadata. Upserting the same chunk again then overwrites the same record instead of adding a copy. Duplicates waste storage, read units and search results, so catch them before embedding, since embedding costs more than storage.

## 98: What is a good way to run a backfill when you change the embedding model?

Create a new index with the new model and the same dimension, or a new namespace in a test index. Re-embed the data in batches, run the query tests against the new index, then move traffic with a config switch. Keep the old index until you are confident, then delete it.

## 99: What is the risk of using very large topK with filters?

A large topK with a strict filter can cost more reads, and the results can include weak matches that add noise to the prompt. The filter applies to a set of candidates, so a narrow filter may return fewer matches than you expect. Test recall and answer quality with the real filter, rather than assuming the filter is free.

## 100: What would you check first when Pinecone costs jump?

Check which operation grew: reads, writes or storage. Look for a loop that upserts the same records on every request, a job that re-embeds the whole corpus every night, or queries that return large metadata. Fix the source of the extra calls before you change plans or indexes.

---

# Advanced Questions (101-150)

## 101: How does a serverless index separate storage and compute?

Serverless indexes keep the data in object storage and load the parts they need into memory and local caches to answer queries. Writes are batched into new files, and background work merges them over time. Because storage and compute scale separately, you pay for stored data by the GB and for reads and writes by the unit, instead of for idle servers.

## 102: Why can a query on a cold namespace be slower than on a warm one?

Data that has not been read recently may need to be fetched from storage before the search can run. The first queries after a long idle period take longer, and the latency falls as caches fill. Measure cold and warm latency separately when you set your timeouts and SLOs.

## 103: How does approximate nearest neighbor search trade accuracy for speed?

Exact search compares the query with every vector, which is too slow at scale. Approximate search builds an index structure that visits only a small part of the data, so it returns most of the true nearest neighbors much faster. You measure this as recall: the share of the true top results the approximate search finds. Higher recall costs more time and resources.

## 104: How would you measure recall for your Pinecone index?

Build a test set of queries with known relevant records, either from labeled data or from an exact brute force search over a sample. Run the same queries against Pinecone and compare the returned IDs with the expected set. Track recall at your chosen topK, and rerun the test after each change to the data, the metric or the model.

## 105: What is the effect of normalizing vectors before upserting them?

Normalized vectors have length 1, so cosine similarity and dot product give the same ranking. Normalizing lets you use the cheaper dot product metric without changing results, when the model is built for cosine. If the model returns unnormalized vectors and you use dot product, longer vectors may dominate the ranking, which is often not what you want.

## 106: How do filters interact with approximate search?

A filter can make the search harder, because the nearest vectors may not match the condition. A very selective filter can leave few candidates, so recall and result count drop. Pinecone handles filters during the search, but you should test narrow filters with real data, and widen the candidate pool with a larger topK when a filter matches only a small part of the namespace.

## 107: How do you design a multi-tenant system for a large number of tenants?

Use one namespace per tenant inside a shared index, and set the namespace from the authenticated session on the server. Keep a tenant catalog in your own database that maps tenant IDs to namespace names and states, such as active or deleting. Track the record count per tenant for quotas, and add a metadata check on each query as a second guard against a bad namespace value.

## 108: What are the isolation risks in namespace-based multi-tenancy?

A namespace is a logical partition, not a security boundary by itself. A bug that builds the wrong handle or passes a client-supplied namespace can read another tenant's data. Guard this in your code: derive the namespace from the verified user, never from request input, and add tests that try to read across tenants. For strict isolation, use separate indexes or separate API keys per tenant.

## 109: How do you handle very hot tenants?

A tenant with far more traffic than the others can fill the shared quota and slow down neighbors. Give hot tenants their own index, or move them to dedicated read capacity. Cache their most common queries in your app, and track per-tenant usage so you see the problem before it affects others.

## 110: How do you rate limit calls to Pinecone from your app?

Put a token bucket or a queue in front of the Pinecone client, sized to the limits of your plan. Apply limits per tenant as well as globally, so one tenant cannot use the whole budget. Return a clear "try again later" response to the user when your own limiter rejects a call, and do not let the requests pile up in memory.

## 111: What does a write-heavy workload need?

Write-heavy workloads need large, well-formed batches, a queue that absorbs spikes, and idempotent IDs so retries are safe. Check the write rate limits for your plan, and measure the write units for your typical record size. Keep the metadata small, since larger records cost more to write and store.

## 112: How do you make the indexing pipeline exactly-once?

Exact-once delivery across a queue and an API is hard to guarantee. In practice, make each write idempotent: use a deterministic record ID, such as a hash of the source document and chunk number, and upsert the same content to the same ID. A retry or a duplicate message then overwrites the same record, so the end state is correct even when the work runs twice.

## 113: How do you handle schema changes to metadata?

Metadata is schemaless, so old and new records can have different keys. Add a `schema_version` field to each record, and make your query code handle both shapes during the migration. Run a backfill job that rewrites old records to the new shape, and remove the old handling after the backfill is complete.

## 114: What is the risk of changing the chunking strategy?

A new chunking strategy produces new IDs and new boundaries, so the old and new chunks can both exist and return duplicate answers. Plan the change as a new namespace: build the full set with the new chunks, validate the answers, switch the query namespace and then delete the old one. Keeping the switch to one config value makes rollback quick.

## 115: How do you run an evaluation for a RAG pipeline that uses Pinecone?

Build a golden set of questions with expected source documents and, if you can, reference answers. For each change, measure retrieval recall at k, the rank of the first relevant chunk, and answer quality with a grader. Keep the set fixed across runs, so results can be compared, and store the scores with the config version that produced them.

## 116: What affects query latency besides the index itself?

The embedding call, the network round trip, the size of the response and the reranking step often add more time than the vector search. Co-locate the app and the index in the same cloud and region, reuse the client and its connections, and request only the fields you need. Measure each stage separately before tuning the index.

## 117: How do HTTP keep-alive and client reuse matter?

Each new TLS connection adds latency, so a client that creates a new connection per request is slow. Create one Pinecone client per process, reuse it, and let the SDK keep connections alive. In serverless functions, create the client outside the handler, so warm invocations reuse it.

## 118: What are the security steps for a Pinecone deployment?

Use a separate API key per environment, store keys in a secret manager, and rotate them on a schedule. Keep calls on the server, never in browsers or mobile apps. Limit what each key can do by using project scopes, and log which key made each call. Turn on deletion protection for production indexes.

## 119: What personal data concerns apply to vector stores?

Embeddings and metadata can carry personal data, and a deleted user's data must be removed from the index as well as from your database. Keep a record ID map so you can delete a user's records by ID or by a metadata filter. Store as little identifying data in metadata as you can, and document how long each record stays in the index.

## 120: How do you delete a user's data across a RAG system?

Find every record linked to the user in your source database, then delete the matching IDs in Pinecone and the source rows in your database. Also delete any cached answers and logs that include the text. Run the job from a queue with retries, and keep an audit record that shows the deletion finished.

## 121: How do you think about the trade-off between dense and sparse indexes?

A dense-only index is simpler, cheaper to query and works well for meaning-based search. A sparse or hybrid setup helps when users search for exact codes, names or rare terms. Hybrid search doubles the stored values and adds a fusion step, so add it only after a test shows the dense results miss important exact matches.

## 122: How would you choose the sparse model for hybrid search?

Test a sparse model on your own queries and compare the recall with dense search alone. Check that the model's tokenization fits your language, since keyword matching breaks for languages that do not use spaces. Keep the sparse values in the same index as the dense values only if the query path can merge them, because splitting them across indexes adds latency.

## 123: What happens if the reranker and the vector search disagree?

The reranker's score is the final ordering, so the vector score only decides which candidates reach the reranker. A reranker can move a lower-ranked candidate to the top, which is the point of the step. If it keeps dropping relevant results, increase the candidate count or check whether the candidate text sent to the reranker holds the answer.

## 124: How do you choose the candidate count before reranking?

Pick a candidate count that gives the reranker enough room to find the right result, often 20 to 100, and measure recall against the rerank cost and latency. A larger count raises reranking time and read units. Choose the smallest count where the answer quality stops improving on your evaluation set.

## 125: What is a good approach to schema for document indexes?

Declare only the fields that are embedded or filtered, with types that match their use. Use `string` for text that you embed or search by keyword, and typed fields for numbers, booleans and dates that you filter by range. Keep field names stable, because changing the embedding field after creation requires a new index.

## 126: What cannot be changed after an index is created?

The dimension and the metric cannot be changed, and an embedding field's model and field map are fixed once set. Plan these choices before you load data. To change them, create a new index, load it and switch traffic, since updating the settings in place is not possible for these values.

## 127: How do you migrate from a self-hosted vector store to Pinecone?

Export the vectors, IDs and metadata from the old store in batches, and write them to Pinecone with the same IDs so old references keep working. Run both systems in parallel for a short time, compare query results on a sample, then move reads. Keep the export format simple, such as Parquet, so you can reuse it for imports.

## 128: How do you validate that a migration preserved search quality?

Compare the top results for the same queries in the old and new systems, and measure the overlap of the top k sets. Differences should be explained by the change in index approximation, metric, or model, not by missing records. Count the records in both systems per namespace, and check a random sample of metadata values for exact matches.

## 129: What is the operational risk of an index with many small namespaces?

Thousands of tiny namespaces are fine for isolation, but operational tasks such as listing, counting and cleanup become slow and complex. Keep a catalog table for namespace metadata, and avoid code that lists every namespace on each request. Use a naming scheme that makes the namespace easy to parse, such as `tenant-<id>`.

## 130: How do you handle a failed partial import or upsert job?

Track progress with a checkpoint for each batch, such as the last successfully written ID or the batch number. On restart, resume from the checkpoint, and rely on idempotent IDs so the rerun of a partly written batch is safe. For imports, check the import status and the namespace counts before you start another import into a new namespace.

## 131: What do you watch in production for a Pinecone-backed service?

Track query latency at p50, p95 and p99, error rates by status code, retry counts, and the number of read and write units used. Watch record counts per namespace against your expected totals, and alert on sudden drops or spikes. Log the query ID, the namespace and the filter, but never log the raw user text without your privacy review.

## 132: How do you debug a sudden drop in query quality?

Check for a recent deploy, an embedding model change, a new chunking job, or a failed backfill. Compare the record count and a sample of IDs with the last known good state. Run your golden query set against the current index, and find the first query that changed, then inspect its matches.

## 133: How would you design a disaster recovery plan for Pinecone?

Decide the recovery point and recovery time you need, then combine backups with a way to rebuild from the source data. Keep the source documents and the embedding pipeline in your own storage, so you can re-embed everything if needed. Test the restore into a new index on a schedule, and write down the steps to switch the app to the restored host.

## 134: What are the trade-offs of backups versus re-embedding from source?

Backups restore vectors quickly without calling the embedding model again, which saves time and money. Re-embedding is slower and costs model calls, but it works even when the backup is missing or from the wrong version. Use backups for fast recovery, and keep the source pipeline as the final fallback.

## 135: What is BYOC and when would a customer need it?

Bring your own cloud (BYOC) keeps the vector data inside the customer's own cloud account, which helps with data residency and strict security reviews. The customer gives Pinecone a controlled way to run the service in that account. Check the current availability on the Pinecone docs, since the status and plans have changed, and do not promise it without confirming the region and plan.

## 136: Why would a team choose Pinecone over running its own vector store?

Pinecone removes the work of running clusters, upgrades, scaling and backups, and it bills by usage for serverless indexes. A team that runs its own store, such as on Postgres with pgvector or on OpenSearch, keeps full control and can keep data in one database. The choice depends on team skills, scale, cost, and how much control you need over the ranking and the storage.

## 137: How do you design for vendor lock-in?

Hide Pinecone behind your own repository interface, with methods such as `upsertChunks`, `search` and `deleteByDocument`. Keep the source of truth and the embeddings pipeline in your own storage, so you can move the vectors to another store. Avoid using vendor-only metadata features in ways that cannot be expressed elsewhere, or document the cost of the switch.

## 138: How do you choose the batch size for a bulk write?

The batch size depends on the record size and the per-request limit. Measure the latency and the error rate at a few sizes, such as 50, 200 and 500 records, then pick the one with the best throughput and no failures. Check the operations limits page for the current request size cap, and keep a margin under it.

## 139: What is the effect of very large metadata on cost and speed?

Large metadata increases write units and storage, and it also increases the size of each query response when you return metadata. Filtering still works, but reading big objects slows each match. Keep the filterable fields in Pinecone and the long content in your own store, linked by an ID.

## 140: How do you handle a schema for multiple languages?

Add a `lang` metadata field and filter by it when the user's language is known. Pick an embedding model that supports all the languages you need, since a monolingual model gives weak results on others. Test each language on its own, and check the tokenizer for any sparse model you use.

## 141: How do you make search results explainable for users?

Return the source ID, the title, the chunk text and the score for each result, so a user or reviewer can see why it matched. Keep the score separate from any boost you apply, so you can explain the final order. Store the query and the filter with each answer in your logs, so you can reproduce the result later.

## 142: How would you test a filter for tenant isolation?

Create two tenants with records that share the same keywords, then run queries as each tenant and assert that no record of the other tenant appears. Include attempts that send a forged tenant ID in the request. Run this test in CI on every change to the query code, because a broken filter is easy to miss in normal use.

## 143: What is a good way to version embeddings?

Store the model name and version in the namespace name or in metadata, such as `embed_model` and `embed_version`. When a new model is rolled out, build a new namespace, validate it and switch the config. Never mix vectors from two versions in one namespace, since their distances are not comparable.

## 144: How do you handle a model deprecation for an integrated embedding index?

Plan a migration to a supported model before the old one is retired. Create a new index with the new model, re-embed the source documents, and compare the results on your golden set. Switch the app to the new index once the quality check passes, and keep the old index until the cutover is stable.

## 145: What is the cost of keeping old data in the index?

Old records still use storage and can appear in search results, which hurts quality. Add a lifecycle job that deletes records for expired or removed documents, and track the storage growth by namespace. Stale data is often the cause of wrong answers, so cleanup is a quality fix as well as a cost fix.

## 146: How do you design a retrieval API for an internal search product?

Expose one endpoint that takes the query text, the user's identity and a few filter options, and returns ranked results with source fields. Run the authorization check on the server before the search and put the tenant or access rules in the filter. Record the latency, the result count and the empty-result rate, since these show when the product is failing users.

## 147: What is a common mistake in RAG systems that use a vector database?

A common mistake is to treat the top matches as true, without checking them. The model may answer from weak or wrong chunks, and the answer looks confident. Filter by a score threshold, show citations and let the model say when the context does not answer the question.

## 148: How do you decide between an on-demand index and dedicated read capacity?

Compare the monthly read units you would pay on demand with the fixed hourly cost of dedicated read nodes at your steady query volume. Dedicated read capacity makes sense for high, predictable traffic and for avoiding read rate limits. For bursty or small workloads, on demand is cheaper and simpler. Re-run the comparison when traffic changes, since the break-even point moves.

## 149: What is your approach to adopting a new Pinecone SDK version?

Pin the current version, read the changelog for breaking changes in the index and the data calls, and upgrade in a branch. Run the integration tests against a test index, and compare the query results on the golden set. Move the call sites to the newest API in small steps, and remove the legacy calls when the tests pass.

## 150: How would you explain Pinecone's architecture in a system design interview?

Describe the client, the control plane that creates indexes, and the data plane that serves upserts and queries. Explain that the index is partitioned into namespaces, that the vectors can be dense, sparse or both, and that serverless storage is separated from compute. Then cover the RAG path: chunk and embed, upsert with deterministic IDs, query with a filter and topK, rerank the candidates, and log the results for evaluation.
