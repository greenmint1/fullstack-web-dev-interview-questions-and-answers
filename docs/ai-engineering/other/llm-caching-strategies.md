# LLM Caching Strategies (Semantic Cache, Prompt Cache) Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about caching in LLM apps, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers cover three layers: an exact response cache you run yourself (Redis in the examples), a semantic cache that matches similar questions with embeddings, and provider prompt caching (Anthropic `cache_control` and OpenAI automatic caching). Prices, minimum lengths and TTLs change over time, so check the provider docs before you rely on a number. The examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is caching in an LLM application?](#1-what-is-caching-in-an-llm-application)
- [2: Why do LLM apps need caching?](#2-why-do-llm-apps-need-caching)
- [3: What is an exact match cache?](#3-what-is-an-exact-match-cache)
- [4: What is a semantic cache?](#4-what-is-a-semantic-cache)
- [5: What is a prompt cache?](#5-what-is-a-prompt-cache)
- [6: How is prompt caching different from response caching?](#6-how-is-prompt-caching-different-from-response-caching)
- [7: What is a cache hit and what is a cache miss?](#7-what-is-a-cache-hit-and-what-is-a-cache-miss)
- [8: What is a cache key?](#8-what-is-a-cache-key)
- [9: How do you build a cache key from a prompt in Node.js?](#9-how-do-you-build-a-cache-key-from-a-prompt-in-nodejs)
- [10: Why should a cache key include the model name?](#10-why-should-a-cache-key-include-the-model-name)
- [11: What is a TTL in caching?](#11-what-is-a-ttl-in-caching)
- [12: What is an embedding?](#12-what-is-an-embedding)
- [13: What is cosine similarity?](#13-what-is-cosine-similarity)
- [14: What is a similarity threshold?](#14-what-is-a-similarity-threshold)
- [15: What is Redis and why is it used for LLM caching?](#15-what-is-redis-and-why-is-it-used-for-llm-caching)
- [16: How do you store a response with a TTL in Redis from Node.js?](#16-how-do-you-store-a-response-with-a-ttl-in-redis-from-nodejs)
- [17: What is an eviction policy?](#17-what-is-an-eviction-policy)
- [18: What is an in-process cache and when is it a good choice?](#18-what-is-an-in-process-cache-and-when-is-it-a-good-choice)
- [19: What is the Anthropic cache_control field?](#19-what-is-the-anthropic-cache_control-field)
- [20: What is the default lifetime of an Anthropic prompt cache entry?](#20-what-is-the-default-lifetime-of-an-anthropic-prompt-cache-entry)
- [21: How do you add a cache breakpoint to a system prompt with the Anthropic SDK?](#21-how-do-you-add-a-cache-breakpoint-to-a-system-prompt-with-the-anthropic-sdk)
- [22: How can you tell that an Anthropic request used the cache?](#22-how-can-you-tell-that-an-anthropic-request-used-the-cache)
- [23: What is cache_read_input_tokens?](#23-what-is-cache_read_input_tokens)
- [24: What is cache_creation_input_tokens?](#24-what-is-cache_creation_input_tokens)
- [25: Does Anthropic prompt caching change the model's answer?](#25-does-anthropic-prompt-caching-change-the-models-answer)
- [26: What is OpenAI automatic prompt caching?](#26-what-is-openai-automatic-prompt-caching)
- [27: What is the minimum prompt length for OpenAI prompt caching?](#27-what-is-the-minimum-prompt-length-for-openai-prompt-caching)
- [28: Where do you find cached token counts in an OpenAI response?](#28-where-do-you-find-cached-token-counts-in-an-openai-response)
- [29: Do you need code changes to use OpenAI prompt caching?](#29-do-you-need-code-changes-to-use-openai-prompt-caching)
- [30: Why does the order of content in a prompt matter for caching?](#30-why-does-the-order-of-content-in-a-prompt-matter-for-caching)
- [31: What are tools, system and messages in the Anthropic cache order?](#31-what-are-tools-system-and-messages-in-the-anthropic-cache-order)
- [32: What can break a prompt cache?](#32-what-can-break-a-prompt-cache)
- [33: Why should you not put a timestamp in the system prompt?](#33-why-should-you-not-put-a-timestamp-in-the-system-prompt)
- [34: What is the difference between a cache write and a cache read?](#34-what-is-the-difference-between-a-cache-write-and-a-cache-read)
- [35: How much does a cache read cost compared with normal input?](#35-how-much-does-a-cache-read-cost-compared-with-normal-input)
- [36: What is a KV cache?](#36-what-is-a-kv-cache)
- [37: Why does prompt caching lower latency?](#37-why-does-prompt-caching-lower-latency)
- [38: Is it safe to share a cache across all users of an app?](#38-is-it-safe-to-share-a-cache-across-all-users-of-an-app)
- [39: What is a cache-aside pattern?](#39-what-is-a-cache-aside-pattern)
- [40: How do you measure a cache hit rate?](#40-how-do-you-measure-a-cache-hit-rate)
- [41: What is the difference between caching and memoization?](#41-what-is-the-difference-between-caching-and-memoization)
- [42: Why is a semantic cache usually placed in front of an exact cache?](#42-why-is-a-semantic-cache-usually-placed-in-front-of-an-exact-cache)
- [43: What does a semantic cache lookup cost?](#43-what-does-a-semantic-cache-lookup-cost)
- [44: What is a vector store in a semantic cache?](#44-what-is-a-vector-store-in-a-semantic-cache)
- [45: What is a stale cache entry?](#45-what-is-a-stale-cache-entry)
- [46: What is cache invalidation?](#46-what-is-cache-invalidation)
- [47: Why should tool definitions be sorted before sending them?](#47-why-should-tool-definitions-be-sorted-before-sending-them)
- [48: What is cache warm-up?](#48-what-is-cache-warm-up)
- [49: Why do Anthropic cache entries sometimes expire between requests?](#49-why-do-anthropic-cache-entries-sometimes-expire-between-requests)
- [50: What is the cost trade-off of a semantic cache?](#50-what-is-the-cost-trade-off-of-a-semantic-cache)

### Moderate Questions (51-100)

- [51: How do you build an exact response cache with Redis in Node.js?](#51-how-do-you-build-an-exact-response-cache-with-redis-in-nodejs)
- [52: How do you build a semantic cache with embeddings in Node.js?](#52-how-do-you-build-a-semantic-cache-with-embeddings-in-nodejs)
- [53: How do you store vectors for a semantic cache in Redis?](#53-how-do-you-store-vectors-for-a-semantic-cache-in-redis)
- [54: How do you choose a similarity threshold?](#54-how-do-you-choose-a-similarity-threshold)
- [55: What are false positive hits in a semantic cache and how do you reduce them?](#55-what-are-false-positive-hits-in-a-semantic-cache-and-how-do-you-reduce-them)
- [56: Why should a semantic cache check the model and settings before matching?](#56-why-should-a-semantic-cache-check-the-model-and-settings-before-matching)
- [57: How do you use the Anthropic cache_control field with the SDK for a long document?](#57-how-do-you-use-the-anthropic-cache_control-field-with-the-sdk-for-a-long-document)
- [58: How do you request the 1 hour cache TTL in Anthropic?](#58-how-do-you-request-the-1-hour-cache-ttl-in-anthropic)
- [59: How many cache breakpoints can you set in an Anthropic request?](#59-how-many-cache-breakpoints-can-you-set-in-an-anthropic-request)
- [60: What is the 20 block lookback window in Anthropic prompt caching?](#60-what-is-the-20-block-lookback-window-in-anthropic-prompt-caching)
- [61: Why does a short prompt not get cached on Anthropic?](#61-why-does-a-short-prompt-not-get-cached-on-anthropic)
- [62: How does automatic caching in Anthropic differ from explicit breakpoints?](#62-how-does-automatic-caching-in-anthropic-differ-from-explicit-breakpoints)
- [63: How do you structure a RAG prompt for prompt caching?](#63-how-do-you-structure-a-rag-prompt-for-prompt-caching)
- [64: How do you handle a changing value that must go into the system prompt?](#64-how-do-you-handle-a-changing-value-that-must-go-into-the-system-prompt)
- [65: How do you track cache hit rate for an LLM service in Node.js?](#65-how-do-you-track-cache-hit-rate-for-an-llm-service-in-nodejs)
- [66: How many reads does a 5 minute cache write need to pay off?](#66-how-many-reads-does-a-5-minute-cache-write-need-to-pay-off)
- [67: How many reads does a 1 hour cache write need to pay off?](#67-how-many-reads-does-a-1-hour-cache-write-need-to-pay-off)
- [68: How do you prevent a cache stampede on a cache miss?](#68-how-do-you-prevent-a-cache-stampede-on-a-cache-miss)
- [69: How do you coalesce identical in-flight requests in Node.js?](#69-how-do-you-coalesce-identical-in-flight-requests-in-nodejs)
- [70: How do you cache a streamed response?](#70-how-do-you-cache-a-streamed-response)
- [71: Should function calling results be cached the same way as text answers?](#71-should-function-calling-results-be-cached-the-same-way-as-text-answers)
- [72: How do you invalidate a semantic cache when the source documents change?](#72-how-do-you-invalidate-a-semantic-cache-when-the-source-documents-change)
- [73: Why use a versioned cache key?](#73-why-use-a-versioned-cache-key)
- [74: How do you set the memory limit and eviction policy in Redis for a cache?](#74-how-do-you-set-the-memory-limit-and-eviction-policy-in-redis-for-a-cache)
- [75: Why should personal data be scoped in a cache key?](#75-why-should-personal-data-be-scoped-in-a-cache-key)
- [76: How does temperature affect an exact cache?](#76-how-does-temperature-affect-an-exact-cache)
- [77: How do you cache embeddings to save cost?](#77-how-do-you-cache-embeddings-to-save-cost)
- [78: What does prompt_cache_key do in OpenAI requests?](#78-what-does-prompt_cache_key-do-in-openai-requests)
- [79: How do you test cache logic in Node.js?](#79-how-do-you-test-cache-logic-in-nodejs)
- [80: Should you cache error responses or refusals?](#80-should-you-cache-error-responses-or-refusals)
- [81: How do caches interact with rate limits?](#81-how-do-caches-interact-with-rate-limits)
- [82: How do you choose a TTL for LLM responses?](#82-how-do-you-choose-a-ttl-for-llm-responses)
- [83: What is a negative cache?](#83-what-is-a-negative-cache)
- [84: How does Google Gemini handle context caching?](#84-how-does-google-gemini-handle-context-caching)
- [85: How do you handle partial cache hits in a RAG pipeline?](#85-how-do-you-handle-partial-cache-hits-in-a-rag-pipeline)
- [86: How does caching affect prompt evaluation?](#86-how-does-caching-affect-prompt-evaluation)
- [87: How do you write a cache-aside wrapper that also records a metric?](#87-how-do-you-write-a-cache-aside-wrapper-that-also-records-a-metric)
- [88: How does a one character change in a prompt affect a cache?](#88-how-does-a-one-character-change-in-a-prompt-affect-a-cache)
- [89: Should you normalize prompts before hashing them?](#89-should-you-normalize-prompts-before-hashing-them)
- [90: How do you store metadata with a cached response in Redis?](#90-how-do-you-store-metadata-with-a-cached-response-in-redis)
- [91: What is stale-while-revalidate for LLM answers?](#91-what-is-stale-while-revalidate-for-llm-answers)
- [92: How do you use a bounded in-process LRU cache in Node.js?](#92-how-do-you-use-a-bounded-in-process-lru-cache-in-nodejs)
- [93: How do you choose between an exact cache and a semantic cache?](#93-how-do-you-choose-between-an-exact-cache-and-a-semantic-cache)
- [94: How do you keep a semantic cache from growing without limit?](#94-how-do-you-keep-a-semantic-cache-from-growing-without-limit)
- [95: How would you cache answers for a support bot when policies change often?](#95-how-would-you-cache-answers-for-a-support-bot-when-policies-change-often)
- [96: How do you reduce the latency of a semantic cache lookup?](#96-how-do-you-reduce-the-latency-of-a-semantic-cache-lookup)
- [97: Why keep the system prompt stable across deploys?](#97-why-keep-the-system-prompt-stable-across-deploys)
- [98: How do you run a cache warm-up job safely?](#98-how-do-you-run-a-cache-warm-up-job-safely)
- [99: How do you log cache decisions for debugging?](#99-how-do-you-log-cache-decisions-for-debugging)
- [100: How do you cache structured output from a model?](#100-how-do-you-cache-structured-output-from-a-model)

### Advanced Questions (101-150)

- [101: How does prefix caching work inside a transformer?](#101-how-does-prefix-caching-work-inside-a-transformer)
- [102: Why is prompt caching a prefix match and not a substring match?](#102-why-is-prompt-caching-a-prefix-match-and-not-a-substring-match)
- [103: How does an invalidation at one level affect later levels in Anthropic caching?](#103-how-does-an-invalidation-at-one-level-affect-later-levels-in-anthropic-caching)
- [104: Why do providers charge a premium to write to a cache?](#104-why-do-providers-charge-a-premium-to-write-to-a-cache)
- [105: How do you calculate the break even point for a prompt cache?](#105-how-do-you-calculate-the-break-even-point-for-a-prompt-cache)
- [106: How do you design a semantic cache for high request volume?](#106-how-do-you-design-a-semantic-cache-for-high-request-volume)
- [107: Why is vector search approximate, and what does that cost?](#107-why-is-vector-search-approximate-and-what-does-that-cost)
- [108: How do you handle an embedding model upgrade in a semantic cache?](#108-how-do-you-handle-an-embedding-model-upgrade-in-a-semantic-cache)
- [109: How can an attacker poison a semantic cache?](#109-how-can-an-attacker-poison-a-semantic-cache)
- [110: How do you isolate tenants in a shared semantic cache?](#110-how-do-you-isolate-tenants-in-a-shared-semantic-cache)
- [111: How do you keep cached answers consistent after a document update?](#111-how-do-you-keep-cached-answers-consistent-after-a-document-update)
- [112: How do you run a cache across multiple regions?](#112-how-do-you-run-a-cache-across-multiple-regions)
- [113: What privacy controls apply to cached prompts?](#113-what-privacy-controls-apply-to-cached-prompts)
- [114: How do you handle a data deletion request for cached content?](#114-how-do-you-handle-a-data-deletion-request-for-cached-content)
- [115: How do you build a canonical cache key for tool calls?](#115-how-do-you-build-a-canonical-cache-key-for-tool-calls)
- [116: Is temperature 0 enough to make cached answers deterministic?](#116-is-temperature-0-enough-to-make-cached-answers-deterministic)
- [117: How do you evaluate the quality of a semantic cache?](#117-how-do-you-evaluate-the-quality-of-a-semantic-cache)
- [118: What causes cache write amplification in provider prompt caching?](#118-what-causes-cache-write-amplification-in-provider-prompt-caching)
- [119: What happens to the cache in a multi-agent system with many sub-agents?](#119-what-happens-to-the-cache-in-a-multi-agent-system-with-many-sub-agents)
- [120: How do you design an agent loop to keep the cache warm?](#120-how-do-you-design-an-agent-loop-to-keep-the-cache-warm)
- [121: Why do tool lists need a fixed order?](#121-why-do-tool-lists-need-a-fixed-order)
- [122: How do context editing and compaction affect caching?](#122-how-do-context-editing-and-compaction-affect-caching)
- [123: How do you route requests to keep provider caches warm across replicas?](#123-how-do-you-route-requests-to-keep-provider-caches-warm-across-replicas)
- [124: How do you fill a cache from a queue without overloading the model API?](#124-how-do-you-fill-a-cache-from-a-queue-without-overloading-the-model-api)
- [125: What should the app do when Redis is down?](#125-what-should-the-app-do-when-redis-is-down)
- [126: How do you report the dollar savings from caching?](#126-how-do-you-report-the-dollar-savings-from-caching)
- [127: How does a semantic cache lookup affect p99 latency?](#127-how-does-a-semantic-cache-lookup-affect-p99-latency)
- [128: How do you handle an aborted stream in a cached flow?](#128-how-do-you-handle-an-aborted-stream-in-a-cached-flow)
- [129: How do you build a cache key when the tool schema changes?](#129-how-do-you-build-a-cache-key-when-the-tool-schema-changes)
- [130: A support bot's hit rate dropped after a deploy. How do you diagnose it?](#130-a-support-bots-hit-rate-dropped-after-a-deploy-how-do-you-diagnose-it)
- [131: Your cost went up after you turned on prompt caching. What could explain it?](#131-your-cost-went-up-after-you-turned-on-prompt-caching-what-could-explain-it)
- [132: A cached answer was wrong. How do you investigate and fix it?](#132-a-cached-answer-was-wrong-how-do-you-investigate-and-fix-it)
- [133: How do you cache answers in a RAG app where documents have per-user access rules?](#133-how-do-you-cache-answers-in-a-rag-app-where-documents-have-per-user-access-rules)
- [134: How do you set TTLs per content type?](#134-how-do-you-set-ttls-per-content-type)
- [135: What are the trade-offs of compressing cached values?](#135-what-are-the-trade-offs-of-compressing-cached-values)
- [136: How do you choose between Redis and PostgreSQL with pgvector for a semantic cache?](#136-how-do-you-choose-between-redis-and-postgresql-with-pgvector-for-a-semantic-cache)
- [137: How do you calibrate the similarity threshold with a labeled set?](#137-how-do-you-calibrate-the-similarity-threshold-with-a-labeled-set)
- [138: How do embedding dimension and model choice affect storage and cost?](#138-how-do-embedding-dimension-and-model-choice-affect-storage-and-cost)
- [139: How do you handle a cold start after a deploy that clears the in-process cache?](#139-how-do-you-handle-a-cold-start-after-a-deploy-that-clears-the-in-process-cache)
- [140: How do you avoid a race condition when two workers write the same key?](#140-how-do-you-avoid-a-race-condition-when-two-workers-write-the-same-key)
- [141: How would you design a two-tier cache for an LLM gateway?](#141-how-would-you-design-a-two-tier-cache-for-an-llm-gateway)
- [142: How does a per-tenant system prompt affect provider caching?](#142-how-does-a-per-tenant-system-prompt-affect-provider-caching)
- [143: How do you verify that a cache hit returns the same answer as a fresh call?](#143-how-do-you-verify-that-a-cache-hit-returns-the-same-answer-as-a-fresh-call)
- [144: How do retries interact with caching?](#144-how-do-retries-interact-with-caching)
- [145: How should A/B tests of prompts use the cache?](#145-how-should-ab-tests-of-prompts-use-the-cache)
- [146: What should you check before caching outputs from a third-party model API?](#146-what-should-you-check-before-caching-outputs-from-a-third-party-model-api)
- [147: What changes when you cache inside a serverless function?](#147-what-changes-when-you-cache-inside-a-serverless-function)
- [148: How can prompt injection affect a cache?](#148-how-can-prompt-injection-affect-a-cache)
- [149: How do OpenAI automatic caching and Anthropic explicit caching differ in design?](#149-how-do-openai-automatic-caching-and-anthropic-explicit-caching-differ-in-design)
- [150: Design a caching layer for an LLM gateway that serves about 10,000 requests per second.](#150-design-a-caching-layer-for-an-llm-gateway-that-serves-about-10000-requests-per-second)

---

# Easy Questions (1-50)

## 1: What is caching in an LLM application?

Caching means saving the result of an expensive step so you can reuse it later instead of paying for it again. In an LLM app the expensive step is a model call, which costs money and takes seconds. A cache can store full responses, embeddings, retrieved documents or the internal state the provider builds for a prompt.

## 2: Why do LLM apps need caching?

Model calls are slow and billed per token, so repeated questions cost the same every time without a cache. Caching lowers the cost per request, cuts latency and reduces the load on rate limits. Many apps see the same or very similar questions again and again, so the savings add up quickly.

## 3: What is an exact match cache?

An exact match cache stores a response under a key built from the exact input. A new request is a hit only when its key matches a stored key byte for byte. It is simple and safe, but small changes in wording, such as an extra space or a different word order, cause a miss.

## 4: What is a semantic cache?

A semantic cache stores responses under the meaning of the question, not the exact text. Each question is turned into an embedding vector, and a new question is a hit when its vector is close enough to a stored one. For example, "How do I reset my password?" and "I forgot my password, what now?" can share one cached answer.

## 5: What is a prompt cache?

A prompt cache is a feature in the model provider's API that reuses the processed form of a prompt prefix. You do not store the answer yourself. The provider keeps the internal state for the repeated part of your prompt, such as a long system prompt or a set of documents, and charges less for those tokens on the next request.

## 6: How is prompt caching different from response caching?

Response caching is something you build. It stores the final text the model returned and skips the model call entirely on a hit. Prompt caching is done by the provider. The model still runs and generates a new answer, but the repeated input tokens are processed faster and cheaper.

## 7: What is a cache hit and what is a cache miss?

A cache hit means the cache had a usable entry for the request, so the work was skipped or made cheaper. A cache miss means there was no usable entry, so the model call runs as normal and the result may be stored for next time. The hit rate is the share of requests that were hits.

## 8: What is a cache key?

A cache key is the value that identifies a cache entry. Two requests that should get the same answer must produce the same key, and two requests that should differ must produce different keys. Keys for LLM responses usually include the model name, the prompt and the settings that change the output, such as temperature and the max token limit.

## 9: How do you build a cache key from a prompt in Node.js?

Hash a stable JSON string made from the parts that affect the output. The `node:crypto` module has a built-in SHA-256 function that gives a short, fixed-length key.

```js
import { createHash } from "node:crypto";

export function buildCacheKey({ model, messages, temperature }) {
  const payload = JSON.stringify({ model, messages, temperature });
  const digest = createHash("sha256").update(payload).digest("hex");
  return `llm:exact:${digest}`;
}
```

## 10: Why should a cache key include the model name?

The same prompt can produce different answers on different models, and a newer model may be better or worse at the task. If the key has no model name, an upgrade to a new model keeps serving answers from the old one. Always add the model name and the version of the prompt template to the key.

## 11: What is a TTL in caching?

TTL stands for time to live. It is how long a cache entry stays valid before it expires and is removed. A short TTL keeps answers fresh, and a long TTL saves more money but risks stale answers. In Redis you set it when you write the key.

## 12: What is an embedding?

An embedding is a list of numbers, called a vector, that represents the meaning of a piece of text. Texts with similar meaning have vectors that point in similar directions. Embedding models are cheaper and faster than chat models, which makes them useful for the lookup step of a semantic cache.

## 13: What is cosine similarity?

Cosine similarity measures how closely two vectors point in the same direction. The result is 1 for identical direction, 0 for unrelated vectors, and close to -1 for opposite meanings. Most semantic caches use cosine similarity to decide whether two questions are close enough to share an answer.

## 14: What is a similarity threshold?

A similarity threshold is the minimum score a stored question must have to count as a hit. A value like 0.92 means only very close matches are reused. A higher threshold gives fewer hits and fewer wrong answers, and a lower threshold gives more hits and more wrong answers.

## 15: What is Redis and why is it used for LLM caching?

Redis is an in-memory key-value store that is fast and supports expiry on each key. It is a common choice for an exact or semantic response cache because lookups take less than a millisecond and TTLs are built in. Redis Stack and other Redis builds also offer vector search, which a semantic cache can use.

## 16: How do you store a response with a TTL in Redis from Node.js?

Use `set` with the `EX` option, which sets the lifetime in seconds. This example uses the `redis` package (node-redis) in its v4 or later form.

```js
import { createClient } from "redis";

const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

await redis.set("llm:exact:abc123", JSON.stringify({ text: "Hello" }), {
  EX: 3600, // expire after one hour
});
```

## 17: What is an eviction policy?

An eviction policy decides which entries to remove when the cache is full. Least recently used (LRU) removes the entry that was read longest ago, and least frequently used (LFU) removes the entry with the fewest reads. Redis has settings such as `allkeys-lru` for this.

## 18: What is an in-process cache and when is it a good choice?

An in-process cache lives in the memory of your Node.js process, for example a `Map` or a bounded LRU cache library. It has no network hop, so it is very fast. It works well for a single server or for a small hot set, but each server instance has its own copy and the copies are lost on restart.

## 19: What is the Anthropic cache_control field?

`cache_control` is a request field in the Anthropic Messages API that marks a block of content as a cache breakpoint. The API then stores the prompt up to that point and reuses it on later requests that start with the same content. You add it to a content block, such as the system prompt or a long document.

## 20: What is the default lifetime of an Anthropic prompt cache entry?

The default lifetime is 5 minutes. Each time a cached entry is read, its lifetime is refreshed at no extra cost. Anthropic also offers a 1 hour lifetime that you request with `"ttl": "1h"`, which costs more to write.

## 21: How do you add a cache breakpoint to a system prompt with the Anthropic SDK?

Pass the system prompt as an array of text blocks and add `cache_control` to the block you want cached. The example below uses the `@anthropic-ai/sdk` package and a long set of instructions.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const LONG_INSTRUCTIONS = "...several thousand tokens of policy text...";

const response = await client.messages.create({
  model: "claude-haiku-5-5",
  max_tokens: 512,
  system: [
    {
      type: "text",
      text: LONG_INSTRUCTIONS,
      cache_control: { type: "ephemeral" },
    },
  ],
  messages: [{ role: "user", content: "What is the refund window?" }],
});

console.log(response.usage);
```

## 22: How can you tell that an Anthropic request used the cache?

Read the `usage` object in the response. `cache_creation_input_tokens` is the number of tokens written to the cache in this request, and `cache_read_input_tokens` is the number read from it. If both are 0, the prompt was not cached.

## 23: What is cache_read_input_tokens?

It is the count of input tokens that were served from an existing cache entry on this request. These tokens are billed at a reduced rate, which is about 0.1 times the base input price for Anthropic prompt caching on most current models. Watching this number over time shows whether your cache is working.

## 24: What is cache_creation_input_tokens?

It is the count of input tokens that were written to the cache during this request. Writing costs more than normal input: about 1.25 times the base price for the 5 minute TTL and 2 times for the 1 hour TTL. You pay the write premium only when the cache has to be created.

## 25: Does Anthropic prompt caching change the model's answer?

No. The cache stores the processed prompt, not the answer, so the model still generates a new response. The output can vary between calls just as it does without caching. If you want the same text back every time, you need a response cache.

## 26: What is OpenAI automatic prompt caching?

OpenAI caches prompts automatically for supported models when the prompt is long enough. You do not add a field to turn it on. A later request that starts with the same prefix gets a cache hit, and the cached input tokens are billed at a lower rate.

## 27: What is the minimum prompt length for OpenAI prompt caching?

For prompt caching, the prompt needs at least 1,024 tokens. Cache hits are counted in increments of 128 tokens on earlier models, so a prompt of 1,100 tokens may report a cached count of 1,024. The exact rules differ by model, so check the current docs.

## 28: Where do you find cached token counts in an OpenAI response?

For the Chat Completions API, look at `usage.prompt_tokens_details.cached_tokens`. For the Responses API, the field is `usage.input_tokens_details.cached_tokens`. Both tell you how many input tokens came from the cache.

```js
const completion = await openai.chat.completions.create({
  model: "gpt-4.1-mini",
  messages,
});

const cached = completion.usage.prompt_tokens_details?.cached_tokens ?? 0;
console.log("cached tokens:", cached);
```

## 29: Do you need code changes to use OpenAI prompt caching?

Usually no, because caching is automatic. You can add a `prompt_cache_key` to group requests that share a prefix, which helps the provider route them to the same cache. Most of the benefit comes from putting the same static content at the start of every prompt.

## 30: Why does the order of content in a prompt matter for caching?

Prompt caching matches a prefix, which means the start of the request must be identical to an earlier one. Put stable content first, such as the system prompt, tool definitions and reference documents. Put the user's question and anything that changes per request at the end, so the stable part stays cached.

## 31: What are tools, system and messages in the Anthropic cache order?

Anthropic processes the cache in the order `tools`, then `system`, then `messages`. A change at one level invalidates the cache for that level and every level after it. For example, changing the tool list also invalidates the cached system prompt and messages.

## 32: What can break a prompt cache?

Anything that changes the prefix of the request breaks the match. Common causes are a timestamp in the system prompt, a random ID placed early in the prompt, a reordered list of tools, different model names, and a changed temperature or other setting that the provider includes in the cache check. Small changes at the start of a prompt cause more misses than changes at the end.

## 33: Why should you not put a timestamp in the system prompt?

A timestamp changes on every request, so the prefix never matches and the cache never hits. Move dynamic values such as the current time into the user message, which sits after the cached part. This keeps the large system prompt cacheable.

## 34: What is the difference between a cache write and a cache read?

A write happens when the provider stores a new prefix, and it costs extra. A read happens when a later request matches a stored prefix, and it costs much less than normal input. The cost saving only appears when reads happen often enough to repay the write premium.

## 35: How much does a cache read cost compared with normal input?

On Anthropic current models a cache read is billed at about 0.1 times the base input price, with some newer models at lower multipliers. On OpenAI the discount varies by model and can be large. Always check the pricing page for your model, because the multipliers change.

## 36: What is a KV cache?

A KV cache holds the key and value vectors that a transformer computes for each token in the prompt. During generation the model reuses them so it does not recompute attention for earlier tokens. Prompt caching at the provider keeps this state around so a repeated prefix can skip the recomputation.

## 37: Why does prompt caching lower latency?

When the prefix is cached, the model does not have to process those input tokens again, so the time to the first output token drops. The gain is largest for long prompts, such as a big document or a long system prompt. Output generation time does not change much.

## 38: Is it safe to share a cache across all users of an app?

Only for content that every user may see. Prompts that contain personal data, account details or access-controlled documents must not be stored where another user can get them back. Scope your response cache keys to the tenant or user when the answer depends on their data.

## 39: What is a cache-aside pattern?

In cache-aside, the application checks the cache first. On a miss it calls the model, stores the result in the cache and returns it. The cache is not updated by the model itself, and the application decides what to cache and for how long.

```js
export async function cachedAnswer(redis, key, ttlSeconds, callModel) {
  const hit = await redis.get(key);
  if (hit) return JSON.parse(hit);

  const fresh = await callModel();
  await redis.set(key, JSON.stringify(fresh), { EX: ttlSeconds });
  return fresh;
}
```

## 40: How do you measure a cache hit rate?

Count the requests that were hits and divide by the total number of requests over the same time window. For an exact cache, the hits are the Redis lookups that returned a value. For provider caching, sum the cached tokens and divide by the total input tokens. Track both over time, not only once.

## 41: What is the difference between caching and memoization?

Memoization caches the result of a pure function inside the program, usually in a `Map`, and it is often unbounded. Caching in LLM apps usually means a shared store with TTLs, limits and keys that include the model and settings. Memoization is a special case of caching for small, deterministic work.

## 42: Why is a semantic cache usually placed in front of an exact cache?

The exact cache is cheap and never gives a wrong answer for the same input, so it should be checked first. The semantic cache is more expensive because it needs an embedding call and a vector search. Checking the exact cache first avoids that cost for repeated identical questions.

## 43: What does a semantic cache lookup cost?

Each lookup needs an embedding of the question and a nearest-neighbor search in the vector store. The embedding call costs a small amount and adds latency, often tens of milliseconds. This overhead is worth it only when the saved model calls are more expensive and the hit rate is high enough.

## 44: What is a vector store in a semantic cache?

A vector store keeps the embeddings of the cached questions and finds the closest ones quickly. It can be Redis with a vector index, PostgreSQL with the pgvector extension, or a dedicated vector database. The cache stores the question text, the answer and metadata next to each vector.

## 45: What is a stale cache entry?

A stale entry is one that still exists in the cache but no longer matches the correct answer, for example because the policy document or the model changed. Stale entries cause wrong answers, even though the cache reports a hit. Limit the risk with short TTLs and with invalidation when the source data changes.

## 46: What is cache invalidation?

Cache invalidation is the act of removing or replacing entries that are no longer correct. It can happen when the source content changes, when the prompt template version changes or when a model is upgraded. Phil Karlton's well-known saying is that cache invalidation is one of the two hard things in computing, and it applies here too.

## 47: Why should tool definitions be sorted before sending them?

Tools come first in the Anthropic cache order, so any change in their order breaks the cache for everything after them. Sorting the tools by name before each request gives the same prefix every time. The same idea applies to any list of items inside the cached part.

## 48: What is cache warm-up?

Cache warm-up means filling the cache before real users arrive, usually by sending the common questions or the big system prompt through the API ahead of time. It avoids a slow start after a deploy, when every request is a miss. A warm-up job can run on a schedule or right after a deploy.

## 49: Why do Anthropic cache entries sometimes expire between requests?

The 5 minute TTL counts from the last read or write, so a quiet period longer than that removes the entry. Requests that arrive in bursts keep it alive, while sparse traffic does not. If your traffic is sparse, the 1 hour TTL can keep the entry available longer.

## 50: What is the cost trade-off of a semantic cache?

A semantic cache saves model calls when questions repeat in different words, but it adds embedding and storage costs and can return wrong answers. It pays off when the questions are repetitive and the answers are stable. For unique or highly personal questions, it adds cost without saving much.

# Moderate Questions (51-100)

## 51: How do you build an exact response cache with Redis in Node.js?

Check Redis first with a key built from the request. On a hit, return the stored value. On a miss, call the model, store the result with a TTL and return it. Keep the stored value as a JSON string so you can save metadata such as the model name and the token counts with the answer.

```js
import { createHash } from "node:crypto";

const TTL_SECONDS = 60 * 60 * 24;

export async function askWithExactCache(redis, callModel, request) {
  const digest = createHash("sha256")
    .update(JSON.stringify(request))
    .digest("hex");
  const key = `llm:exact:v1:${digest}`;

  const cached = await redis.get(key);
  if (cached) {
    return { ...JSON.parse(cached), fromCache: true };
  }

  const result = await callModel(request);
  await redis.set(key, JSON.stringify(result), { EX: TTL_SECONDS });
  return { ...result, fromCache: false };
}
```

## 52: How do you build a semantic cache with embeddings in Node.js?

Embed the incoming question, search the stored vectors for the nearest match and compare the score with a threshold. If the best score passes the threshold, return the stored answer. Otherwise call the model and store the new question, its embedding and its answer. The example below keeps the vectors in memory to show the logic, and a real system moves the search to a vector index.

```js
function cosine(a, b) {
  let dot = 0,
    normA = 0,
    normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  return dot / (Math.sqrt(normA) * Math.sqrt(normB));
}

export class SemanticCache {
  constructor({ embed, threshold = 0.92 }) {
    this.embed = embed;
    this.threshold = threshold;
    this.entries = []; // { vector, answer, scope }
  }

  async lookup(question, scope) {
    const vector = await this.embed(question);
    let best = null;
    for (const entry of this.entries) {
      if (entry.scope !== scope) continue;
      const score = cosine(vector, entry.vector);
      if (!best || score > best.score) best = { entry, score };
    }
    if (best && best.score >= this.threshold) {
      return { answer: best.entry.answer, score: best.score, vector };
    }
    return { answer: null, score: best?.score ?? 0, vector };
  }

  store(vector, answer, scope) {
    this.entries.push({ vector, answer, scope });
  }
}
```

## 53: How do you store vectors for a semantic cache in Redis?

Use Redis with a vector index, such as the search features in Redis Stack, and store each question as a hash with the embedding bytes, the answer and a scope tag. A search with KNN on the vector field returns the closest entries. Check the current Redis docs for the exact index syntax, because the command names and options have changed across versions.

## 54: How do you choose a similarity threshold?

Build a small set of question pairs that you have labeled as same meaning or different meaning. Compute the similarity for each pair and look at the precision and recall at several thresholds. Pick the lowest threshold that keeps wrong hits below your target, and recheck it when you change the embedding model.

## 55: What are false positive hits in a semantic cache and how do you reduce them?

A false positive is a hit where the stored answer does not fit the new question, such as "How do I cancel my plan?" matching "How do I cancel my order?". You reduce them by raising the threshold, using a better embedding model, adding a reranker check and scoping entries by product or tenant. Logging the bad hits helps you tune all of these.

## 56: Why should a semantic cache check the model and settings before matching?

Two questions can be close in meaning but need different answers when the model, the system prompt or the temperature differs. If you search across all entries, you may return an answer produced by a different setup. Store a scope value such as the model, prompt version and tenant with each entry, and filter on it before comparing vectors.

## 57: How do you use the Anthropic cache_control field with the SDK for a long document?

Put the document in a content block that comes before the user question, and mark that block with `cache_control`. The first call writes the cache, and later calls within the TTL read it. The example below asks two questions about the same document.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const manual = "...the full product manual text...";

async function ask(question) {
  const response = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 400,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "text",
            text: manual,
            cache_control: { type: "ephemeral" },
          },
          { type: "text", text: question },
        ],
      },
    ],
  });
  return { text: response.content[0].text, usage: response.usage };
}

await ask("How do I reset the device?");
await ask("What is the warranty period?"); // reads the cached manual
```

## 58: How do you request the 1 hour cache TTL in Anthropic?

Add `"ttl": "1h"` next to `type: "ephemeral"` in the `cache_control` object. The 1 hour write costs about 2 times the base input price, compared with 1.25 times for the default 5 minute write. Use it when the same prefix is reused across long gaps, because the extra write cost is paid back after a couple of reads.

```js
cache_control: { type: "ephemeral", ttl: "1h" }
```

## 59: How many cache breakpoints can you set in an Anthropic request?

You can set up to 4 explicit breakpoints in one request. Each breakpoint marks the end of a prefix you want stored. Place them at the boundaries that change least often, such as after the tools, after the system prompt and after a large document.

## 60: What is the 20 block lookback window in Anthropic prompt caching?

When a request has a breakpoint, the system checks up to 20 content blocks backward from that breakpoint for an existing cache entry. If the prefix you need is further back than that, the lookup misses. Keep long, static content in a few large blocks, and add a breakpoint near the end of a long history so the lookup stays within reach.

## 61: Why does a short prompt not get cached on Anthropic?

The provider only caches prompts above a minimum length, and the minimum depends on the model. Shorter prompts are processed normally with no error and no cache fields in the usage. Check the minimum for your model in the docs before you expect a hit.

## 62: How does automatic caching in Anthropic differ from explicit breakpoints?

With automatic caching you put one `cache_control` field at the top level of the request, and the API moves the breakpoint to the last cacheable block as the conversation grows. With explicit breakpoints you place `cache_control` on each block yourself. Explicit breakpoints give you control over which parts are cached, but they use up the 4 breakpoint limit.

## 63: How do you structure a RAG prompt for prompt caching?

Put the stable parts first: the instructions, the output format and the tool definitions. Next come the retrieved documents, and the user question comes last. Documents that change per query break the prefix after them, so order the retrieved content so that the parts shared across queries come first.

## 64: How do you handle a changing value that must go into the system prompt?

Move it out of the system prompt and into the user message, or into a block after the cache breakpoint. The stable system prompt stays cached, while the changing value is sent fresh each time. This is cheaper than rewriting the system prompt on every request.

## 65: How do you track cache hit rate for an LLM service in Node.js?

Read the usage fields from each response and send them to your metrics system. Record the cached input tokens, the total input tokens and the write tokens, and compute the ratio over a time window. A sudden drop in the ratio often means a prompt change broke the prefix.

```js
export function recordCacheUsage(metrics, usage) {
  const read = usage.cache_read_input_tokens ?? 0;
  const written = usage.cache_creation_input_tokens ?? 0;
  const uncached = usage.input_tokens ?? 0;
  const total = read + written + uncached;

  metrics.increment("llm.input_tokens", total);
  metrics.increment("llm.cache_read_tokens", read);
  metrics.increment("llm.cache_write_tokens", written);
}
```

## 66: How many reads does a 5 minute cache write need to pay off?

A 5 minute write costs 1.25 times the base price, so the premium is 0.25 times. Each later read saves about 0.9 times the base price, because a read costs 0.1 times. One read is enough to cover the premium, so the 5 minute cache pays off as soon as a prefix is reused once.

## 67: How many reads does a 1 hour cache write need to pay off?

A 1 hour write costs 2 times the base price, so the premium is 1 times. Each read saves about 0.9 times, so the premium is covered after about 1.1 reads. In practice two reads are needed, so the 1 hour TTL pays off when a prefix is reused at least twice within the hour.

## 68: How do you prevent a cache stampede on a cache miss?

A stampede happens when many requests miss at once and all call the model. Use a short lock in Redis with `SET NX PX`, so only one request computes the answer while the others wait or read a stale value. The lock needs an expiry so a crashed worker does not block the key forever.

```js
export async function getWithLock(redis, key, ttlSeconds, compute) {
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const lockKey = `${key}:lock`;
  const gotLock = await redis.set(lockKey, "1", { NX: true, PX: 15000 });

  if (!gotLock) {
    await new Promise((resolve) => setTimeout(resolve, 200));
    return getWithLock(redis, key, ttlSeconds, compute);
  }

  try {
    const value = await compute();
    await redis.set(key, JSON.stringify(value), { EX: ttlSeconds });
    return value;
  } finally {
    await redis.del(lockKey);
  }
}
```

## 69: How do you coalesce identical in-flight requests in Node.js?

Keep a map of pending promises inside the process. When a request arrives with a key that is already pending, return the same promise instead of starting a new model call. This removes duplicate calls within one server, and a Redis lock covers duplicates across servers.

```js
const inFlight = new Map();

export function coalesce(key, work) {
  if (inFlight.has(key)) return inFlight.get(key);
  const promise = work().finally(() => inFlight.delete(key));
  inFlight.set(key, promise);
  return promise;
}
```

## 70: How do you cache a streamed response?

Cache only after the stream has finished and the full text is known. Keep the chunks in memory while the stream runs, and write the joined text to the cache when it completes. If the stream fails or the client disconnects, do not store the partial text.

## 71: Should function calling results be cached the same way as text answers?

Not always. A tool result such as a stock price or an order status may change quickly, so it needs a short TTL or no cache at all. Read-only lookups with stable data are good candidates. Cache the final answer to the user only when the tool results are stable enough for that answer to stay correct.

## 72: How do you invalidate a semantic cache when the source documents change?

Store the document ID or a content hash with each cached answer, and remove the entries that cite a document that changed. A simple alternative is to bump a version number in the scope, so old entries stop matching without a full scan. Both approaches avoid returning answers based on old policy text.

## 73: Why use a versioned cache key?

A version in the key, such as `v3` for the prompt template, makes every old entry a miss after you change the prompt or the parser. You do not need to delete the old keys, and they expire on their own through the TTL. This is the cheapest safe way to roll out a new prompt.

## 74: How do you set the memory limit and eviction policy in Redis for a cache?

Set `maxmemory` to the size you can afford and set `maxmemory-policy` to a cache policy such as `allkeys-lru`. Without this, Redis may grow until the server runs out of memory. Use a separate Redis instance for the cache if it must not evict other data.

## 75: Why should personal data be scoped in a cache key?

If two users ask a question that includes their own account details, a shared key could return one user's answer to the other. Include the tenant or user ID in the key or the scope when the answer depends on private data. Do not cache answers that include personal data unless the scope is strict.

## 76: How does temperature affect an exact cache?

A temperature above 0 means the model can return different text for the same input, so a cached answer is one sample of many. That is fine for most apps, but you should say so in the design. Include the temperature in the key, and consider temperature 0 for workflows where the same output matters more than variety.

## 77: How do you cache embeddings to save cost?

Store each embedding with a key made from the model name and a hash of the text. Before calling the embedding API, check the cache and call only for the new texts. Embedding caches can have long TTLs, because the vector for a text does not change unless you change the embedding model.

```js
export async function embedCached(redis, embed, text, model) {
  const digest = createHash("sha256").update(text).digest("hex");
  const key = `emb:${model}:${digest}`;

  const hit = await redis.get(key);
  if (hit) return JSON.parse(hit);

  const vector = await embed(text);
  await redis.set(key, JSON.stringify(vector), { EX: 60 * 60 * 24 * 30 });
  return vector;
}
```

## 78: What does prompt_cache_key do in OpenAI requests?

`prompt_cache_key` is an optional string you send with a request. It helps the provider route requests that share a prefix to the same cache, which improves the hit rate for a group of similar requests. It does not guarantee a hit, so treat it as a hint and do not rely on it for correctness.

## 79: How do you test cache logic in Node.js?

Use the built-in `node:test` runner with a fake Redis client or an in-memory stand-in, and a fake model function that counts calls. Check that a second identical request does not call the model, that a changed model name misses, and that an expired entry triggers a new call. These tests run quickly and need no real API calls.

```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("second identical request is served from cache", async () => {
  const store = new Map();
  const redis = {
    get: async (k) => store.get(k) ?? null,
    set: async (k, v) => store.set(k, v),
  };
  let calls = 0;
  const callModel = async () => ({ text: `answer ${++calls}` });

  await askWithExactCache(redis, callModel, { model: "m", messages: [] });
  const second = await askWithExactCache(redis, callModel, {
    model: "m",
    messages: [],
  });

  assert.equal(second.fromCache, true);
  assert.equal(calls, 1);
});
```

## 80: Should you cache error responses or refusals?

Usually no. A timeout, a rate limit error or a refusal from a safety filter is not a good answer, and caching it means every later user gets the same failure. Cache only successful, validated responses. If you need to avoid repeated failures, use a very short negative cache with a clear name for it.

## 81: How do caches interact with rate limits?

A cache hit does not call the provider, so it does not count against your request or token limits. This makes caching one of the easiest ways to stay under a rate limit during a traffic spike. Keep a fallback plan for misses, because a spike of misses can still hit the limit.

## 82: How do you choose a TTL for LLM responses?

Base the TTL on how often the answer can go wrong. A general knowledge answer can live for days, while a price, a policy or a status should live for minutes. Also consider how much a stale answer costs compared with a model call, and set the TTL to match.

## 83: What is a negative cache?

A negative cache stores the fact that something was not found, such as an empty search result, for a short time. It stops repeated expensive lookups for the same missing item. In LLM apps it is rarely needed, and it must have a short TTL so new content shows up quickly.

## 84: How does Google Gemini handle context caching?

Google Gemini offers implicit caching, which applies automatically to some repeated prefixes and gives a discount on cached tokens. It also offers explicit context caching, where you create a cache object for a large context and reference it in later requests, and that object has its own expiry. Check the current Gemini docs for the exact methods and pricing.

## 85: How do you handle partial cache hits in a RAG pipeline?

Cache the retrieval step and the generation step separately. The retrieval cache stores the ranked document IDs for a query, and the generation cache stores the answer for a query and its document set. A change in one document only invalidates the answers that used it.

## 86: How does caching affect prompt evaluation?

A cache can hide prompt changes during testing if the same inputs return old answers. Use a versioned key and bypass the response cache in your evaluation runs. For provider prompt caching, the answers still come from the model, so evaluations stay valid there.

## 87: How do you write a cache-aside wrapper that also records a metric?

Wrap the cache-aside logic in one function, and record hits and misses in the same place. This keeps the metric honest because every caller goes through the wrapper. Keep the wrapper small so it is easy to test.

```js
export async function cacheAside({ redis, metrics, key, ttl, compute }) {
  const hit = await redis.get(key);
  if (hit) {
    metrics.increment("cache.hit");
    return JSON.parse(hit);
  }
  metrics.increment("cache.miss");
  const value = await compute();
  await redis.set(key, JSON.stringify(value), { EX: ttl });
  return value;
}
```

## 88: How does a one character change in a prompt affect a cache?

For an exact cache, a one character change produces a different hash, so the lookup misses. For provider prompt caching, a change inside the cached prefix breaks the match from that point on, so the cost savings are lost for that part. Changes near the end of the prompt only affect the uncached tail.

## 89: Should you normalize prompts before hashing them?

Light normalization helps. Trimming spaces, collapsing repeated whitespace and fixing Unicode form make trivial differences hit the same key. Do not lowercase or strip punctuation without checking, because case and punctuation can change the meaning of a question or of code in the prompt.

```js
export function normalizeQuestion(text) {
  return text.normalize("NFC").trim().replace(/\s+/g, " ");
}
```

## 90: How do you store metadata with a cached response in Redis?

Store one JSON document with the answer, the model, the prompt version, the creation time and the token counts. This lets you check the entry's age and source later and gives you data for cost reports. Use a Redis hash instead when you need to update one field without rewriting the whole value.

## 91: What is stale-while-revalidate for LLM answers?

Stale-while-revalidate returns an expired entry right away and refreshes it in the background. The user gets a fast answer and the cache is updated for the next request. It suits content that changes slowly, but it can return an outdated answer once, so use it only when that is acceptable.

## 92: How do you use a bounded in-process LRU cache in Node.js?

Use an LRU library such as `lru-cache` to cap the number of entries and set a TTL per entry. A bounded cache prevents memory growth in a long-running server. Pair it with Redis when the cache must be shared across servers.

```js
import { LRUCache } from "lru-cache";

const local = new LRUCache({ max: 5000, ttl: 1000 * 60 * 5 });

export function getLocal(key) {
  return local.get(key);
}

export function setLocal(key, value) {
  local.set(key, value);
}
```

## 93: How do you choose between an exact cache and a semantic cache?

Use an exact cache when questions repeat word for word, such as from an API client or a form. Use a semantic cache when users ask the same thing in many ways and a wrong answer is tolerable or can be checked. For high-risk answers, such as medical or legal content, prefer the exact cache or no cache.

## 94: How do you keep a semantic cache from growing without limit?

Set a maximum number of entries, a TTL on each entry and an eviction policy. Periodically remove entries with zero hits or entries older than the policy allows. Track the size and the hit count per entry so you can see which parts of the cache earn their keep.

## 95: How would you cache answers for a support bot when policies change often?

Attach the policy version to each entry and invalidate by version when a policy is published. Keep the TTL short for policy-dependent answers and longer for general product facts. Log the policy version with every answer so support staff can trace a wrong answer back to its source.

## 96: How do you reduce the latency of a semantic cache lookup?

Run the embedding and the exact cache check at the same time, and cache the embeddings of frequent questions. Keep the vector index in memory or close to the app server, and use an approximate search with a fixed index size. Measure p95 and p99 latency, not only the average.

## 97: Why keep the system prompt stable across deploys?

Every change to the system prompt invalidates the provider cache for that prefix and the exact cache entries built on it. A stable prompt keeps the cache warm between deploys, while frequent edits cause a cost spike each time. Batch prompt edits and version them, so the change is planned.

## 98: How do you run a cache warm-up job safely?

Choose a small list of common questions or the system prompts for your top tenants, and send them with a low concurrency limit. Set a budget for the job so it cannot spend more than planned. Run it after deploys or at quiet hours, and stop it if the error rate rises.

## 99: How do you log cache decisions for debugging?

Log the cache outcome, the key or key prefix, the scope, the TTL and the request ID on each call. Avoid logging the full prompt if it contains personal data, and log a hash instead. These logs explain why a user got an old answer or why a cache did not hit.

## 100: How do you cache structured output from a model?

Cache the parsed, validated object instead of the raw text, and include the schema version in the key. This avoids parsing and validation work on each hit, and a schema change makes old entries miss. Never cache a result that failed validation.

```js
const SCHEMA_VERSION = "2";

export function structuredKey(model, promptVersion, input) {
  const digest = createHash("sha256")
    .update(JSON.stringify(input))
    .digest("hex");
  return `llm:json:${SCHEMA_VERSION}:${model}:${promptVersion}:${digest}`;
}
```

# Advanced Questions (101-150)

## 101: How does prefix caching work inside a transformer?

During prefill the model computes key and value vectors for every prompt token at every layer. If a new request starts with the same tokens, those vectors are identical, so the server can reuse them instead of recomputing attention. Providers store this state keyed by a hash of the token prefix, which is why only an exact prefix match can hit.

## 102: Why is prompt caching a prefix match and not a substring match?

Attention at each position depends on every token before it, so the stored state is only valid for the exact sequence that produced it. If a token changes early in the prompt, every later key and value changes too. A substring match would give wrong state, so providers match from the start of the request.

## 103: How does an invalidation at one level affect later levels in Anthropic caching?

The cache order is tools, then system, then messages. A change in the tools invalidates the tools level and also the system and message levels that come after it. A change in the system prompt leaves the tools cache valid but invalidates the system and messages. Design your prompt so the most stable content is earliest.

## 104: Why do providers charge a premium to write to a cache?

Writing means the provider has to store the processed state in memory or on fast storage for the TTL, and that storage has a real cost. The write premium makes the cache pay for its own space when the prefix is not reused. Reads are cheap because the work is already done and only storage time is used.

## 105: How do you calculate the break even point for a prompt cache?

Let the base input price be 1 unit. A 5 minute write costs 1.25, so the extra cost is 0.25. Each read costs 0.1 and saves 0.9 compared with a normal input, so the break even is 0.25 divided by 0.9, which is about 0.28 reads. Any reuse at all pays off, and a 1 hour write needs about 1.1 reads.

## 106: How do you design a semantic cache for high request volume?

Use an approximate nearest neighbor index such as HNSW, shard the index by tenant or product, and keep the hot part in memory. Add a first stage that uses the exact cache, then the vector lookup, and call the model only on a miss. Measure index recall, memory use and tail latency as the number of entries grows.

## 107: Why is vector search approximate, and what does that cost?

Exact nearest neighbor search compares the query with every vector, which is too slow for large sets. Approximate indexes such as HNSW trade a small loss in recall for much faster search, so a true nearest match may be missed. For a cache, a missed match is only a cost, not a wrong answer, so this trade-off is usually acceptable.

## 108: How do you handle an embedding model upgrade in a semantic cache?

Vectors from different models are not comparable, so mixing them gives meaningless scores. Put the embedding model name and version in the scope, build a new index for the new model, and fill it in the background. Switch traffic when the new index has enough entries, and then delete the old index.

## 109: How can an attacker poison a semantic cache?

An attacker can send many questions that are close to a popular question but carry a harmful or false answer, hoping one of them gets cached and served to others. They can also use prompt injection to make the model produce a bad answer that then gets stored. Defend with answer validation before storing, rate limits per user and review of entries that are hit many times.

## 110: How do you isolate tenants in a shared semantic cache?

Add the tenant ID as a filter on every search and as a field in every stored entry, so the search cannot return another tenant's answer even when the vectors are close. For strict isolation, use a separate index or database per tenant. Test the isolation with a fixed set of cross-tenant queries in your automated tests.

## 111: How do you keep cached answers consistent after a document update?

Use a version or content hash for each source document, and store the versions that an answer depends on. When a document changes, mark the dependent answers as stale and either refresh them or remove them. Consistency is eventual, so set a maximum staleness for each content type and measure it.

## 112: How do you run a cache across multiple regions?

Keep the cache close to the app servers in each region and accept that they will hold different entries. Replicating every write across regions adds cost and lag for little gain, because most hits come from the local traffic. Use the same key format everywhere, so a region can fill from a shared store when it has to.

## 113: What privacy controls apply to cached prompts?

A cache stores user text, so it falls under the same data rules as your database. Encrypt the cache at rest and in transit, set short TTLs for personal data, and avoid storing prompts that are not needed for the answer. Redact personal fields before hashing or embedding when the cache does not need them.

## 114: How do you handle a data deletion request for cached content?

Keep an index of which cache keys or entries belong to each user or tenant, so you can delete them when a request comes in. If the index is missing, you may need to scan and remove entries by a stored user ID field. Keep the deletion within the time your privacy policy promises, and record that it was done.

## 115: How do you build a canonical cache key for tool calls?

Sort object keys in a stable order, drop fields that do not change the result, such as request IDs and timestamps, and include the tool version. Use one function for every tool call so keys are built the same way. Without canonical keys, the same logical call produces many keys and the hit rate drops.

```js
function canonicalize(value) {
  if (Array.isArray(value)) return value.map(canonicalize);
  if (value && typeof value === "object") {
    return Object.keys(value)
      .sort()
      .reduce((out, key) => {
        if (key !== "requestId" && key !== "timestamp") {
          out[key] = canonicalize(value[key]);
        }
        return out;
      }, {});
  }
  return value;
}
```

## 116: Is temperature 0 enough to make cached answers deterministic?

No. Floating point differences, batching on the server and changes in the model version can alter the output even at temperature 0. A cache at temperature 0 is more stable than at a higher value, but it is still a sample. If you need strict reproducibility, store the answer and treat it as the source of truth.

## 117: How do you evaluate the quality of a semantic cache?

Measure the hit rate, the bad hit rate and the savings. The bad hit rate needs labels, so build an evaluation set of question pairs and review a sample of real hits each week. Track the answer quality score of cached answers against fresh answers to catch drift over time.

## 118: What causes cache write amplification in provider prompt caching?

Write amplification happens when each request creates a new prefix, so you pay the write premium again and again without any reads. A common cause is putting a per-user or per-request value inside the system prompt. Restructure the prompt so the per-request value comes after the shared prefix, and watch the ratio of write tokens to read tokens.

## 119: What happens to the cache in a multi-agent system with many sub-agents?

Each agent that has a different system prompt or tool list creates its own cache entries, which multiplies the writes. Sharing a common prefix across agents, such as the same tools and base instructions, lets them read each other's entries. Keep the agent-specific part at the end so the shared part stays cached.

## 120: How do you design an agent loop to keep the cache warm?

Append new messages to the end of the history and do not rewrite earlier turns. Rewriting or summarizing old turns on every step changes the prefix and breaks the cache. When you must compact the history, do it at intervals and accept one write, not on every step.

## 121: Why do tool lists need a fixed order?

Tools sit at the start of the Anthropic cache order, so any change in their order invalidates everything after them. Sorting tools by name before each request gives a stable prefix. A dynamic tool list that changes per user should be split so the stable tools come first.

## 122: How do context editing and compaction affect caching?

Editing or removing earlier context changes the prefix from the edit point onward, so those entries must be written again. Compaction that runs rarely costs one write and then reads are cheap again. Frequent edits of the early context often cost more than the savings from the cache, so measure before tuning.

## 123: How do you route requests to keep provider caches warm across replicas?

Provider caches are per backend, so spreading similar requests across many replicas can cause misses. Use a stable routing key, such as the tenant ID or the prompt key, so requests with the same prefix reach the same backend. OpenAI's prompt cache key is designed for this kind of routing, and you should still measure the hit rate after you change it.

## 124: How do you fill a cache from a queue without overloading the model API?

Put cache-fill jobs on a queue with a concurrency limit and a rate limit. Use backoff for provider errors and drop jobs whose answers are no longer needed. Filling the cache from a queue lets you control cost and avoid a spike that would hit the rate limit.

## 125: What should the app do when Redis is down?

Decide on a policy before the outage. Usually the app bypasses the cache and calls the model directly, with a circuit breaker so it does not wait on a dead connection for every request. Watch the load on the model API during the outage, because losing the cache can cause a cost and rate limit spike.

```js
export async function safeGet(redis, key, timeoutMs = 50) {
  try {
    return await Promise.race([
      redis.get(key),
      new Promise((_, reject) =>
        setTimeout(() => reject(new Error("cache timeout")), timeoutMs),
      ),
    ]);
  } catch {
    return null; // treat as a miss and call the model
  }
}
```

## 126: How do you report the dollar savings from caching?

Multiply the cached tokens by the cache read price and the normal input price, then subtract the write premium on the cache writes. Report the net saving per model and per feature. Dollar reports make it easier to justify the cache work and to see when a change hurts the savings.

```js
export function estimateSavings(usage, inputPricePerToken) {
  const read = usage.cache_read_input_tokens ?? 0;
  const written = usage.cache_creation_input_tokens ?? 0;
  const readPrice = 0.1 * inputPricePerToken;
  const writePremium = 0.25 * inputPricePerToken;
  return read * (inputPricePerToken - readPrice) - written * writePremium;
}
```

## 127: How does a semantic cache lookup affect p99 latency?

The lookup adds an embedding call and a vector search to every request, including misses. Under load, the embedding service can become the slowest part, so set a timeout and skip the cache when it passes. Compare the p99 of the whole flow with and without the cache, because the average hides the tail.

## 128: How do you handle an aborted stream in a cached flow?

If the client disconnects, the model call may still finish on the server, and you can choose to store the full answer if it completes. Otherwise, drop the partial text and do not write to the cache. Make sure the cache write happens only after a successful end event, so no half answers are stored.

## 129: How do you build a cache key when the tool schema changes?

Include a hash of the tool schema or a schema version in the key. A schema change then produces new keys, and old answers are not returned for a tool call that now has different arguments. This avoids subtle bugs where the answer was based on a tool that no longer exists in the same form.

## 130: A support bot's hit rate dropped after a deploy. How do you diagnose it?

Compare the cache read tokens and the write tokens before and after the deploy. A jump in write tokens with no matching drop in traffic usually means the prefix changed, so diff the old and new system prompts and tool lists. Check the key format too, since a new version prefix or a changed normalization step makes every key miss.

## 131: Your cost went up after you turned on prompt caching. What could explain it?

Cache writes cost 1.25 or 2 times the base input price, so a workload with many writes and few reads can cost more. Look at the ratio of write tokens to read tokens per prefix. The usual causes are a per-request value inside the cached part, a short TTL for infrequent traffic or a prompt that is too short to benefit.

## 132: A cached answer was wrong. How do you investigate and fix it?

Find the cache key and the stored entry, then check the model, prompt version, scope and creation time. Look for a missing scope field, a key that ignores the prompt version or a stale document reference. Fix the root cause, remove the bad entries by version and add a regression test that replays the question.

## 133: How do you cache answers in a RAG app where documents have per-user access rules?

Do not share answers across users unless they have the same permissions for every document cited. Include a permission hash or the user's group set in the scope, and filter the retrieved documents before generation. A cached answer must never reveal a document the current user could not read.

## 134: How do you set TTLs per content type?

Group content by how fast it changes, such as stable product facts, prices, policies and user-specific data. Give each group its own TTL and a version, and review the groups when the data sources change. Document the TTL policy next to the code so it is easy to audit.

## 135: What are the trade-offs of compressing cached values?

Compression lowers Redis memory use and network transfer, which matters for long answers and big structured outputs. It adds CPU time on every read and write, so it is worth it only for large values. Measure the ratio and the CPU cost before turning it on for everything.

## 136: How do you choose between Redis and PostgreSQL with pgvector for a semantic cache?

Redis gives low latency and built-in TTLs, which suits hot, short-lived entries. PostgreSQL with pgvector gives durable storage, joins with your other data and easier access control, but usually higher latency. Pick Redis for speed and high churn, and pgvector when the cache must be durable or queryable with other business data.

## 137: How do you calibrate the similarity threshold with a labeled set?

Label pairs of questions as same or different, compute the similarity for each pair and plot precision against recall for each threshold. Pick the point where the bad hit rate is below your limit and the hit rate is high enough to pay off. Repeat the calibration when the embedding model or the question mix changes.

## 138: How do embedding dimension and model choice affect storage and cost?

A larger vector takes more memory per entry and more time for each search. Smaller models are cheaper and faster but may separate meanings less well, which lowers hit quality. Test the trade-off on your labeled set, and consider reducing dimensions only when the model supports it.

## 139: How do you handle a cold start after a deploy that clears the in-process cache?

Use Redis or another shared store so the cache survives deploys. For the in-process layer, warm the common keys during startup and accept a slower first request. Stagger the rollout so not every instance starts cold at the same time.

## 140: How do you avoid a race condition when two workers write the same key?

Use `SET` with `NX` so only the first writer wins, or write a value that is the same for both workers. For a value that depends on a version, include the version in the key so the two writes do not conflict. Check that the last writer does not replace a newer entry with an older one.

```js
const written = await redis.set(key, JSON.stringify(value), {
  NX: true,
  EX: ttlSeconds,
});
if (written === null) {
  // another worker won the race, read its value instead
}
```

## 141: How would you design a two-tier cache for an LLM gateway?

Use an in-process LRU as L1 for the hottest keys, Redis as L2 for shared entries, and provider prompt caching as L3 for the model side. A request checks L1, then L2, then calls the model, and fills the tiers on the way back. Set a shorter TTL on L1, so a deleted or updated entry is seen by all instances within a known window.

## 142: How does a per-tenant system prompt affect provider caching?

Each tenant with its own system prompt has its own cached prefix, so the number of cache entries grows with the number of tenants. Keep a shared base prompt first and put the tenant-specific text after it, so the base is cached once for everyone. Track the write tokens per tenant to see which ones pay the most for writes.

## 143: How do you verify that a cache hit returns the same answer as a fresh call?

Sample a small percentage of hits, call the model again and compare the outputs with a grader or a similarity score. Track the disagreement rate over time and alert when it rises. This catches stale entries and also shows how much the model varies at your temperature setting.

## 144: How do retries interact with caching?

Retry only the model call, and store the result after a successful response, so a retry does not create duplicate entries. Do not cache partial failures or responses that fail validation. A retry storm can also cause a stampede, so use the lock or coalescing pattern together with backoff.

## 145: How should A/B tests of prompts use the cache?

Include the experiment variant in the cache key or scope. Otherwise, users in variant B can receive answers cached from variant A and the test results are wrong. Keep the TTL and the scope the same for both variants so the comparison is fair.

## 146: What should you check before caching outputs from a third-party model API?

Read the provider's terms for storing and reusing outputs, and check any rules about retention and personal data. Some terms limit how long outputs can be kept or require deletion on request. Put the retention rule in code, so the TTL and the deletion job follow the terms.

## 147: What changes when you cache inside a serverless function?

An in-process cache lives only as long as the instance, and each instance has its own copy, so the hit rate can be low. Cold starts clear the cache. Use a shared store such as Redis for anything that must persist across invocations, and keep in-process caches small and short-lived.

## 148: How can prompt injection affect a cache?

If an injected instruction makes the model produce a harmful or false answer, the cache can store it and serve it to other users. Validate answers before storing them, reject answers that break the output rules, and do not cache responses from untrusted tool output without a check. Add an audit trail so you can remove entries by source.

## 149: How do OpenAI automatic caching and Anthropic explicit caching differ in design?

OpenAI caching is automatic for supported models, so you get hits with little code, and you influence routing with a key. Anthropic caching is explicit, so you choose the breakpoints, the TTL and the content that gets cached, and you pay a visible write premium. Explicit control suits long, carefully shaped prompts, while automatic caching suits simple, high-volume apps.

## 150: Design a caching layer for an LLM gateway that serves about 10,000 requests per second.

Put a fast exact cache in Redis first, with versioned keys and scopes for tenant and model, and a short lock for stampede control. Add a semantic cache only for traffic where the hit rate and quality justify its latency, and keep it sharded by tenant. Route to the provider with stable prefixes so provider caching works, and export hit rate, write and read tokens, bad hit rate and savings per tenant. Plan for Redis failure with a bypass and a circuit breaker, and load test the design before launch.
