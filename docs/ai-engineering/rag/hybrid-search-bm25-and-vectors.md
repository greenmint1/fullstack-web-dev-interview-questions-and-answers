# Hybrid Search (BM25 + Vectors) Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers on hybrid search: 50 easy, 50 moderate and 50 advanced. The topic covers BM25 keyword scoring, dense and sparse vectors, learned sparse models such as SPLADE, fusion methods like reciprocal rank fusion and weighted scores, and how the main engines expose hybrid search (Elasticsearch, OpenSearch, Qdrant, Weaviate, and Postgres with pgvector or ParadeDB). The answers reflect the current APIs of those products as of late 2026. Code examples use JavaScript and Node.js, plus plain SQL for Postgres.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is hybrid search?](#1-what-is-hybrid-search)
- [2: Why combine keyword search with vector search?](#2-why-combine-keyword-search-with-vector-search)
- [3: What is keyword search in this context?](#3-what-is-keyword-search-in-this-context)
- [4: What is vector search?](#4-what-is-vector-search)
- [5: What is an inverted index?](#5-what-is-an-inverted-index)
- [6: What is BM25?](#6-what-is-bm25)
- [7: What is term frequency?](#7-what-is-term-frequency)
- [8: What is inverse document frequency?](#8-what-is-inverse-document-frequency)
- [9: What is document length normalization?](#9-what-is-document-length-normalization)
- [10: What do k1 and b mean in BM25?](#10-what-do-k1-and-b-mean-in-bm25)
- [11: What is tokenization and why does it matter for BM25?](#11-what-is-tokenization-and-why-does-it-matter-for-bm25)
- [12: What do stemming and stop words do?](#12-what-do-stemming-and-stop-words-do)
- [13: What is a dense vector?](#13-what-is-a-dense-vector)
- [14: What is a sparse vector?](#14-what-is-a-sparse-vector)
- [15: What is the difference between dense and sparse vectors?](#15-what-is-the-difference-between-dense-and-sparse-vectors)
- [16: What is an embedding model?](#16-what-is-an-embedding-model)
- [17: Why do exact codes fail with pure vector search?](#17-why-do-exact-codes-fail-with-pure-vector-search)
- [18: Why do keyword searches miss synonyms?](#18-why-do-keyword-searches-miss-synonyms)
- [19: What is reciprocal rank fusion?](#19-what-is-reciprocal-rank-fusion)
- [20: What is a weighted score fusion?](#20-what-is-a-weighted-score-fusion)
- [21: What does alpha mean in Weaviate hybrid search?](#21-what-does-alpha-mean-in-weaviate-hybrid-search)
- [22: How do you run a hybrid query in Elasticsearch with the rrf retriever?](#22-how-do-you-run-a-hybrid-query-in-elasticsearch-with-the-rrf-retriever)
- [23: How do you run a hybrid query in Qdrant with two prefetch steps?](#23-how-do-you-run-a-hybrid-query-in-qdrant-with-two-prefetch-steps)
- [24: What is a named vector in Qdrant?](#24-what-is-a-named-vector-in-qdrant)
- [25: What is the difference between a match query and a term query in Elasticsearch?](#25-what-is-the-difference-between-a-match-query-and-a-term-query-in-elasticsearch)
- [26: Is BM25 the same as TF-IDF?](#26-is-bm25-the-same-as-tf-idf)
- [27: Do BM25 scores have an upper bound?](#27-do-bm25-scores-have-an-upper-bound)
- [28: How do you set up full text search in Postgres with tsvector?](#28-how-do-you-set-up-full-text-search-in-postgres-with-tsvector)
- [29: What is ts_rank_cd used for in Postgres?](#29-what-is-ts_rank_cd-used-for-in-postgres)
- [30: How do you add pgvector to Postgres for a vector column?](#30-how-do-you-add-pgvector-to-postgres-for-a-vector-column)
- [31: How do you combine tsvector and pgvector in one SQL query?](#31-how-do-you-combine-tsvector-and-pgvector-in-one-sql-query)
- [32: Why do both indexes need the same chunks?](#32-why-do-both-indexes-need-the-same-chunks)
- [33: What is a candidate pool in hybrid search?](#33-what-is-a-candidate-pool-in-hybrid-search)
- [34: How big should the candidate pool be?](#34-how-big-should-the-candidate-pool-be)
- [35: What is recall at k?](#35-what-is-recall-at-k)
- [36: What is nDCG?](#36-what-is-ndcg)
- [37: What is a reranker?](#37-what-is-a-reranker)
- [38: Why do you rerank after hybrid fusion?](#38-why-do-you-rerank-after-hybrid-fusion)
- [39: How do metadata filters work with hybrid search?](#39-how-do-metadata-filters-work-with-hybrid-search)
- [40: What is the difference between a prefilter and a postfilter?](#40-what-is-the-difference-between-a-prefilter-and-a-postfilter)
- [41: How do you store a sparse vector in Qdrant?](#41-how-do-you-store-a-sparse-vector-in-qdrant)
- [42: What is the IDF modifier in Qdrant?](#42-what-is-the-idf-modifier-in-qdrant)
- [43: Why keep the stop list short for technical text?](#43-why-keep-the-stop-list-short-for-technical-text)
- [44: What is the difference between lexical and semantic search?](#44-what-is-the-difference-between-lexical-and-semantic-search)
- [45: Why are BM25 scores not comparable to cosine scores?](#45-why-are-bm25-scores-not-comparable-to-cosine-scores)
- [46: What does the rank constant in RRF do?](#46-what-does-the-rank-constant-in-rrf-do)
- [47: How do keyword and vector search handle typos?](#47-how-do-keyword-and-vector-search-handle-typos)
- [48: What is fuzzy matching in Elasticsearch?](#48-what-is-fuzzy-matching-in-elasticsearch)
- [49: What is HNSW and why do vector databases use it?](#49-what-is-hnsw-and-why-do-vector-databases-use-it)
- [50: Which kinds of queries benefit most from hybrid search?](#50-which-kinds-of-queries-benefit-most-from-hybrid-search)

### Moderate Questions (51-100)

- [51: What is the BM25 formula and what does each part do?](#51-what-is-the-bm25-formula-and-what-does-each-part-do)
- [52: How do k1 and b change ranking for long documents?](#52-how-do-k1-and-b-change-ranking-for-long-documents)
- [53: Why do some BM25 implementations use a +1 inside the IDF log?](#53-why-do-some-bm25-implementations-use-a-1-inside-the-idf-log)
- [54: Why can IDF be skewed when Elasticsearch runs on many shards?](#54-why-can-idf-be-skewed-when-elasticsearch-runs-on-many-shards)
- [55: How do you ask Elasticsearch to use global term statistics?](#55-how-do-you-ask-elasticsearch-to-use-global-term-statistics)
- [56: How do you add weights to an RRF request in Elasticsearch?](#56-how-do-you-add-weights-to-an-rrf-request-in-elasticsearch)
- [57: What do rank_window_size and rank_constant do in Elasticsearch RRF?](#57-what-do-rank_window_size-and-rank_constant-do-in-elasticsearch-rrf)
- [58: How do you use the Elasticsearch linear retriever?](#58-how-do-you-use-the-elasticsearch-linear-retriever)
- [59: What normalization methods are common for score fusion?](#59-what-normalization-methods-are-common-for-score-fusion)
- [60: Why does min-max normalization break with few results?](#60-why-does-min-max-normalization-break-with-few-results)
- [61: How do you pick alpha for a weighted sum?](#61-how-do-you-pick-alpha-for-a-weighted-sum)
- [62: What is the RRF formula and what does k do?](#62-what-is-the-rrf-formula-and-what-does-k-do)
- [63: How does RRF handle a document that appears in only one list?](#63-how-does-rrf-handle-a-document-that-appears-in-only-one-list)
- [64: Why is the default k value 60?](#64-why-is-the-default-k-value-60)
- [65: How do Qdrant prefetch limits relate to the final limit?](#65-how-do-qdrant-prefetch-limits-relate-to-the-final-limit)
- [66: How do you set up BM25-style sparse search in Qdrant?](#66-how-do-you-set-up-bm25-style-sparse-search-in-qdrant)
- [67: What is DBSF fusion in Qdrant?](#67-what-is-dbsf-fusion-in-qdrant)
- [68: How do Weaviate's fusion types differ?](#68-how-do-weaviates-fusion-types-differ)
- [69: How do you run a Weaviate hybrid query with a filter?](#69-how-do-you-run-a-weaviate-hybrid-query-with-a-filter)
- [70: How does OpenSearch do hybrid search?](#70-how-does-opensearch-do-hybrid-search)
- [71: How do you run hybrid search with ParadeDB pg_search?](#71-how-do-you-run-hybrid-search-with-paradedb-pg_search)
- [72: How does Postgres tsvector ranking differ from BM25?](#72-how-does-postgres-tsvector-ranking-differ-from-bm25)
- [73: How do you choose the text search configuration per row in Postgres?](#73-how-do-you-choose-the-text-search-configuration-per-row-in-postgres)
- [74: How do you handle a changed chunk in both indexes?](#74-how-do-you-handle-a-changed-chunk-in-both-indexes)
- [75: Why does chunk size matter differently for BM25 and vectors?](#75-why-does-chunk-size-matter-differently-for-bm25-and-vectors)
- [76: What is a cross-encoder and how does it differ from a bi-encoder?](#76-what-is-a-cross-encoder-and-how-does-it-differ-from-a-bi-encoder)
- [77: How many candidates should a reranker see?](#77-how-many-candidates-should-a-reranker-see)
- [78: What is late interaction, as in ColBERT?](#78-what-is-late-interaction-as-in-colbert)
- [79: What is query expansion and when does it help hybrid search?](#79-what-is-query-expansion-and-when-does-it-help-hybrid-search)
- [80: What is HyDE?](#80-what-is-hyde)
- [81: How do you detect and handle exact-match queries?](#81-how-do-you-detect-and-handle-exact-match-queries)
- [82: How do you put a quoted phrase search into a hybrid query?](#82-how-do-you-put-a-quoted-phrase-search-into-a-hybrid-query)
- [83: How do you filter by a field value in an Elasticsearch hybrid query?](#83-how-do-you-filter-by-a-field-value-in-an-elasticsearch-hybrid-query)
- [84: Why might a fused result list have fewer results than size?](#84-why-might-a-fused-result-list-have-fewer-results-than-size)
- [85: What is pagination like in hybrid search?](#85-what-is-pagination-like-in-hybrid-search)
- [86: How do you get consistent results across pages in Elasticsearch?](#86-how-do-you-get-consistent-results-across-pages-in-elasticsearch)
- [87: How do you use a Qdrant formula query after fusion?](#87-how-do-you-use-a-qdrant-formula-query-after-fusion)
- [88: How do you add a recency boost to a hybrid search?](#88-how-do-you-add-a-recency-boost-to-a-hybrid-search)
- [89: How do you test a hybrid search change without hurting users?](#89-how-do-you-test-a-hybrid-search-change-without-hurting-users)
- [90: What is a golden set and how do you build one for hybrid search?](#90-what-is-a-golden-set-and-how-do-you-build-one-for-hybrid-search)
- [91: How do you compare two fusion methods fairly?](#91-how-do-you-compare-two-fusion-methods-fairly)
- [92: What should you log for each hybrid query?](#92-what-should-you-log-for-each-hybrid-query)
- [93: How do you handle embedding model upgrades with hybrid search?](#93-how-do-you-handle-embedding-model-upgrades-with-hybrid-search)
- [94: How does tokenization of the query differ from the document in sparse vectors?](#94-how-does-tokenization-of-the-query-differ-from-the-document-in-sparse-vectors)
- [95: What is a stop list and how does it affect sparse vectors?](#95-what-is-a-stop-list-and-how-does-it-affect-sparse-vectors)
- [96: Why does a long query behave differently in hybrid search?](#96-why-does-a-long-query-behave-differently-in-hybrid-search)
- [97: How do you handle very short queries?](#97-how-do-you-handle-very-short-queries)
- [98: What role does a cache play in hybrid search?](#98-what-role-does-a-cache-play-in-hybrid-search)
- [99: How do you protect against empty results in one leg?](#99-how-do-you-protect-against-empty-results-in-one-leg)
- [100: How do you explain a hybrid search result to a user or a developer?](#100-how-do-you-explain-a-hybrid-search-result-to-a-user-or-a-developer)

### Advanced Questions (101-150)

- [101: How does a BM25 inverted index store postings?](#101-how-does-a-bm25-inverted-index-store-postings)
- [102: What are skip lists and block-max WAND?](#102-what-are-skip-lists-and-block-max-wand)
- [103: How does the MaxScore algorithm differ from WAND?](#103-how-does-the-maxscore-algorithm-differ-from-wand)
- [104: How does BM25F extend BM25 for multi-field documents?](#104-how-does-bm25f-extend-bm25-for-multi-field-documents)
- [105: What is SPLADE and what problem does it solve?](#105-what-is-splade-and-what-problem-does-it-solve)
- [106: How does SPLADE expand terms?](#106-how-does-splade-expand-terms)
- [107: Why do learned sparse models need a FLOPS regularizer?](#107-why-do-learned-sparse-models-need-a-flops-regularizer)
- [108: How is SPLADE used with Elasticsearch or OpenSearch?](#108-how-is-splade-used-with-elasticsearch-or-opensearch)
- [109: How do BM25 and SPLADE differ in a hybrid system?](#109-how-do-bm25-and-splade-differ-in-a-hybrid-system)
- [110: What is the cost of running a learned sparse encoder at query time?](#110-what-is-the-cost-of-running-a-learned-sparse-encoder-at-query-time)
- [111: How do you choose between a dense leg and a learned sparse leg?](#111-how-do-you-choose-between-a-dense-leg-and-a-learned-sparse-leg)
- [112: Why do RRF and score fusion behave differently under distribution shift?](#112-why-do-rrf-and-score-fusion-behave-differently-under-distribution-shift)
- [113: How do you learn fusion weights from clicks?](#113-how-do-you-learn-fusion-weights-from-clicks)
- [114: What is learning to rank and how does it fit hybrid search?](#114-what-is-learning-to-rank-and-how-does-it-fit-hybrid-search)
- [115: How do you avoid position bias in fusion training data?](#115-how-do-you-avoid-position-bias-in-fusion-training-data)
- [116: How does a filtered HNSW search interact with BM25?](#116-how-does-a-filtered-hnsw-search-interact-with-bm25)
- [117: How does Qdrant keep sparse vectors efficient?](#117-how-does-qdrant-keep-sparse-vectors-efficient)
- [118: How does Elasticsearch RRF run internally?](#118-how-does-elasticsearch-rrf-run-internally)
- [119: How does the Elasticsearch linear retriever normalize scores?](#119-how-does-the-elasticsearch-linear-retriever-normalize-scores)
- [120: What are the risks of min-max normalization on a small candidate pool?](#120-what-are-the-risks-of-min-max-normalization-on-a-small-candidate-pool)
- [121: How do you combine hybrid search with a cross-encoder in one pipeline?](#121-how-do-you-combine-hybrid-search-with-a-cross-encoder-in-one-pipeline)
- [122: How do you size the index for a hybrid system?](#122-how-do-you-size-the-index-for-a-hybrid-system)
- [123: How do scalar and binary quantization affect hybrid search?](#123-how-do-scalar-and-binary-quantization-affect-hybrid-search)
- [124: How do you keep the keyword and vector indexes consistent?](#124-how-do-you-keep-the-keyword-and-vector-indexes-consistent)
- [125: What happens when a document is deleted in one index but not the other?](#125-what-happens-when-a-document-is-deleted-in-one-index-but-not-the-other)
- [126: How do you scale hybrid search across shards?](#126-how-do-you-scale-hybrid-search-across-shards)
- [127: How do you route queries to shards with hybrid search?](#127-how-do-you-route-queries-to-shards-with-hybrid-search)
- [128: How do multi-tenant indexes change the hybrid design?](#128-how-do-multi-tenant-indexes-change-the-hybrid-design)
- [129: How do ACLs affect hybrid search?](#129-how-do-acls-affect-hybrid-search)
- [130: What security risks apply to sparse vectors and tokenization?](#130-what-security-risks-apply-to-sparse-vectors-and-tokenization)
- [131: How do you handle very long documents in hybrid search?](#131-how-do-you-handle-very-long-documents-in-hybrid-search)
- [132: How do you deduplicate fused results by parent document?](#132-how-do-you-deduplicate-fused-results-by-parent-document)
- [133: What is a latency budget for hybrid search?](#133-what-is-a-latency-budget-for-hybrid-search)
- [134: How do you run the two legs in parallel in Node.js?](#134-how-do-you-run-the-two-legs-in-parallel-in-nodejs)
- [135: What happens to fused scores when a leg times out?](#135-what-happens-to-fused-scores-when-a-leg-times-out)
- [136: How do you evaluate hybrid search offline at scale?](#136-how-do-you-evaluate-hybrid-search-offline-at-scale)
- [137: How do you measure contribution of each leg?](#137-how-do-you-measure-contribution-of-each-leg)
- [138: What is the overlap rate between legs and why does it matter?](#138-what-is-the-overlap-rate-between-legs-and-why-does-it-matter)
- [139: How do you detect drift in a hybrid search system?](#139-how-do-you-detect-drift-in-a-hybrid-search-system)
- [140: How do you handle multilingual content in hybrid search?](#140-how-do-you-handle-multilingual-content-in-hybrid-search)
- [141: How do you handle code search with hybrid retrieval?](#141-how-do-you-handle-code-search-with-hybrid-retrieval)
- [142: What is query-time vector normalization?](#142-what-is-query-time-vector-normalization)
- [143: How does the choice of distance metric affect a hybrid system?](#143-how-does-the-choice-of-distance-metric-affect-a-hybrid-system)
- [144: How do you compare BM25 scores across different queries?](#144-how-do-you-compare-bm25-scores-across-different-queries)
- [145: How do you design a hybrid pipeline for RAG with a token budget?](#145-how-do-you-design-a-hybrid-pipeline-for-rag-with-a-token-budget)
- [146: What is the failure mode when the keyword leg returns generic matches?](#146-what-is-the-failure-mode-when-the-keyword-leg-returns-generic-matches)
- [147: How do you choose between hybrid search in one engine and two systems?](#147-how-do-you-choose-between-hybrid-search-in-one-engine-and-two-systems)
- [148: How do you design a hybrid search system for a fast-changing corpus?](#148-how-do-you-design-a-hybrid-search-system-for-a-fast-changing-corpus)
- [149: How do you explain the trade-offs of hybrid search to a product team?](#149-how-do-you-explain-the-trade-offs-of-hybrid-search-to-a-product-team)
- [150: How would you design a hybrid search system for a support knowledge base from scratch?](#150-how-would-you-design-a-hybrid-search-system-for-a-support-knowledge-base-from-scratch)

---

# Easy Questions (1-50)

## 1: What is hybrid search?

Hybrid search runs two kinds of retrieval on the same collection and merges the results. One leg is keyword search (usually BM25) that matches the words in the query. The other leg is vector search that matches the meaning of the query using embeddings. The final list uses both signals, so the system finds exact terms and related meaning at the same time.

## 2: Why combine keyword search with vector search?

Each method fails in a different way. Keyword search misses synonyms and paraphrases, so a query for "reduce cold starts" will not match a page that says "lower Lambda init latency." Vector search can blur exact terms, such as product codes, error codes, or rare names, because the embedding model puts them close to similar but wrong items. Hybrid search covers both gaps, and teams often see it as the default for search over mixed text.

## 3: What is keyword search in this context?

Keyword search looks up the terms from the query in an inverted index, then ranks the matching documents with a scoring function. BM25 is the most common scoring function. The search is lexical, which means it compares the actual tokens, not their meaning. It is fast, cheap to run, and easy to explain to users.

## 4: What is vector search?

Vector search turns documents and queries into numeric vectors with an embedding model, then finds the vectors closest to the query vector. Closeness is usually measured with cosine similarity or dot product. The search is semantic, so it can match text that uses different words for the same idea. For large collections, engines use an approximate index such as HNSW to avoid comparing against every vector.

## 5: What is an inverted index?

An inverted index maps each term to the list of documents (called postings) that contain it. A query for "vector database" reads the postings for "vector" and "database", then combines them. Because the lookup starts from the term, the engine does not scan every document. Lucene, Elasticsearch, OpenSearch, and Postgres full text search all use this structure.

## 6: What is BM25?

BM25 is a ranking function for keyword search. It scores a document for a query by adding up one score per query term. Each term's score depends on how often the term appears in the document, how rare the term is across the collection, and how long the document is compared with the average. It is the default similarity in Lucene-based engines such as Elasticsearch and OpenSearch.

## 7: What is term frequency?

Term frequency (TF) is the number of times a query term appears in a document. More occurrences usually mean the document is more about that term. BM25 does not add TF linearly, though. Its saturation curve means the tenth occurrence adds much less than the second, so a document that repeats a word many times does not win just by repeating it.

## 8: What is inverse document frequency?

Inverse document frequency (IDF) measures how rare a term is across the whole collection. A word such as "the" appears almost everywhere, so it gets a low IDF. A word such as "pgvector" appears in few documents, so it gets a high IDF and matters more when it shows up in a match. BM25 uses a smoothed version of IDF.

## 9: What is document length normalization?

Long documents naturally contain more words, so they would match more query terms by chance. BM25 adjusts for this by comparing each document's length with the average length in the index. A match in a short document counts for more than the same match in a long one. The strength of this adjustment is set by the parameter b.

## 10: What do k1 and b mean in BM25?

The two parameters tune the scoring curve. k1 controls term frequency saturation: a higher value lets repeated terms keep adding to the score for longer. b controls length normalization, where 0 means no length adjustment and 1 means full adjustment. Elasticsearch and Lucene default to k1 = 1.2 and b = 0.75.

## 11: What is tokenization and why does it matter for BM25?

Tokenization splits text into the terms that go into the index. The same analyzer must run on the documents and on the query, or terms will not match. Choices such as lowercasing, splitting on punctuation, and keeping hyphenated words change what can match. A product code like "ABC-123" might be split into two tokens or kept whole, and that decision changes the results a lot.

## 12: What do stemming and stop words do?

Stemming reduces words to a root form, so "running", "runs", and "ran" can share a term in the index. Stop words are very common words like "the" or "and" that are often removed to save space and reduce noise. Both steps are part of the analyzer. They help recall for natural language, but they can hurt exact searches for names or code, so many teams keep an unstemmed field for those.

## 13: What is a dense vector?

A dense vector has a value for every dimension, usually hundreds or thousands of floats, such as a 768-dimension vector from a text embedding model. Almost every value is nonzero. Dense vectors capture meaning in a compact form, which is why they work well for semantic search. They are stored and searched with approximate nearest neighbor indexes.

## 14: What is a sparse vector?

A sparse vector has most of its dimensions set to zero. It is usually stored as a list of index and value pairs. In hybrid search, a sparse vector often has one dimension per vocabulary term, so its values look like term weights. BM25 query vectors and learned sparse models such as SPLADE both produce sparse vectors.

## 15: What is the difference between dense and sparse vectors?

Dense vectors cover the whole space of meanings, and each dimension has no clear label. Sparse vectors map to specific terms in a vocabulary, so you can point to the dimension for "invoice" and see what the model weighted. Dense search generalizes to synonyms, while sparse search keeps exact term matching and works well with inverted indexes. Many systems store both kinds of vectors for the same chunk.

## 16: What is an embedding model?

An embedding model converts text into a vector so that similar texts end up close together in vector space. Examples include OpenAI's text-embedding models and open models such as BGE or E5. The model is the main factor in dense search quality, so changing it means re-embedding the whole collection. A BM25 leg does not need any model at all.

## 17: Why do exact codes fail with pure vector search?

Embedding models learn general meaning, so two codes that look almost the same can land close together even when they refer to different items. A query for "error E4071" may return "error E4170" or general error pages because the vectors are similar. BM25 matches the exact token "E4071", so it returns the correct page. This is one of the main reasons teams add a keyword leg.

## 18: Why do keyword searches miss synonyms?

Keyword search only matches tokens that are in the index, so "car" will not match a page that only says "automobile". Stemming and synonym filters can help, but they must be maintained by hand and often add false matches. Vector search handles this case without a synonym list. That gap is the reason for the semantic leg in hybrid search.

## 19: What is reciprocal rank fusion?

Reciprocal rank fusion (RRF) combines several ranked lists into one list. Each document gets a score of 1 / (k + rank) for every list that contains it, and the scores are added together. RRF only uses positions, so it does not need the raw scores from each engine to be on the same scale. The constant k is usually 60.

## 20: What is a weighted score fusion?

A weighted score fusion takes the scores from each leg, adjusts them to a common scale, and combines them with a weight. A common form is final = alpha * vectorScore + (1 - alpha) * keywordScore. It keeps more information than RRF, because a very strong keyword match still counts for more than a weak one. The scores must be normalized first, or one leg will dominate.

## 21: What does alpha mean in Weaviate hybrid search?

In Weaviate, the alpha parameter sets the balance between the two legs. An alpha of 1 means pure vector search, and an alpha of 0 means pure keyword search. Values in between blend the two. Weaviate's docs say that the default alpha depends on the client and version, so it is safer to set alpha explicitly in your code.

## 22: How do you run a hybrid query in Elasticsearch with the rrf retriever?

Elasticsearch 8.14 and later accept a retriever tree in the search request. An rrf retriever wraps a standard retriever for keyword matching and a knn retriever for vectors. The example below uses the JavaScript client.

```js
const res = await client.search({
  index: "articles",
  retriever: {
    rrf: {
      retrievers: [
        {
          standard: { query: { match: { body: "lower cold start latency" } } },
        },
        {
          knn: {
            field: "embedding",
            query_vector: queryVector,
            k: 10,
            num_candidates: 100,
          },
        },
      ],
      rank_window_size: 50,
      rank_constant: 60,
    },
  },
  size: 10,
});
```

## 23: How do you run a hybrid query in Qdrant with two prefetch steps?

Qdrant's Query API runs sub-searches in prefetch and merges them with a top-level fusion. The example asks for 50 dense candidates and 50 sparse candidates, then fuses them with RRF and returns 10 results.

```js
const res = await client.query("docs", {
  prefetch: [
    { query: denseVector, using: "dense", limit: 50 },
    {
      query: { indices: sparse.indices, values: sparse.values },
      using: "bm25",
      limit: 50,
    },
  ],
  query: { fusion: "rrf" },
  limit: 10,
  with_payload: true,
});
```

## 24: What is a named vector in Qdrant?

A named vector is one of several vectors stored on the same point, each with its own name and config. A collection can hold a dense vector called dense and a sparse vector called bm25. Each prefetch selects one with the using field. Named vectors let one point serve several retrieval methods without duplicating the payload.

## 25: What is the difference between a match query and a term query in Elasticsearch?

A match query runs the query text through the field's analyzer, then searches for the resulting tokens. A term query looks for one exact token with no analysis, so it only works on keyword-type fields or on tokens you already know. For free-text search, match is the right choice. For exact values such as status codes, term or a keyword field is safer.

## 26: Is BM25 the same as TF-IDF?

No, but they are related. TF-IDF multiplies term frequency by inverse document frequency, and it has no saturation or length normalization. BM25 keeps the IDF idea and adds a saturation curve for term frequency plus a length normalization with the parameters k1 and b. Most modern engines use BM25 instead of plain TF-IDF because it ranks better in practice.

## 27: Do BM25 scores have an upper bound?

No. A BM25 score depends on the query and the collection, so it has no fixed maximum, and a score of 14.2 is not directly comparable to a score of 14.2 from another query. Only the order of results within one query means something. This is why you cannot add BM25 and cosine similarity directly, as covered later in the fusion questions.

## 28: How do you set up full text search in Postgres with tsvector?

Postgres stores full text search data in a tsvector column and matches it with a tsquery. A generated column keeps the vector up to date, and a GIN index makes lookups fast. The example uses the english configuration for stemming and stop words.

```sql
ALTER TABLE docs
  ADD COLUMN tsv tsvector
  GENERATED ALWAYS AS (
    to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, ''))
  ) STORED;

CREATE INDEX docs_tsv_idx ON docs USING gin (tsv);

SELECT id, title
FROM docs
WHERE tsv @@ websearch_to_tsquery('english', 'lower cold start latency')
LIMIT 20;
```

## 29: What is ts_rank_cd used for in Postgres?

ts_rank_cd gives a relevance score for a full text match. It is based on how close the matching lemmas are to each other and how many there are, and it can take a weight array to boost fields. It is useful for ordering the keyword leg of a hybrid query. It is not BM25, though, because it does not compute IDF across the collection, so the scores behave differently from BM25 scores.

## 30: How do you add pgvector to Postgres for a vector column?

pgvector adds a vector type and distance operators to Postgres. You enable the extension, add a column with a fixed dimension, and build an HNSW index with the cosine operator class. The dimension must match the embedding model's output.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

ALTER TABLE docs ADD COLUMN embedding vector(1536);

CREATE INDEX docs_embedding_idx
  ON docs USING hnsw (embedding vector_cosine_ops);
```

## 31: How do you combine tsvector and pgvector in one SQL query?

Run each leg as a CTE that returns a rank, then join the two lists and add their RRF scores. The FULL OUTER JOIN keeps documents that appear in only one leg. The example uses k = 60 and a candidate pool of 50 per leg.

```sql
WITH kw AS (
  SELECT id,
         row_number() OVER (ORDER BY ts_rank_cd(tsv, q) DESC) AS r
  FROM docs, websearch_to_tsquery('english', $1) AS q
  WHERE tsv @@ q
  LIMIT 50
),
vec AS (
  SELECT id,
         row_number() OVER (ORDER BY embedding <=> $2) AS r
  FROM docs
  ORDER BY embedding <=> $2
  LIMIT 50
)
SELECT d.id, d.title,
       coalesce(1.0 / (60 + kw.r), 0) + coalesce(1.0 / (60 + vec.r), 0) AS score
FROM kw
FULL OUTER JOIN vec ON vec.id = kw.id
JOIN docs d ON d.id = coalesce(kw.id, vec.id)
ORDER BY score DESC
LIMIT 10;
```

## 32: Why do both indexes need the same chunks?

Hybrid search compares the two legs by document or chunk ID, so the keyword and vector indexes must point at the same units. If the keyword index holds whole pages but the vector index holds chunks, the fused list mixes two different things. Keep one ID scheme, and index the same chunk text into both systems so that the fusion step is fair.

## 33: What is a candidate pool in hybrid search?

The candidate pool is the number of results each leg returns before fusion. If you ask for 10 final results with two legs, each leg might return 50 or 100 candidates. A bigger pool gives fusion more chances to find documents that rank high in one leg but low in the other. The cost is more work in each leg and more data to merge.

## 34: How big should the candidate pool be?

A common start is 3 to 10 times the final result count for each leg, such as 50 candidates for a final top 10. Measure recall at the final size with a labeled set and raise the pool until recall stops improving. Very large pools rarely help and make the reranker slower. The right number depends on how many relevant documents each leg tends to miss.

## 35: What is recall at k?

Recall at k is the share of all relevant documents that appear in the top k results. If a query has 4 relevant documents and 3 appear in the top 10, recall at 10 is 0.75. It is the main metric for the candidate pool, because a document that never makes it into the pool cannot be ranked well later.

## 36: What is nDCG?

Normalized discounted cumulative gain (nDCG) scores a ranked list by giving more credit to relevant items near the top. Each relevance grade is discounted by the log of its position, and the total is divided by the score of an ideal ranking. A value of 1.0 means the ordering is perfect. It is a common metric for comparing fusion methods on a labeled set.

## 37: What is a reranker?

A reranker takes a small set of candidates, such as the top 50 from hybrid search, and scores each one against the query with a more accurate model. A cross-encoder reranker reads the query and the document together, so it is slower than the first-stage search but usually more precise. It runs after fusion, not inside it.

## 38: Why do you rerank after hybrid fusion?

The first-stage search is built to be fast over the whole collection, so its ranking is approximate. A reranker is accurate but expensive, so it can only score a short list. Hybrid search gives the reranker a list that contains both exact matches and semantic matches. The reranker then picks the best order from that list.

## 39: How do metadata filters work with hybrid search?

A metadata filter limits the documents that both legs can return, such as only documents from one tenant or only documents from 2026. The filter should apply to both legs before ranking, or the legs will return different sets. If the filter is applied only after fusion, the final list may be short or empty even when there are good matches.

## 40: What is the difference between a prefilter and a postfilter?

A prefilter removes non-matching documents before the search scores anything, so every returned result satisfies the filter. A postfilter runs the search first and removes results that fail the filter afterward. Postfilters can leave you with too few results, especially for approximate vector search with selective filters. Most modern engines support filtered search that is closer to a prefilter.

## 41: How do you store a sparse vector in Qdrant?

Qdrant stores a sparse vector as a list of indices and values in a named sparse vector slot. You declare the slot when you create the collection, then upsert points that include the sparse data. The example below stores a dense and a sparse vector on the same point.

```js
await client.createCollection("docs", {
  vectors: { dense: { size: 768, distance: "Cosine" } },
  sparse_vectors: { bm25: { modifier: "idf" } },
});

await client.upsert("docs", {
  points: [
    {
      id: 1,
      vector: {
        dense: denseVector,
        bm25: { indices: sparse.indices, values: sparse.values },
      },
      payload: { title: "Cold start guide" },
    },
  ],
});
```

## 42: What is the IDF modifier in Qdrant?

The IDF modifier tells Qdrant to compute inverse document frequency on the server for a sparse vector. You store only term frequencies, and Qdrant applies IDF when it scores a query. This matches how BM25-style scoring works, and it keeps the client from needing collection-wide statistics. It is set with modifier: 'idf' in the sparse vector config.

## 43: Why keep the stop list short for technical text?

Many common words in technical documents, such as "not", "to", or "from", can change the meaning of a query. A query for "do not use GET" loses meaning if "not" is removed. Teams that search code or API docs often keep the stop list small or skip it. Test the analyzer against real queries before you choose a stop list.

## 44: What is the difference between lexical and semantic search?

Lexical search matches the surface form of the text, meaning the same tokens after analysis. Semantic search matches meaning in an embedding space, so text with different words can still match. Hybrid search uses both, and each one covers the other's weak spots. The terms are common in RAG and search design discussions.

## 45: Why are BM25 scores not comparable to cosine scores?

BM25 scores depend on term statistics and document length, and they have no fixed range. Cosine similarity lies between -1 and 1 for normalized vectors and reflects the angle between embeddings. They measure different things on different scales. Putting them into one formula without normalization or rank-based fusion gives results that depend on the scale, not the relevance.

## 46: What does the rank constant in RRF do?

The rank constant k in RRF sets how quickly the score drops as the rank goes down. With k = 60, rank 1 scores 1/61 and rank 2 scores 1/62, so the top positions are close together. A small k makes the top positions matter much more. The value 60 is a common default, but it is a tuning choice that you can test.

## 47: How do keyword and vector search handle typos?

Plain BM25 does not match a misspelled term unless the analyzer includes fuzzy matching or an edge n-gram field. Vector search handles many typos well, since the embedding of "electrcity" is still close to "electricity" in many models. Elasticsearch offers a fuzziness option on match queries for the keyword leg. Hybrid search gets the typo handling from the vector leg and the exact-token handling from the keyword leg.

## 48: What is fuzzy matching in Elasticsearch?

Fuzzy matching allows a term to match when it is within a small edit distance of a query term. The fuzziness setting controls the distance, and AUTO picks a value based on the word length. It helps with misspellings, but it can also add noise, so many teams apply it only as a fallback. It is set on match and multi_match queries.

## 49: What is HNSW and why do vector databases use it?

HNSW (Hierarchical Navigable Small World) is an approximate nearest neighbor index. It builds layered graphs where each node links to nearby nodes, and a search walks the graph from the top layer down. It gives high recall with low latency, and it is the default in pgvector and many vector databases. It trades memory and build time for fast queries.

## 50: Which kinds of queries benefit most from hybrid search?

Hybrid search helps most with queries that mix exact tokens and natural language, such as "how do I fix ERR_SSL_PROTOCOL_ERROR in nginx". Keyword search finds the error code, and vector search understands the question. It also helps with product catalogs, support articles, and legal or medical text where names and codes matter. For short, purely semantic questions, vector search alone may do fine.

---

# Moderate Questions (51-100)

## 51: What is the BM25 formula and what does each part do?

For one query term t and document d, the score is IDF(t) times a term frequency part. The term frequency part grows with the count of t in d, but it levels off, and it shrinks when d is longer than average. The full form is shown below, where tf is the term count, dl is the document length, avgdl is the average length, and N is the number of documents.

```text
score(t, d) = IDF(t) * tf * (k1 + 1) / (tf + k1 * (1 - b + b * dl / avgdl))

IDF(t) = ln(1 + (N - df + 0.5) / (df + 0.5))
```

The df value is the number of documents that contain t. The document score is the sum of the term scores for all query terms.

## 52: How do k1 and b change ranking for long documents?

Raising b makes the length penalty stronger, so long documents lose more points for each extra word. Raising k1 lets repeated terms keep adding to the score, so a long document with many mentions can still rank high. For long chunks in RAG, a lower b often works better because a long chunk may be relevant even when it is not short. These are tuning choices to test on labeled queries, not fixed rules.

## 53: Why do some BM25 implementations use a +1 inside the IDF log?

Plain IDF goes negative for terms that appear in more than half the documents, and that can make a common word reduce a score. Lucene uses the form ln(1 + (N - df + 0.5) / (df + 0.5)), which is always positive. The +1 inside the log keeps the value above zero, so very common terms add a small amount rather than subtracting. You will see slightly different scores across engines because of this.

## 54: Why can IDF be skewed when Elasticsearch runs on many shards?

Each shard keeps its own document counts, so by default the IDF is computed per shard. A term that is rare on one shard and common on another gets different weights, and the ranking can change from one request to the next. Elasticsearch offers the dfs_query_then_fetch search type to first collect global term statistics and then use them on every shard. It costs an extra round trip.

## 55: How do you ask Elasticsearch to use global term statistics?

Pass the search_type query parameter as dfs_query_then_fetch on the search request. This makes the coordinating node gather document frequencies from all shards first, so every shard scores with the same IDF. It matters most for small indexes spread over many shards. Large, evenly spread indexes usually see little difference.

```js
const res = await client.search({
  index: "articles",
  search_type: "dfs_query_then_fetch",
  retriever: {
    rrf: {
      retrievers: [
        { standard: { query: { match: { body: "cold start" } } } },
        {
          knn: {
            field: "embedding",
            query_vector: queryVector,
            k: 10,
            num_candidates: 100,
          },
        },
      ],
      rank_window_size: 50,
    },
  },
});
```

## 56: How do you add weights to an RRF request in Elasticsearch?

Each child retriever inside an rrf retriever can carry a weight value. A weight above 1 gives that retriever more influence on the fused rank. In Elasticsearch 8.x and 9.x the weight is set on the child retriever in the retrievers list, so you can favor the keyword leg without changing rank_constant. Test the weights with a labeled set, since small changes can move results a lot.

## 57: What do rank_window_size and rank_constant do in Elasticsearch RRF?

rank_window_size sets how many documents each child retriever contributes to the fusion. A larger window lets documents that rank low in one leg still count, but it costs more work. rank_constant is the k value in the RRF formula, and its default is 60. Smaller values make top-ranked documents count more.

## 58: How do you use the Elasticsearch linear retriever?

The linear retriever combines the scores from its child retrievers with weights, and it can normalize the scores first. This gives you score-based fusion inside Elasticsearch. The normalizer option on each child, such as minmax, puts the scores on a common range before the weighted sum. Elastic added the linear retriever in 8.18 and 9.0.

```js
const res = await client.search({
  index: "articles",
  retriever: {
    linear: {
      retrievers: [
        {
          retriever: { standard: { query: { match: { body: "cold start" } } } },
          weight: 0.3,
          normalizer: "minmax",
        },
        {
          retriever: {
            knn: {
              field: "embedding",
              query_vector: queryVector,
              k: 10,
              num_candidates: 100,
            },
          },
          weight: 0.7,
          normalizer: "minmax",
        },
      ],
    },
  },
  size: 10,
});
```

## 59: What normalization methods are common for score fusion?

Min-max normalization maps the scores in one result list to the range 0 to 1 using the lowest and highest scores. Z-score normalization subtracts the mean and divides by the standard deviation. L2 normalization divides each score by the vector length of the list. Min-max is simple and common, but it depends on the top and bottom results, so outliers can compress the rest of the scores.

## 60: Why does min-max normalization break with few results?

If a leg returns one result, the highest and lowest scores are the same, and the formula divides by zero. Even with several results, a single very high score can push every other score close to zero. Engines handle these cases with special rules, but you should check how your engine behaves for short lists. Handle empty and single-result legs in your own code if the engine does not.

## 61: How do you pick alpha for a weighted sum?

Start with 0.5 and test a grid of values, such as 0.1 to 0.9 in steps of 0.1, on a labeled query set. Measure nDCG or recall at the final size for each value. Keep in mind that the best alpha depends on the query type, so short product searches and long questions may need different values. Some teams route queries to different alphas based on query length.

## 62: What is the RRF formula and what does k do?

The RRF score for a document is the sum over each list of 1 / (k + rank), where rank starts at 1. A document that is first in both lists gets 2 / (k + 1). The value k reduces the gap between ranks: with a big k, rank 1 and rank 10 score almost the same, and with a small k, the top positions dominate. The default in most systems is 60.

## 63: How does RRF handle a document that appears in only one list?

It keeps the document and adds only one term to its score. A document found only by the keyword leg at rank 3 scores 1 / 63 with k = 60. This is why a document that both legs agree on usually ranks above one that only one leg found. Missing from a leg is treated as no contribution, not as a bad rank.

## 64: Why is the default k value 60?

The value comes from the original RRF paper by Cormack, Clarke, and Buettcher from 2009. They tested several values and found that 60 worked well across TREC collections. It is not a law, and it is not tuned to your data. Many engines keep 60 as the default, and you can change it after you measure.

## 65: How do Qdrant prefetch limits relate to the final limit?

Each prefetch sets how many candidates that sub-search returns, and the top-level limit sets how many results come back after fusion. The prefetch limit should be larger than the final limit so the fusion has enough candidates to choose from. A common pattern is 50 or 100 per prefetch and 10 at the top level. Qdrant applies the fusion to the prefetched candidates only.

## 66: How do you set up BM25-style sparse search in Qdrant?

You use a sparse vector with the IDF modifier and store term frequency weights for each document. At query time, you turn the query into a sparse vector using the same tokenizer and vocabulary mapping, then send it as a prefetch with the sparse slot name. Qdrant's sparse vector docs cover the exact vocabulary mapping. A tokenizer that differs between indexing and querying is the most common bug.

## 67: What is DBSF fusion in Qdrant?

DBSF (distribution-based score fusion) normalizes each list's scores using the mean and standard deviation of that list, then adds them. It keeps more score information than RRF and can work better when the score spread is informative. It is available in Qdrant's Query API as an alternative to RRF. Test it against RRF on your own queries, because neither one wins on every dataset.

## 68: How do Weaviate's fusion types differ?

rankedFusion is the original method that uses ranks from each leg, similar to RRF. relativeScoreFusion normalizes the scores from each leg and combines them using alpha, and it is the default in recent Weaviate versions. Relative score fusion keeps more of the score information, so it can handle strong matches better. Set the fusion type explicitly if you need results to stay the same after an upgrade.

## 69: How do you run a Weaviate hybrid query with a filter?

Use the hybrid method on a collection and pass the query text, alpha, a limit, and a filter. The filter is applied to the search, so both legs see the same subset. The example below uses the Weaviate v3 JavaScript client, and the exact method names may change between client versions, so check the docs for your version.

```js
const articles = client.collections.get("Article");

const res = await articles.query.hybrid("lower cold start latency", {
  alpha: 0.5,
  limit: 10,
  filters: articles.filter.byProperty("tenant").equal("acme"),
});
```

## 70: How does OpenSearch do hybrid search?

OpenSearch runs a hybrid query with a keyword clause and a neural or knn clause, then uses a search pipeline with a normalization processor. The processor normalizes each sub-query's scores, and a combination technique, such as arithmetic mean with weights, merges them. Newer releases also offer RRF in the same pipeline. Check the OpenSearch docs for your version, since the processor names have changed over time.

## 71: How do you run hybrid search with ParadeDB pg_search?

ParadeDB adds a BM25 index to Postgres through the pg_search extension, and it can rank rows by BM25 score with a search operator. You combine a BM25 query and a pgvector query with RRF in SQL. The result is BM25 ranking inside Postgres, not the tsvector ranking, so the scores behave like the ones in Elasticsearch. Check the ParadeDB docs for the current syntax, since the operators have changed across versions.

## 72: How does Postgres tsvector ranking differ from BM25?

ts_rank and ts_rank_cd do not use the collection-wide IDF that BM25 uses, so rare terms do not get extra weight. They also do not apply the same saturation curve or length normalization. For most mixed workloads this is fine, but a query with one rare term in a large table can rank poorly. ParadeDB and similar extensions add real BM25 scoring when this matters.

## 73: How do you choose the text search configuration per row in Postgres?

Postgres takes a regconfig argument, such as english or simple, in to_tsvector and websearch_to_tsquery. If documents are in several languages, store a language column and pick the config for each row when you build the tsvector. A generated column can use a CASE on the language value. Mixing languages in one config gives poor stemming.

```sql
ALTER TABLE docs
  ADD COLUMN tsv tsvector
  GENERATED ALWAYS AS (
    to_tsvector(
      CASE WHEN lang = 'de' THEN 'german'::regconfig ELSE 'english'::regconfig END,
      coalesce(body, '')
    )
  ) STORED;
```

## 74: How do you handle a changed chunk in both indexes?

Use the same chunk ID for the keyword and vector entries, then update both in one step from your ingestion job. If the job writes to one index and fails before the other, the two legs will disagree. Store a version number on each chunk and check it at query time or in a reconciliation job. Keeping the chunk text in one source of truth makes this easier.

## 75: Why does chunk size matter differently for BM25 and vectors?

BM25 favors chunks that contain the exact terms, and very small chunks can lose context that makes a term meaningful. Vectors represent a whole chunk with one embedding, so very large chunks blur many topics into one vector. A chunk size of a few hundred tokens often works for both, but many teams test a smaller chunk for keyword search and a larger one for vectors and then map them together.

## 76: What is a cross-encoder and how does it differ from a bi-encoder?

A bi-encoder embeds the query and each document separately, so document vectors can be computed ahead of time and searched with an index. A cross-encoder reads the query and one document together in one transformer pass and outputs a relevance score. Cross-encoders are more accurate, but they cannot be precomputed, so they only run on a short candidate list from hybrid search.

## 77: How many candidates should a reranker see?

A typical setup gives the reranker 20 to 100 candidates from the fused list and returns the top 5 to 10 to the prompt. The limit comes from latency: each candidate needs one model pass. Measure how often the answer-bearing chunk appears in the top N of the fused list, and set N just above the point where that rate stops rising.

## 78: What is late interaction, as in ColBERT?

ColBERT keeps one vector per token instead of one vector per document. At query time, each query token finds its best matching document token, and the scores are summed (MaxSim). It gives much of the precision of a cross-encoder while letting document vectors be precomputed. It needs more storage than a single dense vector, and engines support it through multi-vector fields.

## 79: What is query expansion and when does it help hybrid search?

Query expansion adds related terms to the query before the keyword leg runs, such as synonyms, stems, or terms from a thesaurus or a model. It improves recall for the keyword side when users use different words than the documents. It can also add noise, so many teams apply it only to the keyword leg, or they weight the expanded terms lower.

## 80: What is HyDE?

HyDE (hypothetical document embeddings) asks an LLM to write a short fake answer to the query, then embeds that answer and searches with it. The answer uses the vocabulary of documents, so the vector leg often matches better. The keyword leg can use the same generated text, but it may add wrong terms. HyDE adds one LLM call of latency, so it suits offline or high-value queries.

## 81: How do you detect and handle exact-match queries?

Check whether the query looks like a code, an ID, or a quoted phrase, using a regex or a small classifier. For those queries, give the keyword leg more weight or skip the vector leg. The rule can be simple, such as "contains a token with digits and a dash". Log the choice so you can see whether it helps.

## 82: How do you put a quoted phrase search into a hybrid query?

Keep the phrase in the keyword leg as a phrase query, not as separate terms, so word order and adjacency count. Elasticsearch uses match_phrase, and Postgres uses phraseto_tsquery or quoted text in websearch_to_tsquery. The vector leg still sees the full query. Phrase matching needs positions in the index, which costs more storage.

## 83: How do you filter by a field value in an Elasticsearch hybrid query?

Put the filter in each retriever's query, or in a filter clause of the standard retriever, and in the knn retriever's filter option. Filters must be on both legs so the legs rank the same subset. Elasticsearch applies the knn filter during the approximate search, which keeps recall high for selective filters.

## 84: Why might a fused result list have fewer results than size?

Each leg returns only as many candidates as its window or k allows, and documents that fail the filter are dropped. If the fusion window is smaller than the final size, you cannot fill the list. Also, a strict filter can leave one leg empty. Make the window at least as large as the page you return, and test sparse filters on purpose.

## 85: What is pagination like in hybrid search?

Offset pagination with from and size works for small pages, but deep pages are expensive because every leg must build its top N first. Elasticsearch supports search_after for deep pagination, but it does not work with compound retrievers such as rrf in the same way, so check the docs for your version. Many teams cap the results at a few hundred and ask users to refine the query.

## 86: How do you get consistent results across pages in Elasticsearch?

Sort by a stable tie-breaker, such as a document ID, and use point-in-time with search_after where supported. Without a tie-breaker, documents with equal scores can move between pages. With RRF, check that the engine supports the pagination option you need, since some compound retriever combinations do not allow search_after.

## 87: How do you use a Qdrant formula query after fusion?

Qdrant can rescore the fused candidates with a formula that mixes the retrieval score with payload values, such as a recency boost. You wrap the fusion query in a formula query and define the expression. This works well for business rules such as boosting newer or more popular items without changing the fusion itself.

## 88: How do you add a recency boost to a hybrid search?

Compute a decay score from a date field, such as an exponential decay, and multiply or add it to the fused score. Do it after fusion or inside the rescoring step so the decay does not change which candidates are retrieved. Keep the boost small, or old but highly relevant documents will lose their place.

## 89: How do you test a hybrid search change without hurting users?

Run both the old and new rankings on the same queries offline and compare nDCG and recall on a labeled set. Then run an A/B test with a small share of traffic and watch click-through, dwell time, and zero-result rate. Log the scores from each leg so you can explain a change when a result moves.

## 90: What is a golden set and how do you build one for hybrid search?

A golden set is a list of real queries with the documents that should appear for each one, with relevance grades. Build it from search logs, support tickets, and questions from domain experts. Include short keyword queries, long questions, and queries with codes, since hybrid search changes the most on those mixes. Refresh the set as the corpus changes.

## 91: How do you compare two fusion methods fairly?

Use the same candidate pools, the same chunks, and the same reranker for both, and change only the fusion step. Tune each method's parameter on a training split, then measure on a held-out split. Report the variance, since small sets can flip the winner by chance. Use a paired test across queries.

## 92: What should you log for each hybrid query?

Log the query text, the filters, the top results from each leg with their ranks and scores, the fused score and final rank, and the latency for each step. This lets you see whether a bad result came from a missing candidate, a bad fusion weight, or the reranker. Store the chunk IDs and the index version so you can replay the query later.

## 93: How do you handle embedding model upgrades with hybrid search?

The keyword leg does not change when you upgrade the embedding model, but the vector leg does. Build a new vector index in parallel, run both on the golden set, and switch when the new one wins. Keep the BM25 index in place so the keyword leg keeps working during the migration. Fusion weights may need retuning after the switch.

## 94: How does tokenization of the query differ from the document in sparse vectors?

Sparse vectors need the same vocabulary and tokenizer on both sides. If the indexing job uses one tokenizer and the query path uses another, the query terms map to different dimensions and get no matches. Version the tokenizer and vocabulary together, and store the version in the index metadata. Check a few known queries after each deploy.

## 95: What is a stop list and how does it affect sparse vectors?

A stop list removes common words before the sparse vector is built. Removing them shrinks the vector and speeds up search, but it can remove words that matter in some queries, such as "not" or "no". Use a stop list that fits the domain, and test it on negative queries. For SPLADE-style models, the model learns weights, so a hand-built stop list is often not needed.

## 96: Why does a long query behave differently in hybrid search?

A long query has many terms, so BM25 adds many term scores, and the keyword leg can favor documents that share common words. The vector leg handles long questions well because the embedding captures the whole intent. For long queries, consider raising the vector weight or shortening the query by extracting key terms before the keyword leg runs.

## 97: How do you handle very short queries?

One- or two-word queries give BM25 little to work with, and the embedding can be vague. For short queries, a higher keyword weight often helps, since exact terms carry most of the signal. Some systems add a query rewrite step with an LLM, but that adds latency and cost. Test short queries separately in the golden set.

## 98: What role does a cache play in hybrid search?

Caching helps with repeated queries and with the cost of embedding the query. Cache the query embedding and sparse vector by normalized query text, then cache the final results for popular queries with a short time to live. Invalidate the cache when the index changes, or users will see stale results after updates.

## 99: How do you protect against empty results in one leg?

If the keyword leg returns nothing, the fused list still has the vector results, so the user still sees answers. Make sure the code handles an empty leg without error, and log how often each leg is empty. If the vector leg is empty, check the filter and the index state first, since an empty leg often points to a filter that is too strict.

## 100: How do you explain a hybrid search result to a user or a developer?

Show the rank of the document in each leg and the fused score, then the reranker score if one was used. A short explanation such as "matched the keyword 'E4071' and the meaning of the question" is easier to trust than a single number. Keep the explanation in the debug view, since most end users do not need the scores.

---

# Advanced Questions (101-150)

## 101: How does a BM25 inverted index store postings?

Each term has a postings list, which holds the document IDs in sorted order and, for each document, the term frequency and sometimes the positions. Engines compress the lists with delta encoding and bit packing, and they store the document length norms in a separate array. The postings are read in order during a query, so the sorted IDs let the engine skip blocks that cannot match.

## 102: What are skip lists and block-max WAND?

Skip lists add pointers every few entries in a postings list, so the engine can jump ahead to a target document ID. Block-max WAND stores the maximum score contribution for each block of postings. During top-k search, the engine skips blocks whose maximum score cannot beat the current k-th score, which saves most of the scoring work. Lucene and other engines use these ideas to keep BM25 fast.

## 103: How does the MaxScore algorithm differ from WAND?

MaxScore splits query terms into essential and non-essential groups based on their maximum scores. Documents must match at least one essential term to be scored, so the engine skips work on documents that could only come from weak terms. WAND uses a pivot rule across all terms. Both are dynamic pruning methods for top-k retrieval, and both keep the results exact.

## 104: How does BM25F extend BM25 for multi-field documents?

BM25F combines term frequencies across fields, such as title and body, after weighting each field. It normalizes each field's length separately, then sums the weighted term counts before saturation. This avoids the problem of a title match being diluted by a long body. Elasticsearch supports per-field boosts in multi_match, which approximates this idea, but the math differs.

## 105: What is SPLADE and what problem does it solve?

SPLADE is a learned sparse retrieval model. A transformer reads the text and outputs a weight for each vocabulary term, including terms that are not in the text, such as synonyms. The result is a sparse vector that works with inverted indexes, so it keeps the speed of BM25 and gains some of the meaning-based matching of dense vectors.

## 106: How does SPLADE expand terms?

The model predicts term weights over the whole vocabulary using a masked language model head with a log and max pooling step. A document about "car repair" can get weight on "automobile" or "mechanic" even if those words do not appear. The sparsity is kept by a regularization loss (FLOPS) during training, which pushes most weights to zero.

## 107: Why do learned sparse models need a FLOPS regularizer?

Without a penalty, the model would give many terms small nonzero weights, so the vectors would be dense and the inverted index would be slow. The FLOPS regularizer adds a cost for the expected number of postings each term adds, which pushes weights toward zero. It trades a small loss in relevance for a much faster index. The strength is a training hyperparameter.

## 108: How is SPLADE used with Elasticsearch or OpenSearch?

Both engines have a sparse vector field type and query types for it, and OpenSearch has a neural sparse feature that runs the encoder at ingest and query time. You store the term weights as rank features or sparse vectors, then query with the same encoder. Check the current docs for your version, since the sparse field types and query syntax have changed in recent releases.

## 109: How do BM25 and SPLADE differ in a hybrid system?

BM25 uses exact tokens with corpus statistics and needs no training. SPLADE expands terms with learned weights, so it can match synonyms, but it needs an encoder at query time and a model to maintain. Many systems keep BM25 for exact matches and add a dense leg for meaning, because BM25 is cheaper and easier to debug. SPLADE is useful when you need the sparse form and expansion together.

## 110: What is the cost of running a learned sparse encoder at query time?

Each query needs a forward pass through a transformer, which adds latency and GPU or CPU cost. A small encoder with short queries often runs in a few milliseconds on CPU, but the number depends on hardware and batching. Measure p95 latency under load, not just a single request. Cache query encodings for repeated queries.

## 111: How do you choose between a dense leg and a learned sparse leg?

Pick dense when the queries are paraphrases and the corpus has a strong embedding model for the domain. Pick learned sparse when the vocabulary matters and you want inverted index speed and explainable term weights. Some teams run both and fuse them. Test on the golden set, since the answer depends on the corpus.

## 112: Why do RRF and score fusion behave differently under distribution shift?

RRF uses ranks, so it is stable when one leg's score scale changes after a model or index update. Score fusion depends on the scale, so a new embedding model with different score spread can change the balance without any real change in relevance. If you use score fusion, recalibrate the normalization after every model update, or use RRF for stability.

## 113: How do you learn fusion weights from clicks?

Collect pairs of queries and clicked results with the rank in each leg. Fit a model, such as logistic regression, that predicts the click from the two legs' scores or ranks, then use its coefficients as weights. Clicks are biased toward the top positions, so use position bias correction, or run a randomized experiment for part of the traffic.

## 114: What is learning to rank and how does it fit hybrid search?

Learning to rank trains a model, such as a gradient boosted tree or a neural network, to order candidates using features from each leg and from the document. Features can include the BM25 score, the vector similarity, the rank in each leg, the document age, and the field matches. It replaces the fixed fusion formula with a learned one, and it needs labeled data and careful evaluation.

## 115: How do you avoid position bias in fusion training data?

Users click higher results more often, even when the lower result is better. Use inverse propensity weighting based on the position, or train with an interleaving experiment that compares two rankings in the same result page. Hold out a random sample where the order is shuffled. Without these steps, the fusion model learns the existing ranking, not relevance.

## 116: How does a filtered HNSW search interact with BM25?

A vector index with a selective filter can return fewer results than requested, since the graph walk may visit many nodes that fail the filter. Engines use filter-aware traversal or switch to brute-force search for very selective filters. The keyword index is usually fast with filters, so the two legs can have very different costs. Check the query plan for both legs when the filter is selective.

## 117: How does Qdrant keep sparse vectors efficient?

Qdrant stores sparse vectors in an inverted index keyed by dimension, similar to BM25. A query only reads the postings for the non-zero dimensions in its sparse vector. The IDF modifier is applied at query time, so the stored values can be term frequencies. This makes Qdrant's sparse leg behave like a keyword index inside the vector database.

## 118: How does Elasticsearch RRF run internally?

Each child retriever runs its own search, returns up to rank_window_size candidates, and the coordinator merges the ranked lists with the RRF formula. The engine does not need a common score scale because it only uses the rank in each list. Each child may run on different shards, so the fused rank is computed after the per-shard results are merged into a global top list.

## 119: How does the Elasticsearch linear retriever normalize scores?

The linear retriever first applies the child's normalizer, such as minmax or l2_norm, to the scores it returns. Then it multiplies each normalized score by the child's weight and sums them. Because normalization uses the child's own candidate list, the result depends on the candidate pool size, so keep the window size fixed when you compare runs.

## 120: What are the risks of min-max normalization on a small candidate pool?

A few outliers in the pool set the min and max, which squeezes the other scores close together and hides small but real differences. Changing the window size also changes the normalized scores for the same document. Use a fixed window and consider a robust normalizer, such as using percentiles, if outliers are common in your data.

## 121: How do you combine hybrid search with a cross-encoder in one pipeline?

Run the two legs in parallel, fuse the ranks with RRF, take the top 50 to 100, and score each with the cross-encoder. Return the reranked top 10. Keep the fused order as a fallback if the reranker times out. Log both the fused rank and the reranked rank, so you can measure what the reranker adds.

## 122: How do you size the index for a hybrid system?

The BM25 index size depends on the number of unique terms and postings, and on the stored positions if phrase search is used. The vector index size depends on the dimension, the number of vectors, the element type (float32, int8, or binary), and the HNSW parameters. Quantization can reduce vector memory a lot. Measure index size on a sample of real chunks, then scale the estimate.

## 123: How do scalar and binary quantization affect hybrid search?

Scalar quantization stores vectors in int8 instead of float32, which cuts memory by about 4 times with a small recall loss. Binary quantization is smaller still and needs a rescoring step with full vectors to keep quality. In a hybrid system, the quantized vector leg may need a larger candidate pool, and the fusion step should use the rescored values when they exist.

## 124: How do you keep the keyword and vector indexes consistent?

Write both from one ingestion pipeline that writes a version number with each chunk. Use an outbox pattern or a change log, so a failed write to one index is retried. Run a periodic job that counts documents in each index and compares IDs. Mismatches are often caused by partial deletes, so check deletes as carefully as inserts.

## 125: What happens when a document is deleted in one index but not the other?

The keyword leg may still return the document, and the user sees a result that no longer exists in the vector leg or the source database. The fused list then includes a stale item. Filter results against the source of truth before showing them, and run a reconciliation job to remove orphans. Deletes should be part of the same transaction or retry flow as inserts.

## 126: How do you scale hybrid search across shards?

Each shard keeps its own indexes, and the coordinator asks every shard for its top candidates, then merges them. The IDF differences across shards must be handled, as in the dfs_query_then_fetch question, or the keyword scores will be skewed. Choose the shard count based on the data size and query load, and avoid too many small shards.

## 127: How do you route queries to shards with hybrid search?

Routing sends a query only to the shard that holds a tenant or category, which reduces fan-out. It works when the routing key is in the query and the data is partitioned by the same key. It does not help when a query needs documents from all tenants. Route by key only when you can guarantee the key is present on every write and query.

## 128: How do multi-tenant indexes change the hybrid design?

You can use one index with a tenant field and a filter, or one index per tenant. A shared index is cheaper to run, but the IDF and filter costs are shared. Separate indexes isolate data and make IDF per tenant, but they cost more to manage. Check the engine's limits on index count and vector storage before choosing.

## 129: How do ACLs affect hybrid search?

Access control must apply to both legs before ranking, or the fused list can reveal documents the user cannot see. Add the permission filter to both queries, or store the ACL terms in the index and filter them in the keyword leg. Filtering only after fusion can leak counts or snippets, so test with a user who has limited access.

## 130: What security risks apply to sparse vectors and tokenization?

A sparse vector built from user input can have unusually many dimensions or huge weights, which can cause heavy queries. Cap the number of terms and the weight values before the query runs. Also check that the query encoder does not expose internal vocabulary or model details in error messages. Rate limit the encoder endpoint, since it is an expensive call.

## 131: How do you handle very long documents in hybrid search?

Split long documents into chunks, index each chunk in both legs, and keep a parent document ID. The fused result can be deduplicated by parent so the same document does not fill the top results. For BM25, very long chunks dilute the score, so chunk size and b tuning matter. Return the chunk text, the parent title, and the position for context.

## 132: How do you deduplicate fused results by parent document?

Group the fused list by the parent ID and keep the highest-ranked chunk from each group. You can also keep the top two chunks per parent if the user needs more context. Do this after fusion, not before, so the fusion still sees the full candidate list. Log the number of duplicates removed to check the chunking.

## 133: What is a latency budget for hybrid search?

A latency budget splits the total time across query embedding, the keyword leg, the vector leg, fusion, reranking, and post-processing. The legs run in parallel, so their cost is the slower of the two, not the sum. Set a p95 target for the whole path and assign limits to each step. If the reranker is the slowest step, cut its candidate pool first.

## 134: How do you run the two legs in parallel in Node.js?

Use Promise.all to start both searches at once, then fuse the results when both finish. Set a timeout on each leg so a slow engine does not block the response. If one leg fails, return the other leg's results and log the error. The example below shows the pattern with an RRF helper.

```js
async function hybridSearch(query, { k = 60, size = 10 } = {}) {
  const [keyword, vector] = await Promise.all([
    keywordSearch(query, 50).catch(() => []),
    vectorSearch(await embed(query), 50).catch(() => []),
  ]);

  const scores = new Map();
  for (const list of [keyword, vector]) {
    list.forEach((doc, i) => {
      const prev = scores.get(doc.id) ?? { doc, score: 0 };
      prev.score += 1 / (k + i + 1);
      scores.set(doc.id, prev);
    });
  }

  return [...scores.values()]
    .sort((a, b) => b.score - a.score)
    .slice(0, size)
    .map((x) => x.doc);
}
```

## 135: What happens to fused scores when a leg times out?

The fused list is built from fewer legs, so documents that only the slow leg would have found are missing. The scores are still valid for the remaining leg, but the ranking shifts. Mark the response as degraded in the logs and metrics, and watch the timeout rate. A timeout that happens often means the candidate pool or the index needs work.

## 136: How do you evaluate hybrid search offline at scale?

Use a labeled set with graded relevance and compute recall at the candidate size, nDCG at the final size, and MRR for the first correct hit. Run the legs separately to see which one contributes the relevant documents. Repeat with bootstrapped confidence intervals so small changes are not overread. Keep a frozen index snapshot for fair comparisons.

## 137: How do you measure contribution of each leg?

Count how many relevant documents in the final top 10 came only from the keyword leg, only from the vector leg, or from both. Also count how often each leg found a document the reranker later ranked first. If one leg contributes almost nothing, consider removing it to cut cost. Track this over time, since the mix changes with the corpus.

## 138: What is the overlap rate between legs and why does it matter?

Overlap is the share of top results found by both legs. High overlap means the legs are redundant, so the second leg adds little. Low overlap means each leg finds different things, and fusion adds real value, though the fused list may be noisier. Use the overlap together with the contribution metric to decide whether the cost is worth it.

## 139: How do you detect drift in a hybrid search system?

Watch the distribution of query terms, the zero-result rate, the score spread from each leg, and the click-through rate by query class. A new product line, a new language, or a new embedding model can shift the scores. Set alerts on these metrics and keep a small labeled set that you rerun every week.

## 140: How do you handle multilingual content in hybrid search?

Use a separate BM25 field per language with its own analyzer, and use a multilingual embedding model for the vector leg. Detect the query language and route it to the right keyword field, or search several fields and let fusion combine them. Stemming and stop lists differ by language, so a single English analyzer will fail on other languages.

## 141: How do you handle code search with hybrid retrieval?

Code tokens need a special analyzer that splits camelCase, snake_case, and dotted names, while keeping the full identifier as a token. A code-aware embedding model or a learned sparse model can help the vector leg. Keep the exact identifier match strong, since users often search for a function name. Test with real queries from the code search logs.

## 142: What is query-time vector normalization?

Many cosine-based indexes expect normalized vectors, so the query vector must be normalized the same way as the stored vectors. If the query vector is not normalized, scores can be wrong for dot product indexes. Most vector databases normalize for cosine on their own, but check the docs for your engine, since dot product with unnormalized vectors gives different rankings.

## 143: How does the choice of distance metric affect a hybrid system?

The dense leg's distance metric must match the embedding model's training, so cosine is the common choice for text models. The keyword leg has no distance metric, but the fusion step must still use comparable inputs. Changing the dense metric changes the scores in the vector leg, which can shift the fused order, so retune the weights when you change it.

## 144: How do you compare BM25 scores across different queries?

You cannot compare raw BM25 scores across queries, since IDF and length depend on the query terms. If you need a threshold, such as "stop when the best score is below X", use a per-query relative rule, such as a fraction of the top score. Alternatively, use the rank position, which avoids the scale issue, and set a fixed cutoff on rank.

## 145: How do you design a hybrid pipeline for RAG with a token budget?

Fuse the legs, deduplicate by parent, rerank, and then add chunks to the prompt until the token budget is reached. Use the reranker score, not the fused score, to decide which chunks to keep when they compete for space. Keep the chunk order that the model sees consistent with the ranking, and record which chunks were included for each answer.

## 146: What is the failure mode when the keyword leg returns generic matches?

A broad query such as "error" matches many documents, so the keyword leg returns a long list of weak matches. These can crowd out the vector leg's better candidates in the fused list. Use a minimum score or a minimum term match rule for the keyword leg, or lower its weight for short generic queries. Check the top results for generic words often.

## 147: How do you choose between hybrid search in one engine and two systems?

One engine, such as Elasticsearch, Qdrant, or Weaviate, keeps the legs in sync and simplifies deploys and filters. Two systems, such as Postgres for BM25 and a vector store for dense search, give you more choice but add sync and join work. Choose based on data size, team skills, and how often the documents change. Test the full path, not each system alone.

## 148: How do you design a hybrid search system for a fast-changing corpus?

Use incremental writes with a change log, keep the keyword index near real time with a short refresh interval, and batch the vector updates if the embedding model is slow. Watch for stale results during the gap. Use a version number on each chunk so the fused results can ignore old copies. Test the lag between a write and its first appearance in search results.

## 149: How do you explain the trade-offs of hybrid search to a product team?

Explain that hybrid search finds both exact terms and related meaning, at the cost of two indexes, a fusion step, more latency, and more tuning. Show a before and after on real queries with examples where each leg matters. Give the team a clear way to measure quality, such as the golden set, and agree on what success looks like before the rollout.

## 150: How would you design a hybrid search system for a support knowledge base from scratch?

Start with the corpus: chunk articles by section, keep the title and product tags as fields, and index the same chunks in a BM25 field and a dense vector field. Use RRF for the first version, with a candidate pool of 50 per leg and a reranker on the top 30. Add filters for product and language, build a golden set from support tickets, and log every leg's ranks. Tune the weights and the reranker only after the golden set shows where the misses happen, and keep the sync job simple so the indexes never drift.
