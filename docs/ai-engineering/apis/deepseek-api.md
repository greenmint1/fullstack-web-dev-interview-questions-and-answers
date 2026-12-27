# DeepSeek API Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about the DeepSeek API: 50 easy, 50 moderate and 50 advanced. The answers target the current DeepSeek V4 model line (`deepseek-flash` and `deepseek-v4-pro`), the OpenAI-compatible and Anthropic-compatible endpoints, and the open-weight releases. The legacy `deepseek-chat` and `deepseek-reasoner` names were retired in July 2026, so they appear only where you need to know about them.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the DeepSeek API?](#1-what-is-the-deepseek-api)
- [2: What is the base URL for the DeepSeek API?](#2-what-is-the-base-url-for-the-deepseek-api)
- [3: How do you call the DeepSeek API from Node.js with the openai SDK?](#3-how-do-you-call-the-deepseek-api-from-nodejs-with-the-openai-sdk)
- [4: Why should you read the API key from an environment variable?](#4-why-should-you-read-the-api-key-from-an-environment-variable)
- [5: What is the model name for the fast, low-cost DeepSeek model?](#5-what-is-the-model-name-for-the-fast-low-cost-deepseek-model)
- [6: What is the model name for the larger DeepSeek model?](#6-what-is-the-model-name-for-the-larger-deepseek-model)
- [7: What happened to the deepseek-chat and deepseek-reasoner model names?](#7-what-happened-to-the-deepseek-chat-and-deepseek-reasoner-model-names)
- [8: What is the context window of the current DeepSeek models?](#8-what-is-the-context-window-of-the-current-deepseek-models)
- [9: What roles can a message have in a DeepSeek chat request?](#9-what-roles-can-a-message-have-in-a-deepseek-chat-request)
- [10: What does a successful chat response look like?](#10-what-does-a-successful-chat-response-look-like)
- [11: What does finish_reason tell you?](#11-what-does-finish_reason-tell-you)
- [12: What is the usage object?](#12-what-is-the-usage-object)
- [13: What is the difference between thinking mode and non-thinking mode?](#13-what-is-the-difference-between-thinking-mode-and-non-thinking-mode)
- [14: Where does the reasoning text appear in a response?](#14-where-does-the-reasoning-text-appear-in-a-response)
- [15: How do you turn thinking mode off in the Node.js SDK?](#15-how-do-you-turn-thinking-mode-off-in-the-nodejs-sdk)
- [16: What does the reasoning_effort parameter control?](#16-what-does-the-reasoning_effort-parameter-control)
- [17: How do you stream a DeepSeek response?](#17-how-do-you-stream-a-deepseek-response)
- [18: What does the temperature parameter do?](#18-what-does-the-temperature-parameter-do)
- [19: What does top_p do?](#19-what-does-top_p-do)
- [20: What does max_tokens do?](#20-what-does-max_tokens-do)
- [21: What are presence_penalty and frequency_penalty?](#21-what-are-presence_penalty-and-frequency_penalty)
- [22: What is a system message?](#22-what-is-a-system-message)
- [23: Is the DeepSeek chat endpoint stateful?](#23-is-the-deepseek-chat-endpoint-stateful)
- [24: How do you keep a multi-turn conversation going?](#24-how-do-you-keep-a-multi-turn-conversation-going)
- [25: What does an HTTP 401 response mean?](#25-what-does-an-http-401-response-mean)
- [26: What does an HTTP 402 response mean?](#26-what-does-an-http-402-response-mean)
- [27: What does an HTTP 429 response mean?](#27-what-does-an-http-429-response-mean)
- [28: What does an HTTP 503 response mean?](#28-what-does-an-http-503-response-mean)
- [29: How do you set a timeout on the DeepSeek client?](#29-how-do-you-set-a-timeout-on-the-deepseek-client)
- [30: How do you list the models available to your key?](#30-how-do-you-list-the-models-available-to-your-key)
- [31: Why do token counts differ between DeepSeek and OpenAI models?](#31-why-do-token-counts-differ-between-deepseek-and-openai-models)
- [32: What is a stop sequence?](#32-what-is-a-stop-sequence)
- [33: What does the n parameter do?](#33-what-does-the-n-parameter-do)
- [34: What is an assistant message?](#34-what-is-an-assistant-message)
- [35: What is the Authorization header?](#35-what-is-the-authorization-header)
- [36: Can you call the DeepSeek API with plain fetch?](#36-can-you-call-the-deepseek-api-with-plain-fetch)
- [37: How does token pricing treat input and output tokens?](#37-how-does-token-pricing-treat-input-and-output-tokens)
- [38: What is a cache hit in DeepSeek pricing?](#38-what-is-a-cache-hit-in-deepseek-pricing)
- [39: Is DeepSeek context caching enabled by default?](#39-is-deepseek-context-caching-enabled-by-default)
- [40: What is the difference between cache hit and cache miss tokens?](#40-what-is-the-difference-between-cache-hit-and-cache-miss-tokens)
- [41: Does the DeepSeek API accept images?](#41-does-the-deepseek-api-accept-images)
- [42: What is an open-weight model?](#42-what-is-an-open-weight-model)
- [43: Are DeepSeek models open weights?](#43-are-deepseek-models-open-weights)
- [44: What is the difference between using the hosted API and self-hosting?](#44-what-is-the-difference-between-using-the-hosted-api-and-self-hosting)
- [45: What is Hugging Face used for in the DeepSeek context?](#45-what-is-hugging-face-used-for-in-the-deepseek-context)
- [46: What is the license of the DeepSeek V4 weights?](#46-what-is-the-license-of-the-deepseek-v4-weights)
- [47: What does the Anthropic-compatible endpoint mean?](#47-what-does-the-anthropic-compatible-endpoint-mean)
- [48: What is the base URL for the Anthropic-compatible endpoint?](#48-what-is-the-base-url-for-the-anthropic-compatible-endpoint)
- [49: What is a DeepSeek model alias?](#49-what-is-a-deepseek-model-alias)
- [50: Why is it useful to check the model list at startup?](#50-why-is-it-useful-to-check-the-model-list-at-startup)

### Moderate Questions (51-100)

- [51: When do you have to send reasoning_content back to the API?](#51-when-do-you-have-to-send-reasoning_content-back-to-the-api)
- [52: How do you keep reasoning_content in a tool-call loop?](#52-how-do-you-keep-reasoning_content-in-a-tool-call-loop)
- [53: How do you define a function for DeepSeek function calling?](#53-how-do-you-define-a-function-for-deepseek-function-calling)
- [54: What is the full function-calling loop?](#54-what-is-the-full-function-calling-loop)
- [55: Who runs the function when the model calls a tool?](#55-who-runs-the-function-when-the-model-calls-a-tool)
- [56: How do you parse tool call arguments in Node.js?](#56-how-do-you-parse-tool-call-arguments-in-nodejs)
- [57: What is strict mode for function calling?](#57-what-is-strict-mode-for-function-calling)
- [58: Which JSON Schema features does strict mode support?](#58-which-json-schema-features-does-strict-mode-support)
- [59: How does response_format json_object work?](#59-how-does-response_format-json_object-work)
- [60: What is the empty content problem with JSON mode?](#60-what-is-the-empty-content-problem-with-json-mode)
- [61: Why set max_tokens when you use JSON mode?](#61-why-set-max_tokens-when-you-use-json-mode)
- [62: Should you use JSON mode or function calling for structured output?](#62-should-you-use-json-mode-or-function-calling-for-structured-output)
- [63: How do you call FIM completion in DeepSeek?](#63-how-do-you-call-fim-completion-in-deepseek)
- [64: What is the output limit for FIM completion?](#64-what-is-the-output-limit-for-fim-completion)
- [65: Why is FIM a beta feature?](#65-why-is-fim-a-beta-feature)
- [66: How does on-disk context caching work?](#66-how-does-on-disk-context-caching-work)
- [67: How do you structure prompts to get more cache hits?](#67-how-do-you-structure-prompts-to-get-more-cache-hits)
- [68: Can you guarantee a cache hit?](#68-can-you-guarantee-a-cache-hit)
- [69: How do you measure your cache hit rate?](#69-how-do-you-measure-your-cache-hit-rate)
- [70: What are the current cache and input prices for deepseek-flash?](#70-what-are-the-current-cache-and-input-prices-for-deepseek-flash)
- [71: What are the current prices for deepseek-v4-pro?](#71-what-are-the-current-prices-for-deepseek-v4-pro)
- [72: What is the off-peak discount?](#72-what-is-the-off-peak-discount)
- [73: How would you estimate the cost of one request?](#73-how-would-you-estimate-the-cost-of-one-request)
- [74: How do you handle rate limit errors in Node.js?](#74-how-do-you-handle-rate-limit-errors-in-nodejs)
- [75: How should you limit concurrency against the DeepSeek API?](#75-how-should-you-limit-concurrency-against-the-deepseek-api)
- [76: How do you use DeepSeek through the Anthropic SDK in Node.js?](#76-how-do-you-use-deepseek-through-the-anthropic-sdk-in-nodejs)
- [77: Which Anthropic features are not supported on the DeepSeek endpoint?](#77-which-anthropic-features-are-not-supported-on-the-deepseek-endpoint)
- [78: Which Anthropic model names map to which DeepSeek models?](#78-which-anthropic-model-names-map-to-which-deepseek-models)
- [79: What does the thinking field do on the Anthropic endpoint?](#79-what-does-the-thinking-field-do-on-the-anthropic-endpoint)
- [80: What is the difference between temperature in thinking and non-thinking mode?](#80-what-is-the-difference-between-temperature-in-thinking-and-non-thinking-mode)
- [81: How do you pick between deepseek-flash and deepseek-v4-pro?](#81-how-do-you-pick-between-deepseek-flash-and-deepseek-v4-pro)
- [82: How would you route requests between the two models?](#82-how-would-you-route-requests-between-the-two-models)
- [83: How do you cap the cost of a single request?](#83-how-do-you-cap-the-cost-of-a-single-request)
- [84: How do you handle a request that returns finish_reason length?](#84-how-do-you-handle-a-request-that-returns-finish_reason-length)
- [85: How do you store the reasoning text safely?](#85-how-do-you-store-the-reasoning-text-safely)
- [86: How would you test code that calls the DeepSeek API?](#86-how-would-you-test-code-that-calls-the-deepseek-api)
- [87: How do you check that a DeepSeek answer is valid JSON in production?](#87-how-do-you-check-that-a-deepseek-answer-is-valid-json-in-production)
- [88: How do you pass a long document to DeepSeek?](#88-how-do-you-pass-a-long-document-to-deepseek)
- [89: What is a good way to build a RAG prompt for DeepSeek?](#89-what-is-a-good-way-to-build-a-rag-prompt-for-deepseek)
- [90: How do you keep a conversation within the context window?](#90-how-do-you-keep-a-conversation-within-the-context-window)
- [91: What is the risk of sending reasoning_content back on every turn?](#91-what-is-the-risk-of-sending-reasoning_content-back-on-every-turn)
- [92: How do you cancel a streaming request?](#92-how-do-you-cancel-a-streaming-request)
- [93: How do you retry a failed stream without repeating the work?](#93-how-do-you-retry-a-failed-stream-without-repeating-the-work)
- [94: How do you log requests safely for debugging?](#94-how-do-you-log-requests-safely-for-debugging)
- [95: How do you monitor DeepSeek spend across a team?](#95-how-do-you-monitor-deepseek-spend-across-a-team)
- [96: What is the value of a fixed system prompt for caching?](#96-what-is-the-value-of-a-fixed-system-prompt-for-caching)
- [97: What does a 400 error with reasoning mean in a tool loop?](#97-what-does-a-400-error-with-reasoning-mean-in-a-tool-loop)
- [98: Why might the same prompt give different answers on different days?](#98-why-might-the-same-prompt-give-different-answers-on-different-days)
- [99: How do you compare two DeepSeek models fairly?](#99-how-do-you-compare-two-deepseek-models-fairly)
- [100: What are the main pitfalls when moving from OpenAI to DeepSeek?](#100-what-are-the-main-pitfalls-when-moving-from-openai-to-deepseek)

### Advanced Questions (101-150)

- [101: What does Mixture of Experts (MoE) mean for DeepSeek models?](#101-what-does-mixture-of-experts-moe-mean-for-deepseek-models)
- [102: What are the total and activated parameters of DeepSeek-V4-Pro?](#102-what-are-the-total-and-activated-parameters-of-deepseek-v4-pro)
- [103: What are the total and activated parameters of DeepSeek-V4-Flash?](#103-what-are-the-total-and-activated-parameters-of-deepseek-v4-flash)
- [104: What is Multi-head Latent Attention (MLA)?](#104-what-is-multi-head-latent-attention-mla)
- [105: Why does a smaller KV cache matter for serving?](#105-why-does-a-smaller-kv-cache-matter-for-serving)
- [106: What is DeepSeek Sparse Attention (DSA)?](#106-what-is-deepseek-sparse-attention-dsa)
- [107: How does sparse attention differ from dense attention in practice?](#107-how-does-sparse-attention-differ-from-dense-attention-in-practice)
- [108: What does FP8 and FP4 precision mean for the V4 weights?](#108-what-does-fp8-and-fp4-precision-mean-for-the-v4-weights)
- [109: Why do DeepSeek models use shared experts?](#109-why-do-deepseek-models-use-shared-experts)
- [110: What is load balancing in an MoE model and why does it matter?](#110-what-is-load-balancing-in-an-moe-model-and-why-does-it-matter)
- [111: What is expert parallelism?](#111-what-is-expert-parallelism)
- [112: Why is a 1.6 trillion parameter model hard to self-host?](#112-why-is-a-16-trillion-parameter-model-hard-to-self-host)
- [113: How would you self-host a DeepSeek model with vLLM?](#113-how-would-you-self-host-a-deepseek-model-with-vllm)
- [114: How would you self-host a DeepSeek model with SGLang?](#114-how-would-you-self-host-a-deepseek-model-with-sglang)
- [115: Can you call a self-hosted server with the same Node.js code as the hosted API?](#115-can-you-call-a-self-hosted-server-with-the-same-nodejs-code-as-the-hosted-api)
- [116: What affects throughput when you self-host?](#116-what-affects-throughput-when-you-self-host)
- [117: What does prefix caching do in a self-hosted server?](#117-what-does-prefix-caching-do-in-a-self-hosted-server)
- [118: What hardware trade-offs apply to FP8 and FP4 serving?](#118-what-hardware-trade-offs-apply-to-fp8-and-fp4-serving)
- [119: How do you verify that a self-hosted model matches the hosted one?](#119-how-do-you-verify-that-a-self-hosted-model-matches-the-hosted-one)
- [120: Why does the chat template matter for self-hosted DeepSeek models?](#120-why-does-the-chat-template-matter-for-self-hosted-deepseek-models)
- [121: What data residency concern applies to the hosted DeepSeek API?](#121-what-data-residency-concern-applies-to-the-hosted-deepseek-api)
- [122: How does GDPR affect using the DeepSeek API?](#122-how-does-gdpr-affect-using-the-deepseek-api)
- [123: What compliance questions should you ask before you use the hosted API for customer data?](#123-what-compliance-questions-should-you-ask-before-you-use-the-hosted-api-for-customer-data)
- [124: How do you keep sensitive data out of a hosted third-party model?](#124-how-do-you-keep-sensitive-data-out-of-a-hosted-third-party-model)
- [125: How do you reduce the data sent to the API in a RAG system?](#125-how-do-you-reduce-the-data-sent-to-the-api-in-a-rag-system)
- [126: What is the risk of prompt injection in a DeepSeek tool loop?](#126-what-is-the-risk-of-prompt-injection-in-a-deepseek-tool-loop)
- [127: How do you protect a function that has side effects?](#127-how-do-you-protect-a-function-that-has-side-effects)
- [128: What are the trade-offs between the hosted DeepSeek API and third-party hosts?](#128-what-are-the-trade-offs-between-the-hosted-deepseek-api-and-third-party-hosts)
- [129: Why might a third-party host return different answers for the same DeepSeek model?](#129-why-might-a-third-party-host-return-different-answers-for-the-same-deepseek-model)
- [130: How would you route one application across the DeepSeek API and a third-party host?](#130-how-would-you-route-one-application-across-the-deepseek-api-and-a-third-party-host)
- [131: What is OpenRouter's role for DeepSeek models?](#131-what-is-openrouters-role-for-deepseek-models)
- [132: What is the difference between using the DeepSeek API and using DeepSeek through a cloud provider's managed service?](#132-what-is-the-difference-between-using-the-deepseek-api-and-using-deepseek-through-a-cloud-providers-managed-service)
- [133: How do you design a fallback when the DeepSeek API is down?](#133-how-do-you-design-a-fallback-when-the-deepseek-api-is-down)
- [134: How do you design a queue for batch work against a rate-limited API?](#134-how-do-you-design-a-queue-for-batch-work-against-a-rate-limited-api)
- [135: How would you make a DeepSeek-powered endpoint idempotent?](#135-how-would-you-make-a-deepseek-powered-endpoint-idempotent)
- [136: How do you control the cost of reasoning tokens at scale?](#136-how-do-you-control-the-cost-of-reasoning-tokens-at-scale)
- [137: How do you evaluate a DeepSeek model before a production launch?](#137-how-do-you-evaluate-a-deepseek-model-before-a-production-launch)
- [138: How do you detect silent model changes behind an alias?](#138-how-do-you-detect-silent-model-changes-behind-an-alias)
- [139: What is the risk of relying on an alias in production?](#139-what-is-the-risk-of-relying-on-an-alias-in-production)
- [140: How does the long context window change system design?](#140-how-does-the-long-context-window-change-system-design)
- [141: What does the open MIT license allow for DeepSeek weights?](#141-what-does-the-open-mit-license-allow-for-deepseek-weights)
- [142: What are the operational costs of self-hosting compared with the hosted API?](#142-what-are-the-operational-costs-of-self-hosting-compared-with-the-hosted-api)
- [143: How do you handle an outage of your self-hosted DeepSeek server?](#143-how-do-you-handle-an-outage-of-your-self-hosted-deepseek-server)
- [144: How do you secure a self-hosted inference server?](#144-how-do-you-secure-a-self-hosted-inference-server)
- [145: How do you decide between hosted and self-hosted for a new feature?](#145-how-do-you-decide-between-hosted-and-self-hosted-for-a-new-feature)
- [146: What is the biggest mistake teams make with DeepSeek thinking mode in production?](#146-what-is-the-biggest-mistake-teams-make-with-deepseek-thinking-mode-in-production)
- [147: How would you design a tool-calling agent on DeepSeek that is safe to run unattended?](#147-how-would-you-design-a-tool-calling-agent-on-deepseek-that-is-safe-to-run-unattended)
- [148: How do you handle very long reasoning responses that exceed your latency target?](#148-how-do-you-handle-very-long-reasoning-responses-that-exceed-your-latency-target)
- [149: What questions should you answer in a design review for a DeepSeek-based product?](#149-what-questions-should-you-answer-in-a-design-review-for-a-deepseek-based-product)
- [150: How do you keep up with DeepSeek API changes?](#150-how-do-you-keep-up-with-deepseek-api-changes)

---

# Easy Questions (1-50)

## 1: What is the DeepSeek API?

The DeepSeek API is a hosted service from DeepSeek that lets you send chat requests to DeepSeek language models over HTTPS. It accepts requests in the same shape as the OpenAI Chat Completions API, so many OpenAI client libraries work with it after you change the base URL and the model name. Billing is pay-as-you-go, with cached input tokens priced lower than uncached ones.

## 2: What is the base URL for the DeepSeek API?

The main base URL is `https://api.deepseek.com`. The OpenAI-compatible routes sit under it, so the chat endpoint is `https://api.deepseek.com/chat/completions` when you call it directly. Beta features such as FIM completion use a separate base URL, `https://api.deepseek.com/beta`.

## 3: How do you call the DeepSeek API from Node.js with the openai SDK?

Install the `openai` package, create a client with your DeepSeek key and the DeepSeek base URL, then call `chat.completions.create`. The SDK is the same one you would use for OpenAI, so only the configuration changes.

```js
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.DEEPSEEK_API_KEY,
  baseURL: "https://api.deepseek.com",
});

const completion = await client.chat.completions.create({
  model: "deepseek-flash",
  messages: [{ role: "user", content: "Explain a hash map in two sentences." }],
});

console.log(completion.choices[0].message.content);
```

## 4: Why should you read the API key from an environment variable?

Hard-coding a key in source files means it can end up in git history, logs, or a shared bundle. Reading it from `process.env.DEEPSEEK_API_KEY` keeps it in the deployment environment or a secret manager. The client fails fast with a 401 error when the key is missing or wrong, which is easier to debug than a silent failure.

## 5: What is the model name for the fast, low-cost DeepSeek model?

The current fast model is `deepseek-flash`. It is served by DeepSeek-V4.1-Flash, and the API documentation uses it in its examples. Use this name in the `model` field of your request.

## 6: What is the model name for the larger DeepSeek model?

The larger model is `deepseek-v4-pro`. It is the model the Anthropic-compatible endpoint maps `claude-opus` names to. Choose it for harder reasoning and coding tasks, where its higher price is justified by better answers.

## 7: What happened to the deepseek-chat and deepseek-reasoner model names?

DeepSeek announced that both names would be discontinued on July 24, 2026. Until then they were aliases for V4-Flash in non-thinking mode (`deepseek-chat`) and thinking mode (`deepseek-reasoner`). New code should use `deepseek-flash` or `deepseek-v4-pro` and set the thinking mode explicitly.

## 8: What is the context window of the current DeepSeek models?

The current models accept about 1 million tokens of input (1,048,576 tokens in the model listing). The listing also shows a maximum output of 393,216 tokens. A large window does not make long prompts cheap, so you still pay for every input token.

## 9: What roles can a message have in a DeepSeek chat request?

The `messages` array uses the same roles as OpenAI. `system` sets the instructions, `user` holds what the person asked, `assistant` holds earlier model replies, and `tool` carries the result of a function call. A request must end with a user or tool message for the model to answer it.

## 10: What does a successful chat response look like?

The response is an object with an `id`, a `model` name, a `choices` array, and a `usage` object. The reply text is at `choices[0].message.content`, and the reason the model stopped is at `choices[0].finish_reason`. The `usage` object reports how many tokens were read and written.

## 11: What does finish_reason tell you?

`finish_reason` explains why generation stopped. The value `stop` means the model finished normally, `length` means it hit `max_tokens` or the output limit, and `tool_calls` means it wants you to run one or more functions. Check it before you trust a reply, because a `length` value means the answer may be cut off.

## 12: What is the usage object?

The `usage` object gives `prompt_tokens`, `completion_tokens`, and `total_tokens` for the request. It also reports cache counts such as `prompt_cache_hit_tokens` and `prompt_cache_miss_tokens`. You use these numbers to estimate cost and to check how well your prompt prefix is cached.

## 13: What is the difference between thinking mode and non-thinking mode?

In thinking mode the model writes a reasoning trace before the final answer, which often improves results on math, logic, and coding. In non-thinking mode the model answers directly, which is faster and cheaper. Thinking is on by default in the current API, so you should set it explicitly when you care about latency.

## 14: Where does the reasoning text appear in a response?

In thinking mode the reasoning is returned in `message.reasoning_content`, and the final answer is in `message.content`. The two fields are separate, so you can show the answer to users and keep the reasoning for logs or debugging.

## 15: How do you turn thinking mode off in the Node.js SDK?

Pass a `thinking` object in the request body with `type` set to `disabled`. The openai Node SDK sends unknown body fields as they are, so you add it as a normal property. Python users need `extra_body` for the same thing.

```js
const completion = await client.chat.completions.create({
  model: "deepseek-flash",
  messages: [{ role: "user", content: 'Translate "good morning" to French.' }],
  thinking: { type: "disabled" },
});
```

## 16: What does the reasoning_effort parameter control?

`reasoning_effort` sets how hard the model thinks in thinking mode. The documented values are `low`, `high`, and `max`. Lower values give faster, cheaper answers, and `max` is for the hardest problems where you accept more tokens and latency.

## 17: How do you stream a DeepSeek response?

Set `stream: true` and iterate over the returned stream with `for await`. Each chunk carries a `delta` with the new text. Read `delta.content` for the answer and `delta.reasoning_content` when thinking mode is on.

```js
const stream = await client.chat.completions.create({
  model: "deepseek-flash",
  messages: [{ role: "user", content: "Count to five." }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

## 18: What does the temperature parameter do?

Temperature controls how random the sampled tokens are. Lower values make the answer more deterministic, and higher values make it more varied. In thinking mode, temperature has no effect, so you cannot use it to tune a reasoning answer.

## 19: What does top_p do?

`top_p` limits sampling to the smallest set of tokens whose probabilities add up to that value. The documentation says its effect depends on the model and mode. For `deepseek-v4-pro` it is ignored in thinking mode, so it is most useful in non-thinking mode.

## 20: What does max_tokens do?

`max_tokens` caps how many tokens the model can generate in the reply. It does not limit the input. In thinking mode the reasoning tokens count toward the cap too, so a low value can leave you with an empty or cut-off `content` field.

## 21: What are presence_penalty and frequency_penalty?

They discourage the model from repeating words or topics. A higher `frequency_penalty` lowers the chance of repeating tokens that already appeared often, and `presence_penalty` penalizes any token that has appeared at all. In thinking mode both have no effect, so do not rely on them for reasoning requests.

## 22: What is a system message?

A system message sets the rules and persona for the conversation, such as the output format, the tone, or the facts the model should assume. It is the first item in `messages`. Keep stable instructions in the system message so that the prefix stays the same across requests, which helps with context caching.

## 23: Is the DeepSeek chat endpoint stateful?

No. The chat endpoint does not remember previous requests. Each call must send the full conversation history in `messages`, and you pay for those input tokens every time, although the repeated prefix can be cached.

## 24: How do you keep a multi-turn conversation going?

Store each user message and each assistant reply in an array. On every new turn, append the new user message and send the whole array to the API. Keep the assistant message as it came back from the API, including `reasoning_content` when tools are involved.

## 25: What does an HTTP 401 response mean?

A 401 means the request has no valid API key. Check that the key is set in the environment, that it was copied in full, and that the `Authorization` header is sent. Retrying will not fix a 401 without a change to the key.

## 26: What does an HTTP 402 response mean?

A 402 means the account has no balance left to pay for the request. Top up the account in the DeepSeek platform before you retry. Your code should show this as a billing problem and not retry it in a loop.

## 27: What does an HTTP 429 response mean?

A 429 means you sent requests faster than the service allows for your account or the service is under heavy load. Wait and retry with exponential backoff and a small random jitter. Keep a limit on the number of parallel requests in your own code too.

## 28: What does an HTTP 503 response mean?

A 503 means the service is temporarily overloaded or unavailable. It is safe to retry with backoff, as long as the request is not a side-effecting action that could run twice. The openai SDK already retries some errors, and you can change how many times with `maxRetries`.

## 29: How do you set a timeout on the DeepSeek client?

Pass a `timeout` option, in milliseconds, when you create the client. Thinking mode with a large `max_tokens` can take a long time, so set the timeout from your own latency budget rather than the SDK default. A timeout does not cancel the billed generation on the server side, so keep your limits tight.

```js
const client = new OpenAI({
  apiKey: process.env.DEEPSEEK_API_KEY,
  baseURL: "https://api.deepseek.com",
  timeout: 120_000,
  maxRetries: 2,
});
```

## 30: How do you list the models available to your key?

Call `client.models.list()` from the openai SDK. The call returns the model IDs your account can use. It is a quick way to confirm that `deepseek-flash` and `deepseek-v4-pro` are reachable before a deployment.

```js
const models = await client.models.list();
for await (const model of models) {
  console.log(model.id);
}
```

## 31: Why do token counts differ between DeepSeek and OpenAI models?

Each provider uses its own tokenizer, so the same text can split into a different number of tokens. Do not reuse OpenAI's token counter to estimate DeepSeek costs. Read the `usage` object from the response to get the real counts.

## 32: What is a stop sequence?

A stop sequence is a string that ends generation when the model produces it. You pass it in the `stop` field, and the returned text does not include the stop string. It is useful for ending a reply at a marker, such as a closing tag or a delimiter.

## 33: What does the n parameter do?

`n` asks for more than one completion for the same prompt. Each extra choice counts as more output tokens, so it multiplies the cost. Most applications use a single answer and leave `n` at its default.

## 34: What is an assistant message?

An assistant message is a reply from the model that you send back in the history. It holds `content`, and it can also hold `reasoning_content` and `tool_calls`. Sending it back is how the model keeps the context of its own earlier answers.

## 35: What is the Authorization header?

The Authorization header carries the API key as a bearer token, in the form `Authorization: Bearer <key>`. The openai SDK adds this header for you when you pass `apiKey`. If you call the API with `fetch`, you must add it yourself.

## 36: Can you call the DeepSeek API with plain fetch?

Yes. The API accepts a JSON POST to `/chat/completions` with the `Authorization` header and a JSON body that has `model` and `messages`. Using the SDK is simpler, because it handles retries, types, and streaming.

```js
const res = await fetch("https://api.deepseek.com/chat/completions", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.DEEPSEEK_API_KEY}`,
  },
  body: JSON.stringify({
    model: "deepseek-flash",
    messages: [{ role: "user", content: "Say hi." }],
  }),
});
const data = await res.json();
console.log(data.choices[0].message.content);
```

## 37: How does token pricing treat input and output tokens?

DeepSeek bills input tokens and output tokens at different prices. Output tokens cost more than input tokens, and reasoning tokens count as output. A long thinking trace can therefore cost more than a long prompt, so watch the completion count.

## 38: What is a cache hit in DeepSeek pricing?

A cache hit means that part of your input prompt matched a prefix the service already stored, so those tokens are billed at the lower cache-hit rate. Cache hits are reported as `prompt_cache_hit_tokens` in the usage object. Context caching is on by default, so you do not need to enable it.

## 39: Is DeepSeek context caching enabled by default?

Yes. The documentation says the disk-based cache is enabled for all users, so you do not change any request fields to use it. You get the benefit only when a new request starts with the same prefix as an earlier one.

## 40: What is the difference between cache hit and cache miss tokens?

Cache hit tokens are input tokens served from the stored prefix, and they are billed at the cheaper rate. Cache miss tokens are the rest of the input, billed at the normal input rate. The two numbers add up to the total prompt tokens.

## 41: Does the DeepSeek API accept images?

The V4 text models do not accept image input through the chat endpoint in the way that some vision models do. Check the current model page before you send image content. Do not design an application around image input without testing it on the model you plan to use.

## 42: What is an open-weight model?

An open-weight model is one whose trained weights are published so anyone can download and run them. The license still matters, because it sets what you may do with the weights. An open-weight model is different from an open-source project, which also publishes the training code and data.

## 43: Are DeepSeek models open weights?

Yes. DeepSeek publishes its V4 models on Hugging Face, including DeepSeek-V4-Pro and DeepSeek-V4-Flash with base versions. The weights are released under the MIT License, which allows commercial use. You can download them and run them on your own hardware.

## 44: What is the difference between using the hosted API and self-hosting?

The hosted API is pay-per-token and needs no GPUs, but your data goes to DeepSeek's servers. Self-hosting means you run the weights on your own machines, which gives you control over data and throughput but costs hardware and operations time. The right choice depends on volume and compliance needs.

## 45: What is Hugging Face used for in the DeepSeek context?

Hugging Face hosts the model weights, configuration files, and model cards for DeepSeek releases. The model card lists the parameter counts, the precision, and the license. You download the files with the Hugging Face Hub tools or a library, then load them in an inference server such as vLLM or SGLang.

## 46: What is the license of the DeepSeek V4 weights?

The model card for the V4 weights says the model and the repository use the MIT License. MIT is permissive, but you should still read the card for the exact version you download. Licenses can differ between releases and between base and instruct versions.

## 47: What does the Anthropic-compatible endpoint mean?

DeepSeek also serves an endpoint that accepts requests in the Anthropic Messages API format. Its base URL is `https://api.deepseek.com/anthropic`. It lets tools built for the Claude API send requests to DeepSeek models with only a base URL and key change.

## 48: What is the base URL for the Anthropic-compatible endpoint?

The base URL is `https://api.deepseek.com/anthropic`. Set it in the Anthropic SDK or the tool you use, and set the key to your DeepSeek key. Model names that start with `claude` are mapped to DeepSeek models on the server.

## 49: What is a DeepSeek model alias?

An alias is a stable name that the service maps to a specific model version, so you do not have to change code on each release. `deepseek-flash` is an example, because it points to the current flash release. Aliases can move to a new version, so pin an exact version in production if you need reproducible answers.

## 50: Why is it useful to check the model list at startup?

Model names change, and an alias can be retired, which then returns an error on the first real request. Calling the models endpoint at startup, or a small test request, shows a bad name early. It is cheap insurance for a service that depends on a specific model name.

# Moderate Questions (51-100)

## 51: When do you have to send reasoning_content back to the API?

When your request includes `tools`, you must send back the `reasoning_content` from every earlier assistant turn, including turns that made no tool call. If you leave it out, the API returns a 400 error. Without tools, the API ignores earlier reasoning, so you may drop it to save input tokens.

## 52: How do you keep reasoning_content in a tool-call loop?

Append the whole assistant message from the response, with `content`, `reasoning_content`, and `tool_calls`, to your history before you add the tool results. Then send the history again. Building a new assistant message with only the text fields is the most common cause of the 400 error.

```js
messages.push(completion.choices[0].message); // keeps reasoning_content and tool_calls
messages.push({
  role: "tool",
  tool_call_id: call.id,
  content: JSON.stringify(result),
});
```

## 53: How do you define a function for DeepSeek function calling?

Describe each function in the `tools` array with `type` set to `function` and a `function` object. The `function` object has a `name`, a `description`, and a JSON Schema `parameters` object with `properties` and `required`. The model reads these descriptions to decide when and how to call the function.

```js
const tools = [
  {
    type: "function",
    function: {
      name: "get_order_status",
      description: "Look up the shipping status of an order by its ID.",
      parameters: {
        type: "object",
        properties: {
          orderId: { type: "string", description: "The order ID" },
        },
        required: ["orderId"],
      },
    },
  },
];
```

## 54: What is the full function-calling loop?

Send the messages and tools, and check whether `finish_reason` is `tool_calls`. If it is, run each function your code owns, append the assistant message, then append one `tool` message per call with the matching `tool_call_id`. Send the history again and repeat until the reply has no tool calls.

## 55: Who runs the function when the model calls a tool?

Your code runs it. The model only returns the function name and arguments as a JSON string in `tool_calls`. You must parse the arguments, check them, and run the function yourself, which also means you control permissions and side effects.

## 56: How do you parse tool call arguments in Node.js?

The `arguments` field is a string of JSON, so parse it with `JSON.parse`. Wrap the call in `try` and `catch`, because the model can return invalid JSON, and send an error message back as the tool result when parsing fails.

```js
const call = message.tool_calls[0];
let args;
try {
  args = JSON.parse(call.function.arguments);
} catch {
  args = null;
}
```

## 57: What is strict mode for function calling?

Strict mode makes the model follow your schema exactly. It is a beta feature, so you use the `https://api.deepseek.com/beta` base URL, and you set `strict: true` on each function. Each object must list all its properties as required and set `additionalProperties` to `false`.

## 58: Which JSON Schema features does strict mode support?

The documented types are object, string, number, integer, boolean, array, enum, and anyOf. Strings support `pattern` and some `format` values. `minLength`, `maxLength`, `minItems`, and `maxItems` are not supported, so validate those limits in your own code after the call.

## 59: How does response_format json_object work?

Set `response_format` to `{ type: 'json_object' }` to ask the model for a JSON object as its reply. The prompt must include the word "json" and an example of the shape you want. Without that, the model can return something that is not valid JSON.

```js
const completion = await client.chat.completions.create({
  model: "deepseek-flash",
  messages: [
    {
      role: "system",
      content: 'Reply in json with keys "sentiment" and "score".',
    },
    { role: "user", content: "The checkout flow was smooth." },
  ],
  response_format: { type: "json_object" },
  max_tokens: 300,
});
const data = JSON.parse(completion.choices[0].message.content);
```

## 60: What is the empty content problem with JSON mode?

If the output is not recognized as JSON, the API can replace it with spaces, so `content` looks empty even when `finish_reason` is `stop`. Your code should check for blank content, then retry or log the problem. Clear prompts and a generous `max_tokens` make this rare.

## 61: Why set max_tokens when you use JSON mode?

A reply cut off in the middle of a JSON object is invalid. Set `max_tokens` high enough for the largest output you expect, and check `finish_reason` for `length`. Remember that reasoning tokens also count toward the limit in thinking mode.

## 62: Should you use JSON mode or function calling for structured output?

Use function calling when the model should choose an action and your code should run it. Use JSON mode when you only want a structured answer to parse, such as extracting fields from text. Strict function calling is the better choice when the schema must hold exactly.

## 63: How do you call FIM completion in DeepSeek?

FIM (fill in the middle) completion is a beta feature that fills the gap between a prefix and a suffix, which suits code editors. Use the `https://api.deepseek.com/beta` base URL and call `client.completions.create` with `prompt` for the text before the gap and `suffix` for the text after it.

```js
const beta = new OpenAI({
  apiKey: process.env.DEEPSEEK_API_KEY,
  baseURL: "https://api.deepseek.com/beta",
});

const res = await beta.completions.create({
  model: "deepseek-flash",
  prompt: "function sum(a, b) {",
  suffix: "}",
  max_tokens: 128,
});
console.log(res.choices[0].text);
```

## 64: What is the output limit for FIM completion?

The FIM documentation sets a maximum of 4K tokens for `max_tokens` in this mode. Keep completions short, because editor suggestions should arrive quickly. For long generation, use the chat endpoint.

## 65: Why is FIM a beta feature?

Beta features can change their parameters, models, or base URL before they become stable. The FIM and strict function calling pages both point to the `/beta` base URL for this reason. Pin the SDK version and watch the changelog before you ship beta features to production.

## 66: How does on-disk context caching work?

The service stores the processed prefix of earlier requests on disk. When a new request begins with the same prefix, the stored part is reused and billed at the cache-hit rate. The match must be exact from the start of the prompt, and the cache is built in units, so partial overlaps can still miss.

## 67: How do you structure prompts to get more cache hits?

Put stable content first: the system prompt, tool definitions, and reference documents. Put the changing parts, such as the latest user question, at the end. A short change near the start of the prompt invalidates everything after it, so avoid timestamps or random IDs at the top of the system message.

## 68: Can you guarantee a cache hit?

No. The documentation calls caching best-effort, so a cache hit is never guaranteed. Cache entries are also cleared when unused, usually within hours to days. Design your cost estimates with a range rather than assuming every repeated prefix is billed at the cache rate.

## 69: How do you measure your cache hit rate?

Read `prompt_cache_hit_tokens` and `prompt_cache_miss_tokens` from `usage` on each response, and add them up over a period. The hit rate is hits divided by the total prompt tokens. Log it per route so you can see which prompts benefit from caching.

```js
const { prompt_cache_hit_tokens: hit, prompt_cache_miss_tokens: miss } =
  completion.usage;
const rate = hit / (hit + miss);
console.log(`cache hit rate: ${(rate * 100).toFixed(1)}%`);
```

## 70: What are the current cache and input prices for deepseek-flash?

At the time of writing, the pricing page lists deepseek-flash input at about $0.003 per million tokens for a cache hit and about $0.15 for a cache miss in the off-peak window. Output is about $0.60 per million tokens off-peak. Peak prices are double these, so check the live pricing page before you budget.

## 71: What are the current prices for deepseek-v4-pro?

The pricing page lists deepseek-v4-pro at about $0.022 per million input tokens for a cache hit and $0.66 for a cache miss, with output at about $1.98 per million tokens, all in the off-peak window. These figures change, so do not hard-code them in your application. Read the live page or keep the prices in a config file.

## 72: What is the off-peak discount?

DeepSeek offers lower prices outside its busy hours, and the pricing page says off-peak rates are half the peak rates. The page lists peak hours as weekdays in specific UTC windows, and everything else, including weekends and public holidays, as off-peak. Schedule batch jobs in the off-peak window when latency does not matter.

## 73: How would you estimate the cost of one request?

Multiply each usage count by its price per million tokens, then divide by one million. Cache hits, cache misses, and output tokens each have their own rate. Reasoning tokens are part of the output count, so include them.

```js
function estimateCost(usage, prices) {
  const hit = usage.prompt_cache_hit_tokens ?? 0;
  const miss = usage.prompt_cache_miss_tokens ?? 0;
  const out = usage.completion_tokens ?? 0;
  return (hit * prices.hit + miss * prices.miss + out * prices.out) / 1_000_000;
}
```

## 74: How do you handle rate limit errors in Node.js?

Catch the error, check for status 429, then wait with exponential backoff and jitter before retrying. Cap the number of attempts and surface the failure after the last one. The SDK already retries some errors, so set `maxRetries` to a value that matches your own queue logic.

```js
async function withBackoff(fn, attempts = 5) {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      if (err.status !== 429 || i === attempts - 1) throw err;
      const delay = 2 ** i * 500 + Math.random() * 250;
      await new Promise((r) => setTimeout(r, delay));
    }
  }
}
```

## 75: How should you limit concurrency against the DeepSeek API?

Use a queue with a fixed number of workers, such as `p-limit`, so the number of in-flight requests stays below what your account allows. Without a limit, a burst of jobs turns into a burst of 429 responses. Tune the limit from observed error rates rather than guesses.

## 76: How do you use DeepSeek through the Anthropic SDK in Node.js?

Install `@anthropic-ai/sdk`, set `baseURL` to `https://api.deepseek.com/anthropic`, and pass your DeepSeek key as the API key. Use a model name that starts with `claude`, such as `claude-sonnet-4-5`, and the server maps it to a DeepSeek model. Other names return a 400 error.

```js
import Anthropic from "@anthropic-ai/sdk";

const anthropic = new Anthropic({
  apiKey: process.env.DEEPSEEK_API_KEY,
  baseURL: "https://api.deepseek.com/anthropic",
});

const msg = await anthropic.messages.create({
  model: "claude-sonnet-4-5",
  max_tokens: 500,
  messages: [{ role: "user", content: "Give me one tip for code review." }],
});
console.log(msg.content.find((b) => b.type === "text")?.text);
```

## 77: Which Anthropic features are not supported on the DeepSeek endpoint?

The documentation lists `top_k`, `container`, `mcp_servers`, `service_tier`, `budget_tokens`, `cache_control`, and `citations` as unsupported or ignored. Some content block types, such as `redacted_thinking` and MCP blocks, are also missing. Do not rely on Anthropic prompt caching markers, because they have no effect.

## 78: Which Anthropic model names map to which DeepSeek models?

Names that start with `claude-opus` map to `deepseek-v4-pro`. Names that start with `claude-sonnet` or `claude-haiku` map to `deepseek-flash`, and other `claude` names also go to the flash model. Because the mapping is server-side, check which model you are actually using from the response before you measure quality.

## 79: What does the thinking field do on the Anthropic endpoint?

On the Anthropic endpoint you can set `thinking` to `enabled` or `disabled`, and use `output_config` with an `effort` value to control how hard the model thinks. The same effort levels exist as on the OpenAI format, so the request shape changes but the behavior is similar.

## 80: What is the difference between temperature in thinking and non-thinking mode?

In non-thinking mode, temperature changes the randomness of the reply. In thinking mode it has no effect on the OpenAI endpoint. The Anthropic endpoint documents temperature for non-thinking mode only, so set it only when thinking is off.

## 81: How do you pick between deepseek-flash and deepseek-v4-pro?

Start with `deepseek-flash` for routine work, such as classification, extraction, and simple chat. Move to `deepseek-v4-pro` for multi-step reasoning, hard code changes, or tasks where wrong answers are costly. Measure both on your own test set, because public benchmarks may not match your data.

## 82: How would you route requests between the two models?

Use a small classifier or a set of rules, such as prompt length, task type, or user tier, to choose the model. Keep the choice in one function so you can change it without touching callers. Log the choice and the outcome so you can tune the rules later.

## 83: How do you cap the cost of a single request?

Set `max_tokens` to a sensible value for the task, and set `reasoning_effort` to a lower level when deep thinking is not needed. Trim the conversation history to the last few turns or a summary. Track the usage object and alert when a single request exceeds your budget.

## 84: How do you handle a request that returns finish_reason length?

Treat the reply as incomplete. Either retry with a higher `max_tokens` when the cost is acceptable, or ask the model to continue from the partial text in a new request. Do not show a half-finished answer to users without a warning.

## 85: How do you store the reasoning text safely?

Reasoning text can reveal internal details or user data, so store it only when you need it for debugging, and set a short retention period. Do not show it to users by default. Redact personal data before you write it to logs.

## 86: How would you test code that calls the DeepSeek API?

Put the client behind a small interface, then mock it in unit tests so they do not hit the network. Write a few integration tests that run against a real key in CI, behind a flag, and keep their prompts short. Check the shape of the response, not the exact wording of the reply.

## 87: How do you check that a DeepSeek answer is valid JSON in production?

Parse the content inside a `try` block and validate the result against a schema, such as with Zod or Ajv. If validation fails, retry once with the error message added to the prompt, then fall back to a safe default. Log failures with the request ID so you can find the prompt later.

## 88: How do you pass a long document to DeepSeek?

Place the document in the prompt after the stable instructions, and keep it identical across calls so the prefix can be cached. Ask a clear question after the document. For very large inputs, check the token count from `usage` and consider chunking the document or summarizing it first.

## 89: What is a good way to build a RAG prompt for DeepSeek?

Place the system instructions first, then the retrieved passages with clear IDs, then the user question. Ask the model to cite the passage IDs it used. The long context window makes it possible to include many passages, but more text also costs more and can dilute the answer.

## 90: How do you keep a conversation within the context window?

Count tokens from the `usage` object of previous responses to estimate the size of the history. When it passes a threshold, summarize older turns into one system or assistant message and drop the raw turns. Keep the most recent turns verbatim so the model sees the current context.

## 91: What is the risk of sending reasoning_content back on every turn?

Sending it back is required for tool calls, but without tools it adds input tokens that the API ignores. The cost grows with the length of the conversation. Drop earlier reasoning when there are no tools, and keep the rule for tool loops.

## 92: How do you cancel a streaming request?

Create an `AbortController`, pass its `signal` in the request options, and call `abort()` when the user leaves. Cancelling stops your side of the stream, but the server may still bill for the tokens already generated. Log cancelled requests so the cost is visible.

```js
const controller = new AbortController();
const stream = await client.chat.completions.create(
  { model: "deepseek-flash", messages, stream: true },
  { signal: controller.signal },
);
```

## 93: How do you retry a failed stream without repeating the work?

Store the chunks you already received. On failure, you can resend the request with the partial answer added as an assistant message and ask the model to continue. This is not exact, so test the output carefully. For short answers, a plain retry is simpler.

## 94: How do you log requests safely for debugging?

Log the model name, the parameters, the usage counts, the finish reason, and a request ID. Do not log full prompts or API keys by default, and mask user data. Store the reasoning text only in a restricted, short-lived log.

## 95: How do you monitor DeepSeek spend across a team?

Tag each request with the feature or user it serves in your own logs, and multiply the usage counts by the price table in your code. Compare the totals daily against the balance shown in the DeepSeek platform. Set alerts on spend per feature, not just on the total.

## 96: What is the value of a fixed system prompt for caching?

A fixed system prompt is the same on every call, so it forms a long shared prefix that can be cached. Store it as a constant in one module. Changing one word in the system prompt invalidates the cached prefix for all later requests until a new prefix is built.

## 97: What does a 400 error with reasoning mean in a tool loop?

It usually means you dropped `reasoning_content` from an earlier assistant turn while `tools` were in the request. Check how you build the history after each tool call. Keep the original assistant message object, or copy its `reasoning_content` field explicitly.

## 98: Why might the same prompt give different answers on different days?

Sampling is random unless you fix the settings, and temperature has no effect in thinking mode. The service can also update the model behind an alias, or change routing and load. Pin an exact version where it is offered, set a seed if supported, and run evaluations to detect drift.

## 99: How do you compare two DeepSeek models fairly?

Use the same prompts, the same settings, and the same thinking mode. Score the outputs with a fixed rubric or tests, and record latency and cost from the usage object. Run each prompt several times, because one answer is a weak sample.

## 100: What are the main pitfalls when moving from OpenAI to DeepSeek?

Check the model names, because `deepseek-chat` no longer exists. Keep `reasoning_content` in tool loops, remember that temperature does nothing in thinking mode, and retest JSON mode because its output rules differ. Token counts, rate limits, and error codes also differ, so update your monitoring too.

# Advanced Questions (101-150)

## 101: What does Mixture of Experts (MoE) mean for DeepSeek models?

A Mixture of Experts model has many expert sub-networks, and a router picks a few of them for each token. Only the chosen experts run, so the model can hold a very large total parameter count while using far fewer parameters per token. DeepSeek reports total and activated counts for each release, which is the number that drives compute cost.

## 102: What are the total and activated parameters of DeepSeek-V4-Pro?

The published figures are about 1.6 trillion total parameters with about 49 billion activated per token. The model card lists both base and instruct versions with the same counts. Use the activated number to reason about per-token compute, and the total number to reason about memory.

## 103: What are the total and activated parameters of DeepSeek-V4-Flash?

The published figures are about 284 billion total parameters with about 13 billion activated per token. It is the smaller of the two open-weight V4 models. Its lower activated count is one reason it can be served more cheaply than V4-Pro.

## 104: What is Multi-head Latent Attention (MLA)?

MLA is the attention design DeepSeek introduced in DeepSeek-V2. It compresses the keys and values into a smaller latent vector before caching them, so the KV cache per token is much smaller than in standard multi-head attention. The saving matters most for long contexts, where the cache dominates memory use.

## 105: Why does a smaller KV cache matter for serving?

The KV cache grows with context length and batch size, and it competes with the weights for GPU memory. A smaller cache lets the server hold more concurrent requests or longer contexts on the same hardware. That raises throughput per GPU, which lowers cost per token.

## 106: What is DeepSeek Sparse Attention (DSA)?

DSA is a sparse attention mechanism introduced in DeepSeek-V3.2-Exp. A lightweight indexer picks a subset of the earlier tokens for each query, so the main attention does not read the whole context. The release targeted long-context training and inference efficiency, and it was announced in September 2025.

## 107: How does sparse attention differ from dense attention in practice?

Dense attention compares each new token with every previous token, so its cost grows quadratically with the sequence length. Sparse attention compares each token with a selected subset, which cuts the work on long inputs. The trade-off is that the selection step must be accurate, or the model can miss important earlier tokens.

## 108: What does FP8 and FP4 precision mean for the V4 weights?

FP8 and FP4 are low-precision number formats that store each weight in 8 or 4 bits instead of 16 or 32. The V4 model card describes MoE expert weights in FP4 and most other parameters in FP8. Lower precision reduces memory and bandwidth, and it needs hardware and kernels that support it.

## 109: Why do DeepSeek models use shared experts?

Some designs add shared experts that run for every token, alongside the routed experts. Shared experts hold common knowledge, which frees the routed experts to specialize. DeepSeek's MoE design, first described in DeepSeekMoE, uses this split and finer-grained experts.

## 110: What is load balancing in an MoE model and why does it matter?

If the router sends most tokens to a few experts, those experts become a bottleneck and the rest sit idle. DeepSeek-V3 used an auxiliary-loss-free approach that adjusts a per-expert bias to keep the load even, instead of adding a loss term that can hurt quality. Balanced load keeps every GPU busy when experts are spread across devices.

## 111: What is expert parallelism?

Expert parallelism places different experts on different GPUs, so each GPU holds only a slice of the total weights. Tokens are routed across the network to the GPU that owns their chosen expert. It lets very large MoE models fit on a cluster, but the all-to-all communication can become the limit.

## 112: Why is a 1.6 trillion parameter model hard to self-host?

The full weights take a lot of memory, so you need several high-memory GPUs in one node or across nodes. You also need fast interconnect for expert routing and enough KV cache for your context length. Plan around a tested configuration from the model card or the serving project, not a guess.

## 113: How would you self-host a DeepSeek model with vLLM?

Download the weights from Hugging Face, then start a vLLM OpenAI-compatible server with the model path, the number of GPUs for tensor parallelism, and a maximum context length that fits your memory. Point your openai client at the server's base URL. Follow the recommended flags in the model card, because the parallelism settings depend on the model and hardware.

## 114: How would you self-host a DeepSeek model with SGLang?

SGLang also serves DeepSeek models and exposes an OpenAI-compatible API. You launch the server with the model path, a tensor parallel size that matches your GPUs, and any options the model card lists for the architecture. It is worth comparing throughput with vLLM on your own workload, because results vary by model and hardware.

## 115: Can you call a self-hosted server with the same Node.js code as the hosted API?

Yes, if the server speaks the OpenAI Chat Completions format. Change only `baseURL` to your server, such as `http://gpu-node:8000/v1`, and set `model` to the name the server reports. Thinking-mode fields such as `thinking` may behave differently on your server, so test them.

```js
const local = new OpenAI({
  apiKey: "not-needed-by-local-server",
  baseURL: "http://gpu-node:8000/v1",
});
```

## 116: What affects throughput when you self-host?

Batch size, context length, the mix of prompt and output tokens, and the KV cache size all matter. Continuous batching and prefix caching in the serving engine raise throughput for repeated prompts. Measure tokens per second per GPU at your real request mix, not with a single synthetic prompt.

## 117: What does prefix caching do in a self-hosted server?

The serving engine keeps the KV cache for shared prompt prefixes, so repeated system prompts and documents are not recomputed. It works like the hosted disk cache, but the cache size is bounded by your GPU memory. Keep prompts stable to get hits, and watch eviction rates under load.

## 118: What hardware trade-offs apply to FP8 and FP4 serving?

Hardware that supports the lower-precision formats natively gives the best speed and memory use. On older GPUs the same weights may need dequantization, which costs speed. Check the model card for the supported hardware and benchmark the quality of the quantized weights on your tasks.

## 119: How do you verify that a self-hosted model matches the hosted one?

Run the same test prompts against both endpoints with temperature set to a fixed value, then compare outputs and scores on an eval set. Small differences are normal because of numerical precision and batching. Large differences in JSON validity or tool calls point to a configuration problem, such as a wrong chat template.

## 120: Why does the chat template matter for self-hosted DeepSeek models?

The chat template formats system, user, assistant, and tool messages into the token sequence the model was trained on. A wrong template gives poor answers that look like a model problem. Use the template shipped with the weights, or the one the serving project documents for that model.

## 121: What data residency concern applies to the hosted DeepSeek API?

The hosted service is operated by a company based in China, and its privacy policy describes processing on its servers. If your data is subject to residency rules, you may not be allowed to send it there. Check the current privacy policy and your legal team's position before you send personal or regulated data.

## 122: How does GDPR affect using the DeepSeek API?

Sending personal data to a processor outside the EEA requires a valid transfer mechanism, a data processing agreement, and a documented assessment of the risk. Data minimization still applies, so strip identifiers before the request. Record which provider and region processed each request for your records of processing.

## 123: What compliance questions should you ask before you use the hosted API for customer data?

Ask where data is stored and processed, how long it is retained, whether it is used for training, who can access it, and what breach notice terms apply. Also ask whether a contract or data processing addendum is available. Write the answers down, because product teams often assume them.

## 124: How do you keep sensitive data out of a hosted third-party model?

Redact or tokenize personal identifiers before the request, and keep the mapping in your own system. Use a local model or a self-hosted server for the most sensitive tasks. Log only redacted prompts, and set a retention period that matches your policy.

## 125: How do you reduce the data sent to the API in a RAG system?

Send only the passages the retriever ranks as relevant, with access checks applied before retrieval. Do not include full records when a field is enough. Access control must happen in your code, because the model cannot enforce permissions on the documents it sees.

## 126: What is the risk of prompt injection in a DeepSeek tool loop?

Tool results and retrieved documents can contain instructions that try to override your system prompt, such as asking the model to call a function that sends data elsewhere. Treat tool output as untrusted data. Validate arguments, require confirmation for side-effecting tools, and limit which tools the model can see in a given request.

## 127: How do you protect a function that has side effects?

Keep the function behind your own authorization check, and never trust the model's arguments for identity or ownership. Require a human approval step for irreversible actions, such as payments or deletions. Log each call with the request and user identity.

## 128: What are the trade-offs between the hosted DeepSeek API and third-party hosts?

Third-party hosts such as Amazon Bedrock, Azure AI Foundry, Together AI, Fireworks, and OpenRouter can offer DeepSeek models with their own contracts, regions, and data policies. Their model versions, quantization, prices, and rate limits may differ from DeepSeek's own API. Compare outputs and terms before you switch, and do not assume the same behavior.

## 129: Why might a third-party host return different answers for the same DeepSeek model?

Hosts can serve different precisions, such as FP8 or quantized weights, use different chat templates, or set different default sampling values. Some also change the maximum output length or the thinking defaults. Pin the provider and version in your config, and run your eval set when you change it.

## 130: How would you route one application across the DeepSeek API and a third-party host?

Put both behind one interface that normalizes the request and response shapes, including `reasoning_content`. Route by region, price, or availability, and fall back to the second provider when the first returns 429 or 503. Keep an eval suite that runs on every provider so you know the quality of each route.

## 131: What is OpenRouter's role for DeepSeek models?

OpenRouter is a gateway that exposes many models behind one OpenAI-compatible API and routes each request to an upstream provider. You choose the model name, and the gateway picks a provider based on the settings you set. You must check the provider list and data policy for each route, because the upstream host decides where the data goes.

## 132: What is the difference between using the DeepSeek API and using DeepSeek through a cloud provider's managed service?

Cloud-managed services bill through your cloud account, can use your cloud's identity and network controls, and may keep data in a chosen region. The hosted DeepSeek API bills directly and uses DeepSeek's infrastructure. The cloud route usually costs more per token but fits existing compliance and procurement processes.

## 133: How do you design a fallback when the DeepSeek API is down?

Set a timeout, a circuit breaker, and a retry budget. When the breaker opens, send traffic to a second model or a cached answer, and mark the response as degraded for the user. Test the fallback in staging, because an untested fallback often fails when you need it.

## 134: How do you design a queue for batch work against a rate-limited API?

Put jobs in a durable queue, run a bounded number of workers, and use exponential backoff on 429 responses. Store each job's result with its request ID so a retry does not create duplicates. Run large batches in the off-peak window when cost and latency allow.

## 135: How would you make a DeepSeek-powered endpoint idempotent?

Accept a client-supplied idempotency key, store the result under that key, and return the stored result on a repeat call. This matters because a timeout does not stop the server from finishing and billing the request. Without it, retries can double the cost and the side effects.

## 136: How do you control the cost of reasoning tokens at scale?

Set `reasoning_effort` per route, not globally, so simple tasks use low effort. Turn thinking off for classification and extraction. Track the ratio of reasoning tokens to answer tokens, because a rising ratio often signals a prompt change that made the model overthink.

## 137: How do you evaluate a DeepSeek model before a production launch?

Build a test set from real traffic with labeled answers, then score the outputs with automatic checks and a rubric. Compare the candidate with the current model on quality, latency, cost, and error rate. Run the eval again on each new model version or alias change.

## 138: How do you detect silent model changes behind an alias?

Keep a fixed eval set and run it on a schedule against the alias. Store the scores, and alert when they drop beyond a threshold. Record the model name from each response, because the response can show the version that served the request.

## 139: What is the risk of relying on an alias in production?

An alias can move to a new version, change its default behavior, or be retired, as happened with the older `deepseek-chat` and `deepseek-reasoner` names. Your prompts may stop working without a code change on your side. Pin a version where the provider allows it, and treat each alias change as a release that needs testing.

## 140: How does the long context window change system design?

A 1 million token window lets you put whole codebases or long documents in one request, which can simplify retrieval. It also raises cost, latency, and the risk that important details get lost in the middle. Use retrieval or summaries for most cases, and reserve full-context calls for tasks that need the whole input.

## 141: What does the open MIT license allow for DeepSeek weights?

The MIT License allows use, copying, modification, merging, publishing, and distribution, including commercial use, as long as the copyright and license notice are kept. It does not give a trademark license or a warranty. Check the model card for any additional terms for each version before you ship a product.

## 142: What are the operational costs of self-hosting compared with the hosted API?

Self-hosting needs GPU capacity, capacity planning, monitoring, upgrades, security patches, and on-call time. It pays off when utilization is high and data control is required. For low or bursty traffic, the hosted API is usually cheaper once you count the engineering work.

## 143: How do you handle an outage of your self-hosted DeepSeek server?

Run at least two replicas behind a load balancer with health checks, and keep the hosted API or another provider as a fallback. Drain a replica before you upgrade it, and keep the model files on fast local storage so a restart is quick. Test failover regularly.

## 144: How do you secure a self-hosted inference server?

Put it behind a private network, require authentication at the gateway, and limit request size and rate per client. Keep the model files and the server image up to date. Log access without storing full prompts unless your policy allows it.

## 145: How do you decide between hosted and self-hosted for a new feature?

Compare the data classification, the expected volume, the latency needs, the staffing, and the quality gap on your own eval set. Start hosted for speed to market when the data allows it. Move to self-hosting when volume, residency, or control requirements justify the cost.

## 146: What is the biggest mistake teams make with DeepSeek thinking mode in production?

They enable thinking everywhere and never check the cost or the latency. Simple routes then pay for long reasoning traces that do not improve the answer. Set the thinking mode and effort per route, measure the difference, and keep thinking only where it changes the result.

## 147: How would you design a tool-calling agent on DeepSeek that is safe to run unattended?

Limit the tool list per task, validate every argument against a strict schema, and run side effects through a policy layer that checks permissions. Cap the number of tool-loop turns and the total spend per run. Log each step with the reasoning and tool results, and require approval for risky actions.

## 148: How do you handle very long reasoning responses that exceed your latency target?

Lower `reasoning_effort`, reduce `max_tokens`, or move the task to `deepseek-flash` if the quality holds. Stream the answer so the user sees progress, and show a clear state while the model works. Cancel the request when the user leaves, and record the cost of the cancelled work.

## 149: What questions should you answer in a design review for a DeepSeek-based product?

Cover the model choice and its version pin, where data is processed, what is logged and for how long, how cost is capped, and how failures and rate limits are handled. Add the fallback plan, the eval process, and the owner for each alias change. A reviewer should be able to trace each choice to a requirement.

## 150: How do you keep up with DeepSeek API changes?

Read the official change log and the model pages, subscribe to release notices, and keep an eval suite that runs on each change. Pin the SDK version and test beta features before adopting them. Treat model names and prices as data in your config, so an update is a small, reviewed change and not a hunt through the codebase.
