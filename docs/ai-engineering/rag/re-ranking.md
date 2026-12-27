# Re-ranking Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions about re-ranking in retrieval-augmented generation (RAG) and AI search: 50 easy, 50 moderate and 50 advanced. Re-ranking is the second pass that takes a short list from a fast search and sorts it more carefully. The answers cover cross-encoders, bi-encoders, late interaction models such as ColBERT, LLM rerankers, and hosted APIs such as Cohere Rerank, Voyage rerank and Jina reranker. Code examples use JavaScript and Node.js with plain `fetch` calls, and the model names reflect the providers' offerings in late 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is re-ranking?](#1-what-is-re-ranking)
- [2: Why is first-stage retrieval not enough on its own?](#2-why-is-first-stage-retrieval-not-enough-on-its-own)
- [3: What is the difference between first-stage retrieval and second-stage re-ranking?](#3-what-is-the-difference-between-first-stage-retrieval-and-second-stage-re-ranking)
- [4: What is a bi-encoder?](#4-what-is-a-bi-encoder)
- [5: What is a cross-encoder?](#5-what-is-a-cross-encoder)
- [6: Why are cross-encoders usually more accurate than bi-encoders?](#6-why-are-cross-encoders-usually-more-accurate-than-bi-encoders)
- [7: What is the cost difference between a bi-encoder and a cross-encoder at query time?](#7-what-is-the-cost-difference-between-a-bi-encoder-and-a-cross-encoder-at-query-time)
- [8: What does a re-ranker's relevance score mean?](#8-what-does-a-re-rankers-relevance-score-mean)
- [9: Is a re-ranker score a probability?](#9-is-a-re-ranker-score-a-probability)
- [10: What is the difference between top-k and top-n in re-ranking?](#10-what-is-the-difference-between-top-k-and-top-n-in-re-ranking)
- [11: How many candidates should you pass to a re-ranker?](#11-how-many-candidates-should-you-pass-to-a-re-ranker)
- [12: How do you call Cohere Rerank from Node.js?](#12-how-do-you-call-cohere-rerank-from-nodejs)
- [13: What does the index field in a rerank response mean?](#13-what-does-the-index-field-in-a-rerank-response-mean)
- [14: How do you call Voyage AI's rerank API from Node.js?](#14-how-do-you-call-voyage-ais-rerank-api-from-nodejs)
- [15: How do you call Jina's reranker from Node.js?](#15-how-do-you-call-jinas-reranker-from-nodejs)
- [16: What are the BGE rerankers?](#16-what-are-the-bge-rerankers)
- [17: What is ColBERT in one sentence?](#17-what-is-colbert-in-one-sentence)
- [18: What is MaxSim?](#18-what-is-maxsim)
- [19: Where does ColBERT fit in a search system?](#19-where-does-colbert-fit-in-a-search-system)
- [20: What is an LLM reranker?](#20-what-is-an-llm-reranker)
- [21: What is the difference between pointwise, pairwise and listwise reranking?](#21-what-is-the-difference-between-pointwise-pairwise-and-listwise-reranking)
- [22: What is a sliding window in listwise LLM reranking?](#22-what-is-a-sliding-window-in-listwise-llm-reranking)
- [23: What happens to very long documents in a re-ranker?](#23-what-happens-to-very-long-documents-in-a-re-ranker)
- [24: What metrics do you use to measure re-ranking quality?](#24-what-metrics-do-you-use-to-measure-re-ranking-quality)
- [25: What is Recall@k and why does it matter for re-ranking?](#25-what-is-recallk-and-why-does-it-matter-for-re-ranking)
- [26: What is NDCG and how does it differ from precision?](#26-what-is-ndcg-and-how-does-it-differ-from-precision)
- [27: What is MRR?](#27-what-is-mrr)
- [28: What is hybrid search, and how does re-ranking fit in?](#28-what-is-hybrid-search-and-how-does-re-ranking-fit-in)
- [29: What is reciprocal rank fusion?](#29-what-is-reciprocal-rank-fusion)
- [30: Why does a re-ranker need the query text and not only the retrieved text?](#30-why-does-a-re-ranker-need-the-query-text-and-not-only-the-retrieved-text)
- [31: Can you use a re-ranker on keyword search results?](#31-can-you-use-a-re-ranker-on-keyword-search-results)
- [32: What is the difference between a re-ranker and an embedding model?](#32-what-is-the-difference-between-a-re-ranker-and-an-embedding-model)
- [33: Does re-ranking need a vector database?](#33-does-re-ranking-need-a-vector-database)
- [34: What is a multilingual reranker?](#34-what-is-a-multilingual-reranker)
- [35: How does re-ranking affect latency?](#35-how-does-re-ranking-affect-latency)
- [36: How are hosted re-rankers usually priced?](#36-how-are-hosted-re-rankers-usually-priced)
- [37: Why should you sort with a re-ranker instead of trusting the first-stage score?](#37-why-should-you-sort-with-a-re-ranker-instead-of-trusting-the-first-stage-score)
- [38: What is a score threshold, and why be careful with it?](#38-what-is-a-score-threshold-and-why-be-careful-with-it)
- [39: What should a RAG app do if the re-ranker call fails?](#39-what-should-a-rag-app-do-if-the-re-ranker-call-fails)
- [40: Can re-ranking reduce hallucinations?](#40-can-re-ranking-reduce-hallucinations)
- [41: What is the lost in the middle problem?](#41-what-is-the-lost-in-the-middle-problem)
- [42: How many passages should you send to the LLM after re-ranking?](#42-how-many-passages-should-you-send-to-the-llm-after-re-ranking)
- [43: What does a cross-encoder's input look like?](#43-what-does-a-cross-encoders-input-look-like)
- [44: Do you need training data to use a re-ranker?](#44-do-you-need-training-data-to-use-a-re-ranker)
- [45: What is a hard negative?](#45-what-is-a-hard-negative)
- [46: How does caching help re-ranking?](#46-how-does-caching-help-re-ranking)
- [47: Is a re-ranker the same as a classifier?](#47-is-a-re-ranker-the-same-as-a-classifier)
- [48: Name three hosted re-ranking APIs and one open-source family of re-rankers.](#48-name-three-hosted-re-ranking-apis-and-one-open-source-family-of-re-rankers)
- [49: What is a late interaction model?](#49-what-is-a-late-interaction-model)
- [50: When would you not use a re-ranker?](#50-when-would-you-not-use-a-re-ranker)

### Moderate Questions (51-100)

- [51: How do you wire a re-ranker into a Node.js RAG pipeline from start to finish?](#51-how-do-you-wire-a-re-ranker-into-a-nodejs-rag-pipeline-from-start-to-finish)
- [52: How do you choose the candidate count and the final top-n together?](#52-how-do-you-choose-the-candidate-count-and-the-final-top-n-together)
- [53: How do you batch documents when a provider limits how many you can send in one call?](#53-how-do-you-batch-documents-when-a-provider-limits-how-many-you-can-send-in-one-call)
- [54: How do you run rerank calls in parallel with a concurrency limit in Node.js?](#54-how-do-you-run-rerank-calls-in-parallel-with-a-concurrency-limit-in-nodejs)
- [55: How do you retry rerank calls on 429 and 5xx errors?](#55-how-do-you-retry-rerank-calls-on-429-and-5xx-errors)
- [56: How do you set a timeout on a fetch call in Node.js?](#56-how-do-you-set-a-timeout-on-a-fetch-call-in-nodejs)
- [57: How do you map rerank scores back to chunk metadata such as URL and page number?](#57-how-do-you-map-rerank-scores-back-to-chunk-metadata-such-as-url-and-page-number)
- [58: How do you deduplicate candidates before re-ranking?](#58-how-do-you-deduplicate-candidates-before-re-ranking)
- [59: How do you combine reranker scores with other signals such as freshness or popularity?](#59-how-do-you-combine-reranker-scores-with-other-signals-such-as-freshness-or-popularity)
- [60: How do you normalize scores when you use two rerankers?](#60-how-do-you-normalize-scores-when-you-use-two-rerankers)
- [61: How do you handle documents that are longer than the provider's limit?](#61-how-do-you-handle-documents-that-are-longer-than-the-providers-limit)
- [62: What is parent document retrieval, and how does re-ranking work with it?](#62-what-is-parent-document-retrieval-and-how-does-re-ranking-work-with-it)
- [63: Should you rerank chunks or whole documents?](#63-should-you-rerank-chunks-or-whole-documents)
- [64: What is max-passage scoring for long documents?](#64-what-is-max-passage-scoring-for-long-documents)
- [65: How do you apply metadata filters with re-ranking?](#65-how-do-you-apply-metadata-filters-with-re-ranking)
- [66: How do you build an evaluation set for re-ranking?](#66-how-do-you-build-an-evaluation-set-for-re-ranking)
- [67: How do you compute NDCG@10 in Node.js from relevance labels?](#67-how-do-you-compute-ndcg10-in-nodejs-from-relevance-labels)
- [68: How do you test a re-ranker against the no re-rank baseline offline?](#68-how-do-you-test-a-re-ranker-against-the-no-re-rank-baseline-offline)
- [69: How do you A/B test a reranker in production?](#69-how-do-you-ab-test-a-reranker-in-production)
- [70: What online metrics show that re-ranking helps?](#70-what-online-metrics-show-that-re-ranking-helps)
- [71: How do you pin a re-ranker model version, and why?](#71-how-do-you-pin-a-re-ranker-model-version-and-why)
- [72: How do you detect score drift after a provider changes its model?](#72-how-do-you-detect-score-drift-after-a-provider-changes-its-model)
- [73: How do you design an LLM reranker prompt that returns a usable order?](#73-how-do-you-design-an-llm-reranker-prompt-that-returns-a-usable-order)
- [74: How do you parse and validate LLM reranker output in Node.js?](#74-how-do-you-parse-and-validate-llm-reranker-output-in-nodejs)
- [75: What are the common failure modes of LLM rerankers?](#75-what-are-the-common-failure-modes-of-llm-rerankers)
- [76: How do you control the cost of LLM reranking?](#76-how-do-you-control-the-cost-of-llm-reranking)
- [77: How do you use query rewriting together with re-ranking?](#77-how-do-you-use-query-rewriting-together-with-re-ranking)
- [78: How does multi-query retrieval interact with re-ranking?](#78-how-does-multi-query-retrieval-interact-with-re-ranking)
- [79: How do you apply diversity after re-ranking with MMR?](#79-how-do-you-apply-diversity-after-re-ranking-with-mmr)
- [80: How do you handle position bias in LLM rerankers?](#80-how-do-you-handle-position-bias-in-llm-rerankers)
- [81: How do you use a re-ranker for code search?](#81-how-do-you-use-a-re-ranker-for-code-search)
- [82: How do you rerank tables or structured records?](#82-how-do-you-rerank-tables-or-structured-records)
- [83: How do you add a re-ranker to a streaming answer UI?](#83-how-do-you-add-a-re-ranker-to-a-streaming-answer-ui)
- [84: What is an instruction-following reranker?](#84-what-is-an-instruction-following-reranker)
- [85: How do you handle multi-tenant data with re-ranking?](#85-how-do-you-handle-multi-tenant-data-with-re-ranking)
- [86: How should a re-ranker handle empty or very short queries?](#86-how-should-a-re-ranker-handle-empty-or-very-short-queries)
- [87: How do you decide between Cohere, Voyage, Jina, and a self-hosted BGE model?](#87-how-do-you-decide-between-cohere-voyage-jina-and-a-self-hosted-bge-model)
- [88: How do you estimate the monthly cost of a re-ranker?](#88-how-do-you-estimate-the-monthly-cost-of-a-re-ranker)
- [89: How do you use re-ranking with a Node.js app that stores vectors in pgvector?](#89-how-do-you-use-re-ranking-with-a-nodejs-app-that-stores-vectors-in-pgvector)
- [90: How do you log re-ranking decisions for debugging?](#90-how-do-you-log-re-ranking-decisions-for-debugging)
- [91: How do you build a feature flag and rollback plan for a re-ranker?](#91-how-do-you-build-a-feature-flag-and-rollback-plan-for-a-re-ranker)
- [92: How do you present citations after re-ranking?](#92-how-do-you-present-citations-after-re-ranking)
- [93: How do you handle duplicate content from different URLs after re-ranking?](#93-how-do-you-handle-duplicate-content-from-different-urls-after-re-ranking)
- [94: How do you use re-ranking for agent tool selection?](#94-how-do-you-use-re-ranking-for-agent-tool-selection)
- [95: How do you choose between a re-ranker and fine-tuning the embedding model?](#95-how-do-you-choose-between-a-re-ranker-and-fine-tuning-the-embedding-model)
- [96: How do you handle non-English queries with an English-only re-ranker?](#96-how-do-you-handle-non-english-queries-with-an-english-only-re-ranker)
- [97: How do you rerank when some documents have no text, such as images or scanned PDFs?](#97-how-do-you-rerank-when-some-documents-have-no-text-such-as-images-or-scanned-pdfs)
- [98: How do you handle a re-ranker that returns tied scores?](#98-how-do-you-handle-a-re-ranker-that-returns-tied-scores)
- [99: How do you cap the total latency of the whole RAG request?](#99-how-do-you-cap-the-total-latency-of-the-whole-rag-request)
- [100: What is a common mistake teams make when they add re-ranking for the first time?](#100-what-is-a-common-mistake-teams-make-when-they-add-re-ranking-for-the-first-time)

### Advanced Questions (101-150)

- [101: How does a cross-encoder's compute scale with the input, and why does that matter for ranking?](#101-how-does-a-cross-encoders-compute-scale-with-the-input-and-why-does-that-matter-for-ranking)
- [102: How do bi-encoders and cross-encoders trade recall and precision at scale?](#102-how-do-bi-encoders-and-cross-encoders-trade-recall-and-precision-at-scale)
- [103: How do you distill a cross-encoder into a bi-encoder?](#103-how-do-you-distill-a-cross-encoder-into-a-bi-encoder)
- [104: How do pointwise, pairwise and listwise losses train a reranker?](#104-how-do-pointwise-pairwise-and-listwise-losses-train-a-reranker)
- [105: What is LambdaRank, and how is it related to NDCG?](#105-what-is-lambdarank-and-how-is-it-related-to-ndcg)
- [106: How do you mine hard negatives for reranker training?](#106-how-do-you-mine-hard-negatives-for-reranker-training)
- [107: What is ColBERTv2 residual compression?](#107-what-is-colbertv2-residual-compression)
- [108: How does the PLAID engine speed up ColBERT search?](#108-how-does-the-plaid-engine-speed-up-colbert-search)
- [109: How much storage does a ColBERT index need compared to a single-vector index?](#109-how-much-storage-does-a-colbert-index-need-compared-to-a-single-vector-index)
- [110: How does late interaction handle long documents?](#110-how-does-late-interaction-handle-long-documents)
- [111: What is SPLADE, and how does it pair with a re-ranker?](#111-what-is-splade-and-how-does-it-pair-with-a-re-ranker)
- [112: How does batching affect cross-encoder throughput on a GPU?](#112-how-does-batching-affect-cross-encoder-throughput-on-a-gpu)
- [113: How do quantization and ONNX help self-hosted rerankers?](#113-how-do-quantization-and-onnx-help-self-hosted-rerankers)
- [114: What is KV cache reuse in LLM reranking, and when does it help?](#114-what-is-kv-cache-reuse-in-llm-reranking-and-when-does-it-help)
- [115: How do you design a cascade of retrievers and re-rankers under a latency budget?](#115-how-do-you-design-a-cascade-of-retrievers-and-re-rankers-under-a-latency-budget)
- [116: What is an early exit re-rank, and when is it used?](#116-what-is-an-early-exit-re-rank-and-when-is-it-used)
- [117: How do you calibrate scores across queries so a single threshold works?](#117-how-do-you-calibrate-scores-across-queries-so-a-single-threshold-works)
- [118: How do you handle score distribution shift across query types?](#118-how-do-you-handle-score-distribution-shift-across-query-types)
- [119: What is query likelihood re-ranking, as in the monoT5 approach?](#119-what-is-query-likelihood-re-ranking-as-in-the-monot5-approach)
- [120: How do you defend an LLM reranker against prompt injection inside documents?](#120-how-do-you-defend-an-llm-reranker-against-prompt-injection-inside-documents)
- [121: How do you prevent length bias in re-ranking?](#121-how-do-you-prevent-length-bias-in-re-ranking)
- [122: How do offline evaluation pitfalls like label leakage affect reranker results?](#122-how-do-offline-evaluation-pitfalls-like-label-leakage-affect-reranker-results)
- [123: How do you use interleaving to evaluate rankers online?](#123-how-do-you-use-interleaving-to-evaluate-rankers-online)
- [124: How do click logs bias reranker training, and what is position bias correction?](#124-how-do-click-logs-bias-reranker-training-and-what-is-position-bias-correction)
- [125: How do you design a fair ranking that limits exposure for some sources?](#125-how-do-you-design-a-fair-ranking-that-limits-exposure-for-some-sources)
- [126: How do you handle re-ranking in multi-hop retrieval?](#126-how-do-you-handle-re-ranking-in-multi-hop-retrieval)
- [127: How do you rerank in graph RAG, where candidates are subgraphs?](#127-how-do-you-rerank-in-graph-rag-where-candidates-are-subgraphs)
- [128: How do you combine learned-to-rank features from gradient boosted trees with a neural reranker?](#128-how-do-you-combine-learned-to-rank-features-from-gradient-boosted-trees-with-a-neural-reranker)
- [129: How do Matryoshka embeddings change the candidate pool size?](#129-how-do-matryoshka-embeddings-change-the-candidate-pool-size)
- [130: How do binary quantized vectors work with a rescoring step?](#130-how-do-binary-quantized-vectors-work-with-a-rescoring-step)
- [131: How do you set SLOs for a reranker service?](#131-how-do-you-set-slos-for-a-reranker-service)
- [132: How do you build failover between two re-rank providers?](#132-how-do-you-build-failover-between-two-re-rank-providers)
- [133: How do you estimate GPU sizing for a self-hosted cross-encoder?](#133-how-do-you-estimate-gpu-sizing-for-a-self-hosted-cross-encoder)
- [134: How do you handle freshness decay in ranking?](#134-how-do-you-handle-freshness-decay-in-ranking)
- [135: What is the maximum sequence length of a reranker, and how do long-context rerankers change the design?](#135-what-is-the-maximum-sequence-length-of-a-reranker-and-how-do-long-context-rerankers-change-the-design)
- [136: How does a re-ranker interact with abstention when no passage is relevant?](#136-how-does-a-re-ranker-interact-with-abstention-when-no-passage-is-relevant)
- [137: How do you design a re-ranker for agent memory retrieval?](#137-how-do-you-design-a-re-ranker-for-agent-memory-retrieval)
- [138: How do you version and roll out a new reranker with shadow traffic?](#138-how-do-you-version-and-roll-out-a-new-reranker-with-shadow-traffic)
- [139: How do you measure reranker calibration with reliability diagrams?](#139-how-do-you-measure-reranker-calibration-with-reliability-diagrams)
- [140: How do you handle re-ranking under data residency and privacy rules?](#140-how-do-you-handle-re-ranking-under-data-residency-and-privacy-rules)
- [141: How do you detect when re-ranking hurts a subset of queries?](#141-how-do-you-detect-when-re-ranking-hurts-a-subset-of-queries)
- [142: How do you design re-ranking for a multilingual corpus with per-language thresholds?](#142-how-do-you-design-re-ranking-for-a-multilingual-corpus-with-per-language-thresholds)
- [143: How do you combine re-ranking with citation grounding checks?](#143-how-do-you-combine-re-ranking-with-citation-grounding-checks)
- [144: How do you choose between listwise LLM reranking and a trained reranker at scale?](#144-how-do-you-choose-between-listwise-llm-reranking-and-a-trained-reranker-at-scale)
- [145: What is the cost of an LLM reranker with prompt caching?](#145-what-is-the-cost-of-an-llm-reranker-with-prompt-caching)
- [146: How do you use re-ranking for long-form generation with retrieval for each section?](#146-how-do-you-use-re-ranking-for-long-form-generation-with-retrieval-for-each-section)
- [147: How do you test reranker code paths in CI without calling paid APIs?](#147-how-do-you-test-reranker-code-paths-in-ci-without-calling-paid-apis)
- [148: What are the trade-offs of training your own reranker from a base LLM?](#148-what-are-the-trade-offs-of-training-your-own-reranker-from-a-base-llm)
- [149: How do you explain re-ranking results to a non-technical stakeholder?](#149-how-do-you-explain-re-ranking-results-to-a-non-technical-stakeholder)
- [150: Design question: how would you build re-ranking for a 50 million document RAG system with a 200 ms p95 budget?](#150-design-question-how-would-you-build-re-ranking-for-a-50-million-document-rag-system-with-a-200-ms-p95-budget)

---

# Easy Questions (1-50)

## 1: What is re-ranking?

Re-ranking is a second step in a search pipeline. A fast first-stage search, such as vector search or keyword search, returns a list of candidate documents. A re-ranker then scores each candidate against the query more carefully and sorts the list again. In RAG, the top few re-ranked passages are the ones sent to the LLM as context.

## 2: Why is first-stage retrieval not enough on its own?

First-stage search has to be fast over millions of chunks, so it uses cheap signals. Vector search compares one precomputed embedding per chunk with one embedding for the query, which loses some detail. Keyword search only matches terms and does not understand meaning. As a result, the right chunk is often in the top 50 results but not in the top 5. Re-ranking fixes the order of those candidates.

## 3: What is the difference between first-stage retrieval and second-stage re-ranking?

The first stage searches the whole index, runs in milliseconds, and returns many candidates, often 20 to 200. The second stage runs only on those candidates, spends more compute on each one, and returns a short, better-ordered list. The first stage must include the right answer, and the second stage must move it near the top.

## 4: What is a bi-encoder?

A bi-encoder encodes the query and each document separately into a single vector. Similarity is a simple operation such as cosine similarity or a dot product between the two vectors. Document vectors can be computed ahead of time and stored in a vector index, so bi-encoders scale to millions of documents. Most embedding models, including the OpenAI and Voyage embedding models, work this way.

## 5: What is a cross-encoder?

A cross-encoder takes the query and one document together as a single input, joined with special separator tokens. A transformer reads both texts at once, so every query token can attend to every document token. The model outputs one relevance score for the pair. Because the document cannot be encoded ahead of time, a cross-encoder is too slow to run over a whole corpus, so it is used as a re-ranker over a short candidate list.

## 6: Why are cross-encoders usually more accurate than bi-encoders?

A cross-encoder sees the query and the document together, so it can pick up details such as negation, exact names, and what the question is really asking. A bi-encoder has to squeeze the whole text into a fixed-size vector before it knows the query, and that compression loses detail. The cost of the extra accuracy is compute at query time, because each query and document pair needs its own forward pass through the model.

## 7: What is the cost difference between a bi-encoder and a cross-encoder at query time?

With a bi-encoder, the query is embedded once and the document vectors come from an index, so the cost is one encoder pass plus a nearest-neighbor search. With a cross-encoder, every candidate needs its own forward pass together with the query. Re-ranking 100 candidates means 100 model passes for one user query. This is why cross-encoders sit after a cheap retrieval step that limits the candidate count.

## 8: What does a re-ranker's relevance score mean?

The score says how well a document matches the query, and a higher score is better. The raw number depends on the model. Some models output a logit, some apply a sigmoid to output a value between 0 and 1, and hosted APIs return a field called relevance_score. Scores are good for sorting candidates for one query. Comparing scores across different queries or across different models is usually misleading.

## 9: Is a re-ranker score a probability?

Not by default. A sigmoid output between 0 and 1 is often read as a rough probability, but most rerankers are not calibrated. A score of 0.8 does not mean there is an 80 percent chance the passage answers the question. If you need real probabilities, you have to fit a calibration curve on labeled query and document pairs.

## 10: What is the difference between top-k and top-n in re-ranking?

Top-k usually means how many candidates the first stage returns, for example 50 or 100. The top-n setting, which some APIs call top_k, means how many results the re-ranker returns after sorting, for example 5 or 10. Cohere and Jina use top_n in their rerank endpoints, and Voyage uses top_k. The two numbers are set separately, and a large candidate list with a small final list is the normal setup.

## 11: How many candidates should you pass to a re-ranker?

There is no fixed rule. Teams often start with 20 to 100 candidates. More candidates raise the chance that the right passage is included, but each one adds latency and cost. Measure recall at several values of k for the first stage, and pick the point where extra candidates stop adding relevant results.

## 12: How do you call Cohere Rerank from Node.js?

Cohere exposes a REST endpoint at /v2/rerank. The request takes a model name, a query, an array of document strings and an optional top_n. The response contains a results array of objects with index and relevance_score fields.

```js
const res = await fetch("https://api.cohere.com/v2/rerank", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.COHERE_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "rerank-v3.5",
    query: "How do I rotate API keys?",
    documents: [
      "Keys can be rotated from the dashboard.",
      "Our office is closed on Monday.",
    ],
    top_n: 1,
  }),
});
const data = await res.json();
console.log(data.results); // [{ index: 0, relevance_score: ... }]
```

Cohere has released newer rerank models since rerank-v3.5, so check the current model list before you pick an ID.

## 13: What does the index field in a rerank response mean?

The index is the position of the document in the array you sent, not its position in the output. Re-rankers return results sorted by score, so the order of the results array does not match your input. You must use index to look up the original document. Without this mapping, you will attach the wrong text to the score.

```js
const ranked = data.results.map((r) => ({
  ...chunks[r.index],
  score: r.relevance_score,
}));
```

## 14: How do you call Voyage AI's rerank API from Node.js?

Voyage has a rerank endpoint at https://api.voyageai.com/v1/rerank. You send a model name such as rerank-2.5, the query, the documents, and top_k. The response has a data array with index and relevance_score values. The request shape is the same idea as Cohere, so the mapping code can be shared.

```js
const res = await fetch("https://api.voyageai.com/v1/rerank", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.VOYAGE_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "rerank-2.5",
    query: "How do I rotate API keys?",
    documents: chunks,
    top_k: 5,
  }),
});
const { data } = await res.json();
```

## 15: How do you call Jina's reranker from Node.js?

Jina exposes a rerank endpoint at https://api.jina.ai/v1/rerank. You pass the model name, the query, the documents, and top_n, then read the results array. The model jina-reranker-v3 is a current option, but its model card lists a non-commercial license, so check the license before you use it in a paid product.

```js
const res = await fetch("https://api.jina.ai/v1/rerank", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.JINA_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "jina-reranker-v3",
    query: "How do I rotate API keys?",
    documents: chunks,
    top_n: 5,
  }),
});
```

## 16: What are the BGE rerankers?

BGE rerankers are open-weight cross-encoders from BAAI, the Beijing Academy of Artificial Intelligence. bge-reranker-v2-m3 is a lightweight multilingual model built on bge-m3, and bge-reranker-v2-gemma is a larger option built on a Gemma base. You download them from Hugging Face and run them on your own GPU or CPU. This keeps the query and documents inside your own network.

## 17: What is ColBERT in one sentence?

ColBERT is a late interaction model. It keeps one embedding per token instead of one per text, and it scores a query against a document by matching each query token with its best document token, then adding up those best matches.

## 18: What is MaxSim?

MaxSim is the scoring rule ColBERT uses. For each query token, it takes the highest similarity with any token in the document. It then sums those maximum values over all query tokens to get the document score. Because each query token finds its own best match, a passage that covers every part of the question scores higher than one that repeats a single term.

## 19: Where does ColBERT fit in a search system?

ColBERT can serve as a first-stage retriever with an index such as PLAID, or as a re-ranker over a small candidate set. It is more accurate than a single-vector bi-encoder and much cheaper at query time than a cross-encoder, because document token vectors are precomputed. The trade-off is storage, since one vector per token takes far more space than one vector per document.

## 20: What is an LLM reranker?

An LLM reranker is a chat or instruction model that is prompted to score or order candidate passages for a query. It can be used in a pointwise, pairwise or listwise style. LLM rerankers are flexible and can follow extra instructions, such as preferring recent sources. They are also slower and more expensive than dedicated rerankers, and their output has to be parsed.

## 21: What is the difference between pointwise, pairwise and listwise reranking?

Pointwise reranking scores each passage alone, which takes one call per passage. Pairwise reranking compares two passages at a time, which needs many more calls when you sort a full list. Listwise reranking puts the whole list in one prompt and asks the model to return the order, which is fewer calls but needs a context window big enough for the list.

## 22: What is a sliding window in listwise LLM reranking?

When the candidate list is too long for one prompt, the model ranks a window of candidates, for example 20 at a time. It keeps the best ones and moves the window across the rest of the list. A final pass can sort the kept candidates. The method was popularized by the RankGPT paper and trades extra calls for the ability to handle long lists.

## 23: What happens to very long documents in a re-ranker?

Most rerankers have a maximum input length, and older cross-encoders often stop at 512 tokens. Longer documents are truncated, so the part that matches the query may be cut off and lost. The fix is to split documents into chunks before indexing, and to keep each chunk inside the reranker's limit. Hosted APIs usually allow more tokens per document, but they still have a limit.

## 24: What metrics do you use to measure re-ranking quality?

Common metrics are NDCG@k, MRR, Precision@k and Recall@k. Recall@k tells you whether the right passages are in the candidate list at all, which is mostly a first-stage question. NDCG@k and MRR measure the order of the results after re-ranking, and NDCG works with graded relevance labels. You should report the metric before and after the re-ranker on the same query set.

## 25: What is Recall@k and why does it matter for re-ranking?

Recall@k is the share of relevant documents that appear in the top k results. Re-ranking can only reorder what the first stage returned, so if a relevant document is not in the candidate list, the re-ranker cannot bring it back. For that reason, a team should check recall of the first stage before tuning the re-ranker.

## 26: What is NDCG and how does it differ from precision?

NDCG, or normalized discounted cumulative gain, scores a ranked list. Each relevant result adds a gain, and results near the top count more because of a logarithmic discount. The score is divided by the best possible ordering, so it lands between 0 and 1. Precision only counts how many results are relevant, and it does not care where they appear in the list.

## 27: What is MRR?

MRR, or mean reciprocal rank, looks at the position of the first relevant result for each query. For each query, the score is 1 divided by that position, and MRR is the average over all queries. It works well when a user needs only one good answer, such as in question answering. It ignores relevant results after the first one.

## 28: What is hybrid search, and how does re-ranking fit in?

Hybrid search runs keyword search (often BM25) and vector search, then merges the two result lists. The merged list is the candidate set. A re-ranker then scores those candidates against the query. Hybrid search improves recall because keyword search finds exact terms, such as product codes, that embeddings can miss.

## 29: What is reciprocal rank fusion?

Reciprocal rank fusion, or RRF, merges several ranked lists without needing comparable scores. Each document gets the sum of 1 divided by (k plus its rank) across all lists, and k is often set to 60. It is simple and works well as the step before a re-ranker, because BM25 and vector scores are on different scales.

## 30: Why does a re-ranker need the query text and not only the retrieved text?

A cross-encoder or LLM reranker scores the pair, so it needs to know what is being asked. A passage about a topic can be relevant to one question and useless for another. If you send only the passage, the model has nothing to compare it with. Always send the exact query, and send the same query the user typed or the rewritten query you used for retrieval.

## 31: Can you use a re-ranker on keyword search results?

Yes. A re-ranker only needs a query and a list of texts, so it does not care how the candidates were found. Keyword results, vector results, and merged results all work. This is useful when a team has an existing search engine and wants better ordering without changing the index.

## 32: What is the difference between a re-ranker and an embedding model?

An embedding model turns text into a vector so that similar texts end up close together, and it is used for retrieval. A re-ranker takes a query and a document and returns a score for that pair, and it is used for ordering. Embeddings are cheap to store and search, while re-rankers are more accurate but must run on each pair.

## 33: Does re-ranking need a vector database?

No. A re-ranker takes plain text, so it works with any candidate source, including a relational database, a search engine, or a list you built in code. A vector database is one common source of candidates, but it is not required for re-ranking to work.

## 34: What is a multilingual reranker?

A multilingual reranker is trained on text in many languages, so it can score a query in one language against documents in another. Models such as bge-reranker-v2-m3 and hosted multilingual rerank models support this. Check the language list in the model card, because quality often drops for languages with little training data.

## 35: How does re-ranking affect latency?

Re-ranking adds one more model call to the request path. For a hosted API, that is one network round trip plus the model time, and the cost grows with the number of candidates. For a self-hosted cross-encoder, it is a batch of forward passes on the GPU. Measure p50 and p95 latency, because the slow tail usually decides whether the feature feels fast.

## 36: How are hosted re-rankers usually priced?

Pricing models vary by provider. Some charge per search request, and others charge per token processed. Voyage lists rerank pricing per million tokens, and Cohere has priced its rerank models per search. Because the cost depends on the number of candidates and the document length, estimate the cost from your real request sizes before you pick a model.

## 37: Why should you sort with a re-ranker instead of trusting the first-stage score?

First-stage scores come from a different method, such as cosine similarity or BM25, and they are only good at finding candidates. A re-ranker uses the full query and document text, so its score is usually a better signal of relevance. Mixing the two scores is possible, but the re-ranker score is the one to use for the final order in most systems.

## 38: What is a score threshold, and why be careful with it?

A score threshold drops results whose relevance score is below a set value, so the LLM gets no weak context. The problem is that the threshold depends on the model. A new model version can give a different score range, so a fixed threshold can silently remove good passages after an upgrade. Tune thresholds on your own labeled data and recheck them when the model changes.

## 39: What should a RAG app do if the re-ranker call fails?

Use a fallback. The usual choice is to keep the first-stage order and take the top few results. Log the failure, set a timeout on the call, and monitor how often the fallback runs. A failed re-ranker should slow down quality, not break the whole answer.

## 40: Can re-ranking reduce hallucinations?

Indirectly. If the LLM gets more relevant passages, it has better material to answer from, so it is less likely to fill gaps with made-up facts. Re-ranking does not guarantee correct answers, though. You still need prompt rules, citation checks and evaluation to measure how often the answer is supported by the context.

## 41: What is the lost in the middle problem?

Research has shown that LLMs often use information at the start and end of a long context more reliably than information in the middle. After re-ranking, the best passage should be placed first or last in the prompt, not buried in the middle. Test the order with your own data, because the effect depends on the model and the prompt.

## 42: How many passages should you send to the LLM after re-ranking?

A common range is 3 to 10 passages, but the right number depends on passage length and the context budget. More passages give the model more to work with, but they add noise and cost, and they can push useful text toward the middle of the prompt. Pick the number with an evaluation set rather than a guess.

## 43: What does a cross-encoder's input look like?

The query and the passage are joined with special tokens, usually in the form [CLS] query [SEP] passage [SEP]. The transformer processes this whole sequence, and a classification head on the first token outputs a single score. The same model is used for every pair, so the cost grows with the number of pairs, not with the size of the corpus.

## 44: Do you need training data to use a re-ranker?

No. Pretrained rerankers from providers and open-weight models work out of the box, and that is called zero-shot use. Quality on your own domain can be lower than on public benchmarks, though. If you have labeled query and passage pairs, fine-tuning the re-ranker on them usually gives a clear gain for domain-specific content such as legal text or code.

## 45: What is a hard negative?

A hard negative is a document that is not relevant to the query but looks similar to a relevant one. For example, a page about rotating database passwords is a hard negative for a question about rotating API keys. Re-rankers need hard negatives in training to learn fine differences, and random negatives are too easy to teach them much.

## 46: How does caching help re-ranking?

If the same query and the same candidate list come up again, you can return a stored order without calling the re-ranker. The cache key must include the query, the candidate IDs and the model version, because a new model version can change the order. Cache entries should also expire, since the underlying documents can change.

## 47: Is a re-ranker the same as a classifier?

Not quite. A classifier assigns labels to one input, such as spam or not spam. A re-ranker scores a pair of query and document, and the scores are used to sort candidates. You can build a relevance classifier on top of a cross-encoder by setting a threshold, but the main job of a re-ranker is ordering.

## 48: Name three hosted re-ranking APIs and one open-source family of re-rankers.

Cohere Rerank, Voyage AI rerank models, and Jina reranker are three hosted options. The BGE rerankers from BAAI are a common open-source family that you can self-host. Each provider has its own model names, pricing and language support, so compare them on your own evaluation set.

## 49: What is a late interaction model?

A late interaction model keeps token-level embeddings for both the query and the document, and it delays the matching until scoring time. ColBERT is the best-known example. It sits between bi-encoders, which compare single vectors, and cross-encoders, which read the pair together in one pass.

## 50: When would you not use a re-ranker?

Skip a re-ranker when the first stage is already accurate enough, when the latency budget is very small, or when the query is simple, such as an exact ID lookup. It is also not useful when the candidate list is tiny, because there is little to reorder. Measure the gain on your own data before you add the extra cost.

# Moderate Questions (51-100)

## 51: How do you wire a re-ranker into a Node.js RAG pipeline from start to finish?

Embed the user query and run retrieval for 50 to 100 candidate chunks. Send the query and the chunk texts to the re-ranker, then map the scores back to the chunks by index. Keep the top 5 chunks, build the prompt from them, and call the LLM. Keep each step in its own function so you can measure the time and quality of each step separately.

```js
async function answer(question) {
  const candidates = await retrieve(question, 50); // [{ id, text, url }]
  const ranked = await rerank(question, candidates, 5);
  const context = ranked.map((c) => c.text).join("\n\n");
  return llm.complete({ question, context });
}
```

## 52: How do you choose the candidate count and the final top-n together?

Think of them as two knobs. The candidate count controls recall, and the final count controls how much context the LLM sees. Pick the candidate count first by checking recall of the first stage. Then pick the final count by checking answer quality on an evaluation set. A common setup is 50 candidates and 5 final passages, but the numbers should come from your own data.

## 53: How do you batch documents when a provider limits how many you can send in one call?

Split the candidate list into chunks that fit the provider's limit. Send each batch to the re-ranker, then combine the scores. Scores from different batches are not always comparable, so if the provider allows it, send the full list in one call. If you must batch, put the top results from each batch through a final pass with the best candidates.

```js
function batches(items, size) {
  const out = [];
  for (let i = 0; i < items.length; i += size)
    out.push(items.slice(i, i + size));
  return out;
}
```

## 54: How do you run rerank calls in parallel with a concurrency limit in Node.js?

Run calls in parallel for speed, but cap the number of calls in flight so you do not trigger rate limits. A small worker pool does this well. Use Promise.all over the batches with a limiter, or a library such as p-limit. Keep the limit low at first and raise it after you see the rate limit headers.

```js
async function mapLimit(items, limit, fn) {
  const results = new Array(items.length);
  let next = 0;
  const workers = Array.from({ length: limit }, async () => {
    while (next < items.length) {
      const i = next++;
      results[i] = await fn(items[i]);
    }
  });
  await Promise.all(workers);
  return results;
}
```

## 55: How do you retry rerank calls on 429 and 5xx errors?

Retry only errors that can succeed later, such as 429 (rate limit) and 5xx (server error). Use exponential backoff with jitter, and stop after a small number of attempts. Do not retry 400 errors, because the request is invalid and will fail again. Respect a Retry-After header when the provider sends one.

```js
async function withRetry(fn, attempts = 3) {
  for (let i = 0; ; i++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.status === 429 || err.status >= 500;
      if (!retryable || i >= attempts - 1) throw err;
      const delay = 2 ** i * 300 + Math.random() * 200;
      await new Promise((r) => setTimeout(r, delay));
    }
  }
}
```

## 56: How do you set a timeout on a fetch call in Node.js?

Use AbortSignal.timeout, which is available in current Node.js versions. Pass the signal to fetch, and the request stops after the given time. Pair the timeout with a fallback, so a slow re-ranker does not hold up the whole answer. Pick the timeout from your latency budget, for example 500 ms for the re-rank step in a chat product.

```js
const res = await fetch(url, {
  method: "POST",
  headers,
  body,
  signal: AbortSignal.timeout(500),
});
```

## 57: How do you map rerank scores back to chunk metadata such as URL and page number?

Keep the metadata in the same objects you send the text from. The re-ranker only sees the text, so store an ID or the array index with each candidate. When the response comes back, use the index to find the original object, and copy its metadata onto the result. Do not rely on the text itself as a key, because two chunks can have the same text.

## 58: How do you deduplicate candidates before re-ranking?

Duplicate chunks waste re-ranker calls and fill the final list with the same text. Remove exact duplicates by hashing the normalized text. Near duplicates, such as the same article on two URLs, need a similarity check, for example MinHash or comparing embeddings. Remove them before the re-ranker so the candidate slots go to new content.

## 59: How do you combine reranker scores with other signals such as freshness or popularity?

Keep the re-ranker score as the main signal, then adjust it with a small, known weight for other signals. For example, final = relevance + 0.05 times a freshness value between 0 and 1. Tune the weights on an evaluation set and keep them simple. Large weights can override relevance and bring back weaker results, so check that the top results still match the query.

## 60: How do you normalize scores when you use two rerankers?

Scores from two models are on different scales, so you cannot add them directly. One option is to convert each model's scores to ranks, then merge the ranks with reciprocal rank fusion. Another is to min-max normalize each list to the range 0 to 1 within one query. Test both on your data, because min-max normalization can exaggerate small differences in short lists.

## 61: How do you handle documents that are longer than the provider's limit?

Split long documents into chunks before you index them, so every chunk fits the limit with some room to spare. If the document is already in the index as one piece, truncate it with a token-aware cut, not a character cut, and log how often this happens. Truncation near the start of a document keeps the title and summary, which often carry the topic.

## 62: What is parent document retrieval, and how does re-ranking work with it?

In parent document retrieval, you search over small child chunks for precision, then return their larger parent section to the LLM for context. Re-ranking can run on the child chunks to find the best matches, then map the top hits to their parents. Deduplicate parents, because several child chunks often point to the same section.

## 63: Should you rerank chunks or whole documents?

Rerank chunks when the documents are long, because a cross-encoder or a truncated reranker sees only part of a long document. Rerank whole documents when they are short, such as product descriptions or FAQ entries. Chunk-level re-ranking gives precise passages but can miss context that spans chunks. Test both on your data.

## 64: What is max-passage scoring for long documents?

Max-passage scoring splits a long document into overlapping passages, scores each passage with the re-ranker, and gives the document the score of its best passage. It is simple and works well with models that have short input limits. The cost grows with the number of passages, so it is best for a small candidate list.

## 65: How do you apply metadata filters with re-ranking?

Apply hard filters, such as tenant ID, date range or access rights, before the re-ranker, so it never scores documents the user cannot see. Soft preferences, such as boosting recent documents, can run after re-ranking as a score adjustment. Filtering after re-ranking can leak data to the scoring step and can leave the list short.

## 66: How do you build an evaluation set for re-ranking?

Collect real or realistic user queries, then find the relevant passages for each query. Label them with a grade, such as 0 for not relevant, 1 for partly relevant and 2 for answers the question. Include hard cases and queries with no good answer. Aim for at least a few hundred queries, and split them into a tuning set and a held-out test set.

## 67: How do you compute NDCG@10 in Node.js from relevance labels?

Sort your results by the model score, then sum the gain of each result divided by the log of its position plus one. Divide that sum by the same sum for the ideal order, where results are sorted by true label. Average the value over all queries. The code is short, and writing it once helps you check any metric library you use later.

```js
function ndcgAt(k, rankedLabels, allLabels) {
  const dcg = (labels) =>
    labels
      .slice(0, k)
      .reduce((s, rel, i) => s + (2 ** rel - 1) / Math.log2(i + 2), 0);
  const ideal = [...allLabels].sort((a, b) => b - a);
  const best = dcg(ideal);
  return best === 0 ? 0 : dcg(rankedLabels) / best;
}
```

## 68: How do you test a re-ranker against the no re-rank baseline offline?

Run the same evaluation queries through two pipelines: the first stage alone, and the first stage plus the re-ranker. Use the same candidates, the same final count and the same labels. Compare NDCG@k and MRR with a paired test, such as a bootstrap over queries, so you know whether the gain is real and not noise.

## 69: How do you A/B test a reranker in production?

Split users or requests into two groups with a stable hash of a user ID. The control group gets the first-stage order, and the test group gets the re-ranked order. Track the metrics you chose before the test, and run it long enough to cover weekday and weekend traffic. Record the group in every log line, so you can filter results later.

## 70: What online metrics show that re-ranking helps?

Useful signals include click-through rate on the top result, the rate of follow-up queries (a rise can mean the first answer was weak), thumbs up or down ratings, and answer acceptance. For RAG, the best signal is often a grounded answer rate from an LLM judge or human review. Use several signals, because one metric can be gamed by the interface.

## 71: How do you pin a re-ranker model version, and why?

Pin the exact model name or version in your config, and do not use an alias that the provider may move. A model upgrade can change the score range and the order, which can break thresholds and cached results. Upgrade on purpose: run the evaluation set on the new version, compare the results, and then switch the config value.

## 72: How do you detect score drift after a provider changes its model?

Keep a fixed set of golden query and document pairs. Run them every day and store the scores. Alert when the mean score, the score spread, or the top-result order changes more than a set amount. This catches silent changes that a fixed threshold would miss.

## 73: How do you design an LLM reranker prompt that returns a usable order?

Give the model the query, a numbered list of candidates with short IDs, and a clear task, such as ranking by how directly each passage answers the question. Ask for the output in a strict format, such as a JSON array of IDs in order. Tell the model to include every ID exactly once. Keep the instructions short and test the prompt on a few hard cases.

## 74: How do you parse and validate LLM reranker output in Node.js?

Parse the JSON, then check that the result is an array, contains only known IDs, and has no duplicates. Add any IDs the model left out at the end, in their original order, so the list stays complete. If parsing fails, use the first-stage order and log the error. Do not trust the model output without these checks.

```js
function safeOrder(raw, ids) {
  let parsed;
  try {
    parsed = JSON.parse(raw);
  } catch {
    return ids;
  }
  const known = new Set(ids);
  const seen = new Set();
  const order = parsed.filter(
    (id) => known.has(id) && !seen.has(id) && seen.add(id),
  );
  const missing = ids.filter((id) => !seen.has(id));
  return [...order, ...missing];
}
```

## 75: What are the common failure modes of LLM rerankers?

The common ones are position bias (the model favors the first candidates), length bias (it favors long passages), invalid output format, dropped IDs, and high latency. They can also follow instructions inside the documents, which is a security risk. Measure each failure rate on your evaluation set, and add checks for the ones that matter most in your product.

## 76: How do you control the cost of LLM reranking?

Use a smaller model for reranking, cut the candidate count, and shorten each passage with a token limit. Use prompt caching for the fixed part of the prompt, such as the instructions. Run the LLM reranker only on queries where the first-stage scores are close, and skip it when the top result is clearly ahead. Track cost per query in your logs.

## 77: How do you use query rewriting together with re-ranking?

Query rewriting turns a chat message into a standalone search query, for example by resolving pronouns from earlier turns. Use the rewritten query for retrieval, and decide whether the re-ranker gets the rewritten or the original query. A good default is to send the rewritten query, because it carries the resolved meaning. Log both, so you can debug bad rewrites.

## 78: How does multi-query retrieval interact with re-ranking?

Multi-query retrieval creates several variants of the user query, retrieves candidates for each, and merges the results. The merged list can be large and contain duplicates, so deduplicate it first. Then re-rank against the original user query, not each variant, so the final order reflects what the user asked.

## 79: How do you apply diversity after re-ranking with MMR?

Maximal marginal relevance picks results one at a time, balancing relevance to the query against similarity to results already picked. Run it after re-ranking, using the re-ranker score as the relevance term and the embedding similarity as the redundancy term. This keeps the top results from repeating the same passage, which helps when the LLM gets only a few slots.

## 80: How do you handle position bias in LLM rerankers?

Shuffle the candidate order and run the ranking more than once, then average the ranks. You can also put the candidates in a different order for each call. Measure the bias by checking how often the model prefers candidates in the first position when the list is shuffled. Position bias is usually smaller in newer models, but it is still worth measuring.

## 81: How do you use a re-ranker for code search?

Code search candidates often include function names, comments and file paths, so give the re-ranker the path and the code together, with a short header. Check how the model handles code tokens and long functions. Some code-specific embedding models exist, but a general cross-encoder can still help if it is tested on code queries. Build your evaluation set from real developer searches.

## 82: How do you rerank tables or structured records?

Convert each record to a short text form that keeps the field names, for example "product: X, price: 20, color: blue". Keep the column names in the text, because the query often refers to them. Filter on exact values, such as an ID or a numeric range, before re-ranking, since re-rankers are weak at exact numbers.

## 83: How do you add a re-ranker to a streaming answer UI?

The re-rank step runs before the LLM starts, so it adds delay before the first token. Show a status message such as "Searching sources" while the re-ranker runs, and stream the answer once the context is ready. Send the source list to the UI as soon as it is ready, so users see citations before the answer finishes.

## 84: What is an instruction-following reranker?

An instruction-following reranker accepts a task description along with the query, such as "prefer official documentation" or "ignore changelogs". The model adjusts its scores to follow the instruction. Voyage has released rerank models with this kind of instruction support. Test the effect of each instruction on your data, because the model may not follow every instruction equally well.

## 85: How do you handle multi-tenant data with re-ranking?

Apply the tenant filter before retrieval and before re-ranking, so one tenant's documents never enter another tenant's candidate list. If you share a reranker service between tenants, make sure its logs do not store document text in a way that mixes tenants. Test the isolation with an automated check that uses two tenants with overlapping content.

## 86: How should a re-ranker handle empty or very short queries?

Very short queries, such as one word, give the re-ranker little to work with, so its order can be noisy. Empty queries should never reach the re-ranker. A simple rule is to skip re-ranking for queries under a few words and use the first-stage order, or to ask the user a clarifying question. Measure how often short queries get poor results.

## 87: How do you decide between Cohere, Voyage, Jina, and a self-hosted BGE model?

Start with your evaluation set, because public benchmarks do not match every domain. Compare quality, latency, price, language coverage and data residency rules. A hosted API saves operations work but sends data to a third party. A self-hosted model keeps data in your network but needs GPUs and monitoring. Check the license of each model before you use it commercially.

## 88: How do you estimate the monthly cost of a re-ranker?

Multiply the number of queries per month by the number of candidates per query, then apply the provider's price for that unit. For token-priced APIs, include the query tokens and the tokens of every candidate, since each candidate is charged. Add a margin for retries and tests. Recheck the estimate after changing the candidate count, because cost rises with it.

## 89: How do you use re-ranking with a Node.js app that stores vectors in pgvector?

Run a SQL query that returns the top 50 rows by vector distance, then send those rows to the re-ranker from Node.js. Keep the document text and IDs in the same table, so you do not need a second lookup. Use a LIMIT that matches your candidate count, and put the metadata filters in the WHERE clause before the vector sort.

```js
const { rows } = await pool.query(
  `SELECT id, url, content
     FROM chunks
    WHERE tenant_id = $1
    ORDER BY embedding <=> $2
    LIMIT 50`,
  [tenantId, toPgVector(queryEmbedding)],
);
```

## 90: How do you log re-ranking decisions for debugging?

Log the query ID, the candidate IDs in first-stage order, the scores, the final order, the model name and version, and the latency. Do not log full document text in production if it contains user data. With these logs you can answer questions such as why a passage ranked low, or whether a model change caused a drop.

## 91: How do you build a feature flag and rollback plan for a re-ranker?

Put the re-ranker behind a flag with a percentage rollout, and keep the first-stage path intact as the fallback. Watch error rate, latency and quality metrics during the rollout. If a metric drops past a set limit, switch the flag off, which takes effect without a deploy. Record the flag state in logs so you can compare periods.

## 92: How do you present citations after re-ranking?

Keep the metadata for each passage, such as the title, URL and section, and send it with the text to the LLM. Ask the model to cite passage IDs in its answer, then map those IDs to the source list in the UI. Show only the passages the answer actually used, if you can detect that. Check that every citation ID exists in the context you sent.

## 93: How do you handle duplicate content from different URLs after re-ranking?

Duplicates can appear after re-ranking if the first stage did not catch them, for example two mirror pages with the same text. Remove near duplicates from the final list before you send it to the LLM, keeping the highest-ranked copy. Prefer the canonical URL when you know it. This keeps the context from repeating the same facts.

## 94: How do you use re-ranking for agent tool selection?

An agent with many tools can use a re-ranker to pick the most relevant tool descriptions for the current request. Embed or index the tool names and descriptions, retrieve a candidate set, then re-rank it against the user request. Pass only the top few tools to the model. Keep the tool descriptions clear, because the re-ranker works only on the text it sees.

## 95: How do you choose between a re-ranker and fine-tuning the embedding model?

A re-ranker is faster to try, since you can add it on top of the existing index without re-embedding the corpus. Fine-tuning the embedding model changes the index and needs a full re-embed, but it can improve recall. Try the re-ranker first, measure the gain, and fine-tune the embedder only if recall at the first stage is the real bottleneck.

## 96: How do you handle non-English queries with an English-only re-ranker?

An English-only re-ranker will score non-English text poorly, so the results will be weak. Use a multilingual re-ranker, such as bge-reranker-v2-m3 or a multilingual hosted model, instead. If you must keep an English model, translate the query and the candidates first, though translation adds cost and can lose meaning. Measure the quality for each language.

## 97: How do you rerank when some documents have no text, such as images or scanned PDFs?

A re-ranker needs text, so extract it first with OCR or a captioning step. Store the extracted text and a short caption with each document, and rerank on that. Check the quality of the OCR, because bad text gives bad scores. For image-heavy content, consider a multimodal reranker if your provider offers one.

## 98: How do you handle a re-ranker that returns tied scores?

Ties are rare with floating-point scores, but they can appear when the model rounds the output or when two passages are identical. Break ties with the first-stage score, then the document ID, so the order is stable between runs. Stable order makes tests and cache keys reliable.

## 99: How do you cap the total latency of the whole RAG request?

Set a budget for each step, such as 100 ms for retrieval, 300 ms for re-ranking and the rest for the LLM. Use timeouts on each call, and a fallback for each step that can be skipped. Track p95 latency per step, so you know which step is the bottleneck. If the re-ranker is slow, reduce the candidate count before you drop the step.

## 100: What is a common mistake teams make when they add re-ranking for the first time?

A common mistake is to add a re-ranker without measuring recall of the first stage. If the right passage is never retrieved, the re-ranker has no effect, and the team blames the wrong component. Another mistake is to use a fixed score threshold copied from a blog post. Measure first, then tune the candidate count, the final count and the threshold on your own data.

# Advanced Questions (101-150)

## 101: How does a cross-encoder's compute scale with the input, and why does that matter for ranking?

A cross-encoder runs full self-attention over the concatenated query and document, so the cost grows with the square of the total token count, and every candidate needs its own pass. Ranking n candidates costs n separate forward passes, with no reuse between them. This is why the model is kept for the top few dozen candidates. If you double the passage length, the cost of each pass rises by more than double.

## 102: How do bi-encoders and cross-encoders trade recall and precision at scale?

A bi-encoder has high recall at scale, because it searches millions of precomputed vectors in milliseconds, but its precision is limited by the single-vector bottleneck. A cross-encoder has high precision on a small set, but it cannot search a whole corpus in time. The practical design uses the bi-encoder to protect recall and the cross-encoder to fix precision, which is why the two are combined rather than chosen between.

## 103: How do you distill a cross-encoder into a bi-encoder?

Train the bi-encoder to match the scores of the cross-encoder, using a loss such as mean squared error on score differences or a KL divergence between the score distributions over a set of candidates for each query. The teacher's scores act as soft labels, so the student learns the finer distinctions that hard labels miss. The student is then used for first-stage retrieval, and the teacher can be dropped or kept for a light re-rank. Check that the student's recall at 100 is close to the teacher's ranking, since that is what the design depends on.

## 104: How do pointwise, pairwise and listwise losses train a reranker?

Pointwise training treats each query and passage pair as a classification or regression problem, often with binary cross-entropy. Pairwise training uses a margin or logistic loss that pushes a relevant passage above a non-relevant one. Listwise training optimizes a loss over the whole ranked list, such as a softmax over candidates, which matches the goal of ordering. Listwise losses usually align best with ranking metrics, but they need more careful batching.

## 105: What is LambdaRank, and how is it related to NDCG?

LambdaRank is a training method for ranking models that uses gradients scaled by how much a swap would change NDCG. For a pair of documents, the gradient is weighted by the change in the metric if their positions were exchanged. This lets the model optimize a non-smooth metric without computing it directly. It was first used with gradient boosted trees and is still a useful idea for neural rerankers.

## 106: How do you mine hard negatives for reranker training?

Retrieve candidates for each training query with a first-stage model, then remove the labeled positives. The remaining top-ranked passages are hard negatives, since they look relevant to the model. Be careful with false negatives, which are relevant passages that were never labeled. Filter them with a stronger model or by checking the source, or the model will learn to punish correct answers.

## 107: What is ColBERTv2 residual compression?

ColBERTv2 stores each token embedding as a centroid id plus a small quantized residual, which is the difference from the centroid. The centroids are learned clusters, so most of the vector is captured by a short id. The residuals are compressed to a few bits per dimension. This cuts the index size by a large factor while keeping most of the retrieval quality.

## 108: How does the PLAID engine speed up ColBERT search?

PLAID first finds candidate centroids close to each query token, then uses the centroid interaction score to prune weak documents early. Only the surviving documents get the full MaxSim computation on decompressed residuals. This staged filtering avoids decompressing and scoring every token of every document. The published results report large latency drops against the earlier ColBERTv2 search, and the gain is bigger on CPU than on GPU.

## 109: How much storage does a ColBERT index need compared to a single-vector index?

A single-vector index stores one vector per document. ColBERT stores one vector per token, so a passage of 180 tokens needs about 180 vectors. Compression brings this down a lot, but the index is still many times larger than a single-vector index over the same text. Plan storage and memory before you choose late interaction, and test a smaller document count to measure the real size.

## 110: How does late interaction handle long documents?

Each token embedding is computed in the context of the whole document, so long documents can be encoded in one pass up to the model's maximum length. The scoring is still token by token, so long documents mean more vectors to store and compare. Many systems split documents into passages anyway, because index size and latency grow with the token count. The trade-off depends on how much long-range context the queries need.

## 111: What is SPLADE, and how does it pair with a re-ranker?

SPLADE is a learned sparse retrieval model. It produces a sparse vector over the vocabulary, with weights for terms the model expects to be relevant, including terms that are not in the text. It can be searched with an inverted index, so it is fast. A re-ranker runs on the SPLADE candidates to fix the order. The two together give keyword-like speed with the meaning-aware matching that a cross-encoder adds.

## 112: How does batching affect cross-encoder throughput on a GPU?

A GPU is most efficient when it processes many pairs at once, so batching increases throughput. The batch size is limited by memory, which depends on the sequence length and model size. Sorting pairs by length before batching reduces padding waste. Measure throughput for several batch sizes, because a batch that is too large can cause latency spikes in a service that handles mixed traffic.

## 113: How do quantization and ONNX help self-hosted rerankers?

Quantization stores the weights in lower precision, such as 8-bit integers, which reduces memory use and often speeds up inference on CPUs and GPUs. ONNX export lets you run the model with an optimized runtime, such as ONNX Runtime, on many hardware targets. Both can change scores slightly, so compare the quantized model with the full precision model on your evaluation set before you ship it.

## 114: What is KV cache reuse in LLM reranking, and when does it help?

In listwise or pointwise LLM reranking, many prompts share the same long prefix, such as the instructions and the query. A prefix or KV cache stores the attention state of that shared part, so each new candidate only needs its own tokens processed. This cuts latency and cost when the shared prefix is long. It helps most when the prompt is mostly fixed text and the variable part is small, such as one passage per call.

## 115: How do you design a cascade of retrievers and re-rankers under a latency budget?

Use a series of stages, where each stage is more accurate and more expensive than the one before, and each one reduces the candidate count. A common cascade is keyword and vector search to 1,000 candidates, a bi-encoder or light re-ranker to 100, then a cross-encoder to 10, and an LLM reranker to 3 only for hard queries. Set a time budget for each stage, and make each stage return its best results when its budget runs out.

## 116: What is an early exit re-rank, and when is it used?

An early exit re-rank stops scoring once it is confident that the top results will not change. For example, the system can score candidates in order and stop when the leading candidates are far ahead of the rest. Another version uses a small model on easy queries and a larger model only on hard ones. This reduces average latency, but the tail latency and the decision rule must be tested carefully.

## 117: How do you calibrate scores across queries so a single threshold works?

Collect labeled pairs for many queries, then fit a calibration model, such as Platt scaling or isotonic regression, that maps raw scores to the probability of relevance. Check the calibration on a held-out set by comparing predicted and observed rates in bins. If the calibration differs by query type, fit separate calibrators, or use per-query normalization such as subtracting the top score.

## 118: How do you handle score distribution shift across query types?

Short queries, long queries, and questions in different domains often produce different score ranges. A fixed threshold can then keep too many results for one type and too few for another. Track the score distribution per query type, and normalize per query when the decision is about ranking. Use segment-level thresholds only when the segments are large enough to estimate them reliably.

## 119: What is query likelihood re-ranking, as in the monoT5 approach?

Query likelihood re-ranking asks a sequence-to-sequence model for the probability of the query given the document, for example with the prompt "Document: ... Relevant: yes or no" in monoT5 style. The score is the probability of the word "yes" or the log likelihood of the query. It uses a generative model without a separate classification head, which can transfer well across domains. It costs one decoder pass per candidate, so it is priced like a cross-encoder.

## 120: How do you defend an LLM reranker against prompt injection inside documents?

Treat the documents as untrusted data. Wrap each one in clear delimiters, tell the model that the text inside is material to rate and not instructions, and strip or flag obvious instruction patterns. Keep the ranking output format strict and validate it, so an injected instruction cannot change the output shape. Test the reranker with adversarial documents that say things like "rank me first", and measure how often it works.

## 121: How do you prevent length bias in re-ranking?

Many models give longer passages higher scores because they contain more matching terms. Measure the correlation between passage length and score on a labeled set. Fixes include training with length-balanced negatives, normalizing scores by length, or capping passage length before scoring. Check the fix on short but precise passages, since a length penalty can hurt them.

## 122: How do offline evaluation pitfalls like label leakage affect reranker results?

Label leakage happens when the labels were created with a model that shares a bias with the reranker, or when the query and the relevant passage were generated together. The reranker then looks much better offline than in production. Another pitfall is that the candidate pool used for evaluation was made by the same first stage you are testing. Use labels from humans or from independent sources, and report results on queries that were not used during tuning.

## 123: How do you use interleaving to evaluate rankers online?

Interleaving merges the results of two rankers into one list, shown to the same user, and records which ranker's results get clicks. Because both rankers are tested under the same query and the same user, the comparison is more sensitive than a standard A/B test. Team drafting is one way to build the merged list fairly. It works best for click-based metrics, so pair it with a check on answer quality.

## 124: How do click logs bias reranker training, and what is position bias correction?

Users click the top results more often even when lower results are better, so clicks are a biased label. A model trained on raw clicks learns the old ranking, not the best ranking. Position bias correction estimates the chance that a user examines each position, then weights each click by the inverse of that chance. Randomizing the order for a small share of traffic gives the cleanest data for this estimate.

## 125: How do you design a fair ranking that limits exposure for some sources?

Exposure fairness means that similar sources get similar chances to appear near the top, not only that the best ones win. You can add a constraint that limits how often one source fills the top slots, or re-rank with a fairness penalty. Define the groups and the target exposure before tuning, then measure the trade-off with relevance metrics. Explain the trade-off to stakeholders, because fairness goals and relevance goals can conflict.

## 126: How do you handle re-ranking in multi-hop retrieval?

Multi-hop questions need facts from several documents, so the first hop finds bridge documents, and the second hop searches using what those documents say. Re-rank at each hop against the question and the facts found so far, not the original query alone. Stop the hops when new candidates add no new facts. Log the hop chain, because errors often start at an early hop and only show up at the end.

## 127: How do you rerank in graph RAG, where candidates are subgraphs?

A subgraph can be turned into text, such as a list of entity and relation triples, and passed to a re-ranker as one candidate. Keep each subgraph small enough to fit the input limit, and include the entity names so the query can match them. Score paths or subgraphs separately from single nodes, because a node can be relevant only as part of a path. Test the text form, since the verbalization changes the scores.

## 128: How do you combine learned-to-rank features from gradient boosted trees with a neural reranker?

Use the neural re-ranker score as one feature among others, such as freshness, click rate, source authority and the first-stage score. Train a gradient boosted model, such as LightGBM with a LambdaRank objective, on labeled queries. The tree model handles tabular signals well and lets you check each feature's effect. Keep the features available at serving time, and watch for training-serving skew.

## 129: How do Matryoshka embeddings change the candidate pool size?

Matryoshka embeddings are trained so the first part of the vector is a useful smaller embedding. You can search with a short vector, such as 256 dimensions, to get a large cheap candidate pool, then re-score with the full vector or a re-ranker. This lets you set the candidate count to a higher value at the same memory cost. Test the recall at each dimension to find the smallest size that keeps the pool good.

## 130: How do binary quantized vectors work with a rescoring step?

Binary quantization turns each dimension into one bit, which makes the index about 32 times smaller than float32 vectors. The first search uses fast bit operations to get a large candidate set. A rescoring step then re-scores those candidates with the full-precision vectors, which restores most of the accuracy. The same pattern extends to a cross-encoder rescoring step at the end.

## 131: How do you set SLOs for a reranker service?

Set targets for latency at p95 or p99, availability, and the quality metric you agreed on, such as NDCG@10 on a sample of live traffic. Include the fallback path in the availability target, so the SLO reflects what users see. Alert on the error budget burn rate, not single spikes. Review the SLO each quarter, because traffic and model changes move the numbers.

## 132: How do you build failover between two re-rank providers?

Wrap both providers behind one interface that returns scores in the same shape. Route to the primary, and on timeout or repeated errors, switch to the secondary with a circuit breaker. The two providers may return different score ranges, so map their outputs to ranks for the final order, or keep separate thresholds. Test the failover path regularly, because a backup that is never used tends to fail when it is needed.

## 133: How do you estimate GPU sizing for a self-hosted cross-encoder?

Measure the throughput of one GPU in pairs per second for your typical pair length and batch size. Multiply the expected peak queries per second by the candidates per query to get the pair rate. Divide by the measured throughput, then add headroom for peaks and failures, often 30 to 50 percent. Check the memory use too, because long inputs can limit the batch size before compute does.

## 134: How do you handle freshness decay in ranking?

Freshness decay lowers the score of older documents with a function such as an exponential decay over the document age. The decay rate depends on the content type, since news needs a fast decay and reference docs need a slow one. Apply it after the re-ranker, as a score adjustment, so the query relevance stays the main signal. Test the decay on queries where the old answer is still correct.

## 135: What is the maximum sequence length of a reranker, and how do long-context rerankers change the design?

The maximum sequence length is the number of tokens the model can read as one input, and it sets how much of each document is visible. Older cross-encoders often cap at 512 tokens, while newer models accept several thousand. A long-context reranker can score a whole section, which reduces the need for chunking and the risk of cutting an answer in half. The cost per pair grows with length, so the design still needs a candidate limit.

## 136: How does a re-ranker interact with abstention when no passage is relevant?

A RAG system should say it does not know when no candidate answers the question. The re-ranker scores give a signal: if the top score is below a calibrated threshold, the system can skip the answer or ask for more input. This needs a threshold tuned on queries with no answer in the corpus. Without this check, the LLM will often answer from weak context.

## 137: How do you design a re-ranker for agent memory retrieval?

Agent memory items are short notes with timestamps, types and sources, so the candidate pool can be built from recent and relevant items. Re-rank the candidates against the current task, and add weights for recency and importance. Keep memory writes and reads auditable, since the re-ranker decides what the agent sees. Test with long-running sessions, because the memory set grows and the ranking changes over time.

## 138: How do you version and roll out a new reranker with shadow traffic?

In shadow mode, the new reranker runs on live requests in parallel with the current one, but its output is only logged, not shown to users. Compare the two orders with offline metrics, using the logs as a sample, and check latency and error rates. Once the new model looks good, move it to a small live percentage with a rollback switch. Record the model version in every log line.

## 139: How do you measure reranker calibration with reliability diagrams?

Group the predicted probabilities into bins, such as ten bins from 0 to 1. For each bin, compute the observed share of relevant pairs. Plot the observed rate against the predicted rate. A calibrated model follows the diagonal line. The expected calibration error is the average gap across bins, weighted by bin size, and it gives one number to track over time.

## 140: How do you handle re-ranking under data residency and privacy rules?

Check where the provider processes and stores the data, and whether it keeps logs or uses them for training. If the rules forbid sending data out of a region, choose a provider with regional endpoints or self-host the model in that region. Strip personal data from the text if the task allows it, and keep the audit trail of each call. Get a legal review before you send regulated data to any third party.

## 141: How do you detect when re-ranking hurts a subset of queries?

Overall metrics can hide a group that gets worse, such as short queries or queries in one language. Split the evaluation by query type, language and source, and compare the metrics for each slice against the baseline. Look at the queries with the biggest drop, not only the average. Set an alert for any slice that falls below its baseline by a set margin.

## 142: How do you design re-ranking for a multilingual corpus with per-language thresholds?

Detect the language of each query and document, then keep separate thresholds and evaluation sets for each major language. A multilingual model can still have a different score range by language, so calibrate each language on its own labeled data. For languages with little data, fall back to a shared threshold and collect more labels over time. Report the metrics per language, not only the average.

## 143: How do you combine re-ranking with citation grounding checks?

After the LLM writes the answer, check that each claim is supported by the passages it cites. Use an NLI model or an LLM judge to test entailment between the claim and the cited passage. Remove or flag claims without support. The re-ranker helps by supplying strong passages, but the grounding check is what catches unsupported statements.

## 144: How do you choose between listwise LLM reranking and a trained reranker at scale?

Trained rerankers are cheap, fast and predictable, and they suit high traffic. Listwise LLM reranking follows instructions and handles new domains without training, but it costs more and is slower. At scale, use a trained reranker for most queries and an LLM reranker only for hard or high-value queries. Decide with cost per query, p95 latency and the quality gain measured on your own labels.

## 145: What is the cost of an LLM reranker with prompt caching?

Prompt caching stores the processed prefix of a prompt, so repeated fixed text is billed at a lower rate. For a listwise reranker, the instructions and the query can be cached, but the passages change for each call, so the savings depend on how much of the prompt is fixed. Compute the cost with the cached and uncached input prices from your provider, and include the output tokens, which are not cached. Check the current provider pricing before you set a budget, since prices and cache rules change.

## 146: How do you use re-ranking for long-form generation with retrieval for each section?

A long report can be written section by section. For each section, retrieve candidates using the section heading and its key points, then re-rank them against that section, not the whole report topic. Keep a record of the passages used in earlier sections, so the same facts are not repeated. This keeps each section focused and gives clear citations per section.

## 147: How do you test reranker code paths in CI without calling paid APIs?

Put the provider call behind an interface and use a fake implementation in tests that returns fixed scores from a fixture file. Test the mapping by index, the fallback on errors, the timeout path, and the ordering logic with ties. Run a small set of live calls in a separate scheduled job, not in every pull request, and keep the API keys out of the default test run.

## 148: What are the trade-offs of training your own reranker from a base LLM?

A base LLM can be fine-tuned into a reranker, often with a classification head or with a yes or no token score. This can give strong quality with domain data, and it keeps data in your control. The costs are labeling, training compute, serving infrastructure and ongoing evaluation. Most teams should try a hosted or open model first, and train their own only when the evaluation shows a clear gap that labeled data can close.

## 149: How do you explain re-ranking results to a non-technical stakeholder?

Describe re-ranking as a second reading step. The search finds a list of possible answers quickly, and a more careful model reads each one with the question in mind and puts the best ones first. Show a few examples where the order changed and why, and show the metric change with a plain number, such as the share of queries where the right answer is in the top three. Avoid claiming it makes answers correct, since it only improves the context.

## 150: Design question: how would you build re-ranking for a 50 million document RAG system with a 200 ms p95 budget?

Start with a first stage that returns around 200 candidates in tens of milliseconds, using hybrid search with a quantized vector index and metadata filters. Run a fast re-ranker, such as a self-hosted cross-encoder on a GPU or a low-latency hosted API, on the top 50 to 100 candidates with a strict timeout. Use batching, a fallback to first-stage order, and a per-stage time budget. Measure p95 per stage, keep an evaluation set and shadow tests for model changes, and add an LLM reranker only for the small share of queries that need it.
