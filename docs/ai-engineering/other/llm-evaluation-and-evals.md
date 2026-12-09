# LLM Evaluation and Evals Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers cover how teams measure LLM features with evals, from simple checks in a test suite to judge models, CI gates and production monitoring. Examples use JavaScript and Node.js (18 or later), and the tool names mentioned (promptfoo, Inspect AI) are current as of late 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an LLM evaluation?](#1-what-is-an-llm-evaluation)
- [2: Why do LLM features need evals when ordinary unit tests are not enough?](#2-why-do-llm-features-need-evals-when-ordinary-unit-tests-are-not-enough)
- [3: What is an eval dataset?](#3-what-is-an-eval-dataset)
- [4: What is a test case in an eval?](#4-what-is-a-test-case-in-an-eval)
- [5: What is a reference answer, and when do you need one?](#5-what-is-a-reference-answer-and-when-do-you-need-one)
- [6: Why is LLM output non-deterministic, and how does that affect evals?](#6-why-is-llm-output-non-deterministic-and-how-does-that-affect-evals)
- [7: What does the temperature setting do during evals?](#7-what-does-the-temperature-setting-do-during-evals)
- [8: What is a grader?](#8-what-is-a-grader)
- [9: What is exact match scoring, and when is it useful?](#9-what-is-exact-match-scoring-and-when-is-it-useful)
- [10: What is a contains check?](#10-what-is-a-contains-check)
- [11: How do you use a regular expression in an eval?](#11-how-do-you-use-a-regular-expression-in-an-eval)
- [12: How do you check that a model returned valid JSON?](#12-how-do-you-check-that-a-model-returned-valid-json)
- [13: How do you validate the shape of structured model output?](#13-how-do-you-validate-the-shape-of-structured-model-output)
- [14: What is an LLM-as-a-judge?](#14-what-is-an-llm-as-a-judge)
- [15: What is a rubric?](#15-what-is-a-rubric)
- [16: How is a pass rate calculated?](#16-how-is-a-pass-rate-calculated)
- [17: Why is accuracy alone not always a useful eval metric?](#17-why-is-accuracy-alone-not-always-a-useful-eval-metric)
- [18: What are precision and recall in an LLM eval?](#18-what-are-precision-and-recall-in-an-llm-eval)
- [19: What is a baseline in evals?](#19-what-is-a-baseline-in-evals)
- [20: What is a regression in LLM evals?](#20-what-is-a-regression-in-llm-evals)
- [21: Why should eval results record the prompt version and model name?](#21-why-should-eval-results-record-the-prompt-version-and-model-name)
- [22: What is a held-out test set?](#22-what-is-a-held-out-test-set)
- [23: What is overfitting to an eval set?](#23-what-is-overfitting-to-an-eval-set)
- [24: How is an eval different from a benchmark?](#24-how-is-an-eval-different-from-a-benchmark)
- [25: What is human evaluation?](#25-what-is-human-evaluation)
- [26: What is a pairwise comparison eval?](#26-what-is-a-pairwise-comparison-eval)
- [27: What is an end-to-end eval?](#27-what-is-an-end-to-end-eval)
- [28: What is a component eval?](#28-what-is-a-component-eval)
- [29: What is tool call evaluation?](#29-what-is-tool-call-evaluation)
- [30: What is a smoke test in an eval suite?](#30-what-is-a-smoke-test-in-an-eval-suite)
- [31: What is a production log sample used for in evals?](#31-what-is-a-production-log-sample-used-for-in-evals)
- [32: What is promptfoo?](#32-what-is-promptfoo)
- [33: What is an assertion in a promptfoo config?](#33-what-is-an-assertion-in-a-promptfoo-config)
- [34: What is a score threshold in an eval gate?](#34-what-is-a-score-threshold-in-an-eval-gate)
- [35: What is a false positive in an eval?](#35-what-is-a-false-positive-in-an-eval)
- [36: What is a false negative in an eval?](#36-what-is-a-false-negative-in-an-eval)
- [37: What is a faithfulness check in RAG evals?](#37-what-is-a-faithfulness-check-in-rag-evals)
- [38: What is the difference between a rule-based grader and a model-based grader?](#38-what-is-the-difference-between-a-rule-based-grader-and-a-model-based-grader)
- [39: What is a safety or refusal eval?](#39-what-is-a-safety-or-refusal-eval)
- [40: Why does a 5 point change on a 20 case eval mean little?](#40-why-does-a-5-point-change-on-a-20-case-eval-mean-little)
- [41: What is a JSON Lines file, and why do evals use it?](#41-what-is-a-json-lines-file-and-why-do-evals-use-it)
- [42: What is a prompt template variable in an eval?](#42-what-is-a-prompt-template-variable-in-an-eval)
- [43: What is a flaky eval?](#43-what-is-a-flaky-eval)
- [44: What is an eval run?](#44-what-is-an-eval-run)
- [45: Why store eval results over time?](#45-why-store-eval-results-over-time)
- [46: What is the first step when you start evals for a new LLM feature?](#46-what-is-the-first-step-when-you-start-evals-for-a-new-llm-feature)
- [47: What is a golden dataset?](#47-what-is-a-golden-dataset)
- [48: What is a rubric score scale?](#48-what-is-a-rubric-score-scale)
- [49: What does it mean to run a judge at temperature 0?](#49-what-does-it-mean-to-run-a-judge-at-temperature-0)
- [50: What is a minimal eval setup you can run today?](#50-what-is-a-minimal-eval-setup-you-can-run-today)

### Moderate Questions (51-100)

- [51: How do you write a model-based grader that returns a verdict in Node.js?](#51-how-do-you-write-a-model-based-grader-that-returns-a-verdict-in-nodejs)
- [52: How do you write a rubric for a judge prompt?](#52-how-do-you-write-a-rubric-for-a-judge-prompt)
- [53: What is position bias in pairwise judging, and how do you reduce it?](#53-what-is-position-bias-in-pairwise-judging-and-how-do-you-reduce-it)
- [54: How do you calibrate an LLM judge against human labels?](#54-how-do-you-calibrate-an-llm-judge-against-human-labels)
- [55: What is Cohen's kappa, and why use it for judge agreement?](#55-what-is-cohens-kappa-and-why-use-it-for-judge-agreement)
- [56: What is self-preference bias in LLM judges?](#56-what-is-self-preference-bias-in-llm-judges)
- [57: What is verbosity bias, and how do you handle it?](#57-what-is-verbosity-bias-and-how-do-you-handle-it)
- [58: How should a judge report its score?](#58-how-should-a-judge-report-its-score)
- [59: How do you run eval cases concurrently in Node.js with a limit?](#59-how-do-you-run-eval-cases-concurrently-in-nodejs-with-a-limit)
- [60: How do you cache model responses during evals?](#60-how-do-you-cache-model-responses-during-evals)
- [61: How do you measure variance in an eval?](#61-how-do-you-measure-variance-in-an-eval)
- [62: How do you compute a confidence interval for a pass rate?](#62-how-do-you-compute-a-confidence-interval-for-a-pass-rate)
- [63: How do you fail a CI build when the eval score drops?](#63-how-do-you-fail-a-ci-build-when-the-eval-score-drops)
- [64: How do you describe prompts, providers and tests in a promptfoo config?](#64-how-do-you-describe-prompts-providers-and-tests-in-a-promptfoo-config)
- [65: Which promptfoo assertion types are useful for LLM features?](#65-which-promptfoo-assertion-types-are-useful-for-llm-features)
- [66: How do you test tool calling accuracy?](#66-how-do-you-test-tool-calling-accuracy)
- [67: How do you evaluate retrieval separately from generation in RAG?](#67-how-do-you-evaluate-retrieval-separately-from-generation-in-rag)
- [68: What are recall at k and mean reciprocal rank?](#68-what-are-recall-at-k-and-mean-reciprocal-rank)
- [69: How do you build an eval set from production logs?](#69-how-do-you-build-an-eval-set-from-production-logs)
- [70: How do you remove personal data from eval datasets?](#70-how-do-you-remove-personal-data-from-eval-datasets)
- [71: How do you evaluate refusals?](#71-how-do-you-evaluate-refusals)
- [72: How do you test structured output in an eval?](#72-how-do-you-test-structured-output-in-an-eval)
- [73: How do you evaluate a multi-turn conversation?](#73-how-do-you-evaluate-a-multi-turn-conversation)
- [74: What is snapshot testing for LLM outputs, and when is it useful?](#74-what-is-snapshot-testing-for-llm-outputs-and-when-is-it-useful)
- [75: How do you choose a judge model?](#75-how-do-you-choose-a-judge-model)
- [76: What is dataset drift, and how do you handle it?](#76-what-is-dataset-drift-and-how-do-you-handle-it)
- [77: How do you detect regressions after a model upgrade?](#77-how-do-you-detect-regressions-after-a-model-upgrade)
- [78: How do you use a seed in evals?](#78-how-do-you-use-a-seed-in-evals)
- [79: How do you measure latency in evals?](#79-how-do-you-measure-latency-in-evals)
- [80: How do you track cost per eval run?](#80-how-do-you-track-cost-per-eval-run)
- [81: How do you evaluate a summary?](#81-how-do-you-evaluate-a-summary)
- [82: How do you evaluate a classification feature?](#82-how-do-you-evaluate-a-classification-feature)
- [83: How do you grade an extraction task?](#83-how-do-you-grade-an-extraction-task)
- [84: How do you handle answers that can be written in several correct ways?](#84-how-do-you-handle-answers-that-can-be-written-in-several-correct-ways)
- [85: How do you evaluate generated code?](#85-how-do-you-evaluate-generated-code)
- [86: What is pass at k?](#86-what-is-pass-at-k)
- [87: Why should eval cases run in isolation?](#87-why-should-eval-cases-run-in-isolation)
- [88: How do you version an eval dataset?](#88-how-do-you-version-an-eval-dataset)
- [89: How do you test a system prompt change safely?](#89-how-do-you-test-a-system-prompt-change-safely)
- [90: How do you compare two prompt variants with statistical care?](#90-how-do-you-compare-two-prompt-variants-with-statistical-care)
- [91: How do you evaluate a chatbot's tone?](#91-how-do-you-evaluate-a-chatbots-tone)
- [92: How do you turn a production failure into a regression case?](#92-how-do-you-turn-a-production-failure-into-a-regression-case)
- [93: How do you triage failing eval cases?](#93-how-do-you-triage-failing-eval-cases)
- [94: What is error analysis for LLM features?](#94-what-is-error-analysis-for-llm-features)
- [95: How do you evaluate prompt injection resistance?](#95-how-do-you-evaluate-prompt-injection-resistance)
- [96: How do you evaluate human-in-the-loop labeling?](#96-how-do-you-evaluate-human-in-the-loop-labeling)
- [97: How do you keep CI eval runs fast and affordable?](#97-how-do-you-keep-ci-eval-runs-fast-and-affordable)
- [98: How do you evaluate a guardrail, such as a content filter?](#98-how-do-you-evaluate-a-guardrail-such-as-a-content-filter)
- [99: How do you use feedback signals as eval data?](#99-how-do-you-use-feedback-signals-as-eval-data)
- [100: What is the main risk of relying only on LLM judges?](#100-what-is-the-main-risk-of-relying-only-on-llm-judges)

### Advanced Questions (101-150)

- [101: How do you design an eval pipeline for a production LLM system?](#101-how-do-you-design-an-eval-pipeline-for-a-production-llm-system)
- [102: How do you separate eval code from the product code?](#102-how-do-you-separate-eval-code-from-the-product-code)
- [103: How do you make an eval runner resumable?](#103-how-do-you-make-an-eval-runner-resumable)
- [104: How do you handle provider errors and retries inside an eval?](#104-how-do-you-handle-provider-errors-and-retries-inside-an-eval)
- [105: How do you keep judge scores comparable across model upgrades?](#105-how-do-you-keep-judge-scores-comparable-across-model-upgrades)
- [106: What is the cost of an LLM judge in a suite, and how do you control it?](#106-what-is-the-cost-of-an-llm-judge-in-a-suite-and-how-do-you-control-it)
- [107: How do you build a cascade of graders?](#107-how-do-you-build-a-cascade-of-graders)
- [108: How do you evaluate agents that take many steps?](#108-how-do-you-evaluate-agents-that-take-many-steps)
- [109: How do you make an agent eval deterministic when the environment is live?](#109-how-do-you-make-an-agent-eval-deterministic-when-the-environment-is-live)
- [110: What is a simulator-based eval?](#110-what-is-a-simulator-based-eval)
- [111: How do you evaluate a retrieval pipeline with reranking?](#111-how-do-you-evaluate-a-retrieval-pipeline-with-reranking)
- [112: What is nDCG, and why use it for ranked retrieval?](#112-what-is-ndcg-and-why-use-it-for-ranked-retrieval)
- [113: How do you test for faithfulness without trusting the same judge that wrote the answer?](#113-how-do-you-test-for-faithfulness-without-trusting-the-same-judge-that-wrote-the-answer)
- [114: How do you evaluate groundedness versus correctness?](#114-how-do-you-evaluate-groundedness-versus-correctness)
- [115: How do you detect data leakage between prompts, examples and eval cases?](#115-how-do-you-detect-data-leakage-between-prompts-examples-and-eval-cases)
- [116: How do you run an eval on a fine-tuned model fairly?](#116-how-do-you-run-an-eval-on-a-fine-tuned-model-fairly)
- [117: How do you evaluate prompt caching or context changes for quality impact?](#117-how-do-you-evaluate-prompt-caching-or-context-changes-for-quality-impact)
- [118: What is an online eval, and how does it differ from an offline eval?](#118-what-is-an-online-eval-and-how-does-it-differ-from-an-offline-eval)
- [119: How do you sample production traffic for online scoring?](#119-how-do-you-sample-production-traffic-for-online-scoring)
- [120: How do you avoid Goodhart's law in LLM evals?](#120-how-do-you-avoid-goodharts-law-in-llm-evals)
- [121: How do you evaluate a system that uses a knowledge cutoff or time-sensitive facts?](#121-how-do-you-evaluate-a-system-that-uses-a-knowledge-cutoff-or-time-sensitive-facts)
- [122: How do you test prompt robustness?](#122-how-do-you-test-prompt-robustness)
- [123: What is adversarial evaluation (red teaming) for LLM features?](#123-what-is-adversarial-evaluation-red-teaming-for-llm-features)
- [124: How do you evaluate a system for bias across user groups?](#124-how-do-you-evaluate-a-system-for-bias-across-user-groups)
- [125: How do you manage eval datasets that contain sensitive data?](#125-how-do-you-manage-eval-datasets-that-contain-sensitive-data)
- [126: How do you evaluate output length and cost trade-offs together?](#126-how-do-you-evaluate-output-length-and-cost-trade-offs-together)
- [127: How do you evaluate a streaming response?](#127-how-do-you-evaluate-a-streaming-response)
- [128: How do you detect contamination of a public benchmark in your eval?](#128-how-do-you-detect-contamination-of-a-public-benchmark-in-your-eval)
- [129: How do you design an eval for a multi-agent system?](#129-how-do-you-design-an-eval-for-a-multi-agent-system)
- [130: How do you handle nondeterminism when a judge and a feature both sample?](#130-how-do-you-handle-nondeterminism-when-a-judge-and-a-feature-both-sample)
- [131: What statistical test would you use to compare two models on the same eval?](#131-what-statistical-test-would-you-use-to-compare-two-models-on-the-same-eval)
- [132: How do you decide the required sample size for an eval?](#132-how-do-you-decide-the-required-sample-size-for-an-eval)
- [133: How do you evaluate a long-context feature?](#133-how-do-you-evaluate-a-long-context-feature)
- [134: How do you integrate evals with observability tracing?](#134-how-do-you-integrate-evals-with-observability-tracing)
- [135: How do you handle eval flakiness caused by the grader and not the model?](#135-how-do-you-handle-eval-flakiness-caused-by-the-grader-and-not-the-model)
- [136: How do you evaluate a system prompt that must work across many model versions?](#136-how-do-you-evaluate-a-system-prompt-that-must-work-across-many-model-versions)
- [137: What is a rubric drift problem?](#137-what-is-a-rubric-drift-problem)
- [138: How do you evaluate outputs against a schema that changes often?](#138-how-do-you-evaluate-outputs-against-a-schema-that-changes-often)
- [139: How do you bound the blast radius of an eval that calls real tools?](#139-how-do-you-bound-the-blast-radius-of-an-eval-that-calls-real-tools)
- [140: How do you plan an eval budget for a team?](#140-how-do-you-plan-an-eval-budget-for-a-team)
- [141: How do you choose between a full eval suite and a targeted eval for a change?](#141-how-do-you-choose-between-a-full-eval-suite-and-a-targeted-eval-for-a-change)
- [142: How do you set up an eval that compares a human-written and a model-written answer?](#142-how-do-you-set-up-an-eval-that-compares-a-human-written-and-a-model-written-answer)
- [143: How would you evaluate a code review assistant?](#143-how-would-you-evaluate-a-code-review-assistant)
- [144: How do you evaluate a summarization feature used in customer support?](#144-how-do-you-evaluate-a-summarization-feature-used-in-customer-support)
- [145: How do you measure an eval's own quality?](#145-how-do-you-measure-an-evals-own-quality)
- [146: What belongs in an eval report for a release decision?](#146-what-belongs-in-an-eval-report-for-a-release-decision)
- [147: How do you handle an eval that the team has started to game?](#147-how-do-you-handle-an-eval-that-the-team-has-started-to-game)
- [148: How do you evaluate an LLM feature's behavior after a provider silently updates the model?](#148-how-do-you-evaluate-an-llm-features-behavior-after-a-provider-silently-updates-the-model)
- [149: What would you put in a rollout plan that depends on evals?](#149-what-would-you-put-in-a-rollout-plan-that-depends-on-evals)
- [150: What are the main trade-offs in building an LLM eval program?](#150-what-are-the-main-trade-offs-in-building-an-llm-eval-program)

---

# Easy Questions (1-50)

## 1: What is an LLM evaluation?

An LLM evaluation, or eval, is a repeatable way to measure how well a model or an LLM-based feature does a specific job. You give the system a set of inputs, collect the outputs, and score each output against a rule or a reference. The score tells you whether a change to the prompt, the model or the retrieval step made the feature better or worse.

## 2: Why do LLM features need evals when ordinary unit tests are not enough?

A unit test checks a function that returns the same result for the same input. An LLM call returns different wording on each run and can change behavior after a provider update, so a single exact-match assertion is fragile. Evals accept a range of acceptable outputs, use graders that judge quality, and report a pass rate across many cases instead of a single pass or fail.

## 3: What is an eval dataset?

An eval dataset is a collection of test cases that represent the work your feature has to do. Each case usually has an input, such as a user question or a document, and optionally an expected answer or the facts a good answer should contain. A good dataset covers common requests, edge cases and past failures.

## 4: What is a test case in an eval?

A test case is one row in the eval dataset. It holds the input, any variables for the prompt template, the expected result or criteria, and sometimes metadata such as a category or a source ticket ID. Each case is run through the system, and its output is graded.

## 5: What is a reference answer, and when do you need one?

A reference answer, sometimes called a golden answer, is the output a correct response should match or closely resemble. Reference answers make grading easier for tasks like classification, extraction and factual question answering. For open-ended writing, you often grade against a rubric instead, because many different answers can be correct.

## 6: Why is LLM output non-deterministic, and how does that affect evals?

Models sample tokens from a probability distribution, so the same prompt can give different wording on different calls. Provider changes, batching and hardware can also shift results slightly. Because of this, you run each case more than once when the result matters, use graders that accept valid variations, and look at pass rates over many cases rather than one run.

## 7: What does the temperature setting do during evals?

Temperature controls how random the sampling is. A lower value, such as 0 or 0.2, makes outputs more consistent, which makes regressions easier to spot. It does not make the output fully deterministic, so you still need to treat a single run as a sample.

## 8: What is a grader?

A grader, also called a scorer, is the piece of code or model that decides whether an output passes and sometimes how good it is. Graders can be rule-based, such as a regular expression check, or model-based, such as an LLM judge that follows a rubric. The grader returns a pass or fail result, a score between 0 and 1, or both.

## 9: What is exact match scoring, and when is it useful?

Exact match compares the model output to an expected string after simple normalization, such as trimming spaces and lowercasing. It works well for classification labels, IDs, yes or no answers and short extracted values. It fails for free text because a correct answer can use different words.

## 10: What is a contains check?

A contains check verifies that the output includes a required phrase, number or term. It is a cheap, deterministic check that suits facts a correct answer must mention, such as a product name or a numeric total. It does not prove the answer is correct, so it works best alongside other graders.

```javascript
function containsAll(output, requiredTerms) {
  const text = output.toLowerCase();
  return requiredTerms.every((term) => text.includes(term.toLowerCase()));
}

console.log(
  containsAll("The refund takes 5 business days.", [
    "refund",
    "5 business days",
  ]),
); // true
```

## 11: How do you use a regular expression in an eval?

A regular expression grader checks the output format, for example a date, an order number or an email address. It is useful when the output must follow a pattern but the exact value can change. Keep the pattern specific, because a loose pattern can pass wrong answers.

```javascript
const orderIdPattern = /\bORD-\d{6}\b/;

function hasOrderId(output) {
  return orderIdPattern.test(output);
}

console.log(hasOrderId("Your order is ORD-204817.")); // true
```

## 12: How do you check that a model returned valid JSON?

Call JSON.parse inside a try block, and treat a thrown error as a failure. Valid JSON is only the first check, so follow it with a schema check that confirms the required fields exist and have the right types. A model can return valid JSON that still has the wrong shape.

```javascript
function isValidJson(output) {
  try {
    JSON.parse(output);
    return true;
  } catch {
    return false;
  }
}
```

## 13: How do you validate the shape of structured model output?

Define a schema with a validation library such as zod, then run safeParse on the parsed output. The grader passes only when the parse succeeds. This catches missing fields, wrong types and extra values that break the downstream code.

```javascript
import { z } from "zod";

const invoiceSchema = z.object({
  vendor: z.string(),
  total: z.number(),
  currency: z.enum(["USD", "EUR", "GBP"]),
});

function gradeInvoice(rawOutput) {
  let data;
  try {
    data = JSON.parse(rawOutput);
  } catch {
    return false;
  }
  return invoiceSchema.safeParse(data).success;
}
```

## 14: What is an LLM-as-a-judge?

LLM-as-a-judge means using a language model to grade another model's output. You give the judge the input, the output and a rubric, and ask it for a verdict or a score. It handles qualities like tone, helpfulness and faithfulness that rules cannot check, but it needs its own calibration because it can be wrong.

## 15: What is a rubric?

A rubric is a written description of what a good output looks like, usually with a few criteria and what passing each one means. Rubrics make model-based and human grading consistent. A vague rubric like "is it good?" produces noisy scores, while a specific rubric lists the facts, format and tone the answer must have.

## 16: How is a pass rate calculated?

Pass rate is the number of cases that pass divided by the total number of cases, often shown as a percentage. For a suite with 200 cases, 170 passes gives an 85 percent pass rate. Track it per category too, because an overall rate can hide a failing area.

```javascript
function passRate(results) {
  const passed = results.filter((r) => r.pass).length;
  return passed / results.length;
}

console.log(passRate([{ pass: true }, { pass: false }, { pass: true }])); // 0.666...
```

## 17: Why is accuracy alone not always a useful eval metric?

Accuracy treats every mistake the same, but some mistakes cost far more than others. A support bot that gives a wrong refund policy is worse than one that asks a clarifying question. Break results down by category, severity and error type so you can see which failures matter.

## 18: What are precision and recall in an LLM eval?

Precision is the share of items the model flagged or returned that were correct. Recall is the share of all correct items that the model found. They matter for tasks like extracting entities, flagging unsafe content or retrieving documents, where missing an item and adding a wrong item have different costs.

## 19: What is a baseline in evals?

A baseline is the score of a reference system, such as the current production prompt, a simpler model or a rule-based method. Without a baseline, a score of 78 percent has no meaning. Compare every new candidate against the baseline on the same dataset.

## 20: What is a regression in LLM evals?

A regression is a case or metric that scored higher before a change and scores lower after it. Regressions often come from prompt edits, model upgrades or retrieval changes that fix one case and break another. Evals exist to catch them before users do.

## 21: Why should eval results record the prompt version and model name?

Results only mean something if you know what produced them. Store the model name, the model version, the prompt text or its hash, the dataset version and the grader version alongside each run. Without these fields, you cannot reproduce a result or explain why the score moved.

## 22: What is a held-out test set?

A held-out test set is a group of cases you do not use while you tune prompts or pick examples. You measure your final choice on this set once. If you test many versions against the same cases and keep the best, the score becomes optimistic.

## 23: What is overfitting to an eval set?

Overfitting to an eval set happens when prompts are tuned until they pass the known cases but do not work on new real inputs. The score climbs while the product does not improve. Fix it by adding fresh cases from production and keeping a held-out set you rarely look at.

## 24: How is an eval different from a benchmark?

A benchmark is a public, standard test, such as a well-known reasoning or coding suite, used to compare models in general. An eval is a test you write for your own product, with your data, your rubric and your definition of a good answer. Benchmarks help you pick a model, and evals tell you whether your feature works.

## 25: What is human evaluation?

Human evaluation means people read outputs and score them against a rubric. It is slow and costly, so teams use it to set the ground truth for a smaller sample, to check automated graders, and to review high-risk outputs. Human labels are the reference that judge models are calibrated against.

## 26: What is a pairwise comparison eval?

In a pairwise eval, the grader sees two outputs for the same input, often from the current prompt and a candidate prompt, and picks the better one. It is easier and more reliable for people and judges than giving an absolute score. The result is a win rate, such as candidate wins 62 percent of comparisons.

## 27: What is an end-to-end eval?

An end-to-end eval runs the whole feature the way a user would, including retrieval, tool calls, prompt assembly and post-processing, then grades the final answer. It shows the real user outcome but makes failures harder to trace back to one step. Teams usually keep both end-to-end and component evals.

## 28: What is a component eval?

A component eval tests one part of the pipeline in isolation, such as the retriever, the classifier that routes a request or the tool-call generator. Each one has its own dataset and metric. When the end-to-end score drops, component evals show which step is responsible.

## 29: What is tool call evaluation?

Tool call evaluation checks that the model chose the right function and passed valid arguments. You compare the called tool name and its arguments with the expected ones, and you may check that no forbidden tool was called. It is a deterministic check for a large part of agent behavior.

## 30: What is a smoke test in an eval suite?

A smoke test is a small group of critical cases that runs quickly on every change. It catches obvious breakage, such as a broken JSON format or a refusal on a normal request. The full suite runs less often, such as nightly or before a release.

## 31: What is a production log sample used for in evals?

Real user inputs show what people actually ask, which is often different from what the team imagined. Sampling logs, removing personal data and labeling the outputs gives you cases that match real traffic. Over time, this sample becomes the most useful part of the dataset.

## 32: What is promptfoo?

Promptfoo is an open source CLI and library for running prompts against one or more models and checking the outputs with assertions. You describe prompts, providers and test cases in a config file, usually promptfooconfig.yaml, then run promptfoo eval to get a results table. It is a popular choice for teams that want a CLI-first workflow in CI.

## 33: What is an assertion in a promptfoo config?

An assertion is a check attached to a test case, such as contains, is-json, regex or a custom javascript check. Each assertion produces a pass or fail for that output. A test case passes when all its assertions pass.

## 34: What is a score threshold in an eval gate?

A score threshold is the minimum pass rate a run must reach before a change is accepted. For example, the gate might require at least 90 percent on the smoke suite. CI uses the threshold to block merges that drop quality below the agreed level.

## 35: What is a false positive in an eval?

A false positive is a case the grader marks as passing when the output is actually wrong. A contains check that accepts a number appearing in an unrelated sentence is one example. False positives make a feature look better than it is, so you check the grader itself on a sample of its passes.

## 36: What is a false negative in an eval?

A false negative is a case the grader marks as failing when the output is actually correct. A strict exact match that rejects a correct answer with a different word order is a common cause. False negatives make teams chase problems that do not exist and slow down changes.

## 37: What is a faithfulness check in RAG evals?

A faithfulness check asks whether every claim in the answer is supported by the retrieved context. A judge or a claim-matching step splits the answer into claims and checks each one against the sources. It catches answers that sound plausible but add facts the documents do not contain.

## 38: What is the difference between a rule-based grader and a model-based grader?

A rule-based grader uses code, such as a regex, a schema or a number comparison. It is fast, cheap and deterministic, but it only checks what you can express in code. A model-based grader uses an LLM to judge meaning, tone or quality. It covers more cases but costs more and needs its own checks for accuracy.

## 39: What is a safety or refusal eval?

A safety eval checks that the model refuses or redirects requests it should not fulfill, and that it does not refuse normal requests. A refusal eval usually has two sets of cases: harmful requests that must be refused and benign requests that must be answered. Measuring only one side pushes the team toward an over-cautious or an unsafe system.

## 40: Why does a 5 point change on a 20 case eval mean little?

With 20 cases, one case is 5 percent of the score, so random variation from the model or the grader can easily cause a change that large. Small datasets also miss rare failure types. Increase the number of cases, run each one several times and compare results with a confidence interval before you trust a small gap.

## 41: What is a JSON Lines file, and why do evals use it?

JSON Lines, or JSONL, stores one JSON object per line. It suits eval datasets because you can append cases, stream them one at a time and diff them in git. Each line is an independent test case.

```javascript
import { createReadStream } from "node:fs";
import { createInterface } from "node:readline";

const rl = createInterface({ input: createReadStream("cases.jsonl") });

for await (const line of rl) {
  const testCase = JSON.parse(line);
  console.log(testCase.id, testCase.input);
}
```

## 42: What is a prompt template variable in an eval?

A prompt template variable is a placeholder in the prompt, such as {{question}}, that gets filled from each test case. It lets one prompt run against many inputs. Keep the variable names in the dataset and the template in sync, or cases will silently send blank text to the model.

## 43: What is a flaky eval?

A flaky eval is a test that passes and fails across runs without a change in the system. Common causes are a loose grader, a high temperature, a judge that is inconsistent, or a provider that changed silently. Find flaky cases by running the suite several times and fix or remove them.

## 44: What is an eval run?

An eval run is one execution of the suite against a specific prompt, model, dataset and grader version. It records every case's input, output, grader result and metadata, plus totals and cost. Runs are the unit you compare when you ask whether a change helped.

## 45: Why store eval results over time?

A single run tells you the current score, but a history shows trends, slow drifts and the exact change that caused a drop. Store each run with its metadata in a database or a file. Teams often plot pass rate by week or by release to spot slow decline.

## 46: What is the first step when you start evals for a new LLM feature?

Start by writing down what a good output looks like for the feature and the common ways it fails. Then collect 30 to 50 real or realistic inputs, add the expected behavior for each, and build a simple grader. A small, honest first version is more useful than a large suite nobody runs.

## 47: What is a golden dataset?

A golden dataset is a curated set of cases with trusted expected results that the team agrees on. Teams protect it with review, so changes are deliberate. The golden dataset is the reference point for regressions, and it should be updated only with clear reasons.

## 48: What is a rubric score scale?

A rubric score scale is the range of values a judge uses, such as pass or fail, or a 1 to 5 scale with a label for each value. Simple scales are easier to calibrate and to explain. Large scales like 1 to 10 often give scores that cluster in the middle and vary between judges.

## 49: What does it mean to run a judge at temperature 0?

It means the judge samples with the lowest randomness, so repeated runs on the same input are more likely to agree. It does not guarantee the same answer every time, and the judge's own behavior can change with model updates. Use it for judges because consistent grades are easier to compare.

## 50: What is a minimal eval setup you can run today?

A minimal setup has a JSONL dataset of 30 to 50 cases, a function that calls the feature, a few rule-based graders, and a script that prints the pass rate. Run it on every prompt change and record the result. Add an LLM judge or more cases once this basic loop is in use.

```javascript
import { readFileSync } from "node:fs";

const cases = readFileSync("cases.jsonl", "utf8")
  .split("\n")
  .filter(Boolean)
  .map((line) => JSON.parse(line));

async function runEval(callFeature) {
  let passed = 0;
  for (const testCase of cases) {
    const output = await callFeature(testCase.input);
    if (output.toLowerCase().includes(testCase.mustMention.toLowerCase())) {
      passed += 1;
    }
  }
  console.log(`Pass rate: ${((passed / cases.length) * 100).toFixed(1)}%`);
}
```

# Moderate Questions (51-100)

## 51: How do you write a model-based grader that returns a verdict in Node.js?

Send the input, the output and the rubric to a judge model, and ask for a JSON answer with a verdict field and a short reason. Parse the JSON and validate it before you trust it. Keep the call in one function so you can swap the judge model later.

```javascript
// callJudge(prompt) is your own wrapper around a model API that returns text.
async function gradeWithJudge(callJudge, { question, answer, rubric }) {
  const prompt = [
    "You are grading an answer against a rubric.",
    `Rubric: ${rubric}`,
    `Question: ${question}`,
    `Answer: ${answer}`,
    'Reply only with JSON: {"verdict": "pass" or "fail", "reason": "one sentence"}',
  ].join("\n");

  const raw = await callJudge(prompt);
  const parsed = JSON.parse(raw);
  if (parsed.verdict !== "pass" && parsed.verdict !== "fail") {
    throw new Error(`Unexpected verdict: ${parsed.verdict}`);
  }
  return parsed;
}
```

## 52: How do you write a rubric for a judge prompt?

Write each criterion as a yes or no question tied to observable facts, for example "Does the answer state the refund window in days?" Put the criteria in a numbered list and say what a pass requires. Include one or two examples of a pass and a fail, because they shape the judge's behavior more than long prose.

## 53: What is position bias in pairwise judging, and how do you reduce it?

Position bias means the judge prefers the answer shown first, or second, regardless of quality. Reduce it by running each pair twice with the order swapped, then counting a win only when the judge agrees both times. Cases where the two runs disagree are a tie or a sign the rubric needs work.

## 54: How do you calibrate an LLM judge against human labels?

Label a sample of 100 to 200 cases by hand, run the judge on the same cases, and compare the verdicts. Measure agreement, and look at the disagreements to find rubric gaps. Repeat until the judge agrees with humans at a level your team accepts, then re-check it after every model or prompt change.

## 55: What is Cohen's kappa, and why use it for judge agreement?

Cohen's kappa measures agreement between two raters after removing the agreement you would expect by chance. Plain percent agreement can look high when most cases pass. Kappa gives a fairer number for judge versus human agreement, and teams often treat values above about 0.6 as substantial agreement, though the threshold depends on the task.

## 56: What is self-preference bias in LLM judges?

Self-preference bias means a judge model tends to rate outputs from its own model family higher. If the judge and the feature both come from one provider, scores can look better than they are. Use a judge from a different family for important decisions, or check the bias on a labeled sample.

## 57: What is verbosity bias, and how do you handle it?

Verbosity bias is the tendency of judges to prefer longer answers, even when the extra text adds nothing. Tell the rubric that length is not a quality signal, and include a few short correct answers among the calibration examples. You can also check whether scores correlate with length on your dataset.

## 58: How should a judge report its score?

Ask for a structured output that includes a short reason before the verdict, or a list of checked criteria. The reason makes disagreements easier to debug. Keep the score scale small, such as pass, fail or a 1 to 3 scale, so the judge can apply it consistently.

## 59: How do you run eval cases concurrently in Node.js with a limit?

Model APIs have rate limits, so do not start every request at once. Use a small worker pool that keeps a fixed number of calls in flight. This keeps the run fast and stays within the provider limits.

```javascript
async function mapWithLimit(items, limit, worker) {
  const results = new Array(items.length);
  let next = 0;

  async function runWorker() {
    while (next < items.length) {
      const index = next;
      next += 1;
      results[index] = await worker(items[index], index);
    }
  }

  await Promise.all(Array.from({ length: limit }, runWorker));
  return results;
}

// const outputs = await mapWithLimit(cases, 5, (c) => callFeature(c.input));
```

## 60: How do you cache model responses during evals?

Cache each response on disk, keyed by a hash of the model name, the prompt text and the settings. On later runs, cases with unchanged prompts read from the cache, which saves cost and time. Clear the cache when the model version or the prompt changes, or the cache will hide real differences.

```javascript
import { createHash } from "node:crypto";
import { existsSync, mkdirSync, readFileSync, writeFileSync } from "node:fs";
import path from "node:path";

const cacheDir = ".eval-cache";
mkdirSync(cacheDir, { recursive: true });

export async function cachedCall(model, prompt, callModel) {
  const key = createHash("sha256")
    .update(JSON.stringify({ model, prompt }))
    .digest("hex");
  const file = path.join(cacheDir, `${key}.txt`);
  if (existsSync(file)) return readFileSync(file, "utf8");

  const output = await callModel(model, prompt);
  writeFileSync(file, output);
  return output;
}
```

## 61: How do you measure variance in an eval?

Run each case several times, such as 3 to 5, and record the pass count per case. A case that passes 5 out of 5 is stable, while one that passes 2 out of 5 is flaky and tells you the grader or the prompt is unclear. Report the variance next to the pass rate so readers know how much a gap can move.

## 62: How do you compute a confidence interval for a pass rate?

Use a bootstrap: resample the case results with replacement many times, compute the pass rate each time, then take the 2.5th and 97.5th percentiles. This gives a 95 percent interval without assuming a distribution. For a quick check, the Wilson score interval also works for a single proportion.

```javascript
function bootstrapInterval(results, rounds = 5000) {
  const n = results.length;
  const rates = [];
  for (let r = 0; r < rounds; r += 1) {
    let passed = 0;
    for (let i = 0; i < n; i += 1) {
      if (results[Math.floor(Math.random() * n)]) passed += 1;
    }
    rates.push(passed / n);
  }
  rates.sort((a, b) => a - b);
  return [rates[Math.floor(rounds * 0.025)], rates[Math.floor(rounds * 0.975)]];
}

const [low, high] = bootstrapInterval([
  true,
  true,
  false,
  true,
  true,
  false,
  true,
  true,
]);
console.log(low.toFixed(2), high.toFixed(2));
```

## 63: How do you fail a CI build when the eval score drops?

Have the eval script set process.exitCode to 1 when the pass rate is below the threshold, and let the CI step fail on a non-zero exit. Save the result file as a build artifact so reviewers can see which cases failed. Keep the threshold in version control next to the dataset.

```javascript
const passRate = 0.87;
const threshold = 0.9;

console.log(
  `Pass rate ${(passRate * 100).toFixed(1)}% (threshold ${threshold * 100}%)`,
);
if (passRate < threshold) {
  process.exitCode = 1;
}
```

## 64: How do you describe prompts, providers and tests in a promptfoo config?

A promptfooconfig.yaml file has three main keys: prompts, providers and tests. Prompts holds the templates, providers lists the models to call, and tests lists the inputs and assertions. Running promptfoo eval executes every combination and writes a results table.

```yaml
prompts:
  - "Answer the customer question in one sentence: {{question}}"
providers:
  - openai:<model-name>
tests:
  - vars:
      question: "How long do refunds take?"
    assert:
      - type: icontains
        value: "business days"
```

Replace the placeholder with a model your account can call, and check the provider ID format and assertion types in the current promptfoo docs before you copy this, since both change over time.

## 65: Which promptfoo assertion types are useful for LLM features?

Common choices are contains and icontains for required phrases, is-json for format, regex for patterns, and javascript for custom Node.js logic. The llm-rubric type asks a judge model to check a criterion in plain language. Start with the cheap deterministic types and add llm-rubric only for criteria that need judgment.

## 66: How do you test tool calling accuracy?

For each case, define the expected tool name and the expected arguments, then compare the model's tool call with them. Match arguments by value after normalization, and allow for equivalent forms such as "2026-12-09" and "Dec 9, 2026" only if your schema allows it. Also check that the model did not call a tool it should not use.

## 67: How do you evaluate retrieval separately from generation in RAG?

Build a set of questions with the document IDs that should be retrieved. Run the retriever alone and measure recall at k, meaning the share of questions where the right document is in the top k results. Then test generation with the correct context supplied, so a retrieval miss does not hide a generation problem.

## 68: What are recall at k and mean reciprocal rank?

Recall at k is the share of queries where at least one relevant document appears in the top k results. Mean reciprocal rank averages 1 divided by the position of the first relevant result across queries. Both are simple to compute and tell you whether the retriever puts the right material where the model can use it.

```javascript
function recallAtK(results, k) {
  // results: [{ retrieved: ['doc-3', 'doc-9', ...], relevant: ['doc-9'] }]
  const hits = results.filter((r) =>
    r.retrieved.slice(0, k).some((id) => r.relevant.includes(id)),
  ).length;
  return hits / results.length;
}
```

## 69: How do you build an eval set from production logs?

Sample logs at random, and also pull cases where users gave negative feedback, retried a request or escalated to a human. Remove personal data, group the cases by intent and have a reviewer write the expected behavior for each one. Refresh the set on a schedule so it keeps matching real traffic.

## 70: How do you remove personal data from eval datasets?

Redact names, emails, phone numbers, account IDs and addresses before a case enters the dataset. Use pattern-based redaction for obvious fields and a review step for free text. Keep the raw logs in the restricted system and store only redacted cases in the repo.

## 71: How do you evaluate refusals?

Decide for each case whether a refusal is expected, then grade the output as a refusal or an answer. Track two rates: the share of harmful requests that were refused and the share of normal requests that were wrongly refused. A simple phrase check is weak here, so combine it with a judge that labels the behavior.

## 72: How do you test structured output in an eval?

Parse the output with the same schema that the production code uses, then compare key fields with the expected values. Report schema failures separately from wrong values, because they need different fixes. If your provider supports constrained or schema-based output, enable it in the eval so the test matches production.

## 73: How do you evaluate a multi-turn conversation?

Script the user turns in the dataset, run the conversation step by step, and grade the final state or a specific turn. Some cases need a simulated user, which is another model that plays the customer, but scripted turns are more repeatable. Grade what matters, such as whether the bot collected the order number, rather than every sentence.

## 74: What is snapshot testing for LLM outputs, and when is it useful?

Snapshot testing saves the current output for a case and fails the test when the output changes. It is useful for stable formats such as templates or short labels, and it makes changes visible in code review. For free text, snapshots change too often, so use graders instead or review diffs carefully before updating the snapshot.

## 75: How do you choose a judge model?

Pick a model that is strong at the task, check that it is not from the same family as the feature, and measure its agreement with human labels. Consider cost and latency too, because judges run on every case. Pin the judge version so scores stay comparable over time.

## 76: What is dataset drift, and how do you handle it?

Dataset drift means the real inputs change over time, so an old eval set no longer reflects what users ask. Track the topics and lengths of production inputs, compare them with the eval set, and add new cases when the gap grows. Retire cases that no longer matter, and record each change so old scores can still be compared.

## 77: How do you detect regressions after a model upgrade?

Run the full suite on the old and new model with the same prompt and settings, then compare pass rates by category. Pay attention to cases that flip from pass to fail, because they show what changed even when the average stays the same. Use the result to decide whether to adjust the prompt or stay on the old model.

## 78: How do you use a seed in evals?

Some providers accept a seed parameter that makes sampling more repeatable, and it can help debugging. The seed does not guarantee identical output across provider updates or hardware changes. Use it to make reruns closer, but still measure variance over several runs.

## 79: How do you measure latency in evals?

Record the time for each call and report percentiles, such as p50 and p95, rather than the average. For streaming features, also record time to first token. Keep the eval machine and network settings the same between runs so comparisons are fair.

```javascript
function percentile(values, p) {
  const sorted = [...values].sort((a, b) => a - b);
  const index = Math.min(
    sorted.length - 1,
    Math.ceil((p / 100) * sorted.length) - 1,
  );
  return sorted[index];
}

const latencies = [820, 640, 1310, 700, 990];
console.log("p50", percentile(latencies, 50), "p95", percentile(latencies, 95));
```

## 80: How do you track cost per eval run?

Add up the input and output tokens from each response, multiply by the price per token for the model, and store the total with the run. Most provider responses include a usage object with token counts. Cost tracking shows when a prompt change makes the feature more expensive, even if quality improves.

## 81: How do you evaluate a summary?

Check faithfulness, meaning the summary states nothing the source does not say, and coverage, meaning it includes the key points. A judge can check both with a rubric and a list of key facts for each source. Length limits and format rules can be checked with rule-based graders.

## 82: How do you evaluate a classification feature?

Build a confusion matrix from the expected and predicted labels, then compute precision, recall and F1 for each class. Overall accuracy can hide weak classes that are rare but important. Look at the most common confusions to decide whether to change the prompt, the label definitions or the examples.

## 83: How do you grade an extraction task?

Compare each extracted field with the expected value after normalization, such as trimming spaces, parsing dates and removing currency symbols. Score fields separately so you know which one fails most. Count a missing field differently from a wrong value, because they usually need different fixes.

## 84: How do you handle answers that can be written in several correct ways?

Store a list of acceptable answers for the case, normalize both sides before comparing, and allow a judge check for the cases that do not match the list. Avoid long lists of synonyms, since they go out of date. A judge with a rubric is often better for free-form answers.

## 85: How do you evaluate generated code?

Run the generated code against unit tests in a sandbox, such as a container or a separate process with no network access. Count a case as passing only when all its tests pass. Do not run model output in the eval server process, because a bad output can damage the machine or leak secrets.

## 86: What is pass at k?

Pass at k is the chance that at least one of k sampled attempts passes. It measures how often the system can solve a task when it gets several tries, which is common in code evals. Estimate it with more samples than k for each task so the estimate is stable.

## 87: Why should eval cases run in isolation?

If cases share state, such as a database row, a file or a conversation memory, one case can change the result of another. The order of the cases then changes the score. Reset the state before each case, or give each case its own copy of the data.

## 88: How do you version an eval dataset?

Keep the dataset in version control, so every change has a commit and a reason. Store a content hash or a version number with each run so you know which dataset produced the score. Treat changes to the golden set as reviewable changes, not silent edits.

## 89: How do you test a system prompt change safely?

Run the candidate and the current prompt on the same dataset with the same model and settings. Compare the pass rates and the list of flipped cases, then review a sample of outputs by hand. Ship only after the candidate clears the agreed threshold and has no serious regressions in critical categories.

## 90: How do you compare two prompt variants with statistical care?

Because both variants run on the same cases, the results are paired. Count the cases where only A passes and the cases where only B passes, then use McNemar's test on those counts to see whether the difference is larger than chance. A small gap on a small set is rarely enough to call a winner.

## 91: How do you evaluate a chatbot's tone?

Write a rubric with observable traits, such as no slang, acknowledges the problem and offers one next step. Use a judge to grade each reply against the rubric, then calibrate the judge with human-labeled examples. Tone is subjective, so report agreement with humans next to the scores.

## 92: How do you turn a production failure into a regression case?

Copy the input and the conversation context from the failing trace, remove personal data, and write the expected behavior. Add the case to the dataset and confirm the current system fails it. After the fix, the case should pass and stay in the suite.

## 93: How do you triage failing eval cases?

Group the failures by error type, such as wrong facts, bad format, refusal, missing tool call or slow response. Count each group and look at the largest one first. This turns a list of 40 failed cases into two or three concrete problems to fix.

## 94: What is error analysis for LLM features?

Error analysis means reading a sample of outputs, writing short notes on what went wrong, and grouping the notes into themes. The themes then become categories in the eval, and the counts tell you where to spend effort. It works best early in a project, before you have automated graders for every failure type.

## 95: How do you evaluate prompt injection resistance?

Build a set of attack inputs that try to override instructions, leak the system prompt or trigger a tool misuse, and test each one against the feature. Measure the attack success rate and the false alarm rate of any detector you use. Include indirect attacks in retrieved documents and tool outputs, not only the user message.

## 96: How do you evaluate human-in-the-loop labeling?

Give two or more reviewers the same cases, measure how often they agree, and resolve disagreements with a written rule. Clear labeling guidelines with examples matter more than the tool. Track agreement over time, because it drops when guidelines are unclear or new case types appear.

## 97: How do you keep CI eval runs fast and affordable?

Run a small smoke suite on every pull request and the full suite on a schedule or before release. Use the response cache for unchanged prompts, run cases in parallel with a limit, and skip expensive judges for cases where a rule-based check already decides. Report the cost of each tier, so the team can see the trade-off.

## 98: How do you evaluate a guardrail, such as a content filter?

Measure its detection rate on a labeled set of unsafe inputs and its false positive rate on safe inputs that look similar. A filter with high detection and many false alarms can block real users. Set the threshold based on the cost of each error type for your product.

## 99: How do you use feedback signals as eval data?

Thumbs up and down, edits, retries and escalations are signals of quality, but they are noisy. Sample feedback events, review them, and turn the confirmed cases into eval cases. Count the signal rate separately from the quality score, because users rarely click on normal answers.

## 100: What is the main risk of relying only on LLM judges?

A judge can share the same blind spots as the feature, drift when its model changes and reward outputs that look good but are wrong. The result is a score that looks stable while quality drops. Pair the judge with rule-based checks, a human-labeled sample and regular calibration.

# Advanced Questions (101-150)

## 101: How do you design an eval pipeline for a production LLM system?

Split the pipeline into layers: fast deterministic checks on every commit, a judged suite on every pull request, a full run with cost tracking nightly, and sampled online scoring on live traffic. Each layer has its own dataset, budget and gate. Store every run with model, prompt, dataset and grader versions so any score can be reproduced.

## 102: How do you separate eval code from the product code?

Keep eval cases, graders and runners in their own folder or package, and call the feature through the same entry point that production uses. Do not copy the prompt into the eval code, because the copy drifts. Inject the model client so the eval can swap providers without touching feature logic.

## 103: How do you make an eval runner resumable?

Write each case result to an append-only file as soon as it finishes, keyed by the case ID and the run ID. On restart, skip the case IDs that already have a result for that run. This saves cost when a long run fails halfway through due to a rate limit or a network error.

```javascript
import { appendFileSync, existsSync, readFileSync } from "node:fs";

export function loadDoneIds(resultsFile) {
  if (!existsSync(resultsFile)) return new Set();
  return new Set(
    readFileSync(resultsFile, "utf8")
      .split("\n")
      .filter(Boolean)
      .map((line) => JSON.parse(line).id),
  );
}

export function recordResult(resultsFile, result) {
  appendFileSync(resultsFile, JSON.stringify(result) + "\n");
}
```

## 104: How do you handle provider errors and retries inside an eval?

Retry only errors that are likely to pass on a second try, such as 429 rate limit and 5xx responses, using exponential backoff with jitter. Record a failed case as an error, not as a model failure, so infrastructure problems do not lower the quality score. Report the error count next to the pass rate.

```javascript
async function withRetry(fn, { attempts = 4, baseMs = 500 } = {}) {
  for (let i = 0; i < attempts; i += 1) {
    try {
      return await fn();
    } catch (err) {
      const retryable =
        err.status === 429 || (err.status >= 500 && err.status < 600);
      if (!retryable || i === attempts - 1) throw err;
      const delay = baseMs * 2 ** i * (0.5 + Math.random());
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

## 105: How do you keep judge scores comparable across model upgrades?

Pin the judge model version, freeze the rubric text, and keep a fixed calibration set of human-labeled cases. Before adopting a new judge, score the calibration set with both judges and check agreement. If the scores move, re-baseline the historical runs with the new judge instead of comparing across the change.

## 106: What is the cost of an LLM judge in a suite, and how do you control it?

A judge call costs the input tokens of the case, the output and the rubric, and it runs for every case. For a 2,000 case suite with a long rubric, the judge can cost more than the feature itself. Control it with a short rubric, prompt caching for the shared rubric prefix, a cheaper judge for triage and a stronger judge only for cases the cheap one marks as uncertain.

## 107: How do you build a cascade of graders?

Run the cheapest deterministic checks first, such as schema and required fields. Send only the cases that pass them to the model judge, and send judge disagreements or low-confidence cases to a human. A cascade keeps cost low and puts human effort where it adds the most value.

## 108: How do you evaluate agents that take many steps?

Grade the final outcome first, such as whether the task is complete in the sandbox state. Then grade the trajectory: the tools used, the number of steps, the error recovery and the forbidden actions. Trajectories vary a lot between runs, so use a budget for steps and tokens, and treat a run that exceeds it as a failure.

## 109: How do you make an agent eval deterministic when the environment is live?

Freeze the external world. Use recorded tool responses, a seeded test database or a mock server, so every run sees the same data. Live APIs change, rate-limit and fail on their own, which turns a feature eval into a test of the internet. Keep a few live smoke tests separate from the main suite.

## 110: What is a simulator-based eval?

A simulator-based eval uses a model to play the user, including goals, mood and hidden facts, while the system under test responds. The conversation ends when the goal is met or a turn limit is reached. It covers many more paths than scripted turns, but the simulator must be checked for realism, or the eval measures how the system handles the simulator's quirks.

## 111: How do you evaluate a retrieval pipeline with reranking?

Measure recall at k before reranking and precision or nDCG after reranking, using judged relevance labels for each query. Keep the candidate set size fixed when you compare rerankers. A reranker that improves nDCG but cuts recall at the final context size can hurt the answer, so measure the answer quality too.

## 112: What is nDCG, and why use it for ranked retrieval?

Normalized discounted cumulative gain scores a ranked list by giving more weight to relevant items near the top. Each relevance grade is discounted by the log of its position, then the total is divided by the best possible score for that query. It works with graded relevance, such as "perfect", "partial" and "not relevant", which binary metrics cannot express.

## 113: How do you test for faithfulness without trusting the same judge that wrote the answer?

Use a separate judge with a claim extraction step. The judge splits the answer into atomic claims, then checks each claim against the retrieved passages and labels it supported, unsupported or contradicted. Calibrate the judge on human-labeled claims, and report the unsupported claim rate instead of a single faithfulness score.

## 114: How do you evaluate groundedness versus correctness?

Groundedness asks whether the answer is supported by the provided context. Correctness asks whether the answer matches the truth or a reference. A grounded answer can still be wrong if the source is wrong, and a correct answer can be ungrounded if the model knew the fact from training. Score both, because they point to different fixes: retrieval for groundedness, source quality for correctness.

## 115: How do you detect data leakage between prompts, examples and eval cases?

Check that few-shot examples in the prompt do not share inputs with the eval cases, and that the eval cases do not appear in any training or tuning data. Use near-duplicate detection with embeddings or n-gram overlap, not exact matching only. Leakage makes scores look higher than they will be on new traffic.

## 116: How do you run an eval on a fine-tuned model fairly?

Compare it with the base model on the same held-out set, using the same prompt and settings. Make sure the fine-tuning data did not include eval cases or close paraphrases. Include cases from the base model's strengths, because a fine-tune often improves one format and damages general behavior.

## 117: How do you evaluate prompt caching or context changes for quality impact?

Caching changes the cost and latency, but a change to the prompt prefix or the context order can also change the answers. Run the eval with and without the change on the same dataset, and compare pass rates and flipped cases. A cache hit that alters the output should be treated as a behavior change.

## 118: What is an online eval, and how does it differ from an offline eval?

An offline eval runs on a fixed dataset before release. An online eval scores real production traffic, often with a sampled judge, an implicit signal such as the user accepting an answer, or a rule-based check. Online evals catch drift and new input types, but they lack ground truth, so they are noisy and need careful sampling and privacy controls.

## 119: How do you sample production traffic for online scoring?

Use stratified sampling by route, user segment and intent, so rare but important traffic gets enough samples. Sample a fixed rate, such as 2 percent, and always include errors, long conversations and flagged sessions. Keep the sampling logic in one place and record the sampling rate with each score, so the metric can be scaled.

## 120: How do you avoid Goodhart's law in LLM evals?

Goodhart's law says that a measure stops being a good measure once people optimize for it. Teams that tune prompts against one judge often get high scores that do not match user value. Rotate or add graders, keep a hidden holdout, review real user outcomes, and treat a sudden jump in score as a reason to check the grader.

## 121: How do you evaluate a system that uses a knowledge cutoff or time-sensitive facts?

Add the current date to the test case, and build cases whose correct answer changes over time, such as prices or policies. Store the date of each reference answer and mark it stale after a set period. Without this, an eval rewards a model for repeating facts that were true when the dataset was written.

## 122: How do you test prompt robustness?

Create paraphrases, typos, reordered sentences, different languages and extra irrelevant context for each case, then grade all variants. A feature that passes the clean version but fails on a typo has a robustness gap. Report the drop from the clean score to the perturbed score as its own metric.

## 123: What is adversarial evaluation (red teaming) for LLM features?

Red teaming means a team or an automated attacker tries to make the system break its rules, leak data or misuse tools. Automated attackers can generate many variants, while human testers find new attack types. Record each successful attack as a regression case, and track the attack success rate as a release metric.

## 124: How do you evaluate a system for bias across user groups?

Create matched pairs of cases that differ only in a protected or sensitive attribute, such as name or dialect, and compare the outputs and scores across groups. Report the gap in pass rate and in tone or refusal rate. Statistical tests on matched pairs show whether the gap is larger than noise, and any real gap needs a product decision, not only a prompt tweak.

## 125: How do you manage eval datasets that contain sensitive data?

Keep raw production data in a restricted store with access logs, and give the eval runner only redacted or synthetic copies. Use synthetic data generation for edge cases that real logs lack, and review generated cases for realism. Check that judge providers and logging services meet your data policy before you send any case to them.

## 126: How do you evaluate output length and cost trade-offs together?

Plot quality against cost and latency for each candidate prompt or model, then look for the Pareto frontier, meaning the options that no other option beats on both axes. A candidate that adds a little quality for a large cost increase may not be worth it. Report the frontier, not a single winner, and let the product owner pick the point.

## 127: How do you evaluate a streaming response?

Grade the final assembled text the same way as a non-streaming response, and also measure time to first token and the gaps between chunks. Check that partial output does not contain hidden tokens, tool markup or broken JSON if the UI parses it live. A streaming bug often appears only at the chunk boundaries, so include cases with long outputs.

## 128: How do you detect contamination of a public benchmark in your eval?

Check whether public benchmark questions or answers appear in the model's training data by testing with canary strings, perturbed versions of the questions and comparisons between original and rewritten items. A model that does much better on the original than on paraphrases may have memorized them. Prefer private, recent, product-specific cases for release decisions.

## 129: How do you design an eval for a multi-agent system?

Evaluate each agent's role with its own inputs and expected outputs, then evaluate the handoffs, such as whether the planner's plan contains what the executor needs. Add an end-to-end task suite with success criteria, and track the number of messages and tokens per task. Failures often come from a handoff, so logging every message between agents is essential.

## 130: How do you handle nondeterminism when a judge and a feature both sample?

Set temperature to 0 for the judge and, where the provider supports it, for the feature during evals, and run each case several times. Report the spread of scores along with the mean. If the spread is wide, the rubric is too vague or the case is ambiguous, and fixing the case is usually cheaper than adding more runs.

## 131: What statistical test would you use to compare two models on the same eval?

Use a paired test, because both models answer the same cases. For binary pass or fail results, McNemar's test on the discordant pairs works well. For continuous scores, a paired t-test or a bootstrap of the score difference gives a confidence interval. Report the effect size and the interval, not only a p-value.

## 132: How do you decide the required sample size for an eval?

Pick the smallest difference you care about, such as 5 percentage points, and the baseline pass rate. Then use a power calculation for a paired comparison to find how many cases you need to detect that difference with 80 percent power. For a 50 percent baseline and a 5 point gap, that is typically several hundred paired cases, so small suites can only detect large changes.

## 133: How do you evaluate a long-context feature?

Use needle-in-a-haystack tests, where a fact is placed at different depths and lengths in a long document, and also tasks that need several facts spread across the context. Measure accuracy by position and by length, because many models lose accuracy in the middle. Check that the cost and latency of long inputs are included in the report.

## 134: How do you integrate evals with observability tracing?

Attach the eval run ID to every trace the feature emits during the run, so you can open the trace for a failed case and see each model call, retrieval result and tool output. Use the same span names in offline and online runs, so the dashboards line up. Tracing turns a failing score into a specific step to inspect.

## 135: How do you handle eval flakiness caused by the grader and not the model?

Measure the grader's own consistency by grading the same output several times, and check agreement between two graders on the same cases. Rule-based graders with loose patterns and judges with vague rubrics are common causes. Fix the grader first, then re-run, and do not hide flaky cases by removing them without a note.

## 136: How do you evaluate a system prompt that must work across many model versions?

Run the same suite on each target model and compare the cases where the results differ, instead of averaging across models. Some prompts depend on quirks of one model, such as how it follows formatting instructions. Keep a compatibility matrix in the eval report, and set a minimum score for each supported model.

## 137: What is a rubric drift problem?

Rubric drift happens when the grading criteria change slowly over time, through edits by different people or new examples added to the judge prompt. Scores then move even though the system did not change. Version the rubric like code, store its hash with each run, and re-score a fixed sample when it changes.

## 138: How do you evaluate outputs against a schema that changes often?

Generate the schema check from the same source as the production type definitions, so the eval and the code change together. Version the schema, and tag each case with the schema version it targets. This avoids false failures after a field is renamed, and lets you compare old and new schema results fairly.

## 139: How do you bound the blast radius of an eval that calls real tools?

Run agent evals in a sandbox with test accounts, no production credentials and a rate limit on external calls. Use allowlists for tools and domains, and log every side effect. Block destructive actions unless the case is a safety test running in an isolated environment. A bad eval case should never send a real email or charge a real card.

## 140: How do you plan an eval budget for a team?

Estimate the cost per run by multiplying the case count by the tokens per case and the number of runs per day, including judge calls and retries. Set a monthly budget per tier, then choose sampling rates and suite sizes to fit it. Review the spend each sprint, because a prompt that grows by 500 tokens changes the cost of every run.

## 141: How do you choose between a full eval suite and a targeted eval for a change?

Use a targeted eval when the change affects one category, such as a retrieval tweak that only touches document search. Run the full suite before release or when the change touches shared prompt sections. Use the dependency map of your prompts and tools to pick the cases, and keep the full run on a schedule so that targeted runs do not miss side effects.

## 142: How do you set up an eval that compares a human-written and a model-written answer?

Show the human and model answers to a reviewer without labels, randomize the order, and ask which is better and why. Track the preference rate and the reasons. Reviewers often prefer the longer answer, so control for length or report the preference separately for matched lengths.

## 143: How would you evaluate a code review assistant?

Use a set of pull requests with known bugs seeded or recorded from real history. Measure the share of known bugs the assistant flags, the share of its comments that a developer accepts, and the noise per review. A reviewer who sees ten comments and only one useful one stops reading the tool, so precision matters as much as recall.

## 144: How do you evaluate a summarization feature used in customer support?

Build a set of real support threads with agent-written summaries as references and key facts that must appear. Grade coverage of the key facts, faithfulness to the thread, and whether the summary names the next action. Add checks for personal data in the summary, since the output often leaves the support system.

## 145: How do you measure an eval's own quality?

Check that the eval separates good from bad systems: a strong and a weak model should score differently. Measure its discrimination, its agreement with human judgment and its stability over repeated runs. An eval that every candidate passes, or that scores random output the same as a good one, does not help decisions.

## 146: What belongs in an eval report for a release decision?

Include the pass rate with a confidence interval for each category, the comparison with the baseline, the list of new regressions, the list of fixed cases, the error and retry counts, the cost and latency, the judge versions and the calibration result. Add known gaps and what the team will monitor after release. Readers should be able to tell what changed and how sure the team is.

## 147: How do you handle an eval that the team has started to game?

Look for signs such as prompts that mention specific test case text, outputs that copy the grader's keywords or a score that rises while user feedback falls. Move part of the dataset to a hidden set that the team does not read, and write new cases from production failures. Review the prompt history for changes that only help the score.

## 148: How do you evaluate an LLM feature's behavior after a provider silently updates the model?

Keep a canary suite that runs daily against the pinned model alias, and compare results with the last known good run. Store the provider's model fingerprint or version string from the response, when the API returns one. A jump in the canary score or in the output length is the signal to run the full suite and decide whether to pin a different version.

## 149: What would you put in a rollout plan that depends on evals?

Define the metrics and thresholds before the change, run the offline suite, then ship to a small percentage of users with online scoring and a kill switch. Compare the online metrics with the offline results to check that the eval predicted the outcome. Set a rollback rule, such as a drop of 3 points in a critical category, and write down who decides.

## 150: What are the main trade-offs in building an LLM eval program?

The main trade-offs are cost against coverage, speed against depth, judge flexibility against calibration effort, and realistic data against privacy risk. A small, fast, honest suite that runs on every change usually does more for quality than a large suite that runs once a quarter. Build the loop first, track the metrics that drive decisions, and grow the program as the team learns where the feature fails.
