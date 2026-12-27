# Contextual Retrieval Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about contextual retrieval, the technique Anthropic described in 2024 for making RAG chunks easier to find. There are 50 easy questions, 50 moderate questions and 50 advanced questions. The numbers come from Anthropic's published results, and the code examples use the Anthropic JavaScript SDK with the `claude-haiku-5-5` model id and prompt caching.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is contextual retrieval?](#1-what-is-contextual-retrieval)
- [2: What problem does contextual retrieval solve?](#2-what-problem-does-contextual-retrieval-solve)
- [3: Give an example of a chunk that loses its meaning when split.](#3-give-an-example-of-a-chunk-that-loses-its-meaning-when-split)
- [4: What are the basic steps of standard RAG?](#4-what-are-the-basic-steps-of-standard-rag)
- [5: What is an embedding?](#5-what-is-an-embedding)
- [6: What is BM25?](#6-what-is-bm25)
- [7: How does BM25 differ from semantic search?](#7-how-does-bm25-differ-from-semantic-search)
- [8: What is hybrid search?](#8-what-is-hybrid-search)
- [9: What is rank fusion?](#9-what-is-rank-fusion)
- [10: What is contextual embedding?](#10-what-is-contextual-embedding)
- [11: What is contextual BM25?](#11-what-is-contextual-bm25)
- [12: What does a generated chunk context look like?](#12-what-does-a-generated-chunk-context-look-like)
- [13: Which model did Anthropic use to write chunk context in its experiment?](#13-which-model-did-anthropic-use-to-write-chunk-context-in-its-experiment)
- [14: How much text does contextual retrieval usually add to a chunk?](#14-how-much-text-does-contextual-retrieval-usually-add-to-a-chunk)
- [15: Where does the context text go, and does it replace the chunk?](#15-where-does-the-context-text-go-and-does-it-replace-the-chunk)
- [16: Why does BM25 help with identifiers like TS-999?](#16-why-does-bm25-help-with-identifiers-like-ts-999)
- [17: What is a reranker?](#17-what-is-a-reranker)
- [18: What is recall at k?](#18-what-is-recall-at-k)
- [19: What does failure rate mean in Anthropic's results?](#19-what-does-failure-rate-mean-in-anthropics-results)
- [20: What does top-k mean in retrieval?](#20-what-does-top-k-mean-in-retrieval)
- [21: What is a document summary and how is it different from chunk context?](#21-what-is-a-document-summary-and-how-is-it-different-from-chunk-context)
- [22: What is a chunk header?](#22-what-is-a-chunk-header)
- [23: What is chunk size, and why does it matter?](#23-what-is-chunk-size-and-why-does-it-matter)
- [24: What is the difference between indexing time and query time?](#24-what-is-the-difference-between-indexing-time-and-query-time)
- [25: Why does the extra work of contextual retrieval happen at indexing time?](#25-why-does-the-extra-work-of-contextual-retrieval-happen-at-indexing-time)
- [26: What is prompt caching?](#26-what-is-prompt-caching)
- [27: What is a system prompt in the Anthropic Messages API?](#27-what-is-a-system-prompt-in-the-anthropic-messages-api)
- [28: What does cache_control do?](#28-what-does-cache_control-do)
- [29: What is the default lifetime of an ephemeral cache entry?](#29-what-is-the-default-lifetime-of-an-ephemeral-cache-entry)
- [30: What is a cache write and a cache read?](#30-what-is-a-cache-write-and-a-cache-read)
- [31: Which usage fields show whether caching worked?](#31-which-usage-fields-show-whether-caching-worked)
- [32: Why must the cached document be the same text on every request?](#32-why-must-the-cached-document-be-the-same-text-on-every-request)
- [33: Why should the document come before the chunk in the prompt?](#33-why-should-the-document-come-before-the-chunk-in-the-prompt)
- [34: What is the minimum prompt length for caching?](#34-what-is-the-minimum-prompt-length-for-caching)
- [35: What is a vector database?](#35-what-is-a-vector-database)
- [36: What is chunk overlap?](#36-what-is-chunk-overlap)
- [37: What is parent-document retrieval?](#37-what-is-parent-document-retrieval)
- [38: What is late chunking?](#38-what-is-late-chunking)
- [39: Which embedding models did Anthropic mention?](#39-which-embedding-models-did-anthropic-mention)
- [40: What reranker did Anthropic test?](#40-what-reranker-did-anthropic-test)
- [41: Why store the source document title with each chunk?](#41-why-store-the-source-document-title-with-each-chunk)
- [42: What is an evaluation set in RAG?](#42-what-is-an-evaluation-set-in-rag)
- [43: What is a chunk boundary and why does it matter?](#43-what-is-a-chunk-boundary-and-why-does-it-matter)
- [44: What is a candidate set?](#44-what-is-a-candidate-set)
- [45: What is an inverted index?](#45-what-is-an-inverted-index)
- [46: What is stemming and why does it matter for BM25?](#46-what-is-stemming-and-why-does-it-matter-for-bm25)
- [47: What is a stop word?](#47-what-is-a-stop-word)
- [48: What is a token budget for retrieved context?](#48-what-is-a-token-budget-for-retrieved-context)
- [49: What is a generator in a RAG system?](#49-what-is-a-generator-in-a-rag-system)
- [50: Why does contextual retrieval count as an indexing-time step?](#50-why-does-contextual-retrieval-count-as-an-indexing-time-step)

### Moderate Questions (51-100)

- [51: How do you generate context for one chunk with the Anthropic SDK?](#51-how-do-you-generate-context-for-one-chunk-with-the-anthropic-sdk)
- [52: What does the context prompt look like in Anthropic's approach?](#52-what-does-the-context-prompt-look-like-in-anthropics-approach)
- [53: How do you build the text that gets embedded?](#53-how-do-you-build-the-text-that-gets-embedded)
- [54: Where do you store the context in your index?](#54-where-do-you-store-the-context-in-your-index)
- [55: How do you build the keyword half of contextual retrieval?](#55-how-do-you-build-the-keyword-half-of-contextual-retrieval)
- [56: How do you merge the vector results and the keyword results?](#56-how-do-you-merge-the-vector-results-and-the-keyword-results)
- [57: Why does the pipeline retrieve 150 chunks and then keep 20?](#57-why-does-the-pipeline-retrieve-150-chunks-and-then-keep-20)
- [58: How do you call a reranker in Node.js?](#58-how-do-you-call-a-reranker-in-nodejs)
- [59: How many chunks should you pass to the model?](#59-how-many-chunks-should-you-pass-to-the-model)
- [60: What chunk size did Anthropic use in its examples?](#60-what-chunk-size-did-anthropic-use-in-its-examples)
- [61: Why does contextual retrieval help most for chunks without names or dates?](#61-why-does-contextual-retrieval-help-most-for-chunks-without-names-or-dates)
- [62: How do you write a domain-specific context prompt?](#62-how-do-you-write-a-domain-specific-context-prompt)
- [63: How do you reuse the cached document across all chunks of a file?](#63-how-do-you-reuse-the-cached-document-across-all-chunks-of-a-file)
- [64: What do you do when a document is too large for the context window?](#64-what-do-you-do-when-a-document-is-too-large-for-the-context-window)
- [65: How do you estimate the one-time cost of contextualizing a corpus?](#65-how-do-you-estimate-the-one-time-cost-of-contextualizing-a-corpus)
- [66: How do you run the contextualization step for many documents in parallel?](#66-how-do-you-run-the-contextualization-step-for-many-documents-in-parallel)
- [67: How do you handle rate limits and temporary errors during indexing?](#67-how-do-you-handle-rate-limits-and-temporary-errors-during-indexing)
- [68: What do you do if context generation fails for one chunk?](#68-what-do-you-do-if-context-generation-fails-for-one-chunk)
- [69: When do you need to regenerate the context for a chunk?](#69-when-do-you-need-to-regenerate-the-context-for-a-chunk)
- [70: Can you change the embedding model without calling the LLM again?](#70-can-you-change-the-embedding-model-without-calling-the-llm-again)
- [71: What happens if you change the chunk size?](#71-what-happens-if-you-change-the-chunk-size)
- [72: How do you show the context to the generator when you build the answer prompt?](#72-how-do-you-show-the-context-to-the-generator-when-you-build-the-answer-prompt)
- [73: How do you call the answer model with these chunks?](#73-how-do-you-call-the-answer-model-with-these-chunks)
- [74: How do you build an evaluation set for this pipeline?](#74-how-do-you-build-an-evaluation-set-for-this-pipeline)
- [75: How do you compare baseline retrieval with contextual retrieval?](#75-how-do-you-compare-baseline-retrieval-with-contextual-retrieval)
- [76: How do you use an LLM to create evaluation questions?](#76-how-do-you-use-an-llm-to-create-evaluation-questions)
- [77: Why is the evaluation metric based on chunks instead of final answers?](#77-why-is-the-evaluation-metric-based-on-chunks-instead-of-final-answers)
- [78: How do you check that the context does not contain facts that are not in the document?](#78-how-do-you-check-that-the-context-does-not-contain-facts-that-are-not-in-the-document)
- [79: How do you choose the number of candidates before reranking?](#79-how-do-you-choose-the-number-of-candidates-before-reranking)
- [80: What is a sensible default for the first retrieval step?](#80-what-is-a-sensible-default-for-the-first-retrieval-step)
- [81: How do you store prompt versions with the index?](#81-how-do-you-store-prompt-versions-with-the-index)
- [82: How do you handle tables in documents?](#82-how-do-you-handle-tables-in-documents)
- [83: How do you handle code files with contextual retrieval?](#83-how-do-you-handle-code-files-with-contextual-retrieval)
- [84: How do you handle queries that contain exact product codes?](#84-how-do-you-handle-queries-that-contain-exact-product-codes)
- [85: How do you keep the index up to date when documents change?](#85-how-do-you-keep-the-index-up-to-date-when-documents-change)
- [86: How do you delete chunks from an index when a document is removed?](#86-how-do-you-delete-chunks-from-an-index-when-a-document-is-removed)
- [87: What is a good way to version the whole index?](#87-what-is-a-good-way-to-version-the-whole-index)
- [88: How do you migrate an existing RAG index to contextual retrieval?](#88-how-do-you-migrate-an-existing-rag-index-to-contextual-retrieval)
- [89: What is the simplest way to log retrieval quality in production?](#89-what-is-the-simplest-way-to-log-retrieval-quality-in-production)
- [90: What should you log for each request to watch cost?](#90-what-should-you-log-for-each-request-to-watch-cost)
- [91: How do you control the cost of answers when many chunks are returned?](#91-how-do-you-control-the-cost-of-answers-when-many-chunks-are-returned)
- [92: How do you decide between contextual embeddings alone and the full pipeline?](#92-how-do-you-decide-between-contextual-embeddings-alone-and-the-full-pipeline)
- [93: What is the role of the reranker when the vector search is already good?](#93-what-is-the-role-of-the-reranker-when-the-vector-search-is-already-good)
- [94: How do you test that prompt caching is working in a deployment?](#94-how-do-you-test-that-prompt-caching-is-working-in-a-deployment)
- [95: Why might a cache miss happen even when the document looks the same?](#95-why-might-a-cache-miss-happen-even-when-the-document-looks-the-same)
- [96: How do you order chunk requests to get the most cache reads?](#96-how-do-you-order-chunk-requests-to-get-the-most-cache-reads)
- [97: How do you keep contextual retrieval affordable for a small team?](#97-how-do-you-keep-contextual-retrieval-affordable-for-a-small-team)
- [98: What is the danger of a very long context per chunk?](#98-what-is-the-danger-of-a-very-long-context-per-chunk)
- [99: How do you handle documents in several languages?](#99-how-do-you-handle-documents-in-several-languages)
- [100: What is a sign that the context prompt needs to change?](#100-what-is-a-sign-that-the-context-prompt-needs-to-change)

### Advanced Questions (101-150)

- [101: Why does prompt caching make contextual retrieval cheap?](#101-why-does-prompt-caching-make-contextual-retrieval-cheap)
- [102: Why is a cache write more expensive than a normal input token?](#102-why-is-a-cache-write-more-expensive-than-a-normal-input-token)
- [103: When does caching stop paying off?](#103-when-does-caching-stop-paying-off)
- [104: Why does cache lifetime matter for a batch job?](#104-why-does-cache-lifetime-matter-for-a-batch-job)
- [105: Why must the cached prefix be exact, down to whitespace?](#105-why-must-the-cached-prefix-be-exact-down-to-whitespace)
- [106: What is the risk of putting the chunk before the document?](#106-what-is-the-risk-of-putting-the-chunk-before-the-document)
- [107: Why does adding a company name to a chunk help BM25 so much?](#107-why-does-adding-a-company-name-to-a-chunk-help-bm25-so-much)
- [108: How does adding context change the BM25 scores of other chunks?](#108-how-does-adding-context-change-the-bm25-scores-of-other-chunks)
- [109: What is the trade-off of longer context per chunk?](#109-what-is-the-trade-off-of-longer-context-per-chunk)
- [110: Why did generic document summaries help so little in Anthropic's tests?](#110-why-did-generic-document-summaries-help-so-little-in-anthropics-tests)
- [111: Why did hypothetical document embeddings perform poorly in Anthropic's tests?](#111-why-did-hypothetical-document-embeddings-perform-poorly-in-anthropics-tests)
- [112: How does late chunking differ from contextual retrieval?](#112-how-does-late-chunking-differ-from-contextual-retrieval)
- [113: What are the limits of late chunking?](#113-what-are-the-limits-of-late-chunking)
- [114: Could you combine late chunking and contextual retrieval?](#114-could-you-combine-late-chunking-and-contextual-retrieval)
- [115: How does parent-document retrieval work?](#115-how-does-parent-document-retrieval-work)
- [116: When would you pick parent-document retrieval over contextual retrieval?](#116-when-would-you-pick-parent-document-retrieval-over-contextual-retrieval)
- [117: How does a reranker differ from the embedding model?](#117-how-does-a-reranker-differ-from-the-embedding-model)
- [118: Why does reranking add latency even when the scores run in parallel?](#118-why-does-reranking-add-latency-even-when-the-scores-run-in-parallel)
- [119: How do you choose the number of chunks to keep after reranking?](#119-how-do-you-choose-the-number-of-chunks-to-keep-after-reranking)
- [120: How does rank fusion handle results with very different score scales?](#120-how-does-rank-fusion-handle-results-with-very-different-score-scales)
- [121: Why might contextualized chunks confuse the generator?](#121-why-might-contextualized-chunks-confuse-the-generator)
- [122: How do you limit made-up facts in generated context?](#122-how-do-you-limit-made-up-facts-in-generated-context)
- [123: What are the security risks of contextual retrieval?](#123-what-are-the-security-risks-of-contextual-retrieval)
- [124: How do you evaluate retrieval without an LLM judge?](#124-how-do-you-evaluate-retrieval-without-an-llm-judge)
- [125: How do you build a synthetic evaluation set without leaking the answer?](#125-how-do-you-build-a-synthetic-evaluation-set-without-leaking-the-answer)
- [126: Why do the failure rate reductions need careful reading?](#126-why-do-the-failure-rate-reductions-need-careful-reading)
- [127: What does a 67% reduction in failure rate mean in practice?](#127-what-does-a-67-reduction-in-failure-rate-mean-in-practice)
- [128: Why is recall at 20 the metric and not answer accuracy?](#128-why-is-recall-at-20-the-metric-and-not-answer-accuracy)
- [129: How do you measure answer quality end to end?](#129-how-do-you-measure-answer-quality-end-to-end)
- [130: How do you migrate to contextual retrieval without downtime?](#130-how-do-you-migrate-to-contextual-retrieval-without-downtime)
- [131: How do you version the contextualizer prompt?](#131-how-do-you-version-the-contextualizer-prompt)
- [132: How do you avoid paying for context generation again when you change the embedding model?](#132-how-do-you-avoid-paying-for-context-generation-again-when-you-change-the-embedding-model)
- [133: Why does changing the chunker force a full re-run of context generation?](#133-why-does-changing-the-chunker-force-a-full-re-run-of-context-generation)
- [134: How does contextual retrieval work with metadata filtering?](#134-how-does-contextual-retrieval-work-with-metadata-filtering)
- [135: How do you handle a corpus of code with mixed languages?](#135-how-do-you-handle-a-corpus-of-code-with-mixed-languages)
- [136: Why might prose and code respond differently to contextual retrieval?](#136-why-might-prose-and-code-respond-differently-to-contextual-retrieval)
- [137: How does contextual retrieval interact with multilingual embeddings?](#137-how-does-contextual-retrieval-interact-with-multilingual-embeddings)
- [138: How do you handle a corpus where documents change many times a day?](#138-how-do-you-handle-a-corpus-where-documents-change-many-times-a-day)
- [139: What should you monitor in a production contextual retrieval pipeline?](#139-what-should-you-monitor-in-a-production-contextual-retrieval-pipeline)
- [140: How do you scale context generation to millions of chunks?](#140-how-do-you-scale-context-generation-to-millions-of-chunks)
- [141: How do you handle a sudden increase in rate limit errors during indexing?](#141-how-do-you-handle-a-sudden-increase-in-rate-limit-errors-during-indexing)
- [142: Scenario: the context writer started adding wrong dates to chunks. How do you debug it?](#142-scenario-the-context-writer-started-adding-wrong-dates-to-chunks-how-do-you-debug-it)
- [143: Scenario: recall went up after contextual retrieval, but answers got worse. What do you check?](#143-scenario-recall-went-up-after-contextual-retrieval-but-answers-got-worse-what-do-you-check)
- [144: Scenario: after adding context, BM25 returns many unrelated chunks for common words. What do you do?](#144-scenario-after-adding-context-bm25-returns-many-unrelated-chunks-for-common-words-what-do-you-do)
- [145: Scenario: the contextualized index costs more than the budget. What are your options?](#145-scenario-the-contextualized-index-costs-more-than-the-budget-what-are-your-options)
- [146: When would you skip contextual retrieval and put the whole corpus in the prompt?](#146-when-would-you-skip-contextual-retrieval-and-put-the-whole-corpus-in-the-prompt)
- [147: Describe the full pipeline from ingestion to answer.](#147-describe-the-full-pipeline-from-ingestion-to-answer)
- [148: How does contextual retrieval compare with fine-tuning an embedding model?](#148-how-does-contextual-retrieval-compare-with-fine-tuning-an-embedding-model)
- [149: What are the limits of contextual retrieval?](#149-what-are-the-limits-of-contextual-retrieval)
- [150: How would you explain contextual retrieval to a teammate in two minutes?](#150-how-would-you-explain-contextual-retrieval-to-a-teammate-in-two-minutes)

---

# Easy Questions (1-50)

## 1: What is contextual retrieval?

Contextual retrieval is a way to prepare chunks for a RAG system. Before each chunk is embedded or added to a keyword index, the system adds a short piece of text that places the chunk inside the full document. The search then matches on the chunk and its context together. Anthropic introduced the idea in 2024.

## 2: What problem does contextual retrieval solve?

Normal RAG splits a document into chunks and throws away the rest of the document when it encodes each chunk. A chunk can lose the names, dates and topic that tell you what it is about. Contextual retrieval puts that missing information back before indexing, so the chunk is easier to find when someone asks about it.

## 3: Give an example of a chunk that loses its meaning when split.

Imagine a chunk that says "The company's revenue grew by 3% over the previous quarter." On its own, the chunk does not name the company or the quarter. A query about ACME Corp's revenue in Q2 2023 may never find it. With contextual retrieval, the chunk gets a short note that says it comes from an SEC filing about ACME's Q2 2023 results, so the search can match it.

## 4: What are the basic steps of standard RAG?

Standard RAG has three steps. First, split the corpus into chunks, usually a few hundred tokens each. Second, embed each chunk and store the vector in a vector database. Third, at query time, embed the question, find the most similar chunks and add them to the prompt for the model.

## 5: What is an embedding?

An embedding is a list of numbers that represents the meaning of a piece of text. Texts with similar meaning get vectors that point in similar directions. A RAG system uses embeddings to find chunks that are semantically close to the question, even when they share few exact words with it.

## 6: What is BM25?

BM25 (Best Matching 25) is a ranking function for keyword search. It scores a document by how often the query terms appear in it, how rare those terms are across the corpus, and how long the document is. BM25 builds on the older TF-IDF idea, and it is the default scoring method in Elasticsearch and OpenSearch.

## 7: How does BM25 differ from semantic search?

BM25 looks for matching words and word stems, so it is good at exact terms like product codes, error names and person names. Semantic search compares embedding vectors, so it is good at finding text with the same meaning even when the words differ. Each one misses cases the other handles well, which is why many RAG systems use both.

## 8: What is hybrid search?

Hybrid search runs two searches on the same corpus, usually a keyword search like BM25 and a vector search, and then combines the results. The idea is to get the exact-match strength of keyword search and the meaning-based strength of vector search in one list. Most hybrid setups merge the two result lists with rank fusion.

## 9: What is rank fusion?

Rank fusion combines several ranked lists into one list. Reciprocal rank fusion (RRF) is the most common version. Each chunk gets a score of 1 divided by the sum of a constant and its rank in each list, and the scores are added up. Because it uses ranks instead of raw scores, it works even when the two searches score on different scales.

## 10: What is contextual embedding?

A contextual embedding is the vector of a chunk after the system has added chunk-specific context to the text. The text that gets embedded is the context followed by the chunk. The vector then carries information about the whole document, not only the words in the chunk.

## 11: What is contextual BM25?

Contextual BM25 is the same idea applied to the keyword index. The same context text is added to each chunk before the BM25 index is built, so names, dates and topics from the surrounding document become searchable words. Anthropic tested contextual embeddings and contextual BM25 together, and the combination gave the best results.

## 12: What does a generated chunk context look like?

The context is a short sentence or two, usually 50 to 100 tokens. For a chunk about revenue, it might say that the text comes from an SEC filing about ACME Corp's performance in Q2 2023 and that the previous quarter's revenue was $314 million. The context names the entity, the period and the document type, which the bare chunk did not contain.

## 13: Which model did Anthropic use to write chunk context in its experiment?

Anthropic's post says the context was generated with Claude 3 Haiku. The point of the choice was a small, cheap model that can read a whole document and write one short summary per chunk. Newer small models can do the same job, and the code in this file uses `claude-haiku-5-5`.

## 14: How much text does contextual retrieval usually add to a chunk?

Anthropic reports that the generated context is usually 50 to 100 tokens. That is small compared with a chunk of around 800 tokens. The extra text makes each chunk a little longer to embed and to index, but the size increase is modest.

## 15: Where does the context text go, and does it replace the chunk?

The context does not replace the chunk. It is stored next to the chunk text, and the combined text is what gets embedded and indexed for search. When you send chunks to the model, you can show the context and the chunk as separate parts, which can help the model tell background from the actual passage.

## 16: Why does BM25 help with identifiers like TS-999?

Identifiers such as part numbers, ticket IDs and error codes are rare, exact strings. A vector model may treat "TS-999" as a loose idea about a product code, but BM25 matches the exact token. Anthropic's post uses this example to show why keyword search still matters in RAG.

## 17: What is a reranker?

A reranker is a model that scores each candidate chunk against the query after the first retrieval step. It reads the query and chunk together and gives a more accurate relevance score than the first search can. A common setup retrieves 150 candidates and keeps the best 20 after reranking.

## 18: What is recall at k?

Recall at k is the share of relevant items that appear in the top k results. If there are 4 relevant chunks and 3 of them show up in the top 10 results, recall at 10 is 75%. Anthropic's headline metric is recall at 20, measured over chunks.

## 19: What does failure rate mean in Anthropic's results?

Anthropic reports the failure rate as 1 minus recall at 20. It is the share of relevant chunks that were not in the top 20 results. Lower is better, so a failure rate of 2.9% means that about 97% of the relevant chunks were found.

## 20: What does top-k mean in retrieval?

Top-k means the k best results returned by a search. In RAG, top-k decides how many chunks go into the prompt. Choosing k is a trade-off: a larger k finds more relevant text, but it adds more tokens and can distract the model.

## 21: What is a document summary and how is it different from chunk context?

A document summary describes the whole document in a few sentences. Chunk context describes one specific chunk and places it inside the document. Anthropic found that adding a generic document summary to each chunk gave only small gains, while chunk-specific context helped much more.

## 22: What is a chunk header?

A chunk header is a short label added to the top of a chunk, such as the document title, section heading or file path. It is simpler than generated context, because you can build it from metadata without calling a model. Headers help with some queries, but they cannot describe what a chunk says the way generated context can.

## 23: What is chunk size, and why does it matter?

Chunk size is the number of tokens or characters in each chunk. Small chunks match queries precisely but may lack the surrounding facts. Large chunks hold more context but dilute the meaning and cost more to read. Anthropic's examples used chunks of about 800 tokens.

## 24: What is the difference between indexing time and query time?

Indexing time is when you process the documents: you split them, add context, embed the chunks and build the search indexes. Query time is when a user asks a question: you embed the question, search the indexes, rerank and call the model. Contextual retrieval adds work at indexing time, so it does not slow down each user query much.

## 25: Why does the extra work of contextual retrieval happen at indexing time?

The context depends only on the document and the chunk, not on the user's question. So it can be generated once for each chunk and stored. If the context were generated at query time, every question would pay the cost again, and answers would be slow.

## 26: What is prompt caching?

Prompt caching lets an API keep part of a prompt in memory so it does not need to be processed again on the next request. You mark the part you want to reuse. On later requests with the same starting text, the cached part is read at a lower cost and with less delay. It is useful when many requests share a long document.

## 27: What is a system prompt in the Anthropic Messages API?

The system prompt is the instruction and reference text sent in the `system` field of a Messages API request. It sets the model's role and can contain long background material such as a document. In a contextual retrieval request, the full document often goes in the system field so it can be cached.

## 28: What does cache_control do?

The `cache_control` field tells the API to cache the content of a block up to and including that block. The Anthropic API supports the `ephemeral` cache type, which you set with `cache_control: { type: "ephemeral" }`. The cache applies to the prefix of the prompt, so the cached part must come before the parts that change.

## 29: What is the default lifetime of an ephemeral cache entry?

An ephemeral cache entry lasts a short time, about five minutes by default. The lifetime is refreshed each time the entry is read. Longer lifetimes can be requested, but you should check the current API docs for the options and prices before you design a pipeline around them.

## 30: What is a cache write and a cache read?

A cache write happens when a request stores a prefix in the cache for the first time. A cache read happens when a later request finds the same prefix and reuses it. Writes cost more than normal input tokens, and reads cost much less. Contextual retrieval relies on many reads after one write per document.

## 31: Which usage fields show whether caching worked?

The response's `usage` object reports `cache_creation_input_tokens` for tokens written to the cache and `cache_read_input_tokens` for tokens read from it. If the read count stays at zero across requests for the same document, the prefix is changing or the cache has expired. Logging these two fields is the quickest way to check the cost model.

## 32: Why must the cached document be the same text on every request?

Caching matches the prompt prefix exactly, so any change to the document, even one space, creates a new cache entry. That is why the document should go in a fixed part of the prompt and the chunk should come after it. If the document is reformatted between requests, you pay the write cost again.

## 33: Why should the document come before the chunk in the prompt?

The document is the same for every chunk in that file, so it is the part that can be cached. The chunk changes on each request, and it must come after the cached part. If you put the chunk first, the prefix would change every time and the cache would never be reused.

## 34: What is the minimum prompt length for caching?

Each model has a minimum length that a cached prefix must reach before it can be cached. Short prompts are not cached at all. For contextual retrieval this rarely matters, because the documents are long, but you should test a short document to see whether it gets cached.

## 35: What is a vector database?

A vector database stores embeddings and finds the vectors closest to a query vector. It often also stores metadata and supports filters. Many systems use one for the vector half of hybrid search and a separate or built-in index for the keyword half.

## 36: What is chunk overlap?

Chunk overlap means that the end of one chunk repeats the start of the next. It helps keep sentences that cross a boundary whole. Overlap adds duplicate text and storage, so it is a trade-off. With contextual retrieval, the context often covers boundary issues, but overlap is still a common choice.

## 37: What is parent-document retrieval?

Parent-document retrieval indexes small chunks for precise matching but returns a larger parent section to the model. The search finds the right small piece, and the model gets the surrounding text. It solves a similar problem to contextual retrieval, which adds context to the small chunk instead of returning a bigger one.

## 38: What is late chunking?

Late chunking first runs a long-context embedding model over the whole document, then splits the token-level outputs into chunks and pools each chunk's tokens into a vector. Each chunk's vector is shaped by the text around it. It was described by Jina AI in 2024 as a different way to keep context without calling a language model.

## 39: Which embedding models did Anthropic mention?

Anthropic's post says that Gemini and Voyage embedding models worked especially well. The headline results used Gemini Text 004. The point for an interview is that contextual retrieval improved every model they tested, although some models gained more than others.

## 40: What reranker did Anthropic test?

Anthropic tested Cohere's reranker. The post says Voyage also offers a reranker, but the authors did not have time to test it. When you choose a reranker, you should measure it on your own data instead of relying on any single published result.

## 41: Why store the source document title with each chunk?

Storing the title, source URL and section name as metadata lets you filter results, show citations and debug retrieval. It also lets you build a chunk header without a model call. Metadata is separate from the generated context, but both help the system find and explain each chunk.

## 42: What is an evaluation set in RAG?

An evaluation set is a list of test questions, each paired with the chunk or document that should answer it. You run retrieval on every question and measure how often the right chunk appears in the top results. Without an evaluation set, you cannot tell whether contextual retrieval actually helped.

## 43: What is a chunk boundary and why does it matter?

A chunk boundary is the place where one chunk ends and the next begins. A bad boundary can split a sentence, a table or a code block, so the meaning is lost on both sides. Anthropic's post says that chunk size, boundaries and overlap all affect retrieval results.

## 44: What is a candidate set?

A candidate set is the group of results from the first search that a reranker will score. In Anthropic's setup, the candidate set is the top 150 chunks. A larger candidate set gives the reranker more chances to find the right chunk, but it also costs more to score.

## 45: What is an inverted index?

An inverted index maps each word to the list of documents and positions where it appears. BM25 uses this kind of index so it does not need to scan every chunk for every query. Search engines like Elasticsearch and OpenSearch build inverted indexes when you add documents.

## 46: What is stemming and why does it matter for BM25?

Stemming reduces words to a base form, so "running", "runs" and "ran" can match a shared stem. Keyword search engines use analyzers that lowercase text, remove stop words and apply stemming. The analyzer you choose affects which chunks BM25 finds, so it should be tested on your data.

## 47: What is a stop word?

A stop word is a very common word, such as "the", "is" or "of", that search engines often ignore during indexing. Removing them makes the index smaller and keeps common words from dominating scores. BM25 already gives common words low weight, so stop word lists are less important than they were in older systems.

## 48: What is a token budget for retrieved context?

A token budget is the number of tokens you allow for the retrieved chunks in the prompt. It limits cost and leaves room for the question and the answer. If you retrieve 20 chunks of 800 tokens each, the retrieved text alone takes about 16,000 tokens, so the budget must fit inside the model's context window.

## 49: What is a generator in a RAG system?

The generator is the language model that reads the retrieved chunks and the question, then writes the answer. The retriever decides what the generator sees. Contextual retrieval changes the retriever, so the generator gets better chunks without any change to its own prompt.

## 50: Why does contextual retrieval count as an indexing-time step?

It runs when documents are added or changed, not when users ask questions. Its output is stored in the search indexes, so every later query reads that stored text. This is why the one-time cost of generating context is acceptable for most knowledge bases.

# Moderate Questions (51-100)

## 51: How do you generate context for one chunk with the Anthropic SDK?

Send the whole document in the `system` field with `cache_control`, then send the chunk in the user message. The model returns only the short context, which you store with the chunk.

```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

export async function contextForChunk(documentText, chunkText) {
  const response = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 200,
    system: [
      {
        type: "text",
        text: `<document>\n${documentText}\n</document>`,
        cache_control: { type: "ephemeral" },
      },
    ],
    messages: [
      {
        role: "user",
        content: `<chunk>\n${chunkText}\n</chunk>\nPlease give a short succinct context to situate this chunk within the overall document for the purpose of improving search retrieval of the chunk. Answer only with the succinct context and nothing else.`,
      },
    ],
  });

  const textBlock = response.content.find((block) => block.type === "text");
  return textBlock ? textBlock.text.trim() : "";
}
```

## 52: What does the context prompt look like in Anthropic's approach?

Anthropic's prompt wraps the full document in `<document>` tags and the chunk in `<chunk>` tags. It asks for a short, succinct context that places the chunk in the overall document, to improve search retrieval. It ends by telling the model to answer only with that context. The wording is simple on purpose, so the output can go straight into the index.

## 53: How do you build the text that gets embedded?

Join the context and the chunk with a blank line, then send that combined text to the embedding model. Keep the raw chunk in a separate field so you can show it to users or the generator later. The combined text is what you embed and what you index for BM25.

```javascript
export function buildIndexText(chunk) {
  return `${chunk.context}\n\n${chunk.text}`;
}
```

## 54: Where do you store the context in your index?

Store it as its own field on the chunk record, next to the raw text and the metadata. Keep the raw text, the context, the document ID and the prompt version as separate fields. Separate fields make it easy to re-embed or re-index later without calling the model again.

## 55: How do you build the keyword half of contextual retrieval?

Use a search engine that supports BM25, such as Elasticsearch or OpenSearch, and index the combined text in a text field. Both engines use BM25 scoring by default. Keep the context and the chunk in the same indexed text field so the keyword search sees the same words as the vector search.

## 56: How do you merge the vector results and the keyword results?

Run both searches for the same query, then merge the two ranked lists with reciprocal rank fusion. Each chunk gets a score from its rank in each list, and chunks found by both searches rise to the top. The function below works on any two arrays of objects that have an `id` field.

```javascript
export function reciprocalRankFusion(resultLists, k = 60) {
  const scores = new Map();

  for (const list of resultLists) {
    list.forEach((chunk, index) => {
      const entry = scores.get(chunk.id) ?? { chunk, score: 0 };
      entry.score += 1 / (k + index + 1);
      scores.set(chunk.id, entry);
    });
  }

  return [...scores.values()]
    .sort((a, b) => b.score - a.score)
    .map((entry) => entry.chunk);
}
```

## 57: Why does the pipeline retrieve 150 chunks and then keep 20?

Anthropic's setup retrieves a wide candidate set first, because the reranker can only reorder what the search returned. It scores all 150 candidates against the query, then keeps the best 20 for the model. The wide first step protects recall, and the reranker improves precision.

## 58: How do you call a reranker in Node.js?

Each reranker provider has its own API, so the code should wrap that call in one function. The wrapper takes the query and the candidates, asks the provider for scores, and returns the candidates sorted by score. Keep the provider call in one place so you can swap providers without changing the rest of the pipeline.

```javascript
export async function rerankChunks(query, candidates, rerank, keep = 20) {
  // rerank is your provider wrapper. It takes a query and an array of
  // { id, text } items and returns the same items with a score field.
  const scored = await rerank(
    query,
    candidates.map((chunk) => ({ id: chunk.id, text: buildIndexText(chunk) })),
  );

  const byId = new Map(candidates.map((chunk) => [chunk.id, chunk]));
  return scored
    .sort((a, b) => b.score - a.score)
    .slice(0, keep)
    .map((item) => byId.get(item.id));
}
```

## 59: How many chunks should you pass to the model?

Anthropic found that 20 chunks worked better than 10 or 5 in its tests. More chunks raise the chance that the answer is in the prompt, but they also add tokens and can distract the model. The right number depends on your chunk size and your model, so measure it on your evaluation set.

## 60: What chunk size did Anthropic use in its examples?

The post uses chunks of about 800 tokens in its cost example. Chunk size is a setting you should tune on your data rather than copy. Smaller chunks may need more context to be found, and larger chunks may need less.

## 61: Why does contextual retrieval help most for chunks without names or dates?

Those chunks depend on the surrounding document for their meaning, so the search has nothing to match on. A chunk that says "revenue grew by 3%" with no company name is a common example. Adding the company, period and document type gives both the vector and the keyword search something to match.

## 62: How do you write a domain-specific context prompt?

Start from Anthropic's prompt, then add rules for your domain. For example, you can tell the model which product names, abbreviations or internal codes to use, or give it a glossary of terms defined elsewhere in the knowledge base. Keep the output short and tell the model not to add facts that are missing from the document.

## 63: How do you reuse the cached document across all chunks of a file?

Process all chunks from one document one after another, and keep the document text byte-for-byte the same in every request. The first request writes the cache, and later requests read it. Check `cache_read_input_tokens` on the later responses to confirm the reuse.

```javascript
export async function contextForAllChunks(documentText, chunks) {
  const contexts = [];
  for (const chunk of chunks) {
    const context = await contextForChunk(documentText, chunk.text);
    contexts.push({ ...chunk, context });
  }
  return contexts;
}
```

## 64: What do you do when a document is too large for the context window?

The whole-document approach needs the document to fit in the model's context window. For very long documents, you can split them into sections and send each section as the cached document, or use a larger model context if one is available. Test the result, because a section-level document gives the model less background.

## 65: How do you estimate the one-time cost of contextualizing a corpus?

Multiply the document tokens by the cost of a cache write for the document, then add the chunk tokens and the output tokens for each chunk call. Anthropic's example estimate is $1.02 per million document tokens, with 800-token chunks, 8k-token documents and about 100 output tokens of context per chunk. Look up current prices before you use the number, because prices change.

## 66: How do you run the contextualization step for many documents in parallel?

Use a small worker pool so only a fixed number of requests run at once. That keeps you under the rate limit and makes the cost predictable. A simple pool is enough for most jobs.

```javascript
export async function mapWithLimit(items, limit, worker) {
  const results = new Array(items.length);
  let next = 0;

  async function run() {
    while (next < items.length) {
      const index = next++;
      results[index] = await worker(items[index], index);
    }
  }

  await Promise.all(Array.from({ length: limit }, run));
  return results;
}
```

## 67: How do you handle rate limits and temporary errors during indexing?

Retry failed calls with exponential backoff and a small random delay. Count how many retries happen, because a rising count is an early sign that the pool size is too large. Save progress after each document, so a crash does not force you to start again.

## 68: What do you do if context generation fails for one chunk?

Fall back to the plain chunk text and mark the record as not contextualized. Log the failure with the chunk ID. Mixing a few plain chunks into the index is safer than failing the whole job, and you can run the step again later for only the marked chunks.

## 69: When do you need to regenerate the context for a chunk?

Regenerate it when the chunk text changes, when the document changes, when the context prompt changes, or when you switch the generator model. The context depends on all of those inputs. Store a hash of each input and a prompt version, so you can find stale records quickly.

## 70: Can you change the embedding model without calling the LLM again?

Yes. The context is plain text, so you can embed the saved text with a new embedding model without calling the generator again. You do need to re-embed every chunk and rebuild the vector index. This is one reason to store the context as its own field.

## 71: What happens if you change the chunk size?

The chunks change, so the context must be generated again. The context describes a specific chunk, so a chunk with new boundaries needs a new context. Changing chunk size is therefore an expensive re-index, and you should settle on a chunk size before you start.

## 72: How do you show the context to the generator when you build the answer prompt?

Put each chunk in its own tagged block and keep the context separate from the passage. For example, use a `<context>` tag for the generated text and a `<passage>` tag for the raw chunk. Tags help the model tell what the document says from what the context writer added.

```javascript
export function buildAnswerPrompt(question, chunks) {
  const blocks = chunks
    .map(
      (chunk, index) =>
        `<source index="${index + 1}">\n<context>${chunk.context}</context>\n<passage>${chunk.text}</passage>\n</source>`,
    )
    .join("\n\n");

  return `${blocks}\n\nQuestion: ${question}`;
}
```

## 73: How do you call the answer model with these chunks?

Send the sources and the question in a Messages API request. Ask the model to answer only from the sources and to name the source index it used. Keep the sources in the user message if you do not need to cache them, or in the system field if many questions use the same sources.

## 74: How do you build an evaluation set for this pipeline?

Start with real user questions, or write questions by hand for each important document. For each question, mark the chunk ID that contains the answer. Keep the set fixed across experiments, so you can compare baseline and contextual retrieval on the same questions.

## 75: How do you compare baseline retrieval with contextual retrieval?

Build two indexes from the same chunks, one with the raw text and one with the context added. Run the same questions against both and measure recall at 20, which is 1 minus the failure rate. Compare the numbers on your own data before deciding whether the extra cost is worth it.

## 76: How do you use an LLM to create evaluation questions?

Give the model one chunk and ask it for a question that the chunk answers. Store the chunk ID with each question so the label is known. Review a sample by hand, because generated questions can be too easy or can match the chunk's wording too closely.

## 77: Why is the evaluation metric based on chunks instead of final answers?

Chunk recall tests the retriever in isolation, so you can see whether the right text was found. Final answer quality depends on the model, the prompt and the grader, which adds noise. Measure chunk recall first, then check answer quality end to end.

## 78: How do you check that the context does not contain facts that are not in the document?

Ask the generator to use only the document, then sample contextualized chunks and compare them with the source. You can also run a second check that flags any named entity in the context that does not appear in the document. Spot checks on a small sample are enough to catch systematic errors.

## 79: How do you choose the number of candidates before reranking?

Test a few values, such as 50, 100 and 150, on your evaluation set. Record recall after reranking and the latency for each value. Pick the smallest candidate set that keeps recall close to the best value.

## 80: What is a sensible default for the first retrieval step?

Anthropic's setup uses 150 candidates before reranking and 20 chunks after it. Treat those numbers as a starting point, not a rule. Your corpus size, chunk size and reranker speed decide the right values.

## 81: How do you store prompt versions with the index?

Add a `contextPromptVersion` field to each record when you create the context. When you change the prompt, you can find every record that used the old version and decide whether to regenerate it. This keeps the index honest about how its contexts were made.

## 82: How do you handle tables in documents?

Keep each table row or small table in one chunk, and add the table title and column names to the context. A row with values like "Q2 2023, 314" is hard to search on its own. The context should name the table and its columns, so the keyword search can match them.

## 83: How do you handle code files with contextual retrieval?

Use the file path, module name and the names of the functions in the chunk as context. BM25 will then match identifiers such as function names and config keys. For code, the tokenizer matters a lot, because splitting camelCase or snake_case words changes what the keyword search can match.

## 84: How do you handle queries that contain exact product codes?

Keep BM25 in the hybrid search, because product codes are rare words that vector search often misses. Make sure the analyzer does not split the code in a way that breaks the match. Test a few codes from your own catalog in the evaluation set.

## 85: How do you keep the index up to date when documents change?

Store a content hash for each document. When the hash changes, re-chunk that document, regenerate the context for its chunks, and replace those records. Leave untouched documents alone, so the cost of an update depends on how much changed.

## 86: How do you delete chunks from an index when a document is removed?

Use the document ID stored in metadata to find every chunk and delete them from both the vector index and the keyword index. If you skip one of the two indexes, old text can still show up in search results. Add a test that checks both indexes after a delete.

## 87: What is a good way to version the whole index?

Build a new index under a new name, run the evaluation set against it, and switch an alias or a pointer when the numbers are good. Keep the old index until you are sure the new one works. This lets you roll back quickly if a change makes results worse.

## 88: How do you migrate an existing RAG index to contextual retrieval?

Create a new index with contextual text, fill it in the background, and run both systems side by side for a short time. Compare results on the evaluation set and on live traffic samples. Switch traffic only after the new index passes your checks.

## 89: What is the simplest way to log retrieval quality in production?

Log the query, the IDs of the chunks returned, the rerank scores and whether the user clicked a citation or gave feedback. This data lets you find queries with weak results. It also gives you new items for the evaluation set.

## 90: What should you log for each request to watch cost?

Log the input tokens, output tokens, cache read tokens and cache write tokens from each response. If cache reads drop to zero, the cache is not working and costs will rise. Logging these values per document helps you find the expensive ones.

## 91: How do you control the cost of answers when many chunks are returned?

Set a token budget for the retrieved text and drop the lowest-ranked chunks when the budget is exceeded. Reranking helps here because it puts the best chunks first. A smaller and cheaper answer model can also help once the retrieval is good.

## 92: How do you decide between contextual embeddings alone and the full pipeline?

Start with the full pipeline if your corpus is large and questions often use exact terms. Use contextual embeddings alone when keyword search is not needed and the budget is tight. Measure both on your evaluation set to see the difference.

## 93: What is the role of the reranker when the vector search is already good?

A good first search still returns some irrelevant chunks in the top results. The reranker reads the query and each chunk together, so it can push the right chunk above a near miss. It adds latency and cost, so measure whether the gain is worth it.

## 94: How do you test that prompt caching is working in a deployment?

Run the same document through two chunk requests and check that the second response has a nonzero `cache_read_input_tokens`. Run the test again after any deploy that changes the document formatting. Add the check to your integration tests so a regression shows up early.

## 95: Why might a cache miss happen even when the document looks the same?

The text may differ in invisible ways, such as a trailing space, a changed line ending or a different order of sections. Also, if the cache expired between requests, the next request writes the cache again. Process chunks in a tight loop per document to reduce expiry problems.

## 96: How do you order chunk requests to get the most cache reads?

Group all requests for one document together and send them one after another. Do not interleave requests for different documents, because each switch can evict the cache for the first document. This keeps the cache warm for the whole batch.

## 97: How do you keep contextual retrieval affordable for a small team?

Use a small model for context, process only the documents that change, and keep the chunk count reasonable. Cache the document and cap the context length in the prompt. Keep the evaluation set small but fixed, so you can check each change cheaply.

## 98: What is the danger of a very long context per chunk?

A long context makes each chunk look like the document, so the embedding and the BM25 index may treat all chunks as similar. It also costs more tokens to index and can crowd out the chunk text. Keep the context short, as Anthropic's 50 to 100 token range shows.

## 99: How do you handle documents in several languages?

Choose an embedding model that supports the languages you need, and generate the context in the document's language. For keyword search, use a language-specific analyzer for each language, or the BM25 scores will be poor. Test with a few queries per language before you ship.

## 100: What is a sign that the context prompt needs to change?

Look for context that repeats the chunk, adds facts the document does not state, or drops the entity names you need. Also watch for context that is too long for your budget. A small set of sampled chunks is enough to see these problems.

# Advanced Questions (101-150)

## 101: Why does prompt caching make contextual retrieval cheap?

Without caching, every chunk call would send the whole document again, so the cost would grow with document size times chunk count. With caching, the document is written once and then read for each chunk at a much lower rate. The per-chunk cost falls to the chunk text plus the short output, which is why Anthropic reports the one-time cost as low.

## 102: Why is a cache write more expensive than a normal input token?

The cache has to store the prefix so that later requests can find it, and that storage costs more than just reading the tokens once. You pay that extra cost only on the first request for a prefix. Reads are much cheaper, so the write cost pays off when at least a few chunks share the document.

## 103: When does caching stop paying off?

It stops paying off when each document has only one or two chunks, because the write cost is never recovered by reads. It also stops paying off when chunks from one document are spread over a long time and the entry expires between them. Check the usage fields on real data before you assume the savings.

## 104: Why does cache lifetime matter for a batch job?

If the gap between two chunk requests for the same document is longer than the cache lifetime, the second request writes the cache again. That doubles the write cost for that document. Keep the requests for one document close together, or use a longer cache lifetime if the API offers one that fits your job.

## 105: Why must the cached prefix be exact, down to whitespace?

The cache key is the exact prefix of the prompt, so changing one character creates a different prefix. A common cause of cache misses is a template that adds a timestamp or request ID at the top of the system text. Keep the document block free of anything that changes from one request to the next.

## 106: What is the risk of putting the chunk before the document?

The chunk changes on every request, so anything that comes before it changes too. The document then cannot be cached, and every chunk call pays the full document cost. The order document then chunk is a cost decision, not only a style choice.

## 107: Why does adding a company name to a chunk help BM25 so much?

BM25 scores depend on term frequency and on how rare a term is across the corpus. A rare name such as a company or product name gets a high weight when it appears in the chunk. Adding that name to a chunk that lacks it gives the keyword search a strong term to match on.

## 108: How does adding context change the BM25 scores of other chunks?

Adding context changes the corpus statistics, such as document length and how many chunks contain each term. Those statistics feed the IDF weight and the length normalization in BM25. So a new context can shift the scores of chunks that did not change, which is worth knowing when you debug a drop in ranking.

## 109: What is the trade-off of longer context per chunk?

Longer context helps the search find the chunk, but it adds tokens to the index and can dilute the embedding. The vector may move toward the document's general topic and away from the chunk's specific facts. Keep the context short and measure recall at several context lengths.

## 110: Why did generic document summaries help so little in Anthropic's tests?

A generic summary describes the whole document, so every chunk from that document gets nearly the same text. That adds shared words to all chunks of the file, which helps less than a context that is specific to each chunk. Chunk-specific context places each chunk where it belongs in the document.

## 111: Why did hypothetical document embeddings perform poorly in Anthropic's tests?

The post reports that hypothetical document embedding and summary-based indexing both performed poorly. A likely reason is that a generated guess of the answer can drift away from the actual wording in the document, so the search matches the wrong chunks. Treat this as a reported result and test it on your own data before you rule the idea out.

## 112: How does late chunking differ from contextual retrieval?

Late chunking changes how the chunk vectors are made. It runs one long-context embedding pass over the whole document and pools token vectors into each chunk's vector. Contextual retrieval adds text to each chunk and calls a language model to write that text. Late chunking has no generation cost, but it depends on a long-context embedding model.

## 113: What are the limits of late chunking?

It depends on the embedding model reading the whole document in one pass, so very long documents may not fit the model's input limit. The context is implicit in the vector, so you cannot read it or show it to the generator. Keyword search also gets no help, because late chunking only changes the vectors.

## 114: Could you combine late chunking and contextual retrieval?

Yes, in principle. Late chunking would improve the vectors, while the generated context would improve both the vectors and the keyword index. The cost adds up, so you would need to show on your evaluation set that the second step pays for itself.

## 115: How does parent-document retrieval work?

The index stores small child chunks for accurate matching. When a child matches, the system returns its parent section, which holds more surrounding text, to the generator. The search stays precise and the model still sees enough background.

## 116: When would you pick parent-document retrieval over contextual retrieval?

Pick it when the answer needs a long span of text that the small chunks cannot hold, such as a full procedure or a legal clause. Parent-document retrieval adds no LLM cost at indexing time. Contextual retrieval is better when the chunks are self-contained enough that a short note is all they need to be found.

## 117: How does a reranker differ from the embedding model?

An embedding model encodes the query and each chunk separately, then compares the vectors. A cross-encoder reranker reads the query and the chunk together, which lets it compare them more closely. It is slower per pair, so it only runs on a short candidate list.

## 118: Why does reranking add latency even when the scores run in parallel?

Parallel scoring reduces the wall-clock time, but the total work still grows with the number of candidates. The request also has to wait for the slowest scoring call. For interactive use, measure the p95 latency of the rerank step, not only the average.

## 119: How do you choose the number of chunks to keep after reranking?

Use the evaluation set to measure answer quality for several values of k, such as 5, 10 and 20. Look at the point where extra chunks stop improving the answers and start adding noise. Anthropic's result that 20 beat 10 and 5 is a starting point for that test.

## 120: How does rank fusion handle results with very different score scales?

Reciprocal rank fusion ignores the raw scores and uses only the position of each chunk in each list. That avoids the problem of comparing a BM25 score of 14.2 with a cosine similarity of 0.81. Weighted score fusion can do better when you calibrate the scores, but it needs more tuning.

## 121: Why might contextualized chunks confuse the generator?

Context written by a model can sound like a summary of the whole document, so the generator may treat it as a fact from the source. If the context is wrong, the answer can inherit the error. Showing the context in its own tagged field and telling the generator that context is a helper note reduces this risk.

## 122: How do you limit made-up facts in generated context?

Tell the model to use only the document, keep the context short and forbid guesses. Then sample output and check that each named entity and date appears in the source. You can also reject any context that contains a number or name not found in the document.

## 123: What are the security risks of contextual retrieval?

The document text is sent to a model, so a document can contain instructions that try to change the model's behavior. This is a prompt injection risk when the documents come from users or the web. Treat the context writer as a model that reads untrusted input, keep its output out of any privileged action, and limit its tools.

## 124: How do you evaluate retrieval without an LLM judge?

Use labeled chunk IDs and measure recall at k on the labeled questions. That avoids judge noise and runs quickly. An LLM judge is useful for answer quality, but it adds cost and its own errors.

## 125: How do you build a synthetic evaluation set without leaking the answer?

Generate questions from a chunk, but tell the question writer not to copy exact phrases from the chunk. Then check a sample for quality. Also mix in questions written by people, because synthetic questions often look too much like the source text.

## 126: Why do the failure rate reductions need careful reading?

Anthropic reports a relative reduction, such as 49%, and a failure rate, such as 2.9%. The absolute change from 5.7% to 2.9% is 2.8 percentage points. Both numbers are correct, but a relative reduction looks larger when the starting rate is small. In your own report, give both the absolute and relative change.

## 127: What does a 67% reduction in failure rate mean in practice?

It means the reranked contextual pipeline missed about one-third as many relevant chunks as the baseline in Anthropic's test. Going from 5.7% to 1.9% is a change of 3.8 percentage points. The gain depends on the test set, so your own corpus may show a smaller or larger change.

## 128: Why is recall at 20 the metric and not answer accuracy?

Recall at 20 tests the retriever alone, so you can see the effect of the context change without noise from the answer model. Answer accuracy depends on the prompt, the model and the grader. Measure recall first, then answer quality to confirm the gain reaches the user.

## 129: How do you measure answer quality end to end?

Use a fixed set of questions with reference answers or with rules that the answer must meet, then grade the answers with a model or a person. Keep the retrieval fixed while you test the answer prompt, and keep the answer prompt fixed while you test retrieval. Changing both at once makes the results hard to read.

## 130: How do you migrate to contextual retrieval without downtime?

Build the new index beside the old one, keep both running, and send a small share of traffic to the new index. Compare answer quality and latency, then move all traffic over with an alias or a routing setting. Keep the old index until the new one has been stable for a while.

## 131: How do you version the contextualizer prompt?

Give the prompt a version string and store it on every context record. When you change the prompt, regenerate the records that use the old version, or keep both versions and test them side by side. Without a version field you cannot tell which contexts came from which prompt.

## 132: How do you avoid paying for context generation again when you change the embedding model?

Store the context as text and reuse it. Changing the embedding model only needs a new embedding pass over the stored text, which is much cheaper than calling the generator again. This is a strong reason to keep the context in its own field.

## 133: Why does changing the chunker force a full re-run of context generation?

Each context describes one chunk, and the chunk boundaries define what the chunk is. A new chunker produces new chunks, so the old contexts may describe text that no longer matches. Plan chunk changes as full re-indexes and keep the chunker stable.

## 134: How does contextual retrieval work with metadata filtering?

Apply the metadata filter before or during the search, so only chunks from allowed documents are scored. The context text helps the search rank chunks inside the filtered set. Make sure the filter fields, such as document type or date, are also stored on the chunk, not only in the source system.

## 135: How do you handle a corpus of code with mixed languages?

Set a language field on each chunk and use the file path and symbol names as context. Use a keyword analyzer that keeps identifiers intact. Test queries that mention exact function names, because those are where BM25 adds the most value.

## 136: Why might prose and code respond differently to contextual retrieval?

Prose has many paraphrases, so the embedding half of the pipeline does most of the work. Code has exact identifiers, so the keyword half matters more. Context that names the module and the symbols helps the keyword half a lot, so the gain can be larger for code than for prose.

## 137: How does contextual retrieval interact with multilingual embeddings?

A multilingual embedding model can match a query in one language to a chunk in another, but the keyword half does not work that way. Generate the context in the same language as the chunk, and index each language with its own analyzer. Test cross-language queries separately, because they can fail in one half of the pipeline.

## 138: How do you handle a corpus where documents change many times a day?

Re-running the whole document through the generator for every small edit is expensive. Use content hashes and re-process only the chunks that changed, and batch the updates. For very active sources, consider a shorter chunk cache lifetime or a different indexing strategy.

## 139: What should you monitor in a production contextual retrieval pipeline?

Watch the rate of cache reads, the rate of failed context calls, the rerank latency, the recall on the evaluation set and the share of answers that users flag. A drop in cache reads often shows up as a rise in cost before anyone notices. Set alerts on each one.

## 140: How do you scale context generation to millions of chunks?

Put the work in a queue, process documents in batches with a worker pool, and checkpoint after each batch. Track progress by document ID so a restart picks up where it left off. Watch the rate limit and the cost per document, and scale the pool only when both are under control.

## 141: How do you handle a sudden increase in rate limit errors during indexing?

Lower the worker pool size, add exponential backoff with jitter and pause the queue for a short time. Do not retry forever, because a stuck job can hide a bug. Log the errors so you can see whether they follow a document or a time window.

## 142: Scenario: the context writer started adding wrong dates to chunks. How do you debug it?

Take a sample of affected chunks and compare them with the source document. Check whether the change follows a prompt change, a model change or a document format change. Once you find the cause, regenerate the affected records and add a check for dates that do not appear in the source.

## 143: Scenario: recall went up after contextual retrieval, but answers got worse. What do you check?

Check whether the generator now gets more chunks than it can use, which makes it distracted. Check whether the context is being mistaken for source text in the prompt. Also check whether the answer prompt still matches the new chunk format.

## 144: Scenario: after adding context, BM25 returns many unrelated chunks for common words. What do you do?

The context may be too general and add common words to every chunk. Shorten the context, remove generic phrases from the prompt and check the analyzer's stop words. You can also boost exact phrase matches so generic words do not dominate.

## 145: Scenario: the contextualized index costs more than the budget. What are your options?

Start by measuring which step costs the most, usually the document tokens. Options include a smaller context model, a shorter context, re-indexing only changed documents, and skipping short documents. If the whole corpus is small, you may not need retrieval at all.

## 146: When would you skip contextual retrieval and put the whole corpus in the prompt?

If the knowledge base is under about 200,000 tokens, which Anthropic describes as about 500 pages, you can often put the whole base in the prompt. Prompt caching then reduces both latency and cost for repeated questions. Retrieval is still useful when the corpus is larger or when the answers need only a few sources.

## 147: Describe the full pipeline from ingestion to answer.

At ingestion, split each document into chunks, generate a context for each chunk with the document cached, and build the vector and BM25 indexes from the context plus chunk text. At query time, run both searches, merge them with rank fusion, rerank the top 150, keep the top 20 and send them to the answer model with the context and passage in separate tags. Measure recall on a fixed evaluation set at each step.

## 148: How does contextual retrieval compare with fine-tuning an embedding model?

Fine-tuning changes the embedding model so it learns your domain, but it needs labeled data and training work. Contextual retrieval needs no training and works with any embedding model, because it changes the text that gets embedded. The two can be combined, and the right choice depends on your data and budget.

## 149: What are the limits of contextual retrieval?

It cannot find facts that are not in the document, and it depends on the context writer reading the document well. It adds cost at indexing time and forces re-indexing when the chunker or prompt changes. It also cannot fix a bad embedding model or a poor evaluation set.

## 150: How would you explain contextual retrieval to a teammate in two minutes?

Each chunk loses its surroundings when it is split, so the search cannot match it well. Contextual retrieval asks a small model to write one or two sentences that place each chunk in its document, then adds that text before embedding and keyword indexing. A cache makes the document cost low, and Anthropic's tests show fewer missed chunks, especially with a reranker. Measure it on your own questions before you adopt it.
