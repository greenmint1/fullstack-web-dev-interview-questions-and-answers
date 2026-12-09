# Elasticsearch / OpenSearch Vector Search Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about vector search in Elasticsearch and OpenSearch: 50 easy, 50 moderate and 50 advanced. The answers target Elasticsearch 9.x and OpenSearch 3.x, and the JavaScript examples use the current `@elastic/elasticsearch` and `@opensearch-project/opensearch` clients. Where a feature only exists in one product, or only in a recent minor version, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is vector search in Elasticsearch and OpenSearch?](#1-what-is-vector-search-in-elasticsearch-and-opensearch)
- [2: What is an embedding?](#2-what-is-an-embedding)
- [3: How is vector search different from keyword search?](#3-how-is-vector-search-different-from-keyword-search)
- [4: Which field type stores vectors in Elasticsearch?](#4-which-field-type-stores-vectors-in-elasticsearch)
- [5: Which field type stores vectors in OpenSearch, and what setting does it need?](#5-which-field-type-stores-vectors-in-opensearch-and-what-setting-does-it-need)
- [6: What must the dimension value match?](#6-what-must-the-dimension-value-match)
- [7: What is a kNN search?](#7-what-is-a-knn-search)
- [8: What is HNSW?](#8-what-is-hnsw)
- [9: How do you run a kNN search in Elasticsearch?](#9-how-do-you-run-a-knn-search-in-elasticsearch)
- [10: What do k and num_candidates mean?](#10-what-do-k-and-num_candidates-mean)
- [11: What does the score mean in a vector search result?](#11-what-does-the-score-mean-in-a-vector-search-result)
- [12: Which similarity functions does Elasticsearch offer for dense vectors?](#12-which-similarity-functions-does-elasticsearch-offer-for-dense-vectors)
- [13: Why do dot_product vectors need unit length?](#13-why-do-dot_product-vectors-need-unit-length)
- [14: How do you index a document with a vector in Node.js using the Elasticsearch client?](#14-how-do-you-index-a-document-with-a-vector-in-nodejs-using-the-elasticsearch-client)
- [15: How do you index a document with a vector in Node.js using the OpenSearch client?](#15-how-do-you-index-a-document-with-a-vector-in-nodejs-using-the-opensearch-client)
- [16: When can you search a document you just indexed?](#16-when-can-you-search-a-document-you-just-indexed)
- [17: What is a semantic_text field?](#17-what-is-a-semantic_text-field)
- [18: What is an inference endpoint in Elasticsearch?](#18-what-is-an-inference-endpoint-in-elasticsearch)
- [19: What is ELSER?](#19-what-is-elser)
- [20: What is the difference between a dense and a sparse vector?](#20-what-is-the-difference-between-a-dense-and-a-sparse-vector)
- [21: What is BM25?](#21-what-is-bm25)
- [22: What is hybrid search?](#22-what-is-hybrid-search)
- [23: What is reciprocal rank fusion?](#23-what-is-reciprocal-rank-fusion)
- [24: What is the retriever API in Elasticsearch?](#24-what-is-the-retriever-api-in-elasticsearch)
- [25: What is the neural search plugin in OpenSearch?](#25-what-is-the-neural-search-plugin-in-opensearch)
- [26: What are the engines in the OpenSearch k-NN plugin?](#26-what-are-the-engines-in-the-opensearch-k-nn-plugin)
- [27: What makes the Lucene engine useful?](#27-what-makes-the-lucene-engine-useful)
- [28: What does the Faiss engine add?](#28-what-does-the-faiss-engine-add)
- [29: What is a pre-filter in a kNN search?](#29-what-is-a-pre-filter-in-a-knn-search)
- [30: How do you add a filter to a kNN search in Elasticsearch?](#30-how-do-you-add-a-filter-to-a-knn-search-in-elasticsearch)
- [31: How do you add a filter to a kNN query in OpenSearch?](#31-how-do-you-add-a-filter-to-a-knn-query-in-opensearch)
- [32: How do you combine a normal query with a kNN option in Elasticsearch?](#32-how-do-you-combine-a-normal-query-with-a-knn-option-in-elasticsearch)
- [33: What is the difference between query context and filter context?](#33-what-is-the-difference-between-query-context-and-filter-context)
- [34: How do you connect the Elasticsearch Node.js client to Elastic Cloud?](#34-how-do-you-connect-the-elasticsearch-nodejs-client-to-elastic-cloud)
- [35: How do you create an index from Node.js?](#35-how-do-you-create-an-index-from-nodejs)
- [36: How do you bulk index many vectors from Node.js?](#36-how-do-you-bulk-index-many-vectors-from-nodejs)
- [37: How do you delete a document with the Node.js client?](#37-how-do-you-delete-a-document-with-the-nodejs-client)
- [38: What is an index alias and why do vector teams use it?](#38-what-is-an-index-alias-and-why-do-vector-teams-use-it)
- [39: How much memory do raw float vectors need?](#39-how-much-memory-do-raw-float-vectors-need)
- [40: What is a shard in the context of vector search?](#40-what-is-a-shard-in-the-context-of-vector-search)
- [41: Do replicas help vector search?](#41-do-replicas-help-vector-search)
- [42: What does the element_type setting do in dense_vector?](#42-what-does-the-element_type-setting-do-in-dense_vector)
- [43: Why do long documents get split into chunks before embedding?](#43-why-do-long-documents-get-split-into-chunks-before-embedding)
- [44: What is a mapping, and can you change it?](#44-what-is-a-mapping-and-can-you-change-it)
- [45: How do you limit the fields returned in a vector search?](#45-how-do-you-limit-the-fields-returned-in-a-vector-search)
- [46: How do you paginate vector search results?](#46-how-do-you-paginate-vector-search-results)
- [47: What is the semantic query in Elasticsearch?](#47-what-is-the-semantic-query-in-elasticsearch)
- [48: Do indexing and querying have to use the same embedding model?](#48-do-indexing-and-querying-have-to-use-the-same-embedding-model)
- [49: What is cosine similarity?](#49-what-is-cosine-similarity)
- [50: Give a common case where vector search is more useful than keyword search.](#50-give-a-common-case-where-vector-search-is-more-useful-than-keyword-search)

### Moderate Questions (51-100)

- [51: How do you set HNSW parameters for a dense_vector field in Elasticsearch?](#51-how-do-you-set-hnsw-parameters-for-a-dense_vector-field-in-elasticsearch)
- [52: What do m and ef_construction do?](#52-what-do-m-and-ef_construction-do)
- [53: What does num_candidates control at query time?](#53-what-does-num_candidates-control-at-query-time)
- [54: What is recall in vector search, and how do you measure it?](#54-what-is-recall-in-vector-search-and-how-do-you-measure-it)
- [55: How do you run an exact kNN search instead of an approximate one in Elasticsearch?](#55-how-do-you-run-an-exact-knn-search-instead-of-an-approximate-one-in-elasticsearch)
- [56: What is int8 quantization and why does it help?](#56-what-is-int8-quantization-and-why-does-it-help)
- [57: What is int4 quantization?](#57-what-is-int4-quantization)
- [58: What is Better Binary Quantization (BBQ)?](#58-what-is-better-binary-quantization-bbq)
- [59: How do you turn on oversampling and rescoring for a quantized field?](#59-how-do-you-turn-on-oversampling-and-rescoring-for-a-quantized-field)
- [60: What are the trade-offs of quantization?](#60-what-are-the-trade-offs-of-quantization)
- [61: What does the default index type of a dense_vector field depend on?](#61-what-does-the-default-index-type-of-a-dense_vector-field-depend-on)
- [62: What is the difference between hnsw and flat index types?](#62-what-is-the-difference-between-hnsw-and-flat-index-types)
- [63: How does the knn_vector method look in OpenSearch with the Faiss engine?](#63-how-does-the-knn_vector-method-look-in-opensearch-with-the-faiss-engine)
- [64: What is the space_type setting in OpenSearch?](#64-what-is-the-space_type-setting-in-opensearch)
- [65: How do you pick an engine in OpenSearch: lucene or faiss?](#65-how-do-you-pick-an-engine-in-opensearch-lucene-or-faiss)
- [66: How do you run a kNN query in OpenSearch with the k-NN query clause?](#66-how-do-you-run-a-knn-query-in-opensearch-with-the-k-nn-query-clause)
- [67: What is the neural query in OpenSearch?](#67-what-is-the-neural-query-in-opensearch)
- [68: How do you set up an embedding ingest pipeline in OpenSearch?](#68-how-do-you-set-up-an-embedding-ingest-pipeline-in-opensearch)
- [69: What is a hybrid query in OpenSearch?](#69-what-is-a-hybrid-query-in-opensearch)
- [70: How do you build a hybrid search pipeline in OpenSearch?](#70-how-do-you-build-a-hybrid-search-pipeline-in-opensearch)
- [71: Why does hybrid search need score normalization?](#71-why-does-hybrid-search-need-score-normalization)
- [72: What does min_max normalization do?](#72-what-does-min_max-normalization-do)
- [73: How do you weight the lexical and vector parts of a hybrid query?](#73-how-do-you-weight-the-lexical-and-vector-parts-of-a-hybrid-query)
- [74: How do you run a hybrid search with a search pipeline in Node.js?](#74-how-do-you-run-a-hybrid-search-with-a-search-pipeline-in-nodejs)
- [75: What is reciprocal rank fusion in the Elasticsearch rrf retriever?](#75-what-is-reciprocal-rank-fusion-in-the-elasticsearch-rrf-retriever)
- [76: How do you write a hybrid search with the rrf retriever in Elasticsearch?](#76-how-do-you-write-a-hybrid-search-with-the-rrf-retriever-in-elasticsearch)
- [77: How do you give one retriever more weight in an rrf search?](#77-how-do-you-give-one-retriever-more-weight-in-an-rrf-search)
- [78: What does the linear retriever do?](#78-what-does-the-linear-retriever-do)
- [79: When do you pick linear over rrf?](#79-when-do-you-pick-linear-over-rrf)
- [80: How does semantic_text simplify indexing?](#80-how-does-semantic_text-simplify-indexing)
- [81: How do you create an ELSER inference endpoint?](#81-how-do-you-create-an-elser-inference-endpoint)
- [82: What is the difference between a sparse and a dense inference endpoint?](#82-what-is-the-difference-between-a-sparse-and-a-dense-inference-endpoint)
- [83: How do you run a semantic query on a semantic_text field?](#83-how-do-you-run-a-semantic-query-on-a-semantic_text-field)
- [84: How do you call an external embedding provider through an inference endpoint?](#84-how-do-you-call-an-external-embedding-provider-through-an-inference-endpoint)
- [85: How do you update the vector mapping when the embedding model changes?](#85-how-do-you-update-the-vector-mapping-when-the-embedding-model-changes)
- [86: What is the reindex API used for in vector work?](#86-what-is-the-reindex-api-used-for-in-vector-work)
- [87: How do you check that the index is using the vector type you expect?](#87-how-do-you-check-that-the-index-is-using-the-vector-type-you-expect)
- [88: How do you filter a hybrid search so both halves use the same filter?](#88-how-do-you-filter-a-hybrid-search-so-both-halves-use-the-same-filter)
- [89: How do you guard a vector search query against an empty or bad vector?](#89-how-do-you-guard-a-vector-search-query-against-an-empty-or-bad-vector)
- [90: How do you handle timeouts for a slow kNN query?](#90-how-do-you-handle-timeouts-for-a-slow-knn-query)
- [91: What does the knn query do on OpenSearch shards that have no vector field?](#91-what-does-the-knn-query-do-on-opensearch-shards-that-have-no-vector-field)
- [92: Why does a vector search sometimes return fewer than k results?](#92-why-does-a-vector-search-sometimes-return-fewer-than-k-results)
- [93: How do you test the relevance of a vector search?](#93-how-do-you-test-the-relevance-of-a-vector-search)
- [94: What is the role of the _source field in vector search results?](#94-what-is-the-role-of-the-_source-field-in-vector-search-results)
- [95: How do you update one document's vector without reindexing everything?](#95-how-do-you-update-one-documents-vector-without-reindexing-everything)
- [96: What happens to vector search when you delete many documents?](#96-what-happens-to-vector-search-when-you-delete-many-documents)
- [97: How do you choose the number of shards for a vector index?](#97-how-do-you-choose-the-number-of-shards-for-a-vector-index)
- [98: What is the cost of having more dimensions in a vector?](#98-what-is-the-cost-of-having-more-dimensions-in-a-vector)
- [99: How do you use a multi-field query together with a kNN query?](#99-how-do-you-use-a-multi-field-query-together-with-a-knn-query)
- [100: What is a common mistake when moving a keyword search to hybrid search?](#100-what-is-a-common-mistake-when-moving-a-keyword-search-to-hybrid-search)

### Advanced Questions (101-150)

- [101: How does HNSW search work at the graph level?](#101-how-does-hnsw-search-work-at-the-graph-level)
- [102: Why does HNSW memory grow faster than the raw vector size?](#102-why-does-hnsw-memory-grow-faster-than-the-raw-vector-size)
- [103: How do you estimate memory for a dense_vector HNSW index?](#103-how-do-you-estimate-memory-for-a-dense_vector-hnsw-index)
- [104: How do off-heap and on-heap memory matter for vector search?](#104-how-do-off-heap-and-on-heap-memory-matter-for-vector-search)
- [105: What is the segment merge cost for vector indexes?](#105-what-is-the-segment-merge-cost-for-vector-indexes)
- [106: How does int8 quantization change the recall profile?](#106-how-does-int8-quantization-change-the-recall-profile)
- [107: How does BBQ work with rescoring?](#107-how-does-bbq-work-with-rescoring)
- [108: What is DiskBBQ or bbq_disk, and when would you use it?](#108-what-is-diskbbq-or-bbq_disk-and-when-would-you-use-it)
- [109: How does the Lucene engine handle filters differently from the Faiss engine in OpenSearch?](#109-how-does-the-lucene-engine-handle-filters-differently-from-the-faiss-engine-in-opensearch)
- [110: How do you find out which filter strategy a query used?](#110-how-do-you-find-out-which-filter-strategy-a-query-used)
- [111: How does the RRF formula work in detail?](#111-how-does-the-rrf-formula-work-in-detail)
- [112: Why does a single strong keyword match sometimes lose in an RRF merge?](#112-why-does-a-single-strong-keyword-match-sometimes-lose-in-an-rrf-merge)
- [113: How does the linear retriever normalize scores?](#113-how-does-the-linear-retriever-normalize-scores)
- [114: How does normalization in OpenSearch hybrid search work step by step?](#114-how-does-normalization-in-opensearch-hybrid-search-work-step-by-step)
- [115: What are the risks of min_max normalization in a hybrid query?](#115-what-are-the-risks-of-min_max-normalization-in-a-hybrid-query)
- [116: How does the z_score normalization technique differ from min_max?](#116-how-does-the-z_score-normalization-technique-differ-from-min_max)
- [117: How do you design a multi-tenant vector index?](#117-how-do-you-design-a-multi-tenant-vector-index)
- [118: How do you keep a tenant filter from being forgotten?](#118-how-do-you-keep-a-tenant-filter-from-being-forgotten)
- [119: How does document-level security interact with kNN queries?](#119-how-does-document-level-security-interact-with-knn-queries)
- [120: How do you scale a vector index to many nodes?](#120-how-do-you-scale-a-vector-index-to-many-nodes)
- [121: What is the effect of replicas on kNN query throughput?](#121-what-is-the-effect-of-replicas-on-knn-query-throughput)
- [122: How do you handle a hot spot in vector search?](#122-how-do-you-handle-a-hot-spot-in-vector-search)
- [123: What is the cost of a kNN query compared with a keyword query?](#123-what-is-the-cost-of-a-knn-query-compared-with-a-keyword-query)
- [124: How do you handle very large vector sets, such as one billion vectors?](#124-how-do-you-handle-very-large-vector-sets-such-as-one-billion-vectors)
- [125: What is matryoshka embedding truncation?](#125-what-is-matryoshka-embedding-truncation)
- [126: How do you version embeddings across model changes?](#126-how-do-you-version-embeddings-across-model-changes)
- [127: How do you benchmark a vector index before a launch?](#127-how-do-you-benchmark-a-vector-index-before-a-launch)
- [128: What do HNSW build parameters cost at index time?](#128-what-do-hnsw-build-parameters-cost-at-index-time)
- [129: How do you choose between Elasticsearch and a dedicated vector database for a large vector workload?](#129-how-do-you-choose-between-elasticsearch-and-a-dedicated-vector-database-for-a-large-vector-workload)
- [130: What is the effect of the refresh interval on bulk vector loads?](#130-what-is-the-effect-of-the-refresh-interval-on-bulk-vector-loads)
- [131: How does the bulk helper handle failures in Node.js?](#131-how-does-the-bulk-helper-handle-failures-in-nodejs)
- [132: How do you keep the query vector and the stored vectors consistent in a pipeline?](#132-how-do-you-keep-the-query-vector-and-the-stored-vectors-consistent-in-a-pipeline)
- [133: What is a cross-encoder reranker, and how does it fit with vector search?](#133-what-is-a-cross-encoder-reranker-and-how-does-it-fit-with-vector-search)
- [134: How do you measure the quality cost of approximate search?](#134-how-do-you-measure-the-quality-cost-of-approximate-search)
- [135: Why can a vector search return duplicates of the same content?](#135-why-can-a-vector-search-return-duplicates-of-the-same-content)
- [136: How do you collapse results by a parent document ID?](#136-how-do-you-collapse-results-by-a-parent-document-id)
- [137: How does the knn option interact with aggregations?](#137-how-does-the-knn-option-interact-with-aggregations)
- [138: What security settings protect a vector search endpoint?](#138-what-security-settings-protect-a-vector-search-endpoint)
- [139: What are the risks of letting users send arbitrary query vectors?](#139-what-are-the-risks-of-letting-users-send-arbitrary-query-vectors)
- [140: How do you protect the embedding model call in the query path?](#140-how-do-you-protect-the-embedding-model-call-in-the-query-path)
- [141: How do you handle a failing inference endpoint for semantic_text?](#141-how-do-you-handle-a-failing-inference-endpoint-for-semantic_text)
- [142: What changes when you move from a single-node test cluster to production?](#142-what-changes-when-you-move-from-a-single-node-test-cluster-to-production)
- [143: How do you back up and restore a large vector index?](#143-how-do-you-back-up-and-restore-a-large-vector-index)
- [144: How do you monitor a vector search system in production?](#144-how-do-you-monitor-a-vector-search-system-in-production)
- [145: How does a version upgrade affect vector indexes?](#145-how-does-a-version-upgrade-affect-vector-indexes)
- [146: How do you handle a reindex of a 500 million document vector index with no downtime?](#146-how-do-you-handle-a-reindex-of-a-500-million-document-vector-index-with-no-downtime)
- [147: How do you decide between a semantic_text field and a manual dense_vector pipeline?](#147-how-do-you-decide-between-a-semantic_text-field-and-a-manual-dense_vector-pipeline)
- [148: What are the trade-offs of putting vectors in a separate index from the text?](#148-what-are-the-trade-offs-of-putting-vectors-in-a-separate-index-from-the-text)
- [149: How do you reason about the score threshold for a semantic search?](#149-how-do-you-reason-about-the-score-threshold-for-a-semantic-search)
- [150: How would you design a production hybrid search for a large catalog?](#150-how-would-you-design-a-production-hybrid-search-for-a-large-catalog)

---

# Easy Questions (1-50)

## 1: What is vector search in Elasticsearch and OpenSearch?

Vector search finds documents by meaning instead of by exact words. A model turns each document, or each chunk of a document, into a list of numbers called an embedding. The same model turns the search text into a list of numbers too, and the engine returns the stored vectors that are closest to it. Both products keep these vectors in a kNN index next to the normal text index.

## 2: What is an embedding?

An embedding is a fixed-length array of floating point numbers produced by an embedding model. Common sizes are 384, 768 and 1024 values. Texts with a similar meaning get vectors that point in a similar direction, so distance between vectors is a proxy for how related two texts are. The number of values is called the dimensions of the model.

## 3: How is vector search different from keyword search?

Keyword search, usually BM25 in both products, matches the terms that appear in the text and scores them by how often they occur and how rare they are. Vector search compares meaning, so "car" can match "automobile" even though the words differ. Keyword search is still better for exact values such as product codes, error messages and names. Most production systems use both and combine the results.

## 4: Which field type stores vectors in Elasticsearch?

Elasticsearch uses the `dense_vector` field type. You set `dims` to the number of values in each vector. The mapping below creates a text field and a 384-dimension vector field.

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": { "type": "text" },
      "embedding": {
        "type": "dense_vector",
        "dims": 384,
        "similarity": "cosine"
      }
    }
  }
}
```

## 5: Which field type stores vectors in OpenSearch, and what setting does it need?

OpenSearch uses the `knn_vector` field type, and the index must have `index.knn` set to `true`. The `dimension` value is the vector size, and the `method` block picks the algorithm, engine and parameters.

```json
PUT /products
{
  "settings": { "index.knn": true },
  "mappings": {
    "properties": {
      "embedding": {
        "type": "knn_vector",
        "dimension": 384,
        "method": {
          "name": "hnsw",
          "space_type": "l2",
          "engine": "lucene",
          "parameters": { "m": 16, "ef_construction": 100 }
        }
      }
    }
  }
}
```

## 6: What must the dimension value match?

Every document vector and every query vector must have exactly that many numbers. If the lengths differ, the request fails with an error. Take the value from the embedding model's output size, and remember that changing it later means creating a new index and reindexing all the data.

## 7: What is a kNN search?

kNN stands for k-nearest neighbors. A kNN search returns the k stored vectors that are closest to the query vector. An exact kNN search compares the query with every vector in the index, which is accurate but slow on large data. An approximate kNN search uses an index structure, usually HNSW, to skip most vectors, which is much faster and only slightly less accurate.

## 8: What is HNSW?

HNSW stands for Hierarchical Navigable Small World. It is a graph where each vector links to some of its nearby vectors, and the links are spread over several layers. A search starts at the sparse top layer, moves greedily toward the query, then drops to the next layer until it reaches the dense bottom layer. Elasticsearch and OpenSearch both use HNSW for approximate kNN.

## 9: How do you run a kNN search in Elasticsearch?

Use the `knn` option at the top level of the `_search` body. The `field` names the vector field, `query_vector` holds the query embedding (384 numbers for the mapping in question 4), `k` is the number of hits to return, and `num_candidates` controls how many candidates each shard collects.

```json
POST /products/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, -0.03, 0.88],
    "k": 10,
    "num_candidates": 100
  },
  "_source": ["title"]
}
```

The vector above is shortened for readability. A real request sends all 384 values.

## 10: What do k and num_candidates mean?

`k` is how many nearest hits you want back from the whole search. `num_candidates` is how many candidate vectors each shard looks at before the results are merged. `num_candidates` must be greater than `k`, and Elasticsearch caps it at 10,000. A larger `num_candidates` usually improves recall, but it makes the query slower.

## 11: What does the score mean in a vector search result?

The score is a number that ranks hits within one result list. For cosine similarity, the raw value runs from -1 to 1, and Elasticsearch rescales it to a range of 0 to 1 so higher is always better. Scores from different queries or different indexes should not be compared directly because they are not calibrated against each other.

## 12: Which similarity functions does Elasticsearch offer for dense vectors?

The `similarity` setting on `dense_vector` supports `cosine`, `dot_product`, `l2_norm` and `max_inner_product`. Cosine compares the angle between vectors and ignores length. L2 norm uses straight-line distance. Pick the function your embedding model was trained for, since the model documentation usually names it.

## 13: Why do dot_product vectors need unit length?

For unit-length vectors, the dot product equals the cosine similarity, and the dot product is cheaper to compute. Elasticsearch expects normalized vectors when you use `dot_product`, and it rejects vectors that are not normalized. If your model does not return normalized vectors, use `cosine` instead or normalize the vectors before indexing.

## 14: How do you index a document with a vector in Node.js using the Elasticsearch client?

Create a client with `@elastic/elasticsearch` and call `client.index` with a `document` object. The `getEmbedding` function below stands for whatever code calls your embedding model.

```js
const { Client } = require("@elastic/elasticsearch");

const client = new Client({
  node: "http://localhost:9200",
  auth: { apiKey: process.env.ES_API_KEY },
});

async function indexProduct(id, title) {
  const embedding = await getEmbedding(title); // your model call, returns 384 numbers
  await client.index({
    index: "products",
    id,
    document: { title, embedding },
  });
}
```

## 15: How do you index a document with a vector in Node.js using the OpenSearch client?

Create a client with `@opensearch-project/opensearch` and pass the body in the `body` property. The call looks almost the same as the Elasticsearch one, but the client options differ, especially for TLS and authentication.

```js
const { Client } = require("@opensearch-project/opensearch");

const client = new Client({
  node: "https://localhost:9200",
  auth: { username: "admin", password: process.env.OS_PASSWORD },
});

await client.index({
  index: "products",
  id: "1",
  body: { title: "Red running shoes", embedding: vector },
});
```

## 16: When can you search a document you just indexed?

A document becomes visible to search after the next refresh of its shard. Both products refresh about once per second by default. For tests, you can call `client.indices.refresh({ index: 'products' })` to make the new data visible right away. Do not do that on every write in production, because frequent refreshes create many small segments.

## 17: What is a semantic_text field?

`semantic_text` is an Elasticsearch field type that hides the embedding work. You point it at an inference endpoint with `inference_id`, and Elasticsearch creates the embeddings and the vector mapping for you. At query time, a `semantic` query sends the text through the same endpoint, so you do not have to call an embedding model in your application code.

## 18: What is an inference endpoint in Elasticsearch?

An inference endpoint is a saved configuration for a model, stored through the `_inference` API. It can point to a model that runs inside Elasticsearch, such as ELSER or E5, or to an external provider. You create one with a request like `PUT _inference/text_embedding/my-embeddings`, where the path holds the task type and the endpoint name.

## 19: What is ELSER?

ELSER stands for Elastic Learned Sparse EncodeR. It is a model from Elastic that turns text into a sparse vector: a set of weighted terms, most of which are zero. Because the output looks like a weighted set of words, ELSER works without the fine-tuning that many dense models need for a new domain. It runs through the Elasticsearch inference service with the `sparse_embedding` task type.

## 20: What is the difference between a dense and a sparse vector?

A dense vector has a value at every position, and its length is fixed by the model, such as 384. A sparse vector has most positions equal to zero, and it is stored as pairs of term and weight. Elasticsearch stores dense vectors in `dense_vector` fields and sparse vectors in `sparse_vector` fields. ELSER produces sparse vectors, and most sentence embedding models produce dense ones.

## 21: What is BM25?

BM25 is the default text relevance formula in Elasticsearch and OpenSearch. It scores a document higher when the query terms appear often in it, when those terms are rare across the index, and when the field is short. It is the right tool for exact words, and it is the lexical half of most hybrid search setups.

## 22: What is hybrid search?

Hybrid search runs a lexical query and a vector query, then merges the two result lists into one ranked list. The merge can use weighted score combination, which needs score normalization, or reciprocal rank fusion, which only uses the rank positions. Hybrid search usually finds more relevant results than either method alone because the two methods miss different things.

## 23: What is reciprocal rank fusion?

Reciprocal rank fusion, or RRF, gives each document a score of 1 divided by the sum of a rank constant and the document's rank in each result list. The scores are added up across all lists. Elasticsearch's default `rank_constant` is 60. Because RRF uses only rank positions, it does not need the raw scores to be on the same scale.

## 24: What is the retriever API in Elasticsearch?

The retriever API is a way to build a search from a tree of retrievers. Each retriever returns a ranked list, and a parent retriever combines them. Retrievers include `standard`, `knn`, `rrf`, `linear` and `text_similarity_reranker`. You put a `retriever` key in the `_search` body instead of `query` or `knn`, which makes hybrid search and reranking easier to read.

## 25: What is the neural search plugin in OpenSearch?

The neural search plugin connects OpenSearch to models that run in ML Commons. An ingest processor, such as `text_embedding`, creates embeddings when documents are indexed. A `neural` query sends the search text to the same model at query time. The plugin needs ML Commons, and the model must be registered and deployed before you use it.

## 26: What are the engines in the OpenSearch k-NN plugin?

The `engine` value in a `knn_vector` method picks the library that builds the index. The main engines are `lucene`, which uses Lucene's native HNSW, and `faiss`, which uses the Faiss library. The `nmslib` engine still appears in older docs but is deprecated, so new indexes should not use it. The k-NN methods page lists the parameters and supported space types for each engine.

## 27: What makes the Lucene engine useful?

The Lucene engine stores its HNSW graph with Lucene's own code, so it works well with normal OpenSearch features. Its main advantage is efficient filtering: a filter in the kNN query can narrow the candidates without losing many results. It is a good first choice when filters are common in your queries.

## 28: What does the Faiss engine add?

Faiss is a library from Meta for similarity search. The OpenSearch Faiss engine supports HNSW and IVF indexes, and it can apply encoders such as product quantization and scalar quantization. These encoders reduce memory a lot, which matters when you store many millions of vectors. Check the k-NN docs for your version to see which encoders and filter behaviors apply.

## 29: What is a pre-filter in a kNN search?

A pre-filter applies a condition to the candidate vectors during the kNN search, so only documents that match the filter can be returned. For example, you can search only products in the "shoes" category. Without a pre-filter, you would take the top hits first and remove the non-matching ones afterward, which can leave you with fewer results than you asked for.

## 30: How do you add a filter to a kNN search in Elasticsearch?

Put a `filter` key inside the `knn` option. The filter uses the normal query DSL, so `term`, `range` and `bool` all work. The example below returns only products in the shoes category.

```json
POST /products/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, -0.03, 0.88],
    "k": 10,
    "num_candidates": 100,
    "filter": {
      "term": { "category": "shoes" }
    }
  }
}
```

## 31: How do you add a filter to a kNN query in OpenSearch?

Put a `filter` inside the `knn` query for the vector field. The filter is applied during the search, and it uses the normal query DSL. The Lucene engine handles this kind of filter well.

```json
POST /products/_search
{
  "query": {
    "knn": {
      "embedding": {
        "vector": [0.12, -0.03, 0.88],
        "k": 10,
        "filter": {
          "term": { "category": "shoes" }
        }
      }
    }
  }
}
```

## 32: How do you combine a normal query with a kNN option in Elasticsearch?

You can put a `query` and a `knn` in the same `_search` body. Elasticsearch runs both, takes the union of their hits, and adds their scores together for documents that appear in both. This is a quick way to mix keyword and vector results, but for precise control you should use the `rrf` or `linear` retriever instead.

## 33: What is the difference between query context and filter context?

In query context, Elasticsearch calculates a relevance score for each match. In filter context, it only checks yes or no and skips scoring, so the result can be cached and runs faster. Use `filter` for exact conditions such as a category, a status or a date range, and use `must` or `should` when the score should matter.

## 34: How do you connect the Elasticsearch Node.js client to Elastic Cloud?

Pass the `cloud` option with your deployment ID and an API key. The `cloud` option is an alternative to giving a node URL. Store the API key in an environment variable and never commit it to source control.

```js
const { Client } = require("@elastic/elasticsearch");

const client = new Client({
  cloud: { id: process.env.ES_CLOUD_ID },
  auth: { apiKey: process.env.ES_API_KEY },
});
```

## 35: How do you create an index from Node.js?

Call `client.indices.create` with the index name, the settings and the mappings. The mappings object has the same shape as the JSON body you would send to the REST API. Create the index before you bulk load data, because the mapping decides the vector type and dimension.

```js
await client.indices.create({
  index: "products",
  mappings: {
    properties: {
      title: { type: "text" },
      embedding: { type: "dense_vector", dims: 384, similarity: "cosine" },
    },
  },
});
```

## 36: How do you bulk index many vectors from Node.js?

In `@elastic/elasticsearch`, `client.helpers.bulk` takes a data source, a function that turns each item into a document, and a batch size. It sends many documents per request and reports how many failed. In `@opensearch-project/opensearch`, you call `client.bulk` and pass an array that alternates an action line and a document line.

```js
const result = await client.helpers.bulk({
  datasource: products,
  onDocument(product) {
    return { index: { _index: "products", _id: product.id } };
  },
  flushBytes: 5000000,
});
console.log(result.failed);
```

## 37: How do you delete a document with the Node.js client?

Call `client.delete` with the index and the document ID. The deleted document is marked as deleted, and its vector stays in the graph until the segment merges. Many deletes can make the index use more memory and slow searches until merges clean it up.

## 38: What is an index alias and why do vector teams use it?

An alias is a name that points to one or more indexes. Applications search the alias, and the team can switch the alias to a new index with an atomic update. This is how you change the embedding model or the mapping with no downtime: build a new index, load it, then move the alias.

## 39: How much memory do raw float vectors need?

Each float value takes 4 bytes, so one vector of 384 floats needs 1,536 bytes. One million such vectors need about 1.5 GB just for the raw values, before the HNSW graph is added. This arithmetic is the first step in any memory estimate for vector search.

## 40: What is a shard in the context of vector search?

A shard is a piece of an index that holds part of the documents. Each shard has its own kNN and HNSW graph. A kNN query runs on every shard that holds the field, then the results are merged. More shards spread the work across nodes, but each small shard adds overhead.

## 41: Do replicas help vector search?

Replicas are copies of a shard. They help because a kNN query can run on any copy, so more replicas give more query throughput. Replicas also use the same memory again, so adding them raises the cost of vector storage.

## 42: What does the element_type setting do in dense_vector?

The `element_type` setting decides how each value is stored. `float` is the default and uses 4 bytes per value. `byte` stores 8-bit integers, and `bit` stores one bit per value for binary vectors. Choose the type that matches your model output, since the input values must fit that type.

## 43: Why do long documents get split into chunks before embedding?

An embedding model has a maximum input length, and a single vector cannot represent a long document well. Splitting the document into chunks, such as one per paragraph or a fixed number of tokens, gives each vector a focused meaning. When you search, the best chunk points you to the right part of the document. Store the document ID on each chunk so you can group results later.

## 44: What is a mapping, and can you change it?

A mapping defines the field types, analyzers and vector settings of an index. Most changes to an existing field are not allowed, because the stored data depends on the old mapping. For vector fields, changing the dimension, the similarity or the index options requires a new index and a reindex. Adding a new field to the mapping is usually allowed.

## 45: How do you limit the fields returned in a vector search?

Use the `_source` option to name the fields you need. This keeps the response small, which matters when you return many hits. Vector fields are large, so leaving them out of `_source` is a common and useful habit.

```json
POST /products/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, -0.03, 0.88],
    "k": 10,
    "num_candidates": 100
  },
  "_source": ["title", "price"]
}
```

## 46: How do you paginate vector search results?

The `from` and `size` values work for shallow pages, but the index setting `index.max_result_window` caps their sum, usually at 10,000. For deeper pages, use `search_after` with a sort on a unique field. A kNN search also has a hard limit on `k` and `num_candidates`, so most vector apps show a fixed number of results instead of endless paging.

## 47: What is the semantic query in Elasticsearch?

The `semantic` query is used with a `semantic_text` field. You give the field name and the text, and Elasticsearch runs the query through the field's inference endpoint. It is the simplest way to search by meaning when you use the semantic field type.

```json
POST /articles/_search
{
  "query": {
    "semantic": {
      "field": "content",
      "query": "how do I reset my password"
    }
  }
}
```

## 48: Do indexing and querying have to use the same embedding model?

Yes. Vectors from different models live in different spaces, so distances between them mean nothing. If you index with one model and query with another, the results look random. When you change models, rebuild the vectors for all the documents and move the query code to the new model at the same time.

## 49: What is cosine similarity?

Cosine similarity measures the angle between two vectors. Two vectors that point the same way have a similarity close to 1, vectors at right angles are close to 0, and opposite vectors are close to -1. Cosine ignores the length of the vector, so it is a common choice for text embeddings.

## 50: Give a common case where vector search is more useful than keyword search.

A help center often has articles that use different words than the customer. A user who types "my card got declined" should see an article titled "payment failed" even though no word overlaps. Vector search, or hybrid search, finds those articles because the meaning is close even when the words are not.

---

# Moderate Questions (51-100)

## 51: How do you set HNSW parameters for a dense_vector field in Elasticsearch?

Use the `index_options` block in the mapping. Set `type` to `hnsw`, then set `m` (graph links per vector, default 16) and `ef_construction` (candidate list size while building, default 100). These two values are fixed once the index is created, so pick them before you load data.

```json
PUT /products
{
  "mappings": {
    "properties": {
      "embedding": {
        "type": "dense_vector",
        "dims": 384,
        "similarity": "cosine",
        "index_options": {
          "type": "hnsw",
          "m": 24,
          "ef_construction": 200
        }
      }
    }
  }
}
```

## 52: What do m and ef_construction do?

`m` sets how many neighbor links each vector keeps in the graph. A higher `m` improves recall on hard queries, but it adds memory and makes indexing slower. `ef_construction` sets how wide the search is while the graph is built. A higher value gives a better graph and slower indexing. Both are build-time settings, so changing them means reindexing.

## 53: What does num_candidates control at query time?

`num_candidates` controls how many candidate vectors the HNSW search explores on each shard before it returns the best `k`. It is the main knob for recall at query time. You can change it on every request without reindexing, so it is the first value to tune when results are slightly off.

## 54: What is recall in vector search, and how do you measure it?

Recall is the share of the true nearest neighbors that the approximate search actually returns. To measure it, run an exact search for a sample of queries and compare the top `k` IDs with the approximate results. The score is the overlap divided by `k`. Teams that skip this step often tune speed without knowing how much quality they lost.

## 55: How do you run an exact kNN search instead of an approximate one in Elasticsearch?

Use a `script_score` query with a vector function such as `cosineSimilarity`. It scores every matching document, so it is exact but slow. Use it for small filtered sets or for measuring recall, not for the main path of a large index.

```json
POST /products/_search
{
  "query": {
    "script_score": {
      "query": { "term": { "category": "shoes" } },
      "script": {
        "source": "cosineSimilarity(params.qv, 'embedding') + 1.0",
        "params": { "qv": [0.12, -0.03, 0.88] }
      }
    }
  }
}
```

## 56: What is int8 quantization and why does it help?

Int8 quantization stores each float value as an 8-bit integer after scaling it into a fixed range. Memory drops by about 75 percent compared with 4-byte floats. Recall usually drops only a little, and Elasticsearch keeps the original float vectors for rescoring. In Elasticsearch you select it with `index_options` type `int8_hnsw`.

## 57: What is int4 quantization?

Int4 quantization packs each value into 4 bits, which cuts memory by about 87 percent compared with floats. The saving is larger, but the accuracy loss is bigger too, so test recall on your own data. In Elasticsearch the type is `int4_hnsw`, and it works best with `oversample` rescoring turned on.

## 58: What is Better Binary Quantization (BBQ)?

BBQ reduces each dimension to a single bit with correction data that keeps the distances accurate. It gives the biggest memory reduction of the quantized options, and newer releases use it by default for float vectors with 384 or more dimensions. In the mapping it is `bbq_hnsw`, and BBQ needs more than 64 dimensions.

## 59: How do you turn on oversampling and rescoring for a quantized field?

Set `rescore_vector` in the kNN query, with an `oversample` factor. Elasticsearch fetches more candidates using the quantized vectors, then rescores them with the full-precision vectors and returns the top `k`. A factor of 3 is a common start. This recovers most of the recall lost to quantization at a small cost in latency.

```json
POST /products/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, -0.03, 0.88],
    "k": 10,
    "num_candidates": 100,
    "rescore_vector": { "oversample": 3.0 }
  }
}
```

## 60: What are the trade-offs of quantization?

Quantization saves memory and can speed up search, but it costs some accuracy, and the saving depends on the dimensions and the data. Scalar quantization like int8 is safe for most apps. Binary and 4-bit options need more testing and usually rescoring. Always measure recall before and after you change the type.

## 61: What does the default index type of a dense_vector field depend on?

Elasticsearch picks the default index type from the vector size and your license. For float vectors with 384 or more dimensions, the newer releases default to `bbq_hnsw`, and smaller vectors default to `int8_hnsw`. Check the mapping reference for your exact 9.x version, because the defaults changed between minor releases. Set `index_options` yourself if you need a fixed result.

## 62: What is the difference between hnsw and flat index types?

`hnsw` builds a graph for approximate search, which is fast and accurate for large sets. `flat` stores the vectors with no graph, so every query compares all vectors. A flat index can be the right choice for small filtered sets, because it has no build cost and always gives exact results.

## 63: How does the knn_vector method look in OpenSearch with the Faiss engine?

The method block sets `engine` to `faiss`, the algorithm to `hnsw`, the distance measure in `space_type`, and the graph settings in `parameters`. The example below uses L2 distance and sets `m` and `ef_construction`.

```json
PUT /products
{
  "settings": { "index.knn": true },
  "mappings": {
    "properties": {
      "embedding": {
        "type": "knn_vector",
        "dimension": 384,
        "method": {
          "name": "hnsw",
          "engine": "faiss",
          "space_type": "innerproduct",
          "parameters": { "m": 16, "ef_construction": 100 }
        }
      }
    }
  }
}
```

## 64: What is the space_type setting in OpenSearch?

`space_type` sets the distance function the index uses, such as `l2`, `innerproduct`, `cosinesimil` or `l1`. It must match what the embedding model expects. Some space types apply only to some engines, so check the supported list for your engine before you create the index.

## 65: How do you pick an engine in OpenSearch: lucene or faiss?

Choose `lucene` when you need efficient filtering and the simplest setup with normal OpenSearch features. Choose `faiss` when you want a larger set of quantization encoders or a memory-heavy use case that benefits from them. Test both with your own filters, since the best choice depends on how often queries use filters.

## 66: How do you run a kNN query in OpenSearch with the k-NN query clause?

Use a `knn` query inside `query`. Name the vector field, then set the query vector and `k`. The `k` value applies to the shard-level search, and the final number of hits is set by the request `size`.

```json
POST /products/_search
{
  "size": 10,
  "query": {
    "knn": {
      "embedding": {
        "vector": [0.12, -0.03, 0.88],
        "k": 10
      }
    }
  }
}
```

## 67: What is the neural query in OpenSearch?

The `neural` query sends the text to a model registered in ML Commons and runs the vector search for you. You give the field name, the query text and the model ID. It needs an ingest pipeline with a text embedding processor, so the stored documents already have vectors.

```json
POST /products/_search
{
  "query": {
    "neural": {
      "embedding": {
        "query_text": "waterproof hiking boots",
        "model_id": "your-model-id",
        "k": 10
      }
    }
  }
}
```

## 68: How do you set up an embedding ingest pipeline in OpenSearch?

Create a pipeline with a `text_embedding` processor. It reads the text from one field, calls the model, and writes the vector to another field. Every document indexed through the pipeline gets its embedding without application code.

```json
PUT /_ingest/pipeline/embed-products
{
  "processors": [
    {
      "text_embedding": {
        "model_id": "your-model-id",
        "field_map": { "title": "embedding" }
      }
    }
  ]
}
```

## 69: What is a hybrid query in OpenSearch?

A `hybrid` query wraps two or more sub-queries, usually a `match` query and a `neural` or `knn` query. The sub-queries run separately and return their own score lists. A search pipeline with a normalization processor then combines those lists into one ranked result.

## 70: How do you build a hybrid search pipeline in OpenSearch?

Create a search pipeline with a `normalization-processor` in `phase_results_processors`. Set the normalization technique, such as `min_max`, and the combination technique, such as `arithmetic_mean`. Then attach the pipeline to the search request with the `search_pipeline` parameter.

```json
PUT /_search/pipeline/hybrid-pipeline
{
  "description": "Normalize with min_max and combine with weights",
  "phase_results_processors": [
    {
      "normalization-processor": {
        "normalization": { "technique": "min_max" },
        "combination": {
          "technique": "arithmetic_mean",
          "parameters": { "weights": [0.3, 0.7] }
        }
      }
    }
  ]
}
```

## 71: Why does hybrid search need score normalization?

BM25 scores and vector similarity scores live on different scales. BM25 can range from 0 to many, while cosine similarity sits between 0 and 1. If you add the raw values, the bigger scale wins every time. Normalization brings each sub-query's scores to a common range before they are combined.

## 72: What does min_max normalization do?

Min-max normalization rescales the scores in one result list so the lowest becomes 0 and the highest becomes 1. It keeps the order inside each list and makes the lists comparable. Its weak point is that one outlier score changes the scale for the whole list. For that reason, teams sometimes use `l2` normalization for vector scores instead.

## 73: How do you weight the lexical and vector parts of a hybrid query?

Use the `weights` parameter of the combination technique. The array has one value per sub-query, in the same order as the queries in the `hybrid` clause. Weights often start at 0.3 for keyword and 0.7 for vector, then you adjust them with a test set of queries and judged results.

## 74: How do you run a hybrid search with a search pipeline in Node.js?

Send the `hybrid` query with the `search_pipeline` parameter set to the pipeline name. The Node.js client accepts the same body as the REST API, so the code looks almost like the JSON example.

```js
const { Client } = require("@opensearch-project/opensearch");

const client = new Client({
  node: "https://localhost:9200",
  auth: { username: "admin", password: process.env.OS_PASSWORD },
});

const response = await client.search({
  index: "products",
  search_pipeline: "hybrid-pipeline",
  body: {
    size: 10,
    query: {
      hybrid: {
        queries: [
          { match: { title: { query: "waterproof hiking boots" } } },
          {
            neural: {
              embedding: {
                query_text: "waterproof hiking boots",
                model_id: process.env.MODEL_ID,
                k: 20,
              },
            },
          },
        ],
      },
    },
  },
});
```

## 75: What is reciprocal rank fusion in the Elasticsearch rrf retriever?

The `rrf` retriever takes a list of child retrievers, ranks each child's results, and merges them with reciprocal rank fusion. It needs no score normalization, so it works well when the child scores are on very different scales. Its main settings are `rank_constant`, default 60, and `rank_window_size`, default 10, which sets how many results each child contributes.

## 76: How do you write a hybrid search with the rrf retriever in Elasticsearch?

Put a `standard` retriever for the text query and a `knn` retriever for the vector query inside an `rrf` retriever. Set `rank_window_size` to a value larger than `size`, so each child has enough results for the merge.

```json
POST /products/_search
{
  "retriever": {
    "rrf": {
      "retrievers": [
        {
          "standard": {
            "query": { "match": { "title": "waterproof hiking boots" } }
          }
        },
        {
          "knn": {
            "field": "embedding",
            "query_vector": [0.12, -0.03, 0.88],
            "k": 20,
            "num_candidates": 100
          }
        }
      ],
      "rank_window_size": 50,
      "rank_constant": 60
    }
  },
  "size": 10
}
```

## 77: How do you give one retriever more weight in an rrf search?

Recent Elasticsearch 9.x releases support a weight on each child retriever. You wrap the child in an object with `retriever` and `weight`, and the weight must be zero or more. Without a weight, a child counts as 1.0. Check the retriever reference for your exact version before you rely on this.

## 78: What does the linear retriever do?

The `linear` retriever normalizes the scores of its child retrievers and combines them with a weighted sum. It keeps score magnitude, so a very strong match in one list still matters. You set a `normalizer` and a `weight` on each child, and the default weight is 1.0.

## 79: When do you pick linear over rrf?

Pick `linear` when the score magnitude carries meaning, for example when a strong keyword match should beat a weak vector match. Pick `rrf` when the scores are hard to compare or when you want a stable, tuning-free merge. Many teams start with `rrf` and move to `linear` after they measure the results.

## 80: How does semantic_text simplify indexing?

A `semantic_text` field stores the text and the embeddings together, and Elasticsearch chunks the text and calls the inference endpoint for you. You do not need to write an ingest pipeline or manage vector dimensions. The field type also hides the vector details, so score ranges can differ from a plain `dense_vector` field.

```json
PUT /articles
{
  "mappings": {
    "properties": {
      "content": {
        "type": "semantic_text",
        "inference_id": "my-elser-endpoint"
      }
    }
  }
}
```

## 81: How do you create an ELSER inference endpoint?

Call `PUT _inference/sparse_embedding/<name>` with the `elasticsearch` service and the ELSER model ID. The model must be downloaded and deployed on your ML nodes first. Once the endpoint exists, a `semantic_text` field can point to it with `inference_id`.

```json
PUT _inference/sparse_embedding/my-elser-endpoint
{
  "service": "elasticsearch",
  "service_settings": {
    "num_allocations": 1,
    "num_threads": 1,
    "model_id": ".elser_model_2_linux-x86_64"
  }
}
```

## 82: What is the difference between a sparse and a dense inference endpoint?

A sparse endpoint, such as ELSER, produces weighted terms and is stored in a sparse vector field. A dense endpoint produces a fixed-size float array, such as E5 or an external embedding API, and is stored in a dense vector field. The task type in the URL tells Elasticsearch which kind you are creating.

## 83: How do you run a semantic query on a semantic_text field?

Use the `semantic` query with the field name and the text. Elasticsearch sends the text to the field's inference endpoint and runs the matching search. You can combine it with other clauses in a `bool` query or put it inside a retriever for hybrid search.

## 84: How do you call an external embedding provider through an inference endpoint?

Create the endpoint with the provider's service name, such as `openai`, and put the API key in the service settings. Elasticsearch then calls the provider for indexing and querying. You can use a secret or a keystore setting to keep the key out of the request history.

## 85: How do you update the vector mapping when the embedding model changes?

Create a new index with the new dimension and similarity. Build the new endpoint or pipeline, reindex the data into the new index, and check the results. Then switch the alias that the app uses. This keeps the old index in service until the new one is ready.

## 86: What is the reindex API used for in vector work?

`_reindex` copies documents from one index to another, and it can run an ingest pipeline on each document. Teams use it to compute new embeddings for old data or to move to a new mapping. Run it with `wait_for_completion=false` on large indexes and check the task status.

## 87: How do you check that the index is using the vector type you expect?

Call the mapping API and read the `index_options` of the vector field. Elasticsearch shows the chosen type, such as `bbq_hnsw` or `int8_hnsw`, even when you did not set it. Checking this after every mapping change catches silent defaults before they affect search quality.

```js
const mapping = await client.indices.getMapping({ index: "products" });
console.log(mapping.products.mappings.properties.embedding.index_options);
```

## 88: How do you filter a hybrid search so both halves use the same filter?

Put the filter in the `retriever` at the top level. The `rrf` and `linear` retrievers accept a `filter` that applies to all their children. This is simpler and safer than adding the same condition to each child, because you cannot forget one.

## 89: How do you guard a vector search query against an empty or bad vector?

Validate the vector length and values in your code before you send the request. Check that the length equals the `dims` value and that every value is a finite number. Elasticsearch returns an error on a wrong length, but an error at the API layer is easier to log and handle.

```js
function assertVector(vector, dims) {
  if (!Array.isArray(vector) || vector.length !== dims) {
    throw new Error(`expected ${dims} values, got ${vector?.length}`);
  }
  if (!vector.every(Number.isFinite)) {
    throw new Error("vector contains a value that is not a finite number");
  }
}
```

## 90: How do you handle timeouts for a slow kNN query?

Set a request timeout on the client and on the search itself, and cap `k` and `num_candidates` to the values your SLA allows. Add a `terminate_after` or a shorter `timeout` in the body if the query is occasionally slow. Watch the p95 latency, because a few expensive queries often come from very wide filters.

## 91: What does the knn query do on OpenSearch shards that have no vector field?

Shards with no `knn_vector` field return no hits for the kNN clause, and the coordinator merges the other shards' results. This is expected in a mixed index, but it can confuse results when the field is missing from many documents. Check the mapping on every index that the alias points to.

## 92: Why does a vector search sometimes return fewer than k results?

A filter can remove candidates after the graph search, or the query can run out of candidates when `num_candidates` is too low for a narrow filter. In Elasticsearch, raising `num_candidates` or using a pre-filter inside the `knn` option usually fixes it. Check the total hit count to see whether the problem is the filter or the index.

## 93: How do you test the relevance of a vector search?

Build a small set of queries with known good results, often 50 to 200 queries judged by people. Run the search, then compute a metric such as recall at 10 or NDCG. Repeat the test whenever you change the model, the mapping, the weights or the quantization, so changes are measured rather than guessed.

## 94: What is the role of the _source field in vector search results?

`_source` holds the original document, and it is what you return to the user. Vector fields can be large, so exclude them with `_source` filtering or use `stored_fields` for the small fields you need. Keep the vectors in the index, but do not send them to the browser.

## 95: How do you update one document's vector without reindexing everything?

Call the update API with the new embedding in `doc`. Elasticsearch replaces the stored document and rebuilds its entries in the graph through the normal segment process. Many updates create segment merge work, so for large batches, prefer bulk updates.

```js
await client.update({
  index: "products",
  id: "42",
  doc: { title: "Waterproof hiking boots", embedding: newEmbedding },
});
```

## 96: What happens to vector search when you delete many documents?

Deleted documents stay in the graph until segments merge, so searches still touch them for a while. A large delete can slow queries and use more memory. Force merges can clean them up, but they are expensive, so run them in a quiet period.

## 97: How do you choose the number of shards for a vector index?

Size each shard to a manageable amount of data, often 10 to 50 GB, and keep the shard count close to the number of data nodes so the work spreads out. Each shard holds its own HNSW graph, so too many small shards waste memory and slow merges. Plan the count before you load data, because changing it means reindexing.

## 98: What is the cost of having more dimensions in a vector?

Each extra dimension adds 4 bytes per float vector, and it adds work to every distance calculation. A 1,536-dimension vector costs four times the memory of a 384-dimension one, before the graph. Pick the smallest model size that gives acceptable quality, and consider quantization for the large sizes.

## 99: How do you use a multi-field query together with a kNN query?

In Elasticsearch, use a `rrf` or `linear` retriever with a `standard` child that holds a `multi_match` query across fields. The text query can search the title, body and tags together. Give the vector child its own `knn` block, and tune the weights so no single field dominates.

## 100: What is a common mistake when moving a keyword search to hybrid search?

Teams often add a vector query beside the old query and assume the results get better. Without normalization or a rank-based merge, the scores may not combine in a useful way, and the old results can disappear. Test the hybrid setup on the same judged queries as the keyword search, and compare the numbers before you ship.

---

# Advanced Questions (101-150)

## 101: How does HNSW search work at the graph level?

The graph has several layers. Each vector appears in the bottom layer, and a random subset appears in higher layers with fewer, longer links. A search enters at the top layer, greedily moves to the neighbor closest to the query, and repeats until no neighbor is closer. It then drops a layer and continues from the same node. A candidate list of size `ef` keeps the best nodes seen so far, and that list size controls the recall and speed trade-off.

## 102: Why does HNSW memory grow faster than the raw vector size?

Each node stores its vector and up to `m` links on the bottom layer, plus up to `m` links on each upper layer it belongs to. Links are stored as integer IDs, so the graph adds a fixed cost per vector on top of the vector bytes. For small vectors, the graph can cost as much as the vector data. This is why quantization helps more than people expect: it shrinks the vector part, but the graph stays the same size.

## 103: How do you estimate memory for a dense_vector HNSW index?

Start with the raw size: vectors times dimensions times 4 bytes for float. Add the graph: roughly vectors times `m` times 2 links times 4 bytes, plus the overhead for upper layers and the text index. Multiply by about 1.2 to 1.5 for headroom during merges. For example, 10 million 768-dimension float vectors with `m` 16 need about 30 GB of raw vectors, plus roughly 1.3 GB for the bottom layer links. Measure a sample index before you size a cluster, because the numbers vary with the data and the Lucene or Faiss version.

```js
function estimateHnswBytes({ vectors, dims, m, bytesPerValue = 4 }) {
  const raw = vectors * dims * bytesPerValue;
  const graph = vectors * m * 2 * 4; // bottom layer links, 4-byte IDs
  return Math.round((raw + graph) * 1.3); // headroom for merges
}

console.log(estimateHnswBytes({ vectors: 1e7, dims: 768, m: 16 }));
```

## 104: How do off-heap and on-heap memory matter for vector search?

Lucene keeps the HNSW graph and the vector data in off-heap memory that the operating system maps from disk, not in the JVM heap. That is why the file system cache matters so much for kNN latency. If the vectors do not fit in the memory the node can give to the OS cache, each query reads from disk and latency jumps. Size the node RAM with that in mind, and keep the JVM heap at a normal size.

## 105: What is the segment merge cost for vector indexes?

Each refresh creates a new segment with its own HNSW graph, and merges rebuild graphs for the merged segment. Large merges use a lot of CPU and I/O, and they can slow indexing. Bulk loads with a large refresh interval create fewer, bigger segments. After a big load, a force merge to a few segments speeds up search, but it is expensive, so schedule it.

## 106: How does int8 quantization change the recall profile?

Int8 keeps the rough distances between vectors, so recall stays high at moderate `num_candidates`. The errors are small, but they add up in dense clusters of similar vectors. Teams that run it with `oversample` rescoring usually get recall close to float. The best check is to run the same judged queries on both types and compare recall at 10 and 100.

## 107: How does BBQ work with rescoring?

BBQ stores a one-bit code per dimension, and it also stores a few correction values per vector so the distance estimate is closer to the real value. The search uses the cheap bit codes to collect candidates, then rescores the top candidates with the full float vectors. The `oversample` factor sets how many candidates the first pass keeps. Raw floats stay on disk for this step, so the index keeps accuracy without keeping all floats in memory.

## 108: What is DiskBBQ or bbq_disk, and when would you use it?

`bbq_disk` is a disk-based index for compressed vectors. It uses a clustered structure instead of an HNSW graph, so the graph does not need to fit in memory. It suits very large indexes where memory is the limit and some extra latency is acceptable. The `bits` parameter sets the quantization level in the index options, and the available values depend on the release.

## 109: How does the Lucene engine handle filters differently from the Faiss engine in OpenSearch?

Both engines apply the filter during the kNN search, but they handle narrow filters differently, and the exact behavior changes between versions. A very selective filter can leave the graph walk with few matching nodes, which hurts recall or latency. Test your narrowest filter and your widest filter on each engine before you choose one, and read the k-NN filtering notes for your OpenSearch version.

## 110: How do you find out which filter strategy a query used?

Use the profile API on the search request. It shows the time spent in the kNN query and the query type that ran. For a narrow filter, a long time in the kNN part often means the engine is walking many nodes to find matches. Compare the profile of a broad filter with that of a narrow one to see the difference.

```json
POST /products/_search
{
  "profile": true,
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, -0.03, 0.88],
    "k": 10,
    "num_candidates": 100,
    "filter": { "term": { "category": "shoes" } }
  }
}
```

## 111: How does the RRF formula work in detail?

For each document, RRF adds 1 divided by `rank_constant` plus its rank in each child list. A document missing from a list adds nothing for that list. The constant damps the top ranks, so a document at rank 1 in one list does not dominate a document at rank 2 in two lists. This makes RRF stable across different score scales, but it cannot tell that one list has a much stronger match than the other.

## 112: Why does a single strong keyword match sometimes lose in an RRF merge?

RRF only sees ranks, so a document at rank 1 in the keyword list gets the same boost as a document at rank 1 in the vector list, even if the keyword score was far higher. If the vector list ranks several weaker documents above it, the strong keyword hit can fall behind. Weights on the child retrievers or a `linear` retriever with normalized scores can fix this, and you should test both on judged queries.

## 113: How does the linear retriever normalize scores?

The `linear` retriever applies a normalizer to each child's scores before the weighted sum. Common normalizers include min-max scaling, which maps each list to the range 0 to 1, and an L2 norm option. The normalizer keeps the scores comparable, and the weights then set how much each child matters. Read the linear retriever reference for the exact normalizer names in your version.

## 114: How does normalization in OpenSearch hybrid search work step by step?

The hybrid query runs each sub-query on each shard and collects its top results. The normalization processor runs on the coordinating node after all shards return. It normalizes each sub-query's scores across the combined list, then the combination technique merges the normalized scores for each document using the weights. Because the normalization sees the full result list, shard-level differences do not skew the scales.

## 115: What are the risks of min_max normalization in a hybrid query?

Min-max uses the lowest and highest score in the list, so one unusually high score makes all the others look small. If the keyword query returns a single strong hit and many weak ones, the weak ones are pushed toward zero. The `z_score` technique and the `lower_bounds` and `upper_bounds` options help in some cases, but they change the scale in other ways.

## 116: How does the z_score normalization technique differ from min_max?

`z_score` rescales the scores so they have a mean of 0 and a standard deviation of 1 across the list. It is less sensitive to a single high outlier than min_max. In OpenSearch, it supports only the `arithmetic_mean` combination technique, so you cannot pair it with the other combination modes.

## 117: How do you design a multi-tenant vector index?

You can use one index with a `tenant_id` filter on every query, or one index per tenant. A shared index is cheaper and easier to run, but every query needs a filter, and a missing filter leaks data. Separate indexes isolate data and make deletes easy, but they add shards and memory overhead for each tenant. Pick the layout by counting the tenants and the data per tenant.

## 118: How do you keep a tenant filter from being forgotten?

Add the filter in one place in your code, such as a function that builds every search body, and never let the app send a raw query. In Elasticsearch, you can use document-level security with API keys so a user sees only their own documents, even if the query omits the filter. Test the isolation with a query that should return nothing for another tenant.

## 119: How does document-level security interact with kNN queries?

Document-level security adds a hidden filter to every search made with a user's API key. The kNN search still runs, but the security filter removes the documents the user cannot see. A narrow security filter can make the kNN search return fewer hits, so size `num_candidates` with the security filter in mind.

## 120: How do you scale a vector index to many nodes?

Spread the shards across data nodes, and keep replicas on separate nodes so a node failure does not stop searches. Each shard runs its kNN query in parallel, so more nodes give more throughput. Watch the memory per node, because each node must hold its shards' graphs, and add nodes before the file system cache runs out.

## 121: What is the effect of replicas on kNN query throughput?

Each replica is a full copy of the shard, including its graph. A search can run on any copy, so more replicas raise query throughput and availability. Replicas double the vector memory for each added copy, so the cost grows quickly with large vectors.

## 122: How do you handle a hot spot in vector search?

A hot spot happens when one shard holds many more hits or much heavier filters than the others. Re-check the routing and the shard sizes first. If the problem is one tenant or one category, move that data to its own index or add more shards for it. Cache frequent query vectors in the app when the same queries repeat.

## 123: What is the cost of a kNN query compared with a keyword query?

A keyword query reads posting lists, which are often cheap. A kNN query walks a graph with many distance calculations, and each calculation reads a full vector. The cost grows with `num_candidates`, dimensions and the number of shards. For this reason, vector queries need careful latency tests, and cache hits matter more than in keyword search.

## 124: How do you handle very large vector sets, such as one billion vectors?

Use quantization, such as int8 or BBQ, to cut the memory per vector. Consider disk-based options such as `bbq_disk`, and spread the data over many nodes and shards. Reduce dimensions where the model allows it. At this size, plan a benchmark on a sample first, because the recall and latency numbers change a lot with the scale.

## 125: What is matryoshka embedding truncation?

Some models, such as those trained with Matryoshka Representation Learning, put the most important information at the start of the vector. You can keep only the first 256 or 512 values, and the search still works with a small loss in quality. This cuts memory and speeds up distance checks. Test the quality on your own data before you truncate, because not every model supports it.

## 126: How do you version embeddings across model changes?

Store the model name and version on each document, along with the vector. Build a new index for each model version, and use an alias to switch traffic after you finish the reindex and the tests. During the switch, a small dual-read period can compare results between the old and new index.

## 127: How do you benchmark a vector index before a launch?

Use a realistic sample of documents and a set of real queries. Measure index time, query latency at p50 and p95, memory use and recall against an exact search. Run the benchmark at the expected query rate, because latency rises sharply when the cluster is busy.

## 128: What do HNSW build parameters cost at index time?

A larger `ef_construction` and a larger `m` both make the graph build slower and use more CPU during indexing. The build cost grows with the data size, so a large initial load can take hours. Plan the bulk load window, and consider building the index with a lower `ef_construction` and then tuning the query side.

## 129: How do you choose between Elasticsearch and a dedicated vector database for a large vector workload?

If the app already uses Elasticsearch or OpenSearch for text search, keeping vectors in the same index keeps the stack simple and supports hybrid search out of the box. A dedicated vector database may be better when the workload is only vectors, needs very high query rates, or needs specific index types. Compare the recall, latency, memory cost and operations work with a benchmark, not with the feature list.

## 130: What is the effect of the refresh interval on bulk vector loads?

A short refresh interval makes new documents searchable sooner, but it creates many small segments, and each one builds its own graph. For a bulk load, set `refresh_interval` to `-1` during the load, then set it back and refresh once at the end. This reduces segment churn and speeds up indexing.

```js
await client.indices.putSettings({
  index: "products",
  settings: { refresh_interval: "-1" },
});
// bulk load here
await client.indices.putSettings({
  index: "products",
  settings: { refresh_interval: "1s" },
});
await client.indices.refresh({ index: "products" });
```

## 131: How does the bulk helper handle failures in Node.js?

The `client.helpers.bulk` call retries some failed items and reports counts for successes, retries and failures. You can use `onDrop` to receive the documents that failed after retries, then store them for later. Never ignore the failure count, because a partial load can make search results look wrong with no error.

## 132: How do you keep the query vector and the stored vectors consistent in a pipeline?

Use the same model version, the same normalization, and the same preprocessing for both. A common mistake is to lowercase or strip text only on one side. Put the preprocessing in a shared function that both the indexing and the query code call, and test the output with a known sentence.

## 133: What is a cross-encoder reranker, and how does it fit with vector search?

A cross-encoder reads the query and the candidate text together, and it gives a more precise score than a vector distance. It is slow, so you run it only on the top 20 to 100 hits from the first search. In Elasticsearch, the `text_similarity_reranker` retriever wraps this step, and it runs after the first retriever returns its candidates.

```json
POST /products/_search
{
  "retriever": {
    "text_similarity_reranker": {
      "retriever": {
        "standard": {
          "query": { "match": { "title": "waterproof hiking boots" } }
        }
      },
      "field": "title",
      "inference_id": "my-rerank-endpoint",
      "inference_text": "waterproof hiking boots",
      "rank_window_size": 50
    }
  }
}
```

## 134: How do you measure the quality cost of approximate search?

Compare the approximate results with an exact search on the same query set, and measure the overlap at each `k`. Plot recall against latency as you change `num_candidates`, then pick the point that meets your quality target at the lowest latency. Recheck the curve after data growth, because recall often drops as the index grows.

## 135: Why can a vector search return duplicates of the same content?

Chunked documents often share text across overlapping windows, so several chunks of one article can match the same query. Group the hits by the parent document ID, using a `collapse` on the parent field or grouping in the app. Keep the overlap small in the chunker, or you will see the same passage more than once.

## 136: How do you collapse results by a parent document ID?

Use the `collapse` option with the field that holds the parent ID. It keeps the top hit for each parent, which gives one result per article. Make sure the field is a keyword field with doc values, because collapse needs them.

```json
POST /chunks/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, -0.03, 0.88],
    "k": 30,
    "num_candidates": 200
  },
  "collapse": { "field": "article_id" },
  "size": 10
}
```

## 137: How does the knn option interact with aggregations?

Aggregations run over the documents that match the kNN hits, not over the whole index. This is useful for faceted results, such as counts by category among the nearest neighbors. Remember that the aggregation sees only the top `k` candidates, so the counts are not a full census of the index.

## 138: What security settings protect a vector search endpoint?

Use TLS for transport, API keys or roles with the least privilege for the index, and document-level security if users see different rows. Do not expose the search endpoint to the browser, since a user can then send any query vector. Route the search through your own API that limits `k`, the filter fields and the request rate.

## 139: What are the risks of letting users send arbitrary query vectors?

A user can send a vector that is very expensive, such as one with a large `k` and a wide filter, and slow the cluster for everyone. A user can also probe the index with crafted vectors to learn about the data. Limit `k`, enforce a rate limit per user, and build the vector from the text on the server.

## 140: How do you protect the embedding model call in the query path?

Call the model from your own service with a timeout and a cache for frequent queries. Do not let the client choose the model or the endpoint. If the model is an external API, limit the rate and count the cost per request, because a surge of searches can drive the bill up.

## 141: How do you handle a failing inference endpoint for semantic_text?

Indexing and semantic queries depend on the endpoint, so an outage stops those operations. Keep the keyword path working, for example with a `standard` retriever in a hybrid query, and fall back to it when the semantic call fails. Monitor the endpoint's error rate and latency, and alert before the users notice.

## 142: What changes when you move from a single-node test cluster to production?

A test cluster hides memory pressure because the data is small and the cache holds everything. In production, the vectors and graphs grow, and the file system cache runs out. Replicas, merges and backups all use more I/O. Run a load test with production-size data, not a sample, before you go live.

## 143: How do you back up and restore a large vector index?

Use snapshots to a repository such as S3 or Azure Blob. A snapshot stores the segments, including the graphs, so restore is faster than rebuilding from source data. Test the restore time, because a large index can take hours to restore, and keep a plan to rebuild from the source if the snapshot is damaged.

## 144: How do you monitor a vector search system in production?

Track query latency at p50, p95 and p99, the rate of queries with fewer than `k` results, and the heap and off-heap memory on each node. Watch merge time and refresh time during bulk loads. Add a periodic recall check on a fixed set of judged queries, since latency can look fine while quality drops.

## 145: How does a version upgrade affect vector indexes?

An upgrade can change the default index type, the graph code, or the supported options. Read the release notes and the breaking changes list for vector fields before you upgrade. Test the upgrade on a snapshot of production data, and check the recall and latency on the same query set before and after.

## 146: How do you handle a reindex of a 500 million document vector index with no downtime?

Create the new index with the new mapping and the same alias target. Run `_reindex` in batches or as a background task, and send new writes to both indexes during the copy. When the copy catches up, switch the alias, then wait for the writes to settle and remove the old index. Test the rollback path before you start, so you can point the alias back if the new index fails.

## 147: How do you decide between a semantic_text field and a manual dense_vector pipeline?

`semantic_text` is faster to set up and handles chunking and endpoint calls for you. A manual pipeline gives you full control over chunking, the model, the vector type and the scores, which matters for tuning and for unusual models. Choose `semantic_text` for standard use cases, and build the manual pipeline when you need control over quantization, the exact chunking, or a model that the endpoint does not support.

## 148: What are the trade-offs of putting vectors in a separate index from the text?

A separate index lets you size, tune and scale the vector part on its own, and you can use a different shard count. The cost is a join in the app, two queries, and no single hybrid retriever across both indexes. Keep the same IDs in both, and plan how to keep them in sync when documents change.

## 149: How do you reason about the score threshold for a semantic search?

Vector scores are not calibrated across models or across the scale of a query, so a fixed threshold can work for one model and fail for another. Set the threshold from a labeled sample of queries, where you know which results are relevant. Recheck it whenever the model, the normalization or the mapping changes.

## 150: How would you design a production hybrid search for a large catalog?

Start with a keyword `multi_match` over the title, brand and description, and a kNN search over a dense or quantized embedding. Use a filter for the category, stock and region, and merge the two lists with `rrf` or a weighted pipeline. Add a reranker over the top 50 hits if latency allows. Measure recall and click data, track p95 latency, and plan a reindex path for model changes before you launch.
