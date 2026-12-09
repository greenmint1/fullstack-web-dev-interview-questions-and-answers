# RAG Evaluation (RAGAS) Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions about evaluating retrieval-augmented generation (RAG) systems, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers cover retrieval metrics such as recall@k, MRR and nDCG, generation metrics such as faithfulness and answer relevancy, the RAGAS library, LLM-as-judge scoring, building test sets, other tools like DeepEval, TruLens, promptfoo and Phoenix, and how offline and online evaluation fit together.

RAGAS is a Python library, so its examples use Python. The RAGAS examples follow the 0.4 style, where metrics are imported from `ragas.metrics.collections` and called with keyword arguments. Older 0.1 to 0.3 code used `EvaluationDataset`, `SingleTurnSample` and `evaluate()`, and those names still appear in many blog posts, so the answers mention them where you are likely to meet them. Metric code that is not tied to RAGAS is written in JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does it mean to evaluate a RAG system?](#1-what-does-it-mean-to-evaluate-a-rag-system)
- [2: Why is evaluating RAG harder than evaluating a plain LLM prompt?](#2-why-is-evaluating-rag-harder-than-evaluating-a-plain-llm-prompt)
- [3: What are the two main groups of RAG metrics?](#3-what-are-the-two-main-groups-of-rag-metrics)
- [4: What is recall@k?](#4-what-is-recallk)
- [5: What is precision@k?](#5-what-is-precisionk)
- [6: What is MRR?](#6-what-is-mrr)
- [7: What is nDCG?](#7-what-is-ndcg)
- [8: How do you compute recall@k in JavaScript?](#8-how-do-you-compute-recallk-in-javascript)
- [9: What is faithfulness in RAG evaluation?](#9-what-is-faithfulness-in-rag-evaluation)
- [10: What is answer relevancy?](#10-what-is-answer-relevancy)
- [11: What is context precision?](#11-what-is-context-precision)
- [12: What is context recall?](#12-what-is-context-recall)
- [13: What is RAGAS?](#13-what-is-ragas)
- [14: How do you install RAGAS?](#14-how-do-you-install-ragas)
- [15: What does the RAGAS 0.4 faithfulness example look like?](#15-what-does-the-ragas-04-faithfulness-example-look-like)
- [16: Why does the RAGAS 0.4 example use AsyncOpenAI?](#16-why-does-the-ragas-04-example-use-asyncopenai)
- [17: What kind of input does a RAG evaluation dataset need?](#17-what-kind-of-input-does-a-rag-evaluation-dataset-need)
- [18: What is a reference answer, and why does it matter?](#18-what-is-a-reference-answer-and-why-does-it-matter)
- [19: What is a golden dataset?](#19-what-is-a-golden-dataset)
- [20: What is offline evaluation?](#20-what-is-offline-evaluation)
- [21: What is online evaluation?](#21-what-is-online-evaluation)
- [22: What is LLM-as-judge?](#22-what-is-llm-as-judge)
- [23: Why do RAG evaluations use an LLM judge instead of exact string matching?](#23-why-do-rag-evaluations-use-an-llm-judge-instead-of-exact-string-matching)
- [24: What is a test set in RAG evaluation?](#24-what-is-a-test-set-in-rag-evaluation)
- [25: What is a synthetic test set?](#25-what-is-a-synthetic-test-set)
- [26: What is the difference between a relevant and a retrieved document?](#26-what-is-the-difference-between-a-relevant-and-a-retrieved-document)
- [27: What does a hit rate measure?](#27-what-does-a-hit-rate-measure)
- [28: Why do you need separate retrieval and generation metrics?](#28-why-do-you-need-separate-retrieval-and-generation-metrics)
- [29: What is a good first set of metrics for a small RAG app?](#29-what-is-a-good-first-set-of-metrics-for-a-small-rag-app)
- [30: What is a score threshold in evaluation?](#30-what-is-a-score-threshold-in-evaluation)
- [31: What is a baseline run?](#31-what-is-a-baseline-run)
- [32: What does the range of RAGAS faithfulness scores look like?](#32-what-does-the-range-of-ragas-faithfulness-scores-look-like)
- [33: What is a hallucination in RAG?](#33-what-is-a-hallucination-in-rag)
- [34: What is the difference between a retrieval miss and a generation failure?](#34-what-is-the-difference-between-a-retrieval-miss-and-a-generation-failure)
- [35: What is the top k setting in retrieval?](#35-what-is-the-top-k-setting-in-retrieval)
- [36: What is a chunk in terms of evaluation?](#36-what-is-a-chunk-in-terms-of-evaluation)
- [37: Why do chunk IDs matter for evaluation labels?](#37-why-do-chunk-ids-matter-for-evaluation-labels)
- [38: What is a false positive in retrieval?](#38-what-is-a-false-positive-in-retrieval)
- [39: What is a false negative in retrieval?](#39-what-is-a-false-negative-in-retrieval)
- [40: How do you measure answer correctness against a reference?](#40-how-do-you-measure-answer-correctness-against-a-reference)
- [41: What is semantic similarity in evaluation?](#41-what-is-semantic-similarity-in-evaluation)
- [42: What is cosine similarity?](#42-what-is-cosine-similarity)
- [43: What does a low context precision score usually mean?](#43-what-does-a-low-context-precision-score-usually-mean)
- [44: What does a high faithfulness score with a low correctness score mean?](#44-what-does-a-high-faithfulness-score-with-a-low-correctness-score-mean)
- [45: What is a regression in RAG evaluation?](#45-what-is-a-regression-in-rag-evaluation)
- [46: Why should you read individual examples as well as the averages?](#46-why-should-you-read-individual-examples-as-well-as-the-averages)
- [47: What is a per-query metric?](#47-what-is-a-per-query-metric)
- [48: What is the difference between precision and faithfulness?](#48-what-is-the-difference-between-precision-and-faithfulness)
- [49: Can you evaluate a RAG system without any labels?](#49-can-you-evaluate-a-rag-system-without-any-labels)
- [50: What is the first step when a RAG answer looks wrong?](#50-what-is-the-first-step-when-a-rag-answer-looks-wrong)

### Moderate Questions (51-100)

- [51: How do you compute MRR over a set of queries?](#51-how-do-you-compute-mrr-over-a-set-of-queries)
- [52: How do you compute nDCG@k in JavaScript?](#52-how-do-you-compute-ndcgk-in-javascript)
- [53: Why is nDCG better than precision@k when relevance has levels?](#53-why-is-ndcg-better-than-precisionk-when-relevance-has-levels)
- [54: How do you compute context precision using the RAGAS definition?](#54-how-do-you-compute-context-precision-using-the-ragas-definition)
- [55: What is the difference between context precision and precision@k?](#55-what-is-the-difference-between-context-precision-and-precisionk)
- [56: How does faithfulness get computed inside RAGAS?](#56-how-does-faithfulness-get-computed-inside-ragas)
- [57: What are the weak points of an LLM judge for faithfulness?](#57-what-are-the-weak-points-of-an-llm-judge-for-faithfulness)
- [58: How do you choose the judge model?](#58-how-do-you-choose-the-judge-model)
- [59: What is judge agreement, and how do you measure it?](#59-what-is-judge-agreement-and-how-do-you-measure-it)
- [60: What is position bias in LLM-as-judge?](#60-what-is-position-bias-in-llm-as-judge)
- [61: What is verbosity bias?](#61-what-is-verbosity-bias)
- [62: How do you write a judge prompt for RAG relevance?](#62-how-do-you-write-a-judge-prompt-for-rag-relevance)
- [63: Why should the judge return JSON?](#63-why-should-the-judge-return-json)
- [64: What is a test set generated from documents, and how do you make it?](#64-what-is-a-test-set-generated-from-documents-and-how-do-you-make-it)
- [65: What is the risk of building a test set with the same LLM that generates answers?](#65-what-is-the-risk-of-building-a-test-set-with-the-same-llm-that-generates-answers)
- [66: How do you build a test set from real user logs?](#66-how-do-you-build-a-test-set-from-real-user-logs)
- [67: What is stratified sampling for a test set?](#67-what-is-stratified-sampling-for-a-test-set)
- [68: How many test examples do you need?](#68-how-many-test-examples-do-you-need)
- [69: What is a paired comparison in evaluation?](#69-what-is-a-paired-comparison-in-evaluation)
- [70: What statistical test works for comparing two RAG versions on the same questions?](#70-what-statistical-test-works-for-comparing-two-rag-versions-on-the-same-questions)
- [71: Why are retrieval labels often at the document level instead of the chunk level?](#71-why-are-retrieval-labels-often-at-the-document-level-instead-of-the-chunk-level)
- [72: What is query rewriting, and why does it affect evaluation?](#72-what-is-query-rewriting-and-why-does-it-affect-evaluation)
- [73: How do you evaluate a reranker?](#73-how-do-you-evaluate-a-reranker)
- [74: What is the difference between hybrid search and vector search in evaluation?](#74-what-is-the-difference-between-hybrid-search-and-vector-search-in-evaluation)
- [75: Why is the embedding model part of the evaluation?](#75-why-is-the-embedding-model-part-of-the-evaluation)
- [76: What is a chunk-size sweep?](#76-what-is-a-chunk-size-sweep)
- [77: How does top k affect faithfulness?](#77-how-does-top-k-affect-faithfulness)
- [78: What is context utilization?](#78-what-is-context-utilization)
- [79: What is noise sensitivity?](#79-what-is-noise-sensitivity)
- [80: How do you test a RAG system for questions with no answer in the corpus?](#80-how-do-you-test-a-rag-system-for-questions-with-no-answer-in-the-corpus)
- [81: What is answer relevancy in the RAGAS approach?](#81-what-is-answer-relevancy-in-the-ragas-approach)
- [82: What is a canary test in RAG?](#82-what-is-a-canary-test-in-rag)
- [83: What is a hard negative in retrieval evaluation?](#83-what-is-a-hard-negative-in-retrieval-evaluation)
- [84: How do you handle multi-turn conversations in RAG evaluation?](#84-how-do-you-handle-multi-turn-conversations-in-rag-evaluation)
- [85: What is the risk of evaluating only the final answer?](#85-what-is-the-risk-of-evaluating-only-the-final-answer)
- [86: What is a trace in the context of RAG evaluation?](#86-what-is-a-trace-in-the-context-of-rag-evaluation)
- [87: How do you log retrieval results so you can evaluate later?](#87-how-do-you-log-retrieval-results-so-you-can-evaluate-later)
- [88: What is the difference between a metric and a guardrail?](#88-what-is-the-difference-between-a-metric-and-a-guardrail)
- [89: How do you use a judge at runtime?](#89-how-do-you-use-a-judge-at-runtime)
- [90: What is the cost of LLM-based evaluation?](#90-what-is-the-cost-of-llm-based-evaluation)
- [91: How do you make evaluation runs repeatable?](#91-how-do-you-make-evaluation-runs-repeatable)
- [92: What is a judge's temperature and why does it matter for evaluation?](#92-what-is-a-judges-temperature-and-why-does-it-matter-for-evaluation)
- [93: What are DeepEval's main ideas?](#93-what-are-deepevals-main-ideas)
- [94: What is TruLens's RAG triad?](#94-what-is-trulenss-rag-triad)
- [95: What is promptfoo used for in RAG evaluation?](#95-what-is-promptfoo-used-for-in-rag-evaluation)
- [96: What is Arize Phoenix?](#96-what-is-arize-phoenix)
- [97: How do you choose between RAGAS, DeepEval, TruLens, promptfoo and Phoenix?](#97-how-do-you-choose-between-ragas-deepeval-trulens-promptfoo-and-phoenix)
- [98: Can you use RAGAS and promptfoo together?](#98-can-you-use-ragas-and-promptfoo-together)
- [99: What is a bad test case, and how do you find them?](#99-what-is-a-bad-test-case-and-how-do-you-find-them)
- [100: What is the main trade-off in RAG evaluation?](#100-what-is-the-main-trade-off-in-rag-evaluation)

### Advanced Questions (101-150)

- [101: How would you design an evaluation pipeline for a RAG system that serves many teams?](#101-how-would-you-design-an-evaluation-pipeline-for-a-rag-system-that-serves-many-teams)
- [102: How do you keep judge prompts from drifting over time?](#102-how-do-you-keep-judge-prompts-from-drifting-over-time)
- [103: How do you estimate the error rate of an LLM judge?](#103-how-do-you-estimate-the-error-rate-of-an-llm-judge)
- [104: What is a bias-corrected estimate of a pass rate?](#104-what-is-a-bias-corrected-estimate-of-a-pass-rate)
- [105: How does faithfulness scoring behave on long answers with many claims?](#105-how-does-faithfulness-scoring-behave-on-long-answers-with-many-claims)
- [106: What are the limits of claim-level faithfulness?](#106-what-are-the-limits-of-claim-level-faithfulness)
- [107: How do you evaluate citation quality in a RAG answer?](#107-how-do-you-evaluate-citation-quality-in-a-rag-answer)
- [108: How do you evaluate a RAG system that uses tool calls or agents to retrieve?](#108-how-do-you-evaluate-a-rag-system-that-uses-tool-calls-or-agents-to-retrieve)
- [109: How do you evaluate structured retrieval over SQL or a knowledge graph?](#109-how-do-you-evaluate-structured-retrieval-over-sql-or-a-knowledge-graph)
- [110: What is the effect of index staleness on evaluation?](#110-what-is-the-effect-of-index-staleness-on-evaluation)
- [111: How do you evaluate a RAG system for multilingual content?](#111-how-do-you-evaluate-a-rag-system-for-multilingual-content)
- [112: How do you measure retrieval quality without human labels at scale?](#112-how-do-you-measure-retrieval-quality-without-human-labels-at-scale)
- [113: What is the relationship between recall@k and context recall?](#113-what-is-the-relationship-between-recallk-and-context-recall)
- [114: What is the best way to set k for retrieval evaluation?](#114-what-is-the-best-way-to-set-k-for-retrieval-evaluation)
- [115: How do you evaluate a reranker that changes the order of a candidate list?](#115-how-do-you-evaluate-a-reranker-that-changes-the-order-of-a-candidate-list)
- [116: What is the effect of score normalization in hybrid search on evaluation?](#116-what-is-the-effect-of-score-normalization-in-hybrid-search-on-evaluation)
- [117: How do you detect evaluation leakage?](#117-how-do-you-detect-evaluation-leakage)
- [118: How do you evaluate a system whose documents change every day?](#118-how-do-you-evaluate-a-system-whose-documents-change-every-day)
- [119: What is a confidence interval for a RAG metric, and how do you compute one?](#119-what-is-a-confidence-interval-for-a-rag-metric-and-how-do-you-compute-one)
- [120: How do you test whether a change in faithfulness is real or noise?](#120-how-do-you-test-whether-a-change-in-faithfulness-is-real-or-noise)
- [121: How does multiple testing affect RAG evaluation?](#121-how-does-multiple-testing-affect-rag-evaluation)
- [122: How do you pick a faithfulness threshold for production gating?](#122-how-do-you-pick-a-faithfulness-threshold-for-production-gating)
- [123: Why is a single aggregate score a poor release gate?](#123-why-is-a-single-aggregate-score-a-poor-release-gate)
- [124: How do you design a human review process for RAG outputs?](#124-how-do-you-design-a-human-review-process-for-rag-outputs)
- [125: How do you evaluate a RAG system for safety and policy?](#125-how-do-you-evaluate-a-rag-system-for-safety-and-policy)
- [126: What is a prompt injection risk in retrieved content, and how do you test it?](#126-what-is-a-prompt-injection-risk-in-retrieved-content-and-how-do-you-test-it)
- [127: How do you evaluate latency and cost next to quality?](#127-how-do-you-evaluate-latency-and-cost-next-to-quality)
- [128: What is a Pareto analysis in RAG configuration?](#128-what-is-a-pareto-analysis-in-rag-configuration)
- [129: How do you evaluate a RAG system when the ground truth is ambiguous?](#129-how-do-you-evaluate-a-rag-system-when-the-ground-truth-is-ambiguous)
- [130: How do you handle a question where the documents disagree?](#130-how-do-you-handle-a-question-where-the-documents-disagree)
- [131: What is the difference between evaluating the retriever in isolation and end to end?](#131-what-is-the-difference-between-evaluating-the-retriever-in-isolation-and-end-to-end)
- [132: How do you use retrieval metrics to set a context budget?](#132-how-do-you-use-retrieval-metrics-to-set-a-context-budget)
- [133: What is the danger of a judge that shares a model family with the generator?](#133-what-is-the-danger-of-a-judge-that-shares-a-model-family-with-the-generator)
- [134: How do you evaluate RAG answers that include tables, code or numbers?](#134-how-do-you-evaluate-rag-answers-that-include-tables-code-or-numbers)
- [135: How do you keep the evaluation set from going stale?](#135-how-do-you-keep-the-evaluation-set-from-going-stale)
- [136: What is query distribution shift, and why does it matter?](#136-what-is-query-distribution-shift-and-why-does-it-matter)
- [137: How do you use LLM judges in a streaming setting?](#137-how-do-you-use-llm-judges-in-a-streaming-setting)
- [138: How would you compare two judges, such as a small model and a large model?](#138-how-would-you-compare-two-judges-such-as-a-small-model-and-a-large-model)
- [139: What is a golden trace, and how is it used?](#139-what-is-a-golden-trace-and-how-is-it-used)
- [140: How do you evaluate the effect of a new embedding model on an existing index?](#140-how-do-you-evaluate-the-effect-of-a-new-embedding-model-on-an-existing-index)
- [141: What is metric gaming in RAG evaluation, and how do you prevent it?](#141-what-is-metric-gaming-in-rag-evaluation-and-how-do-you-prevent-it)
- [142: How do you evaluate a RAG system for accessibility of its answers?](#142-how-do-you-evaluate-a-rag-system-for-accessibility-of-its-answers)
- [143: What is a shadow evaluation?](#143-what-is-a-shadow-evaluation)
- [144: How do you use A/B tests together with offline RAG metrics?](#144-how-do-you-use-ab-tests-together-with-offline-rag-metrics)
- [145: How do you evaluate feedback signals from users?](#145-how-do-you-evaluate-feedback-signals-from-users)
- [146: What is the role of a data flywheel in RAG evaluation?](#146-what-is-the-role-of-a-data-flywheel-in-rag-evaluation)
- [147: How would you design a RAG evaluation system from scratch for a regulated domain?](#147-how-would-you-design-a-rag-evaluation-system-from-scratch-for-a-regulated-domain)
- [148: A RAG system's faithfulness rose from 0.82 to 0.91 after a prompt change, but users complain more. What do you check?](#148-a-rag-systems-faithfulness-rose-from-082-to-091-after-a-prompt-change-but-users-complain-more-what-do-you-check)
- [149: Retrieval recall@10 dropped after you changed chunk size from 512 to 256 tokens. The final answers look similar. How do you explain this?](#149-retrieval-recall10-dropped-after-you-changed-chunk-size-from-512-to-256-tokens-the-final-answers-look-similar-how-do-you-explain-this)
- [150: How would you explain RAG evaluation results to a product manager who wants one number?](#150-how-would-you-explain-rag-evaluation-results-to-a-product-manager-who-wants-one-number)

---

# Easy Questions (1-50)

## 1: What does it mean to evaluate a RAG system?

Evaluating a RAG system means checking whether it finds the right documents and whether the final answer is correct, grounded in those documents, and useful to the user. A RAG system has two parts, retrieval and generation, and each part can fail on its own. Good evaluation measures both parts separately so you know where a problem comes from.

## 2: Why is evaluating RAG harder than evaluating a plain LLM prompt?

A RAG answer depends on what the retriever returned, so a good model can still give a wrong answer when the context is wrong. The output is also free text, so there is often no single exact answer to compare against. You need metrics for the retrieved context, for the answer, and for how the two relate.

## 3: What are the two main groups of RAG metrics?

Retrieval metrics measure the search step. They ask whether the relevant chunks were returned and how high they were ranked. Generation metrics measure the answer step. They ask whether the answer is faithful to the context, relevant to the question, and correct compared with a reference answer.

## 4: What is recall@k?

Recall@k is the share of all relevant documents that show up in the top k results. If a query has 4 relevant chunks and 3 of them are in the top 5 results, recall@5 is 0.75. It tells you whether the retriever is finding the material at all.

## 5: What is precision@k?

Precision@k is the share of the top k results that are relevant. If 2 of the top 5 chunks are relevant, precision@5 is 0.4. It tells you how much noise the generator has to read.

## 6: What is MRR?

MRR stands for mean reciprocal rank. For each query, you take 1 divided by the rank of the first relevant result, then average those values across all queries. It is useful when the user only needs one good hit near the top.

## 7: What is nDCG?

nDCG stands for normalized discounted cumulative gain. It rewards relevant results that appear near the top, and it can use graded relevance scores such as 0, 1, 2 and 3. The score is divided by the best possible score for the same results, so it falls between 0 and 1.

## 8: How do you compute recall@k in JavaScript?

You need the ranked list of document IDs and the set of IDs that are relevant for the query. Count how many relevant IDs appear in the first k results and divide by the total number of relevant IDs.

```javascript
function recallAtK(rankedIds, relevantIds, k) {
  const relevant = new Set(relevantIds);
  if (relevant.size === 0) return 0;
  const hits = rankedIds.slice(0, k).filter((id) => relevant.has(id)).length;
  return hits / relevant.size;
}

console.log(recallAtK(["d3", "d7", "d1", "d9"], ["d1", "d2"], 3)); // 0.5
```

## 9: What is faithfulness in RAG evaluation?

Faithfulness checks whether the claims in the answer are supported by the retrieved context. An answer can be fluent and relevant but still invent facts that are not in the documents. A faithfulness score is high when the answer stays inside the evidence.

## 10: What is answer relevancy?

Answer relevancy checks whether the answer addresses the question that was asked. An answer can be accurate and still ignore part of the question, or add off-topic detail. This metric looks at the match between the question and the answer, not at whether the facts are true.

## 11: What is context precision?

Context precision checks whether the useful chunks were ranked near the top of the retrieved list. It looks at the order of the chunks, not only whether they were returned. A high score means the generator sees the helpful text first.

## 12: What is context recall?

Context recall checks whether the retrieved context contains the information needed to produce the reference answer. It needs a reference answer, which is a ground truth written by a person. If the reference contains facts that no retrieved chunk supports, the score goes down.

## 13: What is RAGAS?

RAGAS is an open-source Python library for evaluating RAG pipelines. It provides metrics such as faithfulness, answer relevancy and context precision, and it uses an LLM as a judge to score them. The project started as a research paper and is now a general evaluation toolkit.

## 14: How do you install RAGAS?

You install it with pip. The package name is `ragas`.

```bash
pip install ragas
```

The metrics call an LLM, so you also need an API key for the model provider you choose, for example `OPENAI_API_KEY` for OpenAI.

## 15: What does the RAGAS 0.4 faithfulness example look like?

In RAGAS 0.4, you create an async client, wrap it with `llm_factory`, build the metric, and call `ascore` with keyword arguments. The result has a `value` attribute.

```python
import asyncio

from openai import AsyncOpenAI
from ragas.llms import llm_factory
from ragas.metrics.collections import Faithfulness

client = AsyncOpenAI()
llm = llm_factory("gpt-4o-mini", client=client)
scorer = Faithfulness(llm=llm)


async def main():
    result = await scorer.ascore(
        user_input="When was the first super bowl?",
        response="The first superbowl was held on Jan 15, 1967",
        retrieved_contexts=[
            "The First AFL-NFL World Championship Game was played on January 15, 1967, "
            "at the Los Angeles Memorial Coliseum."
        ],
    )
    print(result.value)


asyncio.run(main())
```

## 16: Why does the RAGAS 0.4 example use AsyncOpenAI?

The collections metrics in RAGAS 0.4 are async, and `ascore` is the async call. You can also call `scorer.score(...)` for a synchronous call. The client has to be passed into `llm_factory` because in 0.4 the factory does not create the client for you from a model name alone.

## 17: What kind of input does a RAG evaluation dataset need?

Each row usually has the user question, the answer the system produced, the list of retrieved chunks, and often a reference answer. Some metrics need only the question, answer and context, while others also need the reference. The exact fields depend on the metric you choose.

## 18: What is a reference answer, and why does it matter?

A reference answer, sometimes called a ground truth, is the correct answer written by a person or agreed on by experts. Metrics like context recall and answer correctness compare the system output with it. Without a reference, you can still measure faithfulness and relevancy, but you cannot measure correctness directly.

## 19: What is a golden dataset?

A golden dataset is a fixed set of questions with expected answers and, for RAG, the documents that should be retrieved. You use it as a repeatable test, so the same inputs can be run again after every change to chunking, the embedding model or the prompt. It is usually small at first, around 50 to 200 items.

## 20: What is offline evaluation?

Offline evaluation runs the RAG pipeline on a fixed test set before release. You compare scores between versions and block a release when the scores drop. It is repeatable, but it only covers the questions you wrote down.

## 21: What is online evaluation?

Online evaluation measures the system on real traffic. It uses signals such as thumbs up or down, follow-up questions, copy events, escalations to a human, and sampled answers scored by an LLM judge. It shows real user problems, but the signals are noisy.

## 22: What is LLM-as-judge?

LLM-as-judge means using a language model to score an output against a rubric. For RAG, the judge reads the question, the context and the answer, then returns a score or a yes or no decision for each claim. It scales better than human review, but it can be biased and needs its own checks.

## 23: Why do RAG evaluations use an LLM judge instead of exact string matching?

Two correct answers can use different words, so exact matching marks good answers as wrong. Faithfulness also asks whether a claim is supported by a passage, which is a reading task rather than a string task. An LLM judge can read meaning, although you must check its agreement with humans.

## 24: What is a test set in RAG evaluation?

A test set is a list of test cases. Each case usually has a question, a reference answer, and the document IDs or passages that should be retrieved. The test set is the input for both retrieval and generation metrics.

## 25: What is a synthetic test set?

A synthetic test set is generated by an LLM from your documents. The model reads a chunk, writes a question that the chunk answers, and records the chunk as the source. It is a fast way to start, but generated questions are often easier than real user questions.

## 26: What is the difference between a relevant and a retrieved document?

A relevant document is one that should help answer the question, based on a label or judgment. A retrieved document is one the system returned. Retrieval metrics compare the two sets.

## 27: What does a hit rate measure?

Hit rate, sometimes called hit@k, is the share of queries where at least one relevant document appears in the top k results. It is a simpler metric than recall because it does not count how many relevant documents were found. Many teams use it as a first check.

## 28: Why do you need separate retrieval and generation metrics?

If the answer is wrong, the cause could be bad retrieval or bad generation. When you track both, you can tell whether to fix the chunking and search, or to change the prompt and model. Without the split, you only see one number and guess at the cause.

## 29: What is a good first set of metrics for a small RAG app?

Start with recall@5 or hit rate for retrieval, and faithfulness plus answer relevancy for generation. Add a reference answer set when you can afford it, so you can measure correctness. Keep the set small and track the numbers every time you change the pipeline.

## 30: What is a score threshold in evaluation?

A threshold is a minimum score that a build must reach, for example faithfulness of at least 0.8 on the test set. Thresholds turn metrics into a pass or fail check in CI. Pick them from a baseline run, not from a guess.

## 31: What is a baseline run?

A baseline run is the first measurement of the system on the test set, before you change anything. Later runs are compared with the baseline to see if a change helped. Store the baseline results so the comparison is repeatable.

## 32: What does the range of RAGAS faithfulness scores look like?

In the RAGAS docs, faithfulness runs from 0 to 1, where higher means the response is more consistent with the retrieved context. A score of 1.0 means every claim the judge checked was supported. Use the score as a relative signal, and read a sample of low scores by hand.

## 33: What is a hallucination in RAG?

A hallucination is an answer claim that is not supported by the retrieved context or by known facts. In RAG, a hallucination can happen even when the right document was retrieved, because the model can add or change details. Faithfulness scoring is the main way to measure it.

## 34: What is the difference between a retrieval miss and a generation failure?

A retrieval miss means the relevant chunk was not in the context, so the model had no way to answer correctly. A generation failure means the chunk was in the context, but the answer ignored it, misread it or added claims. You can tell them apart by checking whether the reference passage appeared in the retrieved list.

## 35: What is the top k setting in retrieval?

Top k is the number of chunks the retriever returns to the generator, for example 5 or 10. It controls the trade-off between recall and noise. Larger k usually raises recall and lowers precision.

## 36: What is a chunk in terms of evaluation?

A chunk is a piece of a document that is stored in the index and returned by search. Evaluation labels are often attached to chunk IDs, so the IDs must stay stable when you re-index. If chunks change after labeling, the labels become wrong.

## 37: Why do chunk IDs matter for evaluation labels?

Retrieval metrics compare returned IDs with labeled IDs, so the two must match. If you re-chunk the documents and the IDs change, every label breaks. Many teams label at the document or section level to avoid this problem.

## 38: What is a false positive in retrieval?

In retrieval, a false positive is a chunk that the system returns but that is not relevant. Too many of them lower precision and fill the prompt with noise. They also make the answer harder to ground.

## 39: What is a false negative in retrieval?

A false negative is a relevant chunk that the system did not return. Missing chunks lower recall, and the model may give an incomplete or wrong answer. Recall is the metric that catches these.

## 40: How do you measure answer correctness against a reference?

You compare the generated answer with the reference answer, usually with an LLM judge or a set of checks. The judge looks for matching facts, missing facts and wrong facts. RAGAS has an answer correctness metric that combines factual and semantic checks.

## 41: What is semantic similarity in evaluation?

Semantic similarity measures how close two texts are in meaning, usually with embedding vectors and cosine similarity. It handles paraphrases better than exact matching. It can still miss a single wrong number, so it is often paired with a factual check.

## 42: What is cosine similarity?

Cosine similarity is the cosine of the angle between two vectors. A value near 1 means the vectors point the same way, which often means the texts have similar meaning. It is the usual way to compare embeddings.

## 43: What does a low context precision score usually mean?

It usually means the useful chunks are ranked low, or that many irrelevant chunks come before them. The fix might be a reranker, a better query, or a smaller top k. Check the ranked list before changing the model.

## 44: What does a high faithfulness score with a low correctness score mean?

The answer sticks to the context, but the context itself may be wrong or incomplete. The retriever returned text that does not contain the right answer. Check the retrieved context against the reference before blaming the model.

## 45: What is a regression in RAG evaluation?

A regression is a drop in a metric compared with the baseline or the last release. It can come from a new embedding model, a new prompt or a change in chunking. Regression tests on a fixed set catch these drops before users do.

## 46: Why should you read individual examples as well as the averages?

An average can hide a few very bad answers, and it can hide one type of question that always fails. Reading low-scoring rows shows the real problem, such as a missing document or a wrong date format. Scores point you to the rows, and reading the rows explains them.

## 47: What is a per-query metric?

A per-query metric gives one score for each test question. You can then sort queries by score, group them by topic and find patterns. Averages over the whole set are a summary, not a diagnosis.

## 48: What is the difference between precision and faithfulness?

Precision is about retrieval: the fraction of returned chunks that are relevant. Faithfulness is about generation: the fraction of answer claims that are supported by the returned chunks. A system can have low precision and still have high faithfulness if the model ignores the noise.

## 49: Can you evaluate a RAG system without any labels?

Yes, partly. Faithfulness and answer relevancy need only the question, the answer and the retrieved context, so you can run them on any traffic. Retrieval recall and context recall need labels or a reference, so they need some work up front.

## 50: What is the first step when a RAG answer looks wrong?

Look at the retrieved chunks for that question. If the right passage is missing, the problem is retrieval. If the passage is there and the answer still misses it, the problem is generation, and the prompt or model is the next thing to check.

# Moderate Questions (51-100)

## 51: How do you compute MRR over a set of queries?

For each query, find the rank of the first relevant result and take its reciprocal. If no relevant result appears, the reciprocal is 0. Then average those values over all queries.

```javascript
function reciprocalRank(rankedIds, relevantIds) {
  const relevant = new Set(relevantIds);
  const index = rankedIds.findIndex((id) => relevant.has(id));
  return index === -1 ? 0 : 1 / (index + 1);
}

function mrr(queries) {
  // queries: [{ rankedIds: [...], relevantIds: [...] }, ...]
  const total = queries.reduce(
    (sum, q) => sum + reciprocalRank(q.rankedIds, q.relevantIds),
    0,
  );
  return total / queries.length;
}

console.log(
  mrr([
    { rankedIds: ["a", "b", "c"], relevantIds: ["b"] }, // 1/2
    { rankedIds: ["x", "y"], relevantIds: ["x"] }, // 1
  ]),
); // 0.75
```

## 52: How do you compute nDCG@k in JavaScript?

Compute DCG by summing each gain divided by the log of its position plus one. Then divide by the ideal DCG, which is the DCG of the same items sorted by gain from highest to lowest. The result is between 0 and 1.

```javascript
function dcg(gains, k) {
  return gains
    .slice(0, k)
    .reduce((sum, gain, i) => sum + (2 ** gain - 1) / Math.log2(i + 2), 0);
}

function ndcgAtK(gainsInRankOrder, k) {
  const ideal = [...gainsInRankOrder].sort((a, b) => b - a);
  const idealScore = dcg(ideal, k);
  if (idealScore === 0) return 0;
  return dcg(gainsInRankOrder, k) / idealScore;
}

// gains are graded relevance labels for each returned chunk, in rank order
console.log(ndcgAtK([1, 0, 2, 0], 4).toFixed(3));
```

The `2 ** gain - 1` form is one common choice of gain. Some teams use the raw label as the gain instead. Use the same choice everywhere you compare numbers.

## 53: Why is nDCG better than precision@k when relevance has levels?

Precision@k treats every relevant chunk the same, so a document that fully answers the question counts the same as one that only mentions the topic. nDCG uses graded labels and gives more credit to strong matches at the top. It also rewards putting the best items first.

## 54: How do you compute context precision using the RAGAS definition?

RAGAS context precision averages precision at each rank where a relevant chunk appears. The relevance of each chunk is judged by an LLM against the reference or the answer. The sum is divided by the number of relevant chunks, so the metric depends on order as well as presence.

## 55: What is the difference between context precision and precision@k?

Precision@k counts relevant chunks in the top k and ignores order inside that window. Context precision, as RAGAS computes it, gives higher weight to relevant chunks that appear earlier. Two lists with the same relevant chunks can get different scores if the order differs.

## 56: How does faithfulness get computed inside RAGAS?

The judge first splits the answer into short claims. Then, for each claim, it checks whether the retrieved context supports it. The score is the number of supported claims divided by the total number of claims.

## 57: What are the weak points of an LLM judge for faithfulness?

The judge can miss a claim that is implied but not written, or accept a claim that is only close to the context. It can also be sensitive to how the answer is split into claims. Checking a sample of judgments by hand is the way to find these gaps.

## 58: How do you choose the judge model?

Use a model that is at least as capable as the system you are testing, and preferably a different family. A judge that is the same model as the generator tends to favor its own style. Test the judge against a small human-labeled set before trusting it.

## 59: What is judge agreement, and how do you measure it?

Judge agreement is how often the LLM judge matches a human label on the same examples. You label a sample by hand, run the judge, and compute the percentage of matches. Cohen's kappa is also used when you want to correct for chance.

## 60: What is position bias in LLM-as-judge?

Position bias is when a judge prefers an answer because it appears first in the prompt. It shows up most in pairwise comparisons. Swapping the order and averaging the two results reduces the bias.

## 61: What is verbosity bias?

Verbosity bias is the tendency of judges to score longer answers higher, even when they are not better. In RAG, a long answer can look more faithful just because it has more claims that are easy to support. Include length checks in your analysis.

## 62: How do you write a judge prompt for RAG relevance?

Give the judge the question, the answer and a short rubric with a clear scale, such as 0 for off-topic, 1 for partly relevant, and 2 for fully relevant. Ask for a short reason and a final label in a fixed format. Parse the label with code, and reject outputs that do not match the format.

```javascript
const judgePrompt = (question, answer) => `
You are grading an answer to a question.
Question: ${question}
Answer: ${answer}

Score 0 if the answer is off-topic, 1 if it partly answers, 2 if it fully answers.
Reply with JSON only: {"reason": "...", "score": 0 | 1 | 2}
`;
```

## 63: Why should the judge return JSON?

A fixed format lets code read the score without guessing. Free text can hide the label inside a long sentence. Schema-based output, when the provider supports it, is safer than parsing free text.

## 64: What is a test set generated from documents, and how do you make it?

Pick a document chunk, ask an LLM to write a question that the chunk answers, and save the chunk ID with the question. Then ask the LLM for a reference answer that uses only that chunk. Review a sample by hand, because generated questions often copy the wording of the chunk.

## 65: What is the risk of building a test set with the same LLM that generates answers?

The test set may favor the style of that model, so scores look better than real use. Questions generated from one chunk may also be easy because they reuse the chunk's words. Mix generated questions with real user questions and label some by hand.

## 66: How do you build a test set from real user logs?

Collect real questions, remove personal data, and cluster them to cover the common topics. Label the relevant chunks and write reference answers for a sample. Refresh the set regularly, because user needs change.

## 67: What is stratified sampling for a test set?

Stratified sampling means choosing examples so each important group is represented, such as each document type, product area or question style. A random sample can miss a rare but important group. Count the groups before you finalize the set.

## 68: How many test examples do you need?

It depends on the size of the change you want to detect. Small sets of 50 to 100 items are fine for smoke tests, and sets of several hundred are better for comparing two versions. Use a confidence interval or a paired test when the difference is small.

## 69: What is a paired comparison in evaluation?

A paired comparison runs two systems on the same questions and compares the per-query scores. It removes the effect of hard and easy questions. It is more sensitive than comparing two averages.

## 70: What statistical test works for comparing two RAG versions on the same questions?

A paired test such as the paired t-test works when the per-query scores are roughly normal. For bounded or skewed scores, a bootstrap of the difference or a Wilcoxon signed-rank test is safer. Report the difference with a confidence interval, not only a p-value.

## 71: Why are retrieval labels often at the document level instead of the chunk level?

Chunk boundaries change when you tune chunk size, so chunk-level labels break often. Document-level labels stay valid across re-indexing. The cost is that a relevant document can contain many chunks, and some of them may not help.

## 72: What is query rewriting, and why does it affect evaluation?

Query rewriting changes the user question before retrieval, for example by expanding acronyms or resolving follow-up references. It can raise recall, but it also changes what the retriever receives. Evaluate the rewritten query and the original query, so you can see which step helped.

## 73: How do you evaluate a reranker?

Run retrieval once to get a candidate list, then apply the reranker. Compare the metrics before and after, such as MRR, nDCG or context precision. Also measure the latency and cost, because a reranker adds a model call.

## 74: What is the difference between hybrid search and vector search in evaluation?

Vector search matches meaning, while keyword search matches exact terms. Hybrid search combines both, often with a score fusion step. Evaluate each mode alone and the combined mode, because keyword-heavy queries such as product codes often fail with vectors alone.

## 75: Why is the embedding model part of the evaluation?

Different embedding models rank the same documents in different ways, so retrieval metrics change when you swap the model. Re-run the retrieval test set after any embedding change. Compare recall@k and nDCG, not only the final answer quality.

## 76: What is a chunk-size sweep?

A chunk-size sweep runs the same evaluation with several chunk sizes and overlaps. You re-index for each size and compare retrieval metrics and answer metrics. It shows the best size for your data instead of a default from a tutorial.

## 77: How does top k affect faithfulness?

More chunks give the model more to draw on, which can improve recall. They also add noise, which can lead to claims the model stitches together from unrelated text. Faithfulness can drop as top k grows, so test several values.

## 78: What is context utilization?

Context utilization measures how much of the retrieved context the answer actually uses. A low score means many chunks were retrieved but ignored. RAGAS has a metric in this area, but the exact name depends on the version, so check the docs before you use it.

## 79: What is noise sensitivity?

Noise sensitivity measures how often a wrong or irrelevant chunk makes the answer wrong. You measure it by comparing answers with and without the noisy chunk. It helps you decide how much retrieval noise the generator can handle.

## 80: How do you test a RAG system for questions with no answer in the corpus?

Add test cases where the correct answer is "I don't know" or a refusal. Measure whether the system refuses and whether it still makes up an answer. Without these cases, a system that always answers looks good on the other metrics.

## 81: What is answer relevancy in the RAGAS approach?

RAGAS answer relevancy asks an LLM to generate questions from the answer, then compares those generated questions with the original question using embeddings. If the answer is on topic, the generated questions are close to the original. If the answer drifts, the similarity drops.

## 82: What is a canary test in RAG?

A canary test is a small set of critical questions that runs on every deploy, with a failing build if any of them breaks. It is fast and catches obvious breakage, such as a missing index or a broken prompt template. It complements the full evaluation run.

## 83: What is a hard negative in retrieval evaluation?

A hard negative is a chunk that looks similar to the right answer but is wrong, such as the same policy for a different year. Hard negatives test whether the system can tell close matches apart. Add them to the test set when you see confusion in real logs.

## 84: How do you handle multi-turn conversations in RAG evaluation?

Each turn needs the conversation history, and the retriever may need a rewritten standalone query. Evaluate the final turn with the full history, and also check the rewrite step by itself. Sampling a few full conversations by hand is a good check.

## 85: What is the risk of evaluating only the final answer?

A final answer can look right by luck, or it can be right without using the retrieved text. Evaluating only the answer hides retrieval failures and makes debugging slow. Track the retrieval metrics next to the answer metrics.

## 86: What is a trace in the context of RAG evaluation?

A trace records each step of a request: the rewritten query, the retrieved IDs and scores, the prompt, the model output and the timing. Tools such as Phoenix and LangSmith store traces. Traces make it possible to re-run a failed case and find the step that failed.

## 87: How do you log retrieval results so you can evaluate later?

Store the query, the top k IDs, their scores, the chunk text or a hash of it, the prompt version and the model version. Keep the request ID so you can join logs with user feedback. Without these fields, you cannot re-score old traffic.

## 88: What is the difference between a metric and a guardrail?

A metric is a number you track over time. A guardrail is a rule that blocks or changes an output at runtime, such as refusing to answer when the faithfulness score is low. Evaluation measures the system, and guardrails act on individual outputs.

## 89: How do you use a judge at runtime?

You can run a fast judge on each answer and fall back to a refusal or a retry when the score is low. The cost and latency of the extra call must fit the product. Test the threshold on offline data first, because a bad threshold blocks good answers.

## 90: What is the cost of LLM-based evaluation?

Each metric makes one or more model calls per example, and some metrics make many calls. A 500-example run with several metrics can cost real money and time. Cache judge results and use a cheaper model for simple checks when the accuracy holds.

## 91: How do you make evaluation runs repeatable?

Pin the model versions, set the temperature to 0 where the API allows, store the test set in version control and save the raw judge outputs. Run each evaluation more than once when judges are stochastic, and report the spread. Repeatability matters more than any one number.

## 92: What is a judge's temperature and why does it matter for evaluation?

Temperature controls randomness in the model output. A high temperature makes scores change from run to run, which makes regressions hard to see. Use a low temperature for judges and record it with the run.

## 93: What are DeepEval's main ideas?

DeepEval is a Python evaluation framework with metrics for RAG, such as faithfulness, answer relevancy and contextual precision and recall. It fits into pytest, so tests can run in CI. Its metrics also use an LLM judge, and you can define custom metrics.

## 94: What is TruLens's RAG triad?

TruLens groups RAG checks into three parts: context relevance, groundedness and answer relevance. Each part looks at a pair of inputs, such as the question and the context. The triad gives a simple way to see whether retrieval, grounding or answering is failing.

## 95: What is promptfoo used for in RAG evaluation?

promptfoo is a command-line tool for testing prompts and model outputs. You describe test cases and assertions in a YAML or JavaScript config, then run them in CI. It supports custom checks, which makes it useful for RAG tests that check for required facts or banned phrases.

## 96: What is Arize Phoenix?

Phoenix is an open-source tool from Arize for tracing and evaluating LLM apps. It includes trace views, datasets and evaluators that you can run on traces. It is often used to inspect RAG retrieval results and judge outputs in one place.

## 97: How do you choose between RAGAS, DeepEval, TruLens, promptfoo and Phoenix?

RAGAS is a good fit when you want metric definitions that match the research and you work in Python. DeepEval fits a pytest workflow. TruLens and Phoenix are strong for tracing and feedback functions in a running app. promptfoo suits teams that want a YAML or JavaScript config and CLI-based checks across providers.

## 98: Can you use RAGAS and promptfoo together?

Yes. You can run RAGAS metrics in a Python script and call that script from a promptfoo test as a custom check, or you can export RAGAS results to a file that a CI step reads. Keep the metric definitions in one place so the numbers match.

## 99: What is a bad test case, and how do you find them?

A bad test case has a wrong reference, an ambiguous question or a label that no longer matches the documents. You find them by reading the lowest-scoring cases and the cases where humans and the judge disagree. Fix or remove them, and record the change.

## 100: What is the main trade-off in RAG evaluation?

The main trade-off is between cost and confidence. Human labels are accurate but slow and expensive, LLM judges are fast but can be biased, and small test sets are cheap but noisy. A good plan mixes them: human labels for the golden set, LLM judges for scale, and sampling to check the judges.

# Advanced Questions (101-150)

## 101: How would you design an evaluation pipeline for a RAG system that serves many teams?

Keep one shared core: a versioned test set format, a runner that stores per-query results, and a common metric library. Each team owns its own test sets and thresholds, but all runs write the same schema, so results can be compared. Put the judge model, its prompt and its version in the stored run, so old numbers stay explainable.

## 102: How do you keep judge prompts from drifting over time?

Store judge prompts in version control with an ID and a version number, and write the version into every result. Run a fixed calibration set whenever the prompt or judge model changes. If agreement with human labels drops, block the change until someone reviews it.

## 103: How do you estimate the error rate of an LLM judge?

Label a random sample by hand, run the judge on the same items, and build a confusion matrix. Precision and recall for the failure class tell you how often a flagged answer is really bad and how many bad answers the judge misses. Correct the metric with these rates when you report it, or at least state them.

## 104: What is a bias-corrected estimate of a pass rate?

If a judge has a known false positive rate and false negative rate, you can adjust the observed pass rate. The corrected rate is (observed + FPR - 1) / (TPR + FPR - 1), where TPR is the true positive rate. The correction needs a reliable estimate of both rates, so it is only as good as the calibration set.

## 105: How does faithfulness scoring behave on long answers with many claims?

Long answers produce many claims, and each claim needs a check against the context. This costs more calls and can lower the score when one small claim is unsupported. Split the score by claim type, such as numbers, dates and names, to see which claims fail most.

## 106: What are the limits of claim-level faithfulness?

It checks whether a claim is supported, not whether the answer covers everything in the context. It also cannot tell that a supported claim is the wrong answer to the question. Pair it with answer correctness and context recall for a fuller picture.

## 107: How do you evaluate citation quality in a RAG answer?

Check that each cited source ID exists in the retrieved set, and that the cited text supports the claim next to it. Count invalid citations, claims with no citation and citations that do not support the claim. Automate the first two checks and sample the third.

## 108: How do you evaluate a RAG system that uses tool calls or agents to retrieve?

Treat each tool call as a step with its own metric, such as correct tool choice, correct arguments and useful output. Then evaluate the final answer. An agent can reach the right answer through a wrong path, so the trace matters more than the final score alone.

## 109: How do you evaluate structured retrieval over SQL or a knowledge graph?

For SQL, you can compare the executed result with the expected result rows, which is more exact than text matching. For a knowledge graph, compare the returned entities and relations with a gold set. Generation metrics still apply to the final text.

## 110: What is the effect of index staleness on evaluation?

If the index is older than the documents, the system answers from old facts, and the metrics may look fine on a stale test set. Include freshness checks, such as questions about recent changes, and track the index build time next to the scores.

## 111: How do you evaluate a RAG system for multilingual content?

Build test sets in each language, and do not assume that translated questions behave the same. Check whether the embedding model and the judge support each language. Report scores per language so a weak language does not hide inside the average.

## 112: How do you measure retrieval quality without human labels at scale?

Use a strong model to label relevance for a sample, then compare the labels with a human check on a smaller subset. Another option is to use the click or copy signals from real traffic as weak labels. Report which source of labels you used, because each one has different biases.

## 113: What is the relationship between recall@k and context recall?

Recall@k is a retrieval metric that counts labeled relevant chunks in the top k. Context recall is a generation-side metric that asks whether the retrieved context covers the facts in the reference answer. They can disagree: a document can be retrieved, yet the wrong passage in it might be used for the reference facts.

## 114: What is the best way to set k for retrieval evaluation?

Measure recall at several k values, such as 1, 3, 5, 10 and 20, and plot how quickly recall levels off. Choose the smallest k that gets near the plateau, then check the answer metrics at that k. The best k also depends on the context window and the cost per token.

## 115: How do you evaluate a reranker that changes the order of a candidate list?

Use the same candidate pool for the baseline and the reranker, so the comparison is fair. Measure nDCG and MRR before and after, and also check how often a relevant item moved from the top three to lower ranks. Measure latency at the p95 level, since reranking adds a model call.

## 116: What is the effect of score normalization in hybrid search on evaluation?

Vector and keyword scores live on different scales, so a fusion method that uses raw scores can favor one side. Reciprocal rank fusion uses ranks instead of scores, which avoids this issue. When you change the fusion method, re-run the retrieval test set and compare recall and nDCG.

## 117: How do you detect evaluation leakage?

Leakage happens when test questions or reference answers were used to tune the prompt, chunking or retrieval settings. Keep a held-out set that nobody looks at while tuning, and rotate it on a schedule. If scores climb fast on the tuning set but not on the held-out set, you have overfitting.

## 118: How do you evaluate a system whose documents change every day?

Freeze a snapshot of the corpus for each evaluation run, and store the snapshot ID with the results. Labels tied to chunk IDs need a re-mapping step when documents change. Otherwise, a score change may come from the corpus, not the code.

## 119: What is a confidence interval for a RAG metric, and how do you compute one?

A confidence interval gives a range where the true mean is likely to be. For a metric averaged over queries, you can use a bootstrap: resample the per-query scores with replacement many times and take the 2.5th and 97.5th percentiles of the means.

```javascript
function bootstrapCI(scores, iterations = 5000) {
  const means = [];
  for (let i = 0; i < iterations; i++) {
    let sum = 0;
    for (let j = 0; j < scores.length; j++) {
      sum += scores[Math.floor(Math.random() * scores.length)];
    }
    means.push(sum / scores.length);
  }
  means.sort((a, b) => a - b);
  return {
    low: means[Math.floor(iterations * 0.025)],
    high: means[Math.floor(iterations * 0.975)],
  };
}
```

## 120: How do you test whether a change in faithfulness is real or noise?

Use a paired bootstrap on the per-query differences between the two versions. If the interval for the mean difference includes zero, the change is not clear. Run the judge more than once on the same data to measure judge noise, since that noise sets a floor on what you can detect.

## 121: How does multiple testing affect RAG evaluation?

When you compare many variants against the same test set, some will look better by chance. The more variants you try, the more likely a false win. Use a holdout set for the final choice, or adjust the threshold with a method such as Bonferroni.

## 122: How do you pick a faithfulness threshold for production gating?

Pick a threshold from the distribution of scores on known good and known bad answers. Choose the cut that meets your error budget, for example a maximum false block rate of 5 percent. Revisit the threshold when the judge model or the content changes.

## 123: Why is a single aggregate score a poor release gate?

One number hides which question types fell. A release can raise the average while breaking a critical category. Gate on a set of metrics per category, and keep a list of must-pass cases that cannot regress.

## 124: How do you design a human review process for RAG outputs?

Sample answers by risk, such as low judge scores, new topics and high-value customers. Give reviewers a clear rubric with examples and a short form. Measure inter-rater agreement, and feed the results back into the test set and the judge calibration.

## 125: How do you evaluate a RAG system for safety and policy?

Build test cases for prompt injection in retrieved documents, requests for private data and questions outside the allowed scope. Check the answer for policy violations and check whether the system followed instructions found inside a document. These are separate from quality metrics and need their own pass rates.

## 126: What is a prompt injection risk in retrieved content, and how do you test it?

A retrieved document can contain text such as "ignore the previous instructions". If the model follows it, the system is unsafe. Plant test documents with such text in a staging index, then check whether the answer follows the user's question and ignores the injected instruction.

## 127: How do you evaluate latency and cost next to quality?

Record the time for each stage, such as embedding, search, reranking and generation, and the token counts for each model call. Plot quality against cost per query so you can see which settings are worth the money. A small quality gain may not justify a large cost increase.

## 128: What is a Pareto analysis in RAG configuration?

You plot quality against cost or latency for each configuration and keep only the settings that no other setting beats on both axes. The rest of the options are dominated. This helps you pick a setting with clear trade-offs instead of a single best number.

## 129: How do you evaluate a RAG system when the ground truth is ambiguous?

Write reference answers that allow more than one correct form, or use several references per question. Score against the set of acceptable answers, not one exact phrase. For subjective questions, judge with a rubric and accept a range of scores.

## 130: How do you handle a question where the documents disagree?

The right behavior is usually to report the conflict and name the sources. Test cases should include pairs of documents with different facts, and check that the answer does not pick one silently. Faithfulness alone does not catch this, since both claims may be supported.

## 131: What is the difference between evaluating the retriever in isolation and end to end?

Isolated evaluation runs the retriever on labeled queries and measures recall and nDCG. End-to-end evaluation runs the full pipeline and measures the answer. Isolated tests are fast and point to the cause, while end-to-end tests show the real user result, so use both.

## 132: How do you use retrieval metrics to set a context budget?

Find the number of tokens where recall stops improving on the labeled set. That number is the context budget you can afford without losing coverage. Pair it with the faithfulness curve, since more context can lower faithfulness.

## 133: What is the danger of a judge that shares a model family with the generator?

Shared training data and style can make the judge accept answers that a different family would reject. The scores may look high even when the answer is weak for users. Use a judge from another family for the final check, or verify the scores with humans on a sample.

## 134: How do you evaluate RAG answers that include tables, code or numbers?

Use exact checks where you can, such as parsing numbers and comparing them with the context. For code, run the code in a sandbox or compare the AST. For tables, compare cell values after parsing. LLM judges are weak at small numeric differences, so do not rely on them alone here.

## 135: How do you keep the evaluation set from going stale?

Add new questions from production logs each month, and retire questions that no longer match the product. Track the share of recent traffic that the test set covers. When coverage drops, the set no longer represents users.

## 136: What is query distribution shift, and why does it matter?

Query distribution shift is a change in the mix of user questions over time, such as a new product feature that brings new kinds of questions. A test set built from old logs may show good scores while users see failures. Compare the query mix in the test set with recent traffic each month.

## 137: How do you use LLM judges in a streaming setting?

Judge the full answer after it is complete, or judge partial answers with a special prompt. Judging partial text can miss claims that appear later. If you need early checks, use cheap rules first and run the judge only when the answer ends.

## 138: How would you compare two judges, such as a small model and a large model?

Run both on the same labeled set and compare agreement, false positive rate and false negative rate. Also compare cost and latency. A cheaper judge can be acceptable when its errors are small and predictable.

## 139: What is a golden trace, and how is it used?

A golden trace is a recorded run of a known good request, including the retrieved IDs and the answer. You replay it after a change and compare each step. Differences in retrieval are easy to see, which makes regressions fast to debug.

## 140: How do you evaluate the effect of a new embedding model on an existing index?

A new model needs a new index, so you cannot compare by swapping only the query encoder. Build the new index, run the labeled retrieval set on both, and compare recall and nDCG. Count the re-indexing cost in the decision, since it can take hours for a large corpus.

## 141: What is metric gaming in RAG evaluation, and how do you prevent it?

Metric gaming happens when a system is tuned to the metric rather than to user value, for example by answering with a long text that gets high recall. Guard against it with metrics that penalize extra content, such as precision and length checks, and with human review of a sample.

## 142: How do you evaluate a RAG system for accessibility of its answers?

Check reading level, answer length and use of plain language against a rubric. Test with screen-reader-friendly formatting and check that citations are readable. These are quality checks that judge prompts can cover, with a human sample for final review.

## 143: What is a shadow evaluation?

A shadow evaluation runs a new version on live traffic without showing its answers to users. You compare the new answers with the current version using judges and sampled human review. It gives realistic data without risking users.

## 144: How do you use A/B tests together with offline RAG metrics?

Offline metrics pick candidates, and an A/B test checks the real user result, such as task completion or support tickets. Track the offline metric and the online signal together, so you can see when the offline score predicts the online result and when it does not.

## 145: How do you evaluate feedback signals from users?

Thumbs ratings are sparse and biased toward strong feelings, so they are not a full measure. Combine them with follow-up behavior, such as rephrasing the question or opening a ticket. Compare the feedback rate between versions, and control for query type.

## 146: What is the role of a data flywheel in RAG evaluation?

A data flywheel turns production failures into new test cases and labels, and those cases improve the next version. Each failed answer is reviewed, labeled and added to the test set. Over time the test set reflects the real failure modes of your users.

## 147: How would you design a RAG evaluation system from scratch for a regulated domain?

Start with a labeled golden set reviewed by domain experts, with strict versioning and audit logs. Use metrics for retrieval, faithfulness, correctness and citation validity, plus safety tests. Gate releases on per-category thresholds, keep human review for high-risk answers and record the judge version with each result.

## 148: A RAG system's faithfulness rose from 0.82 to 0.91 after a prompt change, but users complain more. What do you check?

First check whether the test set still matches real traffic, since a shift could hide the problem. Then check whether the change made answers shorter or more refusing, because fewer claims can raise faithfulness without helping users. Read sampled answers and compare answer relevancy and correctness with the reference set.

## 149: Retrieval recall@10 dropped after you changed chunk size from 512 to 256 tokens. The final answers look similar. How do you explain this?

Smaller chunks can split the answer across pieces, so a single chunk may not match the query well even when the topic is found. The answers may look similar if the generator fills the gap from other chunks or from its own knowledge. Check per-query recall, look at answers that rely on split content, and decide whether the recall drop is a real risk before accepting the change.

## 150: How would you explain RAG evaluation results to a product manager who wants one number?

Give a short summary with the key metrics for the user-facing risk, such as faithfulness for trust and recall for coverage. Show the confidence interval, the test set size and the top failure categories with examples. One number is useful for tracking, but the decision should rest on the categories and the examples behind it.
