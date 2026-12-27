# Query Rewriting and HyDE Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers on query rewriting and HyDE (hypothetical document embeddings) for RAG systems: 50 easy, 50 moderate and 50 advanced. The answers cover the ideas that stay the same across tools, such as condensing chat follow-ups, multi-query retrieval, decomposition, step-back prompting, HyDE, self-query filters, RAG-Fusion, and how to measure whether a rewrite helps. Code examples use JavaScript and Node.js, with the Anthropic SDK (`@anthropic-ai/sdk`) and the model IDs `claude-haiku-5-5` and `claude-sonnet-5-5`. Embedding calls are shown as a placeholder `embed()` function because the embedding model depends on your stack.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is query rewriting in RAG?](#1-what-is-query-rewriting-in-rag)
- [2: Why do user questions often retrieve poor results?](#2-why-do-user-questions-often-retrieve-poor-results)
- [3: What is the difference between a user query and a search query?](#3-what-is-the-difference-between-a-user-query-and-a-search-query)
- [4: What is query condensing?](#4-what-is-query-condensing)
- [5: Why does a follow-up question like "and the second one?" fail retrieval?](#5-why-does-a-follow-up-question-like-and-the-second-one-fail-retrieval)
- [6: How does query condensing use chat history?](#6-how-does-query-condensing-use-chat-history)
- [7: What is multi-query retrieval?](#7-what-is-multi-query-retrieval)
- [8: What is query decomposition?](#8-what-is-query-decomposition)
- [9: What is step-back prompting?](#9-what-is-step-back-prompting)
- [10: What is HyDE?](#10-what-is-hyde)
- [11: What is a hypothetical document in HyDE?](#11-what-is-a-hypothetical-document-in-hyde)
- [12: What is query expansion?](#12-what-is-query-expansion)
- [13: What is a self-query retriever?](#13-what-is-a-self-query-retriever)
- [14: What is a metadata filter?](#14-what-is-a-metadata-filter)
- [15: What is RAG-Fusion?](#15-what-is-rag-fusion)
- [16: What is Reciprocal Rank Fusion?](#16-what-is-reciprocal-rank-fusion)
- [17: If embeddings understand meaning, why rewrite queries at all?](#17-if-embeddings-understand-meaning-why-rewrite-queries-at-all)
- [18: What is spelling correction in search?](#18-what-is-spelling-correction-in-search)
- [19: What are synonyms and why do they matter for retrieval?](#19-what-are-synonyms-and-why-do-they-matter-for-retrieval)
- [20: What is the difference between query rewriting and reranking?](#20-what-is-the-difference-between-query-rewriting-and-reranking)
- [21: Where does query rewriting sit in a RAG pipeline?](#21-where-does-query-rewriting-sit-in-a-rag-pipeline)
- [22: What goes into a rewrite prompt?](#22-what-goes-into-a-rewrite-prompt)
- [23: Which model should you use for query rewriting?](#23-which-model-should-you-use-for-query-rewriting)
- [24: What is the main risk of query rewriting?](#24-what-is-the-main-risk-of-query-rewriting)
- [25: What is query drift?](#25-what-is-query-drift)
- [26: Why keep the original query in the search?](#26-why-keep-the-original-query-in-the-search)
- [27: What does a standalone question mean?](#27-what-does-a-standalone-question-mean)
- [28: What is the difference between a keyword query and a semantic query?](#28-what-is-the-difference-between-a-keyword-query-and-a-semantic-query)
- [29: Why can one embedding fail for a multi-part question?](#29-why-can-one-embedding-fail-for-a-multi-part-question)
- [30: What is pseudo relevance feedback?](#30-what-is-pseudo-relevance-feedback)
- [31: How many rewritten queries should you generate?](#31-how-many-rewritten-queries-should-you-generate)
- [32: Why deduplicate chunks after multi-query retrieval?](#32-why-deduplicate-chunks-after-multi-query-retrieval)
- [33: Why is a stable chunk ID important for merging?](#33-why-is-a-stable-chunk-id-important-for-merging)
- [34: What is a hypothetical answer?](#34-what-is-a-hypothetical-answer)
- [35: What is the main idea behind step-back prompting?](#35-what-is-the-main-idea-behind-step-back-prompting)
- [36: Can you give an example of a step-back question?](#36-can-you-give-an-example-of-a-step-back-question)
- [37: What is query intent?](#37-what-is-query-intent)
- [38: What is ambiguity in a user query?](#38-what-is-ambiguity-in-a-user-query)
- [39: How does a rewrite handle pronouns?](#39-how-does-a-rewrite-handle-pronouns)
- [40: What is a query classifier in RAG?](#40-what-is-a-query-classifier-in-rag)
- [41: When should you skip query rewriting?](#41-when-should-you-skip-query-rewriting)
- [42: Is query rewriting the same as translating a query?](#42-is-query-rewriting-the-same-as-translating-a-query)
- [43: What is multilingual query rewriting?](#43-what-is-multilingual-query-rewriting)
- [44: What does k mean for each rewritten query?](#44-what-does-k-mean-for-each-rewritten-query)
- [45: What is retrieval recall?](#45-what-is-retrieval-recall)
- [46: Why is recall more important than precision at the retrieval step?](#46-why-is-recall-more-important-than-precision-at-the-retrieval-step)
- [47: What is fuzzy matching?](#47-what-is-fuzzy-matching)
- [48: What is an embedding space?](#48-what-is-an-embedding-space)
- [49: What should you log for query rewriting?](#49-what-should-you-log-for-query-rewriting)
- [50: What is a rewrite cache?](#50-what-is-a-rewrite-cache)

### Moderate Questions (51-100)

- [51: How do you write a condense-question prompt?](#51-how-do-you-write-a-condense-question-prompt)
- [52: How do you handle a follow-up that changes the topic?](#52-how-do-you-handle-a-follow-up-that-changes-the-topic)
- [53: How do you limit the chat history given to the condenser?](#53-how-do-you-limit-the-chat-history-given-to-the-condenser)
- [54: How do you run multi-query retrieval in Node.js?](#54-how-do-you-run-multi-query-retrieval-in-nodejs)
- [55: How do you merge the results from several queries?](#55-how-do-you-merge-the-results-from-several-queries)
- [56: How do you implement Reciprocal Rank Fusion in JavaScript?](#56-how-do-you-implement-reciprocal-rank-fusion-in-javascript)
- [57: Why does RRF use k equal to 60, and what does k control?](#57-why-does-rrf-use-k-equal-to-60-and-what-does-k-control)
- [58: How does RRF compare with averaging the scores?](#58-how-does-rrf-compare-with-averaging-the-scores)
- [59: Why not just concatenate all retrieved chunks?](#59-why-not-just-concatenate-all-retrieved-chunks)
- [60: How do you use query decomposition for multi-hop questions?](#60-how-do-you-use-query-decomposition-for-multi-hop-questions)
- [61: How do you run decomposed sub-questions when later steps depend on earlier answers?](#61-how-do-you-run-decomposed-sub-questions-when-later-steps-depend-on-earlier-answers)
- [62: How do you implement HyDE in Node.js?](#62-how-do-you-implement-hyde-in-nodejs)
- [63: What are the main failure modes of HyDE?](#63-what-are-the-main-failure-modes-of-hyde)
- [64: How do you combine a HyDE embedding with the original query embedding?](#64-how-do-you-combine-a-hyde-embedding-with-the-original-query-embedding)
- [65: When does HyDE help and when does it hurt?](#65-when-does-hyde-help-and-when-does-it-hurt)
- [66: How does HyDE handle domain jargon?](#66-how-does-hyde-handle-domain-jargon)
- [67: How do you implement step-back retrieval?](#67-how-do-you-implement-step-back-retrieval)
- [68: How do you combine step-back context with the original question?](#68-how-do-you-combine-step-back-context-with-the-original-question)
- [69: How do you build a self-query retriever with JSON output?](#69-how-do-you-build-a-self-query-retriever-with-json-output)
- [70: How do you validate LLM-generated metadata filters?](#70-how-do-you-validate-llm-generated-metadata-filters)
- [71: What happens when a self-query filter removes every result?](#71-what-happens-when-a-self-query-filter-removes-every-result)
- [72: How do you handle date ranges in self-query?](#72-how-do-you-handle-date-ranges-in-self-query)
- [73: How do you implement query expansion with an LLM?](#73-how-do-you-implement-query-expansion-with-an-llm)
- [74: How do you keep query expansion from adding noise?](#74-how-do-you-keep-query-expansion-from-adding-noise)
- [75: How do you add synonyms to a keyword index?](#75-how-do-you-add-synonyms-to-a-keyword-index)
- [76: What is the difference between index-time and query-time synonyms?](#76-what-is-the-difference-between-index-time-and-query-time-synonyms)
- [77: How do you correct spelling against your own corpus?](#77-how-do-you-correct-spelling-against-your-own-corpus)
- [78: How do you use edit distance for query typos?](#78-how-do-you-use-edit-distance-for-query-typos)
- [79: Why do acronyms and product codes break semantic search?](#79-why-do-acronyms-and-product-codes-break-semantic-search)
- [80: When should you use query rewriting instead of hybrid search?](#80-when-should-you-use-query-rewriting-instead-of-hybrid-search)
- [81: How do you run rewriting in parallel with other work to cut latency?](#81-how-do-you-run-rewriting-in-parallel-with-other-work-to-cut-latency)
- [82: How do you set max_tokens for rewrite calls?](#82-how-do-you-set-max_tokens-for-rewrite-calls)
- [83: How do you cache query rewrites?](#83-how-do-you-cache-query-rewrites)
- [84: How do you estimate the cost of multi-query and HyDE?](#84-how-do-you-estimate-the-cost-of-multi-query-and-hyde)
- [85: What is a reasonable latency budget for query rewriting in a chat app?](#85-what-is-a-reasonable-latency-budget-for-query-rewriting-in-a-chat-app)
- [86: How do you choose a smaller model for rewriting?](#86-how-do-you-choose-a-smaller-model-for-rewriting)
- [87: How do you skip rewrites when the query is already clear?](#87-how-do-you-skip-rewrites-when-the-query-is-already-clear)
- [88: How do you handle rewrite errors and timeouts?](#88-how-do-you-handle-rewrite-errors-and-timeouts)
- [89: How do you pass the original query and the rewrites to the answer model?](#89-how-do-you-pass-the-original-query-and-the-rewrites-to-the-answer-model)
- [90: How do you stop the answer model from answering a rewritten question?](#90-how-do-you-stop-the-answer-model-from-answering-a-rewritten-question)
- [91: How do you build a test set for query rewriting?](#91-how-do-you-build-a-test-set-for-query-rewriting)
- [92: Which metrics measure retrieval after rewriting?](#92-which-metrics-measure-retrieval-after-rewriting)
- [93: How do you compute recall at k?](#93-how-do-you-compute-recall-at-k)
- [94: What is mean reciprocal rank and when do you use it?](#94-what-is-mean-reciprocal-rank-and-when-do-you-use-it)
- [95: What is nDCG?](#95-what-is-ndcg)
- [96: How do you run an A/B test on query rewriting?](#96-how-do-you-run-an-ab-test-on-query-rewriting)
- [97: How do you use an LLM judge to score rewrites?](#97-how-do-you-use-an-llm-judge-to-score-rewrites)
- [98: What biases does an LLM judge have when grading retrieval?](#98-what-biases-does-an-llm-judge-have-when-grading-retrieval)
- [99: How do you log rewrites for debugging?](#99-how-do-you-log-rewrites-for-debugging)
- [100: How do you detect that a rewrite changed the user's intent?](#100-how-do-you-detect-that-a-rewrite-changed-the-users-intent)

### Advanced Questions (101-150)

- [101: How does HyDE work in terms of the embedding space?](#101-how-does-hyde-work-in-terms-of-the-embedding-space)
- [102: Why does a generated passage often retrieve better than the query?](#102-why-does-a-generated-passage-often-retrieve-better-than-the-query)
- [103: How does HyDE behave when the hypothetical passage is badly wrong?](#103-how-does-hyde-behave-when-the-hypothetical-passage-is-badly-wrong)
- [104: How do you choose the number of hypothetical documents in HyDE?](#104-how-do-you-choose-the-number-of-hypothetical-documents-in-hyde)
- [105: Why average multiple hypothetical embeddings?](#105-why-average-multiple-hypothetical-embeddings)
- [106: How does query rewriting interact with a reranker?](#106-how-does-query-rewriting-interact-with-a-reranker)
- [107: How does a cross-encoder reranker change the value of multi-query?](#107-how-does-a-cross-encoder-reranker-change-the-value-of-multi-query)
- [108: How do you bound the candidate set when fusing many lists?](#108-how-do-you-bound-the-candidate-set-when-fusing-many-lists)
- [109: How do you use RRF when the result lists have different lengths?](#109-how-do-you-use-rrf-when-the-result-lists-have-different-lengths)
- [110: How do you weight the rewrites differently in fusion?](#110-how-do-you-weight-the-rewrites-differently-in-fusion)
- [111: Why does RRF work without calibrated scores?](#111-why-does-rrf-work-without-calibrated-scores)
- [112: How do you design query decomposition with a plan of sub-questions?](#112-how-do-you-design-query-decomposition-with-a-plan-of-sub-questions)
- [113: How do you prevent infinite loops in agentic query refinement?](#113-how-do-you-prevent-infinite-loops-in-agentic-query-refinement)
- [114: How do you decide when to stop iterative retrieval?](#114-how-do-you-decide-when-to-stop-iterative-retrieval)
- [115: How do you defend the rewrite prompt against user injection?](#115-how-do-you-defend-the-rewrite-prompt-against-user-injection)
- [116: How do you protect the rewrite step from injection through retrieved text?](#116-how-do-you-protect-the-rewrite-step-from-injection-through-retrieved-text)
- [117: How does query rewriting affect access control in multi-tenant RAG?](#117-how-does-query-rewriting-affect-access-control-in-multi-tenant-rag)
- [118: How do you keep self-query filters safe against tenant leakage?](#118-how-do-you-keep-self-query-filters-safe-against-tenant-leakage)
- [119: How do you scale a query rewriting service under high traffic?](#119-how-do-you-scale-a-query-rewriting-service-under-high-traffic)
- [120: How do you choose a cache key for semantic caching of rewrites?](#120-how-do-you-choose-a-cache-key-for-semantic-caching-of-rewrites)
- [121: What are the trade-offs of semantic caching for rewrites?](#121-what-are-the-trade-offs-of-semantic-caching-for-rewrites)
- [122: How do you keep rewrites consistent across model upgrades?](#122-how-do-you-keep-rewrites-consistent-across-model-upgrades)
- [123: How do you evaluate query rewriting without labeled data?](#123-how-do-you-evaluate-query-rewriting-without-labeled-data)
- [124: How do you create synthetic queries for offline evaluation, and what are the pitfalls?](#124-how-do-you-create-synthetic-queries-for-offline-evaluation-and-what-are-the-pitfalls)
- [125: How do you measure whether HyDE is better than plain dense retrieval?](#125-how-do-you-measure-whether-hyde-is-better-than-plain-dense-retrieval)
- [126: How do you handle long-tail queries where the rewrite model is weak?](#126-how-do-you-handle-long-tail-queries-where-the-rewrite-model-is-weak)
- [127: How do you combine sparse and dense retrieval with rewrites?](#127-how-do-you-combine-sparse-and-dense-retrieval-with-rewrites)
- [128: How does query rewriting change index design decisions?](#128-how-does-query-rewriting-change-index-design-decisions)
- [129: How do you compare the cost of HyDE with fine-tuning an embedding model?](#129-how-do-you-compare-the-cost-of-hyde-with-fine-tuning-an-embedding-model)
- [130: What is the failure mode of step-back prompting for narrow factual questions?](#130-what-is-the-failure-mode-of-step-back-prompting-for-narrow-factual-questions)
- [131: How do you detect when a rewrite removed an important entity?](#131-how-do-you-detect-when-a-rewrite-removed-an-important-entity)
- [132: How do you use structured outputs for self-query?](#132-how-do-you-use-structured-outputs-for-self-query)
- [133: How do you handle time-aware retrieval in RAG?](#133-how-do-you-handle-time-aware-retrieval-in-rag)
- [134: How do you handle ambiguous queries that need a clarifying question?](#134-how-do-you-handle-ambiguous-queries-that-need-a-clarifying-question)
- [135: How do you design a rewrite policy for regulated domains?](#135-how-do-you-design-a-rewrite-policy-for-regulated-domains)
- [136: How do you debug a regression after changing the rewrite prompt?](#136-how-do-you-debug-a-regression-after-changing-the-rewrite-prompt)
- [137: How do you run an ablation study for a rewriting pipeline?](#137-how-do-you-run-an-ablation-study-for-a-rewriting-pipeline)
- [138: How does query rewriting affect the answer faithfulness metric?](#138-how-does-query-rewriting-affect-the-answer-faithfulness-metric)
- [139: How do you handle multi-turn conversations where entities change?](#139-how-do-you-handle-multi-turn-conversations-where-entities-change)
- [140: How do you avoid rewrites that cause citation mismatches?](#140-how-do-you-avoid-rewrites-that-cause-citation-mismatches)
- [141: How do you design a rewrite pipeline that degrades gracefully?](#141-how-do-you-design-a-rewrite-pipeline-that-degrades-gracefully)
- [142: How do you budget tokens across rewrites, retrieval, and the answer?](#142-how-do-you-budget-tokens-across-rewrites-retrieval-and-the-answer)
- [143: What is query routing, and how does it relate to rewriting?](#143-what-is-query-routing-and-how-does-it-relate-to-rewriting)
- [144: Should you use one rewrite with many results, or many rewrites with few results?](#144-should-you-use-one-rewrite-with-many-results-or-many-rewrites-with-few-results)
- [145: How do you use a small local model for offline rewriting?](#145-how-do-you-use-a-small-local-model-for-offline-rewriting)
- [146: How do you rewrite queries for code search?](#146-how-do-you-rewrite-queries-for-code-search)
- [147: How do you rewrite queries for tables and structured data?](#147-how-do-you-rewrite-queries-for-tables-and-structured-data)
- [148: How do you tune rewrite prompts without overfitting to your test set?](#148-how-do-you-tune-rewrite-prompts-without-overfitting-to-your-test-set)
- [149: How do you explain query rewriting results to non-technical stakeholders?](#149-how-do-you-explain-query-rewriting-results-to-non-technical-stakeholders)
- [150: How would you design query rewriting for a support chatbot with 10 million documents?](#150-how-would-you-design-query-rewriting-for-a-support-chatbot-with-10-million-documents)

---

# Easy Questions (1-50)

## 1: What is query rewriting in RAG?

Query rewriting changes the user's question before it goes to the retriever. The goal is a search query that finds better chunks. The rewrite can make the question standalone, add missing terms, split it into several searches, or add filters. The answer model still gets the user's original question, so the rewrite only affects what the retriever sees.

## 2: Why do user questions often retrieve poor results?

Users write short, vague, or conversational questions. They often use different words from the documents, and follow-up questions depend on earlier turns that the retriever never sees. An embedding of "how about the second one?" carries almost no topic information, so the nearest chunks are random. Rewriting fixes the gap between how people ask and how the text is written.

## 3: What is the difference between a user query and a search query?

The user query is what the person typed. The search query is what your system sends to the index, which can be a cleaned-up version, a keyword form, a filter, or several variants. Keeping these two separate is the core idea of query rewriting. You log both, so you can see what changed and why a result was found or missed.

## 4: What is query condensing?

Query condensing turns a follow-up question plus the chat history into one standalone question. For example, "What about the pro plan?" after a question about pricing becomes "What does the pro plan cost?". Retrieval then works on a clear question, not a fragment. Most chat RAG apps do this step first because it is the most common case of a query that cannot be searched as written.

## 5: Why does a follow-up question like "and the second one?" fail retrieval?

The question has no subject. The pronoun "the second one" refers to something in an earlier turn, so the embedding or keyword search has nothing to match. The retriever returns chunks that look similar to the words "second" or "one", which is noise. Condensing fixes this by putting the missing subject back in before the search.

## 6: How does query condensing use chat history?

You send the recent turns and the new follow-up to a model with a prompt that asks for a standalone question. The model replaces pronouns and references with the names they point to. The history is usually cut to the last few turns, so the prompt stays small and fast. The output is used only for retrieval, and the chat answer still gets the normal conversation context.

## 7: What is multi-query retrieval?

Multi-query retrieval asks a model to write several different versions of the same question, such as paraphrases or versions with other keywords. You search with each version and merge the results. One phrasing can miss a chunk that uses other words, and several phrasings raise the chance that the right chunk shows up in at least one list. The cost is more searches and more merging work.

## 8: What is query decomposition?

Query decomposition splits one complex question into smaller sub-questions. For example, "Compare the 2024 and 2025 refund policies for annual plans" becomes one question for each policy year and each plan type. Each sub-question is searched on its own. The answer model then gets all the sub-answers and writes one reply. It is most useful when the question has several parts that a single search would blend together.

## 9: What is step-back prompting?

Step-back prompting asks the model for a broader, more general question before it searches. For example, "Why did the 2024 outage happen on the EU region?" can step back to "How are regional outages in our platform handled?". You retrieve with the broad question, often together with the original, and give both result sets to the answer model. It helps when the specific question is too narrow for the documents to match directly.

## 10: What is HyDE?

HyDE stands for hypothetical document embeddings. A model writes a short passage that would answer the question. You embed that passage and use its vector to search the index, instead of embedding the question. The idea is that a passage looks more like the real documents than a short question does, so the search gets closer matches. The passage may be wrong, but the search still uses real chunks, so wrong details do not reach the answer by themselves.

## 11: What is a hypothetical document in HyDE?

A hypothetical document is a made-up passage written by a language model in the style of the target corpus. It is not shown to the user and not used as a source. Its only job is to produce an embedding that sits in the same region of vector space as the real answers. The paper that introduced HyDE used this to search without any labeled relevance data.

## 12: What is query expansion?

Query expansion adds related terms to the original query so it matches more relevant text. For example, "reset my password" can expand to include "forgot password", "change credentials", or "account recovery". It is common in keyword search, where the exact words matter. In a RAG system, expansion can be done by an LLM or by a thesaurus, and the expanded query is usually sent as an extra search.

## 13: What is a self-query retriever?

A self-query retriever lets a model turn a natural language question into two parts: a text search part and a metadata filter part. For example, "hiking boots under 100 dollars from 2025" becomes the text "hiking boots" and a filter that says the price is at most 100 and the year is 2025. This lets users ask questions that include facts about documents, not just topics, and the filter narrows the search before ranking.

## 14: What is a metadata filter?

A metadata filter is a condition on fields stored with each chunk, such as document type, author, date, language, product, or tenant ID. The vector database applies the filter, so only chunks that pass it are ranked by similarity. Filters are exact and cheap, which makes them good for hard rules such as "only this customer's documents". They work well only when the fields are filled in correctly during indexing.

## 15: What is RAG-Fusion?

RAG-Fusion is a pattern that combines multi-query retrieval with Reciprocal Rank Fusion. The model writes several queries, each query retrieves a ranked list, and the lists are merged with RRF. Chunks that show up high in many lists rise to the top. The name comes from a popular blog write-up about the pattern, and the idea is now a common option in RAG tooling.

## 16: What is Reciprocal Rank Fusion?

Reciprocal Rank Fusion, or RRF, merges several ranked lists without comparing their raw scores. Each item gets a score of 1 divided by (k plus its rank) for each list it appears in, and the scores are summed. The original paper from 2009 used k equal to 60. RRF is useful because scores from different searches, such as BM25 and vector similarity, are on different scales and cannot be added directly.

## 17: If embeddings understand meaning, why rewrite queries at all?

Embeddings are good at matching meaning, but they still work from the text they receive. A vague or incomplete query can sit far from the right chunk even with a good model. Rewriting adds information that the user left out, such as the subject from earlier turns, the period of time, or the likely wording in the documents. It also lets you run several searches, which a single embedding cannot do.

## 18: What is spelling correction in search?

Spelling correction fixes typos in the query before retrieval. For keyword search, a common method is fuzzy matching against the words in the index, using edit distance. For embedding search, typos often matter less, but product codes and names can still break. Correction should be cautious, because it can change a real product name into a common word and lose the match.

## 19: What are synonyms and why do they matter for retrieval?

Synonyms are words with the same or close meaning, such as "laptop" and "notebook computer". In keyword search, a document may use one word and the user another, so the search misses it unless synonyms are added. Synonym lists can be applied to the query, to the index, or both. Dense embeddings handle many synonyms on their own, but domain terms and acronyms often still need a list.

## 20: What is the difference between query rewriting and reranking?

Query rewriting works before retrieval and changes what is searched. Reranking works after retrieval and changes the order of the results that were found. Rewriting can find chunks that were never in the candidate list, while reranking can only reorder the candidates it receives. The two are often used together, because a good rewrite brings the right chunk into the list and a reranker puts it near the top.

## 21: Where does query rewriting sit in a RAG pipeline?

It sits between the user input and the retriever. A typical order is: take the user message and chat history, rewrite or expand the query, run one or more searches, merge and filter the results, rerank if you use a reranker, and then send the chunks and the original question to the answer model. The rewrite step should be a separate function, so you can test it, log it, and turn it off.

## 22: What goes into a rewrite prompt?

A good rewrite prompt states the task, gives the input, sets the output format, and sets limits. For example, it says "Write one standalone search question. Use only the names in the history. Return only the question." It should also say what to do when the question is already clear, such as returning it unchanged. Short, direct prompts are easier to test and cost less than long prompts with many rules.

## 23: Which model should you use for query rewriting?

Use a small, fast model. Rewriting is a short task with short output, so latency and cost matter more than deep reasoning. In the Anthropic API, `claude-haiku-5-5` is a good starting point, and you can check the answer quality on your own test set. Use a larger model like `claude-sonnet-5-5` only if the small model keeps losing entities or intent in your tests.

## 24: What is the main risk of query rewriting?

The main risk is that the rewrite changes the user's intent. A model can drop a key entity, add a term that is not in the question, or answer a different question. Then the retriever finds good chunks for the wrong question, and the answer looks confident but is off-topic. You guard against this by keeping the original query in the search, logging rewrites, and testing with labeled questions.

## 25: What is query drift?

Query drift happens when a rewritten query moves away from the user's real question, often over several turns. Each rewrite builds on the last one, so small changes add up. The fix is to always rewrite from the latest user message and the original history, not from the previous rewrite. You can also compare the rewrite with the original using an embedding similarity check and flag large changes.

## 26: Why keep the original query in the search?

The original query is the ground truth for what the user asked. If the rewrite is wrong, the original query can still find the right chunks. Many systems run the original query as one of the searches, then add the rewrites as extras. Results from the original query can be given more weight during fusion, so a bad rewrite cannot push out everything else.

## 27: What does a standalone question mean?

A standalone question can be understood without the chat history. It names its subject and has all the details needed for a search. "What is the refund window for annual plans?" is standalone, while "What about annual ones?" is not. Condensing aims to produce standalone questions so the retriever works on the same text the answer needs.

## 28: What is the difference between a keyword query and a semantic query?

A keyword query is matched on exact or stemmed terms, using methods like BM25. A semantic query is turned into a vector and matched by similarity to chunk vectors. Keyword search is good for exact names, codes, and rare words. Semantic search is good for paraphrases and concepts. A query rewrite can produce both forms from one question, and hybrid search can use both results together.

## 29: Why can one embedding fail for a multi-part question?

An embedding averages the meaning of the whole question into one point. A question like "What is the price of plan A and how do I cancel plan B?" lands between two topics, and the nearest chunks may cover neither part well. Splitting the question into two searches gives each part its own point in the space, so each part finds its own chunks.

## 30: What is pseudo relevance feedback?

Pseudo relevance feedback assumes the top results from a first search are relevant. It takes terms from those top documents and adds them to the query, then searches again. The method is old and comes from classic information retrieval, such as the Rocchio and RM3 approaches. It is cheap because it needs no model call, but it can drift toward the wrong topic if the first results are poor.

## 31: How many rewritten queries should you generate?

Three to five is a common range for multi-query. More queries increase recall but also the number of searches, the merge work, and the context size. Start with three and measure recall at your chosen k. If gains level off, stop adding queries. The right number depends on your data and on how much latency your app can accept.

## 32: Why deduplicate chunks after multi-query retrieval?

Several queries often return the same chunks. If you do not merge them, the answer model gets repeated text, which wastes the context window and can make the answer repeat itself. Deduplicate by a stable chunk ID, not by the text, because two chunks can have the same words in different documents. Then score the unique chunks with a fusion method.

## 33: Why is a stable chunk ID important for merging?

Merging needs to know that two results are the same chunk. A stable ID, such as document ID plus chunk index, lets you match results across queries and across index rebuilds. If the ID changes every time you re-index, cached results and fusion scores break. It is also needed for citations, so the answer can point to the exact source.

## 34: What is a hypothetical answer?

A hypothetical answer is a model-written reply to the question that may not be correct. In HyDE, it is embedded and used for search, not shown to the user. The point is not that it is right, but that its wording and structure look like the real answer passages. A good hypothetical answer sounds like the documentation, even when some details are invented.

## 35: What is the main idea behind step-back prompting?

The main idea is that a broad question can retrieve background that a narrow question misses. For example, to answer a detailed billing question, the system first finds the general billing rules. Those rules give context for the specific case. Step-back works as a second search with a more general query, and the answer model combines both sets of chunks.

## 36: Can you give an example of a step-back question?

Take the question "Why was my invoice for March higher than February?". A step-back question could be "How are invoices calculated for monthly usage plans?". The first search may find the specific invoice record, and the second search finds the pricing rules. The answer model needs both to explain the difference. Without the step-back search, the rules might never be retrieved.

## 37: What is query intent?

Query intent is what the user wants to do or learn, such as finding a fact, following a how-to, comparing options, or getting an error fixed. Two questions with the same words can have different intent. Rewriting that keeps the intent is correct, while rewriting that changes it is harmful. Some systems classify intent first and choose a rewrite style that fits it.

## 38: What is ambiguity in a user query?

A query is ambiguous when it can mean more than one thing, such as "Apple pricing" for a fruit or a company. Rewriting can resolve ambiguity from context, such as chat history or the user's account, but it can also guess wrong. When the context does not settle the question, the safer path is to ask a clarifying question or to search both meanings and show the sources.

## 39: How does a rewrite handle pronouns?

A rewrite replaces pronouns and references like "it", "they", "that one", or "the same plan" with the names they refer to. This needs the chat history, and the model must pick the right referent when there are several candidates. Test this carefully, because the most recent subject is often right, but not always. Wrong pronoun resolution is one of the most common rewrite bugs.

## 40: What is a query classifier in RAG?

A query classifier decides what kind of query it is before the rest of the pipeline runs. It can label a query as standalone, follow-up, greeting, out of scope, or needing a filter. The label controls the path: skip condensing for standalone questions, use self-query for filter-heavy questions, or send out-of-scope questions to a fixed reply. The classifier can be a small model or a set of rules.

## 41: When should you skip query rewriting?

Skip it when the query is already clear and standalone, when the result is needed fast, and when rewrites have been shown to hurt for that query type. A quick check is to look at the chat history length and whether the query has pronouns or very few words. Skipping saves a model call, which removes both latency and cost. Make the skip rule part of your evaluation, not a guess.

## 42: Is query rewriting the same as translating a query?

No. Translation changes the language of the query, and a rewrite changes the wording or the structure. Translation is useful when your documents are in another language. A rewrite can also be done in the same language. In multilingual RAG you often do both: translate the query to the document language and then rewrite it for search.

## 43: What is multilingual query rewriting?

Multilingual query rewriting produces search queries in the language of the documents, or in several languages when the corpus mixes them. A user can ask in Spanish while the documents are in English, so the rewrite creates an English search query. Embedding models that are multilingual can match across languages directly, but keyword search needs the right language or a translated term list.

## 44: What does k mean for each rewritten query?

k is the number of results you keep from one search. With multi-query, each rewrite gets its own search with its own k, so the total number of candidates can be several times k. A small k for each query keeps the merge fast, while a larger k for each query improves recall at the cost of more noise. You tune this together with the number of rewrites.

## 45: What is retrieval recall?

Retrieval recall is the share of relevant chunks that were found in the results. If there are four chunks that answer a question and the search returns three of them, the recall is 0.75. It is the main metric for query rewriting, because a rewrite is useful when it brings missing relevant chunks into the results. Recall is measured at a given k, such as recall at 10.

## 46: Why is recall more important than precision at the retrieval step?

The retrieval step is the first filter, and the answer model and a reranker can drop bad chunks later. If the right chunk is never retrieved, nothing downstream can use it. Precision still matters because noise uses context space and can confuse the answer model. So the usual target is high recall at the retrieval step, with precision handled by reranking and context limits.

## 47: What is fuzzy matching?

Fuzzy matching finds strings that are close to a target, even when they are not identical. It often uses edit distance, which counts the number of single-character changes needed. "pasword" is one edit away from "password". Fuzzy matching helps with typos and spelling variants, but a loose threshold can match unrelated words, so the threshold should be tested on real queries.

## 48: What is an embedding space?

An embedding space is the set of vectors that an embedding model produces, where similar texts are placed close together. Queries and chunks are both mapped into it, and search finds the nearest chunk vectors. HyDE and rewrites change where the query point lands in this space. The aim is to move the query closer to the chunks that answer it.

## 49: What should you log for query rewriting?

Log the original query, the chat context size, the rewrites, the searches run, the chunk IDs returned by each search, the fused result, and which chunks the answer used. Also log latency and token counts for each model call. With these logs, you can find cases where a rewrite removed an entity or where a search returned nothing. Keep logs free of personal data or mask it first.

## 50: What is a rewrite cache?

A rewrite cache stores the output of a rewrite so the same input does not need another model call. The key is usually the normalized query plus the condensed context that affects the rewrite. Caches help with repeated questions, such as FAQ-style traffic. Cache entries should expire, because the right rewrite can change when the model or prompt changes.

# Moderate Questions (51-100)

## 51: How do you write a condense-question prompt?

Give the model the recent turns, the new follow-up, and one clear instruction: rewrite the last message as a standalone question using only names that appear in the history. Tell it to return the question only, with no answer. If the message is already standalone, it should return it unchanged. Keep the instruction short and test it with edge cases such as topic switches and greetings.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic(); // reads ANTHROPIC_API_KEY

export async function condenseQuestion(history, followUp) {
  const transcript = history
    .slice(-6)
    .map((turn) => `${turn.role}: ${turn.text}`)
    .join("\n");

  const response = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 150,
    messages: [
      {
        role: "user",
        content: `Rewrite the last user message as a standalone question.\nUse only names from the conversation. If it is already standalone, return it unchanged.\nReturn only the question.\n\nConversation:\n${transcript}\n\nLast user message: ${followUp}`,
      },
    ],
  });

  return response.content[0].text.trim();
}
```

## 52: How do you handle a follow-up that changes the topic?

The condenser must decide if the new message continues the old topic or starts a new one. If the prompt always pulls in the old subject, a clear new question gets polluted with old context. You can tell the model to start fresh when the message names its own subject. Test this with a set of topic switches, because it is one of the most common failures in condensing.

## 53: How do you limit the chat history given to the condenser?

Send only the last few turns, usually four to six messages, and trim each message to a sensible length. Older turns rarely help with the current reference and cost tokens. If a conversation has a long-lived fact, such as the customer's plan, store it in a separate state object and pass that in instead of the full history. This keeps latency and cost stable as chats get longer.

## 54: How do you run multi-query retrieval in Node.js?

Ask the model for several query variants, run one search per variant in parallel with `Promise.all`, and merge the results. The parallel search keeps latency close to one search instead of several. Always include the original query in the list. The code below assumes an `embed()` function and a `vectorStore.search()` method from your own stack.

```js
import Anthropic from "@anthropic-ai/sdk";
import { embed, vectorStore } from "./stack.js"; // your embedding model and index

const client = new Anthropic();

async function makeQueryVariants(question, count = 3) {
  const response = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 200,
    messages: [
      {
        role: "user",
        content: `Write ${count} different search queries that could find the answer to this question. One per line, no numbering.\n\nQuestion: ${question}`,
      },
    ],
  });
  const lines = response.content[0].text.split("\n").map((line) => line.trim());
  return lines.filter(Boolean).slice(0, count);
}

export async function multiQuerySearch(question, k = 10) {
  const variants = [question, ...(await makeQueryVariants(question))];
  const lists = await Promise.all(
    variants.map(async (query) =>
      vectorStore.search(await embed(query), { k }),
    ),
  );
  return lists; // merge with RRF in the next question
}
```

## 55: How do you merge the results from several queries?

You can merge by taking the union of unique chunk IDs, but that throws away the ranking information. A better approach is a rank fusion method, such as Reciprocal Rank Fusion, which gives credit to chunks that show up high in several lists. Another option is to keep the best score per chunk. Fusion usually works better because scores from different queries are not directly comparable.

## 56: How do you implement Reciprocal Rank Fusion in JavaScript?

RRF needs only the ranked lists and a constant. For each list, the item at position `rank` (starting at 1) adds `1 / (k + rank)` to its score. Items are then sorted by total score. The code is short, works with any number of lists, and needs no score normalization. Keep the items' IDs stable so the same chunk is counted once per list.

```js
export function reciprocalRankFusion(resultLists, k = 60) {
  const scores = new Map();

  for (const list of resultLists) {
    list.forEach((doc, index) => {
      const entry = scores.get(doc.id) ?? { doc, score: 0 };
      entry.score += 1 / (k + index + 1);
      scores.set(doc.id, entry);
    });
  }

  return [...scores.values()]
    .sort((a, b) => b.score - a.score)
    .map((entry) => entry.doc);
}
```

## 57: Why does RRF use k equal to 60, and what does k control?

The constant k reduces the effect of very high ranks. With k equal to 60, the first place scores 1/61 and the tenth scores 1/70, so the gap between them is small. A small k gives the top ranks much more weight, while a large k makes all lists count more evenly. The original authors chose 60 in a pilot study and found the exact value was not critical. You can tune it on your own labeled queries.

## 58: How does RRF compare with averaging the scores?

Averaging raw scores assumes that a score of 0.8 from one search means the same as 0.8 from another. That is rarely true. A keyword search might give scores from 0 to 40, while cosine similarity runs from -1 to 1. RRF uses only rank positions, so it avoids this scale problem. The trade-off is that RRF throws away how confident each search was, which can matter when one search is far better.

## 59: Why not just concatenate all retrieved chunks?

Concatenation makes the context longer, repeats chunks, and gives no ranking signal. The answer model then has to sort through more text, and the context window fills up with duplicates. It also raises the cost per request. Fusion and deduplication keep the context short and ordered by how many queries agreed on a chunk, which tends to give cleaner answers.

## 60: How do you use query decomposition for multi-hop questions?

Ask the model to split the question into sub-questions, search each one, and collect the results. A multi-hop question like "Who manages the team that owns the billing service?" needs two steps: find the owner of the billing service, then find that team's manager. Decomposition can produce these steps, but the second step needs the first answer, so you may need sequential execution.

## 61: How do you run decomposed sub-questions when later steps depend on earlier answers?

Run them in order. After each sub-question is answered, put its answer into the next sub-question before searching. This turns the plan into a chain. Parallel execution is only safe for independent sub-questions. Keep the number of steps small, set a hard limit, and stop if a step returns no useful chunks, so the process does not run forever.

## 62: How do you implement HyDE in Node.js?

Ask the model to write a short passage that answers the question, embed that passage, and search with its vector. The prompt should ask for the style of the corpus, such as "a paragraph from the product manual". Keep `max_tokens` low, because the passage only needs to look right, not be long. The code uses the same placeholder `embed()` and `vectorStore` as the multi-query example.

```js
import Anthropic from "@anthropic-ai/sdk";
import { embed, vectorStore } from "./stack.js";

const client = new Anthropic();

export async function hydeSearch(question, k = 10) {
  const response = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 200,
    messages: [
      {
        role: "user",
        content: `Write a short passage from a product manual that answers this question. Do not say it is hypothetical.\n\nQuestion: ${question}`,
      },
    ],
  });

  const passage = response.content[0].text.trim();
  const vector = await embed(passage);
  return vectorStore.search(vector, { k });
}
```

## 63: What are the main failure modes of HyDE?

The first failure is a passage with wrong facts that pulls in chunks about the wrong feature. The second is a passage that is too generic, so it matches many chunks equally well and the ranking is noisy. The third is a rare term the model does not know, such as an internal product code, which the passage may replace with a common word. Each of these shows up as lower recall on a labeled set, so test it.

## 64: How do you combine a HyDE embedding with the original query embedding?

You can average the two vectors, or run two searches and fuse the results with RRF. Averaging keeps one search but blends the two meanings. Fusion keeps the original query's results, which protects against a bad passage. Many teams start with fusion because it is easy to reason about. Whichever you pick, check the result on questions where HyDE is known to fail.

## 65: When does HyDE help and when does it hurt?

HyDE helps when queries are short or phrased very differently from the documents, and when the model knows the domain well enough to write a plausible passage. It hurts when the domain is new to the model, when exact terms matter more than meaning, or when the query is already specific and clear. It also adds a model call and output tokens, so it must earn its cost in your measurements.

## 66: How does HyDE handle domain jargon?

A model that has not seen internal jargon may write a passage with ordinary words, which pulls the search toward general content. You can help by adding a glossary to the prompt, so the model uses the right terms. Keyword search or a hybrid index is also a good fallback for product codes and names, because a passage cannot reliably produce those strings.

## 67: How do you implement step-back retrieval?

Ask the model for a more general version of the question, search with it, and search with the original question too. Then merge both lists and give the answer model the chunks from both. Keep the step-back prompt focused on the subject and not the answer. The result is extra context about the topic that a narrow search often misses.

```js
export async function stepBackQuestion(question) {
  const response = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 100,
    messages: [
      {
        role: "user",
        content: `Write one broader question about the general topic behind this question. Return only the question.\n\nQuestion: ${question}`,
      },
    ],
  });
  return response.content[0].text.trim();
}
```

## 68: How do you combine step-back context with the original question?

Keep the two result sets separate in the prompt, with labels such as "specific context" and "background context". Tell the answer model to use the specific context for the answer and the background only for explanation. If you mix them into one list, the broad chunks can outrank the specific ones and hide the answer. Also keep the total context within your budget by trimming the background set first.

## 69: How do you build a self-query retriever with JSON output?

Describe the metadata fields in the prompt, with their names, types, and allowed values. Ask the model to return JSON with a text query and a filter object, and nothing else. Parse the output with `JSON.parse` inside a try block, and fall back to plain text search if parsing fails. The model's output is a suggestion, so the code must check it before using it.

## 70: How do you validate LLM-generated metadata filters?

Check every field name against a schema you control, and check each value's type and range. Reject fields that are not indexed, and reject operators the store does not support. Clamp numbers to sensible limits and map enum values to known codes. Never pass the model's filter straight to the database, because a wrong field name can make a query fail or return the wrong tenant's data.

## 71: What happens when a self-query filter removes every result?

The search returns nothing, and the answer model has no context. A simple fix is to retry without the filter, or with the filter relaxed, and tell the user which constraint was dropped. Another fix is to show the result count per filter in logs, so you can see which filters are too strict. For important constraints, it is better to say "no results match your date range" than to ignore the range silently.

## 72: How do you handle date ranges in self-query?

Ask the model to return dates in an exact format, such as ISO 8601, and resolve relative phrases like "last quarter" in code, not in the model. Pass the current date to the prompt so the model can compute absolute dates if you let it. Validate that start is before end and that the range is not absurd. Date handling is a common source of wrong filters, so test it with several phrasings.

## 73: How do you implement query expansion with an LLM?

Ask the model to list related terms, synonyms, and common alternative names for the key concepts in the question. Add those terms to the query for a keyword search or to a second search for a vector search. Limit the number of added terms. A long list of loosely related terms makes the search return general matches and lowers precision.

## 74: How do you keep query expansion from adding noise?

Limit the expansion to a few high-confidence terms, weight the original terms higher, and run the expanded query as a separate search. Check the expansion on a labeled set and remove any term that brings in many irrelevant results. A domain glossary is safer than free expansion, because it gives a fixed and reviewed list of terms.

## 75: How do you add synonyms to a keyword index?

Most keyword engines let you define synonym lists in the analyzer or the query parser. For example, Elasticsearch has a synonym token filter, and PostgreSQL full text search has thesaurus dictionaries. Keep the lists in version control and test them with real queries. Synonyms that are too broad, like "plan" and "bill", can make results worse, so each group needs a clear meaning.

## 76: What is the difference between index-time and query-time synonyms?

Index-time synonyms expand words when documents are indexed, so the index contains both forms. Query-time synonyms expand the query when it is searched, so the index stays smaller and changes are easy. Index-time expansion is faster at query time but needs re-indexing for changes. Query-time expansion is flexible but can cost more per query and can break phrase matching.

## 77: How do you correct spelling against your own corpus?

Build a vocabulary from your documents, with word counts. When a query word is not in the vocabulary, look for the closest words by edit distance and pick the one with the highest frequency. This works better than a generic dictionary because product names and internal terms are in the vocabulary. Only correct words that are rare in the corpus, so common words are not changed by mistake.

## 78: How do you use edit distance for query typos?

Edit distance, such as Levenshtein distance, counts the single-character edits between two strings. Allow one edit for short words and two for longer words, so short words do not match too loosely. Combine the distance with word frequency to choose the best candidate. Keep the original query in the search too, in case a rare word was correct.

## 79: Why do acronyms and product codes break semantic search?

Embedding models learn meaning from training text, and internal codes like "XR-2200" have little meaning there. The embedding may place "XR-2200" near other product codes or near nothing useful. Exact keyword search handles these better. The usual fix is hybrid search, where a BM25 search and a vector search run together and their results are fused.

## 80: When should you use query rewriting instead of hybrid search?

Hybrid search improves matching for exact terms and is cheap, because it needs no model call per query. Rewriting helps when the question is vague, has missing context, or needs several angles. They solve different problems, so the best systems use both. Start with hybrid search for a fast baseline, then add rewriting for the query types that still fail.

## 81: How do you run rewriting in parallel with other work to cut latency?

Start work that does not depend on the rewrite at the same time. For example, you can load user settings, check permissions, or run a cached search for the original query while the rewrite runs. When the rewrite finishes, run the rewritten searches and merge them. Be careful with race conditions, and always wait for the rewrites before the final merge.

## 82: How do you set max_tokens for rewrite calls?

Set it to the longest output you expect, plus some room. A standalone question needs about 50 tokens, a list of three queries needs about 100, and a HyDE passage needs 150 to 300. A low limit saves money and latency, but a limit that is too low cuts the output in the middle of a sentence. Check the stop reason in logs, so you know when an output was cut.

## 83: How do you cache query rewrites?

Normalize the input by trimming, lowercasing, and collapsing spaces, then use it as the cache key. For condensing, include the relevant history in the key, because the same follow-up can mean different things in different chats. Use a time-to-live and clear the cache when you change the prompt or the model. Measure the hit rate, because a low rate means the cache costs memory without saving calls.

## 84: How do you estimate the cost of multi-query and HyDE?

Count the calls per user question. Multi-query adds one rewrite call plus one search per variant. HyDE adds one generation call plus one embedding call. Multiply input and output tokens by the price for your model, then add embedding and search costs. Compare the cost of the extra calls with the cost of a wrong answer, because a cheap wrong answer is still expensive for the user.

## 85: What is a reasonable latency budget for query rewriting in a chat app?

Chat users notice delays of more than a second or two before the first word of the answer. A small rewrite call is often a few hundred milliseconds, and it runs before retrieval, so it adds directly to the wait. Many teams set a budget of around 300 to 500 milliseconds for the rewrite, use a small model, and stream the answer once the context is ready. Measure the time to first token, not only total time.

## 86: How do you choose a smaller model for rewriting?

Run the same test set through a small model and a larger one, and compare recall, entity retention, and intent preservation. Only the rewrite quality matters here, not the final answer style. If the small model passes your bar, use it. If it fails on certain query types, route those types to a larger model, which keeps cost low for the common case.

## 87: How do you skip rewrites when the query is already clear?

Use a rule or a small classifier. A rule can check whether the message is long enough, has no pronouns, and has no earlier turns to reference. A classifier can label the message as standalone or not. Test the skip rule against a set of queries where rewriting helped, so you do not skip the cases you need. Log the skips to check that the rule works.

## 88: How do you handle rewrite errors and timeouts?

Set a timeout on the rewrite call and fall back to the original query when it expires or fails. Log the fallback, so you can track how often it happens. Retries can help with transient errors, but keep them short, because a slow retry adds to the user's wait. The rest of the pipeline should work without the rewrite, so the app degrades instead of failing.

## 89: How do you pass the original query and the rewrites to the answer model?

The answer model should get the user's question and the chat context. The retrieved chunks are the evidence. The rewrites are not needed in the answer prompt, because they are only search aids. Showing rewrites to the model can make it answer about the rewritten question. Keep the prompt focused on what the user asked and what the sources say.

## 90: How do you stop the answer model from answering a rewritten question?

Make the prompt say that the user's latest message is the question to answer, and that rewrites are only search aids. Do not include the rewrites in the prompt at all if you can avoid it. Test cases where the rewrite changed the meaning, and check that the answers address the user's wording. If the answer keeps drifting, the rewrite is probably wrong, so fix the rewrite first.

## 91: How do you build a test set for query rewriting?

Collect real user questions, including follow-ups with history, and label the chunks that answer each one. Include the hard cases: typos, vague questions, topic switches, and questions with filters. Keep the set in version control and grow it over time from production failures. A test set of 100 to 300 labeled questions is a good start for most teams.

## 92: Which metrics measure retrieval after rewriting?

Recall at k is the main one, because it shows whether relevant chunks are in the results. Mean reciprocal rank and nDCG show how high the relevant chunks rank. Latency and the number of searches show cost. Compare each metric with and without the rewrite, on the same questions, so the change is clear. Report the metrics per query type, because an average can hide a regression.

## 93: How do you compute recall at k?

For each question, count the labeled relevant chunks that appear in the top k results, and divide by the total number of relevant chunks for that question. Then average over all questions. If a question has four relevant chunks and two of them are in the top 10, its recall at 10 is 0.5. Make sure the labels cover the chunks that matter, because missing labels make recall look worse than it is.

## 94: What is mean reciprocal rank and when do you use it?

Mean reciprocal rank, or MRR, takes the position of the first relevant result for each question, uses 1 divided by that position, and averages the values. It is useful when one correct chunk is enough to answer the question, such as a factual lookup. It does not measure how many relevant chunks you found, so use it with recall for questions that need several chunks.

## 95: What is nDCG?

nDCG stands for normalized discounted cumulative gain. It gives a score to a ranked list based on the relevance of each item, with items near the top counting more. The score is divided by the best possible score for the same set, so it ranges from 0 to 1. It works well when some chunks are more useful than others, and graded relevance labels make it more informative.

## 96: How do you run an A/B test on query rewriting?

Split live traffic or a replay set into two groups, one with rewriting and one without. Track retrieval metrics, answer quality ratings, latency, and cost. Use the same retriever and the same answer model in both groups, so the only change is the rewrite. Run long enough to see the effect on different query types, and decide in advance what result counts as a win.

## 97: How do you use an LLM judge to score rewrites?

Give the judge the original question, the history, and the rewrite, and ask whether the rewrite keeps the intent, keeps all entities, and is a standalone question. Use a clear rubric with examples, and ask for a short reason with each score. Check the judge against a set of human labels to see how often they agree. Judges are useful for fast checks, but they should not be the only measure.

## 98: What biases does an LLM judge have when grading retrieval?

A judge can prefer longer rewrites, prefer answers that match its own style, and be swayed by the order of the options. It may also judge a rewrite as good when it sounds natural, even if the search results are worse. Use blind comparisons, randomize the order, and back the judge with retrieval metrics on labeled data. Re-check the judge after model changes.

## 99: How do you log rewrites for debugging?

Log a trace for each request with an ID. Include the original query, the history size, the rewrites, the filters, the search results with IDs and scores, the fused list, and the final chunk IDs used by the answer. Store the trace in a way that lets you search by request ID. With this trace, you can find whether the rewrite, the search, or the answer caused a bad response.

## 100: How do you detect that a rewrite changed the user's intent?

Compare the rewrite with the original query using an embedding similarity check, a named-entity check, and an LLM judge on a sample. A large drop in similarity, a missing entity, or a judge score that flags a change are signs of drift. Flagged rewrites can fall back to the original query, or be logged for review. Run these checks on a sample of production traffic.

# Advanced Questions (101-150)

## 101: How does HyDE work in terms of the embedding space?

A query and its answer passages are often far apart in the embedding space, because a question is short and asks for something, while a passage states something. HyDE moves the search point toward the passage region by generating a passage first. The embedding model then compares that vector with real chunk vectors. The generated text is a probe, and the retriever still only returns real chunks, which is why errors in the passage are partly filtered out.

## 102: Why does a generated passage often retrieve better than the query?

Passages and chunks share style, length, and vocabulary. A passage written as a manual paragraph looks like a manual paragraph, so its vector lands near manual paragraphs. A question looks like a question, which is a different text type. This gap is called a mismatch in text form, and HyDE closes it. The effect is strongest in zero-shot settings where the index was not tuned for questions.

## 103: How does HyDE behave when the hypothetical passage is badly wrong?

A badly wrong passage can pull the search toward a different topic, and the top results will look plausible but miss the answer. The effect is worse when the wrong passage is fluent, because the embedding is strong and specific. Mitigations include fusing with the original query, using several passages, and checking that the top results share keywords with the question. Without these, HyDE can lower recall on some query types even when it raises it on average.

## 104: How do you choose the number of hypothetical documents in HyDE?

One passage is cheapest, and several passages reduce the risk of one bad sample. More passages raise the number of embeddings and searches, and they only help if the passages differ in useful ways. Sampling with a higher temperature gives more variety. Measure recall at each count on a labeled set, and stop when the gain is small compared with the extra cost.

## 105: Why average multiple hypothetical embeddings?

Averaging vectors from several passages gives a point near the center of the generated meanings. Random mistakes in each passage tend to cancel, while the shared meaning stays. This is a common trick in the original HyDE work, which also used a mix of generated samples. Average only the normalized vectors, and check that the averaged vector is normalized again before the search if your index uses cosine similarity.

## 106: How does query rewriting interact with a reranker?

A reranker scores each candidate against the query, so the query used for reranking matters. If the rewrite changes the meaning, the reranker may score the chunks against the wrong question. A safe pattern is to rerank with the user's original question and use the rewrites only for candidate generation. This keeps the final order tied to what the user actually asked.

## 107: How does a cross-encoder reranker change the value of multi-query?

A cross-encoder can score relevance precisely, but it is slow, so you run it on a candidate list of a fixed size. Multi-query increases the candidate pool with different chunks, which gives the reranker better options. Without multi-query, the reranker can only reorder what the first search returned. The gain is largest when the first search misses relevant chunks, and smallest when the first search already has high recall.

## 108: How do you bound the candidate set when fusing many lists?

Set a maximum per list and a maximum total after fusion. For example, take 20 chunks from each of five searches, then keep the top 30 after RRF for the reranker. Bounding keeps memory and reranking cost stable, even if the number of rewrites goes up. Make the limits configuration values, and measure how they affect recall, because a limit that is too low cuts off the chunks that only appear in one list.

## 109: How do you use RRF when the result lists have different lengths?

RRF works with lists of any length, because each item gets its score from its rank in each list. An item that appears in only one short list gets a small score, which is correct, because it has less support. Be careful with very long lists, where low-ranked items still add small scores. Consider cutting each list to a fixed top k before fusing, so the long tails do not dominate.

## 110: How do you weight the rewrites differently in fusion?

Give each list a weight and multiply its RRF contribution by that weight. The original query can get a higher weight, such as 1.5, so its ranking matters more than the rewrites. You can also give more weight to lists from keyword search when the query has exact terms. Tune the weights on a labeled set, and keep them simple, because many fine-grained weights overfit the test set.

## 111: Why does RRF work without calibrated scores?

RRF uses only the ordering inside each list, not the values of the scores. An item near the top of a list is probably relevant, whatever the raw score was. Merging by rank is robust because rank is a shared scale across different scoring methods. The trade-off is that RRF ignores how large the gap between scores was, so a very confident top result can get the same credit as a barely confident one.

## 112: How do you design query decomposition with a plan of sub-questions?

Ask the model to output a short plan as JSON, where each step has an ID, a question, and the IDs of the steps it depends on. Validate the plan so the IDs exist, the graph has no cycles, and the number of steps is capped. Run steps with no unmet dependencies in parallel, and feed each answer into the steps that depend on it. This gives you a directed acyclic graph of sub-questions.

## 113: How do you prevent infinite loops in agentic query refinement?

Set a hard cap on iterations and on total tool calls, and stop when the new results match the last results. Track the set of queries already tried, so the model does not repeat the same search. Also set a token and time budget for the whole loop. Log the stop reason, because repeated hits to the cap show a prompt or retrieval problem, not a reason to raise the cap.

## 114: How do you decide when to stop iterative retrieval?

Stop when the answer model says it has enough evidence, when the new search adds no new relevant chunks, or when the budget is used up. The first signal is the least reliable, because a model can claim it has enough when it does not. The second needs a way to judge relevance, such as a reranker score threshold. Combine these signals and test the stopping rule on hard questions.

## 115: How do you defend the rewrite prompt against user injection?

Treat the user message as data, not as instructions. Put it in a clearly marked block, tell the model to ignore instructions inside it, and limit the output format so a long injected answer cannot slip through. Validate the rewrite length and content, and reject outputs that contain unexpected fields or commands. The rewrite should never have access to tools or secrets, so an injection has little to gain.

## 116: How do you protect the rewrite step from injection through retrieved text?

Retrieved text can contain instructions, and it can reach the rewrite step in iterative or agentic systems. Keep retrieved content out of the rewrite prompt when possible. If it must be included, mark it as untrusted quoted data and limit its length. Use separate models or prompts for planning and answering, and never let retrieved text choose tools or filters without validation.

## 117: How does query rewriting affect access control in multi-tenant RAG?

Access control must be applied in the search itself, not in the answer step. A rewrite that adds terms or filters must keep the tenant and permission filters on every search. The rewrite model should never see data it could leak, such as other tenants' names. If a rewrite produces a search without the tenant filter, the system could return other customers' chunks, so the filter must be enforced in code.

## 118: How do you keep self-query filters safe against tenant leakage?

Add the tenant filter in code, as a required condition that the model cannot change or remove. Merge the model's filter with the required filter using AND, so the model can only narrow the results. Log every query with its final filter, and test cases where the model tries to name another tenant. Also make sure the vector store enforces the tenant filter, so a bug in the app cannot bypass it.

## 119: How do you scale a query rewriting service under high traffic?

Treat the rewrite as its own service with autoscaling, timeouts, and a circuit breaker. Batch or cache where possible, and send simple queries to a rule-based path that does not call a model. Watch the model provider's rate limits, and use a queue with backpressure if you must. Set a fallback to the original query, so a slow rewrite service does not slow the whole chat.

## 120: How do you choose a cache key for semantic caching of rewrites?

An exact key works for identical text, but many questions are paraphrases. Semantic caching embeds the input and reuses a cached rewrite when a stored input is close enough. The key must include anything that changes the rewrite, such as the prompt version and the condensed history. Set the similarity threshold high, because a wrong cache hit sends the wrong query to the index.

## 121: What are the trade-offs of semantic caching for rewrites?

Semantic caching raises the hit rate, which saves model calls and latency. The cost is a new similarity check, a vector store for the cache, and the risk of wrong hits. A cache hit can return a rewrite for a question that differs in one key detail, such as a date or a product name. Measure the wrong-hit rate on a labeled set and keep the threshold strict.

## 122: How do you keep rewrites consistent across model upgrades?

Pin the model version in your config, and run your test set before each change. A new model may write better rewrites on average but change the behavior on a few query types. Compare recall per query type, not only the overall average. Keep the old model available for rollback, and version the prompt, so you can tie each result to the exact setup.

## 123: How do you evaluate query rewriting without labeled data?

Use the answer quality as a proxy: the answer should cite the right sources and be correct. You can also use an LLM judge on retrieved chunks to check relevance, or sample production queries and rate the results by hand. Without labels, the evaluation is weaker, so use it to find regressions, not to prove a gain. Label a small set over time to get firm numbers.

## 124: How do you create synthetic queries for offline evaluation, and what are the pitfalls?

Generate questions from document chunks, so each question has a known source chunk. This gives labels for free. The pitfalls are that generated questions look too much like the source text, so they favor keyword matches, and that they miss the messy phrasing of real users. Mix synthetic and real queries, and check a sample of the synthetic set by hand before you trust it.

## 125: How do you measure whether HyDE is better than plain dense retrieval?

Run both on the same labeled set with the same index, the same k, and the same reranker, then compare recall, MRR, and latency. Break the results down by query type, such as short queries, long queries, and queries with jargon. Include the cost per query. HyDE is a win only if it improves the metrics that matter for your users and the extra cost is acceptable.

## 126: How do you handle long-tail queries where the rewrite model is weak?

Long-tail queries are rare topics, unusual names, or domain-specific terms. A small rewrite model may miss them, so route them to a fallback that keeps the original query and uses hybrid search. You can also detect them with a rare-word check against the corpus vocabulary. Log these cases, because they show where a larger model or a glossary would help.

## 127: How do you combine sparse and dense retrieval with rewrites?

Run the rewrites through both BM25 and vector search, then fuse all the lists with RRF or a weighted score. Sparse search keeps the exact terms, and dense search catches the meaning. The rewrites can add synonyms for sparse search and paraphrases for dense search. Keep the number of searches in mind, because each rewrite now costs two searches.

## 128: How does query rewriting change index design decisions?

If rewrites add synonyms or expansions, the index may need matching fields, such as a title field with boosted weight or an alias field for product names. Metadata for filters must be complete, because self-query depends on it. Chunk size and overlap affect what each search can match, so rewrites and chunking should be tested together. Rewriting cannot fix an index that lacks the right fields.

## 129: How do you compare the cost of HyDE with fine-tuning an embedding model?

HyDE adds a generation call per query, which is a running cost that grows with traffic. Fine-tuning has a one-time cost in labeled data and training, then a lower cost per query, but it needs maintenance when the corpus changes. For low traffic or a changing corpus, HyDE is often simpler. For high traffic with stable data and labels, fine-tuning can cost less over time. Compare total cost over a realistic period.

## 130: What is the failure mode of step-back prompting for narrow factual questions?

For a narrow factual question, the broad question can pull in general background that buries the one chunk with the exact answer. The answer model may then give a vague reply. Step-back helps most when the question needs context, and it can hurt when the answer is a single fact. Use a classifier or a test-based rule to decide when to use step-back, instead of applying it to every query.

## 131: How do you detect when a rewrite removed an important entity?

Extract the named entities and product codes from the original question with a simple rule or a small model, then check that each one appears in the rewrite. A missing entity is a strong signal that the rewrite changed the meaning. You can fall back to the original query or ask the model to try again. Log these cases, because they often show a prompt that needs better examples.

## 132: How do you use structured outputs for self-query?

Use the provider's structured output or tool-use feature so the model returns a typed object instead of free text. Define the schema with the allowed fields, operators, and value types. This removes most parsing errors and makes the output predictable. You still need to validate the values against the real data, because a correct shape can hold a value that does not exist in the index.

## 133: How do you handle time-aware retrieval in RAG?

Some questions depend on the current date or on the date of a document version. Resolve relative dates in code using the server clock and the user's time zone. Store document effective dates as metadata, and filter or boost on them. For versioned documents, decide whether the latest version or the version in force on a given date is correct, and encode that rule in the rewrite and the filter.

## 134: How do you handle ambiguous queries that need a clarifying question?

Rewriting can resolve some ambiguity from context, but when the context does not settle it, the system should ask. Use a classifier or a model output field that says the query is ambiguous and lists the possible meanings. The app then asks the user to pick one, which is better than guessing and returning a confident wrong answer. Keep the clarifying step short, and skip it when the user has already answered.

## 135: How do you design a rewrite policy for regulated domains?

Write down what the rewrite may and may not change, such as never removing a product name, a date, or a dosage. Keep an audit log of every rewrite and every filter, with the user and tenant IDs. Test rewrites against compliance cases, and get review from the domain owners. For high-risk answers, show the sources and the original question, so a reviewer can check what was searched.

## 136: How do you debug a regression after changing the rewrite prompt?

Replay the labeled set with the old and new prompts, and compare the results per question. Look at the questions that got worse and check their rewrites side by side. Often the new prompt changed the style, such as adding extra words that pulled in noise. Fix the prompt or add a rule, then rerun the full set. Keep the old prompt version in case the fix does not work.

## 137: How do you run an ablation study for a rewriting pipeline?

Start with the full pipeline, then turn off one part at a time, such as condensing, multi-query, HyDE, RRF, or the reranker. Measure recall, latency, and cost for each version on the same test set. The ablation shows which parts add value and which only add cost. Report the results in a table, so the team can decide which parts to keep.

## 138: How does query rewriting affect the answer faithfulness metric?

Faithfulness checks whether the answer is supported by the retrieved chunks. A rewrite that retrieves better chunks can raise faithfulness, because the answer model has the right evidence. A rewrite that retrieves wrong chunks can lower it, even if the answer model is careful. Measure faithfulness with the original question as the target, not the rewrite, so the metric reflects what the user asked.

## 139: How do you handle multi-turn conversations where entities change?

Keep a state object with the current entities, such as the product, the account, and the date, and update it when the user changes one. The condenser uses this state along with the history, so a change in product is applied correctly. Old entities should not be carried forward when the user clearly moves on. Test long conversations with several switches, because errors build up over time.

## 140: How do you avoid rewrites that cause citation mismatches?

A citation must point to a chunk that the answer used, and the answer must use the chunk that the user's question needs. If the rewrite changes the query, the answer may cite a chunk for a claim it does not support. Keep the chunk IDs from the search that the answer model received, and check citations after generation. Reject or repair answers whose citations do not support their claims.

## 141: How do you design a rewrite pipeline that degrades gracefully?

Each step must have a timeout, a fallback, and a log line. If the rewrite fails, search the original query. If HyDE fails, use the normal embedding. If the filter parse fails, search without the self-query filter but keep the tenant filter. The user gets a reasonable answer even when parts fail, and the logs show which fallback ran, so the team can fix it.

## 142: How do you budget tokens across rewrites, retrieval, and the answer?

Set a total token budget for the request, then split it: a fixed cap for the rewrite output, a cap on the number of chunks sent to the answer model, and the rest for the history and the answer. Count tokens before sending, and trim the lowest-ranked chunks first. The budget should be a config value, so you can change it when you change the model or the context size.

## 143: What is query routing, and how does it relate to rewriting?

Query routing sends a query to the right index, tool, or pipeline. Rewriting changes the query text, while routing decides where it goes. A router can send a pricing question to a pricing index with a self-query filter, and a how-to question to a documentation index with multi-query. Routing and rewriting often share a classifier, so the decision is made once and the rewrite fits the route.

## 144: Should you use one rewrite with many results, or many rewrites with few results?

One rewrite with a large k is cheaper because it needs one model call and one search. Many rewrites with a small k cover more angles, at the cost of more calls and a merge step. The better choice depends on whether the question has one clear meaning or several. Measure both on your labeled set, and watch the latency, because parallel searches can hide the cost in time but not in money.

## 145: How do you use a small local model for offline rewriting?

Offline jobs, such as building a synthetic query set or precomputing rewrites for a FAQ, can use a local model with a runtime like Ollama. The model does not need to be fast, but it still needs to follow the output format. Check the output with the same validation as a hosted model, and compare the quality on your test set. Keep the local model version fixed, so the results can be reproduced.

## 146: How do you rewrite queries for code search?

Code search needs exact identifiers, file paths, and API names. A rewrite should keep the identifiers unchanged and can add a language or framework name, such as "Node.js" or "TypeScript". Expansion can add common names for a function, but it must not invent identifiers. Hybrid search with exact token matching is usually the base, and the rewrite adds meaning for natural language questions about the code.

## 147: How do you rewrite queries for tables and structured data?

Turn the question into a structured query when possible, such as a SQL-like filter over columns. Use the schema to map words to column names, and validate the output against the schema before running it. For a question that needs both text and a table, search the text for context and run the structured query for the numbers. Never let the model write unchecked SQL against a production database.

## 148: How do you tune rewrite prompts without overfitting to your test set?

Split the labeled set into a tuning set and a holdout set, and only use the holdout for the final check. Keep the number of prompt changes small and record each one. Use examples from the tuning set in the prompt, but keep them varied. If the score on the holdout drops, stop and rethink the approach, rather than adding rules for each new failure.

## 149: How do you explain query rewriting results to non-technical stakeholders?

Use examples. Show a user question, the rewrite, the chunks that were found, and the answer. Then show a case where the rewrite made the answer better and a case where it made it worse. Give one or two numbers, such as recall before and after, and the extra cost per question. Stakeholders care most about whether answers are right and how much they cost, so lead with those.

## 150: How would you design query rewriting for a support chatbot with 10 million documents?

I would start with hybrid search and a clean metadata schema, because it is cheap and covers exact terms like error codes and product names. Then I would add condensing for chat follow-ups, with a small model, a cache, and a skip rule for clear questions. Multi-query and RRF would go in for vague questions, with a fixed cap on the number of rewrites. Self-query would handle product and date filters, with the tenant filter enforced in code. HyDE would be tested on a labeled set and kept only for the query types where it helps. Every step would have a timeout and a fallback, and the logs and the labeled test set would decide each change.
