# Batch APIs and Async Inference Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers provider batch APIs (OpenAI, Anthropic, Gemini, Vertex AI, Amazon Bedrock, Groq and Mistral), the discounts and limits they offer, how to track and retry jobs, and how to build your own async inference pipeline with a job queue. The answers reflect the provider docs as checked in December 2026. Provider limits change often, so confirm current numbers before you rely on them.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a batch API for LLMs?](#1-what-is-a-batch-api-for-llms)
- [2: How is a batch job different from a normal synchronous request?](#2-how-is-a-batch-job-different-from-a-normal-synchronous-request)
- [3: Which providers offer a batch API for model inference?](#3-which-providers-offer-a-batch-api-for-model-inference)
- [4: What is the typical discount for batch inference?](#4-what-is-the-typical-discount-for-batch-inference)
- [5: What does a custom_id do in a batch request?](#5-what-does-a-custom_id-do-in-a-batch-request)
- [6: What is the JSONL format and why do batch APIs use it?](#6-what-is-the-jsonl-format-and-why-do-batch-apis-use-it)
- [7: What is the OpenAI Batch API workflow?](#7-what-is-the-openai-batch-api-workflow)
- [8: What does completion_window mean in OpenAI batches?](#8-what-does-completion_window-mean-in-openai-batches)
- [9: What are the OpenAI batch statuses?](#9-what-are-the-openai-batch-statuses)
- [10: What are the main OpenAI batch size limits?](#10-what-are-the-main-openai-batch-size-limits)
- [11: How long are OpenAI batch output files kept?](#11-how-long-are-openai-batch-output-files-kept)
- [12: How do you cancel an OpenAI batch?](#12-how-do-you-cancel-an-openai-batch)
- [13: What does the Node.js code for creating an OpenAI batch look like?](#13-what-does-the-nodejs-code-for-creating-an-openai-batch-look-like)
- [14: How do you read the results of a completed OpenAI batch?](#14-how-do-you-read-the-results-of-a-completed-openai-batch)
- [15: What is the Anthropic Message Batches API?](#15-what-is-the-anthropic-message-batches-api)
- [16: How is an Anthropic batch request shaped?](#16-how-is-an-anthropic-batch-request-shaped)
- [17: What are the Anthropic batch processing states?](#17-what-are-the-anthropic-batch-processing-states)
- [18: What are the four Anthropic result types?](#18-what-are-the-four-anthropic-result-types)
- [19: How long does Anthropic keep batch results?](#19-how-long-does-anthropic-keep-batch-results)
- [20: What is the maximum size of an Anthropic batch?](#20-what-is-the-maximum-size-of-an-anthropic-batch)
- [21: How do you read results from an Anthropic batch in Node.js?](#21-how-do-you-read-results-from-an-anthropic-batch-in-nodejs)
- [22: What is Google Gemini Batch Mode?](#22-what-is-google-gemini-batch-mode)
- [23: How do you send requests to Gemini Batch Mode?](#23-how-do-you-send-requests-to-gemini-batch-mode)
- [24: How do you create a Gemini batch job in Node.js?](#24-how-do-you-create-a-gemini-batch-job-in-nodejs)
- [25: What are the Gemini batch job states?](#25-what-are-the-gemini-batch-job-states)
- [26: Is Gemini batch job creation idempotent?](#26-is-gemini-batch-job-creation-idempotent)
- [27: What is Vertex AI batch prediction?](#27-what-is-vertex-ai-batch-prediction)
- [28: What input formats does Vertex AI batch prediction accept for Gemini?](#28-what-input-formats-does-vertex-ai-batch-prediction-accept-for-gemini)
- [29: What is Amazon Bedrock batch inference?](#29-what-is-amazon-bedrock-batch-inference)
- [30: What fields does a Bedrock batch input record contain?](#30-what-fields-does-a-bedrock-batch-input-record-contain)
- [31: What does the Bedrock CreateModelInvocationJob request need?](#31-what-does-the-bedrock-createmodelinvocationjob-request-need)
- [32: Does Bedrock batch inference support tool calling?](#32-does-bedrock-batch-inference-support-tool-calling)
- [33: How do you create a Bedrock batch job in Node.js?](#33-how-do-you-create-a-bedrock-batch-job-in-nodejs)
- [34: What are Groq's batch API endpoints?](#34-what-are-groqs-batch-api-endpoints)
- [35: What are the Groq batch limits and completion windows?](#35-what-are-the-groq-batch-limits-and-completion-windows)
- [36: What does Mistral's batch inference look like?](#36-what-does-mistrals-batch-inference-look-like)
- [37: What does the Mistral batch output look like?](#37-what-does-the-mistral-batch-output-look-like)
- [38: What is OpenAI background mode?](#38-what-is-openai-background-mode)
- [39: How do you start an OpenAI background response?](#39-how-do-you-start-an-openai-background-response)
- [40: How do you wait for a background response to finish?](#40-how-do-you-wait-for-a-background-response-to-finish)
- [41: How do you cancel a background response?](#41-how-do-you-cancel-a-background-response)
- [42: What is a polling loop and when should you use one?](#42-what-is-a-polling-loop-and-when-should-you-use-one)
- [43: What is a webhook for batch jobs?](#43-what-is-a-webhook-for-batch-jobs)
- [44: Why do you need idempotency in batch code?](#44-why-do-you-need-idempotency-in-batch-code)
- [45: What is partial failure in a batch?](#45-what-is-partial-failure-in-a-batch)
- [46: How do you find out which requests failed in an OpenAI batch?](#46-how-do-you-find-out-which-requests-failed-in-an-openai-batch)
- [47: What are some reasons a batch request fails?](#47-what-are-some-reasons-a-batch-request-fails)
- [48: What is result expiry and why does it matter?](#48-what-is-result-expiry-and-why-does-it-matter)
- [49: Can you add requests to a batch after it starts?](#49-can-you-add-requests-to-a-batch-after-it-starts)
- [50: When would you choose a batch API over a normal API call?](#50-when-would-you-choose-a-batch-api-over-a-normal-api-call)

### Moderate Questions (51-100)

- [51: How should you split a large dataset into batches?](#51-how-should-you-split-a-large-dataset-into-batches)
- [52: How do you build a JSONL file in Node.js without loading everything into memory?](#52-how-do-you-build-a-jsonl-file-in-nodejs-without-loading-everything-into-memory)
- [53: Why should custom_id values be deterministic?](#53-why-should-custom_id-values-be-deterministic)
- [54: How do you store batch state in your own system?](#54-how-do-you-store-batch-state-in-your-own-system)
- [55: What status model should you use for your own batch tracking?](#55-what-status-model-should-you-use-for-your-own-batch-tracking)
- [56: How do you poll batch status without wasting calls?](#56-how-do-you-poll-batch-status-without-wasting-calls)
- [57: How do you handle a failed or expired batch?](#57-how-do-you-handle-a-failed-or-expired-batch)
- [58: How do you retry only the failed requests in a batch?](#58-how-do-you-retry-only-the-failed-requests-in-a-batch)
- [59: What is a dead letter list for batch requests?](#59-what-is-a-dead-letter-list-for-batch-requests)
- [60: How do you estimate the cost of a batch before you send it?](#60-how-do-you-estimate-the-cost-of-a-batch-before-you-send-it)
- [61: Why is a cost estimate for batch different from a normal request estimate?](#61-why-is-a-cost-estimate-for-batch-different-from-a-normal-request-estimate)
- [62: How do you combine batch with prompt caching?](#62-how-do-you-combine-batch-with-prompt-caching)
- [63: What is the difference between polling and webhooks for batch jobs?](#63-what-is-the-difference-between-polling-and-webhooks-for-batch-jobs)
- [64: How do you safely handle a duplicate webhook delivery?](#64-how-do-you-safely-handle-a-duplicate-webhook-delivery)
- [65: Why is a webhook handler a poor place for heavy processing?](#65-why-is-a-webhook-handler-a-poor-place-for-heavy-processing)
- [66: How do you verify a webhook from a provider?](#66-how-do-you-verify-a-webhook-from-a-provider)
- [67: How does a job queue help with batch work?](#67-how-does-a-job-queue-help-with-batch-work)
- [68: How would you build a poll loop with BullMQ?](#68-how-would-you-build-a-poll-loop-with-bullmq)
- [69: Why use a unique jobId in BullMQ?](#69-why-use-a-unique-jobid-in-bullmq)
- [70: How would you use Amazon SQS for async inference?](#70-how-would-you-use-amazon-sqs-for-async-inference)
- [71: What is the visibility timeout in SQS and why does it matter for model calls?](#71-what-is-the-visibility-timeout-in-sqs-and-why-does-it-matter-for-model-calls)
- [72: How do you avoid processing the same SQS message twice?](#72-how-do-you-avoid-processing-the-same-sqs-message-twice)
- [73: How do you control the concurrency of workers calling a model?](#73-how-do-you-control-the-concurrency-of-workers-calling-a-model)
- [74: How do you handle rate limit errors in an async worker?](#74-how-do-you-handle-rate-limit-errors-in-an-async-worker)
- [75: What is the difference between a batch job and a streaming job in your pipeline?](#75-what-is-the-difference-between-a-batch-job-and-a-streaming-job-in-your-pipeline)
- [76: How do you store results so a rerun does not pay twice?](#76-how-do-you-store-results-so-a-rerun-does-not-pay-twice)
- [77: How do you validate a batch file before you upload it?](#77-how-do-you-validate-a-batch-file-before-you-upload-it)
- [78: Why must custom_id be unique within a batch?](#78-why-must-custom_id-be-unique-within-a-batch)
- [79: How do you use the OpenAI batch endpoint for embeddings?](#79-how-do-you-use-the-openai-batch-endpoint-for-embeddings)
- [80: How do you combine multiple models or endpoints in one batch?](#80-how-do-you-combine-multiple-models-or-endpoints-in-one-batch)
- [81: What is a request body for a Gemini batch input file?](#81-what-is-a-request-body-for-a-gemini-batch-input-file)
- [82: What is the best way to handle long-running batch jobs in a web app?](#82-what-is-the-best-way-to-handle-long-running-batch-jobs-in-a-web-app)
- [83: How do you show batch progress to users?](#83-how-do-you-show-batch-progress-to-users)
- [84: How do you cancel a batch job from your own app?](#84-how-do-you-cancel-a-batch-job-from-your-own-app)
- [85: What is the difference between cancel and expiry for a batch?](#85-what-is-the-difference-between-cancel-and-expiry-for-a-batch)
- [86: How do you handle timeouts in your own batch workers?](#86-how-do-you-handle-timeouts-in-your-own-batch-workers)
- [87: What does a batch job cost if you retry an entire batch?](#87-what-does-a-batch-job-cost-if-you-retry-an-entire-batch)
- [88: How do you test a batch pipeline before running it on full data?](#88-how-do-you-test-a-batch-pipeline-before-running-it-on-full-data)
- [89: How do you monitor a batch pipeline in production?](#89-how-do-you-monitor-a-batch-pipeline-in-production)
- [90: How do you compare batch and synchronous performance in a test?](#90-how-do-you-compare-batch-and-synchronous-performance-in-a-test)
- [91: What is the risk of relying on a batch discount in your budget?](#91-what-is-the-risk-of-relying-on-a-batch-discount-in-your-budget)
- [92: How do you ensure batch outputs are valid JSON for later processing?](#92-how-do-you-ensure-batch-outputs-are-valid-json-for-later-processing)
- [93: What happens to a result that was truncated because of max_tokens?](#93-what-happens-to-a-result-that-was-truncated-because-of-max_tokens)
- [94: How do you keep prompts consistent across a large batch?](#94-how-do-you-keep-prompts-consistent-across-a-large-batch)
- [95: How do you run a batch job from a cron schedule?](#95-how-do-you-run-a-batch-job-from-a-cron-schedule)
- [96: What is the difference between a batch API and a queue of synchronous calls?](#96-what-is-the-difference-between-a-batch-api-and-a-queue-of-synchronous-calls)
- [97: Can you use both batch and synchronous paths in the same product?](#97-can-you-use-both-batch-and-synchronous-paths-in-the-same-product)
- [98: How do you handle a provider that changes a batch model or price mid-run?](#98-how-do-you-handle-a-provider-that-changes-a-batch-model-or-price-mid-run)
- [99: How do you handle different output formats from different providers?](#99-how-do-you-handle-different-output-formats-from-different-providers)
- [100: What is a good rule of thumb for when to use batch in a product?](#100-what-is-a-good-rule-of-thumb-for-when-to-use-batch-in-a-product)

### Advanced Questions (101-150)

- [101: How does a batch API schedule work internally?](#101-how-does-a-batch-api-schedule-work-internally)
- [102: Why can a batch job finish early even though the target is 24 hours?](#102-why-can-a-batch-job-finish-early-even-though-the-target-is-24-hours)
- [103: What is the difference between a batch job SLA and a per-request latency target?](#103-what-is-the-difference-between-a-batch-job-sla-and-a-per-request-latency-target)
- [104: How do the OpenAI background windows differ from the Batch API?](#104-how-do-the-openai-background-windows-differ-from-the-batch-api)
- [105: What is service_tier flex and how does it differ from batch?](#105-what-is-service_tier-flex-and-how-does-it-differ-from-batch)
- [106: How do you design a fallback from batch to flex or synchronous calls?](#106-how-do-you-design-a-fallback-from-batch-to-flex-or-synchronous-calls)
- [107: How do batch limits interact with rate limits and token queues?](#107-how-do-batch-limits-interact-with-rate-limits-and-token-queues)
- [108: How would you design idempotent job submission across retries?](#108-how-would-you-design-idempotent-job-submission-across-retries)
- [109: Do providers return metadata you can use to find orphaned batches?](#109-do-providers-return-metadata-you-can-use-to-find-orphaned-batches)
- [110: How do you design exactly once processing for results?](#110-how-do-you-design-exactly-once-processing-for-results)
- [111: What is the outbox pattern and why use it with batch?](#111-what-is-the-outbox-pattern-and-why-use-it-with-batch)
- [112: How do you handle very large result files?](#112-how-do-you-handle-very-large-result-files)
- [113: What is the best way to download a provider result file in Node.js?](#113-what-is-the-best-way-to-download-a-provider-result-file-in-nodejs)
- [114: How do you cope with results that arrive out of order?](#114-how-do-you-cope-with-results-that-arrive-out-of-order)
- [115: How do you run a batch pipeline across multiple regions or accounts?](#115-how-do-you-run-a-batch-pipeline-across-multiple-regions-or-accounts)
- [116: How does Vertex AI handle BigQuery input and output regions?](#116-how-does-vertex-ai-handle-bigquery-input-and-output-regions)
- [117: What IAM and access setup does Bedrock batch need?](#117-what-iam-and-access-setup-does-bedrock-batch-need)
- [118: What are the security risks of batch input files in object storage?](#118-what-are-the-security-risks-of-batch-input-files-in-object-storage)
- [119: How do you handle personal data in batch requests?](#119-how-do-you-handle-personal-data-in-batch-requests)
- [120: What does zero data retention mean for batch APIs?](#120-what-does-zero-data-retention-mean-for-batch-apis)
- [121: How do you protect against prompt injection in batch content?](#121-how-do-you-protect-against-prompt-injection-in-batch-content)
- [122: How do you keep costs under control with a large batch budget?](#122-how-do-you-keep-costs-under-control-with-a-large-batch-budget)
- [123: How do you read token usage from batch results to track cost?](#123-how-do-you-read-token-usage-from-batch-results-to-track-cost)
- [124: What is the cost difference between batch and prompt caching in a long pipeline?](#124-what-is-the-cost-difference-between-batch-and-prompt-caching-in-a-long-pipeline)
- [125: How do you test cost estimates against real results?](#125-how-do-you-test-cost-estimates-against-real-results)
- [126: How would you design a generic async inference service?](#126-how-would-you-design-a-generic-async-inference-service)
- [127: What fields should an async job record contain?](#127-what-fields-should-an-async-job-record-contain)
- [128: How do you implement optimistic locking for job status updates?](#128-how-do-you-implement-optimistic-locking-for-job-status-updates)
- [129: How do you clean up expired jobs and their files?](#129-how-do-you-clean-up-expired-jobs-and-their-files)
- [130: How do you design the result storage for batch outputs?](#130-how-do-you-design-the-result-storage-for-batch-outputs)
- [131: What is the difference between at most once, at least once and exactly once delivery?](#131-what-is-the-difference-between-at-most-once-at-least-once-and-exactly-once-delivery)
- [132: How do you make a worker crash-safe during a long model call?](#132-how-do-you-make-a-worker-crash-safe-during-a-long-model-call)
- [133: What is a lease in a job queue?](#133-what-is-a-lease-in-a-job-queue)
- [134: How do you choose between Redis-based queues and SQS for async inference?](#134-how-do-you-choose-between-redis-based-queues-and-sqs-for-async-inference)
- [135: How do you enforce per-tenant fairness in a shared batch pipeline?](#135-how-do-you-enforce-per-tenant-fairness-in-a-shared-batch-pipeline)
- [136: How do you handle provider outages during a batch run?](#136-how-do-you-handle-provider-outages-during-a-batch-run)
- [137: How do you test a batch pipeline without calling the provider?](#137-how-do-you-test-a-batch-pipeline-without-calling-the-provider)
- [138: How do you version prompts and models across long-running batch jobs?](#138-how-do-you-version-prompts-and-models-across-long-running-batch-jobs)
- [139: What are the trade-offs of a single large batch versus many small batches?](#139-what-are-the-trade-offs-of-a-single-large-batch-versus-many-small-batches)
- [140: How do you deal with a batch that is almost, but not fully, complete near its deadline?](#140-how-do-you-deal-with-a-batch-that-is-almost-but-not-fully-complete-near-its-deadline)
- [141: What is a dead letter queue and how does it work with batch?](#141-what-is-a-dead-letter-queue-and-how-does-it-work-with-batch)
- [142: How do you monitor queue depth and worker health?](#142-how-do-you-monitor-queue-depth-and-worker-health)
- [143: How do you handle a job that exceeds the provider's maximum request size?](#143-how-do-you-handle-a-job-that-exceeds-the-providers-maximum-request-size)
- [144: How do you compare two model versions with batch evaluation?](#144-how-do-you-compare-two-model-versions-with-batch-evaluation)
- [145: How do you keep a batch evaluation reproducible?](#145-how-do-you-keep-a-batch-evaluation-reproducible)
- [146: What are the edge cases in cancellation and expiry for billing?](#146-what-are-the-edge-cases-in-cancellation-and-expiry-for-billing)
- [147: How do you handle schema changes in the output of a long-running job?](#147-how-do-you-handle-schema-changes-in-the-output-of-a-long-running-job)
- [148: How would you explain batch versus streaming to a product manager?](#148-how-would-you-explain-batch-versus-streaming-to-a-product-manager)
- [149: How do you decide when batch is the wrong choice?](#149-how-do-you-decide-when-batch-is-the-wrong-choice)
- [150: Design question: how would you build a nightly enrichment pipeline for 2 million documents?](#150-design-question-how-would-you-build-a-nightly-enrichment-pipeline-for-2-million-documents)

---

# Easy Questions (1-50)

## 1: What is a batch API for LLMs?

A batch API lets you send many model requests in one job. You submit the job, the provider processes the requests in the background, and you collect the results later. You do not wait for each response. The main trade-off is latency: results can take minutes or hours instead of seconds. In return, providers usually charge about half the normal price.

## 2: How is a batch job different from a normal synchronous request?

A synchronous request holds a connection open until the model answers. A batch job is fire and forget. You send a file or list of requests, get a job ID back right away, and check on that ID later. Batch jobs also have their own rate limits and queues, so they do not compete with your interactive traffic in the same way.

## 3: Which providers offer a batch API for model inference?

As of December 2026, the main ones are OpenAI (Batch API), Anthropic (Message Batches API), Google Gemini (Batch Mode in the Gemini API), Google Vertex AI (batch prediction), Amazon Bedrock (batch inference), Groq (Batch API) and Mistral (batch inference). Each has its own request format, status names and limits, so you cannot copy code from one to another without changes.

## 4: What is the typical discount for batch inference?

Most providers charge about 50 percent of the standard synchronous price for the same model. OpenAI, Anthropic, Gemini Batch Mode, Groq and Mistral all state a 50 percent discount. Bedrock and Vertex pricing depends on the model and region, so check the pricing page for the exact rate. Batch discounts often do not stack with other discounts, such as prompt caching, so read the fine print.

## 5: What does a custom_id do in a batch request?

A custom_id is a string you pick for each request in a batch. The provider returns it with that request's result. Because results can come back in any order, custom_id is the only reliable way to match an answer to its question. Use something stable and unique, such as a database primary key or a hash of the input document.

## 6: What is the JSONL format and why do batch APIs use it?

JSONL (JSON Lines) stores one complete JSON object per line. Batch APIs use it because the provider can read and process the file one line at a time, and you can append or split files without parsing the whole thing. A typical OpenAI batch line has custom_id, method, url and body fields.

```js
// One line of an OpenAI batch input file (shown across lines for readability)
const line = JSON.stringify({
  custom_id: "doc-1042",
  method: "POST",
  url: "/v1/chat/completions",
  body: {
    model: "gpt-4.1-mini",
    messages: [{ role: "user", content: "Summarize: ..." }],
  },
});
```

## 7: What is the OpenAI Batch API workflow?

You upload a JSONL file with the Files API using purpose "batch", create a batch that points at the file ID, and then poll the batch until it reaches a final status. When it completes, you download the output file and the error file, if any. Each line of the output is matched to your request by custom_id.

## 8: What does completion_window mean in OpenAI batches?

completion_window is the time frame in which the batch must finish. As of the latest docs, the only value OpenAI accepts is "24h". If the batch does not finish in that time, its status becomes expired. You are charged only for the requests that completed.

## 9: What are the OpenAI batch statuses?

The statuses are validating, failed, in_progress, finalizing, completed, expired, cancelling and cancelled. A batch moves through validating and in_progress first, then to finalizing when results are being written. Treat completed, failed, expired and cancelled as terminal states, and stop polling once you reach one.

## 10: What are the main OpenAI batch size limits?

OpenAI allows up to 50,000 requests per batch and up to 200 MB per input file. Embedding batches have a separate cap on total inputs. Queued input tokens are limited per model, and that limit is shared with background requests that use the 2h or 8h windows. Check your organization's limits page for your exact numbers.

## 11: How long are OpenAI batch output files kept?

By default, output and error files expire 30 days after they are created. You can set a shorter or longer period with output_expires_after when you create the batch, within the range the docs allow. Download the results and store them in your own system before they expire.

## 12: How do you cancel an OpenAI batch?

Call the cancel method on the batch, which is client.batches.cancel(batchId) in the Node.js SDK. The status changes to cancelling while requests that are already in progress finish, and then it becomes cancelled. You pay only for requests that were completed before the cancel took effect.

## 13: What does the Node.js code for creating an OpenAI batch look like?

```js
import fs from "node:fs";
import OpenAI from "openai";

const client = new OpenAI();

// Upload the JSONL file first
const inputFile = await client.files.create({
  file: fs.createReadStream("requests.jsonl"),
  purpose: "batch",
});

// Then create the batch that uses it
const batch = await client.batches.create({
  input_file_id: inputFile.id,
  endpoint: "/v1/chat/completions",
  completion_window: "24h",
});

console.log(batch.id, batch.status);
```

## 14: How do you read the results of a completed OpenAI batch?

Check that the batch status is completed, then download the file at output_file_id with client.files.content(id). The file is JSONL. Parse each line, read custom_id, and read response.body for a successful request. Failed requests are in the file at error_file_id, so read both files.

```js
const batch = await client.batches.retrieve(batchId);

if (batch.output_file_id) {
  const text = await (await client.files.content(batch.output_file_id)).text();
  for (const line of text.trim().split("\n")) {
    const row = JSON.parse(line);
    console.log(
      row.custom_id,
      row.response?.body?.choices?.[0]?.message?.content,
    );
  }
}
```

## 15: What is the Anthropic Message Batches API?

It is Anthropic's batch endpoint for Messages API requests. You send a list of requests, each with a custom_id and a params object that has the same fields as a normal Messages call. Anthropic processes them asynchronously, usually within an hour, and charges 50 percent of the standard price. You create a batch with POST /v1/messages/batches.

## 16: How is an Anthropic batch request shaped?

Each request is an object with custom_id and params. The custom_id must be 1 to 64 characters and use only letters, numbers, hyphens and underscores. The params object is the same as a Messages API body, including model, max_tokens and messages.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const batch = await client.messages.batches.create({
  requests: [
    {
      custom_id: "review-001",
      params: {
        model: "claude-haiku-5-5",
        max_tokens: 300,
        messages: [{ role: "user", content: "Classify this review: ..." }],
      },
    },
  ],
});

console.log(batch.id, batch.processing_status);
```

## 17: What are the Anthropic batch processing states?

An Anthropic batch has a processing_status of in_progress or ended. It starts as in_progress and changes to ended when every request has finished. Ended does not mean every request succeeded. Look at request_counts and at each individual result to see what happened.

## 18: What are the four Anthropic result types?

Each request in an ended batch has a result with one of four types. succeeded means the model returned a message. errored means the request failed, for example because of invalid input or a server error. canceled means you canceled the batch before that request was sent. expired means the batch hit its 24-hour limit before that request was sent. You are not billed for errored, canceled or expired requests.

## 19: How long does Anthropic keep batch results?

Results are available for download for 29 days after the batch is created. After that you can still see the batch object, but its results are gone. Save the results to your own storage within that window if you need them later.

## 20: What is the maximum size of an Anthropic batch?

A single Message Batch can hold up to 100,000 requests or 256 MB, whichever limit you reach first. For larger datasets, split the work into several batches and track them as one logical job in your own database.

## 21: How do you read results from an Anthropic batch in Node.js?

Poll until processing_status is ended, then stream the results. The results endpoint returns one JSON line per request, so you can process them without loading everything into memory. Check result.type before you read the message.

```js
let batch = await client.messages.batches.retrieve(batchId);
while (batch.processing_status !== "ended") {
  await new Promise((resolve) => setTimeout(resolve, 60_000));
  batch = await client.messages.batches.retrieve(batchId);
}

const results = await client.messages.batches.results(batchId);
for await (const entry of results) {
  if (entry.result.type === "succeeded") {
    console.log(entry.custom_id, entry.result.message.content[0].text);
  } else {
    console.log(entry.custom_id, "failed with type", entry.result.type);
  }
}
```

## 22: What is Google Gemini Batch Mode?

Gemini Batch Mode is the batch option in the Gemini API. You create a batch job with the Gen AI SDK or REST, and the job runs asynchronously with a target turnaround of 24 hours, although many jobs finish sooner. It costs 50 percent of the standard Gemini API price for the same model. The job is tracked with a name such as batches/123456789.

## 23: How do you send requests to Gemini Batch Mode?

You can send inline requests, which go directly in the creation call and must total under 20 MB, or you can upload a JSONL input file through the File API. Inline requests are simpler for small jobs. Files suit larger jobs, and the file can be up to 2 GB.

## 24: How do you create a Gemini batch job in Node.js?

Use ai.batches.create() from the @google/genai package. Pass the model, the source of the requests in src, and a config with a display name. Save the returned job name, because you need it to poll the job and fetch the output.

```js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

const job = await ai.batches.create({
  model: "gemini-2.5-flash",
  src: [
    {
      contents: [
        {
          parts: [{ text: "Translate to French: good morning" }],
          role: "user",
        },
      ],
    },
    {
      contents: [
        { parts: [{ text: "Translate to French: good night" }], role: "user" },
      ],
    },
  ],
  config: { displayName: "translation-batch" },
});

console.log(job.name, job.state);
```

## 25: What are the Gemini batch job states?

The main states are JOB_STATE_PENDING, JOB_STATE_RUNNING, JOB_STATE_SUCCEEDED, JOB_STATE_FAILED, JOB_STATE_CANCELLED and JOB_STATE_EXPIRED. A job that stays pending or running for more than 48 hours is expired, and it has no results. Poll the job until it reaches a final state.

## 26: Is Gemini batch job creation idempotent?

No. Each call to create a batch makes a new job, even if the requests are identical. If your code retries after a timeout, you can end up paying for the same work twice. Store the job name as soon as you get it, and check your own records before you create another job.

## 27: What is Vertex AI batch prediction?

Vertex AI batch prediction is the Google Cloud version of batch inference for Gemini models. It reads input from Cloud Storage or BigQuery and writes output to Cloud Storage or BigQuery. It fits teams that already run data pipelines on Google Cloud, need IAM controls, or want results in BigQuery for analysis.

## 28: What input formats does Vertex AI batch prediction accept for Gemini?

For Cloud Storage, the input is a JSONL file where each line is one request in the same format as the Gemini API. For BigQuery, the input is a table. The output can go to a Cloud Storage path or a BigQuery table, and you can choose the output destination separately from the input type.

## 29: What is Amazon Bedrock batch inference?

Bedrock batch inference runs many model requests as one job. You put a JSONL file in an Amazon S3 bucket, create a model invocation job, and Bedrock writes the responses to an output S3 location. You create the job with the CreateModelInvocationJob API or the Bedrock console. It is priced below on-demand inference for supported models.

## 30: What fields does a Bedrock batch input record contain?

Each line has a recordId and a modelInput object. The modelInput uses the format of the model you chose, or the Converse format if you set the invocation type to Converse. Bedrock writes the output with the same recordId, so you can match results to inputs.

## 31: What does the Bedrock CreateModelInvocationJob request need?

It needs a jobName, a roleArn for an IAM service role with access to your S3 buckets, a modelId, an inputDataConfig that points to the input S3 location, and an outputDataConfig for the output location. You can also set timeoutDurationInHours. The default is 24 hours, and the docs allow values up to 168 hours.

## 32: Does Bedrock batch inference support tool calling?

Not for jobs that use the Converse invocation type. Records with a toolConfig fail with a 400 error. To use tools in a batch job, create the job with the InvokeModel invocation type and write each modelInput in the model's native request format. Structured outputs work with both invocation types.

## 33: How do you create a Bedrock batch job in Node.js?

Use the BedrockClient from @aws-sdk/client-bedrock with the CreateModelInvocationJobCommand. Pass a clientRequestToken to avoid duplicate jobs if the call is retried.

```js
import {
  BedrockClient,
  CreateModelInvocationJobCommand,
} from "@aws-sdk/client-bedrock";

const bedrock = new BedrockClient({ region: "us-east-1" });

const { jobArn } = await bedrock.send(
  new CreateModelInvocationJobCommand({
    jobName: "summaries-2026-12-09",
    roleArn: process.env.BEDROCK_BATCH_ROLE_ARN,
    modelId: "anthropic.claude-3-5-haiku-20241022-v1:0",
    clientRequestToken: "summaries-2026-12-09-run-1",
    inputDataConfig: { s3InputDataConfig: { s3Uri: "s3://my-bucket/input/" } },
    outputDataConfig: {
      s3OutputDataConfig: { s3Uri: "s3://my-bucket/output/" },
    },
  }),
);

console.log(jobArn);
```

## 34: What are Groq's batch API endpoints?

Groq's Batch API supports /v1/chat/completions, /v1/audio/transcriptions and /v1/audio/translations. The input is a JSONL file in the Files API with purpose "batch". Each line has custom_id, method set to POST, url and body, where body matches the synchronous request.

## 35: What are the Groq batch limits and completion windows?

A Groq batch input file can hold up to 50,000 lines and up to 200 MB. The completion_window can be set from 24h up to 7d. Groq states a 50 percent discount compared with synchronous pricing. Outputs and input files are kept for up to 30 days.

## 36: What does Mistral's batch inference look like?

Mistral's batch inference takes a JSONL file where each line is one request with a unique custom_id and a body that matches the endpoint's normal payload. The docs list chat completions, structured outputs, embeddings and OCR as supported endpoints. Mistral states a 50 percent discount for batch jobs. Output lines include id, custom_id, response and error.

## 37: What does the Mistral batch output look like?

Each output line has an id for the batch request, the custom_id from your input, a response object with status_code and body, and an error field that is null on success. Match each result to its input with custom_id, not with line order.

## 38: What is OpenAI background mode?

Background mode is an option on the Responses API. You set background to true in the create call, and the API returns a response object with an ID right away. You then poll that ID with responses.retrieve until the status is no longer queued or in_progress. It is meant for long agent runs that do not fit in a normal HTTP request.

## 39: How do you start an OpenAI background response?

Pass background: true to responses.create. Save the returned id. The response starts as queued and moves to in_progress and then to a final status such as completed.

```js
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.responses.create({
  model: "gpt-4.1-mini",
  input: "Write a detailed review of this 40-page spec...",
  background: true,
});

console.log(response.id, response.status);
```

## 40: How do you wait for a background response to finish?

Poll with responses.retrieve(id) in a loop with a delay, and stop when the status is completed, failed, cancelled or incomplete. OpenAI also recommends webhooks for this. Polling is fine for small numbers of jobs, but webhooks scale better when you have many long runs.

## 41: How do you cancel a background response?

Call responses.cancel(id). Cancelling is idempotent, so repeated calls return the final response object without an error. Use it when a user leaves the page or when a run goes off track.

## 42: What is a polling loop and when should you use one?

A polling loop calls a status endpoint on a timer until the job is finished. It is simple to write and works with any provider. The downside is wasted calls and delay, because you only learn about completion on the next poll. Use a backoff so you do not hit rate limits, for example 5 seconds, then 10, then 20, up to a cap.

## 43: What is a webhook for batch jobs?

A webhook is a call the provider makes to your server when a job changes state. You do not have to poll. You need a public HTTPS endpoint, you must verify the signature the provider sends, and you must handle duplicate deliveries. OpenAI, Gemini and Bedrock (through EventBridge) all offer some form of event notification for jobs.

## 44: Why do you need idempotency in batch code?

Networks fail, workers crash and queues redeliver messages. Without idempotency, a retry can create a second batch and pay twice. Store a unique key for each logical job, check it before you submit, and pass idempotency tokens where the API accepts them, such as clientRequestToken for Bedrock.

## 45: What is partial failure in a batch?

A partial failure means some requests in a batch succeed and others fail. This is normal in batch jobs. A bad input, a content filter block, or a timeout can fail one line while the rest complete. Your code should save the successful results, record the failed custom_ids, and retry only those.

## 46: How do you find out which requests failed in an OpenAI batch?

Read the error file at error_file_id. Each line has the custom_id of the failed request and an error object. The batch's request_counts field also shows how many requests completed and how many failed, which helps you spot a bad run early.

## 47: What are some reasons a batch request fails?

Common causes are invalid JSON in the input line, a model name that does not exist, a prompt that is too long for the context window, a safety block, a server error on the provider side, and a request that was still queued when the batch expired. Some causes can be retried, such as server errors. Others need you to fix the input first.

## 48: What is result expiry and why does it matter?

Results do not stay forever. OpenAI keeps output files for 30 days by default. Anthropic keeps results for 29 days. Gemini and Groq also set limits. If your product needs the output later, copy it into your own storage soon after the job finishes, and record the retention period in your system.

## 49: Can you add requests to a batch after it starts?

No. Once you create a batch, its input is fixed. To process more requests, create another batch. Several batches can usually run at once, but providers cap the queued work per account or per model, so check your limits before you submit many large jobs at the same time.

## 50: When would you choose a batch API over a normal API call?

Choose batch when the results are not needed right away, the volume is large, and a discount matters more than speed. Typical examples are nightly data labeling, embedding a large corpus, bulk document summaries and offline evaluation runs. Use normal synchronous calls for chat, autocomplete and anything a user is waiting on.

---

# Moderate Questions (51-100)

## 51: How should you split a large dataset into batches?

Split by size, not by count alone. Each provider has a request limit and a byte limit, and both apply. For example, Anthropic allows 100,000 requests or 256 MB per batch, and OpenAI allows 50,000 requests and 200 MB per input file. Measure the average size of your JSONL lines, pick a chunk size that stays well under both limits, and write a manifest in your own database that maps each chunk to its provider batch ID.

```js
function chunkRequests(
  requests,
  maxRequests = 10_000,
  maxBytes = 150 * 1024 * 1024,
) {
  const chunks = [];
  let current = [];
  let bytes = 0;

  for (const req of requests) {
    const size = Buffer.byteLength(JSON.stringify(req)) + 1; // +1 for the newline
    if (current.length >= maxRequests || bytes + size > maxBytes) {
      chunks.push(current);
      current = [];
      bytes = 0;
    }
    current.push(req);
    bytes += size;
  }
  if (current.length) chunks.push(current);
  return chunks;
}
```

## 52: How do you build a JSONL file in Node.js without loading everything into memory?

Stream the lines to a file with fs.createWriteStream and write each line as it is produced. Check the return value of write() and wait for the drain event when the buffer is full. This keeps memory use flat even for a file with millions of requests.

```js
import fs from "node:fs";
import { once } from "node:events";

async function writeJsonl(path, rows) {
  const out = fs.createWriteStream(path);
  for (const row of rows) {
    if (!out.write(JSON.stringify(row) + "\n")) {
      await once(out, "drain");
    }
  }
  out.end();
  await once(out, "finish");
}
```

## 53: Why should custom_id values be deterministic?

If you rebuild the same batch after a crash, deterministic IDs let you match new results to the requests you already stored. A random UUID per run makes that impossible. Derive the ID from a stable key, such as the document ID plus the prompt version, so a retry writes to the same row instead of creating a duplicate.

## 54: How do you store batch state in your own system?

Create a table with one row per logical job and one row per request. The job row holds the provider name, provider batch ID, status and timestamps. The request row holds the custom_id, the input hash, the status, the result location and an attempt count. Update these rows from your polling or webhook handler, so you always know the state of each request without calling the provider.

## 55: What status model should you use for your own batch tracking?

Use a small set of states that you control, such as pending, submitted, running, completed, partially_failed, failed and expired. Map each provider status to one of these states in a single function, so the rest of your code does not depend on provider names. This makes it easy to switch providers or add a second one later.

## 56: How do you poll batch status without wasting calls?

Use exponential backoff with jitter, starting at 30 to 60 seconds for jobs that usually take hours. Poll less often for long jobs and stop as soon as the status is terminal. Keep a poll counter and a maximum wait time, so a stuck job raises an alert instead of polling forever.

```js
function nextDelayMs(attempt) {
  const base = Math.min(60_000 * 2 ** attempt, 15 * 60_000); // cap at 15 minutes
  return base / 2 + Math.random() * (base / 2); // jitter
}
```

## 57: How do you handle a failed or expired batch?

Look at which requests finished. For expired or failed batches, the completed results are usually still usable, so save them first. Then create a new batch with only the requests that did not finish, using the same custom_ids. Count the retry attempts per request, and stop after a set number so one bad input does not keep consuming budget.

## 58: How do you retry only the failed requests in a batch?

Read the error file or the errored results, collect their custom_ids, and filter your original request list down to those IDs. Some errors can be retried as they are, such as server errors. Others, such as invalid input, need a fix before the retry. Do not resend requests that already succeeded, because you would pay for them twice.

## 59: What is a dead letter list for batch requests?

It is a set of requests that failed too many times. Instead of retrying them forever, you move them to a separate table or queue with the error message and the attempt count. A person or a separate job can then look at them. This keeps the main pipeline moving when a few inputs are bad.

## 60: How do you estimate the cost of a batch before you send it?

Count the input tokens for each request with the provider's token counting tool, or with a tokenizer close to the model's. Estimate the output tokens from the expected max_tokens or from past runs. Multiply by the model's batch price per million tokens, which is usually half the synchronous price. Add a margin of 10 to 20 percent for estimation error.

```js
function estimateBatchCost({
  inputTokens,
  outputTokens,
  inputPerMTok,
  outputPerMTok,
}) {
  const batchFactor = 0.5; // most providers charge about half for batch
  const usd =
    (inputTokens / 1_000_000) * inputPerMTok * batchFactor +
    (outputTokens / 1_000_000) * outputPerMTok * batchFactor;
  return Number((usd * 1.15).toFixed(2)); // 15 percent margin
}
```

## 61: Why is a cost estimate for batch different from a normal request estimate?

The main difference is the discount, which is usually 50 percent. There can also be a difference in output length, because a batch job may use a higher max_tokens. Some providers, such as Bedrock, price by model and region, so you need the exact rate for your setup. Also check whether a prompt cache discount applies, since some batch discounts do not stack with it.

## 62: How do you combine batch with prompt caching?

Put the large, shared part of each prompt, such as a system prompt or a document, at the start and mark it as cacheable where the provider supports it. Then group requests that share that prefix in the same batch. Cache hits lower the input cost, but check the provider rules, since timing and discount stacking differ by provider.

## 63: What is the difference between polling and webhooks for batch jobs?

Polling asks for the status on a schedule. Webhooks let the provider push a notice when the state changes. Polling is simpler to build and does not need a public endpoint. Webhooks give faster updates and fewer calls, but you must verify signatures, handle duplicates and cope with missed deliveries. Many teams use webhooks with a slow polling job as a safety net.

## 64: How do you safely handle a duplicate webhook delivery?

Use the batch ID and the event type as a unique key. Store it in a table with a unique constraint and process the event only if the insert succeeds. Return a 2xx response quickly, and do the slow work in a queue, so the provider does not time out and resend the event.

## 65: Why is a webhook handler a poor place for heavy processing?

Providers expect a fast response, and a slow handler can cause timeouts and repeated deliveries. Keep the handler small: verify the signature, record the event, enqueue a job and return 200. A worker then fetches the results and updates your database. This separates delivery from processing.

## 66: How do you verify a webhook from a provider?

Check the signature header against the raw request body with your signing secret, using a constant-time comparison. Reject requests with an old timestamp to block replays. Use the raw body, not the parsed JSON, because re-serializing can change the bytes. The exact header and algorithm depend on the provider, so follow its docs.

## 67: How does a job queue help with batch work?

A job queue stores work items and hands them to workers. It lets you limit concurrency, retry failed steps, delay checks, and survive restarts. For batch work, you can push a submit job, a poll job and a process-results job, each with its own retry rules. This is cleaner than one long script that holds state in memory.

## 68: How would you build a poll loop with BullMQ?

Create a queue, add a delayed job that checks the batch, and have the worker re-enqueue itself until the batch is finished. Give the final step a jobId derived from the batch ID so it is queued only once. BullMQ runs on Redis, so you need a Redis connection.

```js
import { Queue, Worker } from "bullmq";

const connection = { host: "127.0.0.1", port: 6379 };
const queue = new Queue("batch-poll", { connection });

async function schedulePoll(batchId, delayMs = 60_000) {
  await queue.add(
    "poll",
    { batchId },
    {
      delay: delayMs,
      attempts: 5,
      backoff: { type: "exponential", delay: 5_000 },
    },
  );
}

new Worker(
  "batch-poll",
  async (job) => {
    const status = await fetchProviderStatus(job.data.batchId); // your provider call
    if (status === "completed" || status === "failed") {
      await queue.add(
        "collect",
        { batchId: job.data.batchId },
        { jobId: `collect-${job.data.batchId}` },
      );
    } else {
      await schedulePoll(job.data.batchId);
    }
  },
  { connection },
);
```

## 69: Why use a unique jobId in BullMQ?

BullMQ ignores a new job if a job with the same jobId already exists in the queue. That gives you a simple form of deduplication. For example, a job ID of collect-batch-123 stops two workers from collecting the same batch twice. The ID must be unique per logical action, so use a stable key for work you want to run once.

## 70: How would you use Amazon SQS for async inference?

Put one message per request or per chunk on a standard or FIFO queue. Workers read messages, call the model, write the result to storage, then delete the message. If a worker crashes, the message reappears after the visibility timeout and another worker picks it up. Set the visibility timeout longer than the slowest model call.

## 71: What is the visibility timeout in SQS and why does it matter for model calls?

The visibility timeout hides a message from other consumers while one worker processes it. If the worker does not delete the message before the timeout ends, the message becomes visible again and another worker may process it. For model calls that can run for minutes, set the timeout above the expected maximum, or extend it while the call is in progress.

## 72: How do you avoid processing the same SQS message twice?

SQS standard queues guarantee at-least-once delivery, so duplicates happen. Make the handler idempotent. Use the message ID or a request key to check whether the result already exists in your store, and skip the model call if it does. FIFO queues with deduplication IDs reduce duplicates but do not replace idempotent code.

## 73: How do you control the concurrency of workers calling a model?

Set a maximum number of parallel jobs per worker, and set a global limit per provider with a token bucket or a Redis-backed rate limiter. Without this, a burst of queue jobs can hit the provider's rate limits and return 429 errors. Respect both request-per-minute and token-per-minute limits.

## 74: How do you handle rate limit errors in an async worker?

Treat 429 and 5xx responses as retryable. Wait with exponential backoff and jitter, and honor any retry-after header. Do not retry validation errors, because they will fail again. Move a job to a dead letter queue after the maximum number of attempts.

## 75: What is the difference between a batch job and a streaming job in your pipeline?

A batch job groups many requests and gets one result file at the end. A streaming job sends one request and gets tokens as they are produced. In a pipeline, streaming suits user-facing work, while batch suits background work such as nightly enrichment. Many systems use both, with separate queues and separate cost budgets.

## 76: How do you store results so a rerun does not pay twice?

Write each result to storage keyed by custom_id and an input hash. Before you submit a request, check whether a result already exists for that key with the same input hash and prompt version. Skip the requests that have results, and submit only the rest. Store the prompt version in the key, because a prompt change should produce new results.

## 77: How do you validate a batch file before you upload it?

Parse every line, check that custom_id is present and unique, check that the URL or model field matches what you plan to call, and confirm the size limits. Catch problems locally, because a provider may only report a bad line after validation fails for the whole file. Some providers validate asynchronously and report errors at the end, so local checks save time.

```js
function validateBatchLines(lines) {
  const seen = new Set();
  const problems = [];
  lines.forEach((line, i) => {
    let row;
    try {
      row = JSON.parse(line);
    } catch {
      problems.push({ line: i + 1, reason: "invalid JSON" });
      return;
    }
    if (!row.custom_id)
      problems.push({ line: i + 1, reason: "missing custom_id" });
    if (seen.has(row.custom_id))
      problems.push({ line: i + 1, reason: "duplicate custom_id" });
    seen.add(row.custom_id);
  });
  return problems;
}
```

## 78: Why must custom_id be unique within a batch?

If two lines share a custom_id, you cannot tell which result belongs to which request. Some providers reject the file, and others accept it and return two results with the same key. Either way, your mapping breaks. Check for duplicates before upload.

## 79: How do you use the OpenAI batch endpoint for embeddings?

Create a JSONL file where each body is an embeddings request, with the url set to /v1/embeddings and the model and input fields filled in. Create the batch with that endpoint. Embedding batches have a separate cap on total inputs, so check the limits before you send a large corpus.

## 80: How do you combine multiple models or endpoints in one batch?

Most providers require one endpoint per batch. OpenAI, for example, takes a single endpoint for the whole file, and each input file can target only one model. To mix models or endpoints, create one batch per model or endpoint and store them under the same logical job in your own system.

## 81: What is a request body for a Gemini batch input file?

For Gemini, each JSONL line has a key and a request object that matches the GenerateContentRequest format. The key plays the role of custom_id. Each request can carry its own config, such as system instructions, tools, structured output settings or cached content.

## 82: What is the best way to handle long-running batch jobs in a web app?

Do not hold a request open while a batch runs. Create the batch in a background worker, save the job ID in your database, and return a job record to the user right away. The UI polls your own API for the job status, and your server polls or receives webhooks from the provider. This keeps the web tier fast and makes the job survive restarts.

## 83: How do you show batch progress to users?

Store request counts per job and update them from each poll. Show completed, failed and pending counts and a percentage. Remember that providers update counts in steps, so the progress bar may jump. Label the estimate as an estimate, and show the expected completion window instead of a fixed time.

## 84: How do you cancel a batch job from your own app?

Expose a cancel action that writes a cancel_requested flag in your database and calls the provider's cancel endpoint. Once cancelled, the provider finishes in-flight requests and returns partial results where supported. Mark the job as cancelled only after the provider confirms, and bill users only for the work done.

## 85: What is the difference between cancel and expiry for a batch?

Cancel is something you do on purpose. Expiry happens when the batch runs past its time window, such as 24 hours. With both, requests that completed are billed and kept, and unfinished requests are not billed. Your code should treat both as partial completion, not as a full failure.

## 86: How do you handle timeouts in your own batch workers?

Set an explicit timeout on each provider call, and treat a timeout as unknown, not as failed. The provider may still have finished the work. Before resubmitting, check the status by the stored job ID or the custom_id, because a resubmit can duplicate the work and the cost.

## 87: What does a batch job cost if you retry an entire batch?

You pay again for every request that runs in the new batch, including the ones that had already succeeded. Retry only the failed custom_ids. If you must resubmit the whole batch, first check your stored results, so you can skip the finished requests.

## 88: How do you test a batch pipeline before running it on full data?

Run the same pipeline on a small sample, such as 20 to 100 requests, with the same code path. Check the input file, the status transitions, the output parsing and the cost. Then run a larger sample before the full run. Many failures show up only after the provider's validation step, so do not skip the small run.

## 89: How do you monitor a batch pipeline in production?

Track the number of jobs by state, the average and maximum time to completion, the failure rate per job, the cost per job and the number of requests stuck past the expected window. Alert when a job stays in one state longer than its usual time. Log the provider batch ID with every log line so you can trace a problem to the provider's side.

## 90: How do you compare batch and synchronous performance in a test?

Run the same prompt set through both paths and measure the latency distribution, the success rate and the cost per request. Batch will look slower in wall-clock time for a single request but cheaper per request. Compare the total time to finish the whole dataset, because that is what the business cares about.

## 91: What is the risk of relying on a batch discount in your budget?

The discount depends on the provider's pricing, which can change. It also depends on the batch being processed at the batch rate, which may not happen if a provider falls back to other processing tiers. Build the budget with the full price as the ceiling, and treat the discount as a saving to confirm on the invoice.

## 92: How do you ensure batch outputs are valid JSON for later processing?

Use structured outputs where the provider supports them, such as JSON schema response formats, so the model returns data that matches a schema. Still parse and validate each result, because a result can be truncated when max_tokens is too low, or a model can refuse. Mark invalid rows for retry or review.

## 93: What happens to a result that was truncated because of max_tokens?

The model stops at the limit, and the result has a stop reason that says so. The text is incomplete. Check the stop reason or finish reason in each result, and for truncated answers either raise max_tokens and retry those requests, or flag them for review. Do not treat a truncated answer as a success.

## 94: How do you keep prompts consistent across a large batch?

Build each request from a single prompt template and a versioned config. Store the template version with each job. Avoid mixing templates in one batch unless you track which version produced each result, because mixed prompts make the output hard to compare.

## 95: How do you run a batch job from a cron schedule?

Use a scheduler, such as a cron job or a managed scheduler, to create the batch at a fixed time, such as nightly. The scheduled job should be idempotent: check whether a batch for that date already exists before creating one. Store the batch ID with the date key, so a rerun of the cron does not submit again.

## 96: What is the difference between a batch API and a queue of synchronous calls?

A queue of synchronous calls still sends each request one by one, uses your own concurrency and rate limits, and pays the normal price. A batch API hands the whole job to the provider, which schedules it when capacity allows, and charges less. A queue gives you more control over timing, while a batch API gives you lower cost and less work on your side.

## 97: Can you use both batch and synchronous paths in the same product?

Yes, and many products do. Send user-facing requests through the synchronous path and bulk or background work through batch. Keep a shared prompt builder and result parser, so both paths produce the same output format. This avoids two code paths that drift apart.

## 98: How do you handle a provider that changes a batch model or price mid-run?

Pin the model version in every request, such as a dated model ID instead of an alias. If a model is retired during a run, the provider may fail the affected requests. Read the deprecation notice, schedule the change between batches, and record the model ID in each result row so you can explain any difference later.

## 99: How do you handle different output formats from different providers?

Write a small adapter per provider that turns its output line into your own result shape, with fields such as customId, status, text, usage and error. Keep the rest of the pipeline on that shape. This way a switch from OpenAI to Anthropic, or a mixed run, changes only the adapter.

```js
function normalizeOpenAIRow(row) {
  return {
    customId: row.custom_id,
    status: row.response?.status_code === 200 ? "succeeded" : "failed",
    text: row.response?.body?.choices?.[0]?.message?.content ?? null,
    error: row.error ?? null,
  };
}

function normalizeAnthropicRow(entry) {
  const ok = entry.result.type === "succeeded";
  return {
    customId: entry.custom_id,
    status: ok ? "succeeded" : entry.result.type,
    text: ok ? entry.result.message.content[0].text : null,
    error: ok ? null : (entry.result.error ?? null),
  };
}
```

## 100: What is a good rule of thumb for when to use batch in a product?

Use batch when the result is not needed by a user in the current session, the volume is large, and the work can wait for hours. Use it for enrichment, evaluation and bulk generation. Keep it out of the path of anything a user waits on, and measure the saving against the extra code, storage and monitoring it adds.

---

# Advanced Questions (101-150)

## 101: How does a batch API schedule work internally?

Providers do not publish their scheduler details. The general model is a shared queue where batch work runs on spare or lower-priority capacity, so a job may wait until capacity frees up. That is why the turnaround target is hours, not minutes, and why many jobs finish much earlier. Do not design SLAs around the fastest observed time.

## 102: Why can a batch job finish early even though the target is 24 hours?

The 24-hour figure is a deadline, not an expected duration. When capacity is free, providers process the queue quickly, so most jobs finish in minutes or under an hour. Your pipeline should accept any finish time before the deadline and should not assume a fixed delay.

## 103: What is the difference between a batch job SLA and a per-request latency target?

A batch SLA covers the whole job: it is the time before every request must be processed or the job expires. A per-request latency target measures one call. Batch has no per-request latency guarantee, so a single item can wait the full window while others finish fast. If you need an upper bound on one item, batch is the wrong tool.

## 104: How do the OpenAI background windows differ from the Batch API?

Background mode on the Responses API lets you run one long request asynchronously. The 2h and 8h completion windows are discounted and sit under the same batch and background token limits. The soonest window is not discounted and uses regular limits. The Batch API is for many requests in a file with a 24h window, so pick background for a single long agent run and Batch for bulk work.

## 105: What is service_tier flex and how does it differ from batch?

Flex is an OpenAI service tier for the synchronous APIs. You still send one request per call and wait for the response, but the price is lower and responses can be slower or may fail with a resource-unavailable error that you must retry. Batch is asynchronous, uses a file and returns results later. Flex fits latency tolerant calls that still need an immediate HTTP reply.

## 106: How do you design a fallback from batch to flex or synchronous calls?

Set a deadline for each job. If the batch has not completed by a time that is too late for the business, send the remaining requests through the synchronous or flex path at full or reduced cost, and record which path produced each result. Keep the fallback behind a feature flag, and track its cost so a surge does not blow the budget.

## 107: How do batch limits interact with rate limits and token queues?

Batch jobs usually have their own queued token limit per model, separate from the requests-per-minute and tokens-per-minute limits for synchronous calls. On OpenAI, the queued limit is shared with background 2h and 8h requests. Check the limit before a large submit, because a job that exceeds it can fail at validation.

## 108: How would you design idempotent job submission across retries?

Generate a job ID in your database first, with status pending, before any provider call. Use a unique constraint on the logical job key, such as dataset ID plus date. Submit to the provider with an idempotency key where supported. Save the returned provider batch ID in the same transaction that moves the status to submitted. If the process crashes between the provider call and the save, a reconciliation job can find the orphan by listing recent batches with your metadata.

## 109: Do providers return metadata you can use to find orphaned batches?

Some do. OpenAI and Anthropic let you attach metadata or list recent batches, and Bedrock lets you list jobs and filter by name. A reconciliation job can list recent provider batches, match them against your records by a name or metadata field, and fix any rows that are stuck. Put a stable job name in every batch you create, so this lookup works.

## 110: How do you design exactly once processing for results?

True exactly once is not possible across a network, so aim for effectively once. Process each result inside a transaction that writes the output row and marks the request as done, using custom_id as the key with a unique constraint. A redelivered result then fails the insert and is skipped. Store side effects, such as emails or billing events, in the same transaction or behind an outbox table.

## 111: What is the outbox pattern and why use it with batch?

The outbox pattern writes an event to a table in the same database transaction as the state change. A separate relay reads the table and publishes the event to a queue. This avoids the case where the database commits but the message is lost, or the message is sent but the database rolls back. It fits batch results, because each result should trigger downstream work exactly once.

## 112: How do you handle very large result files?

Stream the result file line by line, process each row, and write results in chunks to your database. Never read the full file into memory with a call such as text() on a multi-gigabyte body. Use a checkpoint, such as the last processed line number or custom_id, so a crash resumes where it stopped.

```js
import fs from "node:fs";
import readline from "node:readline";

async function processResultFile(path, handleRow) {
  const rl = readline.createInterface({
    input: fs.createReadStream(path),
    crlfDelay: Infinity,
  });
  let lineNo = 0;
  for await (const line of rl) {
    lineNo += 1;
    if (!line.trim()) continue;
    await handleRow(JSON.parse(line), lineNo); // save lineNo as the checkpoint
  }
}
```

## 113: What is the best way to download a provider result file in Node.js?

Use the SDK's content method, or a streamed HTTP response, and write it to disk before parsing. Some SDKs return the whole body in memory, so check the SDK docs for a streaming option. Save the file with a checksum, so you can verify it later and avoid reprocessing an incomplete download.

## 114: How do you cope with results that arrive out of order?

Do not depend on order. Index results by custom_id in your database and process each one independently. If your downstream step needs ordering, sort by your own sequence number, not by the line position in the provider file.

## 115: How do you run a batch pipeline across multiple regions or accounts?

Keep one logical job that maps to several provider batches, one per region or account. Track each child batch separately with its own status and retry state. Route each request to the right region based on data residency rules. For Bedrock and Vertex, the region is part of the resource ARN or the job location, so choose it at creation time.

## 116: How does Vertex AI handle BigQuery input and output regions?

The BigQuery input and output datasets must be in the same region as the batch job. Multi-region datasets are not supported for this feature. Plan the dataset layout before you build the pipeline, because moving data between regions adds cost and time.

## 117: What IAM and access setup does Bedrock batch need?

The job uses a service role that you pass as roleArn. That role must read the input S3 location, write to the output location, and be trusted by the Bedrock service. Your calling identity needs permission to pass that role. Missing permissions are a common cause of failed jobs, so test with a small job first.

## 118: What are the security risks of batch input files in object storage?

Input and output files can contain personal or confidential data, so restrict bucket access with IAM and encrypt at rest. Use a dedicated bucket per workload, enable versioning or object lock where needed, and set lifecycle rules so results are deleted on schedule. Remember that prompts can contain secrets, so scan them before upload.

## 119: How do you handle personal data in batch requests?

Decide whether the data needs to be sent at all. Redact or pseudonymize fields before writing the JSONL file, and keep the mapping in your own secure store. Check the provider's data retention terms for batch, because storage periods for batch inputs and outputs can differ from those for synchronous calls. Document the retention period in your data processing records.

## 120: What does zero data retention mean for batch APIs?

Zero data retention (ZDR) is a contract option where the provider does not keep your data after the response. Batch often cannot meet ZDR in the same way, because the provider must store the input and output until the results are ready and downloaded. Check the current feature table before you send regulated data through batch, and confirm with the provider in writing.

## 121: How do you protect against prompt injection in batch content?

Batch runs often process untrusted documents, such as user uploads or web pages. Treat the document text as data, keep system instructions separate, and use structured outputs so the model returns a fixed schema. Validate the result in your code. Do not let batch results trigger actions without a review step if they come from untrusted input.

## 122: How do you keep costs under control with a large batch budget?

Set a budget per job before submit, using the cost estimate with a margin. Enforce a hard cap in your submit code by refusing to create a batch that would exceed the cap. Track actual spend per job by summing usage from the results, and compare it with the estimate after each run to refine the model.

## 123: How do you read token usage from batch results to track cost?

Each successful result includes usage data, such as input and output token counts. Sum these per job and per model in your results pipeline, and store them next to the result. Compare the sum with the provider's invoice to catch missing rows or pricing changes.

## 124: What is the cost difference between batch and prompt caching in a long pipeline?

Both reduce cost, but they work on different parts of the bill. Batch halves the price of the whole request. Caching reduces the price of repeated input tokens. For a pipeline that sends the same long document with many questions, use both if the provider allows stacking, and check that the discounts do not conflict in your provider's pricing rules.

## 125: How do you test cost estimates against real results?

Run a sample of about 1 percent of the dataset, record the actual token usage, and compare it with the estimate for the same sample. Compute the ratio and use it to correct the full-run estimate. Repeat the test when the prompt or model changes, because both affect token counts.

## 126: How would you design a generic async inference service?

Expose a submit endpoint that accepts a job spec and returns a job ID with status queued. Store the job in a database, push work items to a queue, and let workers call the model. A status endpoint returns the job state and a result location. Add webhooks for clients that want push notifications. Keep the provider behind an adapter, so the service can switch providers, and record every state change for audit.

## 127: What fields should an async job record contain?

Store the job ID, the tenant or user ID, the job type, the provider and model, the input location, the status, the provider batch ID, the created, submitted and finished timestamps, the request counts, the cost estimate and actual cost, the error summary, the result location, the expiry date and a version number for optimistic locking. These fields cover tracking, billing, cleanup and debugging.

## 128: How do you implement optimistic locking for job status updates?

Add a version column and include it in the update condition, such as UPDATE jobs SET status = $1, version = version + 1 WHERE id = $2 AND version = $3. If zero rows change, another worker updated the job first, so reread and decide. This prevents two pollers from overwriting each other's state.

## 129: How do you clean up expired jobs and their files?

Run a scheduled cleanup that deletes input and output files older than the retention period, both at the provider, where you can, and in your own storage. Keep the job row with a deleted flag for audit. Delete the provider files only after you have copied the results you need, because provider deletion is usually permanent.

## 130: How do you design the result storage for batch outputs?

Store the raw provider output as a compressed JSONL file in object storage, keyed by job ID. Store the parsed fields in a database table keyed by custom_id and job ID. The raw file is the source of truth for audits and reprocessing, and the table supports queries and application reads.

## 131: What is the difference between at most once, at least once and exactly once delivery?

At most once means a message can be lost but never repeated. At least once means it is never lost but may repeat. Exactly once means it is processed one time, which is hard to guarantee across systems. Queues like SQS standard give at least once, so batch and async workers must be idempotent to behave as if the work ran once.

## 132: How do you make a worker crash-safe during a long model call?

Record the attempt before the call, with a started timestamp. Use a lease with an expiry, so another worker can take over if the first one dies. Extend the lease while the call runs, and make the final write conditional on the lease owner. If the worker dies, the lease expires and the job is retried.

## 133: What is a lease in a job queue?

A lease is a time-limited claim on a job. A worker takes the lease, does the work and releases it. If the worker crashes, the lease expires and another worker can claim the job. Leases avoid two workers running the same job at once and are the basis of many job systems, including the lock model in BullMQ.

## 134: How do you choose between Redis-based queues and SQS for async inference?

BullMQ on Redis gives you rich features, such as delayed jobs, priorities, rate limiters, flows and job events, but you run and scale Redis yourself or pay for a managed one. SQS is fully managed and scales without tuning, but it has fewer built-in features, and you build scheduling and status tracking yourself. Pick based on your team's operating model and the features you need.

## 135: How do you enforce per-tenant fairness in a shared batch pipeline?

Use separate queues or priority groups per tenant, and limit the number of concurrent jobs per tenant. Without this, one large customer can fill the queue and delay everyone else. For providers, use a shared token budget per tenant, so no single tenant consumes all of your queued capacity.

## 136: How do you handle provider outages during a batch run?

Treat an outage as a pause, not a failure. Stop submitting new batches, keep polling existing ones with a longer interval, and extend your own deadlines only when the provider confirms the impact. Alert the team, and decide in advance whether to fall back to another provider. A fallback needs the same prompt and output format, so keep the adapter layer ready.

## 137: How do you test a batch pipeline without calling the provider?

Build a fake provider adapter that returns canned status and result files. Use it in unit tests and in local integration tests. Inject failures, such as an expired job, a partial failure, a duplicate line and a truncated file, and check that the pipeline handles each one. Keep a small set of real provider tests for smoke checks.

## 138: How do you version prompts and models across long-running batch jobs?

Record the prompt version and model ID on the job row, and include them in the custom_id or the result row. If you change a prompt while a job is running, the old job keeps the old version. Use a migration plan for results that need reprocessing, and never overwrite old results without a version marker.

## 139: What are the trade-offs of a single large batch versus many small batches?

A large batch gives fewer submit and poll calls and a simpler model, but a single failure or an expiry affects more work, and a late job can delay everything. Many small batches spread the risk and let you start downstream work earlier, but add more tracking and more provider calls. Choose a size that fits your limits and your recovery plan.

## 140: How do you deal with a batch that is almost, but not fully, complete near its deadline?

Decide the cutoff before the deadline, such as 90 percent of the window. Near the deadline, collect the completed results, mark the remaining requests as expired, and send them through a fallback path if the business needs them. Do not wait for the last few requests, because they may never finish.

## 141: What is a dead letter queue and how does it work with batch?

A dead letter queue (DLQ) holds messages that failed after the maximum number of attempts. For batch, the DLQ holds failed requests or whole failed jobs with their errors. A separate process reviews them, fixes the input or the code, and reprocesses the items. Keep the DLQ monitored, because a growing DLQ is an early signal that something upstream broke.

## 142: How do you monitor queue depth and worker health?

Track queue length, the age of the oldest message, worker count, the processing rate and the error rate. Alert on age, not only on length, because a short queue with old messages means workers are stuck. Expose metrics such as queue_oldest_age_seconds and jobs_by_state through your normal monitoring stack.

## 143: How do you handle a job that exceeds the provider's maximum request size?

Split the job at submit time. The batch builder should check size limits and split the dataset into several provider batches before upload. Store the split in your job tree, so you can track each child batch and merge the results later.

## 144: How do you compare two model versions with batch evaluation?

Create two batches over the same dataset with the same custom_ids, one per model. When both finish, join the results on custom_id and compare scores, costs and latency. Use a fixed seed or a deterministic setting where the provider supports it, and report results with a confidence interval, because single runs vary.

## 145: How do you keep a batch evaluation reproducible?

Pin the model version, freeze the prompt template and dataset snapshot, and store all of them with the job. Record the request body, the provider batch ID and the full result file. With these, you can rerun the same evaluation later and explain any change in scores.

## 146: What are the edge cases in cancellation and expiry for billing?

Requests that completed before cancellation or expiry are billed, and unfinished ones are not. Requests that were in progress at the moment of cancel may finish and still be billed. Your billing system must use the provider's final request counts, not the number you submitted, and must handle a job that ends with a mix of statuses.

## 147: How do you handle schema changes in the output of a long-running job?

Store the schema version with each result, and write a parser for each version. Do not assume a new provider release keeps the same output shape. Test the parser against a recent sample when the provider announces a change, and keep old parsers until all old results are processed or expired.

## 148: How would you explain batch versus streaming to a product manager?

Batch is like sending a bulk order to a factory. You pay less per item and get everything back at the end, but you do not know exactly when. Streaming is like a conversation, where the answer comes back as it is written. Use batch for work that can wait, and streaming for anything a person is watching.

## 149: How do you decide when batch is the wrong choice?

Batch is wrong when a person waits for the result, when the work needs an answer within seconds, when the input depends on an earlier output in the same run, or when the volume is small enough that the extra code costs more than the saving. It is also wrong when the data cannot leave your system under current policy. In these cases, use synchronous calls or a streaming path.

## 150: Design question: how would you build a nightly enrichment pipeline for 2 million documents?

Start with a scheduled job that selects new or changed documents and writes JSONL chunks to object storage, keeping each chunk under the provider's size and request limits. Create one provider batch per chunk and store the mapping in a job table. A poller or webhook handler collects results, validates each row, writes outputs keyed by custom_id and records usage and cost. Failed rows go to a dead letter table for retry. Budget and alerts cap spend, a reconciliation job fixes orphaned batches, and a cleanup job removes files after the retention window. Measure cost per document and time to completion to tune the chunk size.
