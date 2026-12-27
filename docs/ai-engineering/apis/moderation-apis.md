# Moderation APIs Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on content moderation APIs and safety tooling for AI applications: 50 easy, 50 moderate and 50 advanced. The answers cover OpenAI's moderation endpoint, Mistral, Azure AI Content Safety, Google, AWS Bedrock Guardrails, open safety models such as Llama Guard and gpt-oss-safeguard, image and video services, prompt injection, PII detection and the compliance rules that apply. Model names, categories and product features reflect the state of the docs as of December 2026, so check the vendor pages before you rely on a detail.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is content moderation in an AI application?](#1-what-is-content-moderation-in-an-ai-application)
- [2: What does a moderation API usually return?](#2-what-does-a-moderation-api-usually-return)
- [3: How do you call OpenAI's moderation endpoint in Node.js?](#3-how-do-you-call-openais-moderation-endpoint-in-nodejs)
- [4: Is OpenAI's moderation endpoint free?](#4-is-openais-moderation-endpoint-free)
- [5: Which input types does omni-moderation-latest accept?](#5-which-input-types-does-omni-moderation-latest-accept)
- [6: What are the 13 categories in OpenAI's moderation model?](#6-what-are-the-13-categories-in-openais-moderation-model)
- [7: What is the difference between flagged, categories and category_scores?](#7-what-is-the-difference-between-flagged-categories-and-category_scores)
- [8: What does category_applied_input_types tell you?](#8-what-does-category_applied_input_types-tell-you)
- [9: Which OpenAI categories accept image input?](#9-which-openai-categories-accept-image-input)
- [10: Why must you not send suspected child sexual abuse material to the general moderation model?](#10-why-must-you-not-send-suspected-child-sexual-abuse-material-to-the-general-moderation-model)
- [11: What is the difference between input moderation and output moderation?](#11-what-is-the-difference-between-input-moderation-and-output-moderation)
- [12: What is a threshold in moderation?](#12-what-is-a-threshold-in-moderation)
- [13: What is a false positive and a false negative?](#13-what-is-a-false-positive-and-a-false-negative)
- [14: What is a prompt injection?](#14-what-is-a-prompt-injection)
- [15: What is the difference between direct and indirect prompt injection?](#15-what-is-the-difference-between-direct-and-indirect-prompt-injection)
- [16: What is PII and why do moderation pipelines detect it?](#16-what-is-pii-and-why-do-moderation-pipelines-detect-it)
- [17: What is a guardrail in an LLM application?](#17-what-is-a-guardrail-in-an-llm-application)
- [18: What harm categories does Azure AI Content Safety cover?](#18-what-harm-categories-does-azure-ai-content-safety-cover)
- [19: What are severity levels in Azure AI Content Safety?](#19-what-are-severity-levels-in-azure-ai-content-safety)
- [20: What is AWS Bedrock Guardrails?](#20-what-is-aws-bedrock-guardrails)
- [21: What does the ApplyGuardrail operation do in Bedrock?](#21-what-does-the-applyguardrail-operation-do-in-bedrock)
- [22: What is Llama Guard?](#22-what-is-llama-guard)
- [23: What is gpt-oss-safeguard?](#23-what-is-gpt-oss-safeguard)
- [24: What is Mistral's moderation API?](#24-what-is-mistrals-moderation-api)
- [25: What is Perspective API?](#25-what-is-perspective-api)
- [26: What is Google Cloud's text moderation feature?](#26-what-is-google-clouds-text-moderation-feature)
- [27: What does Amazon Rekognition offer for moderation?](#27-what-does-amazon-rekognition-offer-for-moderation)
- [28: What is Hive?](#28-what-is-hive)
- [29: How do you turn a category score into a decision in Node.js?](#29-how-do-you-turn-a-category-score-into-a-decision-in-nodejs)
- [30: What is a safety policy, and why write one before you choose a tool?](#30-what-is-a-safety-policy-and-why-write-one-before-you-choose-a-tool)
- [31: What is streaming moderation?](#31-what-is-streaming-moderation)
- [32: Why do most systems run input moderation before the model call?](#32-why-do-most-systems-run-input-moderation-before-the-model-call)
- [33: What is a human review queue?](#33-what-is-a-human-review-queue)
- [34: What is an appeal?](#34-what-is-an-appeal)
- [35: What is a jailbreak?](#35-what-is-a-jailbreak)
- [36: Why is the system prompt a target for prompt injection?](#36-why-is-the-system-prompt-a-target-for-prompt-injection)
- [37: What is prompt leakage?](#37-what-is-prompt-leakage)
- [38: How can you detect PII in Node.js with a simple check?](#38-how-can-you-detect-pii-in-nodejs-with-a-simple-check)
- [39: What is a word filter?](#39-what-is-a-word-filter)
- [40: What is a denied topic?](#40-what-is-a-denied-topic)
- [41: What does the EU Digital Services Act require in moderation?](#41-what-does-the-eu-digital-services-act-require-in-moderation)
- [42: What is the EU AI Act, and how does it relate to moderation?](#42-what-is-the-eu-ai-act-and-how-does-it-relate-to-moderation)
- [43: What is CSAM, and why does it need special handling?](#43-what-is-csam-and-why-does-it-need-special-handling)
- [44: Why should you log the model name and version with each moderation decision?](#44-why-should-you-log-the-model-name-and-version-with-each-moderation-decision)
- [45: What should a moderation log contain?](#45-what-should-a-moderation-log-contain)
- [46: What is groundedness?](#46-what-is-groundedness)
- [47: What is a hallucination?](#47-what-is-a-hallucination)
- [48: What does a rate limit mean for moderation at scale?](#48-what-does-a-rate-limit-mean-for-moderation-at-scale)
- [49: What should your app do when the moderation call fails?](#49-what-should-your-app-do-when-the-moderation-call-fails)
- [50: What is an allow list and a block list?](#50-what-is-an-allow-list-and-a-block-list)

### Moderate Questions (51-100)

- [51: How do you choose thresholds for a moderation model?](#51-how-do-you-choose-thresholds-for-a-moderation-model)
- [52: Why should you use different thresholds for different categories?](#52-why-should-you-use-different-thresholds-for-different-categories)
- [53: What is calibration in moderation?](#53-what-is-calibration-in-moderation)
- [54: How do you build an evaluation set for moderation?](#54-how-do-you-build-an-evaluation-set-for-moderation)
- [55: Which metrics matter for moderation?](#55-which-metrics-matter-for-moderation)
- [56: How do class imbalance and base rates affect moderation?](#56-how-do-class-imbalance-and-base-rates-affect-moderation)
- [57: What is the difference between a classifier threshold and a policy threshold?](#57-what-is-the-difference-between-a-classifier-threshold-and-a-policy-threshold)
- [58: How would you compare two moderation vendors fairly?](#58-how-would-you-compare-two-moderation-vendors-fairly)
- [59: What is threshold drift?](#59-what-is-threshold-drift)
- [60: How do you handle moderation in many languages?](#60-how-do-you-handle-moderation-in-many-languages)
- [61: What are the main differences between input and output moderation policies?](#61-what-are-the-main-differences-between-input-and-output-moderation-policies)
- [62: What does a prompt injection detector look for?](#62-what-does-a-prompt-injection-detector-look-for)
- [63: What is Azure AI Content Safety Prompt Shields?](#63-what-is-azure-ai-content-safety-prompt-shields)
- [64: How does Bedrock Guardrails detect prompt attacks, and what must you configure?](#64-how-does-bedrock-guardrails-detect-prompt-attacks-and-what-must-you-configure)
- [65: What is a common pattern for defending against indirect prompt injection?](#65-what-is-a-common-pattern-for-defending-against-indirect-prompt-injection)
- [66: How do you detect PII in free text?](#66-how-do-you-detect-pii-in-free-text)
- [67: What is the risk of redacting PII before sending text to a model?](#67-what-is-the-risk-of-redacting-pii-before-sending-text-to-a-model)
- [68: How does streaming moderation work with partial output?](#68-how-does-streaming-moderation-work-with-partial-output)
- [69: What is the latency cost of moderation, and how do you reduce it?](#69-what-is-the-latency-cost-of-moderation-and-how-do-you-reduce-it)
- [70: What is a cascade in moderation?](#70-what-is-a-cascade-in-moderation)
- [71: How do you measure the cost of moderation?](#71-how-do-you-measure-the-cost-of-moderation)
- [72: When should you self-host an open safety model?](#72-when-should-you-self-host-an-open-safety-model)
- [73: How do you use a policy-based model like gpt-oss-safeguard?](#73-how-do-you-use-a-policy-based-model-like-gpt-oss-safeguard)
- [74: How do you use Llama Guard in your own service?](#74-how-do-you-use-llama-guard-in-your-own-service)
- [75: What is the difference between a classifier and an LLM judge for moderation?](#75-what-is-the-difference-between-a-classifier-and-an-llm-judge-for-moderation)
- [76: How do you moderate an image with OpenAI's endpoint?](#76-how-do-you-moderate-an-image-with-openais-endpoint)
- [77: How do you run Rekognition image moderation with a confidence threshold?](#77-how-do-you-run-rekognition-image-moderation-with-a-confidence-threshold)
- [78: How does video moderation differ from image moderation?](#78-how-does-video-moderation-differ-from-image-moderation)
- [79: What is Hive used for in moderation, and how would you integrate it?](#79-what-is-hive-used-for-in-moderation-and-how-would-you-integrate-it)
- [80: How do you handle a flagged image that the user wants to keep?](#80-how-do-you-handle-a-flagged-image-that-the-user-wants-to-keep)
- [81: What is a human-in-the-loop review, and when do you need it?](#81-what-is-a-human-in-the-loop-review-and-when-do-you-need-it)
- [82: How do you set up a moderation review queue?](#82-how-do-you-set-up-a-moderation-review-queue)
- [83: How do you keep human reviewers consistent?](#83-how-do-you-keep-human-reviewers-consistent)
- [84: How do you protect the wellbeing of human reviewers?](#84-how-do-you-protect-the-wellbeing-of-human-reviewers)
- [85: What should a user appeal flow include under the DSA?](#85-what-should-a-user-appeal-flow-include-under-the-dsa)
- [86: How do you measure appeal quality?](#86-how-do-you-measure-appeal-quality)
- [87: What are the privacy rules for logging moderation data?](#87-what-are-the-privacy-rules-for-logging-moderation-data)
- [88: What does zero data retention mean for a moderation vendor?](#88-what-does-zero-data-retention-mean-for-a-moderation-vendor)
- [89: How do you test moderation for bias?](#89-how-do-you-test-moderation-for-bias)
- [90: How do you test moderation against adversarial users?](#90-how-do-you-test-moderation-against-adversarial-users)
- [91: What is the benefit of a canary rollout for a moderation change?](#91-what-is-the-benefit-of-a-canary-rollout-for-a-moderation-change)
- [92: What is a fail-closed default for a moderation service, and when is it wrong?](#92-what-is-a-fail-closed-default-for-a-moderation-service-and-when-is-it-wrong)
- [93: How do you handle timeouts for a moderation call?](#93-how-do-you-handle-timeouts-for-a-moderation-call)
- [94: How do you use Azure AI Content Safety groundedness detection in a RAG app?](#94-how-do-you-use-azure-ai-content-safety-groundedness-detection-in-a-rag-app)
- [95: What is Bedrock's contextual grounding check?](#95-what-is-bedrocks-contextual-grounding-check)
- [96: How do you handle moderation for tool calls and agents?](#96-how-do-you-handle-moderation-for-tool-calls-and-agents)
- [97: How do you moderate user-generated content from third parties in a RAG pipeline?](#97-how-do-you-moderate-user-generated-content-from-third-parties-in-a-rag-pipeline)
- [98: What is a sliding window in streaming moderation?](#98-what-is-a-sliding-window-in-streaming-moderation)
- [99: How do you choose the window size for streaming moderation?](#99-how-do-you-choose-the-window-size-for-streaming-moderation)
- [100: What is a moderation audit trail?](#100-what-is-a-moderation-audit-trail)

### Advanced Questions (101-150)

- [101: How would you design a moderation pipeline for a public chat product?](#101-how-would-you-design-a-moderation-pipeline-for-a-public-chat-product)
- [102: How do you calibrate a classifier's scores for a new language?](#102-how-do-you-calibrate-a-classifiers-scores-for-a-new-language)
- [103: How do you pick a threshold when the cost of errors is asymmetric?](#103-how-do-you-pick-a-threshold-when-the-cost-of-errors-is-asymmetric)
- [104: What is a precision-recall trade-off curve used for in practice?](#104-what-is-a-precision-recall-trade-off-curve-used-for-in-practice)
- [105: How do you detect and handle concept drift in moderation?](#105-how-do-you-detect-and-handle-concept-drift-in-moderation)
- [106: How do adversarial users change the distribution of your moderation data?](#106-how-do-adversarial-users-change-the-distribution-of-your-moderation-data)
- [107: How do you defend against prompt injection in an agent that reads email and calls tools?](#107-how-do-you-defend-against-prompt-injection-in-an-agent-that-reads-email-and-calls-tools)
- [108: What is a dual-model or "quarantine" pattern for injection defense?](#108-what-is-a-dual-model-or-quarantine-pattern-for-injection-defense)
- [109: What are the limits of prompt injection detectors?](#109-what-are-the-limits-of-prompt-injection-detectors)
- [110: How does Bedrock Guardrails apply input tags for prompt attacks, and why does it matter?](#110-how-does-bedrock-guardrails-apply-input-tags-for-prompt-attacks-and-why-does-it-matter)
- [111: How would you handle PII in logs when the moderation system needs the original text?](#111-how-would-you-handle-pii-in-logs-when-the-moderation-system-needs-the-original-text)
- [112: What privacy obligations apply to moderation under GDPR?](#112-what-privacy-obligations-apply-to-moderation-under-gdpr)
- [113: What does the DSA transparency reporting require in practice?](#113-what-does-the-dsa-transparency-reporting-require-in-practice)
- [114: What are the obligations for reporting CSAM in the United States?](#114-what-are-the-obligations-for-reporting-csam-in-the-united-states)
- [115: What do EU child safety rules add for moderation providers?](#115-what-do-eu-child-safety-rules-add-for-moderation-providers)
- [116: How does the EU AI Act interact with a moderation system?](#116-how-does-the-eu-ai-act-interact-with-a-moderation-system)
- [117: How do you handle regional differences in speech rules?](#117-how-do-you-handle-regional-differences-in-speech-rules)
- [118: What is an age-appropriate design requirement for moderation?](#118-what-is-an-age-appropriate-design-requirement-for-moderation)
- [119: How do you design an appeal workflow with SLAs?](#119-how-do-you-design-an-appeal-workflow-with-slas)
- [120: How do you keep reviewer decisions from creating a feedback loop?](#120-how-do-you-keep-reviewer-decisions-from-creating-a-feedback-loop)
- [121: How do you choose between a hosted moderation API and a self-hosted model?](#121-how-do-you-choose-between-a-hosted-moderation-api-and-a-self-hosted-model)
- [122: How do you monitor a moderation system in production?](#122-how-do-you-monitor-a-moderation-system-in-production)
- [123: What is a model version pinning strategy for moderation?](#123-what-is-a-model-version-pinning-strategy-for-moderation)
- [124: How do you run a regression test suite for moderation?](#124-how-do-you-run-a-regression-test-suite-for-moderation)
- [125: How do you estimate the review workload before launch?](#125-how-do-you-estimate-the-review-workload-before-launch)
- [126: What is shadow mode, and why is it useful for moderation?](#126-what-is-shadow-mode-and-why-is-it-useful-for-moderation)
- [127: How would you design a moderation system for live video or audio?](#127-how-would-you-design-a-moderation-system-for-live-video-or-audio)
- [128: Why is audio moderation harder than text moderation?](#128-why-is-audio-moderation-harder-than-text-moderation)
- [129: How do you handle a moderation outage for a live chat?](#129-how-do-you-handle-a-moderation-outage-for-a-live-chat)
- [130: What is the difference between safety classifiers and content policy engines?](#130-what-is-the-difference-between-safety-classifiers-and-content-policy-engines)
- [131: How do you explain a moderation decision to a user without revealing the system?](#131-how-do-you-explain-a-moderation-decision-to-a-user-without-revealing-the-system)
- [132: How do you handle false positives on protected or educational content?](#132-how-do-you-handle-false-positives-on-protected-or-educational-content)
- [133: What is a dataset card or model card, and why do moderation teams need one?](#133-what-is-a-dataset-card-or-model-card-and-why-do-moderation-teams-need-one)
- [134: How do you handle moderation for generated images and deepfakes?](#134-how-do-you-handle-moderation-for-generated-images-and-deepfakes)
- [135: What is C2PA, and how does it relate to moderation?](#135-what-is-c2pa-and-how-does-it-relate-to-moderation)
- [136: How do you design a moderation cost model for a product that grows fast?](#136-how-do-you-design-a-moderation-cost-model-for-a-product-that-grows-fast)
- [137: When would you move from a single moderation call to a cascade with a larger model?](#137-when-would-you-move-from-a-single-moderation-call-to-a-cascade-with-a-larger-model)
- [138: How do you protect a moderation API from abuse by its own users?](#138-how-do-you-protect-a-moderation-api-from-abuse-by-its-own-users)
- [139: How do you handle the case where the moderation vendor changes its category definitions?](#139-how-do-you-handle-the-case-where-the-moderation-vendor-changes-its-category-definitions)
- [140: What is an incident response plan for a moderation failure?](#140-what-is-an-incident-response-plan-for-a-moderation-failure)
- [141: How do you assess the trade-offs of a cheaper model for safety checks?](#141-how-do-you-assess-the-trade-offs-of-a-cheaper-model-for-safety-checks)
- [142: What are the risks of moderating with an LLM that the same app also uses to answer?](#142-what-are-the-risks-of-moderating-with-an-llm-that-the-same-app-also-uses-to-answer)
- [143: How do you make moderation outputs machine-readable for downstream systems?](#143-how-do-you-make-moderation-outputs-machine-readable-for-downstream-systems)
- [144: How do you handle a moderation decision that depends on conversation history?](#144-how-do-you-handle-a-moderation-decision-that-depends-on-conversation-history)
- [145: What is the right level of transparency for a moderation system?](#145-what-is-the-right-level-of-transparency-for-a-moderation-system)
- [146: How do you test a moderation system for prompt leakage?](#146-how-do-you-test-a-moderation-system-for-prompt-leakage)
- [147: How do you move from a vendor's shutdown of a service, such as Perspective API, to a new moderation service?](#147-how-do-you-move-from-a-vendors-shutdown-of-a-service-such-as-perspective-api-to-a-new-moderation-service)
- [148: What is an error budget for a moderation service?](#148-what-is-an-error-budget-for-a-moderation-service)
- [149: How do you explain the risks of moderation to a non-technical leader?](#149-how-do-you-explain-the-risks-of-moderation-to-a-non-technical-leader)
- [150: What would you check first if moderation scores suddenly change for an entire language?](#150-what-would-you-check-first-if-moderation-scores-suddenly-change-for-an-entire-language)

---

# Easy Questions (1-50)

## 1: What is content moderation in an AI application?

Content moderation is the process of checking text, images or other content and deciding whether it is allowed. In an AI application it applies to what users send to the model (inputs) and what the model sends back (outputs). A moderation API returns labels or scores so your code can allow, warn, block or send the content to a person.

## 2: What does a moderation API usually return?

Most moderation APIs return a flag or decision for the whole input, a set of category labels and a score for each category. The score tells you how strongly the content matches that category. Your code decides what to do with the score, so the API does not make the final policy decision for you.

## 3: How do you call OpenAI's moderation endpoint in Node.js?

Call `openai.moderations.create()` with the model `omni-moderation-latest` and an `input` value. The input can be a string or an array of content parts.

```js
import OpenAI from "openai";

const openai = new OpenAI();

const response = await openai.moderations.create({
  model: "omni-moderation-latest",
  input: "Some user message",
});

const result = response.results[0];
console.log(result.flagged);
console.log(result.categories.harassment);
console.log(result.category_scores.harassment);
```

## 4: Is OpenAI's moderation endpoint free?

Yes. OpenAI says the moderation endpoint is free to use, so you can run it on every input and output without adding to your model bill. The docs do not state rate limits on the page, so check your account limits before you plan high volume traffic.

## 5: Which input types does omni-moderation-latest accept?

It accepts text and images. It does not accept audio. For images you can pass a public URL or a base64 data URL, and each image file can be up to 20 MB.

## 6: What are the 13 categories in OpenAI's moderation model?

The categories are `harassment`, `harassment/threatening`, `hate`, `hate/threatening`, `illicit`, `illicit/violent`, `self-harm`, `self-harm/intent`, `self-harm/instructions`, `sexual`, `sexual/minors`, `violence` and `violence/graphic`. Each one appears as a key in both the `categories` and `category_scores` objects. Your code should read the names exactly as written, including the slashes.

## 7: What is the difference between flagged, categories and category_scores?

`flagged` is a single boolean that is true when at least one category is marked. `categories` holds a boolean for each category, which is the model's own yes or no decision. `category_scores` holds a number between 0 and 1 for each category, which lets you set your own threshold.

## 8: What does category_applied_input_types tell you?

It lists which input types (text or image) the model used to reach the result for each category. This matters for multimodal input, because some categories only look at text. You can use it to find out whether an image contributed to a flag.

## 9: Which OpenAI categories accept image input?

Image input works for `self-harm`, `self-harm/intent`, `self-harm/instructions`, `sexual`, `violence` and `violence/graphic`. The other categories are scored from text only. If you send an image with no text, the text-only categories will not give you a useful signal, so you should not treat a low score there as clearance.

## 10: Why must you not send suspected child sexual abuse material to the general moderation model?

Suspected CSAM has its own legal handling. In most places it must not be shared, copied or stored outside a narrow set of legal processes, and it must be reported to the proper authority. OpenAI separates this case into its own tooling for approved organizations, so the general endpoint is the wrong place for it. Your team should have a written procedure for this case that a lawyer has reviewed.

## 11: What is the difference between input moderation and output moderation?

Input moderation checks what the user sent before the model sees it. Output moderation checks what the model produced before the user sees it. You usually need both, because a safe prompt can still produce unsafe output, and an unsafe prompt can be refused by the model in a way that still needs logging.

## 12: What is a threshold in moderation?

A threshold is the score above which your system takes an action. For example, you might block a message when `harassment` is 0.6 or higher. Thresholds turn a model's score into your own policy, and they can differ for each category and for each product.

## 13: What is a false positive and a false negative?

A false positive is safe content that the system flags. A false negative is unsafe content that the system lets through. Lowering a threshold usually reduces false negatives and increases false positives, so you have to pick a balance that matches your product and risk.

## 14: What is a prompt injection?

A prompt injection is text that tries to change the instructions an AI model follows. The attacker puts commands in user input or in content the model reads, such as a web page, to make the model ignore its system prompt or take an action the developer did not allow. It is one of the main security risks in LLM apps.

## 15: What is the difference between direct and indirect prompt injection?

Direct prompt injection comes from the user typing the attack into the chat box. Indirect prompt injection hides the instructions in data the app loads, such as an email, a document or a search result. Indirect injection is harder to spot because the user may never see the hidden text.

## 16: What is PII and why do moderation pipelines detect it?

PII means personally identifiable information, such as a name with an address, a phone number, an email address, a bank card number or a national ID. Pipelines detect PII so they can redact it before it is logged, sent to a third party or shown to someone who should not see it. PII detection is a privacy control, not a safety control in the usual sense.

## 17: What is a guardrail in an LLM application?

A guardrail is a check that runs around a model call to enforce a rule. Guardrails can filter harmful content, block certain topics, detect prompt injection, redact PII or confirm that an answer is supported by source text. Some guardrails are code you write and others are managed services.

## 18: What harm categories does Azure AI Content Safety cover?

Azure AI Content Safety analyzes text and images for four main harm categories: hate, sexual, violence and self-harm. It returns a severity value for each category. Microsoft also offers separate features for prompt attacks, groundedness and protected material, which are covered in other questions.

## 19: What are severity levels in Azure AI Content Safety?

Each category returns a severity level for the content. By default the text output uses four levels, 0, 2, 4 and 6. The service also has an option for a wider scale with eight levels, which gives you finer control. You pick a cut-off level for each category in your own code.

## 20: What is AWS Bedrock Guardrails?

Bedrock Guardrails is a managed service in AWS that runs safety checks around foundation model calls. It includes content filters, denied topics, word filters, sensitive information filters for PII and checks for prompt attacks and grounding. You create a guardrail in the console or with the API, then attach it to a model call or call it directly.

## 21: What does the ApplyGuardrail operation do in Bedrock?

`ApplyGuardrail` checks content against a guardrail without calling a model. This lets you use the guardrail with any model, including models outside Bedrock. You pass the source as `INPUT` or `OUTPUT` and the content to check.

```js
import {
  BedrockRuntimeClient,
  ApplyGuardrailCommand,
} from "@aws-sdk/client-bedrock-runtime";

const client = new BedrockRuntimeClient({ region: "us-east-1" });

const result = await client.send(
  new ApplyGuardrailCommand({
    guardrailIdentifier: process.env.GUARDRAIL_ID,
    guardrailVersion: "1",
    source: "INPUT",
    content: [{ text: { text: "Some user message" } }],
  }),
);

if (result.action === "GUARDRAIL_INTERVENED") {
  console.log("Blocked by guardrail");
}
```

## 22: What is Llama Guard?

Llama Guard is a family of open safety classifiers from Meta. You give it a conversation and a list of categories, and it returns whether the content is safe and which category it breaks if it is not. Llama Guard 4 is a 12 billion parameter model that accepts text and images, and you can run it yourself on your own hardware.

## 23: What is gpt-oss-safeguard?

gpt-oss-safeguard is a pair of open-weight safety reasoning models from OpenAI, released as a research preview in October 2025. They come in 120b and 20b sizes and are fine-tuned from the gpt-oss models under the Apache 2.0 license. You write your own safety policy and pass it in at inference time, so the rules can change without retraining.

## 24: What is Mistral's moderation API?

Mistral provides a moderation API that classifies text into policy categories such as sexual content, hate and discrimination, violence and threats, self-harm, and personal or financial information. It has an endpoint for single text and one for conversations. Mistral publishes new model snapshots over time, so check the current category list in its docs before you map labels in your code.

## 25: What is Perspective API?

Perspective API is a Google-backed service that scores text for attributes such as toxicity, insult, threat and identity attack. It was widely used for comment moderation. Reports from vendors and news sites say Google is shutting it down, with an end date around the end of 2026, so new projects should choose another service and existing projects should plan a migration.

## 26: What is Google Cloud's text moderation feature?

The Cloud Natural Language API has a `moderateText` method. It analyzes a document against a list of safety categories such as sexual content, violent content, insults and profanity, and returns a confidence score for each. It is a separate product from Perspective API, so check the Google Cloud docs for its current category list.

## 27: What does Amazon Rekognition offer for moderation?

Rekognition has a moderation feature that detects unsafe or sensitive content in images and video. For images you call `DetectModerationLabels`, which returns labels with confidence values and parent categories. For stored video the flow is asynchronous, so you start a job and read the results when it is complete.

```js
import {
  RekognitionClient,
  DetectModerationLabelsCommand,
} from "@aws-sdk/client-rekognition";

const client = new RekognitionClient({ region: "us-east-1" });

const response = await client.send(
  new DetectModerationLabelsCommand({
    Image: { Bytes: imageBytes },
    MinConfidence: 60,
  }),
);

for (const label of response.ModerationLabels) {
  console.log(label.Name, label.Confidence, label.ParentName);
}
```

## 28: What is Hive?

Hive is a company that sells AI APIs for visual and text content moderation, used by platforms that need to scan large volumes of user-generated images and video. Like other vendors, its categories and accuracy depend on its own models. Compare vendors on your own labeled data before you commit.

## 29: How do you turn a category score into a decision in Node.js?

Keep a table of thresholds, one per category, and compare each score against it. Return the first category that crosses its threshold so your logs can show the reason. Categories you do not list should not be blocked by default.

```js
const THRESHOLDS = {
  harassment: 0.6,
  violence: 0.5,
  "self-harm/intent": 0.3,
};

function decide(result) {
  for (const [category, limit] of Object.entries(THRESHOLDS)) {
    if (result.category_scores[category] >= limit) {
      return { action: "block", category };
    }
  }
  return { action: "allow" };
}
```

## 30: What is a safety policy, and why write one before you choose a tool?

A safety policy is a written list of what your product allows and does not allow, with examples on both sides. It is the source for your thresholds, your human review rules and your user messages. Without it, you cannot tell whether a vendor's categories match your needs, because every vendor draws the lines in a different place.

## 31: What is streaming moderation?

Streaming moderation checks model output while it is still being generated, instead of waiting for the full answer. The system checks chunks of text as they arrive and stops the stream if a chunk is flagged. It reduces wait time but it can only stop content that has not reached the user yet.

## 32: Why do most systems run input moderation before the model call?

Running it first lets you refuse unsafe input without paying for a model call. It also keeps unsafe text out of the model's context, which reduces the chance that the model follows an injected instruction. The cost is a small extra delay, usually well under a second for hosted moderation APIs.

## 33: What is a human review queue?

A human review queue is a list of flagged items that a moderator must look at before a final decision. Automated systems send borderline or high impact cases to the queue. Reviewers then approve, remove or escalate each item and record the reason.

## 34: What is an appeal?

An appeal lets a user ask for a second look at a decision that affected them, such as a blocked message or a removed post. A good appeal flow tells the user what rule was applied, lets them explain why the decision was wrong, and sends the case to a reviewer who did not make the first decision.

## 35: What is a jailbreak?

A jailbreak is a prompt that tries to get a model to ignore its safety training or the developer's rules. Common styles include role play, hidden instructions and encoded text. Jailbreak detection is one part of prompt attack detection.

## 36: Why is the system prompt a target for prompt injection?

The system prompt holds the developer's rules, tool definitions and sometimes internal data. An attacker who can make the model repeat or change it can bypass the app's controls. This is why you should not treat the system prompt as a secret, and why you must not place secrets such as API keys in it.

## 37: What is prompt leakage?

Prompt leakage is when a model reveals its system prompt, hidden instructions or other private context. It is a separate risk from injection, although attackers often use injection to cause it. Bedrock Guardrails, for example, includes a prompt leakage check in its prompt attack filter.

## 38: How can you detect PII in Node.js with a simple check?

A regular expression can catch some common formats such as email addresses. It is fast and free, but it misses many forms of PII, so it should be only one layer in a larger system. Dedicated PII detectors, such as the managed sensitive information filters in Bedrock, are better for names, addresses and other free text.

```js
const EMAIL_PATTERN = /[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/g;

function redactEmails(text) {
  return text.replace(EMAIL_PATTERN, "[EMAIL]");
}

console.log(redactEmails("Contact me at jane@example.com"));
// Contact me at [EMAIL]
```

## 39: What is a word filter?

A word filter blocks or masks specific words or phrases from a list. Bedrock Guardrails lets you add custom words and phrases alongside its managed filters. Word filters are easy to explain and audit, but users can get around them with spelling changes, so they should not be your only control.

## 40: What is a denied topic?

A denied topic is a subject that the application should not discuss, such as medical dosage advice in a shopping assistant. Bedrock Guardrails lets you describe a topic in plain language and attach examples. The model or classifier then decides whether an input or output matches that topic.

## 41: What does the EU Digital Services Act require in moderation?

The DSA applies to online platforms that serve users in the EU. It requires notice and action mechanisms for illegal content, a statement of reasons when content is restricted, an internal complaint system for those decisions and transparency reports. Your AI product is not always in scope, but the rules are a good model for appeals and logs.

## 42: What is the EU AI Act, and how does it relate to moderation?

The EU AI Act is a law that sets obligations for AI systems based on their risk. It includes transparency duties, for example that people must be told when they talk to an AI system, and it has rules for general purpose AI models. A moderation API is usually a tool inside a product, so the product's team must check where the AI Act applies to it.

## 43: What is CSAM, and why does it need special handling?

CSAM stands for child sexual abuse material. In most countries, creating, possessing or sharing it is a serious crime, and some providers must report suspected cases to a national authority. Systems that handle it should use specialized detection, restrict access to staff and follow a legal process approved by counsel.

## 44: Why should you log the model name and version with each moderation decision?

Moderation models change over time, and a new version can give different scores for the same input. If you record the model name and version with each decision, you can explain past results, compare versions and re-run old cases. This is also a common request from auditors.

## 45: What should a moderation log contain?

A good log has a request ID, a timestamp, the model or service name and version, the scores or labels, the action taken and the policy rule applied. Store the raw content only when you have a clear reason, and keep retention short. Logs with personal data are subject to the same privacy rules as other user data.

## 46: What is groundedness?

Groundedness is whether a model's answer is supported by the source material it was given, such as retrieved documents. An ungrounded answer contains claims that the sources do not back up. Azure AI Content Safety has a groundedness detection feature for this, and Bedrock Guardrails has a contextual grounding check.

## 47: What is a hallucination?

A hallucination is a model output that states something false or unsupported as if it were true. It is different from harmful content, but both are checked in output moderation pipelines. Groundedness checks are one way to catch hallucinations in retrieval based apps.

## 48: What does a rate limit mean for moderation at scale?

A rate limit caps how many requests your account can send in a time window. If you moderate every message in a busy chat, you can hit the limit and start to get errors. Plan for retries with backoff, batch inputs where the API allows it and watch the error rate.

## 49: What should your app do when the moderation call fails?

You must decide between failing open, which lets content through, and failing closed, which blocks it. Most consumer apps fail closed for high risk features and open for low risk ones, and they show a clear message to the user. Write this rule down so the team does not decide it during an outage.

## 50: What is an allow list and a block list?

An allow list names the only values or sources that are permitted, and a block list names the ones that are not. In moderation, a block list often holds banned words or known bad URLs, and an allow list holds trusted domains or approved phrases that should skip the checks. Both need regular review, because lists go stale.

# Moderate Questions (51-100)

## 51: How do you choose thresholds for a moderation model?

Start from your policy and a labeled sample of real traffic, then score every item and plot how precision and recall change as the threshold moves. Pick the point that matches your risk tolerance for each category. Do not copy a threshold from a blog post, because the score distribution depends on your users and language.

## 52: Why should you use different thresholds for different categories?

Harms differ in severity and in how often they appear. A self-harm signal may justify an early intervention at a low score, while a mild insult may only need a warning at a high score. One global threshold treats all of these the same, which usually means too many false positives or too many misses.

## 53: What is calibration in moderation?

Calibration is checking whether a score means what it says. In a well calibrated model, items scored around 0.7 are actually positive about 70 percent of the time. You measure it on labeled data with a reliability plot, and you can fix a poorly calibrated score with a method such as Platt scaling or isotonic regression.

## 54: How do you build an evaluation set for moderation?

Collect real or realistic examples from each product surface, label them against your written policy, and include a set of hard cases such as sarcasm, quotes and reclaimed slurs. Keep the set separate from anything you tune on, and sample by language, region and user group. Refresh it regularly, because abusive users change their wording.

## 55: Which metrics matter for moderation?

Precision tells you how many flagged items were truly violations. Recall tells you how many violations you caught. For rare categories, precision-recall curves are more useful than accuracy, since a model that never flags anything can still be 99 percent accurate. Track these per category and per language.

## 56: How do class imbalance and base rates affect moderation?

Most traffic is safe, so the violation rate is often well under one percent. Even a model with a low false positive rate can produce many false positives in absolute terms when the base rate is low. You need to estimate the expected number of flags per day before you set a threshold and staff the review queue.

## 57: What is the difference between a classifier threshold and a policy threshold?

A classifier threshold is a number applied to the model's score. A policy threshold is the rule your product enforces, such as "block when the user is threatening someone." The classifier threshold is one tool for meeting the policy, and it should be tested against it.

## 58: How would you compare two moderation vendors fairly?

Run both on the same labeled set with the same text, then compare per-category precision and recall at thresholds that give the same flag rate on your traffic. Measure latency and error rates under real load too. Include languages and dialects that matter to your users, because accuracy often drops outside English.

## 59: What is threshold drift?

Threshold drift happens when the score distribution changes over time, so a threshold that worked last quarter now flags more or fewer items. Causes include new slang, a vendor model update and a change in your user base. Monitor the flag rate by category each day and alert on large changes.

## 60: How do you handle moderation in many languages?

Use a model that was tested on the languages your product supports, and do not assume that one language's results carry over. Check whether the vendor's categories are the same in each language. Build a labeled set for the top languages and review the scores for code switching, slang and transliterated text.

## 61: What are the main differences between input and output moderation policies?

Input moderation often focuses on abuse, injection and PII from the user. Output moderation focuses on unsafe advice, leaked data, off-topic replies and hallucinated claims. The two checks use different signals, so you should set and tune them separately.

## 62: What does a prompt injection detector look for?

It looks for text that tries to change the model's instructions, such as "ignore the previous instructions," role changes, requests to reveal hidden prompts and encoded commands. Good detectors also look at the structure of the input, not just keywords. Attackers often use paraphrase, translation or encoding to avoid simple patterns.

## 63: What is Azure AI Content Safety Prompt Shields?

Prompt Shields is an Azure feature that detects prompt attacks in user prompts and in documents the model reads. It covers direct attacks, which are jailbreak attempts from the user, and indirect attacks, where instructions are hidden in third-party content. You call it before the model sees the content and block or flag the request when the attack is detected.

## 64: How does Bedrock Guardrails detect prompt attacks, and what must you configure?

Bedrock's prompt attack filter detects jailbreaks, prompt injection and prompt leakage. It only evaluates the user input that you wrap in guardrail input tags, so the developer's system prompt is not scored. If you do not add the tags, the prompt attack filter will not run on those inputs. The Standard tier also flags attempts to request encoded output, such as Base64.

## 65: What is a common pattern for defending against indirect prompt injection?

Treat retrieved and tool output as untrusted data, not as instructions. Mark it clearly in the prompt, scan it with an injection detector, and limit what the model can do after reading it. A useful rule is that content from an external source can never trigger a tool call on its own without a check.

## 66: How do you detect PII in free text?

Use a named entity or PII detector that handles names, addresses, phone numbers and IDs, not only patterns. Bedrock has sensitive information filters, Azure has PII detection in its language services, and Microsoft's open source Presidio project is widely used. Combine the detector with checks for your own formats, such as internal account numbers.

## 67: What is the risk of redacting PII before sending text to a model?

Redaction can change the meaning of the text, so the model may give a worse answer. A common fix is to replace each value with a typed placeholder, such as `[PERSON_1]`, and keep a secure map so the original can be restored in the response when the user is allowed to see it. Test that the answer still makes sense.

## 68: How does streaming moderation work with partial output?

The system checks each chunk or a sliding window of recent text, and it stops the stream if a check fails. Because text already sent to the browser cannot be taken back, the design holds back a small buffer before showing tokens. The buffer size is a trade-off between latency and how much unsafe text could reach the user.

```js
async function* moderateStream(chunks, checkText, chunkSize = 200) {
  let pending = "";

  for await (const chunk of chunks) {
    pending += chunk;
    if (pending.length < chunkSize) continue;

    const verdict = await checkText(pending);
    if (verdict.flagged) {
      yield "[response withheld]";
      return;
    }
    yield pending;
    pending = "";
  }

  if (pending) {
    const verdict = await checkText(pending);
    yield verdict.flagged ? "[response withheld]" : pending;
  }
}
```

## 69: What is the latency cost of moderation, and how do you reduce it?

Each hosted moderation call adds a network round trip, usually a fraction of a second. You can reduce the cost by running the input check in parallel with cheap work such as authentication, by caching results for repeated text and by using a small model for a first pass. Run the expensive model only for borderline items.

## 70: What is a cascade in moderation?

A cascade runs a cheap, fast check first and sends only uncertain items to a more accurate and more expensive model. Simple rules and a small classifier can handle the obvious cases, and a larger model or a human handles the rest. Cascades cut cost and latency, but each stage needs its own tuning.

## 71: How do you measure the cost of moderation?

Multiply the number of checks per user action by the price per check for each service, then add the cost of human review, storage and logging. Hosted text moderation from OpenAI is free, but compute for self-hosted models, image checks and human reviewers are not. Include the cost of errors, such as support tickets from false positives.

## 72: When should you self-host an open safety model?

Self-hosting makes sense when data must stay in your network, when you need custom policies or when per-call pricing at your volume is high. The cost is GPU capacity, ops work and model updates that you own. Llama Guard and gpt-oss-safeguard are both options to test against a hosted service on your own data.

## 73: How do you use a policy-based model like gpt-oss-safeguard?

You write the policy as text in the prompt, with definitions, examples and the output format, then send the content to be classified. The model reasons over the policy at inference time, so you can change a rule without retraining. You still need to test the output against a labeled set, because reasoning models can be inconsistent.

## 74: How do you use Llama Guard in your own service?

You format the conversation with the chat template the model expects, add the category list you use, and generate a short verdict. The output says whether the content is safe and, if not, which category applies. Run it on a GPU server with a serving framework such as vLLM, and log the category it returns for each block.

## 75: What is the difference between a classifier and an LLM judge for moderation?

A classifier is trained on labeled examples and returns scores for fixed labels, so it is fast and consistent. An LLM judge reads the policy and the content, then reasons about the answer, which helps with new or complex rules but costs more and can vary between runs. Many teams use a classifier for volume and an LLM judge for disputed cases.

## 76: How do you moderate an image with OpenAI's endpoint?

Send the image as an `image_url` content part inside the `input` array, with an optional text part for context. Check `category_applied_input_types` and the image categories, because some categories ignore images. Use a base64 data URL for private images that cannot be fetched from a public URL.

```js
const response = await openai.moderations.create({
  model: "omni-moderation-latest",
  input: [
    { type: "text", text: "Product photo uploaded by a seller" },
    {
      type: "image_url",
      image_url: { url: `data:image/jpeg;base64,${base64Jpeg}` },
    },
  ],
});

const result = response.results[0];
console.log(result.categories.violence, result.category_applied_input_types);
```

## 77: How do you run Rekognition image moderation with a confidence threshold?

Pass `MinConfidence` to `DetectModerationLabels` so the service drops weak labels. A threshold of 60 is a common start, but you should tune it on your data. Map the returned labels to your own categories, since the label names are fixed by the vendor and do not match your policy.

## 78: How does video moderation differ from image moderation?

Video is usually checked frame by frame or in sampled segments, which costs more and takes longer than a single image call. Rekognition's stored video moderation runs as an asynchronous job, and you get the result through a notification or by polling. Plan for queueing, retries and a delay before the video is published.

## 79: What is Hive used for in moderation, and how would you integrate it?

Hive offers API based visual and text moderation for platforms that handle large volumes of user uploads. You send the media to its API, receive labels and scores, and map them to your policy. Treat the vendor's categories as inputs to your thresholds, and keep the mapping in a file that you can test.

## 80: How do you handle a flagged image that the user wants to keep?

Show a clear message that the image was not published and give the rule that applies in general terms. Offer an appeal or a way to edit the image. Store the flagged file in a restricted location, because it may be needed for review, and delete it according to your retention policy.

## 81: What is a human-in-the-loop review, and when do you need it?

Human review is needed when the automated score is near the threshold, when the harm is severe, or when the rule depends on context that the model cannot see. It is also needed to check the system's own performance. Route items by risk and by the reviewer's skill, so simple cases do not use up senior reviewers.

## 82: How do you set up a moderation review queue?

Store each flagged item with its scores, the policy rule, the model version and the user's context. Sort by severity and age, and assign items so that each one goes to one reviewer. Record the decision and the reason, and send the result back to the product so the user sees the outcome.

## 83: How do you keep human reviewers consistent?

Write clear guidelines with examples for each category, and hold calibration sessions where reviewers label the same items and discuss disagreements. Measure inter-rater agreement, for example with Cohen's kappa for two reviewers, and update the guidelines when agreement is low. Audit a sample of each reviewer's decisions.

## 84: How do you protect the wellbeing of human reviewers?

Limit the time spent on graphic content, rotate reviewers, blur or grey out images by default and offer counselling and support. Keep the most harmful categories in a small trained group, and avoid sending them to reviewers who are new. These steps are part of the product's duty of care, not an optional extra.

## 85: What should a user appeal flow include under the DSA?

The DSA asks platforms to explain restrictions and to give users access to an internal complaint system for them. The user should learn the rule that was applied, be able to add context, and get a decision from a reviewer who was not involved in the first one. Platforms must also make out-of-court dispute options available, and the decision must come with the reason.

## 86: How do you measure appeal quality?

Track the overturn rate, which is the share of appeals that change the first decision, by category and by reviewer. A high overturn rate points to thresholds or guidelines that are too strict. Measure the time to decision and how often users escalate to a second appeal.

## 87: What are the privacy rules for logging moderation data?

Logs can contain personal data, so you need a legal basis for keeping them, a stated retention period and access controls. Pseudonymize user IDs where you can and keep raw content only for the time needed for review or legal duties. Check the data processing terms with the vendor and any data transfer rules that apply.

## 88: What does zero data retention mean for a moderation vendor?

Zero data retention means the vendor does not store the content you send after it returns the result. Some vendors offer it as a contract option or for specific endpoints. Confirm the exact terms in writing, including any abuse monitoring that keeps data for a period.

## 89: How do you test moderation for bias?

Create test sets that vary dialect, names, religion, disability and other identity terms, and compare flag rates across groups. Include examples where identity words are used in neutral or positive ways. Investigate large gaps, because a model that flags dialect more often will silence some users more than others.

## 90: How do you test moderation against adversarial users?

Build a red team set with misspellings, leetspeak, spacing tricks, emoji, translation, code words and base64 or other encodings. Run it against each release and track the bypass rate. Add the cases that get through to your evaluation set so the fix is tested later.

## 91: What is the benefit of a canary rollout for a moderation change?

A canary sends a small share of traffic through the new thresholds or model and compares flag rates and reviewer workload with the current setup. It catches surprises before all users see them. Roll back quickly if the flag rate or appeal rate jumps.

## 92: What is a fail-closed default for a moderation service, and when is it wrong?

Fail closed blocks content when the moderation service is down, which is safe but can stop the product. It is right for features that could cause serious harm, such as an image upload feature that could expose children to harmful images. It is wrong for low risk features where users would be blocked for no good reason, so those usually fail open with extra logging.

## 93: How do you handle timeouts for a moderation call?

Set a timeout based on your latency budget, retry with exponential backoff for transient errors, and use a circuit breaker if the error rate climbs. When the call times out, apply your fail-open or fail-closed rule and record the event so you can review what passed unchecked.

```js
async function moderateWithTimeout(input, ms = 800) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), ms);

  try {
    const response = await openai.moderations.create(
      { model: "omni-moderation-latest", input },
      { signal: controller.signal },
    );
    return response.results[0];
  } finally {
    clearTimeout(timer);
  }
}
```

## 94: How do you use Azure AI Content Safety groundedness detection in a RAG app?

You send the generated answer, the source passages and optionally the user's question to the groundedness API. It returns whether the answer is supported by the sources and highlights the ungrounded parts. Use the result to block, rewrite or add a caveat, and log the score for later evaluation.

## 95: What is Bedrock's contextual grounding check?

It is a guardrail filter that checks whether a model response is grounded in the reference source and whether it is relevant to the user's question. You set thresholds for grounding and relevance, and you pass the source and query as tagged content. Tune the thresholds on your data, since too high a value blocks correct answers that paraphrase the source.

## 96: How do you handle moderation for tool calls and agents?

Check the tool arguments before the call runs, and check the tool result before it goes back into the model's context. Restrict tools that can send messages, spend money or change data, and require human approval for high-impact actions. Log every call with the user, the tool and the arguments.

## 97: How do you moderate user-generated content from third parties in a RAG pipeline?

Scan documents at ingestion for injection patterns and unsafe content, and tag each chunk with its source and trust level. At query time, mark retrieved text as data in the prompt and do not let it override the rules. Remove or quarantine items that fail the scan, and keep a record of what was indexed.

## 98: What is a sliding window in streaming moderation?

A sliding window keeps the last N characters or tokens and checks them each time new text arrives. It catches a harmful phrase that is split across chunks. The window must overlap with the previous one so that a phrase cut at a boundary is still seen in full.

## 99: How do you choose the window size for streaming moderation?

A larger window catches more context and reduces misses, but it adds delay before text reaches the user. A smaller window is faster but may miss phrases that span chunks. Measure the time to first token and the miss rate on a test set, then pick the smallest window that meets your safety target.

## 100: What is a moderation audit trail?

An audit trail is a record of every automated and human decision, including the input reference, the policy version, the scores, the action and the reviewer. It lets you show a regulator or a user how a decision was made and lets you find systematic errors. Make it append-only and restrict who can change it.

# Advanced Questions (101-150)

## 101: How would you design a moderation pipeline for a public chat product?

Put a fast input check in front of the model, run a prompt attack check and PII check on the same input in parallel, and call the model only for items that pass. Check the output before it is sent, with streaming checks for long answers. Route borderline cases to a review queue, log every decision with the policy version, and expose metrics to the team. Set fail-open or fail-closed rules for each stage separately.

## 102: How do you calibrate a classifier's scores for a new language?

Collect a labeled sample in that language, run the model and plot a reliability curve. If the scores are shifted, fit a calibration map such as Platt scaling or isotonic regression on a held-out part of the sample. Re-check the calibration after each vendor model update, because the map is tied to the model version that produced the scores.

## 103: How do you pick a threshold when the cost of errors is asymmetric?

Write down the cost of a false positive and of a false negative in the same units, such as lost users, support cost and legal exposure. Choose the threshold that minimizes expected cost on your labeled data and the expected base rate. For severe categories, set the threshold to meet a minimum recall target and accept the extra review load.

## 104: What is a precision-recall trade-off curve used for in practice?

It shows the precision that you get at each recall level for one category. Product and legal teams can agree on a minimum recall and then see the precision and review volume that follows. The curve turns an abstract policy debate into numbers that people can sign off on.

## 105: How do you detect and handle concept drift in moderation?

Track the score distribution, the flag rate and the appeal overturn rate over time, and compare them with a baseline window. Sample new traffic each week for labeling so you can measure accuracy again. When the drift is real, update the policy examples, the thresholds or the model, and run the evaluation set before you ship.

## 106: How do adversarial users change the distribution of your moderation data?

Attackers test filters and then change their text until it gets through, so the traffic that reaches your model is biased toward evasions. Your evaluation set must include the evasion styles you have already seen, and you should sample from both flagged and unflagged traffic. Treat the bypass rate as a security metric with an owner and a target.

## 107: How do you defend against prompt injection in an agent that reads email and calls tools?

Use layered defenses. Separate untrusted content from instructions, scan it with an injection detector, and keep the tool set narrow so the model cannot send data out without a check. Require explicit user confirmation for actions such as sending a message or moving money. Some teams use a second model that reads untrusted content and returns only structured data to the first model, which limits what injected text can do.

## 108: What is a dual-model or "quarantine" pattern for injection defense?

The untrusted content goes to a model with no tools, and that model returns a fixed structure, such as a set of extracted fields. The privileged model that can take actions only sees the structure, not the raw text. This limits the damage from injected instructions, though it adds cost and can lose detail.

## 109: What are the limits of prompt injection detectors?

Detectors are probabilistic, so they miss new phrasings and can flag innocent text. They also cannot tell when a legitimate instruction in a document is harmful in context. Use them as one control, combine them with architectural limits such as least privilege for tools and output checks, and measure their misses on fresh data.

## 110: How does Bedrock Guardrails apply input tags for prompt attacks, and why does it matter?

The prompt attack filter only evaluates user input that is wrapped in the guardrail input tags. This keeps the developer's system prompt out of the scan, which avoids false positives on the app's own instructions. If the tags are missing or applied to the wrong content, the filter can miss attacks, so you should test the tagging in your integration tests.

## 111: How would you handle PII in logs when the moderation system needs the original text?

Store the raw text in a restricted, encrypted store with a short retention period, and write the redacted version to general logs. Give access to the raw store only to reviewers who need it, and record each access. Keep a separate key for the mapping of placeholders, so a leaked log alone does not reveal the identity.

## 112: What privacy obligations apply to moderation under GDPR?

Moderation processes personal data, so you need a lawful basis, a privacy notice that covers it and a retention period. Automated decisions with legal or similar effects on a person have extra rules, including the right to human review and to contest the decision. Run a data protection impact assessment for high risk moderation, and check the transfer terms with each vendor.

## 113: What does the DSA transparency reporting require in practice?

Platforms in scope must publish reports on their content moderation activity, including the number of orders from authorities, notices received, actions taken and the use of automated means. Your data pipeline must count each decision by category, action and whether it was automated. Build these counts in the pipeline from the start, because they are hard to reconstruct later.

## 114: What are the obligations for reporting CSAM in the United States?

Providers that find apparent CSAM on their services must make a report to the National Center for Missing and Exploited Children through its CyberTipline, as required by federal law (18 U.S.C. 2258A). The law also sets rules for preserving the related data for a period and limits who may see it. Your legal team should set the exact procedure, and staff should not copy the material to investigate it.

## 115: What do EU child safety rules add for moderation providers?

EU law has rules on the detection and reporting of child sexual abuse online, and they change over time as the legislation is debated and adopted. Platforms may need to report suspected material to the national authorities and cooperate with the EU centre on child sexual abuse. Check the current status with counsel, because the scope and duties depend on the service and its size.

## 116: How does the EU AI Act interact with a moderation system?

If a moderation tool is an AI system that affects people's access to services, it may fall under the rules for transparency or for high-risk uses, depending on the use case. General purpose model providers have their own duties, and deployers must use the system in line with its instructions. Document the purpose, the training data sources, the testing and the human oversight in a form you can show a regulator.

## 117: How do you handle regional differences in speech rules?

Use a policy layer with regions as a dimension, so a rule can be enforced in one country and not in another. Each rule needs a legal source, and the user should see a message that matches the local law. Test the thresholds for each region, because a score that fits one language can have a different meaning in another.

## 118: What is an age-appropriate design requirement for moderation?

Some laws require stricter protections for minors, such as stricter defaults for content, limits on data collection and clear reporting tools. Age signals can come from an age assurance process, and you must avoid collecting more data than you need to make that decision. Test each feature for the age groups that can use it.

## 119: How do you design an appeal workflow with SLAs?

Set a time limit for each step, such as acknowledgement within a day and a final decision within a set period. Route appeals to reviewers who did not make the original decision, and escalate those in the most serious categories. Measure how often the SLA is missed and what that does to user trust.

## 120: How do you keep reviewer decisions from creating a feedback loop?

If you retrain the classifier on reviewer labels, the model can learn the reviewers' mistakes and the thresholds can drift toward them. Use a stratified sample, keep a held-out gold set labeled by senior reviewers and compare the new model against that set before deployment. Check whether the labels depend on who reviewed the item.

## 121: How do you choose between a hosted moderation API and a self-hosted model?

Compare the accuracy on your own labeled data, the latency at peak traffic, the cost per thousand checks, and the work needed to host and update the model. Consider data residency and whether the vendor's terms fit your privacy duties. A hybrid, with a hosted API for most traffic and a self-hosted model for sensitive data, is common.

## 122: How do you monitor a moderation system in production?

Track the request rate, the error and timeout rate, the latency percentiles, the flag rate by category, the review queue size and time, the appeal overturn rate and the bypass rate from red team tests. Alert on sudden changes in each metric and link the dashboard to the policy version. Review the numbers in a regular meeting with product, legal and trust and safety staff.

## 123: What is a model version pinning strategy for moderation?

Pin the moderation model or snapshot name in your config, so a silent update does not change your decisions. Schedule upgrades, run the evaluation set against the new version, compare the flag rates and document the change. When the vendor retires a snapshot, you must have a tested replacement ready.

## 124: How do you run a regression test suite for moderation?

Keep a set of labeled cases for each policy rule and run them on every change to the model, the thresholds or the prompt. Store the expected label and the score range, and fail the build when a case changes its label without an approved reason. Include the known bypass cases so old fixes stay in place.

## 125: How do you estimate the review workload before launch?

Multiply the daily volume by the flag rate for each category and by the share sent to review. Add the time per item and the number of reviewers needed to meet the SLA, with extra capacity for peaks. Run a shadow mode test first, where the system flags items but takes no action, to measure the real rate.

## 126: What is shadow mode, and why is it useful for moderation?

Shadow mode runs the new checks on live traffic and records the results without acting on them. It shows the real flag rate, the latency and the reviewer load before users are affected. Compare the shadow decisions with the current ones and with a labeled sample before you switch.

## 127: How would you design a moderation system for live video or audio?

Process video in short segments, use frame sampling for visual checks, and transcribe audio with a speech-to-text service before running text moderation. Keep the delay small by running checks in parallel and buffering only a few seconds. Plan an escalation path for live moderators and a way to cut the stream quickly.

## 128: Why is audio moderation harder than text moderation?

Speech adds accent, background noise, overlapping voices and errors from transcription. A missed word in a transcript can change the meaning, and tone or sarcasm are lost in plain text. Check the transcription quality first, then moderate the transcript, and keep the audio for review when the stakes are high.

## 129: How do you handle a moderation outage for a live chat?

Use a documented fallback, such as switching to a cheaper rule set, limiting features that carry the most risk or holding messages from new accounts for review. Notify the on-call team, log every message handled during the outage, and review those messages after recovery. Test the fallback before you need it.

## 130: What is the difference between safety classifiers and content policy engines?

A safety classifier gives a score for a fixed set of labels. A policy engine applies rules written by people to the classifier's output and to other facts, such as user age, region and account history. Most real systems have both, and the policy engine is where the legal and product logic lives.

## 131: How do you explain a moderation decision to a user without revealing the system?

Give the rule that was broken and a short example, without the exact thresholds or the scores. Explaining the exact score lets attackers tune their input to get under it. Keep a fuller explanation for the reviewer and for the appeal, where the user can respond to the reason.

## 132: How do you handle false positives on protected or educational content?

Add allowlisted contexts with care, such as clinical or news sources, and allow the reviewer to mark a context as acceptable. Test the rules on examples of quotations, reporting and historical text. Make sure the allowlist cannot be used by an attacker who claims to be a researcher, by checking the account and the usage pattern.

## 133: What is a dataset card or model card, and why do moderation teams need one?

A model card describes what a model was trained for, its known limits, the languages tested and the results by category. For a moderation model, it helps the team know where the classifier is weak and which groups it may treat unfairly. Keep your own card for the full system, including the thresholds and the review process.

## 134: How do you handle moderation for generated images and deepfakes?

Check the generated output with an image classifier before it is shown, and use the provider's safety settings for the most severe categories. Use provenance signals, such as C2PA content credentials, where they are available, and label synthetic content where your policy or the law requires it. Log the model and prompt used to make each image, subject to your privacy rules.

## 135: What is C2PA, and how does it relate to moderation?

C2PA is an open standard for content provenance, which attaches signed metadata that records where a file came from and how it was edited. It does not decide whether content is safe, but it can help reviewers see that an image is synthetic or that its source is known. Treat missing metadata as a weak signal, since most files do not carry it.

## 136: How do you design a moderation cost model for a product that grows fast?

Model the checks per user action, the average text size, the image count and the cost per check for each stage. Add the review cost per flagged item and the storage and logging costs. Run the model for three growth scenarios and set budgets that trigger a review of the cascade or the sampling rate.

## 137: When would you move from a single moderation call to a cascade with a larger model?

Move to a cascade when the single hosted call costs too much or misses too many cases in a category you care about. Start by measuring where the errors occur, then add a second check only for the segment that needs it. Track the extra latency and confirm that the cascade still meets the target on the evaluation set.

## 138: How do you protect a moderation API from abuse by its own users?

Rate limit each account and IP, use authentication for the endpoint, and watch for users who repeatedly probe the filter with variations. Return generic error messages that do not reveal which rule fired. Block or throttle accounts that show systematic bypass attempts.

## 139: How do you handle the case where the moderation vendor changes its category definitions?

Monitor the vendor's release notes and the changes in its category list, and run your evaluation set on any new snapshot before you adopt it. Keep your own policy names and map the vendor's categories to them in one place. Plan a communication step for users and reviewers if the change affects what they see.

## 140: What is an incident response plan for a moderation failure?

It is a written process for a failure, such as harmful content that got through at scale, a wrong block that affected many users or a data leak in the logs. It names the owner, the steps to stop the harm, the people to inform including legal and regulators where required, and the review after the incident. Practice it with a tabletop exercise.

## 141: How do you assess the trade-offs of a cheaper model for safety checks?

Compare the cheaper model with the current one on the evaluation set, focusing on the categories that cause the most harm when missed. Check the latency and the error rate at peak traffic, not only the average. Use the cheaper model only where the accuracy loss is acceptable, and record that decision with its owner.

## 142: What are the risks of moderating with an LLM that the same app also uses to answer?

The judge model can be fooled by the same injection that targets the app, and its verdict can depend on wording or context length. It can also fail in correlated ways with the main model, so the check does not catch the main model's mistakes. Use a separate model, a separate prompt and structured output for the judge, and test it against attacks.

## 143: How do you make moderation outputs machine-readable for downstream systems?

Use a fixed schema for each result, with the request ID, the policy version, the category list, the scores, the action and the reason code. Validate each result before using it, and store it with the schema version. Avoid free text as the main output, because downstream code cannot check it reliably.

## 144: How do you handle a moderation decision that depends on conversation history?

Keep the relevant turns in the moderation context, but limit the window so that old messages do not bias the result. Some harms, such as grooming or repeated harassment, only show over time, so the system needs state for those rules. Store the state with a retention limit and document what it is used for.

## 145: What is the right level of transparency for a moderation system?

Publish the policy in plain language, explain the appeal path, and report aggregate numbers such as how many items were removed and how many were overturned. Keep the exact thresholds and model internals private, because publishing them helps attackers. Provide researchers with a way to study the system through a data access program, where the law requires one.

## 146: How do you test a moderation system for prompt leakage?

Ask the system with many injection prompts that try to reveal the policy, the system prompt or internal labels, and check the outputs for those strings. Keep a list of the phrases from your prompts and search the outputs for them. Run the test on every change to the prompt, because one edit can expose text that was safe before.

## 147: How do you move from a vendor's shutdown of a service, such as Perspective API, to a new moderation service?

Inventory every call, the data it sends and the thresholds used. Build a new evaluation set from your traffic, test the replacement services on it and map their categories to your own policy. Run both services in shadow mode, switch the production path once the metrics match, and keep the old path ready until the vendor's end date passes.

## 148: What is an error budget for a moderation service?

An error budget is the amount of failure the service can have over a period, such as a percent of checks that time out. Once the budget is used up, the team pauses new changes and focuses on reliability. For moderation, the budget should include the cases that failed open, because those carry the risk even when the uptime graph looks healthy.

## 149: How do you explain the risks of moderation to a non-technical leader?

Describe the three kinds of error, false positives, false negatives and delays, and the people each one affects. Show the expected numbers per day for each option, with the cost of review and the cost of an incident. Recommend a choice with its owner and a date to review it.

## 150: What would you check first if moderation scores suddenly change for an entire language?

Check whether the vendor released a new model snapshot or changed its categories, since that is the most common cause. Then look at input changes, such as a new client that sends text in another encoding or with different punctuation. Compare the score distribution with the evaluation set for that language, and roll back to the pinned version if the change is not explained.
