# Synthetic Data Generation Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions about synthetic data generation, with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The questions cover what synthetic data is, how to prompt a model to write training and evaluation examples, seed-based pipelines such as Self-Instruct and Evol-Instruct, filtering and deduplication, LLM-as-judge labeling, model collapse, licensing of model outputs, and how to measure whether synthetic data actually helps. The answers describe general techniques that work with any current chat model API. The code examples use JavaScript and Node.js, and the Self-Instruct and Evol-Instruct references are to the 2022 and 2023 papers.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is synthetic data in the context of LLMs?](#1-what-is-synthetic-data-in-the-context-of-llms)
- [2: Why do teams generate synthetic data instead of collecting real data?](#2-why-do-teams-generate-synthetic-data-instead-of-collecting-real-data)
- [3: What is a training example, and what is an evaluation example?](#3-what-is-a-training-example-and-what-is-an-evaluation-example)
- [4: What is a prompt-based generation pipeline?](#4-what-is-a-prompt-based-generation-pipeline)
- [5: What file format is commonly used to store generated examples?](#5-what-file-format-is-commonly-used-to-store-generated-examples)
- [6: How do you ask a model to return data you can parse?](#6-how-do-you-ask-a-model-to-return-data-you-can-parse)
- [7: What is a seed example?](#7-what-is-a-seed-example)
- [8: What does it mean to deduplicate synthetic data?](#8-what-does-it-mean-to-deduplicate-synthetic-data)
- [9: What is a simple way to remove exact duplicates in JavaScript?](#9-what-is-a-simple-way-to-remove-exact-duplicates-in-javascript)
- [10: What is a label in synthetic data?](#10-what-is-a-label-in-synthetic-data)
- [11: What is a temperature setting, and why does it matter for generation?](#11-what-is-a-temperature-setting-and-why-does-it-matter-for-generation)
- [12: What is diversity in a synthetic dataset?](#12-what-is-diversity-in-a-synthetic-dataset)
- [13: Why is it useful to give the model a list of topics?](#13-why-is-it-useful-to-give-the-model-a-list-of-topics)
- [14: What is a persona in prompt-based generation?](#14-what-is-a-persona-in-prompt-based-generation)
- [15: What is a rubric?](#15-what-is-a-rubric)
- [16: What is LLM-as-judge?](#16-what-is-llm-as-judge)
- [17: What is a train and test split?](#17-what-is-a-train-and-test-split)
- [18: What is data leakage in the context of synthetic data?](#18-what-is-data-leakage-in-the-context-of-synthetic-data)
- [19: What is a hallucination in generated data?](#19-what-is-a-hallucination-in-generated-data)
- [20: What does grounding mean for synthetic data?](#20-what-does-grounding-mean-for-synthetic-data)
- [21: What is a distillation dataset?](#21-what-is-a-distillation-dataset)
- [22: How many examples do you need in a synthetic dataset?](#22-how-many-examples-do-you-need-in-a-synthetic-dataset)
- [23: What is a naive generation prompt, and why is it weak?](#23-what-is-a-naive-generation-prompt-and-why-is-it-weak)
- [24: How do you check that generated JSON is valid?](#24-how-do-you-check-that-generated-json-is-valid)
- [25: What is a synthetic dataset card?](#25-what-is-a-synthetic-dataset-card)
- [26: What is a student model?](#26-what-is-a-student-model)
- [27: What is a teacher model?](#27-what-is-a-teacher-model)
- [28: What is the difference between prompting for data and collecting logs from a product?](#28-what-is-the-difference-between-prompting-for-data-and-collecting-logs-from-a-product)
- [29: What is a multiple-choice question generator?](#29-what-is-a-multiple-choice-question-generator)
- [30: What is an instruction in an instruction-tuning dataset?](#30-what-is-an-instruction-in-an-instruction-tuning-dataset)
- [31: What is a chat-format training example?](#31-what-is-a-chat-format-training-example)
- [32: What is a negative example?](#32-what-is-a-negative-example)
- [33: Why should a synthetic dataset include wrong or tricky inputs?](#33-why-should-a-synthetic-dataset-include-wrong-or-tricky-inputs)
- [34: What is a paraphrase in synthetic data generation?](#34-what-is-a-paraphrase-in-synthetic-data-generation)
- [35: What is data augmentation?](#35-what-is-data-augmentation)
- [36: What is translation as a way to make synthetic data?](#36-what-is-translation-as-a-way-to-make-synthetic-data)
- [37: What is a simple quality check you can run on every generated example?](#37-what-is-a-simple-quality-check-you-can-run-on-every-generated-example)
- [38: What is a fixed output length, and why would you ask for one?](#38-what-is-a-fixed-output-length-and-why-would-you-ask-for-one)
- [39: What does it mean that a model can "memorize" its training data?](#39-what-does-it-mean-that-a-model-can-memorize-its-training-data)
- [40: What is a self-generated dataset?](#40-what-is-a-self-generated-dataset)
- [41: What is the seed task pool in Self-Instruct?](#41-what-is-the-seed-task-pool-in-self-instruct)
- [42: What is the Self-Instruct process at a high level?](#42-what-is-the-self-instruct-process-at-a-high-level)
- [43: What is an example of a near-duplicate filter?](#43-what-is-an-example-of-a-near-duplicate-filter)
- [44: What is an evaluation set made from synthetic data used for?](#44-what-is-an-evaluation-set-made-from-synthetic-data-used-for)
- [45: What is a golden set?](#45-what-is-a-golden-set)
- [46: What does it mean to label a synthetic example as correct?](#46-what-does-it-mean-to-label-a-synthetic-example-as-correct)
- [47: What is code-based synthetic data?](#47-what-is-code-based-synthetic-data)
- [48: What is a prompt template?](#48-what-is-a-prompt-template)
- [49: What is a generation batch?](#49-what-is-a-generation-batch)
- [50: What is a common first mistake when starting with synthetic data?](#50-what-is-a-common-first-mistake-when-starting-with-synthetic-data)

### Moderate Questions (51-100)

- [51: How would you build a batch generator that calls a model API from Node.js?](#51-how-would-you-build-a-batch-generator-that-calls-a-model-api-from-nodejs)
- [52: How do you handle rate limits when generating thousands of examples?](#52-how-do-you-handle-rate-limits-when-generating-thousands-of-examples)
- [53: How would you make generation resumable?](#53-how-would-you-make-generation-resumable)
- [54: How do you make sure the generated set matches a target distribution of topics?](#54-how-do-you-make-sure-the-generated-set-matches-a-target-distribution-of-topics)
- [55: How do you use a judge model to filter examples?](#55-how-do-you-use-a-judge-model-to-filter-examples)
- [56: What are known biases of LLM judges?](#56-what-are-known-biases-of-llm-judges)
- [57: How do you measure agreement between a judge and human labels?](#57-how-do-you-measure-agreement-between-a-judge-and-human-labels)
- [58: How would you write a judge prompt that returns structured output?](#58-how-would-you-write-a-judge-prompt-that-returns-structured-output)
- [59: What is a good way to deduplicate near-duplicates at scale?](#59-what-is-a-good-way-to-deduplicate-near-duplicates-at-scale)
- [60: What are shingles?](#60-what-are-shingles)
- [61: How do you choose a similarity threshold for deduplication?](#61-how-do-you-choose-a-similarity-threshold-for-deduplication)
- [62: How would you implement a simple word-shingle similarity check in JavaScript?](#62-how-would-you-implement-a-simple-word-shingle-similarity-check-in-javascript)
- [63: Why should you deduplicate before splitting into train and test?](#63-why-should-you-deduplicate-before-splitting-into-train-and-test)
- [64: What is contamination in a synthetic eval set?](#64-what-is-contamination-in-a-synthetic-eval-set)
- [65: How do you generate examples for a classification task with balanced labels?](#65-how-do-you-generate-examples-for-a-classification-task-with-balanced-labels)
- [66: How do you generate hard negatives for a retrieval task?](#66-how-do-you-generate-hard-negatives-for-a-retrieval-task)
- [67: What is a multi-turn synthetic conversation?](#67-what-is-a-multi-turn-synthetic-conversation)
- [68: How do you simulate a user for a support chatbot dataset?](#68-how-do-you-simulate-a-user-for-a-support-chatbot-dataset)
- [69: How do you make tool-use examples with synthetic data?](#69-how-do-you-make-tool-use-examples-with-synthetic-data)
- [70: How do you check the validity of generated tool calls?](#70-how-do-you-check-the-validity-of-generated-tool-calls)
- [71: What is a reasoning trace in synthetic data?](#71-what-is-a-reasoning-trace-in-synthetic-data)
- [72: How do you verify math or code answers in synthetic data?](#72-how-do-you-verify-math-or-code-answers-in-synthetic-data)
- [73: What is a self-critique loop?](#73-what-is-a-self-critique-loop)
- [74: What is the risk of asking a model to fix an example it has already made?](#74-what-is-the-risk-of-asking-a-model-to-fix-an-example-it-has-already-made)
- [75: What is an evolution step in Evol-Instruct?](#75-what-is-an-evolution-step-in-evol-instruct)
- [76: What are the in-depth evolution operations in Evol-Instruct?](#76-what-are-the-in-depth-evolution-operations-in-evol-instruct)
- [77: What are the in-breadth evolution operations in Evol-Instruct?](#77-what-are-the-in-breadth-evolution-operations-in-evol-instruct)
- [78: How do you add difficulty control to a generation pipeline?](#78-how-do-you-add-difficulty-control-to-a-generation-pipeline)
- [79: What is the difference between Self-Instruct and Evol-Instruct?](#79-what-is-the-difference-between-self-instruct-and-evol-instruct)
- [80: What is a diversity problem with repeated model rounds?](#80-what-is-a-diversity-problem-with-repeated-model-rounds)
- [81: How do you measure diversity in a generated set?](#81-how-do-you-measure-diversity-in-a-generated-set)
- [82: How would you count distinct trigrams in JavaScript?](#82-how-would-you-count-distinct-trigrams-in-javascript)
- [83: What is a prompt injection risk in synthetic data pipelines?](#83-what-is-a-prompt-injection-risk-in-synthetic-data-pipelines)
- [84: How do you keep track of which prompt and model made each example?](#84-how-do-you-keep-track-of-which-prompt-and-model-made-each-example)
- [85: How do you estimate the cost of a synthetic generation run?](#85-how-do-you-estimate-the-cost-of-a-synthetic-generation-run)
- [86: How do you reduce the cost of generation?](#86-how-do-you-reduce-the-cost-of-generation)
- [87: What is prompt caching, and why does it help a generation job?](#87-what-is-prompt-caching-and-why-does-it-help-a-generation-job)
- [88: What is the effect of the output format on generation reliability?](#88-what-is-the-effect-of-the-output-format-on-generation-reliability)
- [89: How do you handle failed generations without biasing the dataset?](#89-how-do-you-handle-failed-generations-without-biasing-the-dataset)
- [90: What is a filter cascade?](#90-what-is-a-filter-cascade)
- [91: How do you use embeddings to find off-topic examples?](#91-how-do-you-use-embeddings-to-find-off-topic-examples)
- [92: What is a canary test for a generation pipeline?](#92-what-is-a-canary-test-for-a-generation-pipeline)
- [93: How do you version a synthetic dataset?](#93-how-do-you-version-a-synthetic-dataset)
- [94: How would you write a small pipeline stage that filters by a judge score?](#94-how-would-you-write-a-small-pipeline-stage-that-filters-by-a-judge-score)
- [95: What is a common mistake when using a judge model in a loop?](#95-what-is-a-common-mistake-when-using-a-judge-model-in-a-loop)
- [96: What is a sanity check on the teacher's outputs?](#96-what-is-a-sanity-check-on-the-teachers-outputs)
- [97: How do you find and remove low-quality clusters in a dataset?](#97-how-do-you-find-and-remove-low-quality-clusters-in-a-dataset)
- [98: What is the effect of mixing synthetic and real data?](#98-what-is-the-effect-of-mixing-synthetic-and-real-data)
- [99: How do you test whether synthetic data really helps a model?](#99-how-do-you-test-whether-synthetic-data-really-helps-a-model)
- [100: What is an ablation study for synthetic data?](#100-what-is-an-ablation-study-for-synthetic-data)

### Advanced Questions (101-150)

- [101: What is model collapse?](#101-what-is-model-collapse)
- [102: What causes model collapse in practice?](#102-what-causes-model-collapse-in-practice)
- [103: What are the early and late stages of model collapse?](#103-what-are-the-early-and-late-stages-of-model-collapse)
- [104: How can you reduce the risk of model collapse?](#104-how-can-you-reduce-the-risk-of-model-collapse)
- [105: Why does sampling at low temperature increase collapse risk?](#105-why-does-sampling-at-low-temperature-increase-collapse-risk)
- [106: How do you detect a loss of diversity in a dataset over several rounds?](#106-how-do-you-detect-a-loss-of-diversity-in-a-dataset-over-several-rounds)
- [107: What are the license terms to check before using model outputs as training data?](#107-what-are-the-license-terms-to-check-before-using-model-outputs-as-training-data)
- [108: What does the Anthropic Commercial Terms say about training competing models?](#108-what-does-the-anthropic-commercial-terms-say-about-training-competing-models)
- [109: How do open-weight model licenses affect synthetic data?](#109-how-do-open-weight-model-licenses-affect-synthetic-data)
- [110: Why is data provenance important for synthetic datasets?](#110-why-is-data-provenance-important-for-synthetic-datasets)
- [111: What is the risk of memorized copyrighted text in generated data?](#111-what-is-the-risk-of-memorized-copyrighted-text-in-generated-data)
- [112: How do you design a generation pipeline that is safe against personal data leakage?](#112-how-do-you-design-a-generation-pipeline-that-is-safe-against-personal-data-leakage)
- [113: What is membership inference, and why does it matter for synthetic data?](#113-what-is-membership-inference-and-why-does-it-matter-for-synthetic-data)
- [114: How do you evaluate the privacy of a synthetic dataset?](#114-how-do-you-evaluate-the-privacy-of-a-synthetic-dataset)
- [115: What is differential privacy, in simple terms?](#115-what-is-differential-privacy-in-simple-terms)
- [116: How do you design a pipeline that scales to millions of examples?](#116-how-do-you-design-a-pipeline-that-scales-to-millions-of-examples)
- [117: Why should dedup at scale use a probabilistic method?](#117-why-should-dedup-at-scale-use-a-probabilistic-method)
- [118: How does MinHash work in outline?](#118-how-does-minhash-work-in-outline)
- [119: What is a semantic duplicate, and how is it different from a lexical duplicate?](#119-what-is-a-semantic-duplicate-and-how-is-it-different-from-a-lexical-duplicate)
- [120: How would you build a diversity-aware selection step?](#120-how-would-you-build-a-diversity-aware-selection-step)
- [121: How does importance weighting relate to synthetic data?](#121-how-does-importance-weighting-relate-to-synthetic-data)
- [122: What is the cost-quality curve for a judge-filtered dataset?](#122-what-is-the-cost-quality-curve-for-a-judge-filtered-dataset)
- [123: How do you handle conflicting judge scores from two models?](#123-how-do-you-handle-conflicting-judge-scores-from-two-models)
- [124: What is a teacher-student gap, and how do you measure it?](#124-what-is-a-teacher-student-gap-and-how-do-you-measure-it)
- [125: What is the role of the generator's prior in synthetic data?](#125-what-is-the-role-of-the-generators-prior-in-synthetic-data)
- [126: How do you build an evaluation set that avoids the generator's blind spots?](#126-how-do-you-build-an-evaluation-set-that-avoids-the-generators-blind-spots)
- [127: What is self-consistency in the context of labels?](#127-what-is-self-consistency-in-the-context-of-labels)
- [128: What is a weak supervision approach to labeling synthetic data?](#128-what-is-a-weak-supervision-approach-to-labeling-synthetic-data)
- [129: How do you handle ambiguity in generated questions?](#129-how-do-you-handle-ambiguity-in-generated-questions)
- [130: How do you test a synthetic data pipeline end to end?](#130-how-do-you-test-a-synthetic-data-pipeline-end-to-end)
- [131: What is prompt drift, and how do you control it?](#131-what-is-prompt-drift-and-how-do-you-control-it)
- [132: What is a regression test for synthetic data quality?](#132-what-is-a-regression-test-for-synthetic-data-quality)
- [133: How do you handle a model provider changing its model under you?](#133-how-do-you-handle-a-model-provider-changing-its-model-under-you)
- [134: What is an adversarial generation method?](#134-what-is-an-adversarial-generation-method)
- [135: How do you use synthetic data for red teaming?](#135-how-do-you-use-synthetic-data-for-red-teaming)
- [136: What is curriculum generation?](#136-what-is-curriculum-generation)
- [137: How do you decide the number of generations to run for a self-training loop?](#137-how-do-you-decide-the-number-of-generations-to-run-for-a-self-training-loop)
- [138: How would you monitor a synthetic data pipeline in production?](#138-how-would-you-monitor-a-synthetic-data-pipeline-in-production)
- [139: What is a good way to store large synthetic datasets?](#139-what-is-a-good-way-to-store-large-synthetic-datasets)
- [140: How does the choice of tokenizer affect deduplication and length filters?](#140-how-does-the-choice-of-tokenizer-affect-deduplication-and-length-filters)
- [141: How do you handle very long source documents in a grounded pipeline?](#141-how-do-you-handle-very-long-source-documents-in-a-grounded-pipeline)
- [142: What is a faithfulness check for grounded answers?](#142-what-is-a-faithfulness-check-for-grounded-answers)
- [143: How do you design a scenario-based synthetic dataset for a security tool?](#143-how-do-you-design-a-scenario-based-synthetic-dataset-for-a-security-tool)
- [144: What is the effect of label noise on a student model trained on synthetic data?](#144-what-is-the-effect-of-label-noise-on-a-student-model-trained-on-synthetic-data)
- [145: How do you estimate the noise rate of synthetic labels?](#145-how-do-you-estimate-the-noise-rate-of-synthetic-labels)
- [146: What is the difference between synthetic data for training and synthetic data for evaluation?](#146-what-is-the-difference-between-synthetic-data-for-training-and-synthetic-data-for-evaluation)
- [147: How do you choose between generating data with a strong model and using a human-written set?](#147-how-do-you-choose-between-generating-data-with-a-strong-model-and-using-a-human-written-set)
- [148: How do you explain to a team that synthetic data is not a shortcut to better models?](#148-how-do-you-explain-to-a-team-that-synthetic-data-is-not-a-shortcut-to-better-models)
- [149: Walk through how you would build a synthetic training set for a customer support assistant.](#149-walk-through-how-you-would-build-a-synthetic-training-set-for-a-customer-support-assistant)
- [150: What would you do if a synthetic dataset improves the eval score but makes real users unhappy?](#150-what-would-you-do-if-a-synthetic-dataset-improves-the-eval-score-but-makes-real-users-unhappy)

---

# Easy Questions (1-50)

## 1: What is synthetic data in the context of LLMs?

Synthetic data is data that a program creates instead of a person collecting or labeling it. With LLMs, a model writes the examples: questions and answers, product descriptions, chat conversations, code snippets, or labels for a classifier. Teams use it when real data is scarce, expensive to label, private, or too narrow for the cases they need to cover.

## 2: Why do teams generate synthetic data instead of collecting real data?

Real data takes time to collect, and it often has privacy limits, missing edge cases, or a skewed mix of topics. A model can produce thousands of examples in an hour, and you can ask for specific cases such as rare errors or unusual formats. The main trade-off is that the data reflects the generator model's view of the world, so it can carry its mistakes and biases.

## 3: What is a training example, and what is an evaluation example?

A training example is a pair or set of inputs and target outputs that a model learns from during fine-tuning or when building a retrieval index. An evaluation example is a held-out case used to measure quality, and its expected answer or grading rule is used to score a model. Evaluation data should be kept apart from training data, so a score on it tells you something about new inputs.

## 4: What is a prompt-based generation pipeline?

It is a loop that builds a prompt, sends it to a model, parses the response, checks it, and saves the result. A basic version takes a topic, asks for a fixed number of examples in JSON, and writes each valid example to a file. Most real pipelines add a step that rejects bad output and retries.

## 5: What file format is commonly used to store generated examples?

JSON Lines (JSONL) is the most common choice. Each line is one complete JSON object, so you can append records, stream them, and recover from a crash without losing the whole file. Many fine-tuning and evaluation tools accept JSONL directly.

```javascript
import { appendFile } from "node:fs/promises";

async function saveExample(path, example) {
  // One JSON object per line, so the file can grow safely.
  await appendFile(path, JSON.stringify(example) + "\n", "utf8");
}

await saveExample("train.jsonl", {
  question: "What does HTTP 304 mean?",
  answer: "The resource has not changed since the cached copy was made.",
});
```

## 6: How do you ask a model to return data you can parse?

Ask for a fixed JSON shape, state the field names and types, and give one short example. Many provider APIs also support structured output modes or tool schemas, which make the model follow a schema more reliably than plain text instructions. Always parse and validate the result in code, because a model can still return invalid JSON.

## 7: What is a seed example?

A seed example is a human-written example that you show to the model to set the style, format and difficulty of the output. Often you give two or three seeds in the prompt and ask for new examples that look like them but cover different topics. Good seeds matter more than a long prompt.

## 8: What does it mean to deduplicate synthetic data?

Deduplication removes examples that are the same or almost the same. Models tend to repeat favorite phrasings, so a batch of 1,000 generated questions may contain only a few hundred distinct ones. The simplest check is an exact match on a normalized string, and more advanced checks compare embeddings or n-gram overlap.

## 9: What is a simple way to remove exact duplicates in JavaScript?

Normalize the text (lowercase it, trim it, and collapse spaces), then keep only the first record that has each normalized key. A Set makes this fast.

```javascript
function dedupeByQuestion(records) {
  const seen = new Set();
  const unique = [];

  for (const record of records) {
    const key = record.question.toLowerCase().replace(/\s+/g, " ").trim();
    if (!seen.has(key)) {
      seen.add(key);
      unique.push(record);
    }
  }

  return unique;
}
```

## 10: What is a label in synthetic data?

A label is the correct answer or category attached to an input. For a sentiment classifier, the label might be "positive", "negative" or "neutral". Generated data can come with labels that the generator writes, or you can ask a model to label existing text. Labels from a model are noisier than labels from careful human reviewers, so you should check a sample.

## 11: What is a temperature setting, and why does it matter for generation?

Temperature controls how random the next-token choices are. A low value gives more predictable output, which suits factual answers and strict formats. A higher value gives more varied output, which helps when you want diverse questions. Many teams use a moderate value and then add their own diversity controls, such as topic lists and random personas.

## 12: What is diversity in a synthetic dataset?

Diversity means the examples cover many topics, phrasings, lengths, difficulty levels and edge cases. A dataset can look large and still be narrow if every example starts with "What is" or uses the same three subjects. You check diversity by counting topics, looking at the first few words, and comparing embeddings.

## 13: Why is it useful to give the model a list of topics?

A topic list spreads the output across many areas. Without one, a model tends to write about the most common subjects in its training data. You can build the list from a taxonomy, from product documentation, or from a set of keywords, and then ask for a fixed number of examples per topic.

## 14: What is a persona in prompt-based generation?

A persona is a short description of who is asking or answering, such as "a nurse who is new to electronic health records" or "a junior developer who uses Node.js for the first time." Personas change the wording and detail of the output, so they add variety without changing the topic.

## 15: What is a rubric?

A rubric is a list of criteria that describe what a good answer looks like. For example, a rubric might say the answer must be correct, must cite the source text, must be under 80 words and must not use bullet points. Rubrics make both generation and grading more consistent, because the same criteria are written down and can be checked.

## 16: What is LLM-as-judge?

LLM-as-judge means using a model to score or compare outputs, often with a rubric. The judge model reads an example and returns a score or a pass or fail result. It is cheap and fast compared with human review, but it has biases, such as a preference for longer answers or for answers written by its own model family, so you should check its agreement with humans on a sample.

## 17: What is a train and test split?

A train and test split divides a dataset into two parts. The training part is used to fit the model, and the test part is held back to measure performance on examples the model did not see. With synthetic data, you should split before you generate or deduplicate across the split, so near copies do not leak from one side to the other.

## 18: What is data leakage in the context of synthetic data?

Leakage happens when information from the test set reaches the training set. With synthetic data, this can happen when the generator was given the evaluation questions as examples, or when near-identical paraphrases of test items end up in the training file. Leakage makes scores look better than the model really is.

## 19: What is a hallucination in generated data?

A hallucination is a made-up fact or detail that sounds right but is wrong. In synthetic data, a hallucinated answer teaches the student model a false fact. You reduce this by grounding generation in source documents, asking the model to quote the source, and checking answers against the text.

## 20: What does grounding mean for synthetic data?

Grounding means the generator writes examples from a source you provide, such as a document, a table or a product page, instead of from its own memory. The answer must be supported by the source text. Grounded data is usually more accurate, and it is easier to check, because you can search the source for each claim.

## 21: What is a distillation dataset?

A distillation dataset is a set of prompts and responses produced by a strong teacher model, used to train a smaller student model. The student learns to imitate the teacher's answers on that set. Sibling topics such as fine-tuning and evaluation cover the training side, while this topic focuses on how the data is made.

## 22: How many examples do you need in a synthetic dataset?

There is no fixed number. A small, narrow task may need a few hundred good examples, while a broad chat model needs far more. The safer approach is to start with a small set, train or test on it, and then add more examples where the model still fails. Quality and coverage usually matter more than the raw count.

## 23: What is a naive generation prompt, and why is it weak?

A naive prompt says only "Generate 100 questions about Node.js." This gives vague, repetitive output with no difficulty control and no format check. A better prompt sets the audience, the task type, the output format, the number of items, and the things to avoid. Each part narrows the output to something you can use.

## 24: How do you check that generated JSON is valid?

Wrap the parse in a try and catch block, then check that the required fields exist and have the right types. You can use a schema library such as Zod or Ajv to validate the shape. Reject the record or retry the call when the check fails, and count the failures so you know how often the model breaks the format.

```javascript
import { z } from "zod";

const QaRecord = z.object({
  question: z.string().min(10),
  answer: z.string().min(10),
});

function parseRecord(text) {
  try {
    return QaRecord.parse(JSON.parse(text));
  } catch {
    return null; // Caller counts nulls and retries.
  }
}
```

## 25: What is a synthetic dataset card?

A dataset card is a short document that explains where the data came from. It should name the generator model and its version, the prompts used, the seed sources, the filtering steps, the known limits and the license of the outputs. Anyone who uses the dataset later can then judge whether it fits their task.

## 26: What is a student model?

A student model is a smaller or cheaper model trained on data made by a larger teacher model. The student learns from the teacher's outputs and aims to match its behavior on the same kind of inputs. Student models are common when cost or latency matters more than the last few points of quality.

## 27: What is a teacher model?

A teacher model is the stronger model that writes the answers or labels in a synthetic dataset. Its quality sets a ceiling on the data, because a student rarely does better than the examples it learns from. Choosing a teacher also means checking its license terms, which are covered later in this file.

## 28: What is the difference between prompting for data and collecting logs from a product?

Prompting creates new examples on purpose, so you can control topics and difficulty. Logs come from real users, so they show real behavior but may contain personal data, uneven coverage and mistakes. Many teams combine both: logs show what users actually ask, and generated examples fill the gaps the logs miss.

## 29: What is a multiple-choice question generator?

It is a pipeline that writes a question, four answer options and a correct answer key, usually from a source text. The key is one option, and the wrong options should look plausible. You check that the key matches the source and that exactly one option is correct.

## 30: What is an instruction in an instruction-tuning dataset?

An instruction is the task the user asks for, such as "Summarize this paragraph in two sentences." Instruction-tuning data pairs instructions with inputs and good responses. Synthetic generation is often used to create the instructions and the responses in bulk.

## 31: What is a chat-format training example?

A chat-format example is a list of messages with roles, usually system, user and assistant. It shows a short conversation the model should learn to continue. Many fine-tuning tools expect this format in a JSONL file, one conversation per line.

```javascript
const example = {
  messages: [
    { role: "system", content: "You answer questions about Node.js streams." },
    { role: "user", content: "What is backpressure?" },
    {
      role: "assistant",
      content:
        "Backpressure is the signal that a consumer is slower than the producer, so the producer should pause until the consumer catches up.",
    },
  ],
};
```

## 32: What is a negative example?

A negative example is an input where the correct output is a refusal, a "not found" answer, or a rule that the model should not break. For example, a support bot dataset might include questions about a product feature that does not exist. Negative examples stop the model from making things up when the answer is not in the source.

## 33: Why should a synthetic dataset include wrong or tricky inputs?

Real users make typos, ask ambiguous questions and mix several tasks in one message. If every generated input is clean and clear, the model learns a narrow view of the task. Adding noisy or tricky inputs makes the model more robust, but the expected outputs must still be correct.

## 34: What is a paraphrase in synthetic data generation?

A paraphrase is a rewrite of an input that keeps the same meaning. Teams use paraphrases to add variety, for example by writing the same question in formal, casual and short versions. Paraphrases can cause leakage if the original and the rewrite end up on opposite sides of a train and test split.

## 35: What is data augmentation?

Data augmentation creates new examples from existing ones by changing them in a controlled way, such as paraphrasing, swapping names, changing numbers, or translating. Synthetic generation with an LLM is one form of augmentation. The augmented copies must keep the label, or the new examples teach the wrong lesson.

## 36: What is translation as a way to make synthetic data?

You can translate an existing dataset into another language with a model, which gives you examples for a language that has little data. Translations can be less natural than native text, and names, units and idioms often get lost. A native speaker should review a sample before you trust the set.

## 37: What is a simple quality check you can run on every generated example?

Check the basic shape first: required fields exist, strings are not empty, lengths are in range, and the output is valid JSON. Then check for banned content, such as placeholder text like "lorem ipsum" or "as an AI language model". These cheap checks catch many failures before you spend money on a judge model.

```javascript
const BANNED = [/lorem ipsum/i, /as an ai/i, /\[insert/i];

function passesBasicChecks(record) {
  if (!record.question || !record.answer) return false;
  if (record.answer.length < 20 || record.answer.length > 1200) return false;
  return !BANNED.some((re) => re.test(record.answer));
}
```

## 38: What is a fixed output length, and why would you ask for one?

A fixed or bounded length makes the data more consistent and easier to batch. If a dataset is for a chat product that answers in two sentences, a training set full of long essays will teach the wrong style. You can set a word range in the prompt and then check it in code.

## 39: What does it mean that a model can "memorize" its training data?

A model can memorize a passage it saw many times during training and reproduce it word for word. This matters for synthetic data when a model has memorized public text and copies it into your examples, which can raise copyright or privacy questions. Checking for long exact matches against known sources is one way to catch this.

## 40: What is a self-generated dataset?

A self-generated dataset is made by a model that trains on its own outputs, often in several rounds. It is cheap, but each round can drift from the real data distribution. The later section on model collapse covers why this needs careful filtering and mixing with real data.

## 41: What is the seed task pool in Self-Instruct?

In the Self-Instruct paper, the seed task pool is a small set of human-written tasks, each with instructions and examples. The model samples a few tasks from the pool, writes new tasks in the same style, and then creates inputs and outputs for them. New tasks are added back to the pool when they pass filters.

## 42: What is the Self-Instruct process at a high level?

It has four steps: sample a few seed tasks, ask the model to write new instructions, ask it to classify whether each instruction needs an input, and then generate the input and output. Filters remove invalid or near-duplicate tasks before they join the pool. The paper used this loop with GPT-3 to build about 52,000 instructions.

## 43: What is an example of a near-duplicate filter?

A near-duplicate filter removes tasks that are too similar to ones already accepted. Self-Instruct compared new instructions with existing ones using ROUGE-L overlap and dropped those above a threshold. In your own pipeline, you can use cosine similarity on embeddings with a threshold you tune on a sample.

## 44: What is an evaluation set made from synthetic data used for?

It measures how well a model does on a task, usually after training. A synthetic eval set is useful when real labeled data is missing, but its answers need checking because the generator may have written wrong keys. Keep the eval set frozen, so you can compare model versions over time.

## 45: What is a golden set?

A golden set is a small set of examples with answers that people have checked carefully. It is the reference you trust most. You use a golden set to calibrate your judge model, to check the quality of a generated set, and to catch regressions when you change prompts.

## 46: What does it mean to label a synthetic example as correct?

It means the answer is accurate, follows the rules, and fits the task. Checking correctness can use a source document, a unit test for code, a calculator for math, or a human reviewer. A label that nobody checked is only a guess, even when a strong model wrote it.

## 47: What is code-based synthetic data?

Code-based synthetic data is made by writing a program that creates examples from templates, random values or rules, with no LLM in the loop. Examples include creating arithmetic problems, date conversions or SQL queries. The answers are exact because the program computes them, which makes these sets easy to trust.

```javascript
function makeAdditionProblem(seed) {
  // Deterministic for a given seed, so the set can be rebuilt.
  const a = (seed * 37) % 100;
  const b = (seed * 91) % 100;
  return {
    question: `What is ${a} plus ${b}?`,
    answer: String(a + b),
  };
}
```

## 48: What is a prompt template?

A prompt template is a prompt with blanks for values such as the topic, persona, output format and count. Templates make generation repeatable, because you change one value and keep the rest. Store templates in version control, so you know which prompt made which data.

## 49: What is a generation batch?

A batch is a group of generation requests sent together, or a group of examples produced in one run. Batching makes it easier to track cost, rerun failed items and compare runs. Many providers also offer a batch API that is cheaper and slower than real-time calls, which suits large offline generation.

## 50: What is a common first mistake when starting with synthetic data?

A common mistake is to generate a large set, look at only the first few rows, and start training. The first rows are often the cleanest, while the problems are hidden later in the file. Read a random sample from across the whole file, count the failure types, and fix the prompt before you make more data.

# Moderate Questions (51-100)

## 51: How would you build a batch generator that calls a model API from Node.js?

Read the topics and the target count, build one request per item, and call the API with a limit on how many requests run at once. Save each result as soon as it arrives, so a crash does not lose work. Retry only on errors that can succeed later, such as rate limits and timeouts.

```javascript
import { appendFile } from "node:fs/promises";

async function runWithLimit(items, limit, worker) {
  const queue = [...items];
  const runners = Array.from({ length: limit }, async () => {
    while (queue.length > 0) {
      const item = queue.shift();
      await worker(item);
    }
  });
  await Promise.all(runners);
}

// worker(item) calls the model, validates the reply and appends it to a JSONL file.
```

## 52: How do you handle rate limits when generating thousands of examples?

Use a concurrency limit, add exponential backoff with jitter when the API returns a rate limit error, and honor any retry-after header the provider sends. Store progress so a rerun skips finished items. Also track token use per minute, because some limits are set on tokens rather than requests.

## 53: How would you make generation resumable?

Give each item a stable ID, such as a hash of its topic and index, and write the ID with the result. On startup, read the output file, build a set of finished IDs, and skip those items. This lets you stop the job at any point and continue later without duplicates.

## 54: How do you make sure the generated set matches a target distribution of topics?

Decide the target share for each topic first, then compute how many examples each topic needs. Generate per topic, not in one open-ended run, and stop a topic when it reaches its quota. Check the counts after filtering, because some topics lose more examples to failed checks than others.

## 55: How do you use a judge model to filter examples?

Send each example, along with the rubric, to a judge model and ask for a structured score or a pass or fail verdict. Keep the examples that pass, and store the scores so you can tune the threshold later. Test the judge on a golden set first, and measure how often it agrees with human labels.

## 56: What are known biases of LLM judges?

Judges often prefer longer answers, answers that appear first in a pairwise comparison, and answers that match their own style. They can also be swayed by confident wording, even when the content is wrong. Reduce these effects by shuffling the order of pairs, asking for a reason before the score, and using a clear rubric with examples.

## 57: How do you measure agreement between a judge and human labels?

Label a sample by hand, run the judge on the same sample, and compare the results. For binary labels, report accuracy, precision and recall, and use Cohen's kappa when the classes are uneven. A low agreement score means the rubric or the judge prompt needs work before the judge is used at scale.

## 58: How would you write a judge prompt that returns structured output?

Give the judge the rubric, the input and the candidate output, then ask for a JSON object with fields such as score, reason and pass. Ask for the reason before the score, so the model explains its thinking first. Parse the result with a schema and retry on failure.

```javascript
const judgePrompt = (rubric, input, output) => `
You are grading an answer against a rubric.

Rubric:
${rubric}

Input:
${input}

Answer to grade:
${output}

Return only JSON with these fields:
{"reason": string, "score": integer from 1 to 5, "pass": boolean}
`;
```

## 59: What is a good way to deduplicate near-duplicates at scale?

Use MinHash with locality-sensitive hashing on word shingles, which finds similar documents without comparing every pair. For smaller sets, compute embeddings and compare with cosine similarity inside each topic bucket, so the number of comparisons stays small. Tune the threshold on a labeled sample of duplicate and non-duplicate pairs.

## 60: What are shingles?

Shingles are overlapping groups of words or characters taken from a text. A text of ten words gives eight three-word shingles. Two texts with many of the same shingles are likely to be near-duplicates, which makes shingles a basic tool for deduplication.

## 61: How do you choose a similarity threshold for deduplication?

Pick sample pairs that a human labels as duplicates or not, then try several thresholds and plot precision and recall. A high threshold keeps more near-duplicates, and a low one removes useful variety. The right value depends on the task, so do not copy a threshold from another project without testing it.

## 62: How would you implement a simple word-shingle similarity check in JavaScript?

Split the text into lowercase words, build sets of three-word shingles, and compute the Jaccard similarity, which is the size of the intersection divided by the size of the union. Values near 1 mean the texts are almost the same. This works well for a few thousand examples, and larger sets need MinHash.

```javascript
function shingles(text, size = 3) {
  const words = text.toLowerCase().match(/[a-z0-9]+/g) ?? [];
  const result = new Set();
  for (let i = 0; i + size <= words.length; i++) {
    result.add(words.slice(i, i + size).join(" "));
  }
  return result;
}

function jaccard(a, b) {
  const sa = shingles(a);
  const sb = shingles(b);
  let common = 0;
  for (const s of sa) if (sb.has(s)) common++;
  const union = sa.size + sb.size - common;
  return union === 0 ? 1 : common / union;
}
```

## 63: Why should you deduplicate before splitting into train and test?

If you split first, near-copies of the same example can land in both sets, which inflates the test score. Deduplicate the full pool first, and then split by a key that groups related items, such as the source document or the topic. This keeps the test set honest.

## 64: What is contamination in a synthetic eval set?

Contamination means the eval set contains examples that also appear in the training data or in public sources the model was trained on. A generator can copy a public benchmark question from its memory, which then leaks into your eval. Check the eval set against known benchmarks and against your training set before you trust the scores.

## 65: How do you generate examples for a classification task with balanced labels?

Ask for a fixed number of examples per label, and give each label its own prompt with clear definitions. Then check the counts after filtering, because some labels fail more often than others. Balancing the output by generating more of the weak labels is usually better than dropping strong examples.

## 66: How do you generate hard negatives for a retrieval task?

A hard negative is a passage that looks relevant but does not answer the query. You can ask the model to write a passage on the same topic that gets the answer wrong or misses a key detail. Check that the passage really does not answer the query, because a judge or a human should confirm that the hard negative is not a hidden positive.

## 67: What is a multi-turn synthetic conversation?

It is a dialogue between a simulated user and a simulated assistant, generated over several turns. One approach uses two model calls per turn: one plays the user with a goal and a persona, and the other plays the assistant. Stop the dialogue when the goal is met or after a turn limit.

## 68: How do you simulate a user for a support chatbot dataset?

Write a profile for each simulated user, with a goal, a mood, a level of detail and a set of facts they know. Let the user model respond to the assistant's replies, and include cases where the user changes their mind or gives partial information. Keep the profile in the record, so you can trace each conversation.

## 69: How do you make tool-use examples with synthetic data?

Define the tools with JSON schemas, then ask the generator to write user requests that need one or more tool calls and to write the matching calls and results. Validate each call against the schema. Include examples where no tool is needed, so the model does not learn to call tools every time.

## 70: How do you check the validity of generated tool calls?

Validate each call's arguments against the tool's JSON schema, check that the tool name exists, and run the call against a mock or sandboxed version of the tool to see that it returns without error. Discard any example where the call fails these checks. This catches errors that look fine as text.

## 71: What is a reasoning trace in synthetic data?

A reasoning trace is the step-by-step work the model writes before its final answer. Some teams keep traces so the student learns the steps, and others drop them to keep the data short. If you keep traces, check that the final answer matches the trace, because a trace can look sound while leading to a wrong result.

## 72: How do you verify math or code answers in synthetic data?

Do not trust the model's final answer alone. For math, recompute the answer with code or a calculator. For code, run the function against unit tests and keep only examples where the tests pass. These checks are exact, so they catch errors that a judge model may miss.

```javascript
import assert from "node:assert/strict";

function checkCodeExample(example) {
  // example.code is a function body string, example.tests is a list of [input, expected].
  const fn = new Function(`return (${example.code});`)();
  try {
    for (const [input, expected] of example.tests) {
      assert.deepStrictEqual(fn(...input), expected);
    }
    return true;
  } catch {
    return false;
  }
}
```

Note that running model-written code needs a sandbox in production, because a bad example could do harm. The sketch above only shows the idea.

## 73: What is a self-critique loop?

A self-critique loop asks the model to review its own output against a rubric and then revise it. You can run one or two rounds and keep the final version. It can improve clarity and catch some errors, but the model may still miss its own mistakes, so the loop does not replace external checks.

## 74: What is the risk of asking a model to fix an example it has already made?

The model may change the example in ways that fix the complaint but break something else, such as the answer, the label or the required format. Always check the revised example with the same validators as the original. Keep the original in the record, so you can compare the two.

## 75: What is an evolution step in Evol-Instruct?

In the Evol-Instruct method from the WizardLM paper, an evolution step rewrites an existing instruction into a harder or more varied one. The paper describes two kinds of evolution: in-depth, which adds constraints or reasoning steps, and in-breadth, which creates a new instruction on a rarer topic. Repeating these steps builds a set of harder instructions.

## 76: What are the in-depth evolution operations in Evol-Instruct?

The paper lists operations such as adding constraints, deepening the question, making the task require more reasoning steps, and making the input more specific or more complex. Each operation takes an instruction and asks the model to rewrite it under a clear rule. The result should still be answerable, so it needs checking.

## 77: What are the in-breadth evolution operations in Evol-Instruct?

In-breadth evolution creates a new instruction in the same field but on a different topic, so the set covers more ground. The paper uses a prompt that asks for a new instruction that is rare and not a copy of the source. It helps when the seed set is narrow.

## 78: How do you add difficulty control to a generation pipeline?

Give each item a difficulty target, such as one to five, and describe what each level means in the prompt. You can also score generated items with a judge that rates difficulty, and then keep a mix that matches your target. Measure the student model's error rate by level, to check that the labels mean what you think.

## 79: What is the difference between Self-Instruct and Evol-Instruct?

Self-Instruct starts from a small set of human seed tasks and grows the set by generating new tasks that look like the seeds, with filters for quality and duplicates. Evol-Instruct starts from existing instructions and makes them harder or broader with evolution steps. Self-Instruct focuses on variety of tasks, and Evol-Instruct focuses on complexity.

## 80: What is a diversity problem with repeated model rounds?

When a model trains on or generates from its own outputs for several rounds, its outputs can shrink toward the most typical examples. Rare cases fade away first. Track diversity metrics at each round, such as the number of distinct n-grams or the spread of embeddings, to catch this early.

## 81: How do you measure diversity in a generated set?

Common measures are the count of distinct n-grams, the ratio of unique items, the average pairwise distance between embeddings, and the distribution of topics or labels. No single number is enough, so track several and compare them with a set of real examples. A diversity score can also be used as a filter.

## 82: How would you count distinct trigrams in JavaScript?

Tokenize each text into words, build three-word groups, and add them to a Set. The size of the Set is the number of distinct trigrams. Divide it by the total number of trigrams to get a rough diversity ratio.

```javascript
function distinctTrigramRatio(texts) {
  const seen = new Set();
  let total = 0;
  for (const text of texts) {
    const words = text.toLowerCase().match(/[a-z0-9]+/g) ?? [];
    for (let i = 0; i + 3 <= words.length; i++) {
      seen.add(words.slice(i, i + 3).join(" "));
      total++;
    }
  }
  return total === 0 ? 0 : seen.size / total;
}
```

## 83: What is a prompt injection risk in synthetic data pipelines?

If you feed external text, such as web pages or user reviews, into the generator, that text can contain instructions that change the model's behavior. The generated data may then include the injected instruction or follow it. Wrap source text in clear delimiters, tell the model to treat it as data, and scan outputs for odd content.

## 84: How do you keep track of which prompt and model made each example?

Store metadata with each record: the model name and version, the prompt template ID, the temperature, the seed or source ID, the timestamp and the pipeline version. This makes it possible to find and remove all examples from a bad prompt, and to compare sets made with different settings.

```javascript
const record = {
  question: "What is a closure in JavaScript?",
  answer:
    "A closure is a function that keeps access to variables from the scope where it was created.",
  meta: {
    model: "teacher-model-v1",
    promptId: "qa-basic-v3",
    temperature: 0.7,
    sourceId: "doc-112",
    generatedAt: new Date().toISOString(),
  },
};
```

## 85: How do you estimate the cost of a synthetic generation run?

Multiply the expected number of calls by the average input and output tokens per call, then by the provider's price per token for the model. Add the cost of the judge and any retries. Run a small pilot of about 100 items to measure real token counts, because estimates from the prompt alone are often low.

## 86: How do you reduce the cost of generation?

Use a smaller model for easy steps, such as paraphrasing or formatting, and a larger model only for hard ones. Shorten the prompts, reuse the shared part of a prompt with prompt caching where the provider supports it, and filter cheap rules before calling a judge. Measure quality after each change, because cheaper models can lower the data quality.

## 87: What is prompt caching, and why does it help a generation job?

Prompt caching lets the provider reuse the processed form of a long prompt prefix across calls. A generation job often sends the same long instructions and seed examples again and again, so caching cuts the input cost. Put the fixed part of the prompt first and the changing part last, so the cache can match.

## 88: What is the effect of the output format on generation reliability?

If the output format is clear and simple, the model makes fewer mistakes. Asking for nested JSON with many special characters raises the failure rate, especially when the answer contains code or quotes. Use a flat schema where you can, and let the parser handle small problems such as trailing commas through a validator and retry.

## 89: How do you handle failed generations without biasing the dataset?

Failures are often not random. Long or hard items may fail more often, so dropping them skews the data toward easy cases. Log the failure reasons, retry with a changed prompt for the hard items, and check the difficulty mix before and after filtering.

## 90: What is a filter cascade?

A filter cascade is a series of checks, usually ordered from cheapest to most expensive. It starts with format and length rules, then dedup, then a small model for quality, and last a strong judge on the items that remain. Ordering the steps this way saves money because the costly checks run on fewer items.

## 91: How do you use embeddings to find off-topic examples?

Embed each example and the topic description, then compare the vectors with cosine similarity. Examples far from their topic are likely off target or mislabeled. Review a sample of these outliers, because some of them are valid edge cases.

## 92: What is a canary test for a generation pipeline?

A canary test runs the full pipeline on a small, fixed input and checks the output against expected properties, such as the format, the count and a few known answers. It runs before a large job and after every prompt or model change. It is a cheap way to catch a broken prompt before it wastes a day of generation.

## 93: How do you version a synthetic dataset?

Give each release a version number and store the full pipeline config with it, including the prompts, the model IDs, the filters and the seed sources. When you change any of these, create a new version rather than editing the old files. This lets you explain why a model trained on version 2 behaves differently from one trained on version 1.

## 94: How would you write a small pipeline stage that filters by a judge score?

Read the JSONL file as a stream, send each record to the judge with a concurrency limit, and write the kept records to a new file. Save the score next to each record, so you can change the threshold later without running the judge again. Count the kept and dropped records at the end.

```javascript
import { createReadStream, createWriteStream } from "node:fs";
import { createInterface } from "node:readline";

async function filterByScore(inPath, outPath, scoreFn, minScore) {
  const out = createWriteStream(outPath, { encoding: "utf8" });
  const rl = createInterface({ input: createReadStream(inPath) });
  let kept = 0;
  let dropped = 0;

  for await (const line of rl) {
    const record = JSON.parse(line);
    const score = await scoreFn(record);
    if (score >= minScore) {
      out.write(JSON.stringify({ ...record, score }) + "\n");
      kept++;
    } else {
      dropped++;
    }
  }

  out.end();
  return { kept, dropped };
}
```

## 95: What is a common mistake when using a judge model in a loop?

A common mistake is to score each example in isolation and then choose a threshold by feel. The scores can drift when the judge prompt or model changes. Calibrate the threshold on a labeled set, and rerun the calibration whenever the judge changes.

## 96: What is a sanity check on the teacher's outputs?

Compare a sample of the teacher's answers against a source of truth, such as a document, a test or a human answer. Look for systematic errors, such as wrong dates, invented citations or refusals that should not happen. A small manual audit of about 50 to 100 items finds problems that automated checks miss.

## 97: How do you find and remove low-quality clusters in a dataset?

Cluster the embeddings with a method such as k-means, then read examples from each cluster and check the quality. Clusters full of generic or repeated answers can be removed or regenerated. This works on the whole dataset, so you see patterns that per-item filters miss.

## 98: What is the effect of mixing synthetic and real data?

Mixing usually gives better results than using synthetic data alone, because the real data anchors the model to the true distribution. The right ratio depends on the task, so test a few ratios on a held-out real set. Too much synthetic data can make the model sound like the generator, even when the facts are correct.

## 99: How do you test whether synthetic data really helps a model?

Train two versions of the model, one with the original data and one with the synthetic data added, and compare them on a real held-out test set. Use the same training settings and several random seeds, because small differences can come from noise. A gain on a synthetic eval set alone does not prove the data helps.

## 100: What is an ablation study for synthetic data?

An ablation removes one part of the data or pipeline at a time and measures the effect. For example, you might compare the full set with a version that has no judge filter, or no dedup step. Ablations show which steps earn their cost, and they guide where to spend effort next.

# Advanced Questions (101-150)

## 101: What is model collapse?

Model collapse is a degenerative process where a model trained on data produced by earlier models gradually loses the tails of the original distribution. Rare words, rare facts and unusual styles disappear first, and later generations converge on a narrow, repetitive output. Shumailov and colleagues described the effect in a 2024 Nature paper, showing it in several model types, including language models.

## 102: What causes model collapse in practice?

The main cause is training on generated data without enough real data or enough filtering. Each generation samples the most likely outputs, so the next generation sees a flatter set of examples. Errors also accumulate when each round treats the previous round's mistakes as truth.

## 103: What are the early and late stages of model collapse?

The paper describes an early stage, where the model begins to lose information about rare events, and a late stage, where the output looks quite different from the original data and has little variety. The early stage can be hard to notice because average quality may still look good. Measure tail coverage, not only average scores, to catch it early.

## 104: How can you reduce the risk of model collapse?

Keep a fixed share of real data in every training round, filter generated samples hard, and keep the original real data as an anchor. Track diversity measures each round, and stop if they drop below a set floor. Avoid training a new model only on the output of the previous one.

## 105: Why does sampling at low temperature increase collapse risk?

Low temperature keeps only the most likely tokens, so each generation loses more of the tail. When that output is used as the next training set, the tail shrinks faster. Mixing temperatures or using nucleus sampling with a reasonable top-p can keep more variety, but it also raises the rate of wrong outputs, so the trade-off needs testing.

## 106: How do you detect a loss of diversity in a dataset over several rounds?

Compare each round against the first real dataset using several measures: the distinct n-gram ratio, the spread of embeddings, the share of rare topics, and the length distribution. A falling trend across rounds is the warning sign. Plot these values per round, so the trend is visible.

## 107: What are the license terms to check before using model outputs as training data?

Check the terms of the generator's provider, the terms of the model you train, and any restrictions on the source text used as seeds. Some providers allow you to use outputs for your own products but forbid using them to train a competing model. Others have different rules for commercial and free tiers. Terms change, so record the date and the terms version you checked.

## 108: What does the Anthropic Commercial Terms say about training competing models?

Anthropic's Commercial Terms of Service bar customers from using the Services to build a competing product, and the text specifically includes training competing AI models. The same terms say customers own their outputs, to the extent the law allows. Read the current version of the terms before you start a project, because the clause numbers and wording change over time.

## 109: How do open-weight model licenses affect synthetic data?

Each open-weight model has its own license. Some allow commercial use and training on outputs, and others add conditions such as a limit on the number of users or a rule about using outputs to train other models. Check the license text of the exact model and version you use, not a summary.

## 110: Why is data provenance important for synthetic datasets?

Provenance is the record of where each example came from, including the model, the prompt, the seeds and the filters. Without it, you cannot remove examples that turn out to be copyrighted, unsafe or wrong. Provenance also supports audits, which some customers and regulators now ask for.

## 111: What is the risk of memorized copyrighted text in generated data?

A model can reproduce long passages of text it saw during training, so a generated example may contain copyrighted material word for word. Scan outputs for long exact matches against known sources, and reject examples above a set length of overlap. This is a risk for the data and for the model trained on it.

## 112: How do you design a generation pipeline that is safe against personal data leakage?

Remove personal data from seed sources before generation, using a PII detector and rules for names, emails and phone numbers. Tell the generator not to produce real personal details, and scan outputs for patterns such as email addresses and card numbers. Keep the raw seed data under access control and delete it when it is no longer needed.

## 113: What is membership inference, and why does it matter for synthetic data?

Membership inference is an attack that tries to tell whether a given record was in a model's training data. If a model trained on synthetic data copies some seed records closely, an attacker may detect that those records were used. Testing for near copies of seeds in the outputs is a basic defense.

## 114: How do you evaluate the privacy of a synthetic dataset?

Check how often generated records are close to real records, using distance measures or exact and near match tests. Look for rare seed values that appear unchanged in the output, because those are the easiest to trace. For higher assurance, use differential privacy when you train the model, which limits how much any one record can change the result.

## 115: What is differential privacy, in simple terms?

Differential privacy adds controlled randomness to a computation so that the result changes very little whether or not any single person's record is included. It is applied in training with methods such as DP-SGD. It gives a formal bound on leakage, but it costs some accuracy and needs careful tuning.

## 116: How do you design a pipeline that scales to millions of examples?

Split the job into stages that write to files, such as generate, validate, dedupe, judge and merge. Shard the work by topic or ID, run shards in parallel with a shared rate limit, and make every stage idempotent so reruns are safe. Store intermediate results in a format that can be streamed, like JSONL or Parquet.

## 117: Why should dedup at scale use a probabilistic method?

Exact pairwise comparison grows with the square of the number of records, which is too slow at millions of items. MinHash with locality-sensitive hashing estimates Jaccard similarity with a small signature and groups likely duplicates into buckets. The method trades a small chance of missing a pair for a large saving in time and memory.

## 118: How does MinHash work in outline?

Each text becomes a set of shingles. For each of many hash functions, you keep the smallest hash value over the set, and the list of these minimums is the signature. The fraction of matching positions between two signatures estimates the Jaccard similarity. Locality-sensitive hashing then splits signatures into bands, so only items that share a band are compared.

## 119: What is a semantic duplicate, and how is it different from a lexical duplicate?

A lexical duplicate shares most of its words, while a semantic duplicate has different words but the same meaning. A question asked as "How do I reset my password?" and "What steps reset a password?" is a semantic duplicate. Shingle methods catch lexical duplicates, and embedding methods catch semantic ones, so many pipelines use both.

## 120: How would you build a diversity-aware selection step?

Use a greedy method that picks the next example that is furthest from the ones already chosen, measured by embedding distance, until you reach the target size. This is a form of farthest-point sampling, and it keeps coverage high. Combine it with a quality threshold, so the selected set is both diverse and good.

## 121: How does importance weighting relate to synthetic data?

When the synthetic distribution does not match the real one, you can weight examples so the training loss reflects the target distribution. Weights come from estimates of the density ratio between real and synthetic data. This is useful when the generator over-represents common cases, but the estimates can be noisy, so clip the weights to a safe range.

## 122: What is the cost-quality curve for a judge-filtered dataset?

Plot the quality of the kept set against the number of examples kept, as you move the threshold. The curve shows how much quality you gain for each example you remove. Often a small drop in volume gives a big gain in quality, but past a point the set becomes too small to train on.

## 123: How do you handle conflicting judge scores from two models?

Use a clear rule, such as keeping an example only when both judges pass it, or averaging their scores when the scores are calibrated. Measure how often the two judges disagree, and check those cases by hand. Disagreement often marks the hard examples, and those are the ones you most need to review.

## 124: What is a teacher-student gap, and how do you measure it?

The teacher-student gap is the difference in quality between the teacher's outputs and the student's outputs on a held-out set. A large gap means the student has not learned the teacher's skill yet, and more or better data may help. A tiny gap may mean the eval set is too easy to show a difference.

## 125: What is the role of the generator's prior in synthetic data?

The generator's prior is the set of patterns it learned in pretraining, such as its preferred phrasings, typical topics and common mistakes. Synthetic data carries this prior into the student model. Control it with seeds, personas, constraints and filters, and measure whether the student's style drifts toward the generator's habits.

## 126: How do you build an evaluation set that avoids the generator's blind spots?

Mix sources: real user questions, expert-written cases, and synthetic cases from a different generator model. Include cases the generator is likely to get wrong, and label them with exact methods where possible. Use human review on a sample of every source, so a single generator's bias does not decide the score.

## 127: What is self-consistency in the context of labels?

Self-consistency means asking the model for several answers to the same input and keeping the answer that most of them agree on. It is a way to raise label quality without a stronger model. It works best when answers can be compared exactly, such as a number or a category, and it costs several calls per example.

## 128: What is a weak supervision approach to labeling synthetic data?

Weak supervision combines several noisy labeling sources, such as rules, keyword lists, a small model and a judge, into one label with an estimated accuracy for each source. A model learns how much to trust each source, and the combined label is often better than any single source. It suits large sets where human labels are too costly.

## 129: How do you handle ambiguity in generated questions?

Ambiguous questions produce answers that disagree, which confuses the student model. Ask the generator to write questions with one correct answer, state the context needed, and add a check that asks a judge whether the question is answerable from the context. Drop or fix questions that fail the check.

## 130: How do you test a synthetic data pipeline end to end?

Write tests for each stage with small fixed inputs, check the output shape and the counts, and add a canary run on a sample that you compare with a saved result. Test failure paths too, such as bad JSON, timeouts and empty responses. Run the tests after every prompt or model change, and fail the build when the canary drifts.

## 131: What is prompt drift, and how do you control it?

Prompt drift is when a small edit to a generation prompt changes the output in ways you did not intend, such as a new style or a shift in topics. Keep prompts in version control, review changes with a diff, and run a canary before and after each change. Compare the distributions of key metrics, not only a few examples.

## 132: What is a regression test for synthetic data quality?

It is a test that checks a key property of the dataset against a stored baseline, such as the share of valid records, the diversity score, or the average judge score. If the new run falls below the baseline by a set margin, the pipeline fails. It catches quality drops when a model provider silently updates its model.

## 133: How do you handle a model provider changing its model under you?

Pin a model version where the provider offers one, and record the exact model ID with each batch. If the provider retires the version, rerun a canary on the new model before you generate more data. Keep a copy of the old dataset, so you can compare the two sets and explain differences to the team.

## 134: What is an adversarial generation method?

An adversarial method uses one model to write hard inputs for another model, and then keeps the inputs that make the target fail. This finds weak spots faster than random sampling. It needs a clear failure check and careful review, because the attacker may write inputs that are invalid rather than hard.

## 135: How do you use synthetic data for red teaming?

Ask a model to write prompts that try to make a target model break its rules, such as harmful requests, jailbreaks and misleading questions. Keep the attack set separate from training data, unless you have a clear plan for it. Review the set with safety experts, because the data itself can be sensitive.

## 136: What is curriculum generation?

Curriculum generation creates examples in an order from easy to hard, so the student can build skills step by step. The generator writes a series of tasks with rising difficulty, and the training run uses them in that order. Some studies report gains from ordering, but the effect depends on the task, so test it against random order.

## 137: How do you decide the number of generations to run for a self-training loop?

Run one round, measure the gain on a real held-out set, and then decide if another round helps. Most gains come in the first round, and later rounds carry more risk of drift and collapse. Set a stopping rule based on the held-out score and the diversity measures, not on a fixed number of rounds.

## 138: How would you monitor a synthetic data pipeline in production?

Log counts for each stage, failure reasons, token use, latency and cost, and set alerts for sudden changes. Sample outputs at a fixed rate for human review, and track the judge's score distribution over time. These signals show when a model or prompt change has affected the data.

## 139: What is a good way to store large synthetic datasets?

Use columnar or line-based formats such as Parquet or JSONL, compress them, and partition by version, topic or date. Keep the metadata in a table or in a sidecar file, so you can query it without reading every record. Store the raw model responses too, so you can rerun the filters without paying for generation again.

## 140: How does the choice of tokenizer affect deduplication and length filters?

Token counts differ between tokenizers, so a length limit set in tokens for one model may mean something else for another. Shingle methods depend on how words are split, and so does any regex you use for cleaning. Set limits in characters or in a fixed tokenizer, and state the choice in the dataset card.

## 141: How do you handle very long source documents in a grounded pipeline?

Split the document into chunks with some overlap, generate examples from each chunk, and record the chunk ID in the metadata. Check that the question can be answered from the chunk alone, because a question that needs text from another chunk will confuse the student. Use retrieval to pick chunks when the document is large.

## 142: What is a faithfulness check for grounded answers?

A faithfulness check asks whether each claim in the answer is supported by the source text. A judge model can split the answer into claims and check each one against the source, or a natural language inference model can score each claim. Answers with unsupported claims are dropped or rewritten.

## 143: How do you design a scenario-based synthetic dataset for a security tool?

Start from threat models and real incident reports, write scenario seeds with the attacker's steps and the expected detection, and ask the generator to write logs or messages that match them. Mix normal traffic with attack traffic, and include benign look-alikes. Review the dataset with security staff, and keep it out of public release if it contains exploit details.

## 144: What is the effect of label noise on a student model trained on synthetic data?

Label noise lowers accuracy and makes the model less confident about the right answers. It hurts most when the noise is systematic, because the model learns the wrong pattern. Estimate the noise rate on a labeled sample, and filter or relabel the worst clusters. Some methods can train with noisy labels, but they still need a clean eval set.

## 145: How do you estimate the noise rate of synthetic labels?

Take a random sample, have humans label it, and compare the human labels with the synthetic ones. The disagreement rate is an estimate of noise. Use a larger sample for rare labels, and report a confidence interval, because a small sample can hide a high error rate.

## 146: What is the difference between synthetic data for training and synthetic data for evaluation?

Training data can be noisy, large and varied, because the student model learns the general pattern from many examples. Evaluation data should be small, carefully checked and frozen, because a bad eval answer gives a false reading on every model you test. The standards for eval data are higher, so more human review is worth it.

## 147: How do you choose between generating data with a strong model and using a human-written set?

Compare the cost, the time and the quality for your task. Human sets are slower and costlier, but they are the reference for truth. Strong-model sets are fast and cheap, but they carry the generator's errors and biases. Many teams use humans for the eval set and the seed set, and the model for bulk generation.

## 148: How do you explain to a team that synthetic data is not a shortcut to better models?

Show them the evidence: a comparison of a model trained on real, synthetic and mixed data on a real test set, plus the cost of the pipeline and the review time. Synthetic data can help a lot with coverage and cost, but it needs the same care as real data, and it can hide problems when it is not checked. A short case study usually makes the point better than a general argument.

## 149: Walk through how you would build a synthetic training set for a customer support assistant.

Start with real ticket logs and a list of product documents. Remove personal data, cluster the tickets by intent, and pick seeds for each cluster. Generate grounded question and answer pairs from the docs, add multi-turn conversations with simulated customers, and include refusal and escalation cases. Filter with format checks, dedup, a faithfulness judge and a sample of human review, then mix with real tickets and test on a held-out set of real tickets. Record the provenance, check the vendor terms for the outputs, and rerun the canary whenever the model or the prompts change.

## 150: What would you do if a synthetic dataset improves the eval score but makes real users unhappy?

First, check whether the eval set is too close to the generator's style, because a score can rise on a narrow test while the real behavior gets worse. Compare the model's outputs with real user queries and sample failures from production logs. Then fix the data mix, add real examples for the failing cases, and update the eval set with real cases. Treat the eval score as a signal to check, not as the goal.
