# Embedding Models Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers cover how embedding models work, how to choose and size one, and how to test and tune it for retrieval. Provider details (OpenAI, Voyage AI, Cohere, Google) and model names reflect the public docs as checked in December 2026. Open model examples cover common self-hosted options.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an embedding model?](#1-what-is-an-embedding-model)
- [2: What is an embedding vector?](#2-what-is-an-embedding-vector)
- [3: What is the dimension of an embedding?](#3-what-is-the-dimension-of-an-embedding)
- [4: What is semantic search?](#4-what-is-semantic-search)
- [5: What is cosine similarity?](#5-what-is-cosine-similarity)
- [6: What is the dot product and how is it different from cosine similarity?](#6-what-is-the-dot-product-and-how-is-it-different-from-cosine-similarity)
- [7: What does it mean to normalize a vector?](#7-what-does-it-mean-to-normalize-a-vector)
- [8: What is a bi-encoder?](#8-what-is-a-bi-encoder)
- [9: What is a cross-encoder?](#9-what-is-a-cross-encoder)
- [10: What is a sentence embedding?](#10-what-is-a-sentence-embedding)
- [11: What is a token and why does it matter for embeddings?](#11-what-is-a-token-and-why-does-it-matter-for-embeddings)
- [12: What is the context window of an embedding model?](#12-what-is-the-context-window-of-an-embedding-model)
- [13: What is the difference between an embedding model and a chat model?](#13-what-is-the-difference-between-an-embedding-model-and-a-chat-model)
- [14: What is an embedding API?](#14-what-is-an-embedding-api)
- [15: How do you create an embedding with the OpenAI API in Node.js?](#15-how-do-you-create-an-embedding-with-the-openai-api-in-nodejs)
- [16: What are the main OpenAI embedding models?](#16-what-are-the-main-openai-embedding-models)
- [17: What does the dimensions parameter do in OpenAI embeddings?](#17-what-does-the-dimensions-parameter-do-in-openai-embeddings)
- [18: Which provider sells Voyage AI embedding models?](#18-which-provider-sells-voyage-ai-embedding-models)
- [19: Which models does Cohere offer for embeddings?](#19-which-models-does-cohere-offer-for-embeddings)
- [20: Which Google models create text embeddings?](#20-which-google-models-create-text-embeddings)
- [21: What is an open-source embedding model?](#21-what-is-an-open-source-embedding-model)
- [22: How do you create an embedding with a local open model in Node.js?](#22-how-do-you-create-an-embedding-with-a-local-open-model-in-nodejs)
- [23: What is all-MiniLM-L6-v2?](#23-what-is-all-minilm-l6-v2)
- [24: What is BGE-M3?](#24-what-is-bge-m3)
- [25: What is the E5 model family?](#25-what-is-the-e5-model-family)
- [26: What is a vector store?](#26-what-is-a-vector-store)
- [27: What is the nearest neighbor search?](#27-what-is-the-nearest-neighbor-search)
- [28: Why do you embed documents and queries with the same model?](#28-why-do-you-embed-documents-and-queries-with-the-same-model)
- [29: What is chunking?](#29-what-is-chunking)
- [30: Why does chunk size matter for retrieval?](#30-why-does-chunk-size-matter-for-retrieval)
- [31: What is an embedding index?](#31-what-is-an-embedding-index)
- [32: What metadata should you store with each embedding?](#32-what-metadata-should-you-store-with-each-embedding)
- [33: What is hybrid search?](#33-what-is-hybrid-search)
- [34: What is reranking?](#34-what-is-reranking)
- [35: What is the cost of embeddings usually based on?](#35-what-is-the-cost-of-embeddings-usually-based-on)
- [36: How much storage does one embedding take?](#36-how-much-storage-does-one-embedding-take)
- [37: What is a float32 vector?](#37-what-is-a-float32-vector)
- [38: What does the input_type parameter do in Voyage and Cohere?](#38-what-does-the-input_type-parameter-do-in-voyage-and-cohere)
- [39: What is the task type parameter in Google embeddings?](#39-what-is-the-task-type-parameter-in-google-embeddings)
- [40: What does it mean when an embedding model is multilingual?](#40-what-does-it-mean-when-an-embedding-model-is-multilingual)
- [41: What is a batch embedding request?](#41-what-is-a-batch-embedding-request)
- [42: How do you embed many documents efficiently in Node.js?](#42-how-do-you-embed-many-documents-efficiently-in-nodejs)
- [43: What is the difference between a sparse and a dense embedding?](#43-what-is-the-difference-between-a-sparse-and-a-dense-embedding)
- [44: What is a multi-vector embedding?](#44-what-is-a-multi-vector-embedding)
- [45: Can an embedding model understand images?](#45-can-an-embedding-model-understand-images)
- [46: What is the difference between a text embedding and a code embedding?](#46-what-is-the-difference-between-a-text-embedding-and-a-code-embedding)
- [47: What does the word pooling mean in a model config?](#47-what-does-the-word-pooling-mean-in-a-model-config)
- [48: What is a vector index type like HNSW?](#48-what-is-a-vector-index-type-like-hnsw)
- [49: What is the recall of a vector search?](#49-what-is-the-recall-of-a-vector-search)
- [50: Why should you test an embedding model on your own data?](#50-why-should-you-test-an-embedding-model-on-your-own-data)

### Moderate Questions (51-100)

- [51: How do you choose between text-embedding-3-small and text-embedding-3-large?](#51-how-do-you-choose-between-text-embedding-3-small-and-text-embedding-3-large)
- [52: How do you call the Voyage embeddings endpoint in Node.js?](#52-how-do-you-call-the-voyage-embeddings-endpoint-in-nodejs)
- [53: What is the Voyage 4 shared embedding space?](#53-what-is-the-voyage-4-shared-embedding-space)
- [54: How do you pick the output dimension for voyage-4?](#54-how-do-you-pick-the-output-dimension-for-voyage-4)
- [55: How do you call the Cohere embed API in Node.js?](#55-how-do-you-call-the-cohere-embed-api-in-nodejs)
- [56: What output sizes does Cohere Embed v4 support?](#56-what-output-sizes-does-cohere-embed-v4-support)
- [57: What is Matryoshka Representation Learning?](#57-what-is-matryoshka-representation-learning)
- [58: How do you truncate a Matryoshka embedding correctly?](#58-how-do-you-truncate-a-matryoshka-embedding-correctly)
- [59: Which models use Matryoshka training?](#59-which-models-use-matryoshka-training)
- [60: How do you call the Gemini embedding API in Node.js?](#60-how-do-you-call-the-gemini-embedding-api-in-nodejs)
- [61: Why does Google recommend specific output sizes for gemini-embedding-001?](#61-why-does-google-recommend-specific-output-sizes-for-gemini-embedding-001)
- [62: What is scalar quantization of embeddings?](#62-what-is-scalar-quantization-of-embeddings)
- [63: What is binary quantization of embeddings?](#63-what-is-binary-quantization-of-embeddings)
- [64: What is the rescoring pattern with quantized vectors?](#64-what-is-the-rescoring-pattern-with-quantized-vectors)
- [65: How do you request int8 embeddings from the Voyage API?](#65-how-do-you-request-int8-embeddings-from-the-voyage-api)
- [66: What is the quality trade-off of quantization?](#66-what-is-the-quality-trade-off-of-quantization)
- [67: What is the difference between a dimension cut and quantization?](#67-what-is-the-difference-between-a-dimension-cut-and-quantization)
- [68: How do you decide if a multilingual model is needed?](#68-how-do-you-decide-if-a-multilingual-model-is-needed)
- [69: How do multilingual models handle cross-language search?](#69-how-do-multilingual-models-handle-cross-language-search)
- [70: What is the difference between a model's English and multilingual benchmarks?](#70-what-is-the-difference-between-a-models-english-and-multilingual-benchmarks)
- [71: What is MTEB?](#71-what-is-mteb)
- [72: What does an MTEB retrieval score measure?](#72-what-does-an-mteb-retrieval-score-measure)
- [73: Why can an MTEB average score be misleading for RAG?](#73-why-can-an-mteb-average-score-be-misleading-for-rag)
- [74: How do you run a model comparison on your own data?](#74-how-do-you-run-a-model-comparison-on-your-own-data)
- [75: What is recall at k in embedding evaluation?](#75-what-is-recall-at-k-in-embedding-evaluation)
- [76: What is mean reciprocal rank?](#76-what-is-mean-reciprocal-rank)
- [77: What is the nDCG metric?](#77-what-is-the-ndcg-metric)
- [78: How do you handle queries and documents with different length profiles?](#78-how-do-you-handle-queries-and-documents-with-different-length-profiles)
- [79: What is an instruction-tuned embedding model?](#79-what-is-an-instruction-tuned-embedding-model)
- [80: What is the difference between symmetric and asymmetric search?](#80-what-is-the-difference-between-symmetric-and-asymmetric-search)
- [81: How do you pick the right distance metric for a vector store?](#81-how-do-you-pick-the-right-distance-metric-for-a-vector-store)
- [82: What happens if you store unnormalized vectors and use dot product?](#82-what-happens-if-you-store-unnormalized-vectors-and-use-dot-product)
- [83: How do you keep embeddings in sync when source documents change?](#83-how-do-you-keep-embeddings-in-sync-when-source-documents-change)
- [84: What is a model migration in embedding systems?](#84-what-is-a-model-migration-in-embedding-systems)
- [85: Why is a shared embedding space useful during migration?](#85-why-is-a-shared-embedding-space-useful-during-migration)
- [86: How do you store embeddings in PostgreSQL with pgvector?](#86-how-do-you-store-embeddings-in-postgresql-with-pgvector)
- [87: How do you run a nearest neighbor query in pgvector from Node.js?](#87-how-do-you-run-a-nearest-neighbor-query-in-pgvector-from-nodejs)
- [88: What is the dimension limit in pgvector indexes?](#88-what-is-the-dimension-limit-in-pgvector-indexes)
- [89: How do you run embeddings locally with Ollama in Node.js?](#89-how-do-you-run-embeddings-locally-with-ollama-in-nodejs)
- [90: What is nomic-embed-text?](#90-what-is-nomic-embed-text)
- [91: Why do some open models need prefixes?](#91-why-do-some-open-models-need-prefixes)
- [92: How do you size an embedding model for a RAG app that uses a 4 GB server?](#92-how-do-you-size-an-embedding-model-for-a-rag-app-that-uses-a-4-gb-server)
- [93: What affects embedding latency?](#93-what-affects-embedding-latency)
- [94: How should you cache embeddings?](#94-how-should-you-cache-embeddings)
- [95: What is the role of a tokenizer in embedding quality?](#95-what-is-the-role-of-a-tokenizer-in-embedding-quality)
- [96: How do you count tokens before embedding a document?](#96-how-do-you-count-tokens-before-embedding-a-document)
- [97: What is a sentence splitter and why does it matter for chunking?](#97-what-is-a-sentence-splitter-and-why-does-it-matter-for-chunking)
- [98: What is contextual chunking?](#98-what-is-contextual-chunking)
- [99: What is late chunking?](#99-what-is-late-chunking)
- [100: How do you choose an embedding model for a small team with limited budget?](#100-how-do-you-choose-an-embedding-model-for-a-small-team-with-limited-budget)

### Advanced Questions (101-150)

- [101: How does a transformer encoder produce an embedding?](#101-how-does-a-transformer-encoder-produce-an-embedding)
- [102: How are embedding models trained?](#102-how-are-embedding-models-trained)
- [103: What is the InfoNCE loss?](#103-what-is-the-infonce-loss)
- [104: Why do larger batch sizes help contrastive training?](#104-why-do-larger-batch-sizes-help-contrastive-training)
- [105: What are hard negatives?](#105-what-are-hard-negatives)
- [106: How do you mine hard negatives?](#106-how-do-you-mine-hard-negatives)
- [107: How do you fine-tune an open embedding model in Node.js?](#107-how-do-you-fine-tune-an-open-embedding-model-in-nodejs)
- [108: When should you fine-tune an embedding model instead of using a general one?](#108-when-should-you-fine-tune-an-embedding-model-instead-of-using-a-general-one)
- [109: What is domain adaptation for embeddings?](#109-what-is-domain-adaptation-for-embeddings)
- [110: What are the risks of fine-tuning an embedding model?](#110-what-are-the-risks-of-fine-tuning-an-embedding-model)
- [111: How do you evaluate a fine-tuned model without fooling yourself?](#111-how-do-you-evaluate-a-fine-tuned-model-without-fooling-yourself)
- [112: What is an adapter in embedding fine-tuning?](#112-what-is-an-adapter-in-embedding-fine-tuning)
- [113: How does the embedding space affect the vector database choice?](#113-how-does-the-embedding-space-affect-the-vector-database-choice)
- [114: How do filters interact with approximate vector search?](#114-how-do-filters-interact-with-approximate-vector-search)
- [115: What is the curse of dimensionality for embeddings?](#115-what-is-the-curse-of-dimensionality-for-embeddings)
- [116: How do you pick an index build setting for HNSW?](#116-how-do-you-pick-an-index-build-setting-for-hnsw)
- [117: What is the trade-off between recall and latency in ANN search?](#117-what-is-the-trade-off-between-recall-and-latency-in-ann-search)
- [118: How do you monitor embedding quality in production?](#118-how-do-you-monitor-embedding-quality-in-production)
- [119: What is drift in embedding systems?](#119-what-is-drift-in-embedding-systems)
- [120: How does a provider model update affect your system?](#120-how-does-a-provider-model-update-affect-your-system)
- [121: What is the role of the embedding model in a RAG pipeline's error budget?](#121-what-is-the-role-of-the-embedding-model-in-a-rag-pipelines-error-budget)
- [122: How do you combine multiple embedding models in one system?](#122-how-do-you-combine-multiple-embedding-models-in-one-system)
- [123: What is reciprocal rank fusion?](#123-what-is-reciprocal-rank-fusion)
- [124: Why do cosine scores from different models not compare directly?](#124-why-do-cosine-scores-from-different-models-not-compare-directly)
- [125: What is the effect of text length on cosine scores?](#125-what-is-the-effect-of-text-length-on-cosine-scores)
- [126: How does a bi-encoder's limitation affect retrieval of negations?](#126-how-does-a-bi-encoders-limitation-affect-retrieval-of-negations)
- [127: How do you handle numbers, IDs and product codes in embedding search?](#127-how-do-you-handle-numbers-ids-and-product-codes-in-embedding-search)
- [128: What is a Matryoshka retrieval cascade?](#128-what-is-a-matryoshka-retrieval-cascade)
- [129: What is the memory cost of an HNSW index?](#129-what-is-the-memory-cost-of-an-hnsw-index)
- [130: How does quantization interact with HNSW graph quality?](#130-how-does-quantization-interact-with-hnsw-graph-quality)
- [131: How should you choose the dimension for a new model under a fixed storage budget?](#131-how-should-you-choose-the-dimension-for-a-new-model-under-a-fixed-storage-budget)
- [132: What does it mean that an embedding model is anisotropic?](#132-what-does-it-mean-that-an-embedding-model-is-anisotropic)
- [133: How do you set a similarity threshold safely?](#133-how-do-you-set-a-similarity-threshold-safely)
- [134: What is the role of an embedding model in a privacy-sensitive system?](#134-what-is-the-role-of-an-embedding-model-in-a-privacy-sensitive-system)
- [135: How do you secure an embedding service?](#135-how-do-you-secure-an-embedding-service)
- [136: Can you reverse an embedding back into the original text?](#136-can-you-reverse-an-embedding-back-into-the-original-text)
- [137: What is the cost of a re-embedding migration at scale?](#137-what-is-the-cost-of-a-re-embedding-migration-at-scale)
- [138: How do you design an index that supports two models during a migration?](#138-how-do-you-design-an-index-that-supports-two-models-during-a-migration)
- [139: Why do you store the model version and not just the model name?](#139-why-do-you-store-the-model-version-and-not-just-the-model-name)
- [140: How do you evaluate retrieval quality for a multilingual RAG system?](#140-how-do-you-evaluate-retrieval-quality-for-a-multilingual-rag-system)
- [141: What are the trade-offs between a hosted API and a self-hosted model?](#141-what-are-the-trade-offs-between-a-hosted-api-and-a-self-hosted-model)
- [142: How do you benchmark throughput for a self-hosted embedding model?](#142-how-do-you-benchmark-throughput-for-a-self-hosted-embedding-model)
- [143: What is the difference between a bi-encoder and a late-interaction model in cost?](#143-what-is-the-difference-between-a-bi-encoder-and-a-late-interaction-model-in-cost)
- [144: How do you combine embedding search with a structured filter in a SQL database?](#144-how-do-you-combine-embedding-search-with-a-structured-filter-in-a-sql-database)
- [145: What is the failure mode when the embedding service is down?](#145-what-is-the-failure-mode-when-the-embedding-service-is-down)
- [146: How do you test an embedding change in CI?](#146-how-do-you-test-an-embedding-change-in-ci)
- [147: What is a golden set and how is it used with embeddings?](#147-what-is-a-golden-set-and-how-is-it-used-with-embeddings)
- [148: How would you choose an embedding setup for a legal document search product?](#148-how-would-you-choose-an-embedding-setup-for-a-legal-document-search-product)
- [149: How would you choose an embedding setup for a multilingual help center?](#149-how-would-you-choose-an-embedding-setup-for-a-multilingual-help-center)
- [150: What would you do if embedding quality dropped after a provider update?](#150-what-would-you-do-if-embedding-quality-dropped-after-a-provider-update)

---

# Easy Questions (1-50)

## 1: What is an embedding model?

An embedding model turns a piece of input (usually text) into a list of numbers, called a vector. Texts with similar meaning end up with vectors that point in similar directions, so you can compare them with math instead of exact word matching. The output is a fixed-length array, for example 1536 numbers, no matter how long the input is.

## 2: What is an embedding vector?

An embedding vector is the array of floating point numbers that an embedding model returns for one input. Each position in the array is not a human-readable feature. Only the overall pattern of values carries meaning, and you compare it against other vectors to measure how related two inputs are.

## 3: What is the dimension of an embedding?

The dimension is the number of values in one vector. A model that returns 1536 numbers per input produces 1536-dimensional embeddings. Higher dimensions can hold more detail, but they also use more storage and make search slower.

## 4: What is semantic search?

Semantic search finds items by meaning instead of by exact keywords. You embed the documents once, embed the user's query at search time, and return the documents whose vectors are closest to the query vector. A search for "how do I cancel my plan" can match a document titled "ending a subscription" even though the words differ.

## 5: What is cosine similarity?

Cosine similarity measures the angle between two vectors. A value of 1 means they point the same way, 0 means they are unrelated, and -1 means they point in opposite directions. It ignores vector length, so it works well when you only care about direction, which is the usual case for text embeddings.

## 6: What is the dot product and how is it different from cosine similarity?

The dot product multiplies matching values and adds the results. It depends on both direction and length. Cosine similarity is the dot product after both vectors are normalized to length 1. If your vectors are already normalized, the two give the same ranking, and the dot product is a little faster to compute.

## 7: What does it mean to normalize a vector?

Normalizing a vector means dividing every value by the vector's length (its L2 norm) so the length becomes 1. Many providers return normalized vectors already. Normalizing makes cosine similarity and dot product agree, and it makes distance-based search behave consistently.

```javascript
function normalize(vec) {
  const norm = Math.sqrt(vec.reduce((sum, x) => sum + x * x, 0));
  return vec.map((x) => x / norm);
}

console.log(normalize([3, 4])); // [0.6, 0.8]
```

## 8: What is a bi-encoder?

A bi-encoder encodes the query and the document separately into two vectors, and then compares them with a similarity function. Because the document vectors can be computed ahead of time and stored, a bi-encoder can search millions of documents quickly. Most embedding models for retrieval are bi-encoders.

## 9: What is a cross-encoder?

A cross-encoder reads the query and the document together in one model pass and outputs a relevance score. It is more accurate than a bi-encoder, but it cannot pre-compute document vectors, so it is too slow to search a whole corpus. Teams usually use it as a reranker over the top 20 to 100 results from an embedding search.

## 10: What is a sentence embedding?

A sentence embedding is a single vector that represents a whole sentence or paragraph. Models produce it by pooling the token-level outputs, most often with mean pooling or the vector of a special start token. Sentence embeddings are what you use for search and clustering.

## 11: What is a token and why does it matter for embeddings?

A token is a small piece of text, such as a word, part of a word or punctuation, that the model reads as one unit. Embedding models have a maximum input size measured in tokens. Text longer than that limit is cut off or rejected, so you need to split long documents before embedding them.

## 12: What is the context window of an embedding model?

The context window, or maximum input length, is the largest number of tokens the model accepts in one input. OpenAI's text-embedding-3 models accept up to 8,191 tokens. Voyage 4 models accept up to 32,000 tokens. Older models such as all-MiniLM-L6-v2 accept only 256 word pieces, so long text must be chunked first.

## 13: What is the difference between an embedding model and a chat model?

An embedding model outputs a vector and does not generate text. A chat model generates text one token at a time. You cannot ask an embedding model a question and get an answer back. You use embeddings to find relevant text, and then you pass that text to a chat model if you want an answer.

## 14: What is an embedding API?

An embedding API is a web endpoint that accepts text and returns vectors. You send a model name and an array of input strings, and the service responds with one vector per input. Providers bill by the number of input tokens, and they usually allow batches of inputs in one request.

## 15: How do you create an embedding with the OpenAI API in Node.js?

Install the official SDK, then call the embeddings endpoint with a model name and your input. The response has a data array, and each item has an embedding field.

```javascript
import OpenAI from "openai";

const client = new OpenAI(); // reads OPENAI_API_KEY from the environment

const response = await client.embeddings.create({
  model: "text-embedding-3-small",
  input: "How do I reset my password?",
});

const vector = response.data[0].embedding;
console.log(vector.length); // 1536
```

## 16: What are the main OpenAI embedding models?

OpenAI offers text-embedding-3-small, which returns 1536 dimensions by default, and text-embedding-3-large, which returns 3072 dimensions by default. Both are cheaper and better than the older text-embedding-ada-002 model, which still works but is no longer the recommended choice for new projects.

## 17: What does the dimensions parameter do in OpenAI embeddings?

The dimensions parameter asks the API to return a shorter vector. It works only with text-embedding-3 and later models. For example, passing dimensions: 1024 to text-embedding-3-large returns a 1024-value vector. OpenAI's guide says this keeps most of the useful meaning while saving storage.

## 18: Which provider sells Voyage AI embedding models?

Voyage AI is a company that makes text embedding models for search and retrieval. It has its own API at api.voyageai.com and is also available through MongoDB, Azure, AWS Marketplace and other cloud platforms. Its newest family as of late 2026 is the Voyage 4 series.

## 19: Which models does Cohere offer for embeddings?

Cohere's latest general text embedding model is Embed v4 (embed-v4.0). It accepts text and images and supports several output sizes and compressed number formats. Cohere also has older models such as embed-english-v3.0 and embed-multilingual-v3.0, which are still in use.

## 20: Which Google models create text embeddings?

Google's main text embedding model in the Gemini API and Vertex AI is gemini-embedding-001. It returns 3072 dimensions by default and lets you choose a smaller size with the output dimensionality setting. Vertex AI also lists older text embedding models, so check the current model list before you pick one.

## 21: What is an open-source embedding model?

An open-source (or open-weight) embedding model has public weights that you can download and run on your own hardware. Examples include BGE-M3, nomic-embed-text, all-MiniLM-L6-v2, E5 models, and Qwen3-Embedding. Running them yourself removes per-token API costs, but you must manage the hardware and updates.

## 22: How do you create an embedding with a local open model in Node.js?

You can use Transformers.js, which runs Hugging Face models in Node.js. The pipeline returns a tensor, and you pass the pooling and normalize options to get a normalized sentence vector.

```javascript
import { pipeline } from "@huggingface/transformers";

const extractor = await pipeline(
  "feature-extraction",
  "Xenova/all-MiniLM-L6-v2",
);

const output = await extractor("Reset your password from the settings page", {
  pooling: "mean",
  normalize: true,
});

const vector = Array.from(output.data);
console.log(vector.length); // 384
```

## 23: What is all-MiniLM-L6-v2?

It is a small, fast sentence embedding model with 384 dimensions and a short input limit of 256 word pieces. It is popular for prototypes, tests and low-cost local search. Its quality is lower than newer models on hard retrieval benchmarks, so it is a good starting point but not always the final choice.

## 24: What is BGE-M3?

BGE-M3 is an open model from BAAI that supports more than 100 languages and inputs up to 8,192 tokens. It produces dense vectors with 1024 dimensions, and it can also produce sparse and multi-vector outputs from the same model. It is a common self-hosted choice for multilingual search.

## 25: What is the E5 model family?

E5 is a family of open embedding models from Microsoft. Many E5 models expect a text prefix: "query: " for search queries and "passage: " for documents. Skipping the prefix usually lowers the quality, so read the model card before you use it.

## 26: What is a vector store?

A vector store is a database built to save vectors and find the nearest ones quickly. It keeps an index, such as HNSW, so it does not have to compare the query with every stored vector. Examples include pgvector for PostgreSQL, Qdrant, Pinecone, Weaviate and Elasticsearch.

## 27: What is the nearest neighbor search?

Nearest neighbor search finds the stored vectors that are closest to a query vector. An exact search compares the query with every vector and is slow for large sets. Approximate nearest neighbor (ANN) search uses an index to find close matches much faster, and it may miss a few true nearest results.

## 28: Why do you embed documents and queries with the same model?

Vectors from different models live in different spaces, so their distances mean nothing when compared. A document embedded with one model and a query embedded with another will give random-looking scores. You must use the same model, and the same version of it, for both sides of the search.

## 29: What is chunking?

Chunking is splitting a long document into smaller pieces before embedding. Each chunk gets its own vector. Smaller chunks give more precise matches, but they can lose surrounding context. Common chunk sizes are between 200 and 800 tokens, with a small overlap between neighbors.

## 30: Why does chunk size matter for retrieval?

A chunk that is too large mixes several topics, so its vector is an average of them and matches none of them well. A chunk that is too small lacks the context to answer a question. Testing a few chunk sizes on real queries is the only reliable way to pick one.

## 31: What is an embedding index?

An embedding index is the stored set of vectors plus the data structure that makes searching them fast. Along with each vector, you store an ID, the original text or a pointer to it, and any metadata, such as the source URL or the date.

## 32: What metadata should you store with each embedding?

Store the chunk text or its ID, the source document ID, the chunk position, the embedding model name and version, the dimension count, and any fields you want to filter on, such as language, tenant or date. The model name is important, because you will need it when you change models later.

## 33: What is hybrid search?

Hybrid search combines keyword search, usually BM25, with vector search. Keyword search finds exact terms like product codes or names, and vector search finds paraphrases. The two result lists are merged, often with reciprocal rank fusion.

## 34: What is reranking?

Reranking takes the top results from a first search, such as 50 chunks from an embedding search, and scores them again with a more accurate model, usually a cross-encoder. Only the best few reranked results go to the language model. Reranking often improves answer quality more than changing the embedding model.

## 35: What is the cost of embeddings usually based on?

Hosted providers charge by the number of input tokens you send. Embedding is usually much cheaper than generation. The bigger cost in many systems is the storage and the search compute for the vectors, which grows with the number of vectors and their dimension.

## 36: How much storage does one embedding take?

A 1536-dimension vector stored as 32-bit floats takes 1536 times 4 bytes, which is 6,144 bytes or about 6 KB. One million such vectors take about 6 GB before the index overhead. This is why dimension and quantization choices matter at scale.

## 37: What is a float32 vector?

A float32 vector stores each number as a 32-bit floating point value. It is the default format for most embedding APIs and libraries. It is accurate, but it is the largest format, so other formats such as int8 or binary are used to save space.

## 38: What does the input_type parameter do in Voyage and Cohere?

Both Voyage and Cohere let you tell the model whether the input is a search query or a document. The model then encodes the two sides in a way that suits retrieval. For Voyage you pass input_type set to "query" or "document". For Cohere, the values are "search_query" and "search_document". Using the right value usually improves results.

## 39: What is the task type parameter in Google embeddings?

Google's embedding API accepts a task type that describes how the text will be used. Common values include RETRIEVAL_QUERY, RETRIEVAL_DOCUMENT, SEMANTIC_SIMILARITY and CLASSIFICATION. Choosing the right task type helps the model shape the vectors for that use.

## 40: What does it mean when an embedding model is multilingual?

A multilingual model maps text from many languages into one shared vector space. A query in Spanish can then find a relevant document written in English. Quality still varies by language, so test each language you need, especially low-resource ones.

## 41: What is a batch embedding request?

A batch request sends many inputs in one API call. It reduces request overhead and speeds up indexing. Each provider sets a maximum number of inputs and tokens per request, so check the limits and split large jobs into batches of that size.

## 42: How do you embed many documents efficiently in Node.js?

Split the inputs into groups that fit the provider's limits, send each group in one call, and retry on rate limit errors. The example below sends 100 chunks per request.

```javascript
import OpenAI from "openai";

const client = new OpenAI();

function chunkArray(items, size) {
  const groups = [];
  for (let i = 0; i < items.length; i += size) {
    groups.push(items.slice(i, i + size));
  }
  return groups;
}

export async function embedAll(texts) {
  const vectors = [];
  for (const group of chunkArray(texts, 100)) {
    const res = await client.embeddings.create({
      model: "text-embedding-3-small",
      input: group,
    });
    vectors.push(...res.data.map((item) => item.embedding));
  }
  return vectors;
}
```

## 43: What is the difference between a sparse and a dense embedding?

A dense embedding has a value for every dimension, and most values are non-zero. It captures meaning across the whole vector. A sparse embedding has mostly zero values, with weights on a small set of terms, like a keyword model such as SPLADE. Dense is used for semantic search, and sparse is often used alongside it in hybrid search.

## 44: What is a multi-vector embedding?

A multi-vector model produces one vector per token instead of one vector per text. ColBERT is the best-known example. Matching scores each query token against the document tokens and adds the best matches. It is more accurate than a single vector, but it needs much more storage.

## 45: Can an embedding model understand images?

Some embedding models are multimodal, which means they map images and text into one shared space. Cohere Embed v4 accepts images and text, and CLIP-style models do the same. Text-only models cannot compare images with text, so a multimodal model is needed for that.

## 46: What is the difference between a text embedding and a code embedding?

A code embedding model is trained on source code and documentation, so it understands function names, syntax and API usage better than a general text model. Voyage offers a code-specific model, voyage-code-4. You can use a general model for simple code search, but a code model usually does better on code retrieval.

## 47: What does the word pooling mean in a model config?

Pooling is the step that turns many token vectors into one sentence vector. Mean pooling averages all token vectors. CLS pooling uses the vector of the first special token. The model card says which pooling to use, and using the wrong one lowers quality without any error.

## 48: What is a vector index type like HNSW?

HNSW (Hierarchical Navigable Small World) is a graph-based index for approximate nearest neighbor search. It builds layered links between vectors, so a search jumps quickly toward the closest ones. It is fast and accurate, but it uses more memory than simpler indexes.

## 49: What is the recall of a vector search?

Recall is the share of the true nearest neighbors that the search actually returns. If an exact search finds 10 matches and the approximate search returns 9 of them, recall is 90 percent. Approximate indexes trade some recall for speed, and you can raise it with index settings.

## 50: Why should you test an embedding model on your own data?

Public benchmarks use their own datasets, languages and query styles, so a model that ranks high on them may do poorly on your support tickets or your legal documents. Build a small set of real queries with known correct documents and measure how often the right document appears in the top results. This beats any leaderboard for your decision.

# Moderate Questions (51-100)

## 51: How do you choose between text-embedding-3-small and text-embedding-3-large?

Start with the smaller model, because it costs about a fifth as much per token and produces smaller vectors. Measure recall on your own queries. Move to the large model only if the gain on your data justifies the higher storage and search cost. For many FAQ and support search workloads, the small model is enough.

## 52: How do you call the Voyage embeddings endpoint in Node.js?

Send a POST request to the embeddings endpoint with your API key, the model name, the input array and the input_type. The response contains a data array with an embedding for each input.

```javascript
const response = await fetch("https://api.voyageai.com/v1/embeddings", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.VOYAGE_API_KEY}`,
  },
  body: JSON.stringify({
    input: ["How do I reset my password?"],
    model: "voyage-4",
    input_type: "query",
  }),
});

const { data } = await response.json();
console.log(data[0].embedding.length); // 1024 by default
```

## 53: What is the Voyage 4 shared embedding space?

Voyage says the Voyage 4 models share one embedding space. You can index documents with a large model and send queries through a smaller one, and the results stay comparable, so you do not need to re-index when you switch between them. This is useful for trading cost against quality per request.

## 54: How do you pick the output dimension for voyage-4?

Voyage 4 models accept an output_dimension field with values such as 256, 512, 1024 and 2048. Pick the smallest size that keeps your recall target. Smaller vectors cut storage and speed up search, while larger ones keep more detail for hard queries.

## 55: How do you call the Cohere embed API in Node.js?

Use the Cohere SDK or send a request to the embed endpoint. Set the model to embed-v4.0, pass the input_type and ask for the embedding types you need. The example asks for float vectors.

```javascript
import { CohereClient } from "cohere-ai";

const cohere = new CohereClient({ token: process.env.COHERE_API_KEY });

const response = await cohere.v2.embed({
  model: "embed-v4.0",
  inputType: "search_document",
  embeddingTypes: ["float"],
  texts: ["Refunds are issued within 5 business days."],
});

console.log(response.embeddings.float[0].length); // 1536 by default
```

## 56: What output sizes does Cohere Embed v4 support?

Embed v4 is trained with Matryoshka learning and supports output sizes of 256, 512, 1024 and 1536. The default is 1536. You can cut the vector to a smaller size in the request, and the shorter vector still carries most of the meaning.

## 57: What is Matryoshka Representation Learning?

Matryoshka Representation Learning (MRL) trains a model so that the first part of its vector is a useful embedding by itself. The first 64 values hold the most important information, the first 256 hold more, and so on, like nested dolls. You can truncate the vector to any trained size and still get decent results.

## 58: How do you truncate a Matryoshka embedding correctly?

Take the first N values, then normalize the result again. Truncation without renormalizing changes the vector length, which breaks cosine comparisons if the stored vectors and the query vectors are not treated the same way.

```javascript
function truncateAndNormalize(vec, dims) {
  const cut = vec.slice(0, dims);
  const norm = Math.sqrt(cut.reduce((sum, x) => sum + x * x, 0));
  return cut.map((x) => x / norm);
}
```

## 59: Which models use Matryoshka training?

Several recent models support it, including OpenAI's text-embedding-3 family (through the dimensions parameter), Voyage 4, Cohere Embed v4, Google's gemini-embedding-001 and nomic-embed-text-v1.5. A model that does not say it uses Matryoshka training may lose a lot of quality when you cut its vectors, so test before you truncate.

## 60: How do you call the Gemini embedding API in Node.js?

Use the official @google/genai package. Call embedContent with the model name, the text and a config that sets the output size and the task type.

```javascript
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

const result = await ai.models.embedContent({
  model: "gemini-embedding-001",
  contents: "How do I reset my password?",
  config: {
    taskType: "RETRIEVAL_QUERY",
    outputDimensionality: 768,
  },
});

console.log(result.embeddings[0].values.length); // 768
```

## 61: Why does Google recommend specific output sizes for gemini-embedding-001?

Google documents 768, 1536 and 3072 as the sizes it tested, and it says the quality holds up well at those points. Sizes in between can work, but the tested ones are the safe choice. Check the current model card before you settle on a size.

## 62: What is scalar quantization of embeddings?

Scalar quantization stores each float as a smaller number, most often int8, which uses 1 byte per dimension. That is a 4x size reduction from float32. Providers such as Voyage and Cohere can return int8 or uint8 output directly, and vector databases can also quantize stored vectors.

## 63: What is binary quantization of embeddings?

Binary quantization keeps only one bit per dimension, usually the sign of each value. It cuts the size by 32 times compared with float32. Because it loses a lot of detail, teams search with the binary vectors first, then rescore the top results with the full-precision vectors.

## 64: What is the rescoring pattern with quantized vectors?

You run a fast search over the compressed vectors to get a candidate list, often 100 to 500 items. Then you compute exact similarity with the full-precision vectors for those candidates and return the top few. You keep most of the accuracy and most of the speed.

## 65: How do you request int8 embeddings from the Voyage API?

Set the output_dtype field to int8 in the request. The response returns integer arrays, and you must pass them through a matching int8 distance function in your vector store. Check that your store supports int8 before you choose this format.

## 66: What is the quality trade-off of quantization?

Int8 usually keeps most of the retrieval quality, often within about one point on a benchmark. Binary causes a larger drop, especially with short vectors, and it works best with high-dimension models and rescoring. You should measure recall on your data at each setting rather than assume.

## 67: What is the difference between a dimension cut and quantization?

Cutting dimensions removes values from the vector. Quantization keeps every value but stores each one with fewer bits. They can be combined: for example, a 1024-dimension vector stored as int8 takes 1 KB, compared with 4 KB for float32 at 1024 dimensions.

## 68: How do you decide if a multilingual model is needed?

Check the languages of your users and your content. If queries and documents are in one language, a monolingual model is often better for that language. If you mix languages, or if a user may search in one language and read results in another, use a multilingual model and test each language pair.

## 69: How do multilingual models handle cross-language search?

They put text from different languages into one shared space, so a query in German can match an English document with the same meaning. The match quality is usually lower than same-language matching, so measure it with real cross-language queries.

## 70: What is the difference between a model's English and multilingual benchmarks?

English benchmarks test documents and queries written in English, while multilingual benchmarks test many languages and sometimes cross-language pairs. A model can rank high on the English board and lower on the multilingual board. Always check the board that matches your language mix.

## 71: What is MTEB?

MTEB, the Massive Text Embedding Benchmark, is a public collection of tasks that measure embedding quality. The tasks cover retrieval, classification, clustering, reranking, semantic similarity and more. A leaderboard ranks models by their average score, and Hugging Face hosts it.

## 72: What does an MTEB retrieval score measure?

The retrieval tasks in MTEB measure how well the model ranks relevant documents for a query, using a metric called nDCG@10. A higher value means the right documents appear near the top. This is closest to what a RAG system needs, but it still uses public datasets, not your own content.

## 73: Why can an MTEB average score be misleading for RAG?

The average mixes many task types, such as clustering and classification, that do not match retrieval. A model with a high average can still do poorly on your domain. Look at the retrieval score, the language subset and the dataset closest to your content.

## 74: How do you run a model comparison on your own data?

Collect a set of real user queries, and for each one mark the documents that should be returned. Embed the documents with each candidate model, run the same queries, and compare recall at 5 or 10. Use the same chunks, the same chunk size and the same index settings for every candidate, so the model is the only variable.

## 75: What is recall at k in embedding evaluation?

Recall at k is the share of queries for which a correct document appears in the top k results. Recall at 5 and recall at 10 are common choices. Pick k based on how many chunks you send to the language model.

## 76: What is mean reciprocal rank?

Mean reciprocal rank (MRR) scores each query by 1 divided by the rank of the first correct result, then averages over all queries. It rewards putting the right answer near the top. It is useful when one correct document is enough to answer the question.

## 77: What is the nDCG metric?

nDCG (normalized discounted cumulative gain) scores a ranked list when there can be several relevant results with different levels of relevance. It gives more credit to relevant results near the top and is normalized so a perfect ranking scores 1. MTEB uses nDCG@10 for its retrieval tasks.

## 78: How do you handle queries and documents with different length profiles?

Short queries and long documents do not always match well with one model. Some models use a query prefix or an input type to handle this. Test with real query lengths and consider a separate instruction for queries, as in the E5 and Qwen3 families.

## 79: What is an instruction-tuned embedding model?

An instruction-tuned embedding model accepts a short task description along with the text, such as "Given a question, retrieve the passage that answers it." The model adapts its output to that task. Qwen3-Embedding supports this style of input, and you add the instruction to the query side only.

## 80: What is the difference between symmetric and asymmetric search?

In symmetric search, the query and the document are the same kind of text, like finding similar questions. In asymmetric search, a short query looks for a longer passage that answers it. Retrieval for RAG is asymmetric, so use models and input types that support asymmetric encoding.

## 81: How do you pick the right distance metric for a vector store?

Use the metric the model was trained with. Most text models are trained for cosine similarity. If the vectors are normalized, cosine and dot product give the same order, so you can use the faster dot product. Euclidean distance is used by some models and is fine when vectors are normalized.

## 82: What happens if you store unnormalized vectors and use dot product?

Longer vectors get higher scores even when they point in a different direction, so the ranking can be wrong. If the provider does not return normalized vectors, normalize them before you store them, or use cosine distance in the vector store.

## 83: How do you keep embeddings in sync when source documents change?

Track a content hash for each chunk. When a document changes, re-chunk it, compare hashes, re-embed only the chunks that changed, and delete the vectors for removed chunks. Without this, search returns outdated text and the index grows with stale entries.

## 84: What is a model migration in embedding systems?

A model migration is switching to a new embedding model. Vectors from the old and new models cannot be compared, so you must re-embed the full corpus. Plan for a time when old and new indexes both serve traffic, then switch over once the new index is verified.

## 85: Why is a shared embedding space useful during migration?

If the new model shares a space with the old one, you can often switch the query side first and keep the stored vectors. Voyage 4 is built this way for some model pairs. It reduces the time spent re-indexing, but you must still check recall before you rely on it.

## 86: How do you store embeddings in PostgreSQL with pgvector?

Enable the vector extension, create a table with a vector column whose size matches your model, and add an HNSW index. The dimension is fixed in the column type, so changing the model means a new column or a new table.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE chunks (
  id bigserial PRIMARY KEY,
  content text NOT NULL,
  embedding vector(1536) NOT NULL
);

CREATE INDEX chunks_embedding_idx
  ON chunks USING hnsw (embedding vector_cosine_ops);
```

## 87: How do you run a nearest neighbor query in pgvector from Node.js?

Pass the query vector as a string literal and order by the distance operator. The cosine distance operator is <=>, and smaller values mean closer matches.

```javascript
import pg from "pg";

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

export async function searchChunks(queryVector, limit = 5) {
  const literal = `[${queryVector.join(",")}]`;
  const { rows } = await pool.query(
    `SELECT id, content, 1 - (embedding <=> $1) AS score
     FROM chunks
     ORDER BY embedding <=> $1
     LIMIT $2`,
    [literal, limit],
  );
  return rows;
}
```

## 88: What is the dimension limit in pgvector indexes?

pgvector's vector type has an upper limit for HNSW indexes, so very large models may need the halfvec type or a reduced dimension. Check the current pgvector docs for the exact limits, because they change between releases.

## 89: How do you run embeddings locally with Ollama in Node.js?

Ollama serves embedding models through a local HTTP API. Pull the model once, then send text to the /api/embed endpoint. It returns an array of vectors, one per input.

```javascript
const res = await fetch("http://localhost:11434/api/embed", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "nomic-embed-text",
    input: ["How do I reset my password?"],
  }),
});

const { embeddings } = await res.json();
console.log(embeddings[0].length); // 768
```

## 90: What is nomic-embed-text?

nomic-embed-text is an open model with 768 dimensions and a long context of about 8,192 tokens. Version 1.5 supports Matryoshka sizes, so you can shorten its vectors. It uses task prefixes such as "search_query: " and "search_document: ", and leaving them out lowers quality.

## 91: Why do some open models need prefixes?

Models like E5 and nomic-embed-text were trained with prefixes that mark the input as a query or a document. The prefix is part of the training format. If you skip it, the model sees a different kind of input than it learned from and the scores drop.

## 92: How do you size an embedding model for a RAG app that uses a 4 GB server?

Pick a model with a small footprint, such as a 384 or 768 dimension model with fewer than 500 million parameters. Use int8 or binary storage, keep the batch size small, and measure memory during indexing and query time. Hosted APIs avoid this sizing work but add per-token costs and network latency.

## 93: What affects embedding latency?

The model size, the input length, the batch size and the network round trip all matter. For hosted APIs, the round trip is often the biggest part of a single query. For local models, the CPU or GPU speed and the number of tokens dominate. Batching helps indexing but adds delay to a single query, so choose batch sizes by workload.

## 94: How should you cache embeddings?

Cache by a key made from the model name, the dimension, the input type and a hash of the text. The same text sent with a different model or input type must not reuse the cached value. Caching saves cost on repeated queries and on re-indexing unchanged chunks.

## 95: What is the role of a tokenizer in embedding quality?

The tokenizer splits text into the units the model learned. A tokenizer trained on English may split other languages into many small pieces, which uses more of the context limit and can hurt quality. Check token counts for your languages before you set the chunk size.

## 96: How do you count tokens before embedding a document?

Use the tokenizer that matches your model. For OpenAI models, the tiktoken library counts tokens for the same encodings. Counting tokens helps you split chunks correctly and avoid rejected requests. Counting characters is only a rough guide.

## 97: What is a sentence splitter and why does it matter for chunking?

A sentence splitter breaks text at sentence boundaries, so chunks do not end in the middle of a sentence. It usually works better than cutting every N characters. Combine it with a token limit so each chunk stays within the model's input size.

## 98: What is contextual chunking?

Contextual chunking adds a short summary of the surrounding document to each chunk before you embed it. For example, a chunk about "the fee" gets a prefix naming the product and the policy. This helps chunks that depend on their document context, and it costs extra tokens to generate the summaries.

## 99: What is late chunking?

Late chunking runs a long-context embedding model over the whole document first, then splits the token outputs into chunks and pools each one. Each chunk vector keeps some information from the rest of the document. It needs a model that accepts long inputs and supports token-level outputs.

## 100: How do you choose an embedding model for a small team with limited budget?

Start with a hosted model you can call through one API, such as text-embedding-3-small, and measure recall on a sample of real queries. If you handle sensitive data, or your volume is very high, test an open model on your own hardware. Keep the model name in your metadata, so a later switch is a planned migration, not a surprise.

# Advanced Questions (101-150)

## 101: How does a transformer encoder produce an embedding?

The input tokens are converted to vectors and passed through many layers of self-attention and feed-forward blocks. Each token's vector is updated using the context from every other token. The model then pools the token outputs, such as with mean pooling, to get one vector. Training shapes this so that texts with the same meaning end up close together.

## 102: How are embedding models trained?

Most are trained with contrastive learning. The model sees pairs of related texts, such as a question and its answer, and learns to give them high similarity. Unrelated texts in the same batch serve as negatives. Training runs in stages, often starting from a large pretrained language model.

## 103: What is the InfoNCE loss?

InfoNCE is a contrastive loss that pushes each query toward its matching document and away from the other documents in the batch. It is a softmax over similarity scores with a temperature parameter. A lower temperature makes the model focus more on the hardest negatives.

## 104: Why do larger batch sizes help contrastive training?

Each query in a batch sees more negatives, so the model learns finer distinctions. Very large batches can need many accelerators, so teams use tricks such as gradient caching or memory-efficient losses to get the same effect on fewer machines.

## 105: What are hard negatives?

Hard negatives are documents that look relevant but are wrong, such as a document on a similar topic that does not answer the query. Training with them forces the model to separate close topics, which matters for real search. Mining them well is one of the biggest factors in embedding quality.

## 106: How do you mine hard negatives?

Embed the queries and the corpus with a baseline model, retrieve the top results for each query, and remove the known positives. The remaining high-ranking documents become hard negatives. Filter out false negatives, because a relevant document labeled as a negative confuses training.

## 107: How do you fine-tune an open embedding model in Node.js?

Node.js has less fine-tuning tooling than Python, so the usual path is to prepare data and training in Python with sentence-transformers, export the model, and serve it from Node.js. The Node.js side can then call the served model through an API. The example below shows the data format that a contrastive trainer expects.

```javascript
// Training pairs as JSON lines: one query with one positive and one hard negative.
const examples = [
  {
    query: "How do I cancel my subscription?",
    positive: "To end a plan, open Billing and choose Cancel plan.",
    negative: "Subscription prices rose in March.",
  },
];

import { writeFileSync } from "node:fs";

const lines = examples.map((ex) => JSON.stringify(ex)).join("\n");
writeFileSync("train-pairs.jsonl", lines + "\n");
```

## 108: When should you fine-tune an embedding model instead of using a general one?

Fine-tune when general models score poorly on your domain, such as medical codes, legal citations or internal product names, and you have enough labeled pairs, usually a few thousand. Before that, try better chunking, hybrid search and reranking, since they are cheaper to change.

## 109: What is domain adaptation for embeddings?

Domain adaptation trains the model further on text from your domain, often with synthetic queries generated from your documents. You do not need manual labels for every pair. The synthetic pairs teach the model your vocabulary, and you still need a held-out set of real queries to measure the gain.

## 110: What are the risks of fine-tuning an embedding model?

Fine-tuning can overfit to the training queries, make the model worse on general text, and break compatibility with the old vectors in your index. Every fine-tuned model is a new model, so you must re-embed the corpus and keep the base model as a fallback.

## 111: How do you evaluate a fine-tuned model without fooling yourself?

Split your labeled pairs into train, validation and test sets. Pick the training stop point on validation and report the final score only on test. Include queries from users that were not in the training data, and check the score on the general benchmark you care about to catch regressions.

## 112: What is an adapter in embedding fine-tuning?

An adapter is a small set of extra weights added to a frozen base model. Only the adapter is trained, which is cheaper and keeps the base model intact. Some teams use adapters so one base model can serve several domains with different small add-ons.

## 113: How does the embedding space affect the vector database choice?

Different models produce different dimensions, value ranges and distance behavior, and the vector store must handle that size and metric. A store that only supports float32 will not take int8 vectors from some providers without conversion. Check the store's support for quantization, filtering and index types before you pick a model.

## 114: How do filters interact with approximate vector search?

A filter such as tenant ID or date can remove most candidates after the ANN search, so the query returns fewer results than requested. Good stores apply filters during the graph search or use partitions. Test filtered queries with realistic filter selectivity, because the recall can drop sharply.

## 115: What is the curse of dimensionality for embeddings?

In very high dimensions, distances between random points become similar, so nearest neighbor search gets harder. Real embeddings are not random, and models are trained to spread meaning out, so the effect is small in practice. It becomes a real concern only when you push dimensions far beyond what the model was built for.

## 116: How do you pick an index build setting for HNSW?

The main settings are M (the number of links per node) and efConstruction (the search width during build). Higher values improve recall and use more memory and build time. Tune them against recall at your target latency using a sample of your real vectors.

## 117: What is the trade-off between recall and latency in ANN search?

A wider search checks more candidates, so it finds more of the true neighbors but takes longer. Most stores expose a search-time parameter such as ef or probes for this. Set it to meet your recall target at the latency your users accept, and monitor both over time.

## 118: How do you monitor embedding quality in production?

Log the top scores for each query, track the rate of empty or low-score results, and sample queries for human review. Compare the score distributions after each model or chunking change. A drop in the average top score is often the first sign of a problem.

## 119: What is drift in embedding systems?

Drift happens when the data or the queries change over time, such as new product names or a shift in user language, so the index no longer matches what users ask. The model itself does not change, but the match quality falls. Refresh the evaluation set regularly to detect it.

## 120: How does a provider model update affect your system?

Some hosted model names point to a new version over time, or are retired on a schedule. A silent update changes the vector space, so old vectors and new vectors no longer match. Pin a dated model version where the provider offers one, and set alerts for deprecation notices.

## 121: What is the role of the embedding model in a RAG pipeline's error budget?

Retrieval errors reach the answer as missing or wrong context, so they are often the largest source of bad answers. Measure retrieval recall separately from answer quality, so you know whether a change to the model or the prompt fixed the right problem.

## 122: How do you combine multiple embedding models in one system?

You can index the same chunks with two models and merge the results, or route queries by language or topic to a specialized model. Each model needs its own index, and the scores from different models are not directly comparable, so merge by rank, such as reciprocal rank fusion, not by raw score.

## 123: What is reciprocal rank fusion?

Reciprocal rank fusion (RRF) combines ranked lists by summing 1 divided by (k plus the rank) for each list in which a document appears, usually with k set to 60. It needs no score normalization, which makes it a simple way to merge results from different models or from keyword and vector search.

```javascript
export function reciprocalRankFusion(lists, k = 60) {
  const scores = new Map();
  for (const list of lists) {
    list.forEach((id, index) => {
      const rank = index + 1;
      scores.set(id, (scores.get(id) ?? 0) + 1 / (k + rank));
    });
  }
  return [...scores.entries()].sort((a, b) => b[1] - a[1]).map(([id]) => id);
}
```

## 124: Why do cosine scores from different models not compare directly?

Each model learns its own geometry, so a score of 0.8 from one model may mean a strong match while 0.8 from another means a weak one. Score distributions also differ by length and language. Normalize by rank or by calibrating each model on a labeled set before you combine scores.

## 125: What is the effect of text length on cosine scores?

Long chunks often have lower cosine scores with short queries than short chunks do, because the vector averages more content. This can push good long matches below weaker short ones. Use length-aware ranking, consistent chunk sizes, or reranking to correct for this.

## 126: How does a bi-encoder's limitation affect retrieval of negations?

Embeddings often map "the drug is safe" and "the drug is not safe" to similar vectors, because the words overlap. Bi-encoders miss this kind of contrast more than cross-encoders. For cases like medical or legal text where negation matters, add a reranker or keyword checks.

## 127: How do you handle numbers, IDs and product codes in embedding search?

Dense vectors often treat codes such as "SKU-4471" as general text, so exact matches can rank low. Add keyword search for exact tokens, and keep the codes in the chunk text. Test code queries separately, since they are a different kind of query from natural language questions.

## 128: What is a Matryoshka retrieval cascade?

It uses a short prefix of each vector for a fast first pass over all candidates, then uses the full vector to rescore the top results. This is the same idea as quantized search with rescoring, applied to the dimensions instead of the bits. Good Matryoshka models make the first pass accurate enough to keep most of the quality.

## 129: What is the memory cost of an HNSW index?

Beyond the raw vectors, HNSW stores links between nodes, which adds a few dozen bytes or more per link, multiplied by M and by the layers. For a million vectors, the index can be several times the size of the raw float32 vectors depending on M. Account for this when sizing the server.

## 130: How does quantization interact with HNSW graph quality?

If you build the graph on compressed vectors, the links reflect the compressed distances, so recall can drop. Some stores build the graph on full precision and search on compressed values. Measure recall with the exact pipeline you will run in production.

## 131: How should you choose the dimension for a new model under a fixed storage budget?

Compute the vectors per gigabyte at each candidate dimension and quantization, then test recall at each setting on your evaluation set. A model at 1024 dimensions stored as int8 can beat a 3072 float32 model on storage, and it may match it on quality. Let the measured recall decide, not the dimension count.

## 132: What does it mean that an embedding model is anisotropic?

An anisotropic embedding space puts most vectors in a narrow cone, so even unrelated texts get high cosine scores. Models trained with contrastive loss reduce this, but it still affects score thresholds. Do not hardcode a similarity cutoff without testing it on real data.

## 133: How do you set a similarity threshold safely?

Collect pairs of relevant and irrelevant results from your domain, plot the score distributions, and pick a cutoff that separates them with an acceptable error rate. Re-check the threshold after every model change, since the scores move with the model.

## 134: What is the role of an embedding model in a privacy-sensitive system?

The model sees the raw text, so hosted APIs send your data to a third party. Read the provider's data retention and training policy, and check whether you need a regional endpoint or a zero-retention agreement. A self-hosted open model keeps the text on your own servers.

## 135: How do you secure an embedding service?

Authenticate callers, limit input size and batch size, rate limit per user, and log usage without storing raw input when it is sensitive. Vectors can leak information about the text, so treat them as sensitive data too, and restrict who can read the index.

## 136: Can you reverse an embedding back into the original text?

Research shows that some attacks can recover parts of the text from embeddings, especially short texts, and the risk grows when an attacker can query the model freely. Do not assume vectors are anonymous. Limit access to the vector store and avoid exposing raw vectors to untrusted clients.

## 137: What is the cost of a re-embedding migration at scale?

Re-embedding costs the API fees for the full corpus, plus the compute time and the storage for a second index during the switch. For 100 million chunks, the bill can be large, so plan batches, use a cheaper model where possible, and run the job in off-peak hours with checkpoints.

## 138: How do you design an index that supports two models during a migration?

Give each index its own name that includes the model and version, write new documents to both indexes during the transition, and route reads by a feature flag. Backfill the old documents into the new index in the background. Remove the old index only after the new one passes the recall tests.

## 139: Why do you store the model version and not just the model name?

A version change can alter the vector space even if the name stays the same, so the version is what identifies a compatible set of vectors. Store the version, the dimension and the preprocessing settings, such as the normalization and the chunker version, with each index. This lets you detect mismatches before they cause bad results.

## 140: How do you evaluate retrieval quality for a multilingual RAG system?

Build an evaluation set per language, plus a set of cross-language pairs. Measure recall and nDCG for each group and watch for languages that lag behind. Add a fairness check, because a model that favors English can silently return worse answers for other languages.

## 141: What are the trade-offs between a hosted API and a self-hosted model?

A hosted API has no infrastructure to run, always has the latest model and charges per token. A self-hosted model removes per-token fees at high volume, keeps data on your servers and lets you pin the exact version. It costs GPU or CPU time, engineering work for updates, and capacity planning for spikes.

## 142: How do you benchmark throughput for a self-hosted embedding model?

Send a realistic mix of batch sizes and input lengths, and measure tokens per second and the p95 latency at each load level. Use the same hardware and the same serving stack for each test. Throughput depends heavily on input length, so do not use a benchmark on short sentences to size a production system.

## 143: What is the difference between a bi-encoder and a late-interaction model in cost?

A bi-encoder stores one vector per chunk, which is cheap to store and search. A late-interaction model such as ColBERT stores one vector per token, which costs much more memory and needs a special index, but it gives better matches for some queries. Choose it only if the quality gain outweighs the extra storage.

## 144: How do you combine embedding search with a structured filter in a SQL database?

Store the filter columns next to the vector, then put the filter in the WHERE clause and order by the distance. The query planner decides whether to use the vector index or the filter index, so check the plan with EXPLAIN. Partial or filtered indexes can help when a filter value is common.

## 145: What is the failure mode when the embedding service is down?

If the embedding call fails, queries cannot be embedded and the search returns nothing. Keep a fallback, such as keyword search over the same chunks or a cached embedding for common queries, and show a clear message to the user. Set timeouts and circuit breakers so a slow provider does not hold up every request.

## 146: How do you test an embedding change in CI?

Keep a small fixed evaluation set with expected documents and fail the build if recall at 10 drops below a threshold. Pin the model version in the test so results do not change silently. Run the test on every change to the chunker, the model setting or the index config.

## 147: What is a golden set and how is it used with embeddings?

A golden set is a curated list of queries, each paired with the documents that should be returned, reviewed by people who know the content. It is the most reliable way to compare embedding models and settings. Keep it small enough to review, and grow it with real failures from production.

## 148: How would you choose an embedding setup for a legal document search product?

Use a model with strong English retrieval and long input support, chunk by clause or section, and store section numbers as metadata. Add keyword search for citations and defined terms, and rerank the top 50 results. Keep the data on approved infrastructure, pin the model version and build a golden set from lawyer-reviewed queries before launch.

## 149: How would you choose an embedding setup for a multilingual help center?

Choose a multilingual model and test each language you support, with cross-language queries for users who search in one language and read another. Store the language as metadata and filter when the user selects a language. Use hybrid search to keep product names exact, and monitor scores per language after launch.

## 150: What would you do if embedding quality dropped after a provider update?

First confirm the change with the golden set, since a version change or a new default can alter the vectors. Pin the previous version if the provider allows it, and if not, run the migration plan with both indexes. Record what changed, notify the team that owns the search quality, and add a check so the next update is caught in CI.
