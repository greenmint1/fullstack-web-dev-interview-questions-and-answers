# Hallucination Detection and Mitigation Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 hallucination questions with answers: 50 easy, 50 moderate and 50 advanced. The answers cover why models make things up, how to ground answers in your own data, how to check claims and citations, and how to measure and monitor hallucinations in production.

The examples use JavaScript and Node.js. They describe the Anthropic Citations API and the OWASP LLM Top 10 (2025 edition) where they are relevant. Check the provider docs for exact parameter names before you ship code, since APIs change.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an AI hallucination?](#1-what-is-an-ai-hallucination)
- [2: What is the difference between intrinsic and extrinsic hallucinations?](#2-what-is-the-difference-between-intrinsic-and-extrinsic-hallucinations)
- [3: Why do large language models hallucinate?](#3-why-do-large-language-models-hallucinate)
- [4: Why does a model sound confident when it is wrong?](#4-why-does-a-model-sound-confident-when-it-is-wrong)
- [5: What is the difference between factuality and faithfulness?](#5-what-is-the-difference-between-factuality-and-faithfulness)
- [6: What is grounding in an LLM app?](#6-what-is-grounding-in-an-llm-app)
- [7: What is retrieval-augmented generation and how does it reduce hallucinations?](#7-what-is-retrieval-augmented-generation-and-how-does-it-reduce-hallucinations)
- [8: Can RAG remove hallucinations completely?](#8-can-rag-remove-hallucinations-completely)
- [9: How does temperature affect hallucinations?](#9-how-does-temperature-affect-hallucinations)
- [10: Does a lower temperature always mean fewer hallucinations?](#10-does-a-lower-temperature-always-mean-fewer-hallucinations)
- [11: What is a knowledge cutoff and how does it cause wrong answers?](#11-what-is-a-knowledge-cutoff-and-how-does-it-cause-wrong-answers)
- [12: Why do models make up citations and URLs?](#12-why-do-models-make-up-citations-and-urls)
- [13: What is package hallucination?](#13-what-is-package-hallucination)
- [14: How do you check that a package name suggested by an LLM is real?](#14-how-do-you-check-that-a-package-name-suggested-by-an-llm-is-real)
- [15: How can you make a model admit that it does not know?](#15-how-can-you-make-a-model-admit-that-it-does-not-know)
- [16: What is a system prompt and how can it reduce hallucinations?](#16-what-is-a-system-prompt-and-how-can-it-reduce-hallucinations)
- [17: What is a citation in an LLM answer and why does it help?](#17-what-is-a-citation-in-an-llm-answer-and-why-does-it-help)
- [18: Why should you not trust a citation just because it has the right format?](#18-why-should-you-not-trust-a-citation-just-because-it-has-the-right-format)
- [19: What is abstention and why does it matter?](#19-what-is-abstention-and-why-does-it-matter)
- [20: What is the difference between a hallucination and a bug?](#20-what-is-the-difference-between-a-hallucination-and-a-bug)
- [21: How do you measure the hallucination rate of a product?](#21-how-do-you-measure-the-hallucination-rate-of-a-product)
- [22: What is a golden dataset?](#22-what-is-a-golden-dataset)
- [23: What is a human-in-the-loop review step?](#23-what-is-a-human-in-the-loop-review-step)
- [24: What is an output disclaimer and when is it not enough?](#24-what-is-an-output-disclaimer-and-when-is-it-not-enough)
- [25: Can a model hallucinate when the right answer is in its context?](#25-can-a-model-hallucinate-when-the-right-answer-is-in-its-context)
- [26: How does a tool call reduce hallucinations?](#26-how-does-a-tool-call-reduce-hallucinations)
- [27: Give an example of a tool that prevents arithmetic hallucinations.](#27-give-an-example-of-a-tool-that-prevents-arithmetic-hallucinations)
- [28: What is structured output and how does it help with hallucinations?](#28-what-is-structured-output-and-how-does-it-help-with-hallucinations)
- [29: Does JSON mode guarantee that the answer is true?](#29-does-json-mode-guarantee-that-the-answer-is-true)
- [30: Can few-shot examples reduce hallucinations?](#30-can-few-shot-examples-reduce-hallucinations)
- [31: What are logprobs and how can they help detect uncertainty?](#31-what-are-logprobs-and-how-can-they-help-detect-uncertainty)
- [32: Do all LLM APIs expose token probabilities?](#32-do-all-llm-apis-expose-token-probabilities)
- [33: What is a fact check step in an LLM pipeline?](#33-what-is-a-fact-check-step-in-an-llm-pipeline)
- [34: What is sycophancy and how does it relate to hallucinations?](#34-what-is-sycophancy-and-how-does-it-relate-to-hallucinations)
- [35: How is a hallucination in an image different from one in text?](#35-how-is-a-hallucination-in-an-image-different-from-one-in-text)
- [36: What is object hallucination in vision-language models?](#36-what-is-object-hallucination-in-vision-language-models)
- [37: Why do models get dates and version numbers wrong?](#37-why-do-models-get-dates-and-version-numbers-wrong)
- [38: How can you keep answers about your own product accurate?](#38-how-can-you-keep-answers-about-your-own-product-accurate)
- [39: What is the stale data problem?](#39-what-is-the-stale-data-problem)
- [40: What is a retrieval miss?](#40-what-is-a-retrieval-miss)
- [41: How do you tell a retrieval miss from a generation error?](#41-how-do-you-tell-a-retrieval-miss-from-a-generation-error)
- [42: What is a hallucinated tool result?](#42-what-is-a-hallucinated-tool-result)
- [43: What should the app do when a user asks about something not in the docs?](#43-what-should-the-app-do-when-a-user-asks-about-something-not-in-the-docs)
- [44: Why is it risky to answer legal or medical questions without sources?](#44-why-is-it-risky-to-answer-legal-or-medical-questions-without-sources)
- [45: Why is a confidence score hard to trust?](#45-why-is-a-confidence-score-hard-to-trust)
- [46: How do you test an app for hallucinations before a release?](#46-how-do-you-test-an-app-for-hallucinations-before-a-release)
- [47: What are common hallucination patterns in generated code?](#47-what-are-common-hallucination-patterns-in-generated-code)
- [48: How do you handle a hallucinated API method in generated code?](#48-how-do-you-handle-a-hallucinated-api-method-in-generated-code)
- [49: What is a canary question?](#49-what-is-a-canary-question)
- [50: What is the first step to reduce hallucinations in a new project?](#50-what-is-the-first-step-to-reduce-hallucinations-in-a-new-project)

### Moderate Questions (51-100)

- [51: How do you design a RAG pipeline that limits hallucinations?](#51-how-do-you-design-a-rag-pipeline-that-limits-hallucinations)
- [52: How does chunk size affect faithfulness?](#52-how-does-chunk-size-affect-faithfulness)
- [53: What is hybrid search and why does it help with hallucinations?](#53-what-is-hybrid-search-and-why-does-it-help-with-hallucinations)
- [54: What is a reranker?](#54-what-is-a-reranker)
- [55: How do you set a relevance threshold for retrieved chunks?](#55-how-do-you-set-a-relevance-threshold-for-retrieved-chunks)
- [56: How do you ask a model to answer only from the provided context?](#56-how-do-you-ask-a-model-to-answer-only-from-the-provided-context)
- [57: How do you make the model cite the source for each claim?](#57-how-do-you-make-the-model-cite-the-source-for-each-claim)
- [58: How do you use the Anthropic Citations API in Node.js?](#58-how-do-you-use-the-anthropic-citations-api-in-nodejs)
- [59: How do you check that a quoted snippet really appears in the source?](#59-how-do-you-check-that-a-quoted-snippet-really-appears-in-the-source)
- [60: How do you normalize text before you compare quotes?](#60-how-do-you-normalize-text-before-you-compare-quotes)
- [61: What is claim extraction and why do verifiers use it?](#61-what-is-claim-extraction-and-why-do-verifiers-use-it)
- [62: How does an LLM judge check faithfulness?](#62-how-does-an-llm-judge-check-faithfulness)
- [63: What are the pitfalls of using an LLM as a judge?](#63-what-are-the-pitfalls-of-using-an-llm-as-a-judge)
- [64: What is an NLI model and how can it check entailment?](#64-what-is-an-nli-model-and-how-can-it-check-entailment)
- [65: What is RAGAS and which metrics does it provide?](#65-what-is-ragas-and-which-metrics-does-it-provide)
- [66: What does the faithfulness metric in RAGAS measure?](#66-what-does-the-faithfulness-metric-in-ragas-measure)
- [67: What is SelfCheckGPT?](#67-what-is-selfcheckgpt)
- [68: What is self-consistency and how do you use it?](#68-what-is-self-consistency-and-how-do-you-use-it)
- [69: What is Chain-of-Verification?](#69-what-is-chain-of-verification)
- [70: How do you use a second model to check the first one?](#70-how-do-you-use-a-second-model-to-check-the-first-one)
- [71: How do you handle conflicting documents in the context?](#71-how-do-you-handle-conflicting-documents-in-the-context)
- [72: How do you add an "I do not know" fallback in a Node.js app?](#72-how-do-you-add-an-i-do-not-know-fallback-in-a-nodejs-app)
- [73: How do you validate LLM output with a schema before showing it?](#73-how-do-you-validate-llm-output-with-a-schema-before-showing-it)
- [74: How do you check that a URL in an answer is real?](#74-how-do-you-check-that-a-url-in-an-answer-is-real)
- [75: How do you build a regression test suite for hallucinations?](#75-how-do-you-build-a-regression-test-suite-for-hallucinations)
- [76: What is the difference between a groundedness check and an answer relevance check?](#76-what-is-the-difference-between-a-groundedness-check-and-an-answer-relevance-check)
- [77: How do you handle questions with a false premise?](#77-how-do-you-handle-questions-with-a-false-premise)
- [78: What is a prompt injection and how does it cause hallucinated output?](#78-what-is-a-prompt-injection-and-how-does-it-cause-hallucinated-output)
- [79: How do you reduce hallucinations when the user asks for a long report?](#79-how-do-you-reduce-hallucinations-when-the-user-asks-for-a-long-report)
- [80: How does the context window size affect hallucinations?](#80-how-does-the-context-window-size-affect-hallucinations)
- [81: What is the lost in the middle effect?](#81-what-is-the-lost-in-the-middle-effect)
- [82: How do you keep a RAG answer consistent with the version of the docs the user is on?](#82-how-do-you-keep-a-rag-answer-consistent-with-the-version-of-the-docs-the-user-is-on)
- [83: How do you evaluate hallucinations in a streaming response?](#83-how-do-you-evaluate-hallucinations-in-a-streaming-response)
- [84: What is a hallucination budget?](#84-what-is-a-hallucination-budget)
- [85: How do you monitor hallucinations in production?](#85-how-do-you-monitor-hallucinations-in-production)
- [86: What user feedback signals help find hallucinations?](#86-what-user-feedback-signals-help-find-hallucinations)
- [87: How do you use citations to help users check the answer?](#87-how-do-you-use-citations-to-help-users-check-the-answer)
- [88: What is the risk of showing citations that do not support the claim?](#88-what-is-the-risk-of-showing-citations-that-do-not-support-the-claim)
- [89: How do you evaluate a retrieval step on its own?](#89-how-do-you-evaluate-a-retrieval-step-on-its-own)
- [90: What is a generation-only evaluation and when do you use it?](#90-what-is-a-generation-only-evaluation-and-when-do-you-use-it)
- [91: How do you handle the answer when the sources disagree with the model's general knowledge?](#91-how-do-you-handle-the-answer-when-the-sources-disagree-with-the-models-general-knowledge)
- [92: What is a hallucination in a summary, and how do you check it?](#92-what-is-a-hallucination-in-a-summary-and-how-do-you-check-it)
- [93: How do you check a translation for added or lost facts?](#93-how-do-you-check-a-translation-for-added-or-lost-facts)
- [94: How do you test for hallucinations in a chatbot with memory?](#94-how-do-you-test-for-hallucinations-in-a-chatbot-with-memory)
- [95: How does an agent use tool outputs to avoid made-up answers?](#95-how-does-an-agent-use-tool-outputs-to-avoid-made-up-answers)
- [96: What is a verifier agent?](#96-what-is-a-verifier-agent)
- [97: How do you choose between a fine-tuned model and RAG for factual answers?](#97-how-do-you-choose-between-a-fine-tuned-model-and-rag-for-factual-answers)
- [98: Does fine-tuning reduce hallucinations?](#98-does-fine-tuning-reduce-hallucinations)
- [99: How do you use a knowledge graph to reduce hallucinations?](#99-how-do-you-use-a-knowledge-graph-to-reduce-hallucinations)
- [100: What metrics should a team track for hallucinations in one place?](#100-what-metrics-should-a-team-track-for-hallucinations-in-one-place)

### Advanced Questions (101-150)

- [101: Why is hallucination hard to eliminate in principle?](#101-why-is-hallucination-hard-to-eliminate-in-principle)
- [102: How do you detect a hallucination without a reference source?](#102-how-do-you-detect-a-hallucination-without-a-reference-source)
- [103: What is the trade-off between recall and precision in a claim checker?](#103-what-is-the-trade-off-between-recall-and-precision-in-a-claim-checker)
- [104: How do you design a fallback when the verifier rejects the answer?](#104-how-do-you-design-a-fallback-when-the-verifier-rejects-the-answer)
- [105: How do you handle partial support, where a claim is only half true?](#105-how-do-you-handle-partial-support-where-a-claim-is-only-half-true)
- [106: How does constrained decoding help reduce hallucinated values?](#106-how-does-constrained-decoding-help-reduce-hallucinated-values)
- [107: How do you prevent a model from inventing a database ID or record?](#107-how-do-you-prevent-a-model-from-inventing-a-database-id-or-record)
- [108: What is an entailment-based verifier and how do you build one?](#108-what-is-an-entailment-based-verifier-and-how-do-you-build-one)
- [109: How do you handle multi-hop questions where no single passage has the answer?](#109-how-do-you-handle-multi-hop-questions-where-no-single-passage-has-the-answer)
- [110: How do you prevent error propagation in multi-step agents?](#110-how-do-you-prevent-error-propagation-in-multi-step-agents)
- [111: What is the difference between calibration and accuracy in a hallucination context?](#111-what-is-the-difference-between-calibration-and-accuracy-in-a-hallucination-context)
- [112: How do you measure calibration for an LLM answer?](#112-how-do-you-measure-calibration-for-an-llm-answer)
- [113: How does an abstention threshold affect coverage?](#113-how-does-an-abstention-threshold-affect-coverage)
- [114: How do you evaluate a long-form answer with many claims?](#114-how-do-you-evaluate-a-long-form-answer-with-many-claims)
- [115: What are the risks of using the same model to generate and to judge the answer?](#115-what-are-the-risks-of-using-the-same-model-to-generate-and-to-judge-the-answer)
- [116: How do you tune a verifier prompt without overfitting?](#116-how-do-you-tune-a-verifier-prompt-without-overfitting)
- [117: How do you handle hallucinations in numeric reasoning?](#117-how-do-you-handle-hallucinations-in-numeric-reasoning)
- [118: What causes citation drift in long conversations?](#118-what-causes-citation-drift-in-long-conversations)
- [119: How do you design the data model for source attribution?](#119-how-do-you-design-the-data-model-for-source-attribution)
- [120: How do you keep citations valid when the source document is updated?](#120-how-do-you-keep-citations-valid-when-the-source-document-is-updated)
- [121: How do you design a safe refusal policy for high-risk topics?](#121-how-do-you-design-a-safe-refusal-policy-for-high-risk-topics)
- [122: How do you test for hallucinations under adversarial inputs?](#122-how-do-you-test-for-hallucinations-under-adversarial-inputs)
- [123: What is a red team exercise for hallucinations?](#123-what-is-a-red-team-exercise-for-hallucinations)
- [124: How do you handle a model update that changes the hallucination rate?](#124-how-do-you-handle-a-model-update-that-changes-the-hallucination-rate)
- [125: What is an evaluation harness and what should it include?](#125-what-is-an-evaluation-harness-and-what-should-it-include)
- [126: How do you keep an evaluation test set from going stale?](#126-how-do-you-keep-an-evaluation-test-set-from-going-stale)
- [127: How do you handle hallucinations in multi-turn conversations where the user corrects the model?](#127-how-do-you-handle-hallucinations-in-multi-turn-conversations-where-the-user-corrects-the-model)
- [128: How does retrieval-augmented generation interact with the model's parametric knowledge?](#128-how-does-retrieval-augmented-generation-interact-with-the-models-parametric-knowledge)
- [129: What is a counterfactual test for RAG faithfulness?](#129-what-is-a-counterfactual-test-for-rag-faithfulness)
- [130: How do you handle hallucinations in code generation for a private API?](#130-how-do-you-handle-hallucinations-in-code-generation-for-a-private-api)
- [131: How do you check generated SQL for hallucinated tables or columns?](#131-how-do-you-check-generated-sql-for-hallucinated-tables-or-columns)
- [132: What is grounded generation with structured sources, such as tables?](#132-what-is-grounded-generation-with-structured-sources-such-as-tables)
- [133: How do you verify an answer that depends on the current time?](#133-how-do-you-verify-an-answer-that-depends-on-the-current-time)
- [134: How does caching affect hallucination control?](#134-how-does-caching-affect-hallucination-control)
- [135: What is provenance and why does it matter for hallucination debugging?](#135-what-is-provenance-and-why-does-it-matter-for-hallucination-debugging)
- [136: How do you reduce hallucinations in an agent that writes to external systems?](#136-how-do-you-reduce-hallucinations-in-an-agent-that-writes-to-external-systems)
- [137: How do you estimate the cost of a full verification pipeline?](#137-how-do-you-estimate-the-cost-of-a-full-verification-pipeline)
- [138: How do you reduce latency in a verification pipeline?](#138-how-do-you-reduce-latency-in-a-verification-pipeline)
- [139: How do you design an escalation path to human review?](#139-how-do-you-design-an-escalation-path-to-human-review)
- [140: What is a hallucination in a retrieval-augmented system that uses a reranker trained on click data?](#140-what-is-a-hallucination-in-a-retrieval-augmented-system-that-uses-a-reranker-trained-on-click-data)
- [141: How do you handle hallucinations caused by ambiguous user questions?](#141-how-do-you-handle-hallucinations-caused-by-ambiguous-user-questions)
- [142: How do you test a system against outdated models of the world, such as old product names?](#142-how-do-you-test-a-system-against-outdated-models-of-the-world-such-as-old-product-names)
- [143: What is the role of prompt versioning in hallucination control?](#143-what-is-the-role-of-prompt-versioning-in-hallucination-control)
- [144: How do you keep the system from answering with partial sources when a source service is down?](#144-how-do-you-keep-the-system-from-answering-with-partial-sources-when-a-source-service-is-down)
- [145: How do you measure the cost of a hallucination to the business?](#145-how-do-you-measure-the-cost-of-a-hallucination-to-the-business)
- [146: How do you explain hallucination risk to non-technical stakeholders?](#146-how-do-you-explain-hallucination-risk-to-non-technical-stakeholders)
- [147: What are the security risks of a verifier that fetches web pages?](#147-what-are-the-security-risks-of-a-verifier-that-fetches-web-pages)
- [148: How do you handle hallucinations when the sources themselves are generated by a model?](#148-how-do-you-handle-hallucinations-when-the-sources-themselves-are-generated-by-a-model)
- [149: How would you design a hallucination control plan for a new customer support bot?](#149-how-would-you-design-a-hallucination-control-plan-for-a-new-customer-support-bot)
- [150: What trade-offs would you explain to a team choosing between a strict and a lenient hallucination policy?](#150-what-trade-offs-would-you-explain-to-a-team-choosing-between-a-strict-and-a-lenient-hallucination-policy)

---

# Easy Questions (1-50)

## 1: What is an AI hallucination?

A hallucination is an output from a language model that sounds fluent and confident but is false, made up, or not supported by the input or by real facts. The model may invent a person, a function, a court case, a URL or a number. The word is used loosely, but the core problem is the same: the text looks right, and nothing in the output tells you it is wrong.

## 2: What is the difference between intrinsic and extrinsic hallucinations?

An intrinsic hallucination contradicts the source text that the model was given. For example, the document says the refund window is 30 days and the model says 14 days. An extrinsic hallucination adds information that the source does not contain and that cannot be checked from it, such as a made-up statistic. Intrinsic errors are easier to catch because you can compare the answer with the source. Extrinsic errors need a reference you trust.

## 3: Why do large language models hallucinate?

A language model is trained to predict the next token that is likely given the text so far. It learns patterns of language, not a database of verified facts. When it has weak or no knowledge of a topic, it still has to produce a plausible next token, so it writes something that fits the pattern. Gaps in training data, out of date data, and the way the model is sampled all add to the problem.

## 4: Why does a model sound confident when it is wrong?

Training rewards fluent, complete answers, and the model's writing style does not change based on whether it knows the fact. Confident wording is a property of the text, not a sign of accuracy. Many models are also tuned to be helpful, so they rarely say "I do not know" unless they are asked to or trained to do so. You should not use the tone of an answer as a signal of correctness.

## 5: What is the difference between factuality and faithfulness?

Factuality asks whether a claim is true in the real world. Faithfulness asks whether the claim is supported by the source the model was given, such as retrieved documents. An answer can be faithful and still wrong if the source is wrong. It can be factual and still unfaithful if it uses a true fact that the source does not mention. Retrieval systems mostly aim for faithfulness, and general chat use cares more about factuality.

## 6: What is grounding in an LLM app?

Grounding means tying the model's answer to a specific source of truth that you provide, such as your product docs, a database row, or search results. The prompt tells the model to use only that source, and the app can check the answer against it. Grounding does not make the model perfect, but it gives you something to compare against.

## 7: What is retrieval-augmented generation and how does it reduce hallucinations?

Retrieval-augmented generation (RAG) first searches a document store for passages related to the user's question, then puts those passages into the prompt. The model answers using that context. This reduces hallucinations because the model has the facts in front of it instead of relying on memory. It does not stop the model from ignoring the passages, misreading them, or mixing them up.

## 8: Can RAG remove hallucinations completely?

No. RAG can miss the right passage, return an outdated passage, or return a passage that is related but does not answer the question. The model can still ignore the context or add its own facts. RAG lowers the rate of hallucinations, and you still need checks on the answer itself, such as citation checks and tests with known questions.

## 9: How does temperature affect hallucinations?

Temperature controls how random the sampling is. A higher temperature picks less likely tokens more often, which can add made-up details and makes outputs vary more between runs. A lower temperature makes the output more predictable, which usually lowers the rate of invented details in factual tasks. Temperature does not fix missing knowledge, so it is one small setting among several.

## 10: Does a lower temperature always mean fewer hallucinations?

No. A low temperature makes the model repeat its most likely answer, and that answer can still be wrong. It also makes the model more likely to repeat the same mistake every time. Lower temperature helps with consistency, but you still need evidence that the answer is right. Test the setting on your own question set instead of assuming a benefit.

## 11: What is a knowledge cutoff and how does it cause wrong answers?

A knowledge cutoff is the date after which the model's training data does not include new information. If you ask about an event, a price, or a library version released after that date, the model may guess or describe an old state as if it were current. The fix is to give the model current data in the prompt, usually with RAG or a tool call, and to tell users when the answer depends on dates.

## 12: Why do models make up citations and URLs?

A citation looks like a common pattern: an author name, a year, a title, and a link. The model can write that pattern without having the real paper or page. The output has the right shape, so it looks real. Never trust a citation or a URL only because it is well formatted. Check it against a source you retrieved or against the live site.

## 13: What is package hallucination?

Package hallucination happens when a model suggests a library or package name that does not exist. The code that uses the name looks fine, but the install step fails or, worse, installs a package that someone else registered under the same name. It is a form of hallucination with a security risk, because attackers can publish packages under names that models often invent.

## 14: How do you check that a package name suggested by an LLM is real?

Look the name up in the registry before you install it. On npm, a request to the registry URL for the package name returns a 200 status when the package exists and 404 when it does not. Also check the download count, the publish date, the repository link, and the maintainer. A package that exists is not automatically safe, so the check is a first filter only.

```javascript
async function npmPackageExists(name) {
  const res = await fetch(
    `https://registry.npmjs.org/${encodeURIComponent(name)}`,
  );
  return res.status === 200;
}

console.log(await npmPackageExists("left-pad")); // true
console.log(await npmPackageExists("no-such-package-xyz-123")); // false
```

## 15: How can you make a model admit that it does not know?

Tell the model in the system prompt that it may say "I do not know" when the context does not contain the answer, and give it a short exact phrase to use. Then test it with questions that have no answer in the context. Models rarely abstain on their own, so you usually need both an instruction and a test that checks it.

## 16: What is a system prompt and how can it reduce hallucinations?

The system prompt is the instruction block that sets the model's role and rules before the user message. You can use it to say which sources are allowed, that answers must be based on those sources, what to do when the sources are missing, and how to format citations. A clear system prompt does not prevent hallucinations, but it makes the expected behavior explicit, and it gives you a baseline you can test.

## 17: What is a citation in an LLM answer and why does it help?

A citation links a claim in the answer to the source that supports it, such as a document ID, a passage, or a page number. It helps users check the claim quickly, and it helps your system check the claim automatically. Citations do not prove that the claim is correct, but a citation that points to a real passage that says the same thing is a strong signal.

## 18: Why should you not trust a citation just because it has the right format?

A citation can have the right format and still point to the wrong passage, or to a passage that does not support the claim. The model may also cite a document ID that does not exist. You should check that the cited ID exists, that the quoted text appears in that source, and that the source supports the claim. Format checks are only the first step.

## 19: What is abstention and why does it matter?

Abstention means the system declines to answer, or says that the answer is not known, instead of guessing. It matters because a wrong answer is often worse than no answer in products that users rely on, such as support, finance or medical tools. Good abstention depends on clear rules for when the sources are not enough.

## 20: What is the difference between a hallucination and a bug?

A bug is a defect in the code, such as a wrong variable or a broken parser. A hallucination is a model output that is wrong, even if your code works perfectly. Your code can be correct and the answer can still be false. That is why you test the answers and not only the code that calls the model.

## 21: How do you measure the hallucination rate of a product?

Build a set of questions with known correct answers or known sources, run the app on them, and check each answer for errors. Count the share of answers with at least one wrong claim, and keep the count per question type. The rate depends on the test set, so keep the set realistic and update it as the product changes. Manual review is still needed for hard cases.

## 22: What is a golden dataset?

A golden dataset is a set of inputs with verified expected outputs or verified sources. Teams use it to test changes to prompts, models, and retrieval. When you change something, you run the dataset again and compare the results. A golden dataset should be reviewed by a person who knows the domain, and it should grow when new failures appear.

## 23: What is a human-in-the-loop review step?

A human-in-the-loop step sends some answers to a person before they reach the user, or after the answer is shown, for review. It is useful for high-risk answers, for new types of questions, and for samples that the automatic checks flag. The reviewer needs clear guidelines and enough time, or the review becomes a rubber stamp.

## 24: What is an output disclaimer and when is it not enough?

A disclaimer is a note that says the answer may be wrong and should be checked. It sets user expectations, but it does not stop wrong answers from being shown. It is not enough when the answer triggers an action, like a payment, a refund, or a legal filing, or when users are likely to trust the answer without reading the disclaimer. Use checks and limits in addition to disclaimers.

## 25: Can a model hallucinate when the right answer is in its context?

Yes. A model can mix up two similar items, pick the wrong number from a table, merge two passages, or ignore a sentence in a long context. This is still a hallucination, because the claim is not supported by the source. It is one of the more common errors in RAG apps, and it is why you check the answer against the source and not only the retrieved text.

## 26: How does a tool call reduce hallucinations?

A tool call lets the model ask your code for a fact instead of producing it from memory. For example, the model can call a function that reads an order status from your database. The model then writes the answer using the returned value. The tool is the source of truth, so the model's job is smaller and easier to check. You still need to handle tool errors, because the model may ignore them.

## 27: Give an example of a tool that prevents arithmetic hallucinations.

A calculator tool is the usual example. Models can get long sums or percentages wrong when they write the number directly. With a tool, the model sends the expression and gets the result from code. Here is a simple version in Node.js:

```javascript
function calculate(expression) {
  // Only allow digits, spaces and basic operators.
  if (!/^[\d\s+\-*/().]+$/.test(expression)) {
    throw new Error("Unsupported expression");
  }
  return Function(`"use strict"; return (${expression});`)();
}

console.log(calculate("(1200 * 0.15) + 49.99")); // 229.99
```

In production, use a real expression parser instead of `Function`, since even a filtered string is risky to run.

## 28: What is structured output and how does it help with hallucinations?

Structured output means you ask the model to return data in a fixed shape, such as JSON that matches a schema. It helps because you can validate the fields, reject missing values, and force the model to fill a field like "source_id" or "found: false". It does not prove the values are correct. It makes the output easier to check and easier to route to other steps.

## 29: Does JSON mode guarantee that the answer is true?

No. JSON mode, or a schema-constrained output, makes sure the output parses and has the right fields. The values inside those fields can still be wrong. A model can return valid JSON with a made-up price or a wrong date. Validation of shape is necessary, but you also need checks on content.

## 30: Can few-shot examples reduce hallucinations?

They can help a little. Examples show the model the expected format, the expected level of detail, and an example of saying "not found" when the source has no answer. They do not add new knowledge. Use examples that include a refusal case, or the model may learn to always give an answer.

## 31: What are logprobs and how can they help detect uncertainty?

Logprobs are the log of the probability that the model assigned to each token it generated. Low probabilities on key tokens, such as a number or a name, can be a sign that the model was unsure. They are a rough signal, not a truth check, because a model can be confident and wrong. Some APIs expose logprobs and others do not, so check the docs for the model you use.

## 32: Do all LLM APIs expose token probabilities?

No. Some APIs return token logprobs as an option, and others do not return them at all. Even when they are available, the set of tokens and the format can differ between providers and models. If your design depends on logprobs, test the signal with your own data and keep a fallback for providers that do not give them.

## 33: What is a fact check step in an LLM pipeline?

A fact check step takes the claims in an answer and checks each one against a source or a trusted database. The check can be a lookup, a search, a second model, or a human. A fact check step is slower and costs more than a single generation, so teams usually run it on high-risk answers or on a sample of traffic.

## 34: What is sycophancy and how does it relate to hallucinations?

Sycophancy is when a model agrees with the user even when the user is wrong. If a user says "this function returns a promise, right?" and the function does not, a sycophantic model may agree. This produces a false answer that the user wanted to hear. It is a related problem, because both come from the model trying to please the reader. Test with questions where the user states a false premise.

## 35: How is a hallucination in an image different from one in text?

In text, a hallucination is a false claim. In an image, it is usually a made-up detail, such as a label that is not in the picture or a number that cannot be read. The model may describe something that is not there, or it may read text wrongly. Checks differ too: for images, you often compare the answer to a bounding box, an OCR result, or a human label.

## 36: What is object hallucination in vision-language models?

Object hallucination happens when a vision-language model says an object is in an image when it is not, or it misses an object that is there. A common example is a model that describes a kitchen with a refrigerator because kitchens often have one. Testing uses images with labeled objects, and you measure how often the model reports objects that the labels do not contain.

## 37: Why do models get dates and version numbers wrong?

Dates and version numbers are common in training text, but they are easy to mix up. Models often blend a version from one release with the feature list from another. Dates are also tied to the knowledge cutoff, so recent versions are often missing or wrong. For these, use a tool or a source file that has the current values, and do not let the model write them from memory.

## 38: How can you keep answers about your own product accurate?

Put the product docs into a retrieval index, keep them versioned, and give the model the relevant sections for each question. Tell the model to answer only from those sections and to say when the docs do not cover the question. Keep the index updated when the product changes, and test common questions after each update.

## 39: What is the stale data problem?

Stale data means the answer is based on a source that was true at one time but is not true now. A knowledge base article about a price or a policy may be old, and the model repeats it with confidence. The model is not making the error up. It is repeating a wrong source, so the fix is in the content pipeline: date stamps, review dates, and removal of old pages.

## 40: What is a retrieval miss?

A retrieval miss happens when the search step does not return the passage that answers the question. The model then either says it does not know, or it guesses. Retrieval misses look like hallucinations from the outside, so you need to log what was retrieved for each question. Without those logs, you cannot tell which part of the system failed.

## 41: How do you tell a retrieval miss from a generation error?

Check the retrieved passages first. If the correct passage was not in the top results, it is a retrieval miss. If the correct passage was in the context and the answer still got it wrong, it is a generation error. Keep a test set with known relevant passages so you can measure both steps separately.

## 42: What is a hallucinated tool result?

A hallucinated tool result happens when an agent says a tool returned something that the tool did not return. For example, the agent says "the order shipped on Monday" when the tool call failed or returned no date. This is risky because the agent reports the result as if it came from a system. Log the raw tool output and compare it with the final answer.

## 43: What should the app do when a user asks about something not in the docs?

It should say that the docs do not cover the question, and it can point to a support contact or a related page. It should not guess an answer. The system prompt and the retrieval step both need to support this. Test with a set of questions that have no answer, and count how often the app guesses instead of saying it does not know.

## 44: Why is it risky to answer legal or medical questions without sources?

A confident wrong answer in these areas can cause real harm, such as a wrong dosage or a wrong legal deadline. Users may not check the answer, and they may act on it. Sources let the user verify the answer, and a human expert review is often needed. Many teams limit these areas to answers that quote approved content.

## 45: Why is a confidence score hard to trust?

A confidence score from a model is often a guess about the wording, not a measure of how likely the answer is to be right. Models can be confident and wrong, and they can be unsure and right. If you show a confidence score, test whether it matches the real error rate on your data. Otherwise it can mislead users.

## 46: How do you test an app for hallucinations before a release?

Build a test set with questions, expected sources, and expected facts. Include questions that have no answer in the sources, questions with false premises, and questions about recent changes. Run the app on the set, check each answer, and set a threshold for the release. Repeat the test after each prompt or model change.

## 47: What are common hallucination patterns in generated code?

Common patterns include calling methods that do not exist on a library, using options that were removed in a newer version, importing a package that is not installed, and inventing function signatures. The code often looks plausible and may pass a quick read. Running the code, running a linter, and checking the official docs catch most of these.

## 48: How do you handle a hallucinated API method in generated code?

First, run the code or the type checker so the error shows up. Then check the library's docs or source for the right method name and version. If the method does not exist, fix the call and add a test that covers it. For projects that use the same library often, add the docs or type definitions to the prompt, so the model sees the real API.

## 49: What is a canary question?

A canary question is a question with a known answer that you ask the system on a regular basis, for example every hour in production. If the answer changes in a way you did not expect, you get an alert. Canary questions help you spot changes in the model, the prompt, or the retrieval index. They are a cheap way to catch regressions.

## 50: What is the first step to reduce hallucinations in a new project?

Start by deciding what the app is allowed to answer and from which sources. Then ground the answers in those sources, ask the model to cite them, and say so when the sources do not cover the question. Build a small test set before you tune anything, because without one you cannot tell whether a change helped.

# Moderate Questions (51-100)

## 51: How do you design a RAG pipeline that limits hallucinations?

Split the flow into clear steps: clean and chunk the documents, index them with metadata such as source, version, and date, retrieve candidates, rerank them, filter out weak matches, and then generate an answer with citations. Each step can fail, so log the output of each one. Add a path for "no good source found" so the model does not answer without evidence.

## 52: How does chunk size affect faithfulness?

Small chunks give precise matches but can cut a sentence or a table in half, so the model gets an incomplete picture. Large chunks give more context but add noise, and the model may mix facts from different parts. Test a few sizes on your own questions and measure faithfulness and answer quality for each. Overlapping chunks can help keep related sentences together.

## 53: What is hybrid search and why does it help with hallucinations?

Hybrid search combines keyword search, such as BM25, with vector search based on embeddings. Keyword search finds exact terms like product codes, error names and version numbers. Vector search finds passages with the same meaning but different words. Together they reduce retrieval misses, which means the model has the right passage more often.

## 54: What is a reranker?

A reranker is a model that scores each retrieved passage against the query more carefully than the first search did. The first search is fast but rough, and the reranker sorts the top candidates by relevance. Better ordering means the best passages reach the prompt. Rerankers add latency and cost, so measure whether the gain is worth it.

## 55: How do you set a relevance threshold for retrieved chunks?

Take the scores from your search or reranker and find a cut-off point using labeled examples. Passages below the cut-off are dropped, and if nothing is left, the app says it does not know. Pick the value with a test set that has relevant and irrelevant passages, because scores differ between embedding models and between query types.

## 56: How do you ask a model to answer only from the provided context?

Put the context in a clearly marked block, say that only that block may be used, and say what to do when the answer is missing. Give the exact phrase to use for a missing answer. Keep user input separate from the context so it cannot change the rules. Then test with questions that are not in the context to check the behavior.

```javascript
const system = [
  "Answer only from the sources in the <sources> block.",
  "If the sources do not contain the answer, reply exactly: NOT_FOUND.",
  "Cite the source id in square brackets after each claim, such as [doc-12].",
].join("\n");

function buildPrompt(question, passages) {
  const sources = passages
    .map((p) => `<source id="${p.id}">\n${p.text}\n</source>`)
    .join("\n");
  return `<sources>\n${sources}\n</sources>\n\nQuestion: ${question}`;
}
```

## 57: How do you make the model cite the source for each claim?

Give each passage a short ID in the prompt, and ask the model to put that ID after each claim. Then parse the answer and check that every cited ID exists in the retrieved set. Claims without a citation can be flagged or removed. Asking for a citation after every sentence is clear to the model, but it is still checked in code.

## 58: How do you use the Anthropic Citations API in Node.js?

You send your sources as document blocks with `citations: { enabled: true }`, and the response comes back with text blocks that carry citation objects. Each citation points to the cited text and the document index. The example below uses the official SDK. Check the current model name and the field names in the Anthropic docs before you ship it.

```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: process.env.MODEL_ID, // set to a current model name
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "document",
          source: {
            type: "text",
            media_type: "text/plain",
            data: "The refund window is 30 days from delivery.",
          },
          title: "Refund policy",
          citations: { enabled: true },
        },
        { type: "text", text: "How long is the refund window?" },
      ],
    },
  ],
});

for (const block of response.content) {
  if (block.type === "text" && block.citations) {
    console.log(block.text, block.citations);
  }
}
```

## 59: How do you check that a quoted snippet really appears in the source?

Take the quote the model returned and search for it in the original text after normalizing both strings. If the quote is not found, the citation is wrong or the model changed the wording. This check is cheap and catches a common failure, where the model paraphrases a source and then puts quotation marks around the paraphrase.

## 60: How do you normalize text before you compare quotes?

Lower the case, collapse runs of whitespace, replace curly quotes with straight quotes, and remove invisible characters such as zero-width spaces. Keep the rules the same for the quote and the source. Do not remove punctuation that changes the meaning, like a minus sign or a decimal point.

```javascript
function normalize(text) {
  return text
    .normalize("NFKC")
    .replace(/[‘’]/g, "'")
    .replace(/[“”]/g, '"')
    .replace(/[​-‍﻿]/g, "")
    .replace(/\s+/g, " ")
    .trim()
    .toLowerCase();
}

function quoteInSource(quote, source) {
  return normalize(source).includes(normalize(quote));
}
```

## 61: What is claim extraction and why do verifiers use it?

Claim extraction splits an answer into small statements that can each be true or false. For example, "The plan costs 10 dollars and includes 5 users" has two claims. Verifiers check each claim on its own, which is more accurate than checking the whole paragraph. The extraction step is usually done by a model, so its errors need testing too.

## 62: How does an LLM judge check faithfulness?

The judge model gets the source and the answer, and it is asked whether each claim is supported by the source. It returns a label for each claim, and you compute the share of supported claims. The prompt should ask for a reason and a quote for each label, so that you can check the judge. Use a fixed rubric and examples of supported and unsupported claims.

## 63: What are the pitfalls of using an LLM as a judge?

A judge can be lenient, and it can prefer answers that look like its own style. It can also miss subtle errors, such as a changed number or a date, and it can change its answer between runs. Measure the judge against human labels on a sample before you trust it. Use a different model family for the judge when you can, and use short, clear rubrics.

## 64: What is an NLI model and how can it check entailment?

NLI stands for natural language inference. An NLI model takes a premise and a hypothesis and labels the pair as entailment, contradiction, or neutral. For hallucination checks, the premise is the source passage and the hypothesis is one claim from the answer. Entailment means the source supports the claim. NLI models are faster and cheaper than a large LLM judge, but they work best on short passages.

## 65: What is RAGAS and which metrics does it provide?

RAGAS is an open-source Python library for evaluating RAG systems. It includes metrics for faithfulness, answer relevancy, context precision, and context recall. It uses LLM calls to score many of these metrics. The metrics are useful for comparing versions of a pipeline, but they are proxies, so check them against human judgment on your own data.

## 66: What does the faithfulness metric in RAGAS measure?

The faithfulness metric is the share of claims in the answer that can be supported by the retrieved context. The score is between 0 and 1. A faithful answer can still be wrong if the context is wrong, so it does not measure real-world truth. It is best used to catch answers that go beyond the sources.

## 67: What is SelfCheckGPT?

SelfCheckGPT is a method from a 2023 research paper that detects hallucinations without an external source. The idea is to sample several answers to the same question and check how consistent the claims are. Claims that vary between samples are more likely to be made up. It is useful when no reference text exists, but it costs several model calls per question.

## 68: What is self-consistency and how do you use it?

Self-consistency means sampling several answers at a non-zero temperature, then keeping the answer or claim that most samples agree on. It works well for questions with a short answer, like a number or a name. For long answers, you need to compare the claims instead of the full text. The cost grows with the number of samples, so use it for high-value questions.

## 69: What is Chain-of-Verification?

Chain-of-Verification is a method from a 2023 research paper. The model drafts an answer, writes verification questions about the facts in the draft, answers those questions separately, and then revises the draft. Answering the checks in a separate step reduces the chance that the model repeats the same mistake. It is useful when no external source exists, but it adds several model calls.

## 70: How do you use a second model to check the first one?

Send the answer, the sources, and a short checklist to a second model, and ask for a list of unsupported claims. Use a model that is different from the one that wrote the answer, or at least a different prompt, so that the errors are less likely to match. The second model's output is also a model output, so test its accuracy on labeled examples.

## 71: How do you handle conflicting documents in the context?

Tell the model that sources can disagree, and ask it to show both views with their source IDs instead of picking one silently. Use metadata such as date and version to rank sources, and show the newer source first when it applies. If the conflict is real, the app should say so. A human may need to fix the source content.

## 72: How do you add an "I do not know" fallback in a Node.js app?

Check the retrieval result before calling the model. If no passage passes the threshold, return the fallback message without calling the model at all. After the model answers, check for the exact NOT_FOUND token and return the fallback message if the model used it. This keeps the fallback in code, so it does not depend only on the prompt.

```javascript
const FALLBACK = "I could not find this in our documentation.";

async function answer(question, retrieve, generate) {
  const passages = (await retrieve(question)).filter((p) => p.score >= 0.75);
  if (passages.length === 0) return { text: FALLBACK, sources: [] };

  const text = await generate(question, passages);
  if (text.trim() === "NOT_FOUND") return { text: FALLBACK, sources: [] };

  return { text, sources: passages.map((p) => p.id) };
}
```

## 73: How do you validate LLM output with a schema before showing it?

Define the expected shape with a schema library such as Zod, parse the model output, and reject anything that does not match. Schema checks catch missing fields, wrong types, and values outside an allowed list. They do not check facts, so pair them with source checks. Retry once with the validation error if the output fails, and then fall back to a safe message.

```javascript
import { z } from "zod";

const Answer = z.object({
  answer: z.string().min(1),
  sourceIds: z.array(z.string()).min(1),
  found: z.boolean(),
});

function parseAnswer(raw) {
  const result = Answer.safeParse(JSON.parse(raw));
  return result.success ? result.data : null;
}
```

## 74: How do you check that a URL in an answer is real?

Extract the URLs with a simple pattern, then compare them with an allow list of domains and with URLs your retrieval step returned. For URLs outside the list, send a request and check the status code. Some sites block automated requests, so treat a failed check as a warning. Never let the model make up a URL that your system then shows as a link without a check.

## 75: How do you build a regression test suite for hallucinations?

Store a set of questions with expected sources, expected facts, and a list of known wrong answers that were seen before. Run the set on every change to the prompt, model, or retrieval, and fail the build when the score drops below a threshold. Add new cases from production reports, so each fixed bug stays fixed.

## 76: What is the difference between a groundedness check and an answer relevance check?

A groundedness check asks whether the answer is supported by the sources. An answer relevance check asks whether the answer addresses the question that was asked. An answer can be grounded and still useless, and it can be relevant and still invented. Run both checks, because they catch different failures.

## 77: How do you handle questions with a false premise?

Ask the model to check the premise before it answers. For example, if the user asks why a feature was removed in version 3, the model should first check whether the feature was removed at all. Add a test set of false-premise questions, and measure how often the model goes along with them. Sycophancy and retrieval both affect this, so test them together.

## 78: What is a prompt injection and how does it cause hallucinated output?

A prompt injection is text in the input, often in a retrieved document or a web page, that tries to change the model's instructions. The model may follow the injected text and produce an answer that the sources do not support, such as a fake recommendation or a link to an attacker's site. Treat retrieved text as data, keep it in a clearly separated block, and check the output against the sources.

## 79: How do you reduce hallucinations when the user asks for a long report?

Break the report into sections, and generate each section from its own retrieved sources. Then check each section separately. A single long prompt gives the model more room to drift from the sources. Ask for citations per section, and keep a list of the sources used so the reviewer can check them.

## 80: How does the context window size affect hallucinations?

When the prompt is very long, the model can miss facts in the middle, which is a known weakness of long-context models. Adding more passages can also add conflicting claims. A smaller, better ranked set of passages often works better than a large set. Test the number of passages you send and measure the answer quality, instead of sending everything you have.

## 81: What is the lost in the middle effect?

It is a finding from a 2023 research paper that shows models use information at the start and end of a long context more reliably than information in the middle. For RAG, this means the most relevant passages should go first or last in the prompt. Check the effect on your own model, because the size of the effect differs between models.

## 82: How do you keep a RAG answer consistent with the version of the docs the user is on?

Store the product version as metadata on each chunk, and filter the search by the user's version before ranking. If the user's version is not known, ask the user or show the answer with a version note. Mixed versions in the context are a common source of wrong answers, such as an option that exists in one version and not in another.

## 83: How do you evaluate hallucinations in a streaming response?

Streaming makes checks harder because the user sees the first tokens before the full answer exists. One approach is to check each sentence as it finishes and mark the sentence as checked or pending. Another is to buffer the answer and show it after the checks pass, which adds latency. Choose based on the risk level of the product.

## 84: What is a hallucination budget?

A hallucination budget is the rate of wrong answers that a team agrees to accept for a product area, measured on a test set. A support chatbot might accept a higher rate than a billing tool. Setting the budget makes the trade-off explicit, and it gives a clear target for tests and alerts.

## 85: How do you monitor hallucinations in production?

Log the question, the retrieved sources, the answer, the citations, and the checks that ran. Sample a share of answers each day for review, and track the rate of failed checks, the rate of "not found" answers, and user feedback such as thumbs down. Alert when the rate changes by a set amount. Logs must respect user privacy, so remove personal data before storage.

## 86: What user feedback signals help find hallucinations?

Thumbs down with a reason, a "this is wrong" button, a click on the cited source, and a follow-up question that says "that is not right" all help. Each signal has noise, so read the reviews and do not count the clicks alone. Use the feedback to add new test cases.

## 87: How do you use citations to help users check the answer?

Show each citation as a link or a passage snippet next to the claim, and make it easy to open the source. Highlight the exact sentence that supports the claim when you can. A user who can check the source quickly trusts the answer more, and makes fewer wrong decisions when the answer is wrong.

## 88: What is the risk of showing citations that do not support the claim?

Users see a citation and assume the claim is checked, so a citation that does not support the claim is worse than no citation. It gives false confidence. Check that each citation supports its claim before you show it, or label the citation as "related" when the check fails.

## 89: How do you evaluate a retrieval step on its own?

Use a test set where each question has one or more known relevant passages. Measure recall at k, which is the share of questions where a relevant passage is in the top k results, and mean reciprocal rank, which rewards putting the relevant passage near the top. Run this test before you change the generation prompt, so you know which step is the problem.

## 90: What is a generation-only evaluation and when do you use it?

A generation-only evaluation gives the model fixed, known good passages and checks the answer. It tells you whether the model uses the context well, without the retrieval step adding noise. Use it when you change the prompt or the model, and use the full pipeline test when you change the search or the index.

## 91: How do you handle the answer when the sources disagree with the model's general knowledge?

Prefer the sources for product and company facts, and say so in the prompt. For general knowledge, the model can answer, but it should label that the answer is not from your sources. Mixing the two without a label is a common source of confusion, because users cannot tell which part to trust.

## 92: What is a hallucination in a summary, and how do you check it?

A summary can add facts, change a number, or drop a negation, which changes the meaning. Check the summary by extracting its claims and matching each one to the source text, then flag the claims that are not found. Negation errors are easy to miss, so include a check for "not" and "no" in the test set.

## 93: How do you check a translation for added or lost facts?

Compare the numbers, names, dates, and negations in the source and the translation. Automatic checks for these items catch most errors. For the rest, use a bilingual reviewer or a second model that compares the two texts. Translation is a kind of generation, so it can add content that was not in the source.

## 94: How do you test for hallucinations in a chatbot with memory?

Memory can store wrong facts from earlier turns, and the model can repeat them later. Test by stating a wrong fact, then asking a question that depends on it. Store memory with its source, such as the user's message or a confirmed record, and let users view and delete it. Treat memory as a source that needs checks like any other.

## 95: How does an agent use tool outputs to avoid made-up answers?

The agent should use the tool's output as the only source for the facts it reports, and it should quote or cite the tool result. If a tool fails, the agent should say so, not fill in the gap. Log each tool call and result, so you can compare the final answer with what the tools returned.

## 96: What is a verifier agent?

A verifier agent is a second agent whose only job is to check the output of the first agent. It gets the claims, the tool results, and the sources, and it returns a pass or fail with reasons. Keep its instructions separate from the worker's, and test its accuracy on labeled examples, because it can make the same mistakes as the worker.

## 97: How do you choose between a fine-tuned model and RAG for factual answers?

Use RAG for facts that change, need citations, or come from private documents. Fine-tuning changes the style and the behavior of the model, but it does not give you a reliable way to update or cite facts. Fine-tuning on facts can also teach the model to state them with confidence even when the facts are not in the question. Many teams use RAG for facts and fine-tuning for format.

## 98: Does fine-tuning reduce hallucinations?

It can reduce some types, such as invented formats or wrong tool syntax, when the training data shows the correct pattern. It can also increase hallucinations when the training data contains facts the model did not learn well. Measure the rate before and after fine-tuning on a held-out set, and do not assume the change is positive.

## 99: How do you use a knowledge graph to reduce hallucinations?

A knowledge graph stores facts as entities and relations, such as "product A is made by company B". You can query the graph for the facts you need and give them to the model, which makes the source clear and easy to check. Graphs need upkeep, and the model still has to read the facts correctly, so test the answers too.

## 100: What metrics should a team track for hallucinations in one place?

Track the faithfulness score on the test set, the rate of failed citation checks, the rate of "not found" answers, the retrieval recall at k, the user feedback rate for wrong answers, and the cost per answer after checks. Show them on one dashboard and review them each week. One number alone can hide a problem, so look at them together.

# Advanced Questions (101-150)

## 101: Why is hallucination hard to eliminate in principle?

A language model generates text from learned patterns, and it has no built-in way to check its output against the world. Its training data is incomplete and sometimes wrong, and sampling adds randomness. Research has shown that some hallucinations are a result of how the training objective rewards plausible text. Mitigation lowers the rate and makes errors easier to find, but it does not give a guarantee of zero errors.

## 102: How do you detect a hallucination without a reference source?

Methods include sampling several answers and checking how much they agree, such as SelfCheckGPT, asking the model to verify its own claims with separate questions, as in Chain-of-Verification, and using token probability signals. Each method has blind spots. A model can be consistently wrong, so agreement does not prove correctness. Use these methods as signals and combine them with other checks.

## 103: What is the trade-off between recall and precision in a claim checker?

A strict checker flags many claims, so it catches more wrong claims (high recall) but also flags correct claims that are worded differently from the source (low precision). A lenient checker lets more wrong claims through. Set the threshold with labeled data, and show the trade-off to the product owner, because the right balance depends on the cost of a missed error versus a false alarm.

## 104: How do you design a fallback when the verifier rejects the answer?

Options include regenerating the answer with the failed claims removed, asking the model to rewrite with stricter instructions, returning a short answer that only has the supported claims, or sending the case to a human. Limit the number of retries to avoid cost spikes and loops. Log which path was taken, so you can see how often each one fires.

## 105: How do you handle partial support, where a claim is only half true?

Split the claim into smaller parts, and check each part. A claim like "the feature is free for all users in 2026" may be half right if the source only says it is free for some users. Label partial claims in the answer, or rewrite them to match what the source says. A single true or false label is often too coarse for real answers.

## 106: How does constrained decoding help reduce hallucinated values?

Constrained decoding limits the tokens the model can produce, for example to a set of valid IDs or to a grammar. This can stop the model from writing an ID that does not exist. It does not stop the model from choosing a wrong valid ID, so pair it with a check that the chosen ID matches the question.

## 107: How do you prevent a model from inventing a database ID or record?

Give the model a list of valid IDs from the database, and check the output against that list in code. Use a tool that looks up the record, and never let the model produce IDs from memory. For write operations, require a confirmation step that shows the record details, so a wrong ID does not change data silently.

## 108: What is an entailment-based verifier and how do you build one?

An entailment-based verifier splits the answer into claims, pairs each claim with the best matching source passages, and runs an entailment model or an LLM judge on each pair. A claim passes when a passage entails it. You need a good way to choose the passages, because a claim that is supported by two passages together may fail on each one alone. Build a test set of claims that need multiple passages.

## 109: How do you handle multi-hop questions where no single passage has the answer?

Retrieve in steps. The first search finds an entity, and the second search uses that entity to find the next fact. Keep the chain of retrieved facts in the trace, and check each link in the chain. Errors compound across hops, so measure the success rate of each hop separately and cap the number of hops.

## 110: How do you prevent error propagation in multi-step agents?

An early wrong claim can become the basis for later steps, so the agent can build a whole plan on a false fact. Check each step's output before the next step uses it, pass only verified facts forward, and keep the original sources in the state. Add a step that re-checks the final claims against the raw tool results.

## 111: What is the difference between calibration and accuracy in a hallucination context?

Accuracy is the share of answers that are right. Calibration is how well the model's stated or implied confidence matches how often it is right. A model can be accurate but poorly calibrated, so it sounds sure when it is only usually right. For hallucination work, calibration matters because users rely on the confidence they see.

## 112: How do you measure calibration for an LLM answer?

Collect answers with a confidence score, from a verbalized estimate or a self-check, and label them as right or wrong. Group the answers into bins by confidence, then compare the average confidence in each bin with the share of right answers. A well calibrated system has bins where these numbers match. Use enough labeled data for each bin, or the numbers are noisy.

## 113: How does an abstention threshold affect coverage?

A higher threshold makes the system abstain more often, which lowers the error rate on answered questions but also lowers coverage, the share of questions the system answers. This is the selective prediction trade-off. Plot the error rate against coverage on a test set and pick a point that fits the product's needs.

## 114: How do you evaluate a long-form answer with many claims?

Extract the claims, deduplicate them, and check each one against the sources. Report the share of supported claims, and also the number of unsupported claims per answer, because a long answer with many small errors can be worse than a short one with one error. Weight claims by importance if the product has a notion of key facts.

## 115: What are the risks of using the same model to generate and to judge the answer?

The judge may share the same blind spots as the generator, so it can accept the same wrong claim. It may also prefer its own writing style, which inflates the score. Use a different model family or a different prompt for the judge, check the judge against human labels, and run a sample by hand each time you change the judge.

## 116: How do you tune a verifier prompt without overfitting?

Split your labeled data into a development set and a held-out test set. Tune the prompt on the development set, then measure once on the test set. Refresh the test set over time, because repeated tuning on the same data makes the score look better than it is. Keep a record of each prompt version and its scores.

## 117: How do you handle hallucinations in numeric reasoning?

Route calculations to a code tool, and make the model show the formula and the inputs with their source IDs. Check the output in code by recomputing the value and comparing it with the answer. Units and rounding are common errors, so include them in the checks. Do not trust the model's arithmetic in the answer text when a tool result exists.

## 118: What causes citation drift in long conversations?

In long chats, the context can fill with many passages from earlier turns. The model may cite a passage from an earlier turn for a claim that a later passage supports better, or it may cite an ID that was removed from the context. Limit the citations to the current turn's retrieved set, and re-run retrieval for each new question instead of reusing old passages.

## 119: How do you design the data model for source attribution?

Store each chunk with a stable ID, the document ID, the version, the section path, the date, the owner, and the text hash. Keep the mapping from answer claims to chunk IDs in the logs. Stable IDs let you show a citation later, even after the index is rebuilt, and the hash lets you detect a changed source. Use a database table or a search index with these fields.

## 120: How do you keep citations valid when the source document is updated?

When a document changes, compare the text hash, re-index the changed chunks, and mark the old chunk IDs as retired. Answers that cite retired chunks can be flagged for review or re-generated. Without this step, users may click a citation and see text that no longer supports the answer.

## 121: How do you design a safe refusal policy for high-risk topics?

Define the topics in writing with the product and legal teams, such as medical dosing or legal deadlines. For these topics, require approved sources, show a clear disclaimer, and route some answers to a human. Test the policy with adversarial prompts, and check that the refusal is not triggered by harmless questions. The policy should be reviewed when the product changes.

## 122: How do you test for hallucinations under adversarial inputs?

Build a test set with questions that try to make the model invent facts. Include false premises, requests for sources that do not exist, leading questions, and long inputs that bury the key fact. Run the set on each release, and track the failure rate by attack type. Share the results with the security team, because some attacks overlap with prompt injection.

## 123: What is a red team exercise for hallucinations?

A red team exercise is a planned session where people try to make the app give wrong answers. They look for weak points in the retrieval, the prompt, the checks, and the UI. Their findings become test cases and fixes. Run the exercise before a big launch and after major changes, and record the cases so they stay in the regression suite.

## 124: How do you handle a model update that changes the hallucination rate?

Pin the model version when the API allows it, and run the full test set before you move to a new version. Compare the scores per question type, because an average can hide a drop in one area. Roll out the change to a small share of traffic first, and keep the old version available until the new one passes.

## 125: What is an evaluation harness and what should it include?

An evaluation harness is the code that runs the test set against the app, collects the outputs, calls the checks, and writes a report. It should record the model version, the prompt version, the index version, the seed or temperature, and the scores per category. It should also run on the same inputs each time, so results are comparable.

## 126: How do you keep an evaluation test set from going stale?

Add new questions from production logs, especially the ones with user feedback. Remove questions whose answers changed because the product changed, and mark the expected sources with a version. Review the set each quarter with domain experts. A stale test set gives a false sense of safety.

## 127: How do you handle hallucinations in multi-turn conversations where the user corrects the model?

When the user says the answer is wrong, the model should check the sources again and not just agree. A good system re-runs retrieval with the correction, shows the sources, and says whether the correction is supported. Sycophancy is the risk, so test with corrections that are wrong. Log the corrections, because they show which claims users doubt.

## 128: How does retrieval-augmented generation interact with the model's parametric knowledge?

The model has knowledge from training, called parametric knowledge, and it also has the retrieved context. When the two conflict, the model may follow its training, especially for well known facts. Instruct the model to prefer the context, test with conflicting examples, and measure how often the context is ignored. Some errors are caused by this conflict, not by missing data.

## 129: What is a counterfactual test for RAG faithfulness?

A counterfactual test changes a fact in the source, such as a price or a date, and checks whether the answer follows the changed source. If the answer still gives the old value, the model is using memory instead of the context. These tests are a direct way to measure faithfulness, and they are cheap to create from a test set.

## 130: How do you handle hallucinations in code generation for a private API?

Give the model the API reference from your repo, such as type definitions, a short example for each method, and the version number. Then run generated code through a type checker and a test suite that calls the real API in a sandbox. Do not rely on the model's memory of a private API, because it has never seen it.

## 131: How do you check generated SQL for hallucinated tables or columns?

Load the schema from the database and pass only the relevant tables to the model. Parse the generated SQL with a parser, and check each table and column name against the schema. Run the query with a read-only role and a row limit. Treat any name that is not in the schema as an error, and ask the model to try again with the error message.

## 132: What is grounded generation with structured sources, such as tables?

Tables and JSON are common sources where the model can mix up rows and columns. Give the model a clear format with row and column labels, and ask it to cite the row ID. Check the numbers against the table in code. Converting the table to sentences can cause errors, so test the answer against the original table.

## 133: How do you verify an answer that depends on the current time?

Pass the current date and time in the prompt or as a tool result, and tell the model to use only that date. For answers about a deadline or an age, compute the result in code. Store the date of each source, and show it to the user. A test with a fixed clock makes these answers repeatable.

## 134: How does caching affect hallucination control?

A cache can return an old answer after the sources change, which is a form of stale data. Key the cache by the question, the index version, and the prompt version, and expire entries when the source changes. Caching also hides model changes, so clear the cache when you test a new model.

## 135: What is provenance and why does it matter for hallucination debugging?

Provenance is the record of where each part of an answer came from: the query, the retrieved chunks, the prompt, the model version, the tool calls and the checks. With full provenance, you can find the cause of a bad answer quickly. Without it, you guess between retrieval, generation and data problems. Store provenance for each answer, with a retention policy.

## 136: How do you reduce hallucinations in an agent that writes to external systems?

Separate the read path from the write path. For writes, the agent should produce a plan with the exact values and their sources, show the plan to a user or a policy check, and run the change only after approval. Validate the values against the schema and against the source records. Log every write with its inputs.

## 137: How do you estimate the cost of a full verification pipeline?

Count the model calls per answer: generation, claim extraction, judging, and any retries. Multiply by the token count and the price per token, and add the cost of retrieval and reranking. Add a sample rate for expensive checks, and compare the cost with the cost of a wrong answer in the product. Re-estimate when the model or the pipeline changes.

## 138: How do you reduce latency in a verification pipeline?

Run independent checks in parallel, use a small fast model for extraction and a larger one only for hard claims, and cache results for repeated claims. Skip the full check for answers that pass a cheap check, and run the slow checks asynchronously when the answer does not block the user. Measure the p95 latency, not only the average.

## 139: How do you design an escalation path to human review?

Define triggers such as low verifier score, no sources found, high-risk topic, or user complaint. Send the case with the question, the answer, the sources, and the failed checks to a review queue. Give the reviewers clear instructions and a way to write the correct answer, and feed their decisions back into the test set. Track the queue size and the time to review.

## 140: What is a hallucination in a retrieval-augmented system that uses a reranker trained on click data?

Click data can favor passages that look good to users, not passages that are correct. The reranker may then rank a popular but wrong passage high. Check the reranker against labeled relevance judgments, not only against clicks. Watch for feedback loops, where the model learns to show what was already clicked.

## 141: How do you handle hallucinations caused by ambiguous user questions?

Ask a clarifying question when the question has more than one likely meaning, or answer for each meaning with a label. Forcing one reading can produce a confident wrong answer. Test with ambiguous questions in the set, and measure how often the system asks for clarification versus guessing.

## 142: How do you test a system against outdated models of the world, such as old product names?

Add test questions that use old names and check whether the answer maps them to the current names or says the name is not known. Keep an alias table for renamed products, and add the aliases to the retrieval index. Review the alias table when products change, because an old alias can send users to the wrong product.

## 143: What is the role of prompt versioning in hallucination control?

Each prompt change can change the rate of errors, so the prompt should be stored with a version number and tested before release. Record the version in the logs, so you can compare the error rate between versions. Without versioning, you cannot tell whether a drop in quality came from the prompt, the model, or the data.

## 144: How do you keep the system from answering with partial sources when a source service is down?

Check the status of each source service before the answer is built. If a service fails, say which source was not checked, and do not present the answer as complete. Use timeouts and retries, and log the failures. A silent failure makes the answer look grounded when it is based on only part of the data.

## 145: How do you measure the cost of a hallucination to the business?

Count the costs of wrong answers: support tickets, refunds, rework, lost trust, and legal exposure. Estimate the rate of wrong answers from the test set and the feedback, then multiply by the cost per error. Compare this with the cost of checks and human review. This gives a clear basis for choosing the level of checks.

## 146: How do you explain hallucination risk to non-technical stakeholders?

Use a few examples from your own test set, show the answer, the source, and what went wrong, and describe the checks in plain terms. Give a simple table of the error rate by area, and explain what the product does when it is unsure. Avoid claims of perfect accuracy, and state the limits and the plan for monitoring.

## 147: What are the security risks of a verifier that fetches web pages?

A verifier that fetches URLs can be used for server-side request forgery, can load malicious content, and can leak data through the request headers. Limit the fetches to an allow list of domains, block private IP ranges, set timeouts and size limits, and run the fetch in a sandboxed service. Do not send user data in the fetch requests.

## 148: How do you handle hallucinations when the sources themselves are generated by a model?

If the knowledge base contains model-written summaries, errors can enter the index and then appear as sourced claims. Mark generated content with its origin, keep the original sources linked, and review generated content before it is indexed. Give extra weight to original sources in ranking. Otherwise, the system can cite its own mistakes.

## 149: How would you design a hallucination control plan for a new customer support bot?

Start with the scope: list the topics the bot may answer and the sources for each. Build the retrieval index with versions and dates, and add a threshold that triggers "not found" for weak matches. Ask for citations, validate the output schema, and check each citation against the source. Create a test set from past tickets, set release thresholds, add a human review queue for high-risk topics, and monitor the feedback and failed checks each week.

## 150: What trade-offs would you explain to a team choosing between a strict and a lenient hallucination policy?

A strict policy lowers the rate of wrong answers, but it refuses more questions, which frustrates users and can send more tickets to people. A lenient policy answers more questions, but more errors reach users. Explain the cost of each error type, show the coverage and error rate on the test set, and pick a setting for each product area. Review the choice after launch with real feedback, because the test set is only an estimate.
