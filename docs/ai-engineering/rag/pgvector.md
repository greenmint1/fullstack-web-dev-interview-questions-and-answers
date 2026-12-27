# pgvector Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about pgvector: 50 easy, 50 moderate and 50 advanced. The answers target pgvector 1.0.0, the latest release at the time of writing. Code examples use SQL and JavaScript with the `pg` driver and the `pgvector` npm package (pgvector-node 0.3.x).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is pgvector?](#1-what-is-pgvector)
- [2: How do you install pgvector in a database?](#2-how-do-you-install-pgvector-in-a-database)
- [3: How do you declare a vector column?](#3-how-do-you-declare-a-vector-column)
- [4: How much storage does one vector take?](#4-how-much-storage-does-one-vector-take)
- [5: What is the maximum number of dimensions for a vector column?](#5-what-is-the-maximum-number-of-dimensions-for-a-vector-column)
- [6: What is the halfvec type?](#6-what-is-the-halfvec-type)
- [7: What is the sparsevec type?](#7-what-is-the-sparsevec-type)
- [8: What is the bit type used for in pgvector?](#8-what-is-the-bit-type-used-for-in-pgvector)
- [9: How do you insert a vector in SQL?](#9-how-do-you-insert-a-vector-in-sql)
- [10: Which distance operators does pgvector provide?](#10-which-distance-operators-does-pgvector-provide)
- [11: Why does the inner product operator return a negative number?](#11-why-does-the-inner-product-operator-return-a-negative-number)
- [12: How do you get the five nearest neighbors to a query vector?](#12-how-do-you-get-the-five-nearest-neighbors-to-a-query-vector)
- [13: How do you get cosine similarity instead of cosine distance?](#13-how-do-you-get-cosine-similarity-instead-of-cosine-distance)
- [14: What is the L1 distance operator in pgvector?](#14-what-is-the-l1-distance-operator-in-pgvector)
- [15: How do you check how many dimensions a vector has?](#15-how-do-you-check-how-many-dimensions-a-vector-has)
- [16: What does l2_normalize do?](#16-what-does-l2_normalize-do)
- [17: How do you run a nearest neighbor query from Node.js?](#17-how-do-you-run-a-nearest-neighbor-query-from-nodejs)
- [18: What does pgvector.toSql do?](#18-what-does-pgvectortosql-do)
- [19: Why do you call registerTypes on a node-postgres client?](#19-why-do-you-call-registertypes-on-a-node-postgres-client)
- [20: What is approximate nearest neighbor search?](#20-what-is-approximate-nearest-neighbor-search)
- [21: Does pgvector need an index to run a similarity query?](#21-does-pgvector-need-an-index-to-run-a-similarity-query)
- [22: Which approximate index types does pgvector support?](#22-which-approximate-index-types-does-pgvector-support)
- [23: Which operator classes do you use to index an L2 distance column?](#23-which-operator-classes-do-you-use-to-index-an-l2-distance-column)
- [24: How do you check the installed pgvector version?](#24-how-do-you-check-the-installed-pgvector-version)
- [25: How do you upgrade pgvector?](#25-how-do-you-upgrade-pgvector)
- [26: Which vectors are not added to an approximate index?](#26-which-vectors-are-not-added-to-an-approximate-index)
- [27: How do you store an embedding from a Node.js app?](#27-how-do-you-store-an-embedding-from-a-nodejs-app)
- [28: What does vector_norm return?](#28-what-does-vector_norm-return)
- [29: What does subvector do?](#29-what-does-subvector-do)
- [30: What error do you get when vector lengths do not match?](#30-what-error-do-you-get-when-vector-lengths-do-not-match)
- [31: What are the avg and sum aggregates for vectors?](#31-what-are-the-avg-and-sum-aggregates-for-vectors)
- [32: What does binary_quantize do?](#32-what-does-binary_quantize-do)
- [33: What is the Hamming distance operator?](#33-what-is-the-hamming-distance-operator)
- [34: What is the Jaccard distance operator?](#34-what-is-the-jaccard-distance-operator)
- [35: How do you cast a list of numbers to a halfvec?](#35-how-do-you-cast-a-list-of-numbers-to-a-halfvec)
- [36: Why would you store embeddings as halfvec instead of vector?](#36-why-would-you-store-embeddings-as-halfvec-instead-of-vector)
- [37: How many dimensions can a halfvec index cover?](#37-how-many-dimensions-can-a-halfvec-index-cover)
- [38: What does ef_search control in HNSW?](#38-what-does-ef_search-control-in-hnsw)
- [39: What do lists and probes mean in IVFFlat?](#39-what-do-lists-and-probes-mean-in-ivfflat)
- [40: What is the default number of probes in IVFFlat?](#40-what-is-the-default-number-of-probes-in-ivfflat)
- [41: Why should you create an IVFFlat index after loading data?](#41-why-should-you-create-an-ivfflat-index-after-loading-data)
- [42: What is the default ef_construction value in HNSW?](#42-what-is-the-default-ef_construction-value-in-hnsw)
- [43: How does HNSW compare with IVFFlat in build time and memory?](#43-how-does-hnsw-compare-with-ivfflat-in-build-time-and-memory)
- [44: Can you create an HNSW index on an empty table?](#44-can-you-create-an-hnsw-index-on-an-empty-table)
- [45: How do you change probes for a single query?](#45-how-do-you-change-probes-for-a-single-query)
- [46: How do you drop a pgvector index?](#46-how-do-you-drop-a-pgvector-index)
- [47: How do you name an index on the embedding column?](#47-how-do-you-name-an-index-on-the-embedding-column)
- [48: What does the m parameter control in HNSW?](#48-what-does-the-m-parameter-control-in-hnsw)
- [49: How do you check whether a query uses the index?](#49-how-do-you-check-whether-a-query-uses-the-index)
- [50: Why does a pgvector query sometimes use a sequential scan even with an index?](#50-why-does-a-pgvector-query-sometimes-use-a-sequential-scan-even-with-an-index)

### Moderate Questions (51-100)

- [51: How do you create an HNSW index for cosine search with custom parameters?](#51-how-do-you-create-an-hnsw-index-for-cosine-search-with-custom-parameters)
- [52: How do you pick the number of lists for IVFFlat?](#52-how-do-you-pick-the-number-of-lists-for-ivfflat)
- [53: How do you choose probes for an IVFFlat query?](#53-how-do-you-choose-probes-for-an-ivfflat-query)
- [54: How do you set hnsw.ef_search for one request in Node.js?](#54-how-do-you-set-hnswef_search-for-one-request-in-nodejs)
- [55: How do you filter by a column and still do a vector search?](#55-how-do-you-filter-by-a-column-and-still-do-a-vector-search)
- [56: When is a partial index useful for vector search?](#56-when-is-a-partial-index-useful-for-vector-search)
- [57: Why can an HNSW index return fewer rows after you add it?](#57-why-can-an-hnsw-index-return-fewer-rows-after-you-add-it)
- [58: What is an iterative index scan?](#58-what-is-an-iterative-index-scan)
- [59: What is the difference between strict_order and relaxed_order?](#59-what-is-the-difference-between-strict_order-and-relaxed_order)
- [60: What do hnsw.max_scan_tuples and hnsw.scan_mem_multiplier do?](#60-what-do-hnswmax_scan_tuples-and-hnswscan_mem_multiplier-do)
- [61: How do you filter by distance in pgvector?](#61-how-do-you-filter-by-distance-in-pgvector)
- [62: How do you build a hybrid search with full-text search and pgvector?](#62-how-do-you-build-a-hybrid-search-with-full-text-search-and-pgvector)
- [63: How does Reciprocal Rank Fusion combine the two result lists?](#63-how-does-reciprocal-rank-fusion-combine-the-two-result-lists)
- [64: How do you store a text search column for hybrid search?](#64-how-do-you-store-a-text-search-column-for-hybrid-search)
- [65: When should you use halfvec for a column?](#65-when-should-you-use-halfvec-for-a-column)
- [66: How do you index a vector column as halfvec without changing the table?](#66-how-do-you-index-a-vector-column-as-halfvec-without-changing-the-table)
- [67: How does binary quantization work with re-ranking?](#67-how-does-binary-quantization-work-with-re-ranking)
- [68: What is indexing subvectors?](#68-what-is-indexing-subvectors)
- [69: How do you store sparse embeddings from a Node.js app?](#69-how-do-you-store-sparse-embeddings-from-a-nodejs-app)
- [70: How do you design multitenancy with pgvector?](#70-how-do-you-design-multitenancy-with-pgvector)
- [71: How do you partition a table for vector search?](#71-how-do-you-partition-a-table-for-vector-search)
- [72: How do you track index build progress?](#72-how-do-you-track-index-build-progress)
- [73: What does the "graph no longer fits into maintenance_work_mem" notice mean?](#73-what-does-the-graph-no-longer-fits-into-maintenance_work_mem-notice-mean)
- [74: How do you speed up index builds with parallel workers?](#74-how-do-you-speed-up-index-builds-with-parallel-workers)
- [75: How do you vacuum an HNSW index without slowing everything down?](#75-how-do-you-vacuum-an-hnsw-index-without-slowing-everything-down)
- [76: What should you check before you upgrade pgvector to 1.0?](#76-what-should-you-check-before-you-upgrade-pgvector-to-10)
- [77: How do you insert many vectors in one statement from Node.js?](#77-how-do-you-insert-many-vectors-in-one-statement-from-nodejs)
- [78: How do you use a vector distance in Knex.js?](#78-how-do-you-use-a-vector-distance-in-knexjs)
- [79: Which database libraries does pgvector-node support?](#79-which-database-libraries-does-pgvector-node-support)
- [80: Why do results look incomplete when some rows have NULL embeddings?](#80-why-do-results-look-incomplete-when-some-rows-have-null-embeddings)
- [81: What causes an HNSW query to return fewer rows than LIMIT after adding an index?](#81-what-causes-an-hnsw-query-to-return-fewer-rows-than-limit-after-adding-an-index)
- [82: Why is recall low after creating an IVFFlat index on a small table?](#82-why-is-recall-low-after-creating-an-ivfflat-index-on-a-small-table)
- [83: When should you use sparsevec instead of vector?](#83-when-should-you-use-sparsevec-instead-of-vector)
- [84: How do you choose between L2, inner product, and cosine distance?](#84-how-do-you-choose-between-l2-inner-product-and-cosine-distance)
- [85: Why does ORDER BY with a similarity expression sometimes skip the index?](#85-why-does-order-by-with-a-similarity-expression-sometimes-skip-the-index)
- [86: How do you index a column that holds mixed dimensions?](#86-how-do-you-index-a-column-that-holds-mixed-dimensions)
- [87: Why would you set STORAGE PLAIN on a vector column?](#87-why-would-you-set-storage-plain-on-a-vector-column)
- [88: How do you debug a query that does not use the index?](#88-how-do-you-debug-a-query-that-does-not-use-the-index)
- [89: What happens when the index operator class does not match the query operator?](#89-what-happens-when-the-index-operator-class-does-not-match-the-query-operator)
- [90: How do you connect with a pool and register types for each connection?](#90-how-do-you-connect-with-a-pool-and-register-types-for-each-connection)
- [91: How do you protect vector queries from SQL injection in Node.js?](#91-how-do-you-protect-vector-queries-from-sql-injection-in-nodejs)
- [92: How do you handle vector values that are NaN or Infinity?](#92-how-do-you-handle-vector-values-that-are-nan-or-infinity)
- [93: What is a good order for loading data and creating an index?](#93-what-is-a-good-order-for-loading-data-and-creating-an-index)
- [94: Why should you run ANALYZE after a large load?](#94-why-should-you-run-analyze-after-a-large-load)
- [95: How does the m value affect HNSW memory?](#95-how-does-the-m-value-affect-hnsw-memory)
- [96: How should ef_search relate to LIMIT?](#96-how-should-ef_search-relate-to-limit)
- [97: How do you measure recall for an approximate query?](#97-how-do-you-measure-recall-for-an-approximate-query)
- [98: How do you write a recall test in Node.js?](#98-how-do-you-write-a-recall-test-in-nodejs)
- [99: Does an HNSW index need to fit in memory?](#99-does-an-hnsw-index-need-to-fit-in-memory)
- [100: How do you read an EXPLAIN plan for a vector search?](#100-how-do-you-read-an-explain-plan-for-a-vector-search)

### Advanced Questions (101-150)

- [101: How does the HNSW graph search work internally?](#101-how-does-the-hnsw-graph-search-work-internally)
- [102: How does an IVFFlat index assign vectors to lists?](#102-how-does-an-ivfflat-index-assign-vectors-to-lists)
- [103: Why does IVFFlat recall drop as the table grows with inserts?](#103-why-does-ivfflat-recall-drop-as-the-table-grows-with-inserts)
- [104: How does pgvector resume an HNSW scan when a filter removes candidates?](#104-how-does-pgvector-resume-an-hnsw-scan-when-a-filter-removes-candidates)
- [105: Why can relaxed_order return rows slightly out of order?](#105-why-can-relaxed_order-return-rows-slightly-out-of-order)
- [106: What is the planner problem with a distance filter and HNSW?](#106-what-is-the-planner-problem-with-a-distance-filter-and-hnsw)
- [107: How does the planner decide between an index scan and a sort?](#107-how-does-the-planner-decide-between-an-index-scan-and-a-sort)
- [108: How does a parallel HNSW build work?](#108-how-does-a-parallel-hnsw-build-work)
- [109: What does asynchronous I/O for indexes change in pgvector 1.0?](#109-what-does-asynchronous-io-for-indexes-change-in-pgvector-10)
- [110: How are deleted rows handled in an HNSW index?](#110-how-are-deleted-rows-handled-in-an-hnsw-index)
- [111: How do you build an index on a live table without blocking writes?](#111-how-do-you-build-an-index-on-a-live-table-without-blocking-writes)
- [112: How big is an HNSW index compared with the table?](#112-how-big-is-an-hnsw-index-compared-with-the-table)
- [113: How do you estimate memory for an HNSW index?](#113-how-do-you-estimate-memory-for-an-hnsw-index)
- [114: What does binary quantization cost in accuracy?](#114-what-does-binary-quantization-cost-in-accuracy)
- [115: How do Matryoshka embeddings fit with subvector indexes?](#115-how-do-matryoshka-embeddings-fit-with-subvector-indexes)
- [116: Why would you choose a halfvec index for 3,072-dimension embeddings?](#116-why-would-you-choose-a-halfvec-index-for-3072-dimension-embeddings)
- [117: How do bit indexes handle Hamming and Jaccard distance?](#117-how-do-bit-indexes-handle-hamming-and-jaccard-distance)
- [118: What is the practical limit for sparse vector indexes?](#118-what-is-the-practical-limit-for-sparse-vector-indexes)
- [119: What can go wrong when you merge keyword and vector scores directly?](#119-what-can-go-wrong-when-you-merge-keyword-and-vector-scores-directly)
- [120: How would you add a cross-encoder re-ranker after a pgvector search?](#120-how-would-you-add-a-cross-encoder-re-ranker-after-a-pgvector-search)
- [121: How do you isolate tenants with pgvector and row-level security?](#121-how-do-you-isolate-tenants-with-pgvector-and-row-level-security)
- [122: How does pgvector work with Citus for horizontal scale?](#122-how-does-pgvector-work-with-citus-for-horizontal-scale)
- [123: How do read replicas affect vector search?](#123-how-do-read-replicas-affect-vector-search)
- [124: When does an HNSW index stop being the right choice for large data?](#124-when-does-an-hnsw-index-stop-being-the-right-choice-for-large-data)
- [125: How does pgvectorscale's StreamingDiskANN index differ from HNSW?](#125-how-does-pgvectorscales-streamingdiskann-index-differ-from-hnsw)
- [126: How does pgvectorscale filter by labels?](#126-how-does-pgvectorscale-filter-by-labels)
- [127: What are the main StreamingDiskANN build parameters?](#127-what-are-the-main-streamingdiskann-build-parameters)
- [128: How do you choose between pgvector HNSW and pgvectorscale DiskANN?](#128-how-do-you-choose-between-pgvector-hnsw-and-pgvectorscale-diskann)
- [129: How does pg_dump handle pgvector columns and indexes?](#129-how-does-pg_dump-handle-pgvector-columns-and-indexes)
- [130: What is the security risk with building vector literals from user text?](#130-what-is-the-security-risk-with-building-vector-literals-from-user-text)
- [131: What is the precision trade-off between vector and halfvec?](#131-what-is-the-precision-trade-off-between-vector-and-halfvec)
- [132: What happens with a zero vector and cosine distance?](#132-what-happens-with-a-zero-vector-and-cosine-distance)
- [133: How do you migrate to a new embedding model?](#133-how-do-you-migrate-to-a-new-embedding-model)
- [134: How do you design a retrieval table for a RAG system with pgvector?](#134-how-do-you-design-a-retrieval-table-for-a-rag-system-with-pgvector)
- [135: How do partitions and HNSW indexes interact in planning?](#135-how-do-partitions-and-hnsw-indexes-interact-in-planning)
- [136: How do you monitor pgvector query performance in production?](#136-how-do-you-monitor-pgvector-query-performance-in-production)
- [137: When is exact search better than an approximate index?](#137-when-is-exact-search-better-than-an-approximate-index)
- [138: How does the planner handle a LIMIT with a very selective filter?](#138-how-does-the-planner-handle-a-limit-with-a-very-selective-filter)
- [139: How would you recover from a recall drop after a large delete?](#139-how-would-you-recover-from-a-recall-drop-after-a-large-delete)
- [140: How do you debug a search that became slow after adding an index?](#140-how-do-you-debug-a-search-that-became-slow-after-adding-an-index)
- [141: How do you plan an index build on 50 million rows with a short window?](#141-how-do-you-plan-an-index-build-on-50-million-rows-with-a-short-window)
- [142: How would you design search for a multi-tenant SaaS with thousands of tenants?](#142-how-would-you-design-search-for-a-multi-tenant-saas-with-thousands-of-tenants)
- [143: What should you consider when you run pgvector on a serverless Postgres service?](#143-what-should-you-consider-when-you-run-pgvector-on-a-serverless-postgres-service)
- [144: How does parallel query affect exact pgvector search?](#144-how-does-parallel-query-affect-exact-pgvector-search)
- [145: How does pgvector compare with a dedicated vector database?](#145-how-does-pgvector-compare-with-a-dedicated-vector-database)
- [146: What quantization options does pgvector offer?](#146-what-quantization-options-does-pgvector-offer)
- [147: How do you design a benchmark for a pgvector configuration?](#147-how-do-you-design-a-benchmark-for-a-pgvector-configuration)
- [148: How would you evaluate whether hybrid search helps for your data?](#148-how-would-you-evaluate-whether-hybrid-search-helps-for-your-data)
- [149: How does pgvector handle vectors with different element precision in one query?](#149-how-does-pgvector-handle-vectors-with-different-element-precision-in-one-query)
- [150: What would you check first when pgvector results look wrong in production?](#150-what-would-you-check-first-when-pgvector-results-look-wrong-in-production)

---

# Easy Questions (1-50)

## 1: What is pgvector?

pgvector is an open-source extension for PostgreSQL that adds a vector data type, distance operators, and indexes for nearest neighbor search. It lets you store embeddings next to your normal table data and run similarity queries with SQL. The project is written in C and is maintained on GitHub under the pgvector organization.

## 2: How do you install pgvector in a database?

Install the extension binaries on the server (or use a provider that already ships them), then enable it in each database where you need it.

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

The extension name is `vector`, even though the project is called pgvector.

## 3: How do you declare a vector column?

You give the column a fixed number of dimensions in parentheses. Every row in that column must have the same number of dimensions.

```sql
CREATE TABLE items (
  id bigserial PRIMARY KEY,
  content text,
  embedding vector(3)
);
```

## 4: How much storage does one vector take?

A `vector` takes `4 * dimensions + 8` bytes, because each element is a 4-byte single precision float and there is a small fixed header. A 1536-dimension vector therefore takes about 6 KB before row overhead. Storage size matters a lot when you plan for millions of rows.

## 5: What is the maximum number of dimensions for a vector column?

The `vector` type can store up to 16,000 dimensions. Indexes have a lower limit, though. HNSW and IVFFlat can index `vector` values with up to 2,000 dimensions, so a model with 3,072 dimensions needs halfvec indexing or a dimension reduction step.

## 6: What is the halfvec type?

`halfvec` stores each element as a 2-byte half precision float. It uses about half the storage of `vector` for the same number of dimensions, and it can be indexed up to 4,000 dimensions. You trade a little precision for smaller tables and indexes.

## 7: What is the sparsevec type?

`sparsevec` stores a vector where most elements are zero. You write it as text with the format `{index:value,...}/dimensions`, and the indexes start at 1. HNSW can index a `sparsevec` with up to 1,000 non-zero elements.

```sql
CREATE TABLE sparse_items (id bigserial PRIMARY KEY, embedding sparsevec(5));
INSERT INTO sparse_items (embedding) VALUES ('{1:3,3:1,5:2}/5');
```

## 8: What is the bit type used for in pgvector?

The `bit` type stores binary vectors, one bit per dimension. It is useful for binary embeddings and for binary quantized vectors. Distance on bits uses Hamming distance (`<~>`) or Jaccard distance (`<%>`), and bit columns can be indexed up to 64,000 dimensions.

## 9: How do you insert a vector in SQL?

Write the vector as a string in square brackets, then cast it or let Postgres infer the type from the column.

```sql
INSERT INTO items (content, embedding) VALUES ('first doc', '[1,2,3]');
INSERT INTO items (content, embedding) VALUES ('second doc', '[4,5,6]');
```

## 10: Which distance operators does pgvector provide?

The main operators are `<->` for Euclidean (L2) distance, `<#>` for negative inner product, `<=>` for cosine distance, and `<+>` for L1 (taxicab) distance. The bit operators are `<~>` for Hamming and `<%>` for Jaccard. Lower values mean closer vectors for all of them, except that `<#>` returns the negative inner product.

## 11: Why does the inner product operator return a negative number?

Postgres index scans can only run in ascending order for these operators, and you want the most similar rows first. So `<#>` returns the negative of the inner product, and a plain `ORDER BY embedding <#> query` puts the largest inner product first. To get the real inner product back, multiply the result by -1.

```sql
SELECT (embedding <#> '[3,1,2]') * -1 AS inner_product FROM items;
```

## 12: How do you get the five nearest neighbors to a query vector?

Order by the distance operator and add a `LIMIT`. This is the core pattern of every pgvector search.

```sql
SELECT id, content
FROM items
ORDER BY embedding <-> '[3,1,2]'
LIMIT 5;
```

## 13: How do you get cosine similarity instead of cosine distance?

Cosine distance from `<=>` is one minus cosine similarity, so you subtract it from 1. Keep the ordering on the distance, though, because that is what lets the planner use the index.

```sql
SELECT id, 1 - (embedding <=> '[3,1,2]') AS cosine_similarity
FROM items
ORDER BY embedding <=> '[3,1,2]'
LIMIT 5;
```

## 14: What is the L1 distance operator in pgvector?

L1 distance, also called taxicab or Manhattan distance, is the sum of the absolute differences between elements. You write it with `<+>`. HNSW supports it with `vector_l1_ops`.

```sql
SELECT id FROM items ORDER BY embedding <+> '[3,1,2]' LIMIT 5;
```

## 15: How do you check how many dimensions a vector has?

Use `vector_dims`. It returns an integer, and it also works for `halfvec` and `sparsevec`. This is useful when you want to find rows with an unexpected size.

```sql
SELECT id, vector_dims(embedding) AS dims FROM items;
```

## 16: What does l2_normalize do?

`l2_normalize` scales a vector so that its Euclidean length is 1. Normalized vectors make inner product and cosine similarity give the same ranking, which is why many teams normalize once at insert time.

```sql
SELECT l2_normalize('[3,4]'::vector);
-- [0.6,0.8]
```

## 17: How do you run a nearest neighbor query from Node.js?

Install `pg` and `pgvector`, register the types on the connection, and pass the query vector as a parameter. The `pgvector` package converts a JavaScript array into the text format that Postgres expects.

```javascript
import pg from "pg";
import pgvector from "pgvector/pg";

const client = new pg.Client({ connectionString: process.env.DATABASE_URL });
await client.connect();
await pgvector.registerTypes(client);

const result = await client.query(
  "SELECT id, content FROM items ORDER BY embedding <-> $1 LIMIT 5",
  [pgvector.toSql([3, 1, 2])],
);
console.log(result.rows);
await client.end();
```

## 18: What does pgvector.toSql do?

`pgvector.toSql` takes a JavaScript array of numbers and returns a string such as `[3,1,2]`. You pass that string as a query parameter, so Postgres parses it as a vector. Using a parameter instead of string concatenation also protects you from SQL injection.

## 19: Why do you call registerTypes on a node-postgres client?

`registerTypes` teaches the `pg` driver how to read and write pgvector types. Without it, values come back as raw strings. For a pool, you register types in the `onConnect` hook, so every new connection gets them.

```javascript
import pg from "pg";
import pgvector from "pgvector/pg";

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  onConnect: async (client) => await pgvector.registerTypes(client),
});
```

## 20: What is approximate nearest neighbor search?

Exact search compares the query with every row, which gets slow as the table grows. Approximate nearest neighbor (ANN) search uses an index to look at only a part of the data, so it is much faster. The cost is that some true neighbors can be missed, so the result is a close match rather than always the exact top-k.

## 21: Does pgvector need an index to run a similarity query?

No. Without an index, Postgres sorts all rows by distance and returns the top results. That is exact and correct, and it is often fine for tens of thousands of rows. Add an HNSW or IVFFlat index when latency becomes a problem.

## 22: Which approximate index types does pgvector support?

pgvector has two index methods: HNSW and IVFFlat. HNSW builds a multilayer graph and is the usual first choice. IVFFlat splits vectors into lists with k-means and searches only the closest lists. Both are created with `CREATE INDEX ... USING hnsw` or `USING ivfflat`.

## 23: Which operator classes do you use to index an L2 distance column?

Use `vector_l2_ops` for `vector`, `halfvec_l2_ops` for `halfvec`, and `sparsevec_l2_ops` for `sparsevec`. The operator class must match the distance operator in your query, or Postgres cannot use the index.

```sql
CREATE INDEX ON items USING hnsw (embedding vector_l2_ops);
```

## 24: How do you check the installed pgvector version?

Read the extension version from the `pg_extension` catalog. This shows the version of the extension in the current database, which can differ from the binary version on the server if you have not run an upgrade yet.

```sql
SELECT extversion FROM pg_extension WHERE extname = 'vector';
```

## 25: How do you upgrade pgvector?

Install the new binaries first, using the same method as the original install. Then run the update in each database that uses the extension. Read the upgrade notes for your target version before you start, because some default behavior can change.

```sql
ALTER EXTENSION vector UPDATE;
```

## 26: Which vectors are not added to an approximate index?

NULL vectors are not indexed, so rows with a NULL embedding never show up in an index scan. For cosine distance, zero vectors (all elements zero) are also left out, because their cosine distance is undefined. If results look incomplete, check for these rows first.

```sql
SELECT count(*) FROM items WHERE embedding IS NULL;
```

## 27: How do you store an embedding from a Node.js app?

Convert the array with `pgvector.toSql` and pass it as the first parameter. This works with any pg client or pool that has the types registered.

```javascript
const embedding = [0.12, -0.5, 0.33];
await client.query("INSERT INTO items (content, embedding) VALUES ($1, $2)", [
  "hello world",
  pgvector.toSql(embedding),
]);
```

## 28: What does vector_norm return?

`vector_norm` returns the Euclidean length of a vector as a double precision number. It is the square root of the sum of squared elements. You can use it to check whether vectors are already normalized.

```sql
SELECT vector_norm('[3,4]'::vector); -- 5
```

## 29: What does subvector do?

`subvector(vector, start, count)` returns part of a vector, starting at a 1-based position. It is used with models that let you keep only the first dimensions of an embedding, and it is also the building block for indexing subvectors.

```sql
SELECT subvector('[1,2,3,4,5]'::vector, 1, 3); -- [1,2,3]
```

## 30: What error do you get when vector lengths do not match?

Postgres raises an error when you compare or add vectors with different dimensions. Keep one embedding model per column, and check the dimensions in your ingestion code before the insert. A `CHECK` constraint on `vector_dims` can enforce this in the database.

## 31: What are the avg and sum aggregates for vectors?

pgvector provides `avg(vector)` and `sum(vector)` as aggregate functions. They return an element-wise average or sum across the rows of a group. A common use is computing a centroid for a set of documents.

```sql
SELECT category_id, avg(embedding) AS centroid
FROM items
GROUP BY category_id;
```

## 32: What does binary_quantize do?

`binary_quantize` converts each element to one bit, where a positive value becomes 1 and other values become 0. The result is a `bit` value that takes far less space. It is used for fast first-pass search, followed by a re-ranking step with the full vectors.

```sql
SELECT binary_quantize('[1,-2,3]'::vector);
```

## 33: What is the Hamming distance operator?

The `<~>` operator computes Hamming distance between two `bit` values, which is the number of positions where the bits differ. It is cheap to compute and works well with binary quantized embeddings.

```sql
SELECT id FROM items ORDER BY binary_quantize(embedding)::bit(3) <~> binary_quantize('[1,-2,3]') LIMIT 5;
```

## 34: What is the Jaccard distance operator?

The `<%>` operator computes Jaccard distance between two `bit` values. It compares the set of 1 bits in each value with the union of those sets. You index it with `bit_jaccard_ops`.

## 35: How do you cast a list of numbers to a halfvec?

Write the value as a bracketed string and cast it to `halfvec` with the dimension count. You can also cast an existing `vector` column.

```sql
SELECT '[1,2,3]'::halfvec(3);
SELECT embedding::halfvec(3) FROM items;
```

## 36: Why would you store embeddings as halfvec instead of vector?

A `halfvec` column takes about half the space per element, so the table and its indexes are smaller and more of the working set fits in memory. The precision loss is usually small for retrieval. The answer should still come with a recall test on your own data, because some models are more sensitive than others.

## 37: How many dimensions can a halfvec index cover?

A halfvec index supports up to 4,000 dimensions for HNSW and IVFFlat. This is double the limit for `vector`, which is 2,000 dimensions. Use the `halfvec_*_ops` operator classes, for example `halfvec_cosine_ops`.

## 38: What does ef_search control in HNSW?

`hnsw.ef_search` sets the size of the candidate list that HNSW keeps during a search. The default is 40. A larger value gives better recall and slower queries. It should be at least as large as the `LIMIT` you ask for.

```sql
SET hnsw.ef_search = 100;
```

## 39: What do lists and probes mean in IVFFlat?

`lists` is the number of clusters the index creates when it is built. `probes` is the number of those clusters the search looks at for each query. More probes give better recall and slower queries. Setting probes equal to lists makes the search exact.

## 40: What is the default number of probes in IVFFlat?

Since pgvector 1.0, the default is `sqrt(lists)` when you do not set `ivfflat.probes`. Earlier versions used 1. You can set the value per session or per transaction.

```sql
SET ivfflat.probes = 10;
```

## 41: Why should you create an IVFFlat index after loading data?

IVFFlat learns its cluster centers from the data that exists when you build the index. If the table is empty or very small, the centers are poor, and recall drops. Load the data first, then create the index. The README suggests `rows / 1000` lists for up to one million rows and `sqrt(rows)` above that.

## 42: What is the default ef_construction value in HNSW?

The default is 64. It controls how many candidates the builder considers for each new node. Higher values give a better graph and longer build times. You normally leave it at the default unless recall is too low.

## 43: How does HNSW compare with IVFFlat in build time and memory?

HNSW has slower builds and uses more memory, but it gives a better speed and recall trade-off for queries. IVFFlat builds faster and uses less memory, but its queries are slower for the same recall. HNSW can also be created on an empty table, while IVFFlat needs data first.

## 44: Can you create an HNSW index on an empty table?

Yes. HNSW does not need a training step, so an empty table works. The index is updated as rows are inserted. This is one reason HNSW is the default choice for most new projects.

## 45: How do you change probes for a single query?

Use `SET LOCAL` inside a transaction. The setting ends when the transaction commits or rolls back, so it does not leak into other queries on the same connection.

```javascript
await client.query("BEGIN");
await client.query("SET LOCAL ivfflat.probes = 10");
const result = await client.query(
  "SELECT id FROM items ORDER BY embedding <-> $1 LIMIT 5",
  [pgvector.toSql(queryVector)],
);
await client.query("COMMIT");
```

## 46: How do you drop a pgvector index?

Use `DROP INDEX`. Use `DROP INDEX CONCURRENTLY` on a busy production table, so that writes are not blocked for the whole drop.

```sql
DROP INDEX CONCURRENTLY items_embedding_idx;
```

## 47: How do you name an index on the embedding column?

Give it a name with `CREATE INDEX name ON ...`. A clear name helps you find the index later in `EXPLAIN` output and in `pg_indexes`. Include the table, the column, and the method.

```sql
CREATE INDEX items_embedding_hnsw_idx
ON items USING hnsw (embedding vector_cosine_ops);
```

## 48: What does the m parameter control in HNSW?

`m` sets the maximum number of connections each node keeps per layer. It defaults to 16. A higher value improves recall for hard queries, but the index gets larger and slower to build.

## 49: How do you check whether a query uses the index?

Run `EXPLAIN` with `ANALYZE` and `BUFFERS`. Look for an `Index Scan` node that names your index. If you see `Seq Scan` on a large table, check the operator class, the distance operator in the query, and whether the query has a filter that blocks the index.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id FROM items ORDER BY embedding <-> '[3,1,2]' LIMIT 5;
```

## 50: Why does a pgvector query sometimes use a sequential scan even with an index?

The planner estimates the cost of each plan. For a small table, a sequential scan with a sort is often cheaper than the index. The operator in the query must also match the index operator class, and the expression in `ORDER BY` must match the indexed expression. Check with `EXPLAIN` before you change any settings.

# Moderate Questions (51-100)

## 51: How do you create an HNSW index for cosine search with custom parameters?

Use `vector_cosine_ops` and set `m` and `ef_construction` in the `WITH` clause. The defaults are fine for most tables, so only change them when recall is too low.

```sql
CREATE INDEX items_cosine_hnsw_idx
ON items USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);
```

## 52: How do you pick the number of lists for IVFFlat?

For up to one million rows, the README suggests `rows / 1000` lists. Above one million rows, use `sqrt(rows)`. These are starting points, not rules, so measure recall on a sample of real queries and adjust.

```sql
CREATE INDEX items_ivf_idx
ON items USING ivfflat (embedding vector_l2_ops)
WITH (lists = 1000);
```

## 53: How do you choose probes for an IVFFlat query?

Start with `sqrt(lists)`, which is the default in pgvector 1.0. Raise probes if recall is low and the queries are still fast enough. Set probes to the number of lists only when you need exact results, because at that point the planner will not use the index.

## 54: How do you set hnsw.ef_search for one request in Node.js?

Open a transaction, use `SET LOCAL`, run the search, and commit. Wrap this in a helper so every search path uses the same settings.

```javascript
async function searchItems(client, queryVector, limit = 10) {
  await client.query("BEGIN");
  try {
    await client.query("SET LOCAL hnsw.ef_search = 100");
    const { rows } = await client.query(
      "SELECT id, content FROM items ORDER BY embedding <=> $1 LIMIT $2",
      [pgvector.toSql(queryVector), limit],
    );
    await client.query("COMMIT");
    return rows;
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  }
}
```

## 55: How do you filter by a column and still do a vector search?

Put the filter in the `WHERE` clause and the distance in the `ORDER BY`. Create a B-tree index on the filter column, because for selective filters Postgres can find the matching rows first and then sort them by distance. This gives exact results and works well when the filter keeps a small share of rows.

```sql
CREATE INDEX items_category_idx ON items (category_id);

SELECT id, content
FROM items
WHERE category_id = 123
ORDER BY embedding <=> $1
LIMIT 5;
```

## 56: When is a partial index useful for vector search?

A partial index covers only the rows that match a fixed condition. If most queries filter on one value, such as one tenant or one status, a partial HNSW index is smaller and faster for that case. The query must include the same condition for the planner to use the partial index.

```sql
CREATE INDEX items_hnsw_published_idx
ON items USING hnsw (embedding vector_cosine_ops)
WHERE (published = true);
```

## 57: Why can an HNSW index return fewer rows after you add it?

The HNSW scan visits a limited number of candidates, controlled by `hnsw.ef_search`, `hnsw.max_scan_tuples` and memory settings. When a `WHERE` clause removes many of those candidates, fewer rows survive. The fix is either a more selective index or iterative index scans, which keep scanning until the query has enough rows.

## 58: What is an iterative index scan?

An iterative index scan lets the index keep going after its first batch of candidates, so filters can still find enough rows. Since pgvector 1.0 it is enabled by default for HNSW. The README shows the setting as `hnsw.iterative_scan`, with `strict_order` as one of its values. Setting it to `off` disables the behavior.

```sql
SET hnsw.iterative_scan = strict_order;
```

## 59: What is the difference between strict_order and relaxed_order?

`strict_order` returns rows in exact distance order, as the query asks. `relaxed_order` lets rows come back slightly out of order, which can be faster. For IVFFlat the README shows `relaxed_order` together with `ivfflat.max_probes`. If you need strict ordering, wrap the search in a materialized CTE and sort the result again.

```sql
SET ivfflat.iterative_scan = relaxed_order;
SET ivfflat.max_probes = 100;
```

## 60: What do hnsw.max_scan_tuples and hnsw.scan_mem_multiplier do?

`hnsw.max_scan_tuples` caps how many tuples the scan visits, with a default of 20,000. `hnsw.scan_mem_multiplier` caps the memory the scan can use as a multiple of `work_mem`, with a default of 1. Both limits keep an iterative scan from running for too long on a filter that matches very few rows.

```sql
SET hnsw.max_scan_tuples = 20000;
SET hnsw.scan_mem_multiplier = 2;
```

## 61: How do you filter by distance in pgvector?

Use a materialized CTE that orders by distance and applies `LIMIT`, then place the distance filter outside the CTE. The README recommends this for HNSW because of how the Postgres executor handles a distance filter in the same query. It keeps the index scan and the filter separate.

```sql
WITH nearest_items AS MATERIALIZED (
  SELECT id, embedding <-> $1 AS distance
  FROM items
  ORDER BY distance
  LIMIT 20
)
SELECT id, distance
FROM nearest_items
WHERE distance < 5
ORDER BY distance;
```

## 62: How do you build a hybrid search with full-text search and pgvector?

Run a full-text query and a vector query, then combine the two lists. The README shows a full-text query with `plainto_tsquery` and `ts_rank_cd`. Keep both queries in the same database so you can join or merge the results in one request.

```sql
SELECT id, content
FROM items, plainto_tsquery('hello search') query
WHERE textsearch @@ query
ORDER BY ts_rank_cd(textsearch, query) DESC
LIMIT 5;
```

## 63: How does Reciprocal Rank Fusion combine the two result lists?

Reciprocal Rank Fusion (RRF) gives each document a score of `1 / (k + rank)` for each list it appears in, then adds the scores. A document near the top of both lists wins. Because it uses ranks rather than raw scores, you do not have to normalize BM25 scores against cosine distances. A common value for `k` is 60.

```javascript
function reciprocalRankFusion(lists, k = 60) {
  const scores = new Map();
  for (const list of lists) {
    list.forEach((id, index) => {
      scores.set(id, (scores.get(id) || 0) + 1 / (k + index + 1));
    });
  }
  return [...scores.entries()].sort((a, b) => b[1] - a[1]).map(([id]) => id);
}
```

## 64: How do you store a text search column for hybrid search?

Add a `tsvector` column that Postgres generates from the text, then index it with GIN. The generated column stays in sync when rows change, so the keyword side of the search is always current.

```sql
ALTER TABLE items
ADD COLUMN textsearch tsvector
GENERATED ALWAYS AS (to_tsvector('english', content)) STORED;

CREATE INDEX items_textsearch_idx ON items USING GIN (textsearch);
```

## 65: When should you use halfvec for a column?

Use `halfvec` when storage or memory is the limit, for example when the table is large and the working set does not fit in RAM. It is also a good choice when your embedding model has more than 2,000 dimensions and you still want an HNSW index. Measure recall before and after, since the change affects every query.

## 66: How do you index a vector column as halfvec without changing the table?

Create an expression index that casts the column to `halfvec`. The table keeps the `vector` type, and only the index stores the smaller values. Queries must use the same cast in the `ORDER BY` so that Postgres can match the index.

```sql
CREATE INDEX items_half_hnsw_idx
ON items USING hnsw ((embedding::halfvec(3)) halfvec_l2_ops);

SELECT id FROM items
ORDER BY embedding::halfvec(3) <-> '[1,2,3]'
LIMIT 5;
```

## 67: How does binary quantization work with re-ranking?

You first search the `bit` index with Hamming distance to get a larger candidate set, such as 20 rows. Then you re-rank those candidates with the full vector distance and keep the top few. The first step is cheap, and the second step restores accuracy.

```sql
SELECT * FROM (
  SELECT * FROM items
  ORDER BY binary_quantize(embedding)::bit(3) <~> binary_quantize('[1,-2,3]')
  LIMIT 20
) candidates
ORDER BY embedding <=> '[1,-2,3]'
LIMIT 5;
```

## 68: What is indexing subvectors?

Some embedding models, such as Matryoshka-style models, are trained so that the first dimensions carry most of the meaning. You can index an expression that takes only those dimensions with `subvector`. The query must use the same expression, and you re-rank with the full vector when accuracy matters.

```sql
CREATE INDEX items_sub_idx
ON items USING hnsw ((subvector(embedding, 1, 3)::vector(3)) vector_cosine_ops);
```

## 69: How do you store sparse embeddings from a Node.js app?

Build the text format yourself: `{index:value,...}/dimensions`, with indexes starting at 1. Keep the mapping from token to index in your own code. Sparse search works with `sparsevec_*_ops` indexes for up to 1,000 non-zero elements.

```javascript
function toSparseSql(entries, dimensions) {
  // entries is an array of [index, value] pairs with 1-based indexes
  const parts = entries.map(([i, v]) => `${i}:${v}`);
  return `{${parts.join(",")}}/${dimensions}`;
}

await client.query("INSERT INTO sparse_items (embedding) VALUES ($1)", [
  toSparseSql(
    [
      [1, 3],
      [3, 1],
      [5, 2],
    ],
    5,
  ),
]);
```

## 70: How do you design multitenancy with pgvector?

You have two common options. One is a shared table with a `tenant_id` column, a B-tree index on that column, and a partial or full vector index, which works well when tenants are small. The other is one partition per large tenant, which gives each tenant its own index. The README notes that a filter on many different values often fits partitioning better than a partial index.

## 71: How do you partition a table for vector search?

Use list partitioning on the column you filter on, so each partition has its own index. The planner skips partitions that do not match the `WHERE` clause. Create the vector index on each partition.

```sql
CREATE TABLE items (
  id bigserial,
  category_id int NOT NULL,
  embedding vector(3)
) PARTITION BY LIST (category_id);

CREATE TABLE items_cat_1 PARTITION OF items FOR VALUES IN (1);
CREATE INDEX ON items_cat_1 USING hnsw (embedding vector_l2_ops);
```

## 72: How do you track index build progress?

Query `pg_stat_progress_create_index`. The `phase` column shows the stage of the build. HNSW progress is reported with `blocks_done` and `blocks_total`, and IVFFlat progress with `tuples_done` and `tuples_total`, as the README shows. The percentage is only meaningful in the phases that report it.

```sql
SELECT phase,
  round(100.0 * blocks_done / nullif(blocks_total, 0), 1) AS pct
FROM pg_stat_progress_create_index;
```

## 73: What does the "graph no longer fits into maintenance_work_mem" notice mean?

It means the HNSW graph grew larger than `maintenance_work_mem` during the build, so the build uses disk and takes much longer. Raise `maintenance_work_mem` for the session before you create the index. Do not set it so high that the server runs out of memory.

```sql
SET maintenance_work_mem = '8GB';
CREATE INDEX items_hnsw_idx ON items USING hnsw (embedding vector_l2_ops);
```

## 74: How do you speed up index builds with parallel workers?

Raise `max_parallel_maintenance_workers` for the session. The default is 2, and the README notes that the leader process also works. If you use many workers, you may also need a higher `max_parallel_workers`.

```sql
SET max_parallel_maintenance_workers = 7;
```

## 75: How do you vacuum an HNSW index without slowing everything down?

The README says vacuuming can take a while on HNSW indexes, and suggests reindexing first. Run `REINDEX INDEX CONCURRENTLY` to rebuild the index without blocking writes, then run `VACUUM` on the table. Schedule both for quiet hours on large tables.

```sql
REINDEX INDEX CONCURRENTLY items_hnsw_idx;
VACUUM items;
```

## 76: What should you check before you upgrade pgvector to 1.0?

Read the 1.0 upgrade notes. HNSW iterative scans are on by default in 1.0, which can slow down queries that filter by distance. Rewrite those queries with a materialized CTE, or set `hnsw.iterative_scan` to off for the database. IVFFlat's default probes changed to `sqrt(lists)`, so restore the old value if your tests depend on it.

```sql
ALTER DATABASE mydb SET hnsw.iterative_scan = off;
ALTER DATABASE mydb SET ivfflat.probes = 1;
```

## 77: How do you insert many vectors in one statement from Node.js?

Build one `INSERT` with many value rows and pass all parameters in one array. For very large loads, use `COPY` instead, which the README lists as a bulk loading example. Keep batches moderate, so one statement does not become too large.

```javascript
const rows = [
  ["doc a", [0.1, 0.2, 0.3]],
  ["doc b", [0.4, 0.5, 0.6]],
];

const values = [];
const params = [];
rows.forEach(([content, vec], i) => {
  values.push(`($${i * 2 + 1}, $${i * 2 + 2})`);
  params.push(content, pgvector.toSql(vec));
});

await client.query(
  `INSERT INTO items (content, embedding) VALUES ${values.join(", ")}`,
  params,
);
```

## 78: How do you use a vector distance in Knex.js?

The `pgvector/knex` helper adds distance functions to the Knex instance. You order by a helper such as `knex.l2Distance` and use `limit` as usual. The package also provides `maxInnerProduct`, `cosineDistance`, `l1Distance`, `hammingDistance`, and `jaccardDistance`.

```javascript
import pgvector from "pgvector/knex";

const items = await knex("items")
  .orderBy(knex.l2Distance("embedding", [1, 2, 3]))
  .limit(5);
```

## 79: Which database libraries does pgvector-node support?

pgvector-node supports node-postgres, Knex.js, Objection.js, Kysely, Sequelize, pg-promise, Prisma, Postgres.js, Slonik, TypeORM, MikroORM, Drizzle ORM, deno-postgres, and Bun SQL. The core idea is the same in every library: register the types, convert arrays with `toSql`, and use the distance operator in an `ORDER BY`.

## 80: Why do results look incomplete when some rows have NULL embeddings?

Those rows are never added to the approximate index, so they cannot appear in an index scan. They are still in the table, so an exact query over all rows can return them. Decide whether NULL embeddings should exist at all, and filter them out with `WHERE embedding IS NOT NULL` so your queries are clear about what they search.

## 81: What causes an HNSW query to return fewer rows than LIMIT after adding an index?

The index scan stops after it visits a set number of candidates, and the result is limited by `hnsw.max_scan_tuples` and by memory, which is `work_mem` times `hnsw.scan_mem_multiplier`. Turn on iterative scans, raise `hnsw.ef_search`, or raise these limits when a filter removes many candidates. Check the query with `EXPLAIN ANALYZE` after each change.

## 82: Why is recall low after creating an IVFFlat index on a small table?

The index was built with too little data for the number of lists, so the cluster centers are poor. The README advice is to drop the index until the table has more data, then create it again. Until then, an exact search without the index is the better choice.

```sql
DROP INDEX items_ivf_idx;
```

## 83: When should you use sparsevec instead of vector?

Use `sparsevec` when most of the values in each embedding are zero, such as learned sparse embeddings or term weights from a keyword model. Storage stays small for those rows, and inner product works well over the non-zero values. Dense models should keep using `vector` or `halfvec`.

## 84: How do you choose between L2, inner product, and cosine distance?

Use the distance that your embedding model was trained for. For normalized vectors, cosine and inner product give the same ranking, and L2 gives the same ranking too. For unnormalized vectors, cosine ignores length while L2 and inner product do not. Test each option on a labeled sample, and use one operator class per index.

## 85: Why does ORDER BY with a similarity expression sometimes skip the index?

An `ORDER BY` must use the distance operator directly for the planner to match the index. Writing `ORDER BY 1 - (embedding <=> $1) DESC` hides the operator inside an expression, so the index cannot be used. Keep `ORDER BY embedding <=> $1` and compute the similarity in the `SELECT` list.

```sql
-- uses the index
SELECT id, 1 - (embedding <=> $1) AS similarity
FROM items
ORDER BY embedding <=> $1
LIMIT 5;
```

## 86: How do you index a column that holds mixed dimensions?

Postgres cannot build an index over rows with different dimensions in the same column. The README suggests an expression index with a `WHERE` clause that selects only the rows with one dimension count. Queries must include the same condition so the planner can use it.

```sql
CREATE INDEX items_dim3_idx
ON items USING hnsw ((embedding::vector(3)) vector_l2_ops)
WHERE (vector_dims(embedding) = 3);
```

## 87: Why would you set STORAGE PLAIN on a vector column?

The README shows `STORAGE PLAIN` in its performance notes for a `halfvec` column. It tells Postgres not to compress or move the value out of line. Test it on your data before you rely on it.

```sql
CREATE TABLE items (embedding halfvec(3) STORAGE PLAIN);
```

## 88: How do you debug a query that does not use the index?

Start with `EXPLAIN (ANALYZE, BUFFERS)` and check the operator class, the distance operator, and the `ORDER BY` expression. Confirm the table is large enough for the planner to prefer the index, and that you have run `ANALYZE` after loading data. Check for parallel plan choices, and avoid wrapping the vector column in a function.

## 89: What happens when the index operator class does not match the query operator?

For example, an index built with `vector_l2_ops` cannot serve a query that uses `<=>`. The planner falls back to an exact sort, so the query is correct but slow. Match the operator class to the operator you use in every query.

```sql
CREATE INDEX ON items USING hnsw (embedding vector_cosine_ops);
SELECT id FROM items ORDER BY embedding <=> '[3,1,2]' LIMIT 5;
```

## 90: How do you connect with a pool and register types for each connection?

Use the `onConnect` option of the pool, as shown in the README. The callback runs for every new connection, so you never run a query on a connection that lacks the types.

```javascript
import pg from "pg";
import pgvector from "pgvector/pg";

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  onConnect: async (client) => await pgvector.registerTypes(client),
});
```

## 91: How do you protect vector queries from SQL injection in Node.js?

Never build SQL with string concatenation for user input. Pass the vector and the limit as parameters, and pass the vector through `pgvector.toSql`. Validate the length of the array against your model's dimension count before you run the query.

```javascript
const EXPECTED_DIMS = 1536;

function toQueryVector(input) {
  if (!Array.isArray(input) || input.length !== EXPECTED_DIMS) {
    throw new Error("bad embedding size");
  }
  return pgvector.toSql(input);
}
```

## 92: How do you handle vector values that are NaN or Infinity?

pgvector does not allow NaN, Infinity or negative Infinity in vectors, as the README reference states. Check values in your application before they reach the database. A failed insert then gives a clear error instead of a bad row in the table.

```javascript
const isFinite = (v) => Number.isFinite(v);
if (!embedding.every(isFinite)) {
  throw new Error("embedding contains non-finite values");
}
```

## 93: What is a good order for loading data and creating an index?

Load the data first, then create the index. Building once from the full dataset is faster and gives better graph or cluster quality than inserting into an existing index. For IVFFlat, the data must exist before the build, as the README advises.

## 94: Why should you run ANALYZE after a large load?

`ANALYZE` updates the table statistics that the planner uses to estimate costs. Without it, the planner may choose a sequential scan for a table that has grown, or an index scan for a table that is now small. Run it after large imports and after large deletes.

```sql
ANALYZE items;
```

## 95: How does the m value affect HNSW memory?

Each node stores up to `m` links per layer, so a higher `m` gives a larger index. The index memory grows with `m`, and the build takes longer. Increase it only when `ef_search` alone does not reach your recall target.

## 96: How should ef_search relate to LIMIT?

`ef_search` must be at least as large as the `LIMIT`, because the candidate list cannot return more rows than it holds. Measure recall and latency at several values of `ef_search` before you pick one.

## 97: How do you measure recall for an approximate query?

Run the same query twice, once with the index and once as an exact scan, then compare the ids. The exact scan is available by turning off index scans for the session. The overlap between the two lists is your recall at k.

```sql
SET enable_indexscan = off;
SELECT id FROM items ORDER BY embedding <-> $1 LIMIT 10;
RESET enable_indexscan;
SELECT id FROM items ORDER BY embedding <-> $1 LIMIT 10;
```

## 98: How do you write a recall test in Node.js?

Pick a set of real query vectors and run each one two ways: exact and approximate. Count how many exact ids also appear in the approximate result. Store the average as a number you track when you change index settings.

```javascript
async function recallAtK(client, queryVector, k = 10) {
  await client.query("BEGIN");
  await client.query("SET LOCAL enable_indexscan = off");
  const e = await client.query(
    "SELECT id FROM items ORDER BY embedding <-> $1 LIMIT $2",
    [pgvector.toSql(queryVector), k],
  );
  await client.query("COMMIT");

  const a = await client.query(
    "SELECT id FROM items ORDER BY embedding <-> $1 LIMIT $2",
    [pgvector.toSql(queryVector), k],
  );

  const exactIds = new Set(e.rows.map((r) => r.id));
  const hits = a.rows.filter((r) => exactIds.has(r.id)).length;
  return hits / k;
}
```

## 99: Does an HNSW index need to fit in memory?

The README FAQ says indexes do not have to fit in memory, but query speed depends on how much of the index stays in cache. An index that does not fit causes disk reads, which makes queries slower. Plan for RAM that holds the hot part of the index, or use `halfvec` or binary quantization to shrink it.

## 100: How do you read an EXPLAIN plan for a vector search?

Look for the index node, the number of rows removed by filters, the buffers read, and the actual time. A large number of removed rows points to a filter problem. High buffer reads point to the index not fitting in cache. Compare the estimated and actual row counts, because a large difference suggests stale statistics.

# Advanced Questions (101-150)

## 101: How does the HNSW graph search work internally?

HNSW stacks several layers of a proximity graph. The top layers have few nodes with long links, and the bottom layer has every vector with short links. A search enters at the top, greedily moves to the closest node on each layer, then runs a wider search on the bottom layer. `ef_search` sets how wide that bottom-layer search is.

## 102: How does an IVFFlat index assign vectors to lists?

During the build, pgvector runs k-means to pick `lists` cluster centers from the data. Each vector is then stored in the list of its nearest center. At query time, the search compares the query with the centers, picks the closest `probes` lists, and computes exact distances only for the vectors in those lists.

## 103: Why does IVFFlat recall drop as the table grows with inserts?

The centers were learned from the old data, so new vectors may land in unbalanced lists. Some lists become very large and others stay small, which changes the work per query. The usual fix is to rebuild the index after large changes, and to watch list sizes if you can.

## 104: How does pgvector resume an HNSW scan when a filter removes candidates?

With iterative scans, the index keeps its graph traversal state and produces more candidates when the executor asks for more rows. The scan stops when it has enough rows or reaches limits such as `hnsw.max_scan_tuples` and the memory cap. This is why the limits matter: they bound the cost of a filter that matches very few rows.

## 105: Why can relaxed_order return rows slightly out of order?

With `relaxed_order`, the scan returns candidates as the probes produce them, and a later batch can contain a row closer than one already returned. This saves work because the scan does not have to finish a full sort first. The README says to use a materialized CTE if you need strict ordering.

## 106: What is the planner problem with a distance filter and HNSW?

The README explains that the Postgres executor does not push a distance filter into the index scan the way you might expect. If the filter sits in the same `WHERE` clause as the `ORDER BY`, the query can behave differently, and iterative scans may read more than needed. The workaround is a materialized CTE that returns the nearest rows first, with the distance filter outside it.

## 107: How does the planner decide between an index scan and a sort?

It estimates the number of rows that match each filter, the cost of the index scan, and the cost of a sort over the rows. For vector search, the cost model depends on the index parameters and the number of rows that the scan is expected to produce. Since pgvector 0.8.0, the cost estimation was improved for filtered queries, which helps the planner pick an index more often when a filter is present.

## 108: How does a parallel HNSW build work?

The leader process sets up shared memory and starts parallel workers, which add tuples to a shared graph. The build uses `maintenance_work_mem` for the graph, so a larger budget keeps more of the graph in memory. The README recommends raising `max_parallel_maintenance_workers` and, for large counts, `max_parallel_workers`.

## 109: What does asynchronous I/O for indexes change in pgvector 1.0?

Indexes can now issue asynchronous reads, which lets the server overlap disk requests during a scan. The benefit depends on the disk, so the README asks you to set `effective_io_concurrency` correctly for your hardware. Check it with `SHOW effective_io_concurrency` before you judge the performance.

```sql
SHOW effective_io_concurrency;
```

## 110: How are deleted rows handled in an HNSW index?

Postgres marks deleted heap tuples, and the HNSW index keeps pointers to them until vacuum removes them. Searches skip dead tuples, but the graph still has those nodes, which can waste work and reduce the candidate quality. Vacuum cleans the index, and for large churn the README suggests a reindex first.

## 111: How do you build an index on a live table without blocking writes?

Use `CREATE INDEX CONCURRENTLY`. Postgres scans the table twice and waits for older transactions, so the build takes longer but writes continue. The concurrent build cannot run inside a transaction block, so run it from a migration step that is not wrapped in one.

```sql
CREATE INDEX CONCURRENTLY items_hnsw_idx
ON items USING hnsw (embedding vector_cosine_ops);
```

## 112: How big is an HNSW index compared with the table?

The index stores the graph and the vector values for the indexed column, so it can be several times the size of the table's vector column. The exact ratio depends on `m`, the dimensions, and the element type. Measure with `pg_relation_size` on a sample before you size a production server.

```sql
SELECT pg_size_pretty(pg_relation_size('items_hnsw_idx'));
```

## 113: How do you estimate memory for an HNSW index?

Start from the number of rows, the bytes per vector (`4 * dimensions + 8` for `vector`, and `2 * dimensions + 8` for `halfvec`), and the graph links per node, which grow with `m`. Build a test index on a sample, then scale the measured size by the row count. Leave room in RAM for the table, other indexes, and query work.

## 114: What does binary quantization cost in accuracy?

Binary quantization keeps only the sign of each element, which throws away most of the value detail. The first-pass ranking can miss true neighbors, so you need a larger candidate set and a re-ranking step with full vectors. The trade-off is much smaller indexes and faster first-pass search at the price of more work per query.

## 115: How do Matryoshka embeddings fit with subvector indexes?

Matryoshka models are trained so that a prefix of the embedding works as a smaller embedding. You can index `subvector(embedding, 1, k)` for a small `k`, then re-rank the candidates with the full vector. This gives a small index for fast search while keeping the full dimensions for accuracy.

## 116: Why would you choose a halfvec index for 3,072-dimension embeddings?

A `vector` index stops at 2,000 dimensions, so a 3,072-dimension model cannot use a plain `vector` HNSW index. A `halfvec` index supports up to 4,000 dimensions, and it also halves the index element size. You pay a precision cost, so measure recall against exact search on your data.

## 117: How do bit indexes handle Hamming and Jaccard distance?

`bit_hamming_ops` and `bit_jaccard_ops` are the operator classes for HNSW and IVFFlat on `bit` columns. Hamming distance counts differing bits, which is fast to compute with bit operations. Jaccard distance is a set similarity, so it fits data where the presence of a feature matters more than its absence.

## 118: What is the practical limit for sparse vector indexes?

HNSW can index a `sparsevec` with up to 1,000 non-zero elements per vector. Above that, the index cannot store the row. Rows with more non-zero elements need another representation, or you need to drop low-weight terms before insert. Check your sparse model's typical count on real data before you commit to this design.

## 119: What can go wrong when you merge keyword and vector scores directly?

BM25 scores and cosine distances use different scales and different distributions, so adding them directly gives one signal more weight by accident. Normalizing with min and max helps but depends on the query set. Rank-based fusion such as Reciprocal Rank Fusion avoids this problem, which is why the README points to it.

## 120: How would you add a cross-encoder re-ranker after a pgvector search?

Retrieve a larger candidate set with pgvector, such as 50 rows, then send each query and candidate text pair to a cross-encoder model. Sort by the model score and return the top few. The re-ranker is slower per item, so the candidate count is the main cost control.

```javascript
const { rows } = await client.query(
  "SELECT id, content FROM items ORDER BY embedding <=> $1 LIMIT 50",
  [pgvector.toSql(queryVector)],
);
const scored = await Promise.all(
  rows.map(async (row) => ({
    ...row,
    score: await rerank(userQuery, row.content),
  })),
);
scored.sort((a, b) => b.score - a.score);
const top = scored.slice(0, 5);
```

## 121: How do you isolate tenants with pgvector and row-level security?

Enable row-level security on the table and write a policy that compares `tenant_id` with a session setting. Each request sets the tenant in the session, so queries only see that tenant's rows. Combine this with a B-tree index on `tenant_id`, and check with `EXPLAIN` that the policy and the index work together.

```sql
ALTER TABLE items ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON items
USING (tenant_id = current_setting('app.tenant_id')::int);
```

## 122: How does pgvector work with Citus for horizontal scale?

The README lists Citus as an option for sharding, with an example in the pgvector-python repository. You choose a distribution column, usually the tenant or a partition key, so each shard holds part of the data. Each query should include that column, so Citus sends it to one shard instead of all of them.

## 123: How do read replicas affect vector search?

Replicas receive the same WAL records as the primary, so HNSW and IVFFlat indexes exist on them as well. You can send read-only search queries to replicas to spread the load. Keep in mind that a replica can lag behind the primary, so new embeddings may not show up right away.

## 124: When does an HNSW index stop being the right choice for large data?

HNSW keeps its graph in memory during queries for good speed, so it gets expensive when the index is much larger than RAM. At that point, a disk-based index such as StreamingDiskANN in pgvectorscale can be a better fit. Test both on your data size, since the break-even point depends on the query rate and latency target.

## 125: How does pgvectorscale's StreamingDiskANN index differ from HNSW?

pgvectorscale adds a `diskann` index type, based on the DiskANN algorithm, and it builds on the pgvector types. It is designed for indexes that do not fit in memory, and it can store compressed vectors with `storage_layout = memory_optimized`. You create it with the cosine or other operator class, as in pgvector.

```sql
CREATE EXTENSION IF NOT EXISTS vectorscale CASCADE;

CREATE INDEX document_embedding_idx
ON document_embedding
USING diskann (embedding vector_cosine_ops);
```

## 126: How does pgvectorscale filter by labels?

pgvectorscale lets you put a `smallint[]` labels column in the `diskann` index, then filter with the array overlap operator `&&`. The README says label values must fit in the `smallint` range, which is from -32768 to 32767. This keeps the filter inside the index, instead of filtering after the search.

```sql
CREATE INDEX documents_diskann_idx
ON documents USING diskann (embedding vector_cosine_ops, labels);

SELECT id FROM documents
WHERE labels && '{1,4}'
ORDER BY embedding <=> $1
LIMIT 10;
```

## 127: What are the main StreamingDiskANN build parameters?

The README lists `num_neighbors` (default 50), `search_list_size` (default 100), `max_alpha` (default 1.2), `storage_layout` (`memory_optimized` or `plain`), and `num_bits_per_dimension` for the compressed layout. Higher `num_neighbors` and `search_list_size` improve graph quality and accuracy, at the cost of slower builds. You set them in the `WITH` clause.

```sql
CREATE INDEX document_embedding_idx
ON document_embedding
USING diskann (embedding)
WITH (num_neighbors = 50);
```

## 128: How do you choose between pgvector HNSW and pgvectorscale DiskANN?

HNSW in pgvector is the simpler choice, runs in the core extension, and fits well when the index fits in RAM. DiskANN in pgvectorscale is for larger indexes where memory is the limit, and it supports label filtering in the index. Benchmark both at your row count, dimensions, and recall target, because the README benchmarks are from one setup.

## 129: How does pg_dump handle pgvector columns and indexes?

`pg_dump` writes `CREATE EXTENSION vector` and the column types, so a restore recreates the schema. The restore target must have the pgvector binaries installed, and the same major version of Postgres that the extension supports. Test a restore on a copy of production before you rely on it for recovery.

## 130: What is the security risk with building vector literals from user text?

If user input is pasted into the SQL text, an attacker can change the query. A vector literal looks harmless, but it is still code if you concatenate it. Always pass the vector as a bound parameter, convert it with `pgvector.toSql`, and check its length and values in the application first.

## 131: What is the precision trade-off between vector and halfvec?

`vector` stores single precision floats, about seven significant decimal digits. `halfvec` stores half precision, about three significant decimal digits. For normalized embeddings whose elements are small numbers, the rounding can change the order of close neighbors. Compare the top results for both types on a labeled test set before you choose.

## 132: What happens with a zero vector and cosine distance?

The cosine distance of a zero vector is undefined, because the vector has no direction. The README says zero vectors are not indexed for cosine distance, so they never appear in index scans. Reject zero vectors at insert time, or store them with a NULL embedding and handle them in the application.

## 133: How do you migrate to a new embedding model?

Add a new column for the new dimensions, backfill it in batches, build a new index, and switch the application to read the new column when it is ready. Keep the old column until you have compared recall on a sample. Drop the old column only after the switch has been stable for a while.

```sql
ALTER TABLE items ADD COLUMN embedding_v2 vector(1024);
-- backfill in batches, then:
CREATE INDEX CONCURRENTLY items_v2_hnsw_idx
ON items USING hnsw (embedding_v2 vector_cosine_ops);
```

## 134: How do you design a retrieval table for a RAG system with pgvector?

Use one row per chunk, with the source document id, the chunk text, a `tsvector` column for keyword search, the `vector` column, and metadata columns that filters need. Add a B-tree index on the metadata that users filter on, and an HNSW index on the embedding. Keep the model name and dimension count in the table or in a config record, so you know which embeddings you can compare.

## 135: How do partitions and HNSW indexes interact in planning?

Each partition has its own index, so the planner can skip partitions that the filter rules out. A top-k query still has to merge the results from every partition it reads, which adds work. Partitioning is most useful when the filter column is part of the partition key and the number of partitions stays moderate.

## 136: How do you monitor pgvector query performance in production?

Use `pg_stat_statements` to find the slowest search queries, and `pg_stat_user_indexes` to see how often each index is used. Track the latency at the chosen `hnsw.ef_search`, and run a recall check on a sample on a schedule. A change in latency with no change in query volume often points to a new index setting or a lost cache.

## 137: When is exact search better than an approximate index?

For a selective filter that keeps only a few hundred or a few thousand rows, the planner can use a B-tree index and sort the small set exactly. The result is exact and fast enough, and it avoids the recall loss. Keep an HNSW index for the cases where the filter keeps a large share of rows.

## 138: How does the planner handle a LIMIT with a very selective filter?

When the filter is very selective, the planner may choose the B-tree index on the filter, then sort the matching rows by distance. The vector index is then not used, which is correct because the sort is cheap. If the plan is wrong, check the row estimates with `EXPLAIN ANALYZE` and refresh statistics with `ANALYZE`.

## 139: How would you recover from a recall drop after a large delete?

Dead rows can leave the HNSW graph with stale links, so searches get weaker candidates. Run `REINDEX INDEX CONCURRENTLY` to rebuild the index, then `VACUUM` the table, as the README suggests for churn. Check recall again on your test set before you close the incident.

## 140: How do you debug a search that became slow after adding an index?

Compare the plan before and after with `EXPLAIN (ANALYZE, BUFFERS)`. Check whether the index is used at all, whether the filter removes many candidates, and whether the index fits in cache. Then test `hnsw.ef_search`, `hnsw.iterative_scan`, and the query shape, such as a materialized CTE, one change at a time.

## 141: How do you plan an index build on 50 million rows with a short window?

Estimate the build time on a sample first, then decide between HNSW and IVFFlat. IVFFlat builds faster and uses less memory, but it needs a good choice of lists and probes. For HNSW, raise `maintenance_work_mem` and `max_parallel_maintenance_workers` for the session, watch `pg_stat_progress_create_index`, and rehearse the build on a copy of the database if the window is strict.

## 142: How would you design search for a multi-tenant SaaS with thousands of tenants?

Use a shared table with `tenant_id`, row-level security, and a B-tree index on the tenant column. Put the vector index on the same table, and check the plan for a typical tenant. Very large tenants can get their own partition, and very small tenants can share one table without problems.

## 143: What should you consider when you run pgvector on a serverless Postgres service?

Check which pgvector version the provider runs, whether it supports the index types you need, and how memory is limited per instance. An index that does not fit the instance memory will be slow after a scale-to-zero cold start. Check the provider's documentation for the extension list, rather than relying on this answer.

## 144: How does parallel query affect exact pgvector search?

A sequential scan with a sort can use parallel workers, which speeds up exact search over large tables. The planner decides whether to go parallel based on table size and cost settings, such as `max_parallel_workers_per_gather`. The README troubleshooting section lists the cases where a parallel table scan does not happen.

## 145: How does pgvector compare with a dedicated vector database?

pgvector keeps vectors in the same database as your application data, so you can join, use transactions, and use full-text search in one place. Dedicated vector databases can offer more scale-out options and built-in features for very large collections. Choose pgvector when your data already lives in Postgres and your scale fits one primary and its replicas.

## 146: What quantization options does pgvector offer?

pgvector offers `halfvec` for half precision storage, `binary_quantize` for one bit per element, and `subvector` for indexing a prefix of dimensions. Binary quantized candidates are usually re-ranked with the full vectors. pgvector does not have product quantization built in, so teams that need it use another tool or pgvectorscale for disk-based search.

## 147: How do you design a benchmark for a pgvector configuration?

Use a labeled query set with exact neighbors computed once, a dataset close to production size, and warm caches. Measure recall at k and the latency percentiles at several `hnsw.ef_search` values, and record index build time and size. Keep the test in code so you can repeat it after each change.

## 148: How would you evaluate whether hybrid search helps for your data?

Build a set of queries with labeled relevant documents, then compare keyword only, vector only, and fused results with a metric such as recall at k or NDCG. Hybrid search helps most when users type exact names or codes that embeddings miss. Check the fused output with the same test before you ship it.

## 149: How does pgvector handle vectors with different element precision in one query?

A query must use the same type on both sides of a distance operator, or Postgres needs a cast. Casting `vector` to `halfvec` in the query lets you compare against a `halfvec` index, as long as the cast matches the index expression. Mixing types without a plan for the cast often causes the index to be skipped.

## 150: What would you check first when pgvector results look wrong in production?

Check the embedding model and the input text used at query time, because a different model or text format gives unrelated neighbors. Then check for NULL or zero vectors, the distance operator and operator class, and the filters that remove candidates. Finally measure recall against exact search on the same data, so you know whether the problem is the index or the data.
