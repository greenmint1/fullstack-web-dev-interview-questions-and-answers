# Embeddings APIs Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers embeddings APIs across providers, including OpenAI text-embedding-3, Gemini gemini-embedding-001, Cohere Embed v4, Voyage AI, Mistral, Jina and open models served with Hugging Face Text Embeddings Inference. Model names and parameters change often, so confirm the details in each provider's docs before you ship.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an embedding?](#1-what-is-an-embedding)
- [2: How is an embedding different from a token?](#2-how-is-an-embedding-different-from-a-token)
- [3: What does an embeddings API take as input and return as output?](#3-what-does-an-embeddings-api-take-as-input-and-return-as-output)
- [4: How do you call the OpenAI embeddings endpoint from Node.js?](#4-how-do-you-call-the-openai-embeddings-endpoint-from-nodejs)
- [5: What does the model field control in an embeddings request?](#5-what-does-the-model-field-control-in-an-embeddings-request)
- [6: What is the dimensionality of an embedding?](#6-what-is-the-dimensionality-of-an-embedding)
- [7: What are the default dimensions of OpenAI text-embedding-3-small and text-embedding-3-large?](#7-what-are-the-default-dimensions-of-openai-text-embedding-3-small-and-text-embedding-3-large)
- [8: How do you get the vectors out of an OpenAI embeddings response?](#8-how-do-you-get-the-vectors-out-of-an-openai-embeddings-response)
- [9: Why should you not assume the response order matches the input order?](#9-why-should-you-not-assume-the-response-order-matches-the-input-order)
- [10: What is cosine similarity?](#10-what-is-cosine-similarity)
- [11: How do you write a cosine similarity function in JavaScript?](#11-how-do-you-write-a-cosine-similarity-function-in-javascript)
- [12: What is a dot product, and when does it give the same ranking as cosine similarity?](#12-what-is-a-dot-product-and-when-does-it-give-the-same-ranking-as-cosine-similarity)
- [13: What does it mean for an embedding to be normalized?](#13-what-does-it-mean-for-an-embedding-to-be-normalized)
- [14: What is Euclidean distance, and how does it relate to cosine similarity?](#14-what-is-euclidean-distance-and-how-does-it-relate-to-cosine-similarity)
- [15: Why can you not compare an OpenAI vector with a Cohere vector?](#15-why-can-you-not-compare-an-openai-vector-with-a-cohere-vector)
- [16: What is a vector database?](#16-what-is-a-vector-database)
- [17: What is semantic search?](#17-what-is-semantic-search)
- [18: What does the usage field in an embeddings response report?](#18-what-does-the-usage-field-in-an-embeddings-response-report)
- [19: Can an embeddings API generate or summarize text?](#19-can-an-embeddings-api-generate-or-summarize-text)
- [20: What is the input size limit for OpenAI embedding models?](#20-what-is-the-input-size-limit-for-openai-embedding-models)
- [21: What happens if you send an input longer than the model's token limit?](#21-what-happens-if-you-send-an-input-longer-than-the-models-token-limit)
- [22: What is chunking in the context of embeddings?](#22-what-is-chunking-in-the-context-of-embeddings)
- [23: How many inputs can you send in one OpenAI embeddings request?](#23-how-many-inputs-can-you-send-in-one-openai-embeddings-request)
- [24: What is the encoding_format parameter?](#24-what-is-the-encoding_format-parameter)
- [25: How do you decode a base64 embedding in Node.js?](#25-how-do-you-decode-a-base64-embedding-in-nodejs)
- [26: What is the dimensions parameter?](#26-what-is-the-dimensions-parameter)
- [27: What is the Gemini embedding model called?](#27-what-is-the-gemini-embedding-model-called)
- [28: How do you call Gemini embeddings with REST from Node.js?](#28-how-do-you-call-gemini-embeddings-with-rest-from-nodejs)
- [29: What is the Cohere Embed v4 model ID?](#29-what-is-the-cohere-embed-v4-model-id)
- [30: How do you call Cohere Embed with Node.js?](#30-how-do-you-call-cohere-embed-with-nodejs)
- [31: What is Voyage AI known for in embeddings?](#31-what-is-voyage-ai-known-for-in-embeddings)
- [32: What is the Mistral embedding model called, and what is its endpoint?](#32-what-is-the-mistral-embedding-model-called-and-what-is-its-endpoint)
- [33: What is Jina's main embedding model?](#33-what-is-jinas-main-embedding-model)
- [34: What is Hugging Face Text Embeddings Inference (TEI)?](#34-what-is-hugging-face-text-embeddings-inference-tei)
- [35: Which HTTP header carries the API key for most embeddings APIs?](#35-which-http-header-carries-the-api-key-for-most-embeddings-apis)
- [36: Where should you store an embeddings API key?](#36-where-should-you-store-an-embeddings-api-key)
- [37: Which HTTP status code means the request hit a rate limit?](#37-which-http-status-code-means-the-request-hit-a-rate-limit)
- [38: What is an embedding model compared to a chat model?](#38-what-is-an-embedding-model-compared-to-a-chat-model)
- [39: What is an input_type or task_type field?](#39-what-is-an-input_type-or-task_type-field)
- [40: What is the difference between a query embedding and a document embedding?](#40-what-is-the-difference-between-a-query-embedding-and-a-document-embedding)
- [41: Why should you use the same embedding model for indexing and querying?](#41-why-should-you-use-the-same-embedding-model-for-indexing-and-querying)
- [42: How are embeddings priced?](#42-how-are-embeddings-priced)
- [43: What is MTEB?](#43-what-is-mteb)
- [44: Why use Float32Array in Node.js when you store embeddings?](#44-why-use-float32array-in-nodejs-when-you-store-embeddings)
- [45: How much storage does one 1536-dimension float32 vector need?](#45-how-much-storage-does-one-1536-dimension-float32-vector-need)
- [46: What is nearest neighbour search?](#46-what-is-nearest-neighbour-search)
- [47: What is top-k in vector search?](#47-what-is-top-k-in-vector-search)
- [48: What is a batch in the context of embeddings?](#48-what-is-a-batch-in-the-context-of-embeddings)
- [49: What should a client do when an embeddings request times out?](#49-what-should-a-client-do-when-an-embeddings-request-times-out)
- [50: What is a common mistake when first using an embeddings API?](#50-what-is-a-common-mistake-when-first-using-an-embeddings-api)

### Moderate Questions (51-100)

- [51: How does the dimensions parameter differ from quantization?](#51-how-does-the-dimensions-parameter-differ-from-quantization)
- [52: What is Matryoshka embedding training?](#52-what-is-matryoshka-embedding-training)
- [53: How do you truncate a Matryoshka vector safely in JavaScript?](#53-how-do-you-truncate-a-matryoshka-vector-safely-in-javascript)
- [54: Why does Gemini embedding guidance say to normalize vectors shorter than 3072 dimensions?](#54-why-does-gemini-embedding-guidance-say-to-normalize-vectors-shorter-than-3072-dimensions)
- [55: How do you ask Gemini for a smaller embedding size?](#55-how-do-you-ask-gemini-for-a-smaller-embedding-size)
- [56: How do you request a reduced size from OpenAI text-embedding-3-large?](#56-how-do-you-request-a-reduced-size-from-openai-text-embedding-3-large)
- [57: How do you choose the right dimension size for a project?](#57-how-do-you-choose-the-right-dimension-size-for-a-project)
- [58: What is scalar int8 quantization for embeddings?](#58-what-is-scalar-int8-quantization-for-embeddings)
- [59: What is binary quantization for embeddings?](#59-what-is-binary-quantization-for-embeddings)
- [60: How does Cohere return quantized embeddings?](#60-how-does-cohere-return-quantized-embeddings)
- [61: How does Voyage AI control output type and size?](#61-how-does-voyage-ai-control-output-type-and-size)
- [62: What is rescoring in a quantized search?](#62-what-is-rescoring-in-a-quantized-search)
- [63: What is the difference between the input_type of Cohere and the task of Jina?](#63-what-is-the-difference-between-the-input_type-of-cohere-and-the-task-of-jina)
- [64: How do you embed a query and a document with Jina v3 in Node.js?](#64-how-do-you-embed-a-query-and-a-document-with-jina-v3-in-nodejs)
- [65: What does the Voyage input_type field do?](#65-what-does-the-voyage-input_type-field-do)
- [66: Why do the Gemini task types matter for search quality?](#66-why-do-the-gemini-task-types-matter-for-search-quality)
- [67: How do you batch many texts into requests without going over the limits?](#67-how-do-you-batch-many-texts-into-requests-without-going-over-the-limits)
- [68: How do you count tokens for OpenAI embedding inputs in Node.js?](#68-how-do-you-count-tokens-for-openai-embedding-inputs-in-nodejs)
- [69: What retry policy should you use for embeddings requests?](#69-what-retry-policy-should-you-use-for-embeddings-requests)
- [70: How should you cache embeddings?](#70-how-should-you-cache-embeddings)
- [71: What makes a good cache key for an embedding?](#71-what-makes-a-good-cache-key-for-an-embedding)
- [72: Should you cache query embeddings?](#72-should-you-cache-query-embeddings)
- [73: How does the OpenAI Batch API help with embeddings?](#73-how-does-the-openai-batch-api-help-with-embeddings)
- [74: What is the main trade-off of asynchronous embedding jobs?](#74-what-is-the-main-trade-off-of-asynchronous-embedding-jobs)
- [75: How do you embed images with a multimodal embeddings API?](#75-how-do-you-embed-images-with-a-multimodal-embeddings-api)
- [76: What is the benefit of a shared text and image vector space?](#76-what-is-the-benefit-of-a-shared-text-and-image-vector-space)
- [77: How do you check whether two vectors came from the same model?](#77-how-do-you-check-whether-two-vectors-came-from-the-same-model)
- [78: What happens if you insert a vector with the wrong dimension into pgvector?](#78-what-happens-if-you-insert-a-vector-with-the-wrong-dimension-into-pgvector)
- [79: How do you store and query embeddings in PostgreSQL with pgvector in Node.js?](#79-how-do-you-store-and-query-embeddings-in-postgresql-with-pgvector-in-nodejs)
- [80: Which distance operator should you use in pgvector for normalized vectors?](#80-which-distance-operator-should-you-use-in-pgvector-for-normalized-vectors)
- [81: How do you add an index to pgvector for faster search?](#81-how-do-you-add-an-index-to-pgvector-for-faster-search)
- [82: How do you handle metadata filters with vector search?](#82-how-do-you-handle-metadata-filters-with-vector-search)
- [83: What is a hybrid search, and how do embeddings fit in?](#83-what-is-a-hybrid-search-and-how-do-embeddings-fit-in)
- [84: What is the reranking step in a retrieval pipeline?](#84-what-is-the-reranking-step-in-a-retrieval-pipeline)
- [85: How do you switch an existing index from float to int8 vectors?](#85-how-do-you-switch-an-existing-index-from-float-to-int8-vectors)
- [86: Why do you need to re-embed all documents when you change models?](#86-why-do-you-need-to-re-embed-all-documents-when-you-change-models)
- [87: What is a safe migration plan for switching embedding models?](#87-what-is-a-safe-migration-plan-for-switching-embedding-models)
- [88: How do you keep old and new embeddings side by side in one table?](#88-how-do-you-keep-old-and-new-embeddings-side-by-side-in-one-table)
- [89: How do you evaluate an embedding model on your own data?](#89-how-do-you-evaluate-an-embedding-model-on-your-own-data)
- [90: What metrics are useful for judging a retrieval setup?](#90-what-metrics-are-useful-for-judging-a-retrieval-setup)
- [91: How do you use MTEB scores when you choose a model?](#91-how-do-you-use-mteb-scores-when-you-choose-a-model)
- [92: What are common causes of poor retrieval with embeddings?](#92-what-are-common-causes-of-poor-retrieval-with-embeddings)
- [93: How does text normalization before embedding affect results?](#93-how-does-text-normalization-before-embedding-affect-results)
- [94: What is the cost impact of a longer chunk size?](#94-what-is-the-cost-impact-of-a-longer-chunk-size)
- [95: How do you estimate the cost of an embeddings job before you run it?](#95-how-do-you-estimate-the-cost-of-an-embeddings-job-before-you-run-it)
- [96: How can you check that an embedding request did not return empty or bad vectors?](#96-how-can-you-check-that-an-embedding-request-did-not-return-empty-or-bad-vectors)
- [97: Why do you store the model name, dimension and version with each vector?](#97-why-do-you-store-the-model-name-dimension-and-version-with-each-vector)
- [98: What is a model alias, and why can it be risky?](#98-what-is-a-model-alias-and-why-can-it-be-risky)
- [99: How do you test that your embedding client sends the right fields?](#99-how-do-you-test-that-your-embedding-client-sends-the-right-fields)
- [100: What is the practical difference between a single embeddings call and a bulk indexing job?](#100-what-is-the-practical-difference-between-a-single-embeddings-call-and-a-bulk-indexing-job)

### Advanced Questions (101-150)

- [101: Why do embedding models usually use mean pooling or the CLS token?](#101-why-do-embedding-models-usually-use-mean-pooling-or-the-cls-token)
- [102: What is contrastive training for embedding models?](#102-what-is-contrastive-training-for-embedding-models)
- [103: What is the difference between a bi-encoder and a cross-encoder?](#103-what-is-the-difference-between-a-bi-encoder-and-a-cross-encoder)
- [104: What is anisotropy, and why does it matter for cosine scores?](#104-what-is-anisotropy-and-why-does-it-matter-for-cosine-scores)
- [105: How do you set a similarity threshold for a search?](#105-how-do-you-set-a-similarity-threshold-for-a-search)
- [106: What does HNSW stand for, and what are its main tuning knobs?](#106-what-does-hnsw-stand-for-and-what-are-its-main-tuning-knobs)
- [107: How does an approximate index trade recall for speed?](#107-how-does-an-approximate-index-trade-recall-for-speed)
- [108: What is product quantization, and how does it differ from scalar quantization?](#108-what-is-product-quantization-and-how-does-it-differ-from-scalar-quantization)
- [109: Why can binary quantization break down on low-variance dimensions?](#109-why-can-binary-quantization-break-down-on-low-variance-dimensions)
- [110: How do you size an index for memory?](#110-how-do-you-size-an-index-for-memory)
- [111: What is late interaction, and how does ColBERT-style retrieval differ from a single-vector embedding?](#111-what-is-late-interaction-and-how-does-colbert-style-retrieval-differ-from-a-single-vector-embedding)
- [112: What is contextualized chunk embedding?](#112-what-is-contextualized-chunk-embedding)
- [113: What is late chunking?](#113-what-is-late-chunking)
- [114: How do you choose chunk size and overlap for a retrieval system?](#114-how-do-you-choose-chunk-size-and-overlap-for-a-retrieval-system)
- [115: What is the risk of embedding very long inputs in one call?](#115-what-is-the-risk-of-embedding-very-long-inputs-in-one-call)
- [116: What is an instruction-tuned embedding model?](#116-what-is-an-instruction-tuned-embedding-model)
- [117: How do you serve an open embedding model with TEI for high throughput?](#117-how-do-you-serve-an-open-embedding-model-with-tei-for-high-throughput)
- [118: How do you call a TEI server with the native /embed route in Node.js?](#118-how-do-you-call-a-tei-server-with-the-native-embed-route-in-nodejs)
- [119: When should you use an OpenAI-compatible embeddings endpoint instead of the native route?](#119-when-should-you-use-an-openai-compatible-embeddings-endpoint-instead-of-the-native-route)
- [120: How do you protect against prompt injection inside documents that get embedded?](#120-how-do-you-protect-against-prompt-injection-inside-documents-that-get-embedded)
- [121: Can embeddings leak the original text?](#121-can-embeddings-leak-the-original-text)
- [122: How should you handle personal data in embedded content?](#122-how-should-you-handle-personal-data-in-embedded-content)
- [123: How do you isolate tenants in a shared vector index?](#123-how-do-you-isolate-tenants-in-a-shared-vector-index)
- [124: How do you handle deletions and updates in a vector index?](#124-how-do-you-handle-deletions-and-updates-in-a-vector-index)
- [125: What is embedding drift, and how do you detect it?](#125-what-is-embedding-drift-and-how-do-you-detect-it)
- [126: How do you run a regression test when the provider updates a model?](#126-how-do-you-run-a-regression-test-when-the-provider-updates-a-model)
- [127: What are the trade-offs between a hosted embeddings API and self-hosted open models?](#127-what-are-the-trade-offs-between-a-hosted-embeddings-api-and-self-hosted-open-models)
- [128: How do you design a rate-limited ingestion pipeline for embeddings?](#128-how-do-you-design-a-rate-limited-ingestion-pipeline-for-embeddings)
- [129: How do you make an embedding job idempotent?](#129-how-do-you-make-an-embedding-job-idempotent)
- [130: What is a dead-letter queue, and when would you use one for embeddings?](#130-what-is-a-dead-letter-queue-and-when-would-you-use-one-for-embeddings)
- [131: How do you compare the cost of two embedding models for the same corpus?](#131-how-do-you-compare-the-cost-of-two-embedding-models-for-the-same-corpus)
- [132: Why do multilingual corpora need special attention?](#132-why-do-multilingual-corpora-need-special-attention)
- [133: How do you embed source code differently from prose?](#133-how-do-you-embed-source-code-differently-from-prose)
- [134: How do you embed tables or structured data for search?](#134-how-do-you-embed-tables-or-structured-data-for-search)
- [135: What is the risk of using a document title field in an embedding?](#135-what-is-the-risk-of-using-a-document-title-field-in-an-embedding)
- [136: How do you combine several embedding models in one system?](#136-how-do-you-combine-several-embedding-models-in-one-system)
- [137: How do you monitor an embeddings integration in production?](#137-how-do-you-monitor-an-embeddings-integration-in-production)
- [138: How do you handle an embeddings provider outage?](#138-how-do-you-handle-an-embeddings-provider-outage)
- [139: What is the best way to handle a model deprecation?](#139-what-is-the-best-way-to-handle-a-model-deprecation)
- [140: Why should you store raw source text alongside embeddings?](#140-why-should-you-store-raw-source-text-alongside-embeddings)
- [141: How do you choose between float32 and int8 for a production index with a large corpus?](#141-how-do-you-choose-between-float32-and-int8-for-a-production-index-with-a-large-corpus)
- [142: What is a cold start problem for embedding caches?](#142-what-is-a-cold-start-problem-for-embedding-caches)
- [143: How would you design an API for an internal semantic search service?](#143-how-would-you-design-an-api-for-an-internal-semantic-search-service)
- [144: What would you check first if search results suddenly got worse after a deploy?](#144-what-would-you-check-first-if-search-results-suddenly-got-worse-after-a-deploy)
- [145: How do you find near-duplicate documents with embeddings?](#145-how-do-you-find-near-duplicate-documents-with-embeddings)
- [146: How do you cluster documents with embeddings?](#146-how-do-you-cluster-documents-with-embeddings)
- [147: What is the difference between using an embeddings API for classification and training a classifier?](#147-what-is-the-difference-between-using-an-embeddings-api-for-classification-and-training-a-classifier)
- [148: How would you evaluate a Matryoshka truncation choice on a production index?](#148-how-would-you-evaluate-a-matryoshka-truncation-choice-on-a-production-index)
- [149: What is the risk of changing the normalization step in a live system?](#149-what-is-the-risk-of-changing-the-normalization-step-in-a-live-system)
- [150: What would you tell a team that wants to pick an embeddings model for a new product?](#150-what-would-you-tell-a-team-that-wants-to-pick-an-embeddings-model-for-a-new-product)

---

# Easy Questions (1-50)

## 1: What is an embedding?

An embedding is a list of numbers, called a vector, that represents the meaning of a piece of input such as a sentence, a paragraph or an image. Inputs with similar meaning get vectors that point in similar directions, so you can compare them with math instead of string matching.

## 2: How is an embedding different from a token?

A token is a small piece of text (a word, part of a word or punctuation) that a language model reads or writes one step at a time. An embedding is one fixed-length vector for a whole input. Tokens are counted for billing and limits, but an embedding model returns one vector per input, not one per token.

## 3: What does an embeddings API take as input and return as output?

Most embeddings APIs take a model name and one string or an array of strings. They return one vector per input, plus usage data that reports how many tokens were processed. The response does not generate any text.

## 4: How do you call the OpenAI embeddings endpoint from Node.js?

Send a POST request to `https://api.openai.com/v1/embeddings` with a Bearer token. The example below uses the built-in fetch in Node.js 18 and later.

```javascript
const res = await fetch("https://api.openai.com/v1/embeddings", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.OPENAI_API_KEY}`,
  },
  body: JSON.stringify({
    model: "text-embedding-3-small",
    input: "How do I reset my password?",
  }),
});

const json = await res.json();
const vector = json.data[0].embedding;
console.log(vector.length); // 1536
```

## 5: What does the model field control in an embeddings request?

The model decides the vector space, the default dimension count, the languages the model handles well and the price. Two vectors can only be compared when they came from the same model.

## 6: What is the dimensionality of an embedding?

Dimensionality is the number of numbers in one vector. A vector with 1536 numbers has 1536 dimensions. Higher dimensions can hold more detail but take more storage and make search slower.

## 7: What are the default dimensions of OpenAI text-embedding-3-small and text-embedding-3-large?

The default is 1536 dimensions for text-embedding-3-small and 3072 dimensions for text-embedding-3-large. You can request a smaller size with the dimensions parameter.

## 8: How do you get the vectors out of an OpenAI embeddings response?

Each item in json.data has an embedding array and an index field. The index tells you which input the vector belongs to. The code below matches each vector back to its input.

```javascript
const inputs = ["first text", "second text"];

const res = await fetch("https://api.openai.com/v1/embeddings", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.OPENAI_API_KEY}`,
  },
  body: JSON.stringify({ model: "text-embedding-3-small", input: inputs }),
});

const { data } = await res.json();
const ordered = [...data].sort((a, b) => a.index - b.index);
const pairs = ordered.map((item) => ({
  text: inputs[item.index],
  vector: item.embedding,
}));
```

## 9: Why should you not assume the response order matches the input order?

The API documents an index on each item for a reason. Sorting by index or mapping with it keeps your text and vector pairs correct even if the order changes. This matters most when you batch many inputs and retry part of a batch.

## 10: What is cosine similarity?

Cosine similarity measures the angle between two vectors. It is the dot product divided by the product of the two vector lengths. The result is 1 for the same direction, 0 for unrelated directions and -1 for opposite directions.

## 11: How do you write a cosine similarity function in JavaScript?

The function below loops once over both vectors and returns the cosine value.

```javascript
function cosineSimilarity(a, b) {
  if (a.length !== b.length) {
    throw new Error("Vectors must have the same length");
  }
  let dot = 0;
  let normA = 0;
  let normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  return dot / (Math.sqrt(normA) * Math.sqrt(normB));
}
```

## 12: What is a dot product, and when does it give the same ranking as cosine similarity?

The dot product multiplies each pair of numbers and adds the results. When both vectors have length 1, the dot product equals cosine similarity exactly. If you normalize all vectors once when you store them, you can use the faster dot product at search time.

## 13: What does it mean for an embedding to be normalized?

A normalized vector has length 1, which is the square root of the sum of its squared values. Dividing each number by that length normalizes the vector. OpenAI embedding responses come back normalized to length 1, so a dot product and cosine similarity give the same ranking for them.

## 14: What is Euclidean distance, and how does it relate to cosine similarity?

Euclidean distance is the straight-line distance between two points. For unit-length vectors, ranking by smallest Euclidean distance gives the same order as ranking by highest cosine similarity. The two metrics only differ when vectors have different lengths.

## 15: Why can you not compare an OpenAI vector with a Cohere vector?

Each model learns its own mapping from text to numbers, so the numbers in one model's space have no meaning in another's. Even two models with 1024 dimensions produce unrelated coordinates. You must embed both sides of a comparison with the same model.

## 16: What is a vector database?

A vector database stores embeddings and returns the stored vectors closest to a query vector. Examples include pgvector for PostgreSQL, Qdrant, Pinecone and Weaviate. Most of them also store metadata next to each vector, so you can filter results.

## 17: What is semantic search?

Semantic search embeds the user's query, compares that vector with the stored document vectors and returns the closest matches. It can find "how do I get a refund" when the document says "return policy" because the meaning is close, even though the words differ.

## 18: What does the usage field in an embeddings response report?

For OpenAI, usage.prompt_tokens reports how many tokens the request consumed. You can use it to track cost per request or per job. Other providers report a similar count under a different name, such as total_tokens or tokens.

## 19: Can an embeddings API generate or summarize text?

No. An embeddings API only maps input to vectors. If you need generated text, you need a separate chat or completion API, even if the same provider offers both.

## 20: What is the input size limit for OpenAI embedding models?

Each input may contain up to 8,192 tokens. Longer text is rejected, so you must split long documents before you embed them. Check the current limit in the official OpenAI reference because limits change between model versions.

## 21: What happens if you send an input longer than the model's token limit?

The API returns an HTTP 400 error that says the input is too long. Nothing is embedded for that request. The fix is to split the text into smaller chunks and embed each chunk separately.

## 22: What is chunking in the context of embeddings?

Chunking splits a long document into smaller pieces, such as paragraphs or groups of a few hundred tokens. Each chunk gets its own vector. Smaller chunks usually match a query more precisely, but each chunk loses the surrounding context.

## 23: How many inputs can you send in one OpenAI embeddings request?

The input array can hold up to 2,048 items. The total token count across all items in one request is also capped at 300,000 tokens. When your data is bigger than either limit, split it into several requests.

## 24: What is the encoding_format parameter?

It sets how the vectors come back. The value float returns a JSON array of numbers, and base64 returns a base64 string of packed 32-bit floats. The base64 format makes responses smaller and is faster to parse for large batches.

## 25: How do you decode a base64 embedding in Node.js?

Decode the string into a Buffer, then read the bytes as 32-bit floats. The example copies the bytes first so the Float32Array starts at a clean offset.

```javascript
function decodeBase64Embedding(b64) {
  const bytes = Buffer.from(b64, "base64");
  const copy = new Uint8Array(bytes); // avoid unaligned buffer offsets
  return new Float32Array(copy.buffer);
}
```

## 26: What is the dimensions parameter?

The dimensions parameter asks the model for a shorter vector. OpenAI supports it for text-embedding-3 and later models. You can use it to save storage and speed up search, but the vectors must be stored and queried at the same size.

## 27: What is the Gemini embedding model called?

The main general-purpose Gemini embedding model is gemini-embedding-001. Its default output is 3072 dimensions. Check the Gemini API model list for newer versions before you pick one for a new project.

## 28: How do you call Gemini embeddings with REST from Node.js?

Send a POST request to the embedContent method on the model. The API key goes in the x-goog-api-key header.

```javascript
const res = await fetch(
  "https://generativelanguage.googleapis.com/v1beta/models/gemini-embedding-001:embedContent",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-goog-api-key": process.env.GEMINI_API_KEY,
    },
    body: JSON.stringify({
      content: { parts: [{ text: "What is a vector database?" }] },
      taskType: "RETRIEVAL_QUERY",
    }),
  },
);

const json = await res.json();
const vector = json.embedding.values;
```

## 29: What is the Cohere Embed v4 model ID?

The model ID for Embed v4 is embed-v4.0. Cohere also offers older Embed v3 models, which use different parameters. Always check the model ID in the Cohere docs or your cloud provider's catalog before you use it.

## 30: How do you call Cohere Embed with Node.js?

Send a POST request to the v2 embed endpoint. The example asks for float vectors for a search document. Cohere requires input_type on v3 and newer models.

```javascript
const res = await fetch("https://api.cohere.com/v2/embed", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.COHERE_API_KEY}`,
  },
  body: JSON.stringify({
    model: "embed-v4.0",
    texts: ["Our refund window is 30 days."],
    input_type: "search_document",
    embedding_types: ["float"],
  }),
});

const json = await res.json();
const vector = json.embeddings.float[0];
```

## 31: What is Voyage AI known for in embeddings?

Voyage AI offers text embedding models, such as voyage-3.5, and also models built for code, legal text and multimodal inputs. Its API accepts an input_type field that says whether the text is a query or a document. Voyage models are often used when retrieval quality is the top priority.

## 32: What is the Mistral embedding model called, and what is its endpoint?

The text model is mistral-embed. You call it with a POST request to `https://api.mistral.ai/v1/embeddings`. The model returns 1024-dimensional vectors.

## 33: What is Jina's main embedding model?

jina-embeddings-v3 is a multilingual text embedding model. Its API lets you set a task such as retrieval.query or retrieval.passage, and it accepts a dimensions parameter. Newer Jina models may use different task names, so check the current docs.

## 34: What is Hugging Face Text Embeddings Inference (TEI)?

TEI is an open-source server for running embedding models on your own machine or cluster. It serves a native /embed endpoint and an OpenAI-compatible /v1/embeddings endpoint. It is useful when you need to host an open model such as BGE or E5 yourself.

## 35: Which HTTP header carries the API key for most embeddings APIs?

Most providers use `Authorization: Bearer <key>`. Gemini is an exception in its REST API, where the key goes in the x-goog-api-key header. Read each provider's authentication section before you write the client.

## 36: Where should you store an embeddings API key?

Store the key in an environment variable or a secrets manager, and read it on the server. Never put it in browser code, because anyone can read it from the page. A key in client code can be used to run up your bill.

## 37: Which HTTP status code means the request hit a rate limit?

HTTP 429 means too many requests. The response may include a Retry-After header. Wait for the time given and retry, or slow down the request rate.

## 38: What is an embedding model compared to a chat model?

An embedding model maps input to a vector and never produces text. A chat model reads input and writes a reply. You use an embedding model to find related content and a chat model to write an answer from that content.

## 39: What is an input_type or task_type field?

Some embeddings APIs let you tell the model what the input is for, such as a search query, a document to index or a text to classify. The model uses that hint to produce vectors that match the task better. Cohere, Voyage, Gemini and Jina all have a field like this.

## 40: What is the difference between a query embedding and a document embedding?

Queries are usually short questions, and documents are longer passages. Many retrieval models are trained with a different encoding for each side, so using the right type for each side gives better ranking. Use the query type at search time and the document type when you index.

## 41: Why should you use the same embedding model for indexing and querying?

Documents and queries must live in the same vector space to be compared. If you index with one model and search with another, the similarity scores have no meaning, and results look random. Store the model name next to each vector so you can detect mismatches.

## 42: How are embeddings priced?

Most providers charge per input token, with a separate price per million tokens. Some charge a discount for batch jobs. Output vectors are not billed as tokens. Check the pricing page for each model before you estimate cost.

## 43: What is MTEB?

MTEB stands for Massive Text Embedding Benchmark. It is a public benchmark that scores embedding models on tasks such as retrieval, classification, clustering and reranking. Hugging Face hosts a leaderboard for it. MTEB scores are a useful starting point, but they do not replace testing on your own data.

## 44: Why use Float32Array in Node.js when you store embeddings?

A Float32Array stores each number in 4 bytes and has no per-item object overhead. That makes large batches of vectors much smaller in memory than arrays of JavaScript numbers. It is also the format many vector libraries expect.

## 45: How much storage does one 1536-dimension float32 vector need?

Each float32 number takes 4 bytes, so 1536 dimensions need 6,144 bytes, which is about 6 KB before any index overhead. A million such vectors need about 6 GB of raw vector data. That is why dimension choices affect cost.

## 46: What is nearest neighbour search?

Nearest neighbour search finds the stored vectors closest to a query vector. An exact search compares the query with every stored vector. Approximate search uses an index, such as HNSW, to find close matches much faster with a small loss in accuracy.

## 47: What is top-k in vector search?

Top-k is the number of results a search returns, such as the 5 or 10 closest vectors. Set k higher than the number you finally show, then filter or rerank the results.

## 48: What is a batch in the context of embeddings?

A batch is a group of inputs sent in one request, or one job sent to a batch endpoint. Batching cuts the number of HTTP calls and speeds up indexing. Each batch must stay within the provider's limits for item count and total tokens.

## 49: What should a client do when an embeddings request times out?

Retry with exponential backoff and a random jitter for timeouts, 429 responses and 5xx responses. Do not retry 400 responses without changing the input, because they will fail the same way again. Log the request IDs so you can trace failures.

## 50: What is a common mistake when first using an embeddings API?

A common mistake is embedding the whole document in one request and getting a token limit error. Another is mixing models between indexing and querying. A third is storing vectors without the model name, which makes later migrations hard.

# Moderate Questions (51-100)

## 51: How does the dimensions parameter differ from quantization?

Dimensions changes how many numbers each vector has, while quantization changes how many bits each number uses. Both shrink storage, and you can use them together. Dimensions is set by the request, and quantization is set by the output type or applied by your own code.

## 52: What is Matryoshka embedding training?

Matryoshka Representation Learning trains a model so that the first k numbers of a vector already form a useful embedding on their own. The name comes from nesting dolls. Models trained this way let you truncate vectors to a smaller size with little loss in quality.

## 53: How do you truncate a Matryoshka vector safely in JavaScript?

Keep the first k values, then normalize the result again. Truncated vectors are no longer unit length, so cosine and dot product will give wrong scores without this step.

```javascript
function truncateAndNormalize(vector, dims) {
  const cut = vector.slice(0, dims);
  let norm = 0;
  for (const x of cut) norm += x * x;
  norm = Math.sqrt(norm);
  return cut.map((x) => x / norm);
}
```

## 54: Why does Gemini embedding guidance say to normalize vectors shorter than 3072 dimensions?

Gemini's gemini-embedding-001 returns normalized vectors at its full 3072 size. When you request a smaller output with output_dimensionality, the API truncates the vector, so you must normalize it yourself before you compare vectors. Skipping this step gives scores that look fine but rank results wrong.

## 55: How do you ask Gemini for a smaller embedding size?

Set outputDimensionality in the JSON body of the request. The API keeps the first values of the full vector. Google recommends 768, 1536 or 3072 for good quality.

```javascript
const body = {
  content: { parts: [{ text: "Refund policy details" }] },
  taskType: "RETRIEVAL_DOCUMENT",
  outputDimensionality: 768,
};
```

## 56: How do you request a reduced size from OpenAI text-embedding-3-large?

Pass the dimensions field in the request body. Check the docs and your own test output to see whether the returned vector is already unit length. Normalizing it again is cheap and safe, so many teams do it anyway. Store the chosen size with the vector and never mix sizes in one index.

```javascript
const body = JSON.stringify({
  model: "text-embedding-3-large",
  input: "Shipping takes three to five days.",
  dimensions: 1024,
});
```

## 57: How do you choose the right dimension size for a project?

Start with the provider's default, measure recall on a labeled sample at two or three smaller sizes, then pick the smallest size that keeps recall acceptable. Consider the storage, index memory and latency budget. A smaller size is often good enough for narrow domains.

## 58: What is scalar int8 quantization for embeddings?

Scalar int8 quantization maps each float to an 8-bit integer, which cuts storage by about 4 times compared with float32. Providers such as Cohere and Voyage can return int8 directly, so you do not need to convert the numbers yourself. Retrieval quality usually stays close to the float version.

## 59: What is binary quantization for embeddings?

Binary quantization keeps only one bit per dimension, usually the sign of each number. A 1024-dimension float vector of 4 KB becomes 128 bytes. Hamming distance is then used to compare vectors, which is very fast, but quality falls more than with int8, so many systems rescore the top results with the full vectors.

## 60: How does Cohere return quantized embeddings?

Cohere's embed endpoint takes an embedding_types list. You can ask for float, int8, uint8, binary or ubinary, and the response has a key for each type. Asking for several types in one request saves an API call.

```javascript
const res = await fetch("https://api.cohere.com/v2/embed", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.COHERE_API_KEY}`,
  },
  body: JSON.stringify({
    model: "embed-v4.0",
    texts: ["Ship to a different address"],
    input_type: "search_query",
    embedding_types: ["int8"],
  }),
});
const json = await res.json();
const int8Vector = json.embeddings.int8[0];
```

## 61: How does Voyage AI control output type and size?

Voyage uses output_dtype for the number type (float, int8, uint8, binary or ubinary) and output_dimension for the size. The docs say voyage-3.5 supports 2048, 1024, 512 and 256 dimensions. Binary output returns one-eighth as many numbers as the output dimension, because each number packs 8 bits.

## 62: What is rescoring in a quantized search?

Rescoring runs a fast, cheap search on the binary or int8 vectors to get a candidate list, then recomputes the exact score for those few candidates using the stored full-precision vectors. This keeps most of the speed and most of the accuracy. Many vector databases support it as a built-in step.

## 63: What is the difference between the input_type of Cohere and the task of Jina?

Cohere uses input_type values such as search_document, search_query, classification and clustering. Jina uses a task field with values such as retrieval.query, retrieval.passage, classification and text-matching. Both tell the model the role of the text, but the names and accepted values differ, so always copy them from the provider's docs.

## 64: How do you embed a query and a document with Jina v3 in Node.js?

Set task to retrieval.passage when you index documents, and to retrieval.query when you search. Jina's default task is text-matching, which suits symmetric similarity, so set the task explicitly for search.

```javascript
async function jinaEmbed(texts, task) {
  const res = await fetch("https://api.jina.ai/v1/embeddings", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.JINA_API_KEY}`,
    },
    body: JSON.stringify({
      model: "jina-embeddings-v3",
      task,
      input: texts,
    }),
  });
  const json = await res.json();
  return json.data.map((item) => item.embedding);
}

const docs = await jinaEmbed(
  ["Our store is closed on Sundays."],
  "retrieval.passage",
);
const query = await jinaEmbed(["Are you open on Sunday?"], "retrieval.query");
```

## 65: What does the Voyage input_type field do?

Voyage accepts input_type set to query or document. It tunes the embedding for search, and it can be omitted for symmetric tasks. Use the document value at indexing time and the query value at search time, as with other providers.

## 66: Why do the Gemini task types matter for search quality?

Gemini has task types such as RETRIEVAL_QUERY, RETRIEVAL_DOCUMENT, SEMANTIC_SIMILARITY, CLASSIFICATION and CLUSTERING. Setting the right one lets the model shape the vector for that job. The title field is only used with RETRIEVAL_DOCUMENT, and it can improve document vectors when you pass the document title.

## 67: How do you batch many texts into requests without going over the limits?

Group inputs into batches by two limits at once: item count and total tokens. Count tokens with a tokenizer that matches the model, then close each batch before it gets close to the request cap. For OpenAI, the caps are 2,048 items and 300,000 tokens per request.

```javascript
function makeBatches(texts, countTokens, maxItems = 2048, maxTokens = 300000) {
  const batches = [];
  let current = [];
  let tokens = 0;
  for (const text of texts) {
    const n = countTokens(text);
    if (current.length >= maxItems || tokens + n > maxTokens) {
      batches.push(current);
      current = [];
      tokens = 0;
    }
    current.push(text);
    tokens += n;
  }
  if (current.length) batches.push(current);
  return batches;
}
```

## 68: How do you count tokens for OpenAI embedding inputs in Node.js?

Use a tokenizer that matches the model. For OpenAI's text-embedding-3 models, the cl100k_base encoding is the match, and js-tiktoken provides it in pure JavaScript. The count from the tokenizer lets you split batches before a request fails.

## 69: What retry policy should you use for embeddings requests?

Retry on 429, 500, 502, 503 and network timeouts, with exponential backoff, random jitter and a maximum number of attempts. Respect Retry-After when the provider sends it. Do not retry 400 errors without changing the input.

```javascript
async function withRetry(fn, attempts = 5) {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.status === 429 || err.status >= 500;
      if (!retryable || i === attempts - 1) throw err;
      const delay = 2 ** i * 500 + Math.random() * 250;
      await new Promise((r) => setTimeout(r, delay));
    }
  }
}
```

## 70: How should you cache embeddings?

Cache by a key built from the provider, the model, the dimension, the input type and a hash of the text. Check the cache before every call, and store the vector after each success. Caching avoids paying twice for unchanged text, such as during re-indexing or for repeated queries.

## 71: What makes a good cache key for an embedding?

A good key includes every setting that changes the output: the provider, the model name, the dimensions, the output type, the input type and the text. A SHA-256 hash of the text keeps keys short. Leaving out one setting can return a vector from the wrong space.

```javascript
import { createHash } from "node:crypto";

function embeddingCacheKey({ provider, model, dims, inputType, text }) {
  const hash = createHash("sha256").update(text).digest("hex");
  return `${provider}:${model}:${dims}:${inputType}:${hash}`;
}
```

## 72: Should you cache query embeddings?

Yes, for queries that repeat, such as popular search terms or suggested questions. Keep the cache time short when your data changes often, or cache by query text plus model version. Query caches save money and reduce latency for the user.

## 73: How does the OpenAI Batch API help with embeddings?

The Batch API accepts a file of requests and runs them asynchronously at a lower price, with results ready within a time window. It suits large one-time indexing jobs where a few hours of delay is acceptable. Real-time search still needs the normal synchronous endpoint.

## 74: What is the main trade-off of asynchronous embedding jobs?

You save money and avoid rate limits, but results arrive later. Your pipeline needs job tracking, error handling for failed lines and a way to merge results back into the index. Use them for bulk backfills, not for user-facing requests.

## 75: How do you embed images with a multimodal embeddings API?

Some providers accept images or mixed text and image inputs and return vectors in one shared space. Cohere Embed v4 and several Voyage multimodal models support this. You send the image as a base64 data URL or a URL in the documented content format, then compare the result with text vectors from the same model.

## 76: What is the benefit of a shared text and image vector space?

You can search images with text queries, or find similar images by example, using a single index. It removes the need for a separate caption step. Check the provider's docs for the exact input format, because multimodal input formats differ.

## 77: How do you check whether two vectors came from the same model?

Store the model name, dimension and provider next to each vector. Before comparing, check that the stored values match the query values. Refuse the comparison if they differ, because a silent mismatch gives wrong results with no error.

## 78: What happens if you insert a vector with the wrong dimension into pgvector?

pgvector rejects a value whose dimension does not match the column definition, such as vector(1536). The insert fails with an error. This protects the index, but you still need to plan the column size when you choose a model.

## 79: How do you store and query embeddings in PostgreSQL with pgvector in Node.js?

Create a vector column with the right dimension, then order rows by the distance operator. The cosine distance operator is `<=>`, and smaller values mean closer matches. Pass the vector as a string in the bracket format.

```javascript
import pg from "pg";

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

await pool.query(`
  CREATE EXTENSION IF NOT EXISTS vector;
  CREATE TABLE IF NOT EXISTS docs (
    id bigserial PRIMARY KEY,
    body text NOT NULL,
    embedding vector(1536) NOT NULL
  );
`);

async function searchDocs(queryVector, k = 5) {
  const literal = `[${queryVector.join(",")}]`;
  const { rows } = await pool.query(
    "SELECT id, body, embedding <=> $1 AS distance FROM docs ORDER BY distance LIMIT $2",
    [literal, k],
  );
  return rows;
}
```

## 80: Which distance operator should you use in pgvector for normalized vectors?

For cosine distance, use `<=>`. For inner product, use `<#>`, which returns the negative inner product, so sort ascending. For L2 distance, use `<->`. Pick the operator that matches the metric your model was trained for.

## 81: How do you add an index to pgvector for faster search?

Create an HNSW index with `CREATE INDEX ... USING hnsw (embedding vector_cosine_ops)`. The index trades a little accuracy and extra memory for much faster approximate search. Use the same operator class as your query operator, or the index will not be used.

## 82: How do you handle metadata filters with vector search?

Store the filterable fields, such as tenant ID, language or date, as normal columns or metadata. Apply the filter in the same query as the vector search. Many vector databases filter before the search, while others filter after, which can return fewer results than you asked for.

## 83: What is a hybrid search, and how do embeddings fit in?

Hybrid search combines keyword search, such as BM25, with vector search and merges the rankings, often with reciprocal rank fusion. Embeddings handle meaning and keywords handle exact names and codes. Hybrid results often beat either method alone.

## 84: What is the reranking step in a retrieval pipeline?

A reranker is a model that scores each query and candidate pair more accurately than the embedding comparison. You take the top 50 or 100 vectors from the first search, then rerank them and keep the top 5 or 10. Cohere, Voyage and Jina all offer rerank APIs.

## 85: How do you switch an existing index from float to int8 vectors?

Re-embed the documents with the int8 output type, or convert the stored floats with a scalar quantizer, then build a new index. Test recall on a labeled set before you replace the old index. Keep the old index until the new one passes your checks.

## 86: Why do you need to re-embed all documents when you change models?

Each model defines its own vector space, so vectors from the old model cannot be compared with vectors from the new one. Changing the model, the dimension or the input type all require a full re-embed of the corpus. Plan the cost and time before you start.

## 87: What is a safe migration plan for switching embedding models?

Create a new index with a new model name in its name, then backfill it from the source text in the background. Run both indexes in shadow mode and compare results on sample queries. Switch reads to the new index with a feature flag, then delete the old index after a safe period.

## 88: How do you keep old and new embeddings side by side in one table?

Add columns or rows keyed by model name and dimension, such as embedding_model and embedding_version. Queries filter on the version they use. This makes rollback easy, but it doubles storage during the migration.

## 89: How do you evaluate an embedding model on your own data?

Build a labeled set of queries and the document IDs that should match each query. Measure recall at k and mean reciprocal rank for each candidate model and dimension. Run the test on your real data because public benchmarks can miss domain terms.

## 90: What metrics are useful for judging a retrieval setup?

Recall at k shows whether the right document appears in the top results. Mean reciprocal rank shows how high the first correct result ranks. nDCG works when some results are more relevant than others. Track latency and index size next to these quality scores.

## 91: How do you use MTEB scores when you choose a model?

Use MTEB to shortlist models, filtered by the tasks that look like yours, such as retrieval or classification. Then test the shortlist on your own labeled data. Also check language support, price, maximum input length and latency, since MTEB does not measure these.

## 92: What are common causes of poor retrieval with embeddings?

Typical causes include chunks that are too large or too small, missing query and document type settings, text cleaning that removes key terms and comparing vectors from different models. Wrong metadata filters are another common cause. Check each one before you blame the model.

## 93: How does text normalization before embedding affect results?

Lowercasing, removing markup and fixing whitespace often help, but removing numbers, product codes or negations can hurt. Apply the same cleaning to both documents and queries. Keep the raw text in your database so you can change the cleaning later and re-embed.

## 94: What is the cost impact of a longer chunk size?

Larger chunks mean more tokens per vector, so the cost of embedding them rises in proportion. Total token count is what you pay for, not the number of chunks. Smaller chunks may cost the same to embed overall but produce more vectors to store and search.

## 95: How do you estimate the cost of an embeddings job before you run it?

Count the total tokens across all inputs, multiply by the model's price per million tokens, and add a margin for retries. For an existing corpus, sample a few hundred documents to get the average tokens per document. Compare the result with the batch price if you can wait.

## 96: How can you check that an embedding request did not return empty or bad vectors?

Check that each vector has the expected length, contains finite numbers and is not all zeros. A NaN or zero vector makes cosine similarity return NaN or 0, which corrupts ranking. Fail the job or retry the batch when a check fails.

```javascript
function assertValidVector(vector, expectedDims) {
  if (!Array.isArray(vector) && !(vector instanceof Float32Array)) {
    throw new Error("Embedding is not an array");
  }
  if (vector.length !== expectedDims) {
    throw new Error(`Expected ${expectedDims} dims, got ${vector.length}`);
  }
  let sum = 0;
  for (const x of vector) {
    if (!Number.isFinite(x)) throw new Error("Non-finite value in embedding");
    sum += x * x;
  }
  if (sum === 0) throw new Error("Zero vector");
}
```

## 97: Why do you store the model name, dimension and version with each vector?

Those three values tell you whether two vectors can be compared, and they let you find rows that need a re-embed after an upgrade. Without them, a provider's silent model update can mix old and new vectors in one index. Storing them costs little and saves a lot of debugging.

## 98: What is a model alias, and why can it be risky?

Some providers offer an alias that points to the latest version of a model. If the provider updates the alias, your new vectors come from a different space than your old ones. Pin to a dated or versioned model name when you can, and track changes in the provider's release notes.

## 99: How do you test that your embedding client sends the right fields?

Mock the HTTP call with a fake server or a test double, then assert the request body contains the model, input_type, dimension and output type you expect. A unit test like this catches configuration mistakes before they reach production or a paid API.

## 100: What is the practical difference between a single embeddings call and a bulk indexing job?

A single call is for interactive queries and must return fast with retries limited to a few seconds. A bulk job can run in the background, use larger batches and retries with longer waits, and can use asynchronous batch endpoints. Keep the two paths separate in your code so one does not slow the other down.

# Advanced Questions (101-150)

## 101: Why do embedding models usually use mean pooling or the CLS token?

A transformer outputs one hidden state per token, but the API needs one vector per input. Models pool these states, either by taking the first token's state (CLS) or by averaging all token states. Each choice is set during training, so the pooling you use at serving time must match what the model was trained with.

## 102: What is contrastive training for embedding models?

Contrastive training pushes a query close to its matching passage and away from non-matching passages in each training batch. The loss uses in-batch negatives and often hard negatives mined from a search index. This training is why embedding models give useful distances without being trained on your exact labels.

## 103: What is the difference between a bi-encoder and a cross-encoder?

A bi-encoder embeds the query and each document separately, so document vectors can be computed ahead of time and searched fast. A cross-encoder reads the query and document together and scores the pair, which is more accurate but cannot be precomputed. Embeddings are bi-encoders, and rerankers are usually cross-encoders.

## 104: What is anisotropy, and why does it matter for cosine scores?

Anisotropy means the vectors in a model's space cluster in a narrow cone, so most cosine scores look high even for unrelated text. This compresses the useful range of scores and makes fixed thresholds hard to pick. Some models reduce this effect with training, and you can subtract the mean vector as a post-processing step, then test the effect on your data.

## 105: How do you set a similarity threshold for a search?

Thresholds depend on the model, so you cannot copy a value from another model or project. Collect labeled pairs that should and should not match, plot the score distributions, and pick the cut that gives the precision you need. Re-check the threshold after every model or dimension change.

## 106: What does HNSW stand for, and what are its main tuning knobs?

HNSW means Hierarchical Navigable Small World, a graph index for approximate nearest neighbour search. The main knobs are M, the number of links per node, and efConstruction, the search breadth while building. At query time, ef or ef_search controls the accuracy and speed trade-off.

## 107: How does an approximate index trade recall for speed?

The index visits only some candidate vectors, so it may miss a true nearest neighbour. Higher ef_search visits more nodes, which raises recall and latency. Measure recall against an exact search on a sample, then pick the setting that meets your recall target at an acceptable latency.

## 108: What is product quantization, and how does it differ from scalar quantization?

Product quantization splits each vector into sub-vectors and replaces each sub-vector with the ID of a learned centroid. It can shrink storage far more than scalar quantization, but it needs a training step and loses more accuracy. Scalar quantization simply changes each number's precision and needs no training.

## 109: Why can binary quantization break down on low-variance dimensions?

Binary quantization thresholds each number at a fixed point, often zero. If a dimension has almost the same value across all vectors, the sign carries very little information, and many distinct vectors collapse into the same bit pattern. Centering the vectors before quantizing helps, and many teams test a few thresholds.

## 110: How do you size an index for memory?

Multiply the vector count by the bytes per vector, such as dimension times 4 for float32 or dimension divided by 8 for binary, then add graph overhead for HNSW. Plan for headroom during rebuilds, because building a new index needs memory for both copies. Use measured numbers from a test load instead of a formula alone.

## 111: What is late interaction, and how does ColBERT-style retrieval differ from a single-vector embedding?

Late interaction keeps one vector per token instead of one per input. At search time, it compares each query token against document tokens and sums the best matches. It gives strong accuracy but uses far more storage than a single-vector model, so providers and vector stores have specific support for it.

## 112: What is contextualized chunk embedding?

Contextualized embedding gives each chunk a vector that reflects its surrounding document, not just its own text. Voyage offers a contextualized embeddings endpoint for this. It helps when a chunk on its own loses its meaning, such as a paragraph that says "this method" without naming the method.

## 113: What is late chunking?

Late chunking runs the model over the whole document first, then splits the token outputs into chunks and pools each chunk. Each chunk vector keeps context from the rest of the document. Jina describes this approach and exposes a late_chunking option in its API, so check that option's current docs before relying on it.

## 114: How do you choose chunk size and overlap for a retrieval system?

Test a few sizes with a labeled set, such as 200, 400 and 800 tokens, and try overlaps of 10 to 20 percent. Smaller chunks give precise matches but lose context, and larger chunks keep context but dilute the vector. The right setting depends on your document types, so measure it.

## 115: What is the risk of embedding very long inputs in one call?

Long inputs get a single vector that must hold many topics, so the vector blurs them together. Recall for specific facts inside the text drops. Split long content into chunks that each cover one topic, and keep the parent document ID so you can fetch the full text later.

## 116: What is an instruction-tuned embedding model?

An instruction-tuned embedding model accepts a short task instruction, such as "represent this query for finding relevant passages." Some open models, such as E5 and BGE, need specific prefixes like "query: " or a fixed instruction string. Forgetting the prefix gives lower scores, so put the prefix logic in one shared function.

```javascript
function formatE5Input(text, role) {
  const prefix = role === "query" ? "query: " : "passage: ";
  return prefix + text;
}
```

## 117: How do you serve an open embedding model with TEI for high throughput?

Run TEI on a GPU when possible, and tune the batching limits so the server fills the GPU without running out of memory. Send batched requests with several inputs per call, and limit client concurrency to match the server's queue size. Monitor queue time and latency, not only average throughput.

## 118: How do you call a TEI server with the native /embed route in Node.js?

Send a POST request with an inputs array, which can hold a batch of strings. The response is an array of vectors in the same order as the inputs.

```javascript
const res = await fetch("http://localhost:8080/embed", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ inputs: ["first passage", "second passage"] }),
});
const vectors = await res.json(); // array of arrays
```

## 119: When should you use an OpenAI-compatible embeddings endpoint instead of the native route?

Use the OpenAI-compatible route when your code already uses the OpenAI SDK and you want to switch providers with a base URL change. It is easier to swap later, but it may not expose every feature of the native route, such as provider-specific task types. Test the output against the native route for your model.

## 120: How do you protect against prompt injection inside documents that get embedded?

Embedding models do not run instructions, so injection risk shows up later, when retrieved text is passed to a chat model. Treat retrieved text as data in the prompt, delimit it clearly, and filter or sanitize risky content at ingest. Never let retrieved text change tool permissions or system instructions.

## 121: Can embeddings leak the original text?

Research has shown that some vectors can be partly inverted to recover words, especially with short texts and open models. Treat embeddings as sensitive data, the same as the text they came from. Restrict access to the vector store, and encrypt data at rest and in transit.

## 122: How should you handle personal data in embedded content?

Remove or mask personal data before embedding when you do not need it for search, such as names and phone numbers. If a user asks for deletion, delete the source text and all vectors and cache entries that came from it. Keep a record of what was embedded so deletion can be proven.

## 123: How do you isolate tenants in a shared vector index?

Use a tenant ID filter on every query and enforce it in the server, not in the client. Some vector stores support separate namespaces or collections per tenant, which gives stronger isolation. Test the filter with two tenants and check that no result leaks across them.

## 124: How do you handle deletions and updates in a vector index?

Give every chunk a stable ID derived from the source document ID and chunk position. When a document changes, re-embed its chunks, upsert the new vectors and delete the old ones by ID. Keeping a content hash per chunk lets you skip chunks that did not change.

## 125: What is embedding drift, and how do you detect it?

Drift happens when the distribution of incoming text changes, or when the provider changes the model behind an alias. You can detect it by tracking the average similarity between new vectors and a fixed set of reference vectors over time. A sudden shift in that number is a signal to re-check recall.

## 126: How do you run a regression test when the provider updates a model?

Keep a golden set of queries with expected document IDs and recall targets. Run it before and after any model or version change, and block the rollout when recall drops beyond a set limit. Store the scores so you can compare trends across releases.

## 127: What are the trade-offs between a hosted embeddings API and self-hosted open models?

Hosted APIs need no GPU and scale without your effort, but they cost per token and send data to a third party. Self-hosted models give control over data and cost at high volume, but you run the GPUs, the scaling and the updates. Compare total cost at your real volume, including engineering time.

## 128: How do you design a rate-limited ingestion pipeline for embeddings?

Use a queue with a concurrency limit set below the provider's requests-per-minute and tokens-per-minute limits. Track token usage per minute, back off when you get 429 responses and make each job idempotent so retries do not create duplicate vectors. Store progress so a crash resumes instead of restarting.

## 129: How do you make an embedding job idempotent?

Use a deterministic ID for each chunk and an upsert write, so running the same job twice gives the same rows. Record the job version and the input hash with each vector. This makes retries and partial reruns safe.

## 130: What is a dead-letter queue, and when would you use one for embeddings?

A dead-letter queue holds the jobs that failed after the maximum number of retries, such as inputs that return 400 errors. You inspect them later instead of blocking the whole pipeline. It helps catch bad documents, such as oversized or malformed text, without stopping the rest of the batch.

## 131: How do you compare the cost of two embedding models for the same corpus?

Multiply the total corpus tokens by each model's price per token, then add the storage cost from the vector dimension and the query volume cost. Include the re-embed cost for future changes. A cheaper model that needs more dimensions can cost more to store and search.

## 132: Why do multilingual corpora need special attention?

Some models are trained mostly on English, so their scores for other languages are weaker. Mixing languages in one index can also make language-specific words cluster poorly. Choose a multilingual model, test on each language you serve, and check the query language against the corpus language.

## 133: How do you embed source code differently from prose?

Code has identifiers, symbols and structure that prose does not, so a code-specific model, such as Voyage's code model or Jina's code models, can give better results. Chunk code by function or class, keep the file path as metadata and embed the docstring with the code. Test on real search queries.

## 134: How do you embed tables or structured data for search?

Convert each row into a short natural language or key-value string that keeps the column names, then embed that string. Raw CSV or JSON can embed poorly because the numbers and symbols dominate. Keep the original row as metadata so you can show the exact record.

## 135: What is the risk of using a document title field in an embedding?

If the title is repeated across many chunks, every chunk gets pulled toward that title, which can crowd out other results. Use the title only where it helps retrieval, such as the Gemini title field for document vectors, and test whether it helps your corpus.

## 136: How do you combine several embedding models in one system?

Run each model on its own index, then merge the candidate lists with a rank fusion method such as reciprocal rank fusion. Score each list with its own model's vectors. Do not average vectors from different models, because their spaces do not line up.

## 137: How do you monitor an embeddings integration in production?

Track request latency, error rate by status code, retry count, tokens per request and cost per day. Log model name, dimension and input type with each request, and alert on a sudden change in those values. Add a golden-query recall check on a schedule.

## 138: How do you handle an embeddings provider outage?

Keep a fallback model in another index, or serve keyword search as a degraded mode. Queue writes during the outage and replay them later. Do not mix fallback vectors into the main index, because they are in a different space.

## 139: What is the best way to handle a model deprecation?

Start the migration as soon as the deprecation notice appears, not at the cutoff date. Build the new index, run the golden test set, cut over with a flag and keep the old index until the new one has run cleanly for a set period. Budget for the full re-embed cost.

## 140: Why should you store raw source text alongside embeddings?

Raw text lets you re-embed with a new model, change the cleaning or chunking rules and show the exact passage to users. Without it, a model migration would require re-fetching all sources, which may no longer be available. Storage for text is usually small next to the vector cost.

## 141: How do you choose between float32 and int8 for a production index with a large corpus?

Measure recall and latency for both on a labeled set, then compare memory and cost. int8 cuts memory by about 4 times, which can keep the index in RAM and speed up search a lot. Choose float32 only when the measured recall gain justifies the extra memory.

## 142: What is a cold start problem for embedding caches?

A new cache has no entries, so the first load of traffic calls the API for every request, which causes latency spikes and rate-limit hits. Warm the cache with common queries before traffic arrives, and spread bulk loads over time. Measure the hit rate after deployment.

## 143: How would you design an API for an internal semantic search service?

Expose one endpoint for search, with inputs for the query text, tenant, filters, top-k and a model version. Keep embedding calls behind a server-side client that handles caching, retries and batching. Return IDs, scores and the source text, and log the model version with each response so results can be audited.

## 144: What would you check first if search results suddenly got worse after a deploy?

Check whether the query and document embeddings use the same model, dimension and input type. Then check the cleaning and chunking code for recent changes, and look for a provider model update. Run the golden query set to see which queries broke and why.

## 145: How do you find near-duplicate documents with embeddings?

Compute pairwise cosine similarity on normalized vectors, or use an ANN index to find each document's nearest neighbours. Pairs above a threshold you tuned on labeled duplicates are candidates for removal. Keep the original and record the duplicate link, rather than deleting silently.

## 146: How do you cluster documents with embeddings?

Run a clustering algorithm such as k-means or HDBSCAN on the vectors, using cosine distance or normalized vectors. Some providers offer a clustering input type, which can help. Inspect the clusters with sample texts, because the cluster labels have no meaning on their own.

## 147: What is the difference between using an embeddings API for classification and training a classifier?

With an embedding model, you embed labeled examples and classify new text by nearest centroid or by a small classifier on the vectors. This needs fewer labels than fine-tuning, but accuracy depends on how well the vectors separate your classes. Compare with a plain classifier trained on the same labels before you commit.

## 148: How would you evaluate a Matryoshka truncation choice on a production index?

Build a shadow index at the candidate sizes, run the golden query set on each, and compare recall and latency. Keep the full-size vectors if the smaller size loses recall on the hard queries, even when the average looks fine. Document the chosen size and the reason.

## 149: What is the risk of changing the normalization step in a live system?

A change in normalization changes all scores, so the ranking and any fixed thresholds will shift. Old vectors and new vectors may not match in a mixed index. Plan the change as a re-index with a version flag, and test the golden set before the switch.

## 150: What would you tell a team that wants to pick an embeddings model for a new product?

Start with the data type, languages, volume and latency needs, then shortlist two or three models from different providers. Build a labeled test set from real queries, run each model at its candidate dimension and compare recall, cost and latency. Decide on the model with the test results, store its name and version with every vector and plan the re-embed path before launch.
