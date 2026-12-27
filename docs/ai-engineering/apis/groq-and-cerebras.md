# Groq and Cerebras Fast Inference APIs Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target the GroqCloud API (with the `groq-sdk` Node package) and the Cerebras Inference API (with the `@cerebras/cerebras_cloud_sdk` Node package) as they were documented in late 2026. Both providers change models and limits often, so check the provider docs before you rely on a specific number.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Groq?](#1-what-is-groq)
- [2: What is an LPU?](#2-what-is-an-lpu)
- [3: What is GroqCloud?](#3-what-is-groqcloud)
- [4: How do you install the Groq SDK for Node.js?](#4-how-do-you-install-the-groq-sdk-for-nodejs)
- [5: Where does the Groq SDK read the API key from?](#5-where-does-the-groq-sdk-read-the-api-key-from)
- [6: How do you send a first chat request to Groq in Node.js?](#6-how-do-you-send-a-first-chat-request-to-groq-in-nodejs)
- [7: What does the model field expect in a Groq request?](#7-what-does-the-model-field-expect-in-a-groq-request)
- [8: What is Cerebras?](#8-what-is-cerebras)
- [9: What is the Wafer-Scale Engine?](#9-what-is-the-wafer-scale-engine)
- [10: What is Cerebras Inference?](#10-what-is-cerebras-inference)
- [11: How do you install and call the Cerebras SDK in Node.js?](#11-how-do-you-install-and-call-the-cerebras-sdk-in-nodejs)
- [12: What is a token?](#12-what-is-a-token)
- [13: What does tokens per second mean?](#13-what-does-tokens-per-second-mean)
- [14: What is time to first token (TTFT)?](#14-what-is-time-to-first-token-ttft)
- [15: Why does fast inference matter for applications?](#15-why-does-fast-inference-matter-for-applications)
- [16: What is a context window?](#16-what-is-a-context-window)
- [17: What is the difference between system, user, and assistant messages?](#17-what-is-the-difference-between-system-user-and-assistant-messages)
- [18: How do you limit the length of a reply?](#18-how-do-you-limit-the-length-of-a-reply)
- [19: What is the OpenAI-compatible base URL for Groq?](#19-what-is-the-openai-compatible-base-url-for-groq)
- [20: What is the base URL for Cerebras?](#20-what-is-the-base-url-for-cerebras)
- [21: How do you use the OpenAI Node.js package with Groq?](#21-how-do-you-use-the-openai-nodejs-package-with-groq)
- [22: How do you use the OpenAI Node.js package with Cerebras?](#22-how-do-you-use-the-openai-nodejs-package-with-cerebras)
- [23: What do temperature and top_p control?](#23-what-do-temperature-and-top_p-control)
- [24: What is a rate limit?](#24-what-is-a-rate-limit)
- [25: What HTTP status does a rate limit error use?](#25-what-http-status-does-a-rate-limit-error-use)
- [26: Which rate limit headers does Groq return?](#26-which-rate-limit-headers-does-groq-return)
- [27: What is Groq's speech-to-text model?](#27-what-is-groqs-speech-to-text-model)
- [28: How do you transcribe an audio file with Groq in Node.js?](#28-how-do-you-transcribe-an-audio-file-with-groq-in-nodejs)
- [29: What is the file size limit for Groq transcription?](#29-what-is-the-file-size-limit-for-groq-transcription)
- [30: What is tool use, also called function calling?](#30-what-is-tool-use-also-called-function-calling)
- [31: What is JSON mode?](#31-what-is-json-mode)
- [32: What is structured output with a JSON schema?](#32-what-is-structured-output-with-a-json-schema)
- [33: What does finish_reason tell you?](#33-what-does-finish_reason-tell-you)
- [34: How do you read token usage from a response?](#34-how-do-you-read-token-usage-from-a-response)
- [35: What is the difference between prompt and completion tokens?](#35-what-is-the-difference-between-prompt-and-completion-tokens)
- [36: What is streaming in a chat API?](#36-what-is-streaming-in-a-chat-api)
- [37: How do you stream a reply from Groq in Node.js?](#37-how-do-you-stream-a-reply-from-groq-in-nodejs)
- [38: What is the free tier on GroqCloud?](#38-what-is-the-free-tier-on-groqcloud)
- [39: What is a model ID in the OpenAI-compatible format?](#39-what-is-a-model-id-in-the-openai-compatible-format)
- [40: What is the stop parameter?](#40-what-is-the-stop-parameter)
- [41: What does the role named tool mean?](#41-what-does-the-role-named-tool-mean)
- [42: What is an open-weight model?](#42-what-is-an-open-weight-model)
- [43: What is Llama?](#43-what-is-llama)
- [44: What is gpt-oss?](#44-what-is-gpt-oss)
- [45: What is quantization?](#45-what-is-quantization)
- [46: What is SambaNova?](#46-what-is-sambanova)
- [47: What is an inference provider?](#47-what-is-an-inference-provider)
- [48: How do you send the API key in a request with fetch?](#48-how-do-you-send-the-api-key-in-a-request-with-fetch)
- [49: What happens if you send an invalid model ID?](#49-what-happens-if-you-send-an-invalid-model-id)
- [50: Why should you not call a fast inference API from the browser?](#50-why-should-you-not-call-a-fast-inference-api-from-the-browser)

### Moderate Questions (51-100)

- [51: How do you stream a reply and measure time to first token in Node.js?](#51-how-do-you-stream-a-reply-and-measure-time-to-first-token-in-nodejs)
- [52: How do you calculate tokens per second from a response?](#52-how-do-you-calculate-tokens-per-second-from-a-response)
- [53: How do you run a tool calling loop with Groq in Node.js?](#53-how-do-you-run-a-tool-calling-loop-with-groq-in-nodejs)
- [54: How do you validate tool call arguments before running a function?](#54-how-do-you-validate-tool-call-arguments-before-running-a-function)
- [55: How do you request strict structured output with Groq?](#55-how-do-you-request-strict-structured-output-with-groq)
- [56: What is the difference between json_object and json_schema?](#56-what-is-the-difference-between-json_object-and-json_schema)
- [57: Why does strict mode require every field to be required?](#57-why-does-strict-mode-require-every-field-to-be-required)
- [58: What happens with json_schema when strict is false?](#58-what-happens-with-json_schema-when-strict-is-false)
- [59: Which Groq models support structured output with a JSON schema?](#59-which-groq-models-support-structured-output-with-a-json-schema)
- [60: How do you call the Groq Batch API in Node.js?](#60-how-do-you-call-the-groq-batch-api-in-nodejs)
- [61: What does a batch input file look like?](#61-what-does-a-batch-input-file-look-like)
- [62: What are the limits on a Groq batch input file?](#62-what-are-the-limits-on-a-groq-batch-input-file)
- [63: Which endpoints does the Groq Batch API support?](#63-which-endpoints-does-the-groq-batch-api-support)
- [64: What is the completion window in a Groq batch?](#64-what-is-the-completion-window-in-a-groq-batch)
- [65: What are the cost and rate limit benefits of the Groq Batch API?](#65-what-are-the-cost-and-rate-limit-benefits-of-the-groq-batch-api)
- [66: How do you check a Groq batch and read its results?](#66-how-do-you-check-a-groq-batch-and-read-its-results)
- [67: What is Groq's Flex Processing?](#67-what-is-groqs-flex-processing)
- [68: How do you choose between batch and synchronous calls?](#68-how-do-you-choose-between-batch-and-synchronous-calls)
- [69: How do you handle 429 responses with backoff in Node.js?](#69-how-do-you-handle-429-responses-with-backoff-in-nodejs)
- [70: Why is a retry loop without jitter risky?](#70-why-is-a-retry-loop-without-jitter-risky)
- [71: How do you keep an app under a tokens per minute limit?](#71-how-do-you-keep-an-app-under-a-tokens-per-minute-limit)
- [72: What is a concurrency limit and why do you need one in Node.js?](#72-what-is-a-concurrency-limit-and-why-do-you-need-one-in-nodejs)
- [73: How do you transcribe a long audio file in pieces?](#73-how-do-you-transcribe-a-long-audio-file-in-pieces)
- [74: What does verbose_json return for transcription?](#74-what-does-verbose_json-return-for-transcription)
- [75: What is the translations endpoint for audio?](#75-what-is-the-translations-endpoint-for-audio)
- [76: How do you call Cerebras with the Cerebras SDK for a streaming reply?](#76-how-do-you-call-cerebras-with-the-cerebras-sdk-for-a-streaming-reply)
- [77: Which OpenAI features does Cerebras not support?](#77-which-openai-features-does-cerebras-not-support)
- [78: Why should you not combine tools and response_format on Cerebras gpt-oss?](#78-why-should-you-not-combine-tools-and-response_format-on-cerebras-gpt-oss)
- [79: How do you pass Cerebras-specific parameters through the OpenAI Node.js client?](#79-how-do-you-pass-cerebras-specific-parameters-through-the-openai-nodejs-client)
- [80: How do you set reasoning effort on gpt-oss models?](#80-how-do-you-set-reasoning-effort-on-gpt-oss-models)
- [81: How do you build a simple fallback between Groq and Cerebras?](#81-how-do-you-build-a-simple-fallback-between-groq-and-cerebras)
- [82: Which errors should trigger a fallback?](#82-which-errors-should-trigger-a-fallback)
- [83: How do you keep fallback replies consistent across providers?](#83-how-do-you-keep-fallback-replies-consistent-across-providers)
- [84: How do you choose a model for a latency-sensitive chatbot?](#84-how-do-you-choose-a-model-for-a-latency-sensitive-chatbot)
- [85: What should you do when the prompt is close to the context limit?](#85-what-should-you-do-when-the-prompt-is-close-to-the-context-limit)
- [86: How do you estimate token counts in Node.js?](#86-how-do-you-estimate-token-counts-in-nodejs)
- [87: What is prompt caching and does it affect rate limits?](#87-what-is-prompt-caching-and-does-it-affect-rate-limits)
- [88: How do you handle a finish_reason of length in an app?](#88-how-do-you-handle-a-finish_reason-of-length-in-an-app)
- [89: How do you parse model output that should be JSON but may not be?](#89-how-do-you-parse-model-output-that-should-be-json-but-may-not-be)
- [90: How do you keep API keys safe in a Node.js backend?](#90-how-do-you-keep-api-keys-safe-in-a-nodejs-backend)
- [91: How do you test code that calls Groq without making real requests?](#91-how-do-you-test-code-that-calls-groq-without-making-real-requests)
- [92: How do you handle a retired model in production?](#92-how-do-you-handle-a-retired-model-in-production)
- [93: What happened to the Groq compound models?](#93-what-happened-to-the-groq-compound-models)
- [94: How do you migrate a Groq compound workload to your own tools?](#94-how-do-you-migrate-a-groq-compound-workload-to-your-own-tools)
- [95: How do you stream a reply from a Node.js server to a browser?](#95-how-do-you-stream-a-reply-from-a-nodejs-server-to-a-browser)
- [96: How do you stop a streaming request when the user leaves?](#96-how-do-you-stop-a-streaming-request-when-the-user-leaves)
- [97: How do you choose between gpt-oss-20b and gpt-oss-120b on Groq?](#97-how-do-you-choose-between-gpt-oss-20b-and-gpt-oss-120b-on-groq)
- [98: How do you compare two providers fairly on speed?](#98-how-do-you-compare-two-providers-fairly-on-speed)
- [99: How do you run a load test against a fast inference API?](#99-how-do-you-run-a-load-test-against-a-fast-inference-api)
- [100: What does a good Groq integration checklist include?](#100-what-does-a-good-groq-integration-checklist-include)

### Advanced Questions (101-150)

- [101: Why is token generation fast on the LPU design?](#101-why-is-token-generation-fast-on-the-lpu-design)
- [102: Why is decoding usually limited by memory bandwidth?](#102-why-is-decoding-usually-limited-by-memory-bandwidth)
- [103: What is the trade-off of wafer-scale memory?](#103-what-is-the-trade-off-of-wafer-scale-memory)
- [104: How does batch size affect throughput and latency?](#104-how-does-batch-size-affect-throughput-and-latency)
- [105: How does context length affect memory use?](#105-how-does-context-length-affect-memory-use)
- [106: What is prefill and why does it matter for TTFT?](#106-what-is-prefill-and-why-does-it-matter-for-ttft)
- [107: What is speculative decoding?](#107-what-is-speculative-decoding)
- [108: How would you design a fallback router with a circuit breaker?](#108-how-would-you-design-a-fallback-router-with-a-circuit-breaker)
- [109: What is the risk of retrying a non-streamed request after a timeout?](#109-what-is-the-risk-of-retrying-a-non-streamed-request-after-a-timeout)
- [110: How do you handle a stream that fails halfway through?](#110-how-do-you-handle-a-stream-that-fails-halfway-through)
- [111: How portable is structured output across providers?](#111-how-portable-is-structured-output-across-providers)
- [112: How do you defend against prompt injection in a tool-using agent?](#112-how-do-you-defend-against-prompt-injection-in-a-tool-using-agent)
- [113: What data retention and privacy questions should you ask a fast inference provider?](#113-what-data-retention-and-privacy-questions-should-you-ask-a-fast-inference-provider)
- [114: How do you benchmark TTFT and throughput correctly?](#114-how-do-you-benchmark-ttft-and-throughput-correctly)
- [115: Why can tokens per second comparisons across providers mislead?](#115-why-can-tokens-per-second-comparisons-across-providers-mislead)
- [116: How does quantization affect a benchmark?](#116-how-does-quantization-affect-a-benchmark)
- [117: How do you decide if a faster but smaller model is acceptable?](#117-how-do-you-decide-if-a-faster-but-smaller-model-is-acceptable)
- [118: How does latency add up in an agent loop?](#118-how-does-latency-add-up-in-an-agent-loop)
- [119: How do you build a token-aware rate limiter?](#119-how-do-you-build-a-token-aware-rate-limiter)
- [120: How do you apply backpressure in a Node.js pipeline?](#120-how-do-you-apply-backpressure-in-a-nodejs-pipeline)
- [121: How would you design a batch pipeline for a million documents?](#121-how-would-you-design-a-batch-pipeline-for-a-million-documents)
- [122: What are the failure modes of a batch job?](#122-what-are-the-failure-modes-of-a-batch-job)
- [123: How do you choose between flex and standard processing?](#123-how-do-you-choose-between-flex-and-standard-processing)
- [124: What is the difference between shared and dedicated inference on Cerebras?](#124-what-is-the-difference-between-shared-and-dedicated-inference-on-cerebras)
- [125: How would you build a provider abstraction that supports Groq, Cerebras, and a GPU host?](#125-how-would-you-build-a-provider-abstraction-that-supports-groq-cerebras-and-a-gpu-host)
- [126: What are the main differences to plan for when moving between OpenAI-compatible providers?](#126-what-are-the-main-differences-to-plan-for-when-moving-between-openai-compatible-providers)
- [127: How do you guard against provider deprecations?](#127-how-do-you-guard-against-provider-deprecations)
- [128: What should you log for each model call?](#128-what-should-you-log-for-each-model-call)
- [129: How do you protect against key leakage in a Node.js service?](#129-how-do-you-protect-against-key-leakage-in-a-nodejs-service)
- [130: What should an engineering team check about the ownership of an inference provider?](#130-what-should-an-engineering-team-check-about-the-ownership-of-an-inference-provider)
- [131: What changed for Cerebras as a company in 2026?](#131-what-changed-for-cerebras-as-a-company-in-2026)
- [132: What does a public listing change for a Cerebras customer?](#132-what-does-a-public-listing-change-for-a-cerebras-customer)
- [133: Did SambaNova get acquired in 2025 or 2026?](#133-did-sambanova-get-acquired-in-2025-or-2026)
- [134: When would you pick a GPU-based host over a fast hardware provider?](#134-when-would-you-pick-a-gpu-based-host-over-a-fast-hardware-provider)
- [135: How do you budget latency for a voice assistant?](#135-how-do-you-budget-latency-for-a-voice-assistant)
- [136: How would you design a speech-to-text and LLM pipeline with Groq?](#136-how-would-you-design-a-speech-to-text-and-llm-pipeline-with-groq)
- [137: How do you handle timestamp alignment for chunked transcription?](#137-how-do-you-handle-timestamp-alignment-for-chunked-transcription)
- [138: How do you roll out a model change safely?](#138-how-do-you-roll-out-a-model-change-safely)
- [139: When is it better to run your own tool loop than to use a built-in agent system?](#139-when-is-it-better-to-run-your-own-tool-loop-than-to-use-a-built-in-agent-system)
- [140: How do parallel tool calls change the agent loop?](#140-how-do-parallel-tool-calls-change-the-agent-loop)
- [141: How do you enforce a token budget per user at the gateway?](#141-how-do-you-enforce-a-token-budget-per-user-at-the-gateway)
- [142: How do you prevent a retry storm across many app instances?](#142-how-do-you-prevent-a-retry-storm-across-many-app-instances)
- [143: Can you cache model responses, and when is it safe?](#143-can-you-cache-model-responses-and-when-is-it-safe)
- [144: Does the seed parameter guarantee repeatable output?](#144-does-the-seed-parameter-guarantee-repeatable-output)
- [145: How do you keep prompts repeatable across providers?](#145-how-do-you-keep-prompts-repeatable-across-providers)
- [146: Why does the Chat Completions API not keep state between requests?](#146-why-does-the-chat-completions-api-not-keep-state-between-requests)
- [147: How would you migrate an app from the OpenAI API to Groq?](#147-how-would-you-migrate-an-app-from-the-openai-api-to-groq)
- [148: Scenario: how would you design a chat feature that needs answers in under one second?](#148-scenario-how-would-you-design-a-chat-feature-that-needs-answers-in-under-one-second)
- [149: Scenario: a launch day produces a flood of 429 errors. What do you do?](#149-scenario-a-launch-day-produces-a-flood-of-429-errors-what-do-you-do)
- [150: Scenario: how would you choose and run a model for a nightly classification of 500,000 support tickets?](#150-scenario-how-would-you-choose-and-run-a-model-for-a-nightly-classification-of-500000-support-tickets)

---

# Easy Questions (1-50)

## 1: What is Groq?

Groq is a company that builds AI inference hardware and runs a cloud service, GroqCloud, that serves open-weight language models through an HTTP API. Its main selling point is speed. Groq measures its output in hundreds of tokens per second for many models, which is much faster than typical GPU-based hosting. Groq is a different company from Grok, the chatbot from xAI.

## 2: What is an LPU?

LPU stands for Language Processing Unit, the chip architecture Groq designed for inference. The LPU uses a deterministic, compiler-scheduled design with a large amount of on-chip SRAM, so weights and data are read with very predictable timing. Groq says this design lets it generate tokens quickly and with low variance in latency.

## 3: What is GroqCloud?

GroqCloud is Groq's hosted API platform. You get an API key from the Groq console, then send chat, audio, and batch requests to endpoints under `https://api.groq.com`. It is the service that most developers mean when they say they use Groq.

## 4: How do you install the Groq SDK for Node.js?

The official Node package is `groq-sdk`. You install it with npm and then import it in your code.

```bash
npm install groq-sdk
```

```javascript
import Groq from "groq-sdk";

const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });
```

## 5: Where does the Groq SDK read the API key from?

If you do not pass `apiKey` to the constructor, the SDK reads the `GROQ_API_KEY` environment variable. Keep the key on the server. Never put it in front-end code, because anyone can read it from the browser.

## 6: How do you send a first chat request to Groq in Node.js?

You call `groq.chat.completions.create` with a model ID and a list of messages. The reply text is in `choices[0].message.content`.

```javascript
import Groq from "groq-sdk";

const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });

const completion = await groq.chat.completions.create({
  model: "llama-3.3-70b-versatile",
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user", content: "Name three fast inference providers." },
  ],
});

console.log(completion.choices[0].message.content);
```

## 7: What does the model field expect in a Groq request?

The `model` field takes the exact model ID listed in the GroqCloud models page, such as `llama-3.3-70b-versatile`, `llama-3.1-8b-instant`, or `openai/gpt-oss-120b`. Some IDs include a provider prefix, like `openai/`. A typo or a retired ID returns an error, so keep model IDs in configuration, not hard-coded in many places.

## 8: What is Cerebras?

Cerebras Systems is a chip company that builds very large AI processors and sells access to them through Cerebras Inference, a hosted API. The company is known for its wafer-scale approach, where one chip is built from an entire silicon wafer instead of being cut into many small chips. In May 2026 Cerebras listed its shares on Nasdaq.

## 9: What is the Wafer-Scale Engine?

The Wafer-Scale Engine (WSE) is Cerebras's processor. Instead of cutting a silicon wafer into many separate chips, Cerebras uses one large chip across the whole wafer. This puts a lot of compute and on-chip memory close together, which avoids many of the slow data transfers between separate GPUs.

## 10: What is Cerebras Inference?

Cerebras Inference is the hosted service that runs open-weight models on Cerebras hardware. You reach it through an HTTP API at `https://api.cerebras.ai/v1`. It supports a shared service that many customers use, and a dedicated option for customers who need their own capacity.

## 11: How do you install and call the Cerebras SDK in Node.js?

The official Node package is `@cerebras/cerebras_cloud_sdk`. You install it with npm, pass your API key, and call the chat completions method. The SDK reads `CEREBRAS_API_KEY` from the environment when that variable is set.

```bash
npm install @cerebras/cerebras_cloud_sdk
```

```javascript
import Cerebras from "@cerebras/cerebras_cloud_sdk";

const cerebras = new Cerebras({ apiKey: process.env.CEREBRAS_API_KEY });

const completion = await cerebras.chat.completions.create({
  model: "gpt-oss-120b",
  messages: [{ role: "user", content: "Say hello in one short sentence." }],
});

console.log(completion.choices[0].message.content);
```

## 12: What is a token?

A token is a small piece of text that a language model reads or writes. A token is often a whole short word or part of a longer word. Providers bill and limit usage in tokens, and the speed of a model is usually reported in tokens per second.

## 13: What does tokens per second mean?

Tokens per second (TPS) is how many output tokens a model produces each second after it starts generating. A model that runs at several hundred tokens per second can finish a long answer in a few seconds. Speed numbers depend on the model, the prompt, the load on the service, and the tokenizer, so compare providers with the same prompt.

## 14: What is time to first token (TTFT)?

Time to first token is the delay between sending a request and receiving the first output token. It includes network time, queueing, and the work to process the prompt. Users notice TTFT most in chat and voice apps, because it is the wait before anything appears on the screen.

## 15: Why does fast inference matter for applications?

Fast inference lowers the time a user waits for an answer, and it makes agent loops practical. An agent that calls a model ten times in a row adds up each delay, so a faster model can turn a 30 second task into a 5 second one. Fast output also makes streamed text feel natural in chat and voice products.

## 16: What is a context window?

The context window is the maximum number of tokens a model can read in one request. It covers the system prompt, the messages, tool definitions, and the reply the model writes. Each model has its own limit, for example 131,072 tokens for `llama-3.3-70b-versatile` on GroqCloud.

## 17: What is the difference between system, user, and assistant messages?

The system message sets the rules and persona for the model. The user message is the request from the person or app. The assistant message is a reply the model gave earlier, which you send back to keep the conversation going. Tool results use a separate `tool` role.

## 18: How do you limit the length of a reply?

You set a maximum output size with the `max_completion_tokens` field in the request. If the model reaches that limit, the response has a `finish_reason` of `length` and the text may end mid-sentence. Set the limit high enough for the answer you expect.

## 19: What is the OpenAI-compatible base URL for Groq?

GroqCloud exposes an OpenAI-compatible endpoint at `https://api.groq.com/openai/v1`. Any client that accepts a custom base URL and an API key can call Groq with that URL, so you do not always need the Groq SDK.

## 20: What is the base URL for Cerebras?

The Cerebras Inference API lives at `https://api.cerebras.ai/v1`. It is designed to be mostly compatible with the OpenAI client libraries, so the same base URL works with the OpenAI SDK.

## 21: How do you use the OpenAI Node.js package with Groq?

Install the `openai` package, set the base URL to the Groq endpoint, and pass your Groq key. The request shape is the same as the OpenAI chat completions call.

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.groq.com/openai/v1",
  apiKey: process.env.GROQ_API_KEY,
});

const completion = await client.chat.completions.create({
  model: "llama-3.1-8b-instant",
  messages: [{ role: "user", content: "What is a token?" }],
});

console.log(completion.choices[0].message.content);
```

## 22: How do you use the OpenAI Node.js package with Cerebras?

Set `baseURL` to `https://api.cerebras.ai/v1` and pass the key from `CEREBRAS_API_KEY`. Model IDs come from the Cerebras models overview page.

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.cerebras.ai/v1",
  apiKey: process.env.CEREBRAS_API_KEY,
});

const completion = await client.chat.completions.create({
  model: "gpt-oss-120b",
  messages: [{ role: "user", content: "Give me one fact about wafers." }],
});

console.log(completion.choices[0].message.content);
```

## 23: What do temperature and top_p control?

Temperature controls how random the sampling is. A value near 0 gives more repeatable answers, and a higher value gives more varied text. The `top_p` parameter limits sampling to the smallest set of tokens whose probabilities add up to that value. Change one of them at a time when you tune output.

## 24: What is a rate limit?

A rate limit is a cap on how much you can send in a period. Providers limit requests per minute, requests per day, tokens per minute, and tokens per day. When you cross a limit, the API returns an error instead of a reply.

## 25: What HTTP status does a rate limit error use?

A rate limit error uses HTTP status `429 Too Many Requests`. When Groq sends a `retry-after` header, it gives the number of seconds to wait before you try again. The header is only sent when you hit a limit.

## 26: Which rate limit headers does Groq return?

Groq returns `x-ratelimit-limit-requests`, `x-ratelimit-remaining-requests`, `x-ratelimit-reset-requests`, and the matching `tokens` headers. The request headers relate to the daily request limit, and the token headers relate to the per-minute token limit. Your app can read them to slow down before it hits a 429.

## 27: What is Groq's speech-to-text model?

Groq hosts Whisper models for transcription. The main choices are `whisper-large-v3-turbo` and `whisper-large-v3`. The turbo model is the faster choice when speed matters more than the last bit of accuracy.

## 28: How do you transcribe an audio file with Groq in Node.js?

Open the file as a stream and call the audio transcriptions method with a Whisper model ID. The SDK sends the file as multipart form data.

```javascript
import fs from "node:fs";
import Groq from "groq-sdk";

const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });

const transcription = await groq.audio.transcriptions.create({
  file: fs.createReadStream("meeting.mp3"),
  model: "whisper-large-v3-turbo",
  response_format: "verbose_json",
});

console.log(transcription.text);
```

## 29: What is the file size limit for Groq transcription?

The docs list a 25 MB limit on the free tier and a 100 MB limit on the developer tier. For a file above the limit you can pass a public URL instead of uploading the file, or split the audio into smaller parts. Check the speech-to-text page for the current numbers.

## 30: What is tool use, also called function calling?

Tool use lets the model ask your code to run a function. You describe each function with a name, a description, and a JSON Schema for its parameters. The model returns a `tool_calls` entry with the arguments, and your code runs the function and sends the result back in a `tool` message.

## 31: What is JSON mode?

JSON mode asks the model to return valid JSON. On Groq you set `response_format` to `{ type: "json_object" }`. This only guarantees valid JSON syntax, not a particular shape, so you still need to describe the fields in the prompt.

## 32: What is structured output with a JSON schema?

Structured output means you give the model a JSON Schema and the reply follows that schema. On Groq, you set `response_format` to `json_schema` and pass the schema. Some models support strict enforcement, while others only support JSON object mode.

## 33: What does finish_reason tell you?

The `finish_reason` field explains why the model stopped. The value `stop` means it finished naturally. The value `length` means it hit the output limit, and `tool_calls` means it wants you to run a tool. Check it before you trust a reply.

## 34: How do you read token usage from a response?

The response has a `usage` object with `prompt_tokens`, `completion_tokens`, and `total_tokens`. Log these numbers so you can track cost and find prompts that grow too large.

## 35: What is the difference between prompt and completion tokens?

Prompt tokens are the tokens you send, including the system prompt, the history, and tool definitions. Completion tokens are the tokens the model writes. Providers often price the two differently, and long prompts can fill the context window even when the answer is short.

## 36: What is streaming in a chat API?

Streaming sends the reply in small chunks as the model writes it, instead of waiting for the full answer. You set `stream: true` and read the chunks as they arrive. Streaming makes the first words visible sooner, which improves perceived speed.

## 37: How do you stream a reply from Groq in Node.js?

Set `stream: true` and loop over the returned object with `for await`. Each chunk carries a small piece of text in `choices[0].delta.content`.

```javascript
import Groq from "groq-sdk";

const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });

const stream = await groq.chat.completions.create({
  model: "llama-3.3-70b-versatile",
  messages: [{ role: "user", content: "Write a haiku about chips." }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

## 38: What is the free tier on GroqCloud?

GroqCloud offers a free tier with lower limits, and a paid developer tier with higher limits, plus batch and flex processing. The exact numbers change, so you should check your limits page in the console. Do not design production capacity around free tier numbers.

## 39: What is a model ID in the OpenAI-compatible format?

It is the string that names the model in the `model` field. Groq and Cerebras use IDs such as `llama-3.3-70b-versatile` or `gpt-oss-120b`. Some providers add a prefix, such as `openai/gpt-oss-120b` on Groq, so copy the ID exactly from the provider page.

## 40: What is the stop parameter?

The `stop` parameter is a string or list of strings. When the model writes one of them, generation ends. It is useful for stopping at a delimiter, but it does not change what the model thinks, only where the output is cut.

## 41: What does the role named tool mean?

A message with the `tool` role carries the output of a function call back to the model. It must include the `tool_call_id` that matches the earlier tool call. Without that match, the request fails.

## 42: What is an open-weight model?

An open-weight model publishes its trained weights so anyone can download and run it. Many models hosted on Groq and Cerebras are open-weight, such as Llama and gpt-oss variants. Being open-weight does not always mean the license allows every use, so read the model license.

## 43: What is Llama?

Llama is a family of open-weight language models from Meta. Groq hosts several Llama models, including `llama-3.3-70b-versatile` and `llama-3.1-8b-instant`. The smaller models are cheaper and faster, while the 70B model is stronger on harder tasks.

## 44: What is gpt-oss?

gpt-oss is an open-weight model family from OpenAI. Both Groq and Cerebras host variants, such as `openai/gpt-oss-120b` on Groq and `gpt-oss-120b` on Cerebras. Model IDs differ by provider, so check each provider's list.

## 45: What is quantization?

Quantization stores model weights with fewer bits, such as 8-bit or 4-bit numbers instead of 16-bit. This reduces memory use and can speed up inference, but it can also lower answer quality. Providers do not always state the precision they serve, so ask or test the output.

## 46: What is SambaNova?

SambaNova is a company that builds its own AI chips, and it runs SambaCloud, a hosted token API for open models. It is another fast inference provider, next to Groq and Cerebras. Its hardware uses a dataflow design rather than the LPU or wafer-scale approach.

## 47: What is an inference provider?

An inference provider runs a trained model and answers API requests for it. Some providers, such as Groq and Cerebras, run their own hardware. Others rent GPUs from cloud platforms. Inference providers usually charge per token.

## 48: How do you send the API key in a request with fetch?

Send it in the `Authorization` header as a bearer token. This is the same pattern that the SDKs use for you.

```javascript
const response = await fetch(
  "https://api.groq.com/openai/v1/chat/completions",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.GROQ_API_KEY}`,
    },
    body: JSON.stringify({
      model: "llama-3.1-8b-instant",
      messages: [{ role: "user", content: "Hi" }],
    }),
  },
);

const data = await response.json();
console.log(data.choices[0].message.content);
```

## 49: What happens if you send an invalid model ID?

The API returns an error, usually with a 400 or 404 status and a message that names the model. Your code should log the error and fall back or fail clearly. Retired models also return errors, so check deprecation notices.

## 50: Why should you not call a fast inference API from the browser?

A browser can read every header and request body, so the API key would be exposed to any visitor. Call the provider from your server, add your own authentication and rate limits, and return only the result to the browser.

# Moderate Questions (51-100)

## 51: How do you stream a reply and measure time to first token in Node.js?

Record the start time before the request, then record the time when the first chunk with text arrives. Subtract the two to get TTFT. Use `performance.now()` for millisecond precision.

```javascript
import Groq from "groq-sdk";

const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });

async function measure(prompt) {
  const start = performance.now();
  let firstTokenMs = null;
  let chunks = 0;

  const stream = await groq.chat.completions.create({
    model: "llama-3.3-70b-versatile",
    messages: [{ role: "user", content: prompt }],
    stream: true,
  });

  for await (const chunk of stream) {
    const text = chunk.choices[0]?.delta?.content;
    if (text) {
      if (firstTokenMs === null) firstTokenMs = performance.now() - start;
      chunks += 1;
    }
  }

  return { ttftMs: firstTokenMs, totalMs: performance.now() - start, chunks };
}
```

## 52: How do you calculate tokens per second from a response?

Divide the completion token count from `usage` by the time spent generating. Generation time is the total time minus TTFT, because TTFT covers the prompt work. Use the provider's token count, not a guess from character length.

## 53: How do you run a tool calling loop with Groq in Node.js?

Send the tool definitions with the first request. If the reply contains `tool_calls`, run each function, add the assistant message and one `tool` message per call, then send the conversation again until the model replies with text.

```javascript
import Groq from "groq-sdk";

const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });

const tools = [
  {
    type: "function",
    function: {
      name: "get_weather",
      description: "Get the current weather for a city",
      parameters: {
        type: "object",
        properties: { city: { type: "string" } },
        required: ["city"],
      },
    },
  },
];

const localFunctions = {
  get_weather: async ({ city }) => ({ city, tempC: 21 }),
};

export async function ask(userText) {
  const messages = [{ role: "user", content: userText }];

  for (let step = 0; step < 5; step++) {
    const res = await groq.chat.completions.create({
      model: "llama-3.3-70b-versatile",
      messages,
      tools,
    });

    const message = res.choices[0].message;
    messages.push(message);

    if (!message.tool_calls?.length) return message.content;

    for (const call of message.tool_calls) {
      const args = JSON.parse(call.function.arguments);
      const result = await localFunctions[call.function.name](args);
      messages.push({
        role: "tool",
        tool_call_id: call.id,
        content: JSON.stringify(result),
      });
    }
  }

  throw new Error("Tool loop did not finish in 5 steps");
}
```

## 54: How do you validate tool call arguments before running a function?

Never trust the model's arguments. Parse the JSON inside a try block, then check each field with a schema validator such as Zod or Ajv before you run the function. Return a clear error message as the tool result when validation fails, so the model can try again.

## 55: How do you request strict structured output with Groq?

Set `response_format` to `json_schema` with a name, `strict: true`, and your schema. Then parse `message.content`. The schema must mark every property as required and set `additionalProperties` to `false` on each object.

```javascript
import Groq from "groq-sdk";

const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });

const res = await groq.chat.completions.create({
  model: "openai/gpt-oss-20b",
  messages: [
    { role: "system", content: "Extract the product details from the text." },
    {
      role: "user",
      content: "The Acme kettle costs 39 dollars and has 1.7 L capacity.",
    },
  ],
  response_format: {
    type: "json_schema",
    json_schema: {
      name: "product",
      strict: true,
      schema: {
        type: "object",
        properties: {
          name: { type: "string" },
          priceUsd: { type: "number" },
          capacityLitres: { type: "number" },
        },
        required: ["name", "priceUsd", "capacityLitres"],
        additionalProperties: false,
      },
    },
  },
});

const product = JSON.parse(res.choices[0].message.content || "{}");
console.log(product);
```

## 56: What is the difference between json_object and json_schema?

`json_object` returns valid JSON but does not enforce a shape, so you must describe the fields in the prompt and handle missing keys. `json_schema` gives the model a schema to follow, and with strict mode the output is constrained to match it. Use `json_schema` when your code depends on exact fields.

## 57: Why does strict mode require every field to be required?

Strict mode uses constrained decoding, which only allows tokens that keep the output valid for the schema. To keep the grammar simple and predictable, the provider expects every property to appear in `required`. Optional fields are modeled as a union with `null`.

## 58: What happens with json_schema when strict is false?

Strict false is best-effort. The model is still guided toward the schema, but the reply can miss fields or break the schema, and the API can return a 400 error. Use it when you need optional fields and you can handle failures.

## 59: Which Groq models support structured output with a JSON schema?

Per the Groq structured outputs page, the gpt-oss models (`openai/gpt-oss-20b` and `openai/gpt-oss-120b`) support `json_schema` with strict enforcement. Most other models only support `json_object`. Check the page before you pick a model, because the list changes.

## 60: How do you call the Groq Batch API in Node.js?

You first upload a JSONL file with `purpose: "batch"`, then create a batch that points at the uploaded file ID. The batch runs in the background and you poll it for status.

```javascript
import fs from "node:fs";
import Groq from "groq-sdk";

const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });

const file = await groq.files.create({
  purpose: "batch",
  file: fs.createReadStream("requests.jsonl"),
});

const batch = await groq.batches.create({
  input_file_id: file.id,
  endpoint: "/v1/chat/completions",
  completion_window: "24h",
});

console.log(batch.id, batch.status);
```

## 61: What does a batch input file look like?

Each line in the JSONL file is one request with a `custom_id`, a `method` set to `POST`, a `url` that matches the batch endpoint, and a `body` with the normal request fields. The `custom_id` lets you match each result to its input, so make it unique per line.

```json
{"custom_id": "doc-001", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "llama-3.1-8b-instant", "messages": [{"role": "user", "content": "Label this ticket: login fails"}]}}
{"custom_id": "doc-002", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "llama-3.1-8b-instant", "messages": [{"role": "user", "content": "Label this ticket: invoice is wrong"}]}}
```

## 62: What are the limits on a Groq batch input file?

The Files API accepts up to 50,000 lines and 200 MB per file, according to the batch docs. Split larger workloads into several files and create one batch per file. Check the batch page for the current limits before you size a job.

## 63: Which endpoints does the Groq Batch API support?

The docs list chat completions (`/v1/chat/completions`), audio transcriptions (`/v1/audio/transcriptions`), and audio translations (`/v1/audio/translations`). Each request line must use one of these URLs.

## 64: What is the completion window in a Groq batch?

The completion window is how long the batch may take to finish. You can set `24h` or `7d`. Groq recommends the longer window when the system is busy, because a longer window lowers the chance that the batch expires before it runs.

## 65: What are the cost and rate limit benefits of the Groq Batch API?

The docs say batch jobs cost 50 percent less than the same synchronous requests. Batch work also does not count against your standard rate limits. This makes batch a good fit for bulk classification, summarization, and evaluation jobs that do not need an instant answer.

## 66: How do you check a Groq batch and read its results?

Poll the batch with `groq.batches.retrieve` until its status is final. When it completes, download the output file from the Files API and parse each line. Match results to inputs with `custom_id`, and handle any error file as well, since some requests can fail on their own.

## 67: What is Groq's Flex Processing?

Flex Processing is a service tier on GroqCloud that trades speed for cost. It is listed under service tiers in the docs, and it is meant for work that can tolerate variable latency. Check the service tiers page for the exact parameter value and the current limits before you use it.

## 68: How do you choose between batch and synchronous calls?

Use synchronous calls when a user waits for the answer. Use batch when the work is large, not urgent, and can finish within hours. A common mix is synchronous calls for the user path and batch for nightly reprocessing.

## 69: How do you handle 429 responses with backoff in Node.js?

Catch the error, read the `retry-after` header if it exists, and wait that many seconds. If the header is missing, use exponential backoff with jitter. Stop after a few tries and surface the error.

```javascript
import Groq from "groq-sdk";

const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

export async function completeWithRetry(params, maxAttempts = 4) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await groq.chat.completions.create(params);
    } catch (err) {
      const retryable = err.status === 429 || err.status >= 500;
      if (!retryable || attempt >= maxAttempts) throw err;

      const headerSeconds = Number(err.headers?.["retry-after"]);
      const backoffMs = Math.min(2 ** attempt * 500, 8000);
      const jitterMs = Math.random() * 250;
      await sleep(
        headerSeconds > 0 ? headerSeconds * 1000 : backoffMs + jitterMs,
      );
    }
  }
}
```

## 70: Why is a retry loop without jitter risky?

Without jitter, many clients that failed together wait the same amount of time and retry together. That creates a spike that triggers another round of 429 errors. Random jitter spreads the retries over time.

## 71: How do you keep an app under a tokens per minute limit?

Estimate the tokens for each request, track the tokens used in a sliding window, and delay new requests when the total is near the limit. Use the `x-ratelimit-remaining-tokens` header as a check on your own count. Keep the max output size small so one request cannot use the whole budget.

## 72: What is a concurrency limit and why do you need one in Node.js?

A concurrency limit caps how many requests run at the same time. Without it, a burst of work can trigger 429 errors within a second. A small semaphore keeps the number of in-flight requests fixed.

```javascript
export function createLimiter(maxConcurrent) {
  let active = 0;
  const queue = [];

  const next = () => {
    if (active >= maxConcurrent || queue.length === 0) return;
    active += 1;
    const { task, resolve, reject } = queue.shift();
    task()
      .then(resolve, reject)
      .finally(() => {
        active -= 1;
        next();
      });
  };

  return (task) =>
    new Promise((resolve, reject) => {
      queue.push({ task, resolve, reject });
      next();
    });
}
```

## 73: How do you transcribe a long audio file in pieces?

Split the audio into chunks under the size limit, transcribe each chunk, then join the text in order. Keep a small overlap between chunks so words at the cut are not lost. If you need timestamps, use `verbose_json` and offset each chunk's timestamps by its start time.

## 74: What does verbose_json return for transcription?

It returns extra metadata, such as the detected language, the duration, and segments with start and end times. Use it when you need subtitles or time-aligned text. The plain `json` format returns only the text.

## 75: What is the translations endpoint for audio?

The audio translations endpoint takes speech in one language and returns English text. It is a separate endpoint from transcription, and the batch docs list it as a supported target. Choose transcription when the output should be in the source language.

## 76: How do you call Cerebras with the Cerebras SDK for a streaming reply?

Set `stream: true` and loop over the returned stream. The Cerebras API is mostly OpenAI compatible, so the chunk shape matches the OpenAI stream format.

```javascript
import Cerebras from "@cerebras/cerebras_cloud_sdk";

const cerebras = new Cerebras({ apiKey: process.env.CEREBRAS_API_KEY });

const stream = await cerebras.chat.completions.create({
  model: "gpt-oss-120b",
  messages: [
    { role: "user", content: "Explain wafer-scale chips in two sentences." },
  ],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices?.[0]?.delta?.content ?? "");
}
```

## 77: Which OpenAI features does Cerebras not support?

The compatibility page lists several limits. The `n` parameter only accepts 1. `service_tier` is not available on the shared service for the developer tier. External HTTPS image URLs are not supported, so send images as base64 data URIs. Check the page before you port code, because some limits depend on the model.

## 78: Why should you not combine tools and response_format on Cerebras gpt-oss?

The Cerebras docs say `gpt-oss-120b` rejects requests that include both `tools` and `response_format`. Pick one per request. If you need both, run a tool-calling request first, then a separate request with `response_format` on the final result.

## 79: How do you pass Cerebras-specific parameters through the OpenAI Node.js client?

The Node client has no `extra_body` option like the Python client. Add the extra field to the request object directly, for example `reasoning_format`, and check the provider docs for the exact names. Test each field against the live API, since typed clients may reject unknown keys in TypeScript.

## 80: How do you set reasoning effort on gpt-oss models?

`reasoning_effort` is a standard field in the Cerebras compatibility layer, so it does not need a wrapper. Lower effort gives faster and cheaper replies, and higher effort can improve answers on hard reasoning tasks. Test your prompts at each level before you pick one.

## 81: How do you build a simple fallback between Groq and Cerebras?

Keep a list of providers in order. Try the first one, and if it fails with a retryable error, move to the next. Both providers accept the same OpenAI-style request, so the only changes are the base URL, the key, and the model ID.

```javascript
import OpenAI from "openai";

const providers = [
  {
    name: "groq",
    client: new OpenAI({
      baseURL: "https://api.groq.com/openai/v1",
      apiKey: process.env.GROQ_API_KEY,
    }),
    model: "llama-3.3-70b-versatile",
  },
  {
    name: "cerebras",
    client: new OpenAI({
      baseURL: "https://api.cerebras.ai/v1",
      apiKey: process.env.CEREBRAS_API_KEY,
    }),
    model: "gpt-oss-120b",
  },
];

export async function completeWithFallback(messages) {
  let lastError;
  for (const provider of providers) {
    try {
      const res = await provider.client.chat.completions.create({
        model: provider.model,
        messages,
      });
      return { provider: provider.name, text: res.choices[0].message.content };
    } catch (err) {
      lastError = err;
      console.warn(`${provider.name} failed with status ${err.status}`);
    }
  }
  throw lastError;
}
```

## 82: Which errors should trigger a fallback?

Fall back on 429, on 5xx responses, and on network timeouts, because another provider may still be healthy. Do not fall back on 400 errors caused by bad input, since the same input will fail on every provider. Log the provider and status so you can see which failures happened.

## 83: How do you keep fallback replies consistent across providers?

Models differ, so answers will not match exactly even with the same prompt. Keep the system prompt and output schema the same, set a low temperature for tasks that need consistent output, and run your evaluation set against each provider. Store which provider answered so you can debug differences later.

## 84: How do you choose a model for a latency-sensitive chatbot?

Start with the smallest model that meets your quality bar on your own test set. Measure TTFT and tokens per second from your server, not from the provider's marketing page. Then compare quality and cost for the top two candidates before you commit.

## 85: What should you do when the prompt is close to the context limit?

Count the tokens before you send the request, and trim the oldest messages or summarize them. Reserve room for the reply by setting `max_completion_tokens`. Keep long documents in retrieval rather than pasting the whole text each time.

## 86: How do you estimate token counts in Node.js?

Exact counts depend on each model's tokenizer, so a local tokenizer is only an estimate. A common rough rule is about four characters per token for English text. Use the `usage` values from real responses to calibrate your estimate over time.

## 87: What is prompt caching and does it affect rate limits?

Some providers reuse the work for a repeated prompt prefix, which lowers latency and cost. The Groq rate limit docs say cached tokens do not count toward the rate limits. Put stable content such as the system prompt at the start of the message list to make prefix reuse more likely.

## 88: How do you handle a finish_reason of length in an app?

Treat the reply as incomplete. You can ask the model to continue with the previous text as an assistant message, or raise `max_completion_tokens` for the next try. Do not save a truncated answer as if it were complete, especially when it is JSON.

## 89: How do you parse model output that should be JSON but may not be?

Wrap `JSON.parse` in a try block, and validate the result with a schema library. If parsing fails, retry once with the error message in the prompt, then fall back to a safe default. Strict structured output reduces these failures, but it does not remove the need for checks.

## 90: How do you keep API keys safe in a Node.js backend?

Store keys in environment variables or a secret manager, and never commit them to git. Use separate keys for development and production so you can revoke one without breaking the other. Log only the last few characters of a key if you need to identify it.

## 91: How do you test code that calls Groq without making real requests?

Inject the client into your function and pass a fake object in tests. The fake returns a fixed response shape, so you can test parsing, retry, and fallback logic. Run a small set of real calls in a separate integration suite.

## 92: How do you handle a retired model in production?

Read the model ID from configuration, not from code, so you can switch it without a deploy. Watch the provider's deprecation notices and add a health check that calls the model once a day. Keep a second model ready in your fallback list.

## 93: What happened to the Groq compound models?

The Groq docs say `groq/compound` and `groq/compound-mini` were deprecated, and both were scheduled to be decommissioned on September 21, 2026. Requests to those IDs now return errors. The docs do not recommend a direct replacement, so apps that used the built-in tools need their own tool loop with a search API or code runner.

## 94: How do you migrate a Groq compound workload to your own tools?

Define a web search or code execution function with the search API you choose, then run the tool loop shown earlier. Test the tool results against the same questions you used with compound. Expect differences in latency, because your loop now makes the tool calls itself.

## 95: How do you stream a reply from a Node.js server to a browser?

Use server-sent events or a chunked response. Read the provider stream on the server, and write each text chunk to the response as it arrives. Close the provider stream when the client disconnects so you stop paying for tokens nobody reads.

## 96: How do you stop a streaming request when the user leaves?

Listen for the `close` event on the response object in Node.js. When the client has gone, call `break` or `return` inside the `for await` loop, which ends the provider stream. This releases the connection and stops further token generation.

## 97: How do you choose between gpt-oss-20b and gpt-oss-120b on Groq?

Pick the 20B model for simple classification, extraction, and short answers, where speed and cost matter most. Pick the 120B model when the task needs more reasoning or better writing. Run both on your own evaluation set and decide from the results.

## 98: How do you compare two providers fairly on speed?

Use the same prompts, the same model family, the same output length, and the same time of day. Run many requests, not one, and report the median and the 95th percentile for TTFT and tokens per second. Note the region of your server, since network time affects TTFT.

## 99: How do you run a load test against a fast inference API?

Ramp up the number of concurrent requests slowly, and watch the 429 rate and latency. Stop at the point where errors rise, and set your production concurrency below that level. Use a test key with its own limits, and check the provider's terms before you run a load test.

## 100: What does a good Groq integration checklist include?

Keep the key on the server, set the model ID in config, add retry with jitter and a concurrency limit, and read the usage fields for logging. Use structured output with validation for data, log `finish_reason`, and set a fallback provider. Track deprecations and run an evaluation set before any model change.

# Advanced Questions (101-150)

## 101: Why is token generation fast on the LPU design?

Groq's design keeps weights in on-chip SRAM and uses a compiler that schedules every operation ahead of time. This avoids many of the cache misses and dynamic scheduling steps that slow down GPUs during decoding. Groq's public material presents this as the reason for its low and steady latency, so treat it as the vendor's explanation and verify with your own measurements.

## 102: Why is decoding usually limited by memory bandwidth?

Each new token needs the model weights to be read again, and the arithmetic per weight is small. The chip spends most of its time moving data, not computing. Faster memory bandwidth, or keeping weights closer to the compute, raises tokens per second more than adding raw compute does.

## 103: What is the trade-off of wafer-scale memory?

On-chip memory and compute are fast, but the amount of memory per wafer is limited compared with large GPU clusters. A model or context that does not fit in the available memory has to be split across devices, which adds communication. Cerebras and Groq both work around this with multi-chip systems, so the fit of a model to the hardware matters for latency and cost.

## 104: How does batch size affect throughput and latency?

Larger batches share the weight reads across many requests, so total throughput goes up. Each request, however, can slow down because it waits for the batch. Fast providers tune this for interactive use, so the speed you see as one user may not match the throughput they give a large batch job.

## 105: How does context length affect memory use?

The key-value cache grows with the number of tokens in the context and the number of layers and heads. A 131k token context needs much more cache memory than a 4k context, which affects how many requests fit on the hardware at once. Long contexts also raise prefill time, so TTFT grows with the prompt size.

## 106: What is prefill and why does it matter for TTFT?

Prefill is the step where the model reads the whole prompt and builds the key-value cache before it writes the first token. Its cost grows with prompt length, so a long system prompt or large retrieved context makes TTFT worse even on fast hardware. Trim unused context to cut that delay.

## 107: What is speculative decoding?

Speculative decoding uses a small draft model to guess several tokens, then the main model checks them in one pass. Accepted guesses save time. Whether a given provider uses it is an internal detail, so you should ask or measure rather than assume.

## 108: How would you design a fallback router with a circuit breaker?

Track the error rate and latency for each provider over a short window. When a provider crosses a threshold, open the circuit and skip it for a cool-down period, then send a few probe requests before you close it again. Log each state change so on-call engineers can see why traffic moved.

## 109: What is the risk of retrying a non-streamed request after a timeout?

The first request may still complete on the provider side, so a retry can cause a second charge and a second side effect if your app calls tools that write data. Make tool actions idempotent with an idempotency key stored in your database. Read-only calls are safer to retry.

## 110: How do you handle a stream that fails halfway through?

Keep the text you already sent and mark the reply as incomplete. Retrying from scratch can show the user a different answer, so decide whether to resume with a continuation prompt or ask the user to try again. Log the partial length and the error for debugging.

## 111: How portable is structured output across providers?

The JSON Schema support differs by provider and model. Strict mode rules, supported keywords, and the `$ref` handling can vary, so a schema that works on one provider may fail on another. Keep a small schema subset for portable workloads and test each provider with the same schema.

## 112: How do you defend against prompt injection in a tool-using agent?

Treat any text from web pages, files, or tool results as untrusted data. Keep the system prompt separate, limit which tools the model can call, and require user confirmation for actions with side effects. Validate every tool argument on your side, because the model can be steered by injected text.

## 113: What data retention and privacy questions should you ask a fast inference provider?

Ask whether prompts and outputs are stored, for how long, and whether they train future models. Ask about the region where requests are processed, and whether you can get a data processing agreement. Read the current terms, since policies change and this file cannot guarantee them.

## 114: How do you benchmark TTFT and throughput correctly?

Warm up the connection first, then run many requests with a fixed prompt set and a fixed output length. Report percentiles, not averages, and record the region, time, and model ID. Count tokens with the provider's `usage` values, because tokenizer differences make character counts misleading.

## 115: Why can tokens per second comparisons across providers mislead?

Providers use different tokenizers, so the same text can produce a different number of tokens. A model may also stop early on one provider and generate more on another. Compare wall-clock time for the same task and the same quality target, not just the raw tokens per second.

## 116: How does quantization affect a benchmark?

A quantized model can run faster and use less memory, but the output may differ from the full-precision model. A speed win on a quantized model does not mean the same quality. Run your evaluation set on each variant, and record the precision if the provider states it.

## 117: How do you decide if a faster but smaller model is acceptable?

Build a task-specific evaluation set with expected outputs or grading rules. Compare the smaller model against the current one on accuracy, format errors, and refusal rate. Accept the switch only when the drop is small and the cost or latency gain is clear.

## 118: How does latency add up in an agent loop?

Each model call adds network time, TTFT, and generation time, and each tool call adds its own latency. An agent that makes eight calls can spend most of its time waiting on serial steps. Run independent tool calls in parallel and cut unnecessary steps to reduce the total time.

## 119: How do you build a token-aware rate limiter?

Use two budgets, one for requests per minute and one for tokens per minute. Before each call, estimate the tokens for the request, reserve them from the token budget, and send the request only when both budgets allow it. Update the budget with the real `usage` values after the response returns.

## 120: How do you apply backpressure in a Node.js pipeline?

When the output to the client is slower than the model stream, pause reading from the provider. In Node.js, check the return value of `res.write` and wait for the `drain` event before you read the next chunk. This keeps memory use flat for long replies.

## 121: How would you design a batch pipeline for a million documents?

Split the documents into files under the line and size limits, and give each line a stable `custom_id`. Store every request and its status in a database, then create one batch per file and poll them. Merge results by `custom_id`, retry only the failed lines in a new batch, and report the counts for each stage.

## 122: What are the failure modes of a batch job?

A batch can expire before it runs, some lines can fail while others succeed, and output order is not guaranteed. A bad line can also break a file-level validation. Design the pipeline to accept partial results and to rerun only failed items.

## 123: How do you choose between flex and standard processing?

Flex suits background work where delay is acceptable and the cost savings matter, such as enrichment or evaluation runs. Standard processing suits anything a user waits for. Measure the queueing delay under your own traffic before you promise a deadline to anyone.

## 124: What is the difference between shared and dedicated inference on Cerebras?

Shared inference runs your requests on a pool that many customers use, so limits and queueing depend on overall load. Dedicated inference gives you a deployed endpoint with capacity you reserve, and the model field takes that endpoint ID. Dedicated capacity makes latency more predictable, but it costs more and needs planning.

## 125: How would you build a provider abstraction that supports Groq, Cerebras, and a GPU host?

Define one internal request and response type, then write one adapter per provider that converts to and from its API. Keep the provider-specific options in the adapter, such as Cerebras `reasoning_effort` or Groq's batch flags. Test each adapter with the same contract tests so differences show up early.

## 126: What are the main differences to plan for when moving between OpenAI-compatible providers?

Model IDs, rate limits, supported parameters, structured output rules, tool use edge cases, and error shapes can all differ. Some fields are ignored, while others return 400 errors. Keep a compatibility table in your repo and run a contract test suite whenever you switch.

## 127: How do you guard against provider deprecations?

Put model IDs in a registry with an owner, an expected replacement, and a review date. Run a daily smoke test that calls each active model with a small prompt, and alert on errors. The compound model retirement in 2026 is a good example of why this matters.

## 128: What should you log for each model call?

Log the provider, model ID, request ID, latency, TTFT for streams, token counts, finish reason, retry count, and error type. Do not log the full prompt or output unless you have a privacy review, because they can contain personal data. Use these logs to spot cost spikes and quality changes.

## 129: How do you protect against key leakage in a Node.js service?

Use separate keys per environment and rotate them on a schedule. Keep keys in a secret manager, restrict who can read them, and scan the repo and logs for accidental leaks. If a key leaks, revoke it in the provider console first, then update the service.

## 130: What should an engineering team check about the ownership of an inference provider?

Check who owns the company and whether any licensing or acquisition deal affects the product. In December 2025, Groq and Nvidia announced a non-exclusive licensing agreement for Groq's inference technology. Groq said it stays a separate company, that GroqCloud keeps running, and that Simon Edwards became CEO, while founder Jonathan Ross and others joined Nvidia. Antitrust review and staff moves are risks, so review the terms, the status page, and the roadmap before you commit.

## 131: What changed for Cerebras as a company in 2026?

Cerebras raised a private round in February 2026 and signed a large capacity deal with OpenAI that was widely reported in early 2026. The company then listed on Nasdaq in May 2026 under the ticker CBRS. Public reporting disagrees on the size of the round and the valuation, so check the company's SEC filings for exact numbers.

## 132: What does a public listing change for a Cerebras customer?

A public company must publish filings and disclose major customers and risks, so you can read its customer concentration and revenue details. Its product roadmap and pricing can shift with market pressure. Watch the filings and the status page, and keep a second provider ready in case of an outage or a change in terms.

## 133: Did SambaNova get acquired in 2025 or 2026?

Reports in late 2025 and early 2026 described talks with Intel about an acquisition. Public sources later said those talks stalled, and SambaNova raised new funding and kept operating as an independent company. Check the current status before you make a vendor decision, because deal news changes quickly.

## 134: When would you pick a GPU-based host over a fast hardware provider?

Pick a GPU host when you need a model that the fast providers do not offer, a custom fine-tune, or private deployment in your own cloud. GPU hosts also suit very large batch workloads where per-token cost matters more than latency. Fast hardware providers are a better fit for interactive, latency-bound features.

## 135: How do you budget latency for a voice assistant?

Split the budget across speech-to-text, the model's TTFT, the first sentence of generated text, text-to-speech, and network time. Start speaking as soon as the first sentence is ready instead of waiting for the full reply. Measure each stage on the server and in the client, since the slowest stage sets the user's experience.

## 136: How would you design a speech-to-text and LLM pipeline with Groq?

Stream microphone audio in short segments, transcribe each segment with a Whisper model, and send the transcript to the chat model with the conversation history. Stream the reply and send it to a text-to-speech service as sentences finish. Handle barge-in by cancelling the stream when the user starts talking.

## 137: How do you handle timestamp alignment for chunked transcription?

Use `verbose_json` for each chunk, then add the chunk's start offset to each segment's start and end times. Check the overlap region and remove duplicate words that appear in two chunks. Verify the timestamps against a known file, because small drift adds up over long recordings.

## 138: How do you roll out a model change safely?

Use a canary: send a small percentage of traffic to the new model, compare the evaluation metrics and error rates with the old model, and widen the rollout only if the results hold. Keep the old model ID in config so you can roll back with a config change. Log the model ID on every request so you can split the metrics.

## 139: When is it better to run your own tool loop than to use a built-in agent system?

Your own loop gives you control over tools, retries, permissions, and logs, which matters for production systems with side effects. A built-in agent system can be quicker to start, but you have less visibility into each step. Since the compound systems on Groq were retired, many teams now choose their own loop.

## 140: How do parallel tool calls change the agent loop?

The model can return several tool calls in one reply. Run the independent calls with `Promise.all`, then return all the results in the matching tool messages. Keep the order of the `tool_call_id` values, and handle a failed call without dropping the others.

```javascript
const results = await Promise.all(
  message.tool_calls.map(async (call) => {
    const args = JSON.parse(call.function.arguments);
    try {
      const output = await localFunctions[call.function.name](args);
      return {
        role: "tool",
        tool_call_id: call.id,
        content: JSON.stringify(output),
      };
    } catch (err) {
      return {
        role: "tool",
        tool_call_id: call.id,
        content: `error: ${err.message}`,
      };
    }
  }),
);
messages.push(...results);
```

## 141: How do you enforce a token budget per user at the gateway?

Count the estimated tokens for each request before it goes to the provider, and check a per-user budget stored in Redis or a database. Reject or queue the request when the budget is spent. After the response, update the budget with the real token count from `usage`.

## 142: How do you prevent a retry storm across many app instances?

Use capped exponential backoff with full jitter, a shared concurrency limit, and a circuit breaker. Respect `retry-after` on every instance. Test the behavior with a fault injection tool before a launch, so you see the effect on the provider and your own queue.

## 143: Can you cache model responses, and when is it safe?

You can cache responses for a fixed input, such as a deterministic classification with temperature 0. Key the cache by the model ID, the full prompt, the schema, and the settings, so a change in any of them misses the cache. Do not cache answers that depend on the current time or on user-specific data without scoping.

## 144: Does the seed parameter guarantee repeatable output?

No. A seed can reduce variation, but providers do not guarantee identical output across runs, model updates, or backend changes. Use it for testing if it helps, and do not rely on it for correctness.

## 145: How do you keep prompts repeatable across providers?

Store prompts in version control with a version number, and log the version with each request. Use the same system prompt and examples for each provider, and only change the provider-specific wrapper. Compare outputs with your evaluation set whenever a prompt changes.

## 146: Why does the Chat Completions API not keep state between requests?

The API is stateless, so the server does not remember earlier turns. Your app must send the relevant history with each request, and it must decide what to keep when the history gets too long. Store the conversation in your own database, keyed by user and session ID.

## 147: How would you migrate an app from the OpenAI API to Groq?

Change the base URL and key, then map each model ID to a Groq model that meets your quality bar. Check every parameter you use against the Groq compatibility docs, and test structured output and tool calls separately. Run an evaluation set and a canary before you switch all traffic.

## 148: Scenario: how would you design a chat feature that needs answers in under one second?

Use a small or fast model, keep the prompt short, and stream the first tokens to the user. Put the user's question and the system prompt in cache-friendly order, and move slow tools out of the critical path. Measure TTFT at the 95th percentile from the user's region, and set a fallback provider for outages.

## 149: Scenario: a launch day produces a flood of 429 errors. What do you do?

First, check the rate limit headers and your own request logs to confirm the source of the spike. Lower concurrency, respect `retry-after`, and shift non-urgent work to batch or a background queue. Enable the fallback provider for interactive traffic, and tell support and product teams what users will see.

## 150: Scenario: how would you choose and run a model for a nightly classification of 500,000 support tickets?

Use batch processing with a small model such as `llama-3.1-8b-instant`, because the job is large and not urgent. Build the JSONL files with stable IDs, validate each reply against a schema with a validator library, and track each failed line for a retry batch. Compare the labels on a labeled sample first, and keep a human review process for low confidence results.
