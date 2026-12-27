# Anthropic Messages API: Prompt Caching and Batching Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers prompt caching and the Message Batches API in the Anthropic Messages API. The code uses the `@anthropic-ai/sdk` package for Node.js, and the prices, limits and minimum lengths come from the current Claude Platform docs. Model names such as `claude-sonnet-5-5` are examples, so check the models page before you copy one into production.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is prompt caching in the Anthropic Messages API?](#1-what-is-prompt-caching-in-the-anthropic-messages-api)
- [2: How do you install the Anthropic SDK and send a first request in Node.js?](#2-how-do-you-install-the-anthropic-sdk-and-send-a-first-request-in-nodejs)
- [3: What does the cache_control field do?](#3-what-does-the-cache_control-field-do)
- [4: Which cache types can you set in cache_control?](#4-which-cache-types-can-you-set-in-cache_control)
- [5: Where can you place a cache breakpoint?](#5-where-can-you-place-a-cache-breakpoint)
- [6: How does the API decide whether a cached prefix matches?](#6-how-does-the-api-decide-whether-a-cached-prefix-matches)
- [7: What is the default lifetime of a prompt cache entry?](#7-what-is-the-default-lifetime-of-a-prompt-cache-entry)
- [8: How do you ask for the 1-hour cache duration in Node.js?](#8-how-do-you-ask-for-the-1-hour-cache-duration-in-nodejs)
- [9: What is the minimum prompt length for caching?](#9-what-is-the-minimum-prompt-length-for-caching)
- [10: What happens when a prompt is shorter than the minimum cacheable length?](#10-what-happens-when-a-prompt-is-shorter-than-the-minimum-cacheable-length)
- [11: What do the cache_creation_input_tokens and cache_read_input_tokens fields mean?](#11-what-do-the-cache_creation_input_tokens-and-cache_read_input_tokens-fields-mean)
- [12: How do you check whether a request hit the cache?](#12-how-do-you-check-whether-a-request-hit-the-cache)
- [13: What does input_tokens mean when prompt caching is on?](#13-what-does-input_tokens-mean-when-prompt-caching-is-on)
- [14: How much does writing to the cache cost?](#14-how-much-does-writing-to-the-cache-cost)
- [15: How much does reading from the cache cost?](#15-how-much-does-reading-from-the-cache-cost)
- [16: Do cache breakpoints cost anything themselves?](#16-do-cache-breakpoints-cost-anything-themselves)
- [17: How many explicit cache breakpoints can one request have?](#17-how-many-explicit-cache-breakpoints-can-one-request-have)
- [18: What is the order of the prompt cache hierarchy?](#18-what-is-the-order-of-the-prompt-cache-hierarchy)
- [19: What counts as an identical prefix for a cache hit?](#19-what-counts-as-an-identical-prefix-for-a-cache-hit)
- [20: Can you put cache_control on a thinking block?](#20-can-you-put-cache_control-on-a-thinking-block)
- [21: Are cache entries shared between different organizations?](#21-are-cache-entries-shared-between-different-organizations)
- [22: What is the Message Batches API?](#22-what-is-the-message-batches-api)
- [23: How much does the Message Batches API cost?](#23-how-much-does-the-message-batches-api-cost)
- [24: What are the size limits for one message batch?](#24-what-are-the-size-limits-for-one-message-batch)
- [25: How long does a batch take to finish?](#25-how-long-does-a-batch-take-to-finish)
- [26: How do you create a batch in Node.js?](#26-how-do-you-create-a-batch-in-nodejs)
- [27: What are the rules for custom_id?](#27-what-are-the-rules-for-custom_id)
- [28: What does processing_status tell you about a batch?](#28-what-does-processing_status-tell-you-about-a-batch)
- [29: How do you check the status of a batch in Node.js?](#29-how-do-you-check-the-status-of-a-batch-in-nodejs)
- [30: How do you list your batches in Node.js?](#30-how-do-you-list-your-batches-in-nodejs)
- [31: How do you cancel a batch?](#31-how-do-you-cancel-a-batch)
- [32: How do you read the results of a batch?](#32-how-do-you-read-the-results-of-a-batch)
- [33: What are the four result types in a batch?](#33-what-are-the-four-result-types-in-a-batch)
- [34: Are you billed for errored or canceled requests in a batch?](#34-are-you-billed-for-errored-or-canceled-requests-in-a-batch)
- [35: How long are batch results kept?](#35-how-long-are-batch-results-kept)
- [36: Can a batch request use stream: true?](#36-can-a-batch-request-use-stream-true)
- [37: What is the minimum max_tokens value for a batch request?](#37-what-is-the-minimum-max_tokens-value-for-a-batch-request)
- [38: Can you change a batch after you submit it?](#38-can-you-change-a-batch-after-you-submit-it)
- [39: What is the shape of one request inside a batch?](#39-what-is-the-shape-of-one-request-inside-a-batch)
- [40: What is request_counts on a batch?](#40-what-is-request_counts-on-a-batch)
- [41: What is results_url on a batch?](#41-what-is-results_url-on-a-batch)
- [42: Which fields are required in messages.create?](#42-which-fields-are-required-in-messagescreate)
- [43: How do you send a system prompt with the Messages API?](#43-how-do-you-send-a-system-prompt-with-the-messages-api)
- [44: Which roles can a message have in the Messages API?](#44-which-roles-can-a-message-have-in-the-messages-api)
- [45: What does the content of a response look like?](#45-what-does-the-content-of-a-response-look-like)
- [46: How do you get the text from a response in Node.js?](#46-how-do-you-get-the-text-from-a-response-in-nodejs)
- [47: Why does the first request usually write to the cache and later ones read from it?](#47-why-does-the-first-request-usually-write-to-the-cache-and-later-ones-read-from-it)
- [48: What is the usage field for cache writes in the 1-hour and 5-minute tiers?](#48-what-is-the-usage-field-for-cache-writes-in-the-1-hour-and-5-minute-tiers)
- [49: Does prompt caching change the answer the model gives?](#49-does-prompt-caching-change-the-answer-the-model-gives)
- [50: Which environment variable does the Node.js SDK read for the API key by default?](#50-which-environment-variable-does-the-nodejs-sdk-read-for-the-api-key-by-default)

### Moderate Questions (51-100)

- [51: How do you cache a system prompt in Node.js?](#51-how-do-you-cache-a-system-prompt-in-nodejs)
- [52: How do you cache tool definitions?](#52-how-do-you-cache-tool-definitions)
- [53: How do you cache a long multi-turn conversation?](#53-how-do-you-cache-a-long-multi-turn-conversation)
- [54: What is automatic caching and how do you turn it on?](#54-what-is-automatic-caching-and-how-do-you-turn-it-on)
- [55: What happens if you use automatic caching with 4 explicit breakpoints?](#55-what-happens-if-you-use-automatic-caching-with-4-explicit-breakpoints)
- [56: What happens if the automatic and explicit TTLs differ on the last block?](#56-what-happens-if-the-automatic-and-explicit-ttls-differ-on-the-last-block)
- [57: What is the lookback window for a cache hit?](#57-what-is-the-lookback-window-for-a-cache-hit)
- [58: How do you handle a very long prompt where the earlier cache entry is outside the lookback window?](#58-how-do-you-handle-a-very-long-prompt-where-the-earlier-cache-entry-is-outside-the-lookback-window)
- [59: Why does changing one tool definition invalidate the whole cache?](#59-why-does-changing-one-tool-definition-invalidate-the-whole-cache)
- [60: What is a change that invalidates the system and messages caches but not tools?](#60-what-is-a-change-that-invalidates-the-system-and-messages-caches-but-not-tools)
- [61: Why might a timestamp in the system prompt stop cache hits?](#61-why-might-a-timestamp-in-the-system-prompt-stop-cache-hits)
- [62: How do you order a prompt so that it caches well?](#62-how-do-you-order-a-prompt-so-that-it-caches-well)
- [63: What is the ordering rule when you mix 1-hour and 5-minute cache entries?](#63-what-is-the-ordering-rule-when-you-mix-1-hour-and-5-minute-cache-entries)
- [64: How do you work out the total input tokens billed for a request?](#64-how-do-you-work-out-the-total-input-tokens-billed-for-a-request)
- [65: How do you verify caching in an automated test?](#65-how-do-you-verify-caching-in-an-automated-test)
- [66: How do you warm a cache before real traffic arrives?](#66-how-do-you-warm-a-cache-before-real-traffic-arrives)
- [67: Does automatic caching work on Amazon Bedrock?](#67-does-automatic-caching-work-on-amazon-bedrock)
- [68: How do you cache an image in a message?](#68-how-do-you-cache-an-image-in-a-message)
- [69: How do you cache tool results in an agent loop?](#69-how-do-you-cache-tool-results-in-an-agent-loop)
- [70: How do you monitor cache effectiveness in production?](#70-how-do-you-monitor-cache-effectiveness-in-production)
- [71: When is a 1-hour cache worth its higher write cost?](#71-when-is-a-1-hour-cache-worth-its-higher-write-cost)
- [72: How do you use caching with a large document that users ask questions about?](#72-how-do-you-use-caching-with-a-large-document-that-users-ask-questions-about)
- [73: Does caching apply to the output tokens?](#73-does-caching-apply-to-the-output-tokens)
- [74: How do you make requests in one batch share a cached prefix?](#74-how-do-you-make-requests-in-one-batch-share-a-cached-prefix)
- [75: Why should you keep a steady stream of requests in a batch when you rely on caching?](#75-why-should-you-keep-a-steady-stream-of-requests-in-a-batch-when-you-rely-on-caching)
- [76: Is a cache hit guaranteed in a batch?](#76-is-a-cache-hit-guaranteed-in-a-batch)
- [77: How do you turn a list of documents into a batch in Node.js?](#77-how-do-you-turn-a-list-of-documents-into-a-batch-in-nodejs)
- [78: How do you poll a batch until it ends in Node.js?](#78-how-do-you-poll-a-batch-until-it-ends-in-nodejs)
- [79: How do you handle failed requests in a batch?](#79-how-do-you-handle-failed-requests-in-a-batch)
- [80: How do you process batch results without loading the whole file into memory?](#80-how-do-you-process-batch-results-without-loading-the-whole-file-into-memory)
- [81: How do you match batch results to your own records?](#81-how-do-you-match-batch-results-to-your-own-records)
- [82: What happens to requests in a batch that expire?](#82-what-happens-to-requests-in-a-batch-that-expire)
- [83: When should you use a batch instead of normal synchronous calls?](#83-when-should-you-use-a-batch-instead-of-normal-synchronous-calls)
- [84: Does the Batches API support tool use?](#84-does-the-batches-api-support-tool-use)
- [85: Which Messages parameters are not supported in batch requests?](#85-which-messages-parameters-are-not-supported-in-batch-requests)
- [86: Do batch rate limits apply separately from normal rate limits?](#86-do-batch-rate-limits-apply-separately-from-normal-rate-limits)
- [87: What does an errored result contain?](#87-what-does-an-errored-result-contain)
- [88: How do you delete a batch?](#88-how-do-you-delete-a-batch)
- [89: Can a batch go over your workspace spend limit?](#89-can-a-batch-go-over-your-workspace-spend-limit)
- [90: How do you configure retries for SDK calls?](#90-how-do-you-configure-retries-for-sdk-calls)
- [91: How do you count tokens before you send a request?](#91-how-do-you-count-tokens-before-you-send-a-request)
- [92: How do you cache a document that you send as a PDF or text block?](#92-how-do-you-cache-a-document-that-you-send-as-a-pdf-or-text-block)
- [93: Do the batch discount and the cache discount stack?](#93-do-the-batch-discount-and-the-cache-discount-stack)
- [94: How do you handle more than 100,000 requests in one job?](#94-how-do-you-handle-more-than-100000-requests-in-one-job)
- [95: Why should you store batch IDs in your own database?](#95-why-should-you-store-batch-ids-in-your-own-database)
- [96: How do you make a batch job safe to rerun?](#96-how-do-you-make-a-batch-job-safe-to-rerun)
- [97: What is the best way to handle a result with a refusal or a stop reason that is not end_turn?](#97-what-is-the-best-way-to-handle-a-result-with-a-refusal-or-a-stop-reason-that-is-not-end_turn)
- [98: How do you cache thinking-enabled conversations?](#98-how-do-you-cache-thinking-enabled-conversations)
- [99: How should you set up caching for a chat app with many separate sessions?](#99-how-should-you-set-up-caching-for-a-chat-app-with-many-separate-sessions)
- [100: When is prompt caching not worth the extra setup?](#100-when-is-prompt-caching-not-worth-the-extra-setup)

### Advanced Questions (101-150)

- [101: How does the API decide whether a cache entry exists for a prefix?](#101-how-does-the-api-decide-whether-a-cache-entry-exists-for-a-prefix)
- [102: Why is the cache keyed on the whole prefix and not on individual blocks?](#102-why-is-the-cache-keyed-on-the-whole-prefix-and-not-on-individual-blocks)
- [103: What are the cache write and read multipliers for Sonnet 5.5?](#103-what-are-the-cache-write-and-read-multipliers-for-sonnet-55)
- [104: Why is Haiku 5.5 priced differently for long prompts?](#104-why-is-haiku-55-priced-differently-for-long-prompts)
- [105: How do you compute the cost of a request that mixes a 1-hour write, a 5-minute write and a read?](#105-how-do-you-compute-the-cost-of-a-request-that-mixes-a-1-hour-write-a-5-minute-write-and-a-read)
- [106: Why must a 1-hour entry come before a 5-minute entry?](#106-why-must-a-1-hour-entry-come-before-a-5-minute-entry)
- [107: How does the 20-position lookback interact with long agent loops?](#107-how-does-the-20-position-lookback-interact-with-long-agent-loops)
- [108: What is cache thrashing and how do you prevent it?](#108-what-is-cache-thrashing-and-how-do-you-prevent-it)
- [109: How do the tools, system and messages levels handle a change to tool_choice?](#109-how-do-the-tools-system-and-messages-levels-handle-a-change-to-tool_choice)
- [110: Why do thinking settings sometimes invalidate the cache?](#110-why-do-thinking-settings-sometimes-invalidate-the-cache)
- [111: How do you design a multi-tenant app so that one tenant's cache does not affect another?](#111-how-do-you-design-a-multi-tenant-app-so-that-one-tenants-cache-does-not-affect-another)
- [112: Is there a security risk in caching a prefix that contains private user data?](#112-is-there-a-security-risk-in-caching-a-prefix-that-contains-private-user-data)
- [113: How do you handle concurrency when many requests arrive for the same new prefix at once?](#113-how-do-you-handle-concurrency-when-many-requests-arrive-for-the-same-new-prefix-at-once)
- [114: What is the trade-off in using max_tokens: 0 to warm a cache?](#114-what-is-the-trade-off-in-using-max_tokens-0-to-warm-a-cache)
- [115: How do you keep a 5-minute cache alive during a slow workflow?](#115-how-do-you-keep-a-5-minute-cache-alive-during-a-slow-workflow)
- [116: What does the usage object look like for a request with mixed TTLs?](#116-what-does-the-usage-object-look-like-for-a-request-with-mixed-ttls)
- [117: How do you build a cost dashboard for caching in Node.js?](#117-how-do-you-build-a-cost-dashboard-for-caching-in-nodejs)
- [118: What do the batch results tell you about cache hits?](#118-what-do-the-batch-results-tell-you-about-cache-hits)
- [119: How does the batch processing order affect cache hits?](#119-how-does-the-batch-processing-order-affect-cache-hits)
- [120: How do you recover from a batch that ends with many expired requests?](#120-how-do-you-recover-from-a-batch-that-ends-with-many-expired-requests)
- [121: How do you design a batch pipeline that survives process restarts?](#121-how-do-you-design-a-batch-pipeline-that-survives-process-restarts)
- [122: How should you handle a batch that is canceled by mistake?](#122-how-should-you-handle-a-batch-that-is-canceled-by-mistake)
- [123: What is the cost of storing batch results for the full 29 days?](#123-what-is-the-cost-of-storing-batch-results-for-the-full-29-days)
- [124: Why might a team choose batches over parallel synchronous calls even when latency is fine?](#124-why-might-a-team-choose-batches-over-parallel-synchronous-calls-even-when-latency-is-fine)
- [125: How do you test a batch job without spending the full budget?](#125-how-do-you-test-a-batch-job-without-spending-the-full-budget)
- [126: How do you handle the validation errors that appear only after a batch has ended?](#126-how-do-you-handle-the-validation-errors-that-appear-only-after-a-batch-has-ended)
- [127: How do you avoid duplicate work when the same record is queued twice?](#127-how-do-you-avoid-duplicate-work-when-the-same-record-is-queued-twice)
- [128: How do you version prompts when you cache them?](#128-how-do-you-version-prompts-when-you-cache-them)
- [129: What is the risk of putting a per-request ID in the system prompt?](#129-what-is-the-risk-of-putting-a-per-request-id-in-the-system-prompt)
- [130: How do you structure caching for an agent that uses many tools?](#130-how-do-you-structure-caching-for-an-agent-that-uses-many-tools)
- [131: What is the cost of a cache miss compared to a cache read?](#131-what-is-the-cost-of-a-cache-miss-compared-to-a-cache-read)
- [132: How do you plan the break-even point for a cached prefix?](#132-how-do-you-plan-the-break-even-point-for-a-cached-prefix)
- [133: How do you think about caching in an evaluation harness that runs the same prompt many times?](#133-how-do-you-think-about-caching-in-an-evaluation-harness-that-runs-the-same-prompt-many-times)
- [134: What is the risk of a cache hit that returns stale content?](#134-what-is-the-risk-of-a-cache-hit-that-returns-stale-content)
- [135: How do you handle a 400 error caused by cache_control?](#135-how-do-you-handle-a-400-error-caused-by-cache_control)
- [136: How does caching interact with the context window?](#136-how-does-caching-interact-with-the-context-window)
- [137: How do you decide between a long cached prompt and retrieval for large corpora?](#137-how-do-you-decide-between-a-long-cached-prompt-and-retrieval-for-large-corpora)
- [138: What is the effect of prompt caching on time to first token?](#138-what-is-the-effect-of-prompt-caching-on-time-to-first-token)
- [139: How would you migrate an app from synchronous calls to batches?](#139-how-would-you-migrate-an-app-from-synchronous-calls-to-batches)
- [140: How do you handle batch results that arrive in a different order than the requests?](#140-how-do-you-handle-batch-results-that-arrive-in-a-different-order-than-the-requests)
- [141: What is the expected behavior when a request in a batch fails validation after the batch is created?](#141-what-is-the-expected-behavior-when-a-request-in-a-batch-fails-validation-after-the-batch-is-created)
- [142: How do you protect a batch pipeline against bad data that inflates cost?](#142-how-do-you-protect-a-batch-pipeline-against-bad-data-that-inflates-cost)
- [143: How do you use prompt caching and batches together for a large classification job?](#143-how-do-you-use-prompt-caching-and-batches-together-for-a-large-classification-job)
- [144: What is a good way to size a batch for speed and retries?](#144-what-is-a-good-way-to-size-a-batch-for-speed-and-retries)
- [145: How do you explain caching to a product manager who asks why the cost changed?](#145-how-do-you-explain-caching-to-a-product-manager-who-asks-why-the-cost-changed)
- [146: What is the relationship between batch status and billing?](#146-what-is-the-relationship-between-batch-status-and-billing)
- [147: How do you handle a long-running batch that must finish before a deadline?](#147-how-do-you-handle-a-long-running-batch-that-must-finish-before-a-deadline)
- [148: What should a code reviewer check in a PR that changes caching?](#148-what-should-a-code-reviewer-check-in-a-pr-that-changes-caching)
- [149: How do you pick between automatic caching and explicit breakpoints?](#149-how-do-you-pick-between-automatic-caching-and-explicit-breakpoints)
- [150: What is a sound plan for rolling out a caching change to production?](#150-what-is-a-sound-plan-for-rolling-out-a-caching-change-to-production)

---

# Easy Questions (1-50)

## 1: What is prompt caching in the Anthropic Messages API?

Prompt caching lets the API save the processed form of a prompt prefix, so later requests that start with the same text can reuse it. The model still reads the prompt, but the cached part is processed faster and billed at a lower rate for reads. It helps most when a large system prompt, a set of tool definitions or a long document is sent again and again.

## 2: How do you install the Anthropic SDK and send a first request in Node.js?

Install the package with `npm install @anthropic-ai/sdk`. Create a client with `new Anthropic()`, which reads the `ANTHROPIC_API_KEY` environment variable. Then call `client.messages.create()` with a model, a `max_tokens` value and a list of messages.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic(); // reads ANTHROPIC_API_KEY

const message = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 300,
  messages: [{ role: "user", content: "Say hello in French." }],
});

console.log(message.content[0].text);
```

## 3: What does the cache_control field do?

`cache_control` marks a block of the request as a cache breakpoint. The API caches everything from the start of the request up to and including that block. On a later request, if the prefix up to the breakpoint is identical, the API reads it from the cache instead of processing it again.

## 4: Which cache types can you set in cache_control?

The only cache type is `ephemeral`, so the value is always `{ type: "ephemeral" }`. You can leave out the TTL to get the default 5-minute cache, or add `ttl: "1h"` to get a 1-hour cache.

## 5: Where can you place a cache breakpoint?

You can put `cache_control` on a block in the `tools` array, on a text block in `system`, or on a content block inside a message. A breakpoint on a block caches everything before it, including that block. Thinking blocks cannot take `cache_control` directly.

## 6: How does the API decide whether a cached prefix matches?

The cache works on prefixes. A hit needs the request to start with exactly the same content as the cached entry, up to the breakpoint. Any change in the text, images or structure before the breakpoint means a miss, even if the text after the breakpoint is different.

## 7: What is the default lifetime of a prompt cache entry?

The default lifetime is 5 minutes. Each time the entry is read, the timer is reset at no extra cost. An entry that is not read within 5 minutes expires, and the next request writes a new entry.

## 8: How do you ask for the 1-hour cache duration in Node.js?

Add `ttl: "1h"` to the `cache_control` object. The 1-hour cache costs more to write than the 5-minute cache, but it lasts longer, which helps when requests come in gaps longer than 5 minutes.

```js
const response = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 500,
  system: [
    {
      type: "text",
      text: LONG_STYLE_GUIDE,
      cache_control: { type: "ephemeral", ttl: "1h" },
    },
  ],
  messages: [{ role: "user", content: "Rewrite this paragraph." }],
});
```

## 9: What is the minimum prompt length for caching?

The minimum depends on the model. Sonnet 5.5, Haiku 5.5 and Opus 5.5 need 512 tokens or more for the cached prefix. Sonnet 5, Opus 4.8 and Sonnet 4.6 need 1,024 tokens. Opus 4.6 and Haiku 4.5 need 4,096 tokens. Check the prompt caching page for the model you use, because the list changes with new releases.

## 10: What happens when a prompt is shorter than the minimum cacheable length?

The API processes the prompt without caching. It does not return an error, and the usage fields show zero cache tokens. The request still works and is billed at the normal input price.

## 11: What do the cache_creation_input_tokens and cache_read_input_tokens fields mean?

`cache_creation_input_tokens` counts the tokens that were written to the cache in this request. `cache_read_input_tokens` counts the tokens that were read from an existing cache entry. Both are reported in the `usage` object of the response.

## 12: How do you check whether a request hit the cache?

Read `response.usage` after the call. If `cache_read_input_tokens` is greater than zero, the request read from the cache. If `cache_creation_input_tokens` is greater than zero, the request wrote a new entry. If both are zero, the prompt was not cached.

```js
const { usage } = response;
console.log({
  uncached: usage.input_tokens,
  written: usage.cache_creation_input_tokens,
  read: usage.cache_read_input_tokens,
});
```

## 13: What does input_tokens mean when prompt caching is on?

`input_tokens` counts only the tokens after the last cache breakpoint. These are the tokens that were not cached. The full input for the request is `input_tokens` plus `cache_read_input_tokens` plus `cache_creation_input_tokens`.

## 14: How much does writing to the cache cost?

On Sonnet 5.5, a 5-minute cache write costs 1.25 times the base input price. A 1-hour write costs 2 times the base input price. The write premium is what you pay to store the entry, and reads are where the savings come from.

## 15: How much does reading from the cache cost?

For most models, a cache read costs 0.1 times the base input price. That is a large saving when the same prefix is used many times. Some models have a different read multiplier, so check the pricing table for your model.

## 16: Do cache breakpoints cost anything themselves?

No. Adding `cache_control` to a block does not add a charge. You only pay for the tokens that are written to the cache, read from it, or processed as normal input.

## 17: How many explicit cache breakpoints can one request have?

A request can have up to 4 explicit breakpoints. Automatic caching also uses one of those 4 slots, so you have only 3 explicit breakpoints left when it is on.

## 18: What is the order of the prompt cache hierarchy?

The order is tools, then system, then messages. A cache entry covers everything in that order up to the breakpoint. A change at one level invalidates that level and every level after it, but it does not invalidate the levels before it.

## 19: What counts as an identical prefix for a cache hit?

Every part of the prefix must match, including all text and images up to the breakpoint. A change in one character, a new image, or a different tool list can cause a miss. Even a single timestamp placed early in the system prompt will prevent hits.

## 20: Can you put cache_control on a thinking block?

No. Thinking blocks cannot take `cache_control` directly. They are still cached as part of earlier assistant turns, and when they are read back they count as input tokens.

## 21: Are cache entries shared between different organizations?

No. Organizations never share cache entries. On the Claude API, Claude Platform on AWS and Microsoft Foundry, a cache is isolated to its workspace. On Google Cloud and Amazon Bedrock, it is isolated by organization.

## 22: What is the Message Batches API?

The Message Batches API lets you send a large group of Messages requests at once and get the results later, instead of waiting for each reply. It is meant for work that does not need an immediate answer, such as evaluations, bulk classification or content generation. Each batch runs asynchronously, and you collect the results when processing ends.

## 23: How much does the Message Batches API cost?

All usage in a batch is charged at 50 percent of the standard API price. For Sonnet 5.5, for example, the batch input price is $1 per million tokens and the output price is $5 per million tokens. The discount applies to batches, so you do not need to change the request body to get it.

## 24: What are the size limits for one message batch?

A batch can hold up to 100,000 Message requests or 256 MB, whichever limit is reached first. If you have more work than that, split it into several batches. The limits are separate from the rate limits that apply to the batch HTTP calls.

## 25: How long does a batch take to finish?

Most batches finish in less than an hour. Results are available when every request has finished, or after 24 hours, whichever comes first. A batch that does not finish within 24 hours expires, and the requests that did not run are marked as expired.

## 26: How do you create a batch in Node.js?

Call `client.messages.batches.create()` with a `requests` array. Each item has a `custom_id` string and a `params` object. The `params` object takes the same fields as a normal `messages.create()` call.

```js
const batch = await client.messages.batches.create({
  requests: [
    {
      custom_id: "doc-1",
      params: {
        model: "claude-sonnet-5-5",
        max_tokens: 512,
        messages: [
          { role: "user", content: "Summarize: ...first document..." },
        ],
      },
    },
    {
      custom_id: "doc-2",
      params: {
        model: "claude-sonnet-5-5",
        max_tokens: 512,
        messages: [
          { role: "user", content: "Summarize: ...second document..." },
        ],
      },
    },
  ],
});

console.log(batch.id, batch.processing_status); // msgbatch_..., in_progress
```

## 27: What are the rules for custom_id?

Each `custom_id` must be unique inside the batch. It can be 1 to 64 characters long and can contain only letters, digits, hyphens and underscores. The API returns the same `custom_id` with each result, so you can match results to your own records.

## 28: What does processing_status tell you about a batch?

The field has three values. `in_progress` means the batch is still running. `canceling` means a cancel request was accepted and the batch is stopping. `ended` means every request has finished, and results can be downloaded.

## 29: How do you check the status of a batch in Node.js?

Call `client.messages.batches.retrieve()` with the batch ID. The response includes `processing_status`, a `request_counts` object, and timestamps such as `ended_at` and `expires_at`.

```js
const status = await client.messages.batches.retrieve(batch.id);
console.log(status.processing_status, status.request_counts);
```

## 30: How do you list your batches in Node.js?

Call `client.messages.batches.list()` with an optional `limit`. The result is a paginated list, so you can loop over it with `for await` and it fetches more pages when needed.

```js
for await (const b of client.messages.batches.list({ limit: 20 })) {
  console.log(b.id, b.processing_status);
}
```

## 31: How do you cancel a batch?

Call `client.messages.batches.cancel()` with the batch ID. Right after the call, the batch's `processing_status` becomes `canceling`. Requests that were not sent to the model yet are marked as canceled and you are not billed for them.

## 32: How do you read the results of a batch?

Wait until `processing_status` is `ended`, then call `client.messages.batches.results()` with the batch ID. The results come back as JSON Lines, with one result per line. The SDK lets you loop over them with `for await`.

```js
for await (const entry of await client.messages.batches.results(batch.id)) {
  console.log(entry.custom_id, entry.result.type);
}
```

## 33: What are the four result types in a batch?

Each result has a `type` field with one of four values: `succeeded`, `errored`, `canceled` or `expired`. A succeeded result has a `message` field with the normal Messages response. An errored result has an `error` field that explains the problem.

## 34: Are you billed for errored or canceled requests in a batch?

No. Requests that end as `errored`, `canceled` or `expired` are not billed. You pay only for the requests that produced a message.

## 35: How long are batch results kept?

Results stay available for download for 29 days after the batch was created. After that you can still see the batch object, but the results are no longer available. Plan to download and store results within that window.

## 36: Can a batch request use stream: true?

No. Batch results come back as one file, not as a stream, so a batch request with `stream: true` returns a validation error. Use the normal streaming API when you need tokens as they are generated.

## 37: What is the minimum max_tokens value for a batch request?

Each batch request must set `max_tokens` to at least 1. A value of 0 is not allowed inside a batch, even though it works in a normal call for cache pre-warming.

## 38: Can you change a batch after you submit it?

No. Once a batch is submitted, its requests cannot be edited. If you need to change something, cancel the batch and submit a new one. Cancellation might not take effect right away, so check the status before you resubmit.

## 39: What is the shape of one request inside a batch?

Each item in `requests` is an object with two fields: `custom_id` and `params`. The `params` object holds the same fields as a normal Messages call, such as `model`, `max_tokens`, `system`, `tools` and `messages`.

## 40: What is request_counts on a batch?

`request_counts` tells you how many requests are in each state. It has counts for `processing`, `succeeded`, `errored`, `canceled` and `expired`. It is a quick way to see progress without downloading the results.

## 41: What is results_url on a batch?

`results_url` is a field on the batch object that gives the location of the results file. It is set after the batch has ended. Before that, the field is `null`.

## 42: Which fields are required in messages.create?

The required fields are `model`, `max_tokens` and `messages`. The `system` field is optional, and so are `tools`, `temperature` and `metadata`. Keep `max_tokens` large enough for the answer you expect, because the response stops when it reaches that limit.

## 43: How do you send a system prompt with the Messages API?

Use the top-level `system` field. It can be a plain string, or an array of text blocks. The array form is needed when you want to attach `cache_control` to part of the system prompt.

```js
const response = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 400,
  system: "You are a helpful assistant for a bookshop.",
  messages: [{ role: "user", content: "Recommend a mystery novel." }],
});
```

## 44: Which roles can a message have in the Messages API?

Each message in the `messages` array has a role of `user` or `assistant`. The system prompt is not a message role. It goes in the top-level `system` field.

## 45: What does the content of a response look like?

The response `content` field is an array of blocks. A text answer is a block with `type: "text"` and a `text` field. Tool calls and thinking appear as other block types, so code should check the type before it reads a field.

## 46: How do you get the text from a response in Node.js?

Filter the `content` array for blocks with `type` equal to `"text"`, then join their `text` values. This works even when the response also has tool use or thinking blocks.

```js
const text = response.content
  .filter((block) => block.type === "text")
  .map((block) => block.text)
  .join("");
```

## 47: Why does the first request usually write to the cache and later ones read from it?

The first request has no cache entry for its prefix, so it writes one at the breakpoint. Later requests that match the same prefix within the cache lifetime find the entry and read it. A request that arrives after the lifetime ends writes again.

## 48: What is the usage field for cache writes in the 1-hour and 5-minute tiers?

The `usage.cache_creation` object splits writes by tier. It has `ephemeral_5m_input_tokens` and `ephemeral_1h_input_tokens`. Their sum equals `cache_creation_input_tokens`.

## 49: Does prompt caching change the answer the model gives?

No. Caching changes how the prompt is stored and billed, and it can reduce latency. The model still reads the same prompt and produces its answer in the normal way.

## 50: Which environment variable does the Node.js SDK read for the API key by default?

The SDK reads `ANTHROPIC_API_KEY` when you create the client with `new Anthropic()`. You can also pass the key in the constructor with the `apiKey` option. Keep the key out of source control and load it from your secret store or environment.

# Moderate Questions (51-100)

## 51: How do you cache a system prompt in Node.js?

Pass `system` as an array of text blocks. Put `cache_control` on the last block that should be cached. Everything before that block, including the earlier blocks, becomes part of the cached prefix.

```js
const response = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 600,
  system: [
    { type: "text", text: "You are a support agent for Acme Cloud." },
    {
      type: "text",
      text: PRODUCT_MANUAL, // long static text, 20,000 tokens or so
      cache_control: { type: "ephemeral" },
    },
  ],
  messages: [{ role: "user", content: userQuestion }],
});
```

## 52: How do you cache tool definitions?

Put `cache_control` on the last tool in the `tools` array. The breakpoint caches all the tool definitions before it, so the whole tool list is one cached prefix. Keep the tool list in the same order on every request, because a reorder is a change to the prefix.

## 53: How do you cache a long multi-turn conversation?

Place a breakpoint on the last content block of the newest user message. On each new turn, move the breakpoint to the new last block. The earlier turns are then read from the cache, and only the new turn is processed as fresh input.

## 54: What is automatic caching and how do you turn it on?

Automatic caching is a top-level `cache_control` field in the request body, not a block inside the content. The breakpoint sits on the last cacheable block and moves forward as the conversation grows, so you do not need to move it yourself. It uses one of the 4 breakpoint slots.

```js
const response = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 500,
  cache_control: { type: "ephemeral" },
  system: "You are a coding assistant.",
  messages: conversation,
});
```

## 55: What happens if you use automatic caching with 4 explicit breakpoints?

The API returns a 400 error. Automatic caching needs one free slot, and 4 explicit breakpoints already use all of them. Remove one explicit breakpoint or drop the automatic field.

## 56: What happens if the automatic and explicit TTLs differ on the last block?

The API returns a 400 error when the last block has an explicit `cache_control` with a different TTL from the automatic one. If the TTLs match, the explicit setting does nothing extra. Keep both on the same TTL, or use only one of them.

## 57: What is the lookback window for a cache hit?

When a breakpoint is checked, the API looks back at up to 20 positions from the breakpoint, and the breakpoint itself counts as one of them. A cache entry that is further back than that cannot be hit by that breakpoint. A run of consecutive tool_use blocks counts as one position, and so does a run of consecutive tool_result blocks.

## 58: How do you handle a very long prompt where the earlier cache entry is outside the lookback window?

Add a second breakpoint closer to the place where the earlier entry was written. The new breakpoint writes its own entry, and the next request can hit that entry. Without it, the cache never reaches far enough back to find the old prefix.

## 59: Why does changing one tool definition invalidate the whole cache?

Tools come first in the cache hierarchy. A change to a tool definition changes the first level, so the tools, the system prompt and the messages are all invalidated. Keep tool definitions stable across requests when you want caching to work.

## 60: What is a change that invalidates the system and messages caches but not tools?

Turning web search on or off, or toggling citations, invalidates the system and messages levels but leaves the tools level cached. The tools come before the system in the hierarchy, so a change at the system level does not reach back to them.

## 61: Why might a timestamp in the system prompt stop cache hits?

The system prompt is part of the cached prefix. A timestamp that changes on every request makes the prefix different each time, so the cache never hits. Move the timestamp into the last user message, which is after the breakpoint, or leave it out of the cached part.

## 62: How do you order a prompt so that it caches well?

Put the content that rarely changes first: tool definitions, then the static system instructions, then reference documents. Put the content that changes on every request last, after the final breakpoint. This keeps the largest part of the prefix the same across calls.

## 63: What is the ordering rule when you mix 1-hour and 5-minute cache entries?

A 1-hour entry must come before any 5-minute entry in the prompt. The billing for a mixed request depends on that order, so put the longer-lived shared content first, then the shorter-lived content after it.

## 64: How do you work out the total input tokens billed for a request?

Add the three input counts: `input_tokens`, `cache_read_input_tokens` and `cache_creation_input_tokens`. Each part is billed at its own rate. The sum is the full prompt size for the request.

## 65: How do you verify caching in an automated test?

Send the same prompt twice within the cache lifetime and check the usage object. The first response should show `cache_creation_input_tokens` above zero, and the second should show `cache_read_input_tokens` above zero. Put this check in a test so a change that breaks the prefix shows up quickly.

```js
const first = await client.messages.create(params);
const second = await client.messages.create(params);

console.assert(first.usage.cache_creation_input_tokens > 0);
console.assert(second.usage.cache_read_input_tokens > 0);
```

## 66: How do you warm a cache before real traffic arrives?

Send a request with `max_tokens: 0` and the same cached prefix. This writes the cache entry without generating any output tokens. It is a normal request outside of batches, because batch requests need `max_tokens` of at least 1.

## 67: Does automatic caching work on Amazon Bedrock?

No. Automatic caching, the top-level `cache_control` field, is not supported on Amazon Bedrock and returns a 400 error there. Use explicit breakpoints on blocks when you call Claude through Bedrock.

## 68: How do you cache an image in a message?

Add `cache_control` to the image content block, the same way you would add it to a text block. The image becomes part of the cached prefix up to that point. Any change to the image bytes changes the prefix and causes a miss.

## 69: How do you cache tool results in an agent loop?

Place a breakpoint on the last `tool_result` block in the newest user message. Each step of the loop then reads the earlier steps from the cache. Remember the lookback window, because a long loop with many tool calls can push older entries out of reach.

## 70: How do you monitor cache effectiveness in production?

Log `cache_read_input_tokens`, `cache_creation_input_tokens` and `input_tokens` for each request. Compare the cache read share over time, which is the cache reads divided by the total input. A sudden drop usually means that something in the prefix changed.

## 71: When is a 1-hour cache worth its higher write cost?

It is worth it when the same prefix is used again after more than 5 minutes but within an hour. The 1-hour write costs 2 times the base input price, against 1.25 times for a 5-minute write. A shared prompt that many users hit across the day is a good example.

## 72: How do you use caching with a large document that users ask questions about?

Send the document as a content block with `cache_control` set, then put the user's question after it. Every question about the same document reads the cached document. Keep the document text identical from one question to the next.

## 73: Does caching apply to the output tokens?

No. Caching applies only to input tokens. Output tokens are billed at the output price for the model, whether or not the input was cached.

## 74: How do you make requests in one batch share a cached prefix?

Put the same `cache_control` blocks in every request's `params`, with the same system text and the same large document. The batch is processed in any order, so the cache hits are best effort. A steady stream of similar requests gives the cache a better chance to hit.

## 75: Why should you keep a steady stream of requests in a batch when you rely on caching?

The 5-minute cache entry expires after 5 minutes without a read. If the batch sends requests in bursts with long gaps, an entry can expire before the next request reads it. Spread the work out, or use the 1-hour TTL.

## 76: Is a cache hit guaranteed in a batch?

No. Batch requests are processed concurrently and in any order, so cache hits are provided on a best-effort basis. You can improve the odds with identical cache blocks and the 1-hour TTL, but you cannot count on a specific hit rate.

## 77: How do you turn a list of documents into a batch in Node.js?

Map each document to one request object with a unique `custom_id`, then pass the array to `messages.batches.create()`. Use the document ID as the `custom_id`, so the result can be matched back to the record.

```js
const docs = await loadDocs(); // [{ id, text }, ...]

const batch = await client.messages.batches.create({
  requests: docs.map((doc) => ({
    custom_id: doc.id,
    params: {
      model: "claude-sonnet-5-5",
      max_tokens: 256,
      messages: [
        { role: "user", content: `Tag this document:\n\n${doc.text}` },
      ],
    },
  })),
});
```

## 78: How do you poll a batch until it ends in Node.js?

Call `messages.batches.retrieve()` in a loop with a delay between calls. Stop when `processing_status` is `"ended"`. Poll with a delay of at least several seconds, since most batches take minutes to an hour.

```js
async function waitForBatch(id) {
  for (;;) {
    const batch = await client.messages.batches.retrieve(id);
    if (batch.processing_status === "ended") return batch;
    await new Promise((resolve) => setTimeout(resolve, 30_000));
  }
}
```

## 79: How do you handle failed requests in a batch?

Read the results and group them by `result.type`. Resubmit the `errored` requests after you fix the cause, such as a malformed param. The `expired` and `canceled` requests can also be resubmitted in a new batch, and you are not billed for them.

## 80: How do you process batch results without loading the whole file into memory?

Use `for await` over the iterator that `messages.batches.results()` returns. Each result is parsed as it arrives, so you can write it to a database one at a time. This keeps memory use flat even for large batches.

## 81: How do you match batch results to your own records?

Use the `custom_id` you set when you created the batch. Each result includes the same `custom_id`, so you can look up the matching row in your database. Store a map of `custom_id` to record before you submit, so that you can check for any missing results.

## 82: What happens to requests in a batch that expire?

If a batch does not finish within 24 hours, its requests that were not sent to the model are marked as `expired`. You are not billed for those requests. Resubmit them in a new batch.

## 83: When should you use a batch instead of normal synchronous calls?

Use a batch when no user is waiting for the answer and the work can be finished within a day. Examples include nightly enrichment, bulk labeling and evaluation runs. Use normal calls when a user is waiting or when a step depends on the answer right away.

## 84: Does the Batches API support tool use?

Yes. Tool use works in batch requests, and so do server tools such as web search and code execution. You send the `tools` array inside `params` in the same way as a normal call. Each request runs on its own, so tool calls stay within that request.

## 85: Which Messages parameters are not supported in batch requests?

Three parameters are not supported: `stream: true`, `speed` for Fast mode, and `fallbacks` for server-side fallback. Sending one of them returns a validation error. Also, `max_tokens: 0` is not allowed in a batch.

## 86: Do batch rate limits apply separately from normal rate limits?

Batch limits are separate. Rate limits apply both to the batch HTTP requests and to the number of requests in a batch that are waiting to be processed. Large batches might also run more slowly depending on demand, so do not expect a fixed time.

## 87: What does an errored result contain?

An errored result has `type: "errored"` and an `error` object that describes the problem. Typical causes are invalid requests and internal server errors. A request that errored was not billed.

## 88: How do you delete a batch?

Call `client.messages.batches.delete()` with the batch ID, which sends a DELETE request to the batches endpoint. Batch data, including requests and results, is stored for up to 29 days after creation, so you can use delete to remove it sooner. Delete is available after processing ends.

## 89: Can a batch go over your workspace spend limit?

It can, slightly. Because of high throughput and concurrent processing, a batch might go a little over the spend limit set for the workspace in the Claude Console. Set a limit with headroom, and watch your usage.

## 90: How do you configure retries for SDK calls?

Pass `maxRetries` to the client constructor, for example `new Anthropic({ maxRetries: 3 })`. The SDK then retries requests that fail with transient errors. A retried create call can submit the same work twice, so store the batch ID as soon as you get it and check your own record before you create another batch.

## 91: How do you count tokens before you send a request?

Use `client.messages.countTokens()` with the same `model`, `system`, `tools` and `messages` fields you plan to send. It returns the input token count, which helps you check the size against the minimum cacheable length and your budget. It does not generate any output.

## 92: How do you cache a document that you send as a PDF or text block?

Add `cache_control` to the document content block, the same way as for text. The document and everything before it become the cached prefix. Keep the document bytes identical between calls, because any change means a miss.

## 93: Do the batch discount and the cache discount stack?

Yes. The Batches API says that the discounts from prompt caching and batching can stack. A cached read inside a batch request gets both reductions, although cache hits inside batches are still best effort.

## 94: How do you handle more than 100,000 requests in one job?

Split the job into chunks of at most 100,000 requests, or less if the total size is near 256 MB. Create one batch per chunk, track each batch ID in your own store, and then collect the results for each chunk when it ends.

## 95: Why should you store batch IDs in your own database?

The batch ID is the only handle you have to check status, list results, cancel or delete the batch. If your worker restarts before the batch finishes, the stored ID lets it resume polling instead of resubmitting and paying again.

## 96: How do you make a batch job safe to rerun?

Give each request a stable `custom_id` based on the record, such as the database row ID. Before you submit, skip the records that already have a result stored. A rerun then sends only the missing records.

## 97: What is the best way to handle a result with a refusal or a stop reason that is not end_turn?

Check `result.message.stop_reason` on succeeded results. A value such as `max_tokens` means the answer was cut short, so raise `max_tokens` and resubmit that request. Do not assume that a succeeded result is a complete answer without checking.

## 98: How do you cache thinking-enabled conversations?

Thinking blocks cannot take `cache_control`, but they are cached as part of earlier assistant turns. Put the breakpoint on the last block of the latest user turn, and keep the earlier turns unchanged. Changes to thinking parameters can invalidate the cache, so keep those settings stable.

## 99: How should you set up caching for a chat app with many separate sessions?

Put the static system prompt and tool list first, with a breakpoint after them, so every session shares that prefix. Each session then adds its own history after the shared part. Users in the same workspace share the shared prefix, but no cache is shared with another organization.

## 100: When is prompt caching not worth the extra setup?

Caching does not help when the prefix is short, below the minimum length for the model, or when each request has a different prefix. It also adds little when requests arrive hours apart, because the cache expires. Measure the cache read share first, and turn caching on only for prefixes that are reused often.

# Advanced Questions (101-150)

## 101: How does the API decide whether a cache entry exists for a prefix?

At each breakpoint, the API computes a hash of the whole prefix up to that breakpoint and stores one entry per breakpoint. On a later request, it checks the hash for each breakpoint and then walks backward through up to 20 positions. A match means the prefix is the same, so the stored work can be reused.

## 102: Why is the cache keyed on the whole prefix and not on individual blocks?

The model attends to all earlier tokens when it processes a later token, so the stored state is only valid for the exact sequence that produced it. A change in any earlier block changes the state of everything after it. This is why a change at the tools level invalidates everything below it.

## 103: What are the cache write and read multipliers for Sonnet 5.5?

A 5-minute write costs 1.25 times the base input price, which is $2.50 per million tokens. A 1-hour write costs 2 times the base, which is $4 per million tokens. A read costs 0.1 times the base, which is $0.10 per million tokens.

## 104: Why is Haiku 5.5 priced differently for long prompts?

Haiku 5.5 has two price tiers. Prompts up to 100,000 tokens use one rate, and prompts over 100,000 tokens use a higher rate. Cache write and read prices scale with the same tiers, so a long cached prompt costs more per token than a short one.

## 105: How do you compute the cost of a request that mixes a 1-hour write, a 5-minute write and a read?

Use the position of each breakpoint. Reads cover the prefix up to the earliest breakpoint, 1-hour writes cover the gap between the first and second breakpoints, and 5-minute writes cover what comes after. Each segment is billed at its own multiplier, so the final cost is the sum of the three parts.

## 106: Why must a 1-hour entry come before a 5-minute entry?

The cache is read from the start of the prompt, and the 1-hour entry is meant to outlive the 5-minute one. The docs state that the 1-hour entry must come first, so place the longer-lived shared content at the front and the shorter-lived content after it.

## 107: How does the 20-position lookback interact with long agent loops?

A breakpoint only looks back 20 positions, and a run of consecutive tool calls or tool results counts as one position each. In a long loop, the newest breakpoint can be far from older entries. When the gap grows past 20 positions, add a breakpoint closer to the newest entries so that the next request can find an entry it can reach.

## 108: What is cache thrashing and how do you prevent it?

Thrashing happens when many requests write new entries for prefixes that are almost the same but never repeat exactly. Each write costs more than a normal input, so the cost goes up without any read savings. Keep the prefix stable, put variable data after the last breakpoint, and check the cache read share for signs of it.

## 109: How do the tools, system and messages levels handle a change to tool_choice?

A change to `tool_choice` leaves the tools level cached but invalidates the messages level. This means a request that differs only in tool choice still reuses the shared tool definitions. Your design can use this when you switch between forced and automatic tool use.

## 110: Why do thinking settings sometimes invalidate the cache?

Thinking settings change how the model processes the prefix, so they are part of the cache key. The effect depends on the model. On newer models, thinking blocks are kept by default, which reduces how often a new user turn invalidates the cache. Keep thinking settings constant across a conversation.

## 111: How do you design a multi-tenant app so that one tenant's cache does not affect another?

Cache entries are isolated per workspace on the Claude API, and per organization on Bedrock and Google Cloud. Within one workspace, a shared prefix can be read by any request that matches it. Put tenant-specific data after the shared breakpoint, and do not put secrets or private data in a prefix that other tenants could match.

## 112: Is there a security risk in caching a prefix that contains private user data?

A cache hit only happens for an exact match, and caches are never shared across organizations, so a request from another organization cannot read your data. The risk comes from the design: if one prefix mixes many users' data, a bug in your prompt assembly can send one user's content into another user's request. Keep the per-user parts outside the shared prefix, and test the assembly logic.

## 113: How do you handle concurrency when many requests arrive for the same new prefix at once?

Several requests can write the same prefix before any one of them finishes, so you may pay for more writes than you expected. A common fix is to send one warm-up request first, wait for its response, and then fan out the rest. This way the later requests read the entry instead of writing their own.

## 114: What is the trade-off in using max_tokens: 0 to warm a cache?

The warm-up request writes the cache but produces no output tokens, so you pay the write price without getting an answer. It pays off only when the warm-up is followed by reads before the entry expires. Use it at the start of a predictable burst, not for every request.

## 115: How do you keep a 5-minute cache alive during a slow workflow?

Each read resets the 5-minute timer, so a steady stream of reads keeps the entry alive. For a workflow with long pauses, a 1-hour TTL is a better fit. A keep-alive request with `max_tokens: 0` can also refresh the entry, but it costs a write or read each time.

## 116: What does the usage object look like for a request with mixed TTLs?

The usage object includes `input_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens` and `output_tokens`. It also has a `cache_creation` object with `ephemeral_5m_input_tokens` and `ephemeral_1h_input_tokens`. The sum of the two cache creation fields equals `cache_creation_input_tokens`.

## 117: How do you build a cost dashboard for caching in Node.js?

Record the four usage counts for every request, along with the model name. Multiply each count by the price for its model and tier, using the 5-minute and 1-hour write fields from `cache_creation`. Store the totals per feature or per tenant, so you can see which prefix is the expensive one.

## 118: What do the batch results tell you about cache hits?

Each succeeded result contains a `message` with the usage object, the same as a synchronous response. You can read `cache_read_input_tokens` from each result to measure the hit rate across the batch. Since hits are best effort, this is the only reliable way to see how many hit.

## 119: How does the batch processing order affect cache hits?

Batch requests are processed concurrently and in any order, so a request might run before its siblings have written the entry. The first few requests can all write, and later ones read. Sorting the batch by shared prefix does not guarantee hits, but it can make reuse more likely.

## 120: How do you recover from a batch that ends with many expired requests?

Expired requests were never sent to the model, so they cost nothing. A batch that ran past the 24-hour window is the usual cause, so check how large the batch was and how long it was in progress. Split the remaining work into smaller batches and submit them, optionally at a more predictable time.

## 121: How do you design a batch pipeline that survives process restarts?

Store each batch ID with its record IDs and status in a durable store. A worker resumes by listing unfinished batches and polling their status, instead of creating new ones. Download results once the status is `ended`, and mark records done only after your writes succeed.

## 122: How should you handle a batch that is canceled by mistake?

Check the `processing_status`. A batch in `canceling` may still finish some requests, and those results come back with a `canceled` type for the rest. Requests with a `succeeded` type are billed and usable, so keep them and resubmit only the others.

## 123: What is the cost of storing batch results for the full 29 days?

The results are stored for 29 days after creation, and this is a retention period, not a fee. If your compliance rules require shorter storage, download the results and then delete the batch. Note that batch processing is not eligible for zero data retention.

## 124: Why might a team choose batches over parallel synchronous calls even when latency is fine?

Batches have a 50 percent discount on all usage, which can make a large job much cheaper. They also keep the work off your synchronous rate limits. The trade-off is a longer wait, so use them for work that can wait up to a day.

## 125: How do you test a batch job without spending the full budget?

Create a small batch with a handful of requests from a representative set, and check the results and the `request_counts`. Verify that each `custom_id` matches a record and that the parsing code handles errored and expired results. Then run the full job in chunks.

## 126: How do you handle the validation errors that appear only after a batch has ended?

The API validates the `params` of each request asynchronously, so some mistakes show up only as errored results. Check a small sample with the normal Messages API first, using the same `params`. Treat errored results as a signal to fix the request builder, not as random failures to retry.

## 127: How do you avoid duplicate work when the same record is queued twice?

Use a deterministic `custom_id` for each record, such as a hash of the record ID and the prompt version. Before creating a batch, check the set of IDs that are already pending or done. Skip the duplicates so you do not pay twice for the same request.

## 128: How do you version prompts when you cache them?

Put the prompt version in the static part of the prompt, such as a comment line at the top of the system text. A new version changes the prefix, so it starts a fresh cache entry on its own. Old entries expire without any cleanup.

## 129: What is the risk of putting a per-request ID in the system prompt?

Every request gets a different prefix, so the cache never hits and each request pays for a write. The fix is to move the ID into the messages or into the tool results, after the breakpoint. Check the usage object after a change to confirm that reads are happening.

## 130: How do you structure caching for an agent that uses many tools?

Keep the tool list stable and put the breakpoint after it, so the tool definitions are always cached. If tools are selected per request, the tool list changes and invalidates the cache. In that case, group tools into stable sets, and use one breakpoint per set where it fits within the 4-breakpoint limit.

## 131: What is the cost of a cache miss compared to a cache read?

A miss pays the write price, which is 1.25 times base for a 5-minute write or 2 times for a 1-hour write. A hit pays 0.1 times base for the same tokens. So a 5-minute miss costs 0.25 times base more than an uncached call, and each later hit saves about 0.9 times base.

## 132: How do you plan the break-even point for a cached prefix?

Let the prefix be of size P and the base price be b. A 5-minute write costs 1.25 P b, and each read costs 0.1 P b. For n calls inside the TTL, the cached cost is about 1.25 P b + (n - 1) 0.1 P b, and the uncached cost is n P b. Solving for n gives a break-even of about 1.3 calls, so a prefix that is used a second time inside a 5-minute window already saves money.

## 133: How do you think about caching in an evaluation harness that runs the same prompt many times?

An evaluation with a fixed system prompt and fixed tools is a good fit, because each run reads the same prefix. Put the varying test case after the last breakpoint, and run cases close together in time so the cache stays warm. Batches work too, and the discounts stack.

## 134: What is the risk of a cache hit that returns stale content?

A cache entry holds the processed prefix, not the answer. The model still generates a new response for each request, so a hit never returns a stale answer. The stale risk lies in your own copy of the prompt, so update the prefix when your source documents change.

## 135: How do you handle a 400 error caused by cache_control?

Read the error message first, because it usually says whether there are too many breakpoints, a TTL conflict, or a block type that cannot take `cache_control`. Check the request against the list of rules: 4 breakpoints at most, no `cache_control` on thinking blocks, and no automatic caching on Bedrock. Fix the request and retry.

## 136: How does caching interact with the context window?

Cached tokens still count toward the model's context window, because the model reads them every time. Caching lowers cost and latency but does not allow a longer prompt. Plan the window with the full prompt size in mind.

## 137: How do you decide between a long cached prompt and retrieval for large corpora?

A cached prompt makes sense when the same material is needed for most requests and it fits in the window. Retrieval makes sense when each request needs a different small part of a large corpus. Many systems combine both: a cached set of instructions, plus retrieved passages after the breakpoint.

## 138: What is the effect of prompt caching on time to first token?

A cache read skips the processing of the cached prefix, so the first token can arrive sooner for long prompts. The gain depends on prompt length and load. Measure it with real requests rather than assuming a fixed speed-up.

## 139: How would you migrate an app from synchronous calls to batches?

Find the jobs that have no user waiting and that run on a schedule. Build a request builder that produces the same `params` as the synchronous call, then add a worker that creates batches, polls them and stores results. Keep the synchronous path for user-facing work, and test both paths with the same inputs.

## 140: How do you handle batch results that arrive in a different order than the requests?

The results are not guaranteed to follow the order of the requests. Always match them by `custom_id`, never by position in the file. This is the most common bug in batch consumers that assume the order is preserved.

## 141: What is the expected behavior when a request in a batch fails validation after the batch is created?

The batch is still created, and the failed request appears as an errored result when processing ends. Other requests keep running. This is why you should validate `params` against the normal API before you submit a large batch.

## 142: How do you protect a batch pipeline against bad data that inflates cost?

Set a cap on `max_tokens` for each request, and reject records whose text is longer than the expected size before they reach the batch. Check the total size of the requests against the 256 MB limit, and split the batch when needed. Watch the spend limit on the workspace, since batches can go slightly over it.

## 143: How do you use prompt caching and batches together for a large classification job?

Put the label definitions and the few-shot examples in a cached system block, with the breakpoint after them. Give each batch request the same block, so the shared prefix is written once and read many times. Use the 1-hour TTL, keep requests flowing steadily, and read the cache hit counts from the results.

## 144: What is a good way to size a batch for speed and retries?

Smaller batches finish sooner and make a failure cheaper to redo, but they add overhead for polling and bookkeeping. Large batches get the most throughput from one submission, but a single failure at the end costs more to diagnose. Choose a size that gives you a few batches per day and a clear way to resume.

## 145: How do you explain caching to a product manager who asks why the cost changed?

Compare the cache read share, the write count and the uncached input over time. A rising write count with flat reads usually means the prefix changed, and a falling read share with flat traffic points to a new prompt version or a new tool list. Show the cause in those terms rather than by model names.

## 146: What is the relationship between batch status and billing?

Requests are billed when they produce a message, so `succeeded` results are billed at the batch rate. `errored`, `canceled` and `expired` requests are not billed. A batch that is canceling may still bill the requests that were already sent to the model.

## 147: How do you handle a long-running batch that must finish before a deadline?

Set a deadline earlier than the 24-hour expiry, because batches usually finish within an hour but can run longer under load. Poll on a schedule, and if the batch is still running near the deadline, cancel it and submit the unfinished records in a smaller batch. Keep the full result of each record in the store, so no finished work is lost.

## 148: What should a code reviewer check in a PR that changes caching?

Check that the static parts of the prompt come before the breakpoint and the variable parts come after. Confirm there is no timestamp, request ID or per-user value in the cached prefix. Check that the number of breakpoints stays within 4, that automatic and explicit TTLs do not conflict, and that a test asserts on `cache_read_input_tokens`.

## 149: How do you pick between automatic caching and explicit breakpoints?

Automatic caching is simpler for long conversations where the breakpoint should always sit on the last block, and it works without your code moving the marker. Explicit breakpoints give you control over where each cache entry sits, which matters for tools, system blocks and documents that change at different rates. Use explicit breakpoints when you have more than one stable prefix, and check that automatic caching is supported on your platform.

## 150: What is a sound plan for rolling out a caching change to production?

Start with a test that asserts the usage counts for a known prompt. Roll the change out to a small share of traffic and watch the cache read share, the write count and the error rate. If the reads do not rise, roll back the prompt change, since the prefix is probably still changing. Keep the old and new prefixes separate while you compare costs.
