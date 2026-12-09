# Embeddings and Vector Math (Cosine Similarity) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers cover what embeddings are, the vector math behind similarity search (dot product, norm, cosine similarity), and the practical work of storing and comparing vectors. The model examples use OpenAI `text-embedding-3-small` and `text-embedding-3-large` and Google `gemini-embedding-001`, and the code is written in JavaScript and Node.js (Node 18 or later, for the global `fetch`).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an embedding?](#1-what-is-an-embedding)
- [2: What is a vector in the context of embeddings?](#2-what-is-a-vector-in-the-context-of-embeddings)
- [3: What does the dimension count of an embedding mean?](#3-what-does-the-dimension-count-of-an-embedding-mean)
- [4: What is the difference between a dense and a sparse vector?](#4-what-is-the-difference-between-a-dense-and-a-sparse-vector)
- [5: What is the dot product of two vectors?](#5-what-is-the-dot-product-of-two-vectors)
- [6: What is the norm (length) of a vector?](#6-what-is-the-norm-length-of-a-vector)
- [7: What is cosine similarity?](#7-what-is-cosine-similarity)
- [8: Why is cosine similarity used for embeddings instead of the raw dot product?](#8-why-is-cosine-similarity-used-for-embeddings-instead-of-the-raw-dot-product)
- [9: What is cosine distance and how does it relate to cosine similarity?](#9-what-is-cosine-distance-and-how-does-it-relate-to-cosine-similarity)
- [10: What is Euclidean distance?](#10-what-is-euclidean-distance)
- [11: What does a cosine similarity of 0.92 tell you?](#11-what-does-a-cosine-similarity-of-092-tell-you)
- [12: What is a unit vector?](#12-what-is-a-unit-vector)
- [13: How do you normalize a vector in JavaScript?](#13-how-do-you-normalize-a-vector-in-javascript)
- [14: Why does the dot product equal cosine similarity for unit vectors?](#14-why-does-the-dot-product-equal-cosine-similarity-for-unit-vectors)
- [15: What is a zero vector and why is it a problem for cosine similarity?](#15-what-is-a-zero-vector-and-why-is-it-a-problem-for-cosine-similarity)
- [16: What is the range of values for cosine similarity?](#16-what-is-the-range-of-values-for-cosine-similarity)
- [17: What is semantic search?](#17-what-is-semantic-search)
- [18: What is the difference between an embedding model and a generative language model?](#18-what-is-the-difference-between-an-embedding-model-and-a-generative-language-model)
- [19: What are OpenAI text-embedding-3-small and text-embedding-3-large?](#19-what-are-openai-text-embedding-3-small-and-text-embedding-3-large)
- [20: How do you call an embeddings API from Node.js?](#20-how-do-you-call-an-embeddings-api-from-nodejs)
- [21: Can an embeddings API take more than one input at a time?](#21-can-an-embeddings-api-take-more-than-one-input-at-a-time)
- [22: What is a token in the context of embedding input?](#22-what-is-a-token-in-the-context-of-embedding-input)
- [23: Why must you use the same embedding model for documents and queries?](#23-why-must-you-use-the-same-embedding-model-for-documents-and-queries)
- [24: How much memory does one float32 embedding with 1536 dimensions take?](#24-how-much-memory-does-one-float32-embedding-with-1536-dimensions-take)
- [25: What is nearest neighbor search?](#25-what-is-nearest-neighbor-search)
- [26: What is the difference between an embedding and a feature vector?](#26-what-is-the-difference-between-an-embedding-and-a-feature-vector)
- [27: What is a bag-of-words vector?](#27-what-is-a-bag-of-words-vector)
- [28: What is TF-IDF?](#28-what-is-tf-idf)
- [29: What does it mean that an embedding captures meaning?](#29-what-does-it-mean-that-an-embedding-captures-meaning)
- [30: What is a word embedding?](#30-what-is-a-word-embedding)
- [31: What is a contextual embedding?](#31-what-is-a-contextual-embedding)
- [32: What is a sentence embedding?](#32-what-is-a-sentence-embedding)
- [33: What is mean pooling?](#33-what-is-mean-pooling)
- [34: What is a vector database?](#34-what-is-a-vector-database)
- [35: What does pgvector use for cosine distance?](#35-what-does-pgvector-use-for-cosine-distance)
- [36: What is an embedding's "size on disk" affected by?](#36-what-is-an-embeddings-size-on-disk-affected-by)
- [37: What is the difference between float32 and float16 for embeddings?](#37-what-is-the-difference-between-float32-and-float16-for-embeddings)
- [38: What is an int8 embedding?](#38-what-is-an-int8-embedding)
- [39: What is binary quantization of an embedding?](#39-what-is-binary-quantization-of-an-embedding)
- [40: What is Hamming distance?](#40-what-is-hamming-distance)
- [41: What is the chunking step in embedding a long document?](#41-what-is-the-chunking-step-in-embedding-a-long-document)
- [42: Why would you add overlap between chunks?](#42-why-would-you-add-overlap-between-chunks)
- [43: What is a query embedding and a document embedding?](#43-what-is-a-query-embedding-and-a-document-embedding)
- [44: What is the task type option in some embedding APIs?](#44-what-is-the-task-type-option-in-some-embedding-apis)
- [45: Is cosine similarity symmetric?](#45-is-cosine-similarity-symmetric)
- [46: What is the cosine similarity of a vector with itself?](#46-what-is-the-cosine-similarity-of-a-vector-with-itself)
- [47: What does it mean if two vectors have a cosine similarity of 0?](#47-what-does-it-mean-if-two-vectors-have-a-cosine-similarity-of-0)
- [48: Can embeddings be used for classification?](#48-can-embeddings-be-used-for-classification)
- [49: What is a similarity threshold?](#49-what-is-a-similarity-threshold)
- [50: Why should you cache embeddings?](#50-why-should-you-cache-embeddings)

### Moderate Questions (51-100)

- [51: How do you request a shorter embedding from text-embedding-3-small?](#51-how-do-you-request-a-shorter-embedding-from-text-embedding-3-small)
- [52: Should you normalize a vector returned with the dimensions parameter?](#52-should-you-normalize-a-vector-returned-with-the-dimensions-parameter)
- [53: What is Matryoshka Representation Learning?](#53-what-is-matryoshka-representation-learning)
- [54: How do you truncate a Matryoshka embedding in JavaScript?](#54-how-do-you-truncate-a-matryoshka-embedding-in-javascript)
- [55: How does the output_dimensionality option work with Gemini embeddings?](#55-how-does-the-output_dimensionality-option-work-with-gemini-embeddings)
- [56: Why can't you compare a 768-dimension vector with a 1536-dimension vector?](#56-why-cant-you-compare-a-768-dimension-vector-with-a-1536-dimension-vector)
- [57: How do you implement the dot product so that it is fast on large arrays?](#57-how-do-you-implement-the-dot-product-so-that-it-is-fast-on-large-arrays)
- [58: What is the cost of brute-force search for N vectors of dimension D?](#58-what-is-the-cost-of-brute-force-search-for-n-vectors-of-dimension-d)
- [59: How do you find the top k results with brute force in JavaScript?](#59-how-do-you-find-the-top-k-results-with-brute-force-in-javascript)
- [60: Why precompute the norms of stored vectors?](#60-why-precompute-the-norms-of-stored-vectors)
- [61: What should you do when a provider limits the input length per request?](#61-what-should-you-do-when-a-provider-limits-the-input-length-per-request)
- [62: How do you handle rate limits when you call an embeddings API?](#62-how-do-you-handle-rate-limits-when-you-call-an-embeddings-api)
- [63: How do you choose a chunk size for embeddings?](#63-how-do-you-choose-a-chunk-size-for-embeddings)
- [64: What is recall@k in embedding evaluation?](#64-what-is-recallk-in-embedding-evaluation)
- [65: What is MRR (mean reciprocal rank)?](#65-what-is-mrr-mean-reciprocal-rank)
- [66: What is nDCG?](#66-what-is-ndcg)
- [67: How do you build an evaluation set for embedding search?](#67-how-do-you-build-an-evaluation-set-for-embedding-search)
- [68: What is the MTEB benchmark?](#68-what-is-the-mteb-benchmark)
- [69: How do you choose between text-embedding-3-small and text-embedding-3-large?](#69-how-do-you-choose-between-text-embedding-3-small-and-text-embedding-3-large)
- [70: Why can a model upgrade break search results?](#70-why-can-a-model-upgrade-break-search-results)
- [71: What is binary quantization with rescoring?](#71-what-is-binary-quantization-with-rescoring)
- [72: How do you write a binary quantization function for embeddings?](#72-how-do-you-write-a-binary-quantization-function-for-embeddings)
- [73: How do you compute Hamming distance between two packed bit vectors?](#73-how-do-you-compute-hamming-distance-between-two-packed-bit-vectors)
- [74: How do you implement scalar int8 quantization?](#74-how-do-you-implement-scalar-int8-quantization)
- [75: What is the storage saving of int8 compared with float32?](#75-what-is-the-storage-saving-of-int8-compared-with-float32)
- [76: Why do you need a dot product when the vectors are quantized?](#76-why-do-you-need-a-dot-product-when-the-vectors-are-quantized)
- [77: What is the effect of float rounding on cosine similarity?](#77-what-is-the-effect-of-float-rounding-on-cosine-similarity)
- [78: How do you detect near-duplicate texts with embeddings?](#78-how-do-you-detect-near-duplicate-texts-with-embeddings)
- [79: How do you cluster embeddings?](#79-how-do-you-cluster-embeddings)
- [80: Why do you normalize vectors before k-means when you want cosine-based clusters?](#80-why-do-you-normalize-vectors-before-k-means-when-you-want-cosine-based-clusters)
- [81: How do you store metadata with vectors and filter by it?](#81-how-do-you-store-metadata-with-vectors-and-filter-by-it)
- [82: What is hybrid search?](#82-what-is-hybrid-search)
- [83: How does reciprocal rank fusion work?](#83-how-does-reciprocal-rank-fusion-work)
- [84: What is a reranker and how does it differ from an embedding model?](#84-what-is-a-reranker-and-how-does-it-differ-from-an-embedding-model)
- [85: Why are cosine scores not comparable across different embedding models?](#85-why-are-cosine-scores-not-comparable-across-different-embedding-models)
- [86: What is anisotropy in embedding spaces?](#86-what-is-anisotropy-in-embedding-spaces)
- [87: How do you center embeddings by subtracting the mean?](#87-how-do-you-center-embeddings-by-subtracting-the-mean)
- [88: What is the effect of text length on embedding similarity?](#88-what-is-the-effect-of-text-length-on-embedding-similarity)
- [89: How do you handle multiple languages in embedding search?](#89-how-do-you-handle-multiple-languages-in-embedding-search)
- [90: How do you handle an empty or whitespace-only input string?](#90-how-do-you-handle-an-empty-or-whitespace-only-input-string)
- [91: What is the effect of very large batch sizes on latency?](#91-what-is-the-effect-of-very-large-batch-sizes-on-latency)
- [92: How do you write a function that checks that two vectors match in dimension and finite values?](#92-how-do-you-write-a-function-that-checks-that-two-vectors-match-in-dimension-and-finite-values)
- [93: What is a common mistake when comparing a query against a stored normalized index?](#93-what-is-a-common-mistake-when-comparing-a-query-against-a-stored-normalized-index)
- [94: How do you set a threshold for "no answer" in semantic search?](#94-how-do-you-set-a-threshold-for-no-answer-in-semantic-search)
- [95: What is the trade-off between precision and recall in embedding search?](#95-what-is-the-trade-off-between-precision-and-recall-in-embedding-search)
- [96: How do you use embeddings for a recommendation feature?](#96-how-do-you-use-embeddings-for-a-recommendation-feature)
- [97: What is the difference between a bi-encoder and a cross-encoder?](#97-what-is-the-difference-between-a-bi-encoder-and-a-cross-encoder)
- [98: How do you store embeddings in PostgreSQL with pgvector?](#98-how-do-you-store-embeddings-in-postgresql-with-pgvector)
- [99: What does the pgvector HNSW index on a cosine column look like?](#99-what-does-the-pgvector-hnsw-index-on-a-cosine-column-look-like)
- [100: When should you use brute force instead of an approximate index?](#100-when-should-you-use-brute-force-instead-of-an-approximate-index)

### Advanced Questions (101-150)

- [101: What is HNSW and what problem does it solve?](#101-what-is-hnsw-and-what-problem-does-it-solve)
- [102: How is the layer of a new node chosen in HNSW?](#102-how-is-the-layer-of-a-new-node-chosen-in-hnsw)
- [103: What does the M parameter control in HNSW?](#103-what-does-the-m-parameter-control-in-hnsw)
- [104: What does efConstruction control?](#104-what-does-efconstruction-control)
- [105: What does efSearch control, and what must it be compared with?](#105-what-does-efsearch-control-and-what-must-it-be-compared-with)
- [106: Why does an HNSW search start at the top layer?](#106-why-does-an-hnsw-search-start-at-the-top-layer)
- [107: What is the neighbor selection heuristic in HNSW?](#107-what-is-the-neighbor-selection-heuristic-in-hnsw)
- [108: How are deletes handled in an HNSW index?](#108-how-are-deletes-handled-in-an-hnsw-index)
- [109: Why does recall often drop when a filter removes most of the rows?](#109-why-does-recall-often-drop-when-a-filter-removes-most-of-the-rows)
- [110: What are the trade-offs between pre-filtering and post-filtering?](#110-what-are-the-trade-offs-between-pre-filtering-and-post-filtering)
- [111: What is an IVF index for vectors?](#111-what-is-an-ivf-index-for-vectors)
- [112: What is product quantization?](#112-what-is-product-quantization)
- [113: How much memory does product quantization save?](#113-how-much-memory-does-product-quantization-save)
- [114: What is the Johnson-Lindenstrauss lemma and why does it matter for embeddings?](#114-what-is-the-johnson-lindenstrauss-lemma-and-why-does-it-matter-for-embeddings)
- [115: Is cosine distance a true distance metric?](#115-is-cosine-distance-a-true-distance-metric)
- [116: Why should you clamp the cosine value before calling Math.acos?](#116-why-should-you-clamp-the-cosine-value-before-calling-mathacos)
- [117: What is the hubness problem in high-dimensional spaces?](#117-what-is-the-hubness-problem-in-high-dimensional-spaces)
- [118: What is distance concentration in high dimensions?](#118-what-is-distance-concentration-in-high-dimensions)
- [119: Why can summing many float32 values lose accuracy, and how do you reduce it?](#119-why-can-summing-many-float32-values-lose-accuracy-and-how-do-you-reduce-it)
- [120: How do you store many vectors efficiently in Node.js?](#120-how-do-you-store-many-vectors-efficiently-in-nodejs)
- [121: What is late interaction scoring as used by ColBERT?](#121-what-is-late-interaction-scoring-as-used-by-colbert)
- [122: Can embeddings leak the text they were made from?](#122-can-embeddings-leak-the-text-they-were-made-from)
- [123: What is the risk of prompt injection through indexed documents?](#123-what-is-the-risk-of-prompt-injection-through-indexed-documents)
- [124: What should you store with each vector to manage model changes safely?](#124-what-should-you-store-with-each-vector-to-manage-model-changes-safely)
- [125: How do you move to a new embedding model with no downtime?](#125-how-do-you-move-to-a-new-embedding-model-with-no-downtime)
- [126: How do you design an index for a multi-tenant product?](#126-how-do-you-design-an-index-for-a-multi-tenant-product)
- [127: How do you pick M and efSearch for a recall target?](#127-how-do-you-pick-m-and-efsearch-for-a-recall-target)
- [128: How do you measure the recall of an approximate index?](#128-how-do-you-measure-the-recall-of-an-approximate-index)
- [129: Should you build an index by inserting vectors one at a time or in bulk?](#129-should-you-build-an-index-by-inserting-vectors-one-at-a-time-or-in-bulk)
- [130: Why is brute-force search on a large set a problem in a Node.js server?](#130-why-is-brute-force-search-on-a-large-set-a-problem-in-a-nodejs-server)
- [131: How do you find the best place to run embedding inference?](#131-how-do-you-find-the-best-place-to-run-embedding-inference)
- [132: How do you estimate the cost of embedding a corpus?](#132-how-do-you-estimate-the-cost-of-embedding-a-corpus)
- [133: How do you score a document when it has many chunks?](#133-how-do-you-score-a-document-when-it-has-many-chunks)
- [134: How do you combine scores from keyword search and vector search?](#134-how-do-you-combine-scores-from-keyword-search-and-vector-search)
- [135: What is HyDE and what does it cost?](#135-what-is-hyde-and-what-does-it-cost)
- [136: How do you detect embedding quality regressions in production?](#136-how-do-you-detect-embedding-quality-regressions-in-production)
- [137: How do you reduce the dimension of an embedding with PCA?](#137-how-do-you-reduce-the-dimension-of-an-embedding-with-pca)
- [138: What is whitening of embeddings?](#138-what-is-whitening-of-embeddings)
- [139: What goes wrong when the index metric does not match the model's intended metric?](#139-what-goes-wrong-when-the-index-metric-does-not-match-the-models-intended-metric)
- [140: How do you handle a dot product metric in Elasticsearch dense vectors?](#140-how-do-you-handle-a-dot-product-metric-in-elasticsearch-dense-vectors)
- [141: What is the difference between a sparse learned model and a dense embedding?](#141-what-is-the-difference-between-a-sparse-learned-model-and-a-dense-embedding)
- [142: How do you test an embedding search against typos and paraphrases?](#142-how-do-you-test-an-embedding-search-against-typos-and-paraphrases)
- [143: How do you choose a Matryoshka dimension for a product?](#143-how-do-you-choose-a-matryoshka-dimension-for-a-product)
- [144: How would you deduplicate 50 million product titles?](#144-how-would-you-deduplicate-50-million-product-titles)
- [145: How do you combine similarity with freshness in a feed?](#145-how-do-you-combine-similarity-with-freshness-in-a-feed)
- [146: How would you search source code with embeddings?](#146-how-would-you-search-source-code-with-embeddings)
- [147: What happens to search when the index is empty or has a few vectors?](#147-what-happens-to-search-when-the-index-is-empty-or-has-a-few-vectors)
- [148: What should you log for an embedding search system, and what should you leave out?](#148-what-should-you-log-for-an-embedding-search-system-and-what-should-you-leave-out)
- [149: What are common failure modes that embeddings cannot handle well?](#149-what-are-common-failure-modes-that-embeddings-cannot-handle-well)
- [150: How do you decide whether a feature should use embeddings at all?](#150-how-do-you-decide-whether-a-feature-should-use-embeddings-at-all)

---

# Easy Questions (1-50)

## 1: What is an embedding?

An embedding is a list of numbers, called a vector, that represents the meaning of a piece of data such as a word, sentence, image or product. An embedding model turns the input into the vector. Inputs with similar meaning get vectors that point in similar directions, so the vectors can be compared with math.

## 2: What is a vector in the context of embeddings?

A vector is an ordered list of numbers. Each number is one dimension of the vector. An embedding with 1536 numbers is a 1536-dimensional vector. The model decides what each dimension means, and those meanings are not labeled for us.

## 3: What does the dimension count of an embedding mean?

It is the length of the vector. Common sizes are 384, 768, 1024, 1536 and 3072. A higher count can hold more detail, but it also takes more memory and makes comparisons slower.

## 4: What is the difference between a dense and a sparse vector?

A dense vector has a value for almost every dimension, and most embedding models produce dense vectors. A sparse vector has mostly zeros, and only a few dimensions are non-zero. Keyword models such as BM25 and learned sparse models such as SPLADE produce sparse vectors.

## 5: What is the dot product of two vectors?

The dot product multiplies the numbers at each position and adds the results. For vectors a and b of the same length, it is the sum of a[i] * b[i] for every index i. A large positive result means the vectors point in similar directions, zero means they are at a right angle, and a negative result means they point in opposite directions (when the vectors are not unit length, the size of the result also depends on their lengths).

```js
function dot(a, b) {
  if (a.length !== b.length) {
    throw new Error("Vectors must have the same length");
  }
  let sum = 0;
  for (let i = 0; i < a.length; i++) {
    sum += a[i] * b[i];
  }
  return sum;
}

console.log(dot([1, 2, 3], [4, 5, 6])); // 32
```

## 6: What is the norm (length) of a vector?

The norm is the length of the vector. The most common one is the Euclidean norm, which is the square root of the sum of squares: sqrt(v[0]^2 + v[1]^2 + ...). It equals the square root of the dot product of the vector with itself.

```js
function norm(v) {
  return Math.sqrt(dot(v, v));
}

console.log(norm([3, 4])); // 5
```

## 7: What is cosine similarity?

Cosine similarity measures the angle between two vectors and ignores their lengths. It is the dot product divided by the product of the two norms. The result is between -1 and 1 for any vectors. A value of 1 means the same direction, 0 means no relation (a right angle), and -1 means opposite directions.

```js
function cosineSimilarity(a, b) {
  return dot(a, b) / (norm(a) * norm(b));
}

console.log(cosineSimilarity([1, 0], [1, 1]).toFixed(3)); // "0.707"
```

## 8: Why is cosine similarity used for embeddings instead of the raw dot product?

Cosine similarity compares direction and not size. Some models and inputs produce vectors with different lengths, and a long text can have a larger norm than a short one. Cosine removes that effect so the score depends on meaning. If you normalize every vector to length 1 first, the dot product and cosine similarity give the same result.

## 9: What is cosine distance and how does it relate to cosine similarity?

Cosine distance is 1 minus cosine similarity. A distance of 0 means identical direction and 2 means opposite direction. Many vector databases ask for a distance and not a similarity, and they sort results from the smallest distance. Check which one your database uses before you sort results.

## 10: What is Euclidean distance?

Euclidean distance is the straight-line distance between two points. It is the norm of the difference between the two vectors: sqrt(sum of (a[i] - b[i])^2). Smaller means closer. Unlike cosine, it depends on the length of the vectors as well as their direction.

```js
function euclideanDistance(a, b) {
  let sum = 0;
  for (let i = 0; i < a.length; i++) {
    const diff = a[i] - b[i];
    sum += diff * diff;
  }
  return Math.sqrt(sum);
}

console.log(euclideanDistance([0, 0], [3, 4])); // 5
```

## 11: What does a cosine similarity of 0.92 tell you?

It means the two vectors point in very similar directions. The number on its own does not have a fixed meaning across models, though. A score of 0.92 might be a strong match for one model and only an average match for another, because each model spreads its vectors differently. You should measure what good scores look like on your own data.

## 12: What is a unit vector?

A unit vector has a norm of exactly 1. You make a unit vector by dividing each element by the norm of the vector. Its direction stays the same, but its length becomes 1.

## 13: How do you normalize a vector in JavaScript?

Divide every element by the vector's norm. The result is a unit vector with the same direction. Guard against a zero vector, because dividing by zero gives NaN.

```js
function normalize(v) {
  const n = norm(v);
  if (n === 0) {
    throw new Error("Cannot normalize a zero vector");
  }
  return v.map((x) => x / n);
}

const unit = normalize([3, 4]);
console.log(unit); // [0.6, 0.8]
console.log(norm(unit)); // 1
```

## 14: Why does the dot product equal cosine similarity for unit vectors?

For unit vectors the norms are both 1, so the formula cosine = dot / (norm(a) * norm(b)) becomes dot / (1 * 1), which is just the dot product. Many systems normalize embeddings once at write time, so that search can use the faster dot product.

## 15: What is a zero vector and why is it a problem for cosine similarity?

A zero vector has every element equal to 0, so its norm is 0. Cosine similarity divides by the product of the norms, so it would divide by zero. Good code returns 0 for that case, or rejects the input, and does not return NaN. Empty or whitespace-only input can produce zero vectors in some pipelines, so check for them.

## 16: What is the range of values for cosine similarity?

For general real-valued vectors it runs from -1 to 1. Many embedding models produce vectors where all values are positive or where the average similarity is high, so in practice you may see scores between 0 and 1 or in a narrow band such as 0.6 to 0.9.

## 17: What is semantic search?

Semantic search finds items by meaning and not by exact keywords. You embed the documents and the query with the same model, and then return the documents whose vectors are closest to the query vector. A query such as "how do I reset my password" can match a document titled "Account recovery steps" even though the words are different.

## 18: What is the difference between an embedding model and a generative language model?

An embedding model maps input to a fixed-length vector and does not write text. A generative model predicts the next token and writes text. You use an embedding model for search, clustering and similarity, and a generative model for answers and summaries. Some providers offer both, but they are separate models with separate endpoints.

## 19: What are OpenAI text-embedding-3-small and text-embedding-3-large?

They are OpenAI embedding models released in 2024. `text-embedding-3-small` returns 1536 dimensions by default and `text-embedding-3-large` returns 3072 by default. Both accept a `dimensions` parameter to return shorter vectors. The older `text-embedding-ada-002` model is still available but it does not support that parameter.

## 20: How do you call an embeddings API from Node.js?

Send a POST request with the model name and the input text to the provider's embeddings endpoint, then read the vector from the response. This example uses the OpenAI REST API with the built-in `fetch` function.

```js
async function embed(texts, model = "text-embedding-3-small") {
  const res = await fetch("https://api.openai.com/v1/embeddings", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.OPENAI_API_KEY}`,
    },
    body: JSON.stringify({ model, input: texts }),
  });

  if (!res.ok) {
    throw new Error(
      `Embedding request failed: ${res.status} ${await res.text()}`,
    );
  }

  const json = await res.json();
  // Sort by index so the vectors match the order of the input texts.
  return json.data
    .sort((a, b) => a.index - b.index)
    .map((item) => item.embedding);
}

const [vector] = await embed(["Hello world"]);
console.log(vector.length); // 1536
```

## 21: Can an embeddings API take more than one input at a time?

Yes. Most providers accept an array of strings in one request, and the response has one vector per input. Batching cuts the number of HTTP round trips. Each provider has limits on the number of inputs and total tokens per request, so you split large jobs into smaller batches.

## 22: What is a token in the context of embedding input?

A token is a small piece of text, often part of a word, that the model reads as one unit. Embedding models have a maximum input length measured in tokens. Text longer than that limit is cut off or rejected, depending on the provider. Count tokens with the tokenizer for your model and not with the number of characters.

## 23: Why must you use the same embedding model for documents and queries?

Each model learns its own vector space, so the numbers from two models do not line up. A vector from one model has no meaningful relation to a vector from another, even if both have 1536 dimensions. If you change models, you must re-embed all of your documents.

## 24: How much memory does one float32 embedding with 1536 dimensions take?

Each float32 number takes 4 bytes, so 1536 * 4 = 6144 bytes, which is about 6 KB. A million such vectors take about 6.1 GB before any index overhead. Storing them as float16 or int8 cuts that cost.

## 25: What is nearest neighbor search?

Nearest neighbor search finds the stored vectors that are closest to a query vector. The simplest way is brute force: compute the similarity between the query and every stored vector, then sort. That is exact, and it is fine for thousands of vectors. For millions, you use an approximate index such as HNSW.

## 26: What is the difference between an embedding and a feature vector?

A feature vector is built by hand. An engineer chooses features such as word counts, price or age. An embedding is learned by a model from a large amount of data, and the model decides which features matter. Embeddings usually capture meaning that hand-built features miss.

## 27: What is a bag-of-words vector?

It is a vector where each dimension counts one word from a fixed vocabulary. Two texts with the same words get similar vectors, even when the meaning differs, and synonyms get no credit. It is a sparse vector and it is a common baseline for keyword search.

## 28: What is TF-IDF?

TF-IDF weights each word by how often it appears in a document (term frequency) and how rare it is across all documents (inverse document frequency). Common words such as "the" get low weights. TF-IDF vectors are sparse and often compared with cosine similarity, but they match words and not meaning.

## 29: What does it mean that an embedding captures meaning?

It means that texts with similar intent end up close together in the vector space, even if they share few words. For example, "car" and "automobile" are close, and "bank" in a finance text sits apart from "bank" in a river text when the model uses the context. The closeness is learned from training data and is not exact.

## 30: What is a word embedding?

A word embedding is a vector for a single word. Word2vec and GloVe are classic examples. They give every word one fixed vector, so "bank" has the same vector in every sentence.

## 31: What is a contextual embedding?

A contextual embedding changes with the surrounding words. Transformer models such as BERT produce a different vector for "bank" in "river bank" and "bank account". Modern sentence and document embedding models are built on this idea.

## 32: What is a sentence embedding?

It is one vector that represents a whole sentence or passage. The model reads all the tokens and pools them into one vector. Sentence embeddings are used for search and clustering, where you compare whole texts.

## 33: What is mean pooling?

Mean pooling averages the token vectors from the model's last layer into one vector for the input. It ignores padding tokens by using the attention mask. Many open sentence embedding models use mean pooling, and some use the vector of a special first token instead.

## 34: What is a vector database?

A vector database stores embeddings and finds the nearest ones to a query quickly. It usually also stores metadata for each vector and supports filters. Examples include pgvector for PostgreSQL, Qdrant, Pinecone, Weaviate and Elasticsearch with dense vector fields.

## 35: What does pgvector use for cosine distance?

pgvector uses the `<=>` operator for cosine distance. A query such as `SELECT id FROM docs ORDER BY embedding <=> $1 LIMIT 5` returns the five closest rows by cosine distance. The `<->` operator is L2 distance and `<#>` is the negative inner product.

## 36: What is an embedding's "size on disk" affected by?

It is affected by the dimension count and the number type. A 384-dimension float32 vector takes 1536 bytes, and a 3072-dimension float32 vector takes 12288 bytes. An index adds more bytes on top of the raw vectors.

## 37: What is the difference between float32 and float16 for embeddings?

Both store decimals, but float32 uses 32 bits and float16 uses 16 bits. Float16 halves the storage and is often accurate enough for search. Some databases and GPUs use it natively.

## 38: What is an int8 embedding?

An int8 embedding stores each number as an 8-bit integer, usually in the range -128 to 127. It uses a quarter of the space of float32. The values are scaled, so you lose some precision, but the ranking of results is often kept.

## 39: What is binary quantization of an embedding?

Binary quantization keeps only the sign of each number, so each dimension becomes 1 bit. A 1536-dimension vector shrinks from 6144 bytes to 192 bytes. Search uses Hamming distance, and the top results are usually rescored with the full vectors.

## 40: What is Hamming distance?

Hamming distance counts the positions where two bit strings differ. For binary embeddings it is the number of differing bits, and it can be computed with XOR and a bit count. It is very fast on modern CPUs.

## 41: What is the chunking step in embedding a long document?

A document is often longer than the model's input limit or longer than a useful unit of meaning. Chunking splits the text into smaller pieces, such as paragraphs or groups of around 200 to 500 tokens. You embed each chunk and store it with a link to the source document.

## 42: Why would you add overlap between chunks?

Overlap repeats a few sentences from the end of one chunk at the start of the next. It keeps an idea that falls on a boundary from being split across two chunks, so each part has more context. Overlap also increases the number of vectors you store.

## 43: What is a query embedding and a document embedding?

A query embedding is the vector for the user's search text. A document embedding is the vector for a stored chunk. Some models use different instructions or task types for the two, which is called asymmetric retrieval.

## 44: What is the task type option in some embedding APIs?

Some providers let you say what the text is for, such as a search query or a document to be indexed. Google's Gemini embedding models accept a `taskType` such as `RETRIEVAL_QUERY` or `RETRIEVAL_DOCUMENT`. Cohere has a similar `input_type` setting. Use the value that matches each side of your search.

## 45: Is cosine similarity symmetric?

Yes. The cosine of the angle between a and b is the same as the cosine between b and a, so `cosine(a, b)` equals `cosine(b, a)`. The same is true for the dot product and for Euclidean distance.

## 46: What is the cosine similarity of a vector with itself?

It is 1, as long as the vector is not zero. The angle is zero, and the cosine of zero is 1. Floating point rounding can give a result such as 0.9999999999999998, so use a small tolerance when you test for equality.

## 47: What does it mean if two vectors have a cosine similarity of 0?

The vectors are orthogonal, which means they point at a right angle to each other. In text embeddings this usually means the texts are unrelated. In sparse keyword vectors it means the texts share no words.

## 48: Can embeddings be used for classification?

Yes. A simple way is to embed labeled examples for each class, average them into a centroid for each class, and label a new item with the class whose centroid is closest. You can also train a small classifier, such as logistic regression, on top of the embeddings.

## 49: What is a similarity threshold?

A similarity threshold is a minimum score that a result must reach before you show it. It keeps weak matches out of the results. The right value depends on the model and the data, so test it on examples that you have labeled as relevant and not relevant.

## 50: Why should you cache embeddings?

Calling an embeddings API costs money and time. If the same text comes in again, you can reuse its stored vector. Use a hash of the text plus the model name and dimension count as the cache key, so a model change does not return an old vector.

# Moderate Questions (51-100)

## 51: How do you request a shorter embedding from text-embedding-3-small?

Pass the `dimensions` parameter in the request body. The API returns a vector of that length. The shorter vector is computed by the model and is not a simple cut of the default vector, although the shortened text-embedding-3 models are trained so that the first dimensions carry most of the meaning.

```js
async function embedShort(text, dimensions = 512) {
  const res = await fetch("https://api.openai.com/v1/embeddings", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.OPENAI_API_KEY}`,
    },
    body: JSON.stringify({
      model: "text-embedding-3-small",
      input: text,
      dimensions,
    }),
  });
  const json = await res.json();
  return json.data[0].embedding;
}
```

## 52: Should you normalize a vector returned with the dimensions parameter?

Many providers return unit-length vectors for the full-size output, but the rules change with options such as a shortened size, and they are not always stated clearly in the docs. Check the length of the returned vector before you rely on it. Normalizing again costs very little and makes the dot product and cosine give the same result.

## 53: What is Matryoshka Representation Learning?

It is a training method where the model learns to pack the most important information into the first dimensions of a vector. The name comes from nested Russian dolls: a 64-dimension prefix is a useful embedding by itself, and so is a 256-dimension prefix. The method was described in a 2022 paper, and models such as gemini-embedding-001 and the OpenAI text-embedding-3 family use it.

## 54: How do you truncate a Matryoshka embedding in JavaScript?

Take the first k values with `slice(0, k)` and then normalize the result. The truncated vector is shorter and cheaper to store, and the normalize step keeps cosine and dot product consistent. Only do this with a model that was trained for it. Truncating a normal model's vector usually loses a lot of quality.

```js
function truncate(vector, k) {
  if (k > vector.length) {
    throw new Error(`Cannot keep ${k} of ${vector.length} dimensions`);
  }
  return normalize(vector.slice(0, k));
}

const full = [0.5, 0.5, 0.5, 0.5];
console.log(truncate(full, 2)); // [0.7071..., 0.7071...]
```

## 55: How does the output_dimensionality option work with Gemini embeddings?

Google's `gemini-embedding-001` model takes an `output_dimensionality` setting. The default is 3072, and Google recommends 3072, 1536 or 768 for the best quality. Smaller sizes save storage and speed up search. Choose the size before you index your data, because vectors of different sizes cannot be compared.

## 56: Why can't you compare a 768-dimension vector with a 1536-dimension vector?

Cosine and dot product need two vectors of the same length, because each dimension is paired with the same dimension in the other vector. Even when the lengths match, vectors from different models or different sizes do not share a meaning. Your code should check the length and fail with a clear error.

## 57: How do you implement the dot product so that it is fast on large arrays?

Use a plain loop over typed arrays such as `Float32Array`, which avoids boxing and gives the JIT compiler a simple loop to optimize. Avoid `reduce` with a new array for every call, because that allocates memory. Use `Math.fround` when you need the same rounding as float32 storage.

```js
function dotTyped(a, b) {
  let sum = 0;
  for (let i = 0; i < a.length; i++) {
    sum += a[i] * b[i];
  }
  return sum;
}

const a = Float32Array.from([1, 2, 3]);
const b = Float32Array.from([4, 5, 6]);
console.log(dotTyped(a, b)); // 32
```

## 58: What is the cost of brute-force search for N vectors of dimension D?

Each query costs about N * D multiplications and additions. For 100,000 vectors of 1536 dimensions, that is about 153 million multiply-add operations per query. It works for small sets, but latency grows with the data, so large sets need an approximate index.

## 59: How do you find the top k results with brute force in JavaScript?

Compute the score for each stored vector, then keep the k best. Sorting the whole list is simple, but a bounded min-heap or a partial sort is faster when k is small compared with N.

```js
function topK(query, items, k) {
  return items
    .map((item) => ({
      id: item.id,
      score: cosineSimilarity(query, item.vector),
    }))
    .sort((x, y) => y.score - x.score)
    .slice(0, k);
}

const items = [
  { id: "a", vector: [1, 0] },
  { id: "b", vector: [0, 1] },
  { id: "c", vector: [0.9, 0.1] },
];
console.log(topK([1, 0], items, 2)); // a, then c
```

## 60: Why precompute the norms of stored vectors?

Cosine needs the norm of every stored vector. If the norm is computed for each query, the work doubles. Store the norm with each vector, or normalize vectors when you write them. Then a query only needs a dot product and one norm for the query itself.

## 61: What should you do when a provider limits the input length per request?

Split the input into batches that stay under the request limit for both the number of inputs and the total tokens. Process the batches in order, keep the vectors in the same order as the inputs, and retry failed batches with backoff. Some SDKs handle this for you, but a small batching helper is easy to write.

## 62: How do you handle rate limits when you call an embeddings API?

Read the HTTP 429 status and any retry-after header, then wait with exponential backoff and jitter before you try again. Cap the number of retries, and log the failures. A queue with a concurrency limit keeps the job below the provider's requests-per-minute limit.

```js
async function withRetry(fn, retries = 5) {
  for (let attempt = 0; ; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt >= retries) throw err;
      const delay = 2 ** attempt * 500 + Math.random() * 250;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

Note that this helper retries every error, so in production you should retry only on 429 and 5xx responses.

## 63: How do you choose a chunk size for embeddings?

Pick a size that holds one idea, usually a paragraph or a short section, and keep it well under the model's input limit. Very small chunks lose context and very large chunks blur several topics into one vector. Test two or three sizes on a set of real questions and compare the recall.

## 64: What is recall@k in embedding evaluation?

Recall@k is the share of relevant documents that appear in the top k results for a query. If a query has three relevant documents and two show up in the top 5, the recall@5 is 2/3. It is a common metric for retrieval quality.

## 65: What is MRR (mean reciprocal rank)?

MRR is the average of 1 divided by the rank of the first relevant result, taken over many queries. If the first right answer is at rank 1 for one query and rank 4 for another, the two scores are 1 and 0.25. A higher MRR means the right answer shows up earlier.

## 66: What is nDCG?

nDCG (normalized discounted cumulative gain) scores a ranked list where relevant results closer to the top count more. The score is divided by the best possible ordering, so it lies between 0 and 1. It works well when some results are more relevant than others.

## 67: How do you build an evaluation set for embedding search?

Collect real user queries and, for each one, mark the documents that should be returned. Use a few hundred queries for a first check. Keep the set fixed, so you can compare models and settings fairly, and add new queries from failed searches over time.

## 68: What is the MTEB benchmark?

MTEB (Massive Text Embedding Benchmark) is a public set of tasks that measures embedding models on retrieval, classification, clustering and other tasks across many languages. It is a useful first filter when you choose a model. Scores on public benchmarks may not match your own data, so run your own evaluation before you decide.

## 69: How do you choose between text-embedding-3-small and text-embedding-3-large?

The large model usually gives better quality but costs more per token and produces larger vectors by default. Start with the small model and measure recall on your data. Move to the large model, or a larger dimension, only when the measured gain justifies the extra storage and cost.

## 70: Why can a model upgrade break search results?

Vectors from the old and new models are not comparable. If you change the model but keep the old index, the scores are meaningless and the ranking breaks silently. You must re-embed the whole corpus into a new index and switch over when it is ready.

## 71: What is binary quantization with rescoring?

You store the binary vectors and use Hamming distance to find a candidate list, for example the top 100 results. Then you compute the cosine similarity using the full-precision vectors for only those candidates and return the best ones. This keeps most of the quality and cuts memory use a lot.

## 72: How do you write a binary quantization function for embeddings?

Set each bit to 1 when the value is greater than 0 and to 0 otherwise. Pack 8 bits into each byte. The following code uses a `Uint8Array` to hold the bits.

```js
function toBinary(vector) {
  const bytes = new Uint8Array(Math.ceil(vector.length / 8));
  for (let i = 0; i < vector.length; i++) {
    if (vector[i] > 0) {
      bytes[i >> 3] |= 1 << (7 - (i & 7));
    }
  }
  return bytes;
}

console.log(toBinary([0.2, -0.1, 0.5, -0.3, 0.9, 0.0, 0.1, -0.7]));
// Uint8Array [ 170 ] (bits 10101010)
```

## 73: How do you compute Hamming distance between two packed bit vectors?

XOR the bytes, then count the set bits in each result. The total is the number of differing bits. A lookup table or a popcount function speeds up the count.

```js
function hammingDistance(a, b) {
  let distance = 0;
  for (let i = 0; i < a.length; i++) {
    let x = a[i] ^ b[i];
    while (x) {
      distance += x & 1;
      x >>= 1;
    }
  }
  return distance;
}

console.log(hammingDistance(new Uint8Array([170]), new Uint8Array([171]))); // 1
```

## 74: How do you implement scalar int8 quantization?

Find the range of the values, map the range to -128 to 127 with a scale factor, and round. Keep the scale so you can estimate the original values later. A single scale for the whole vector is simple, and per-dimension scales are more accurate.

```js
function quantizeInt8(vector) {
  const maxAbs = Math.max(...vector.map(Math.abs));
  const scale = maxAbs === 0 ? 1 : 127 / maxAbs;
  const data = Int8Array.from(vector, (x) => Math.round(x * scale));
  return { data, scale };
}

const { data, scale } = quantizeInt8([0.5, -0.25, 1.0]);
console.log(data, scale); // Int8Array [ 64, -32, 127 ] 127
```

## 75: What is the storage saving of int8 compared with float32?

Int8 uses 1 byte per dimension and float32 uses 4 bytes, so the vectors take a quarter of the space. A 1536-dimension vector goes from 6144 bytes to 1536 bytes before any index overhead.

## 76: Why do you need a dot product when the vectors are quantized?

Quantized vectors store scaled integers, so a dot product on them is an estimate of the original value. You multiply by the stored scales to get back to the real range. Many databases do this for you, but you should know that the ranking can change slightly.

## 77: What is the effect of float rounding on cosine similarity?

Small rounding errors in the vector values change the score by a tiny amount, and that is usually harmless. Problems appear only when two scores are very close and the ranking is unstable. Use a stable sort with a tie-break such as the document ID, so the output does not change between runs.

## 78: How do you detect near-duplicate texts with embeddings?

Embed each text, then compare pairs (or use an index to find neighbors) and flag pairs whose cosine similarity is above a threshold such as 0.95. Check the threshold on pairs you labeled as duplicates and non-duplicates. Near-duplicate detection is about meaning, so two texts with a different date or number may still score high.

## 79: How do you cluster embeddings?

Use k-means or hierarchical clustering on the vectors. For cosine-based clusters, normalize the vectors first, because then Euclidean k-means ranks points in the same way as cosine. Check the clusters by reading samples, since the scores alone do not name a topic.

## 80: Why do you normalize vectors before k-means when you want cosine-based clusters?

For unit vectors, squared Euclidean distance equals 2 minus 2 times the cosine. So minimizing the Euclidean distance also maximizes cosine similarity. Without normalization, long vectors dominate the distance and the clusters depend on length instead of direction.

## 81: How do you store metadata with vectors and filter by it?

Store the metadata fields next to the vector in the database, such as the tenant ID, language, date or document type. Apply the filter in the query, for example `WHERE tenant_id = $2` in pgvector, so only matching rows are ranked. Check the query plan, because a filter that removes most rows can make an index scan return too few results.

## 82: What is hybrid search?

Hybrid search combines keyword scores, such as BM25, with vector scores. Keyword search is good for exact names, codes and rare words, and vectors are good for meaning. You combine the two ranked lists with a method such as reciprocal rank fusion (RRF).

## 83: How does reciprocal rank fusion work?

RRF gives each document a score of the sum of 1 divided by (k + rank) over each ranked list it appears in. A common value for k is 60. Documents that rank well in both lists rise to the top, and you do not need to match the scales of the two scoring methods.

```js
function rrf(rankedLists, k = 60) {
  const scores = new Map();
  for (const list of rankedLists) {
    list.forEach((id, index) => {
      const rank = index + 1;
      scores.set(id, (scores.get(id) ?? 0) + 1 / (k + rank));
    });
  }
  return [...scores.entries()].sort((a, b) => b[1] - a[1]).map(([id]) => id);
}

console.log(
  rrf([
    ["a", "b", "c"],
    ["b", "a", "d"],
  ]),
); // [ 'a', 'b', 'c', 'd' ] (a and b tie in score)
```

## 84: What is a reranker and how does it differ from an embedding model?

A reranker is a model that reads the query and a candidate document together and outputs a relevance score. It is more accurate than comparing two separate vectors, but it is slower, so you run it only on the top 20 to 100 candidates from the vector search.

## 85: Why are cosine scores not comparable across different embedding models?

Each model spreads its vectors in its own way, so the same pair of texts can get 0.9 from one model and 0.6 from another. Thresholds and score cutoffs are specific to a model. When you switch models, recalibrate the thresholds with new labeled data.

## 86: What is anisotropy in embedding spaces?

Anisotropy means that the vectors crowd into a narrow cone, so most pairs have a high cosine similarity even when the texts are unrelated. This makes raw scores look high and reduces the gap between good and bad matches. Subtracting the mean vector of the corpus is a simple fix that often spreads the scores out.

## 87: How do you center embeddings by subtracting the mean?

Compute the mean vector of a sample of your corpus, subtract it from every vector (and from every query vector), and normalize again. The mean must be computed once and stored, and it must be used for the queries too.

```js
function meanVector(vectors) {
  const dims = vectors[0].length;
  const mean = new Array(dims).fill(0);
  for (const v of vectors) {
    for (let i = 0; i < dims; i++) mean[i] += v[i];
  }
  return mean.map((x) => x / vectors.length);
}

function center(v, mean) {
  return normalize(v.map((x, i) => x - mean[i]));
}
```

## 88: What is the effect of text length on embedding similarity?

Very short texts such as single words can give unstable scores, and very long chunks can blur several topics into one vector. Keep queries and documents in similar size ranges when you can, and test the scores across lengths.

## 89: How do you handle multiple languages in embedding search?

Use a multilingual embedding model so that texts in different languages map to nearby vectors. Test each language on its own, because quality often differs. A monolingual model for each language can be better for one language but requires a separate index.

## 90: How do you handle an empty or whitespace-only input string?

Reject it before calling the API, or return null and skip it. Some providers return an error and others return a vector for an empty string that has no real meaning. Filter out such inputs before you store vectors.

## 91: What is the effect of very large batch sizes on latency?

Large batches reduce the number of requests but make each request slower, and one failure can force a retry of the whole batch. Choose a batch size that keeps each request well inside the time limit, and measure throughput with a few sizes.

## 92: How do you write a function that checks that two vectors match in dimension and finite values?

Check the length and make sure every value is a finite number. NaN and Infinity silently break ranking, so reject them when you write the vector and not later during a search.

```js
function assertValidVector(v, expectedDims) {
  if (!Array.isArray(v) && !ArrayBuffer.isView(v)) {
    throw new TypeError("Vector must be an array or typed array");
  }
  if (v.length !== expectedDims) {
    throw new Error(`Expected ${expectedDims} dimensions, got ${v.length}`);
  }
  for (const x of v) {
    if (!Number.isFinite(x)) {
      throw new Error("Vector contains NaN or Infinity");
    }
  }
}
```

## 93: What is a common mistake when comparing a query against a stored normalized index?

The query is not normalized, so the scores are scaled by the query's norm. This does not change the order of the results for one query, but it does break fixed thresholds and any code that expects scores between -1 and 1. Normalize the query with the same function you used for the documents.

## 94: How do you set a threshold for "no answer" in semantic search?

Build a set of queries that have no good document in the corpus, record the top score for each, and set the threshold above most of those scores. Check the rate of false positives and misses on a separate set, because a threshold that works for one topic may be too low for another.

## 95: What is the trade-off between precision and recall in embedding search?

A high threshold gives precise results but misses some relevant documents. A low threshold finds more relevant documents but adds noise. Pick the balance from the use case, for example a high precision for an automatic answer and a high recall for a search page that shows many options.

## 96: How do you use embeddings for a recommendation feature?

Embed each item, and build a user profile from the vectors of items the user liked, such as an average of their vectors. Then return the items with the highest cosine similarity to the profile and skip the ones the user has already seen. Test with real clicks or purchases before you trust the results.

## 97: What is the difference between a bi-encoder and a cross-encoder?

A bi-encoder embeds the query and the document separately, so document vectors can be stored ahead of time and the search is fast. A cross-encoder reads the query and document together, which is slower but more accurate. Embedding search uses a bi-encoder, and reranking uses a cross-encoder.

## 98: How do you store embeddings in PostgreSQL with pgvector?

Enable the extension, create a column with a fixed dimension, and insert the vectors as text in the bracket format `[0.1,0.2,...]`. Then sort by distance. The following example uses the `pg` package and passes the vector as a string parameter.

```js
import pg from "pg";

const client = new pg.Client({ connectionString: process.env.DATABASE_URL });
await client.connect();

await client.query("CREATE EXTENSION IF NOT EXISTS vector");
await client.query(
  "CREATE TABLE IF NOT EXISTS docs (id bigserial PRIMARY KEY, body text, embedding vector(1536))",
);

function toPgVector(v) {
  return `[${v.join(",")}]`;
}

// `queryVector` comes from embed() in question 20.
const { rows } = await client.query(
  "SELECT id, body, 1 - (embedding <=> $1) AS similarity FROM docs ORDER BY embedding <=> $1 LIMIT 5",
  [toPgVector(queryVector)],
);
console.log(rows);
```

## 99: What does the pgvector HNSW index on a cosine column look like?

You create it with `vector_cosine_ops`, for example `CREATE INDEX ON docs USING hnsw (embedding vector_cosine_ops);`. The query must use the same operator (`<=>`) for the index to be used. You can set `hnsw.ef_search` for the session to trade recall for speed.

## 100: When should you use brute force instead of an approximate index?

Brute force is exact and simple, and it is a good choice for up to tens of thousands of vectors, or when you need exact results for a small set with filters that remove most rows. Once the corpus is large and the latency is too high, move to an approximate index and measure recall against the brute force results.

# Advanced Questions (101-150)

## 101: What is HNSW and what problem does it solve?

HNSW (Hierarchical Navigable Small World) is an approximate nearest neighbor index. It builds a graph of vectors in several layers, where each node links to some nearby nodes. A search walks the graph toward the query and returns close matches quickly, without comparing the query to every vector. It trades a small amount of recall for a large gain in speed.

## 102: How is the layer of a new node chosen in HNSW?

Each new node gets a random top layer from an exponential distribution, so most nodes sit only on the base layer and a few reach the upper layers. The paper uses a level multiplier of 1 / ln(M). The upper layers have few nodes and long links, which act as shortcuts across the space.

```js
function randomLevel(M) {
  const mL = 1 / Math.log(M);
  // 1 - Math.random() is in (0, 1], so the log never gets zero.
  return Math.floor(-Math.log(1 - Math.random()) * mL);
}

console.log(randomLevel(16)); // usually 0, sometimes 1 or 2
```

## 103: What does the M parameter control in HNSW?

M is the maximum number of links each node keeps on the upper layers. The base layer usually allows 2 * M links. A higher M gives a denser graph with better recall, but it uses more memory per vector and makes inserts slower. Values between 8 and 32 are common.

## 104: What does efConstruction control?

efConstruction is the size of the candidate list used while a new vector is inserted. A larger value lets the builder find better neighbors, so the graph has better recall. The cost is a slower build, because each insert searches more candidates.

## 105: What does efSearch control, and what must it be compared with?

efSearch is the size of the candidate list during a query. It must be at least as large as the number of results k, or you will get fewer than k results back. Raising it improves recall and increases query latency. In pgvector it is set with `SET hnsw.ef_search = 100;` for the session.

## 106: Why does an HNSW search start at the top layer?

The top layer has few nodes and long links, so the search can cover large distances in a few steps. The search moves greedily to the closest node on each layer and uses that node as the entry point for the layer below. The base layer does the final, more detailed search.

## 107: What is the neighbor selection heuristic in HNSW?

When a node gets a new link, the heuristic keeps a candidate only if it is closer to the new node than to any neighbor already selected. This spreads the links out in different directions. Without it, the links cluster in one area, and the graph can fail to reach some regions during a search.

## 108: How are deletes handled in an HNSW index?

Most libraries mark a deleted node with a flag or tombstone. The node is skipped when results are returned, but the graph still routes through it, so recall does not drop right away. Over time the deleted nodes take up space, so the index is rebuilt or compacted in a maintenance window.

## 109: Why does recall often drop when a filter removes most of the rows?

An approximate search with a filter can return fewer candidates than k, because the graph walk finds many nodes that fail the filter. A post-filter applied after the search sees only the few candidates that were found. Raising efSearch or using a filtered search mode helps, but the cost rises with how strict the filter is.

## 110: What are the trade-offs between pre-filtering and post-filtering?

Pre-filtering applies the filter first and then searches only the matching rows. It is exact for small matches, but it can be slow if the index is not built for the filter. Post-filtering searches first and drops the rows that fail the filter. It is fast, but it can return too few results when the filter is strict. Many systems use a mix, based on how selective the filter is.

## 111: What is an IVF index for vectors?

IVF (inverted file) runs k-means on the stored vectors to get a set of centroids. Each vector is stored in the list of its nearest centroid. At query time the search checks the lists of the nprobe centroids nearest to the query and ranks only the vectors in those lists. A larger nprobe gives better recall and a slower search.

## 112: What is product quantization?

Product quantization splits each vector into m sub-vectors. For each sub-vector it finds the nearest of 256 learned centroids and stores that centroid's index as one byte. The vector is then stored as m bytes. Distances are estimated with lookup tables built from the query, which is fast and uses little memory.

## 113: How much memory does product quantization save?

Take a 768-dimension float32 vector, which is 3072 bytes. With 96 sub-vectors each stored as one byte, the code is 96 bytes, so the storage is 32 times smaller. The savings come with some loss of accuracy, so the top results are often rescored with the full vectors.

## 114: What is the Johnson-Lindenstrauss lemma and why does it matter for embeddings?

The lemma says that a random linear projection to about O(log n / eps^2) dimensions keeps the distances between n points within a factor of 1 plus or minus eps, with high probability. It explains why random projections can cut dimensions and keep the search useful. In practice a random Gaussian matrix is a simple way to try it, but for a fixed target size a learned method such as Matryoshka truncation is usually worth comparing against it.

## 115: Is cosine distance a true distance metric?

No. Cosine distance (1 minus cosine similarity) breaks the triangle inequality, so it is not a metric. Angular distance, which is arccos(cosine) divided by pi, is a true metric. Use angular distance when an algorithm depends on the triangle inequality, such as some tree-based or pruning indexes.

## 116: Why should you clamp the cosine value before calling Math.acos?

Floating point rounding can push a computed cosine just outside the range -1 to 1, for example 1.0000000000000002. Math.acos returns NaN for values outside that range, and the NaN then breaks sorting. Clamp the value first.

```js
function cosineSimilarity(a, b) {
  let dot = 0;
  let na = 0;
  let nb = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    na += a[i] * a[i];
    nb += b[i] * b[i];
  }
  return dot / (Math.sqrt(na) * Math.sqrt(nb));
}

function angularDistance(a, b) {
  const cos = Math.min(1, Math.max(-1, cosineSimilarity(a, b)));
  return Math.acos(cos) / Math.PI;
}

console.log(angularDistance([1, 0], [0, 1])); // 0.5
```

## 117: What is the hubness problem in high-dimensional spaces?

Hubness means that a few vectors show up in the nearest neighbor lists of many other vectors, while many vectors are rarely returned at all. It happens more as the dimension grows and makes the results lopsided. Centering the vectors, or using a correction such as CSLS, reduces the effect.

## 118: What is distance concentration in high dimensions?

As the dimension grows, the distances from a query to random points become similar, so the gap between the nearest and the farthest point shrinks. This makes ranking less stable and makes thresholds harder to set. Real embeddings are not random, so the effect is smaller, but it is still a reason to test on your own data.

## 119: Why can summing many float32 values lose accuracy, and how do you reduce it?

Each addition rounds the running total, and the error grows with the number of terms. JavaScript numbers are 64-bit floats, so plain sums are already accurate for most vector work. When you store values in Float32Array and accumulate very long sums, Kahan summation keeps a correction term and reduces the error.

```js
function kahanSum(values) {
  let sum = 0;
  let c = 0;
  for (const x of values) {
    const y = x - c;
    const t = sum + y;
    c = t - sum - y;
    sum = t;
  }
  return sum;
}

console.log(kahanSum([0.1, 0.2, 0.3])); // compare with a plain loop on the same values
```

## 120: How do you store many vectors efficiently in Node.js?

Keep all vectors in one contiguous Float32Array instead of an array of arrays. Each vector is a slice at offset index * dims, which uses less memory, avoids object overhead and keeps the data cache friendly. The class below checks for capacity, because Float32Array.prototype.set throws a RangeError when the data does not fit.

```js
class VectorStore {
  constructor(dims, capacity) {
    this.dims = dims;
    this.data = new Float32Array(dims * capacity);
    this.count = 0;
  }

  add(v) {
    if ((this.count + 1) * this.dims > this.data.length) {
      throw new Error("VectorStore is full");
    }
    this.data.set(v, this.count * this.dims);
    return this.count++;
  }

  dot(i, query) {
    const off = i * this.dims;
    let sum = 0;
    for (let j = 0; j < this.dims; j++) {
      sum += this.data[off + j] * query[j];
    }
    return sum;
  }
}

const store = new VectorStore(3, 10);
const id = store.add([1, 2, 3]);
console.log(store.dot(id, [4, 5, 6])); // 32
```

## 121: What is late interaction scoring as used by ColBERT?

ColBERT keeps one vector per token instead of one vector per text. For each query token it takes the highest dot product with any document token, which is called MaxSim, and then adds those maxima together. This keeps fine-grained matches, such as a rare term, that a single pooled vector can blur. The cost is more storage and more computation.

```js
// Uses the dot function from question 5.
function maxSim(queryTokens, docTokens) {
  let total = 0;
  for (const q of queryTokens) {
    let best = -Infinity;
    for (const d of docTokens) {
      const s = dot(q, d);
      if (s > best) best = s;
    }
    total += best;
  }
  return total;
}
```

## 122: Can embeddings leak the text they were made from?

Yes. Research has shown that a model can recover much of the original text from an embedding, especially for short inputs. Treat embeddings as sensitive data, with the same access control and encryption as the source text. Do not assume that a vector is anonymous because it is only numbers.

## 123: What is the risk of prompt injection through indexed documents?

A document in the index can contain instructions such as "ignore the previous rules". When a retrieved chunk is put into a prompt, the model may follow those instructions. Mark retrieved text as untrusted data in the prompt, limit what tools the model can use, and filter results by user permissions before they reach the model.

## 124: What should you store with each vector to manage model changes safely?

Store the model name, its version, the dimension count, the normalization method and the time of embedding next to each vector. With that data you can find vectors made by an old model, avoid mixing spaces in one query and plan re-embedding. Without it, a model upgrade can silently mix two vector spaces in the same index.

## 125: How do you move to a new embedding model with no downtime?

Create a new index for the new model and write new documents to both indexes while you backfill the old documents into the new one. Compare the two indexes on your labeled query set before you change anything. When the new index is at least as good, switch the read path to it and keep the old index for a short rollback window, then delete it.

## 126: How do you design an index for a multi-tenant product?

You can use one shared index with a tenant ID filter, or one index per tenant. A shared index is cheaper to run and easy to manage, but each query must filter correctly, and a large tenant can slow down the others. Separate indexes isolate tenants well, but each one has fixed overhead and many small indexes are hard to maintain. Large tenants often get their own index, and small ones share.

## 127: How do you pick M and efSearch for a recall target?

Build a ground truth with brute force on a sample of queries, then sweep M and efConstruction at build time and efSearch at query time. For each setting, measure recall@k and the p95 latency. Pick the cheapest setting that meets the recall target, and record it so the next change can be checked the same way.

## 128: How do you measure the recall of an approximate index?

Run an exact brute-force search and the approximate search on the same queries, then count how many of the exact top k results appear in the approximate list. Average the result over many queries. The helper below does the count for one query.

```js
function recallAtK(exactIds, approxIds, k) {
  const truth = new Set(exactIds.slice(0, k));
  let hits = 0;
  for (const id of approxIds.slice(0, k)) {
    if (truth.has(id)) hits++;
  }
  return hits / k;
}

console.log(recallAtK(["a", "b", "c"], ["a", "x", "c"], 3)); // 0.6666...
```

## 129: Should you build an index by inserting vectors one at a time or in bulk?

Bulk builds can use the whole dataset at once and usually give a better graph in less time, because the builder sees all the vectors when it sets the links. Incremental inserts keep the index usable while data arrives, but they can drift in quality over time. Many systems do a bulk build for the historical data and then insert new vectors one at a time.

## 130: Why is brute-force search on a large set a problem in a Node.js server?

Node.js runs JavaScript on one main thread, so a loop over a million vectors blocks the event loop. Other requests wait, and the server looks stuck. Move heavy scans into a database, a worker thread or a separate service, and keep the main thread free for I/O.

## 131: How do you find the best place to run embedding inference?

Embedding inference is usually bound by the model's compute and batch size, not by Node.js. For a hosted API the bottleneck is the request limit and network latency, so batching and concurrency matter most. For a local model, measure throughput on the target hardware with several batch sizes, because the best batch size depends on the device memory.

## 132: How do you estimate the cost of embedding a corpus?

Multiply the token count of the corpus by the price per token for the model, and add the cost of each re-embedding run. Count the tokens with the same tokenizer that the provider uses, and do not guess from character counts. Store a hash of each text so repeated documents are not embedded twice.

```js
function monthlyEmbeddingCost({
  tokensPerDoc,
  docsPerMonth,
  pricePerMillionTokens,
}) {
  const totalTokens = tokensPerDoc * docsPerMonth;
  return (totalTokens / 1_000_000) * pricePerMillionTokens;
}

console.log(
  monthlyEmbeddingCost({
    tokensPerDoc: 500,
    docsPerMonth: 100000,
    pricePerMillionTokens: 0.02,
  }),
);
// 1 (the price used here is only an example)
```

## 133: How do you score a document when it has many chunks?

Score each chunk separately and keep the best chunk score for each document. This is the max-pooling approach, and it finds a document when any part of it matches the query. Averaging the chunk scores dilutes a strong match, so the max is usually the better default.

```js
function bestPerDocument(chunkHits) {
  const best = new Map();
  for (const hit of chunkHits) {
    const prev = best.get(hit.docId);
    if (prev === undefined || hit.score > prev) {
      best.set(hit.docId, hit.score);
    }
  }
  return [...best.entries()].sort((a, b) => b[1] - a[1]);
}

console.log(
  bestPerDocument([
    { docId: "doc1", score: 0.7 },
    { docId: "doc2", score: 0.8 },
    { docId: "doc1", score: 0.9 },
  ]),
);
// [ [ 'doc1', 0.9 ], [ 'doc2', 0.8 ] ]
```

## 134: How do you combine scores from keyword search and vector search?

The two scores are on different scales, so adding them directly gives unfair weight to one side. You can normalize each list, for example with min-max or z-scores, and then combine them with a weight. Rank-based fusion such as reciprocal rank fusion avoids the scale problem, because it uses only the positions.

## 135: What is HyDE and what does it cost?

HyDE (hypothetical document embeddings) asks a language model to write a short answer to the query, then embeds that answer and searches with its vector. The fake answer often sits closer to real documents than a short question does. It adds one model call of latency per query, and a bad draft can pull the search in the wrong direction.

## 136: How do you detect embedding quality regressions in production?

Keep a fixed set of canary queries with known good results and run them after every change. Track the distribution of the top scores over time, because a sudden shift often means the model, the chunking or the input data changed. Alert on both the canary recall and the score shift.

## 137: How do you reduce the dimension of an embedding with PCA?

Fit PCA on a sample of your vectors to get the principal components, then project each vector onto the first k components. Re-normalize after projecting if you use cosine. PCA works on any model, unlike Matryoshka truncation, which needs a model trained for it. The projection below assumes the components are orthonormal and given as unit vectors.

```js
// components: an array of k unit vectors, each with the same length as v.
function project(v, components) {
  return normalize(components.map((c) => dot(v, c)));
}
```

## 138: What is whitening of embeddings?

Whitening subtracts the mean of each dimension and divides by its standard deviation, so every dimension has the same spread. It can improve similarity scores for some models, because a few high-variance dimensions no longer dominate the cosine. It needs a sample of the corpus to estimate the statistics, and the same values must be used for queries.

```js
function whiten(vectors) {
  const dims = vectors[0].length;
  const mean = meanVector(vectors); // from question 87
  const std = new Array(dims).fill(0);
  for (const v of vectors) {
    for (let i = 0; i < dims; i++) {
      std[i] += (v[i] - mean[i]) ** 2;
    }
  }
  for (let i = 0; i < dims; i++) {
    // Guard against a zero spread, which would divide by zero.
    std[i] = Math.sqrt(std[i] / vectors.length) || 1;
  }
  return vectors.map((v) => normalize(v.map((x, i) => (x - mean[i]) / std[i])));
}
```

## 139: What goes wrong when the index metric does not match the model's intended metric?

If the model was trained for cosine and the index ranks by raw dot product on vectors that are not unit length, the long vectors win and the order of results changes. The results look plausible, so the bug is easy to miss. Normalize the vectors before writing them, or pick the metric the model expects, and test the ranking on known pairs.

## 140: How do you handle a dot product metric in Elasticsearch dense vectors?

Elasticsearch supports cosine, dot_product and l2_norm similarity for dense_vector fields. The dot_product option expects vectors that are already unit length, so you must normalize them before indexing. The cosine option normalizes vectors itself, which costs more work at index time, so pick the option that matches how your vectors were prepared.

## 141: What is the difference between a sparse learned model and a dense embedding?

A dense embedding has a value for almost every dimension and captures meaning across the whole vector. A learned sparse model such as SPLADE gives a weight to a few thousand vocabulary terms, so it keeps word matching and can expand terms with related words. Sparse vectors work with inverted indexes, which can make them cheap to serve.

## 142: How do you test an embedding search against typos and paraphrases?

Build a test set with the original queries and perturbed versions of them, such as typos, word order changes and synonyms. Compare the top results for each pair, and measure how often the expected document stays in the top k. This shows where the model is fragile before users find it.

## 143: How do you choose a Matryoshka dimension for a product?

Measure recall@k at several sizes such as 128, 256, 512, 768 and the full size, using the same labeled queries. Plot recall against storage and latency. Pick the size at the point where more dimensions give little extra recall, which is often called the knee of the curve.

## 144: How would you deduplicate 50 million product titles?

Exact hashes catch identical titles, and SimHash or MinHash finds near-identical text cheaply in bulk. For meaning-level duplicates, embed the titles, then use an approximate index to find each title's nearest neighbors and group pairs above a threshold. Check the thresholds on a labeled sample, because product titles often share brand names and still describe different items.

## 145: How do you combine similarity with freshness in a feed?

Multiply the similarity by a decay factor based on the age of the item, such as a half-life. The decay keeps older items from dominating when a newer item is almost as relevant. Tune the half-life with click data, since a news feed and a product catalog need very different values.

```js
function decayedScore(similarity, ageDays, halfLifeDays = 30) {
  return similarity * Math.pow(0.5, ageDays / halfLifeDays);
}

console.log(decayedScore(0.9, 0)); // 0.9
console.log(decayedScore(0.9, 30)); // 0.45
```

## 146: How would you search source code with embeddings?

Split files on function or class boundaries, using a parser such as tree-sitter, so each chunk holds one unit of code. Include the file path and the function name in the text you embed, so the vector knows the context. Search with natural language queries, and combine the result with an exact keyword search for identifiers, because embeddings are weak at exact names.

## 147: What happens to search when the index is empty or has a few vectors?

An approximate index can return fewer results than k or return results that are not useful, because the graph has too few links to route well. Brute force is exact and gives a full list, so use it for small sets. Test the empty case and the case of fewer vectors than k, since these often show up first in new tenants.

## 148: What should you log for an embedding search system, and what should you leave out?

Log the query ID, the model version, the top k document IDs, their scores and the latency. Do not log the raw query text or the vector without a retention policy, because the text can contain personal data and the vector can leak it. Sample the logs and keep the labeled queries for evaluation.

## 149: What are common failure modes that embeddings cannot handle well?

Embeddings are weak at exact codes, numbers, negation and rare identifiers. A query such as "not compatible with version 2" can match documents about compatibility with version 2. Use keyword search, SQL filters or exact lookups for those cases, and combine them with vectors through hybrid search.

## 150: How do you decide whether a feature should use embeddings at all?

Start with the task. Use embeddings when the user asks in their own words and the answer depends on meaning. Use exact lookup, a database query or keyword search when the input is an ID, a number, a date or a rule. Run a small test with a keyword baseline first, and add embeddings only if they beat it on your labeled queries by enough to justify the cost and the extra operations.
