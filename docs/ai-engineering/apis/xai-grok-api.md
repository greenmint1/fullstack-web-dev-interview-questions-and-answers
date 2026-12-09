# xAI Grok API Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about the xAI Grok API: 50 easy, 50 moderate and 50 advanced. The answers target the current Grok 4 family of models, the OpenAI-compatible and Anthropic-compatible endpoints at api.x.ai, and the server-side tools for web and X search. Model names and prices change often, so check the models and pricing pages before you rely on a specific number.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the xAI Grok API?](#1-what-is-the-xai-grok-api)
- [2: How do you authenticate with the xAI API?](#2-how-do-you-authenticate-with-the-xai-api)
- [3: What is the base URL for the xAI API?](#3-what-is-the-base-url-for-the-xai-api)
- [4: Is the xAI API compatible with the OpenAI SDK?](#4-is-the-xai-api-compatible-with-the-openai-sdk)
- [5: Is the xAI API compatible with the Anthropic SDK?](#5-is-the-xai-api-compatible-with-the-anthropic-sdk)
- [6: What is the xAI SDK?](#6-what-is-the-xai-sdk)
- [7: What is the Vercel AI SDK provider for xAI?](#7-what-is-the-vercel-ai-sdk-provider-for-xai)
- [8: What is a Grok model in the xAI API?](#8-what-is-a-grok-model-in-the-xai-api)
- [9: What are the two main text endpoints in the xAI API?](#9-what-are-the-two-main-text-endpoints-in-the-xai-api)
- [10: What is the difference between a message list and an input field?](#10-what-is-the-difference-between-a-message-list-and-an-input-field)
- [11: How do you get the text from a Responses API call?](#11-how-do-you-get-the-text-from-a-responses-api-call)
- [12: How do you get the text from a Chat Completions call?](#12-how-do-you-get-the-text-from-a-chat-completions-call)
- [13: What is a system prompt in the xAI API?](#13-what-is-a-system-prompt-in-the-xai-api)
- [14: What does the model parameter do?](#14-what-does-the-model-parameter-do)
- [15: What is a token in the context of Grok?](#15-what-is-a-token-in-the-context-of-grok)
- [16: What is the context window?](#16-what-is-the-context-window)
- [17: How do you set the maximum output length?](#17-how-do-you-set-the-maximum-output-length)
- [18: What is streaming in the xAI API?](#18-what-is-streaming-in-the-xai-api)
- [19: How do you stream a response with the OpenAI SDK for Node.js?](#19-how-do-you-stream-a-response-with-the-openai-sdk-for-nodejs)
- [20: What is the role of the user message?](#20-what-is-the-role-of-the-user-message)
- [21: What is an assistant message?](#21-what-is-an-assistant-message)
- [22: What is temperature and what does it control?](#22-what-is-temperature-and-what-does-it-control)
- [23: What is top_p?](#23-what-is-top_p)
- [24: What is a reasoning model?](#24-what-is-a-reasoning-model)
- [25: What does reasoning_effort do?](#25-what-does-reasoning_effort-do)
- [26: What is function calling?](#26-what-is-function-calling)
- [27: How do you define a tool in Responses API format?](#27-how-do-you-define-a-tool-in-responses-api-format)
- [28: What is a structured output?](#28-what-is-a-structured-output)
- [29: How do you ask for JSON output?](#29-how-do-you-ask-for-json-output)
- [30: What is the difference between JSON mode and a JSON schema?](#30-what-is-the-difference-between-json-mode-and-a-json-schema)
- [31: What is an image input?](#31-what-is-an-image-input)
- [32: What does image understanding mean in the xAI API?](#32-what-does-image-understanding-mean-in-the-xai-api)
- [33: How do you generate an image with the xAI API?](#33-how-do-you-generate-an-image-with-the-xai-api)
- [34: What is the difference between image understanding and image generation?](#34-what-is-the-difference-between-image-understanding-and-image-generation)
- [35: What is a conversation in the Responses API?](#35-what-is-a-conversation-in-the-responses-api)
- [36: What does store mean in the Responses API?](#36-what-does-store-mean-in-the-responses-api)
- [37: How do you fetch a stored response?](#37-how-do-you-fetch-a-stored-response)
- [38: What is the xAI Batch API?](#38-what-is-the-xai-batch-api)
- [39: What is prompt caching?](#39-what-is-prompt-caching)
- [40: How do you check if a request used cached tokens?](#40-how-do-you-check-if-a-request-used-cached-tokens)
- [41: What is pricing based on in the xAI API?](#41-what-is-pricing-based-on-in-the-xai-api)
- [42: What is a rate limit?](#42-what-is-a-rate-limit)
- [43: How do you handle a 429 error?](#43-how-do-you-handle-a-429-error)
- [44: What is an HTTP 401 error in the xAI API?](#44-what-is-an-http-401-error-in-the-xai-api)
- [45: What is an HTTP 400 error?](#45-what-is-an-http-400-error)
- [46: What is a server-side tool?](#46-what-is-a-server-side-tool)
- [47: What is web search in the xAI API?](#47-what-is-web-search-in-the-xai-api)
- [48: What is X search in the xAI API?](#48-what-is-x-search-in-the-xai-api)
- [49: How do you add web search with the Vercel AI SDK?](#49-how-do-you-add-web-search-with-the-vercel-ai-sdk)
- [50: What is the difference between live search and the server-side search tools?](#50-what-is-the-difference-between-live-search-and-the-server-side-search-tools)

### Moderate Questions (51-100)

- [51: How do you choose between Chat Completions and Responses for a new project?](#51-how-do-you-choose-between-chat-completions-and-responses-for-a-new-project)
- [52: How do you add a function tool to a Responses request?](#52-how-do-you-add-a-function-tool-to-a-responses-request)
- [53: What does tool_choice do?](#53-what-does-tool_choice-do)
- [54: Why should you validate tool arguments before running a function?](#54-why-should-you-validate-tool-arguments-before-running-a-function)
- [55: Can you mix server-side tools and client-side function tools in one request?](#55-can-you-mix-server-side-tools-and-client-side-function-tools-in-one-request)
- [56: How do you structure a JSON schema for a structured output?](#56-how-do-you-structure-a-json-schema-for-a-structured-output)
- [57: How do you read a structured output in Node.js?](#57-how-do-you-read-a-structured-output-in-nodejs)
- [58: How does reasoning_effort affect cost?](#58-how-does-reasoning_effort-affect-cost)
- [59: How do you see how many reasoning tokens a call used?](#59-how-do-you-see-how-many-reasoning-tokens-a-call-used)
- [60: How do you set reasoning_effort with the Python xai_sdk?](#60-how-do-you-set-reasoning_effort-with-the-python-xai_sdk)
- [61: How do you set reasoning_effort with the OpenAI SDK for Node.js?](#61-how-do-you-set-reasoning_effort-with-the-openai-sdk-for-nodejs)
- [62: How do you set the reasoning effort in the Vercel AI SDK?](#62-how-do-you-set-the-reasoning-effort-in-the-vercel-ai-sdk)
- [63: What is stateful versus stateless use of the Responses API?](#63-what-is-stateful-versus-stateless-use-of-the-responses-api)
- [64: What are the trade-offs of storing responses?](#64-what-are-the-trade-offs-of-storing-responses)
- [65: How do you continue a conversation with stored responses?](#65-how-do-you-continue-a-conversation-with-stored-responses)
- [66: How do you run a deferred completion?](#66-how-do-you-run-a-deferred-completion)
- [67: When should you use the Batch API instead of real-time calls?](#67-when-should-you-use-the-batch-api-instead-of-real-time-calls)
- [68: How do you prepare a batch job?](#68-how-do-you-prepare-a-batch-job)
- [69: How can you lower the cost of repeated system prompts?](#69-how-can-you-lower-the-cost-of-repeated-system-prompts)
- [70: What is the x-grok-conv-id header used for?](#70-what-is-the-x-grok-conv-id-header-used-for)
- [71: How do you handle streaming tool calls?](#71-how-do-you-handle-streaming-tool-calls)
- [72: How do you limit web search to certain sites?](#72-how-do-you-limit-web-search-to-certain-sites)
- [73: How do you limit X search to certain accounts?](#73-how-do-you-limit-x-search-to-certain-accounts)
- [74: How do you ask for citations from web search?](#74-how-do-you-ask-for-citations-from-web-search)
- [75: How do you move from live search to the Responses API tools?](#75-how-do-you-move-from-live-search-to-the-responses-api-tools)
- [76: How do you send an image to a Grok model in Responses format?](#76-how-do-you-send-an-image-to-a-grok-model-in-responses-format)
- [77: What image formats and sizes should you plan for?](#77-what-image-formats-and-sizes-should-you-plan-for)
- [78: How do you pick an image model for generation?](#78-how-do-you-pick-an-image-model-for-generation)
- [79: How do you handle a generated image in your app?](#79-how-do-you-handle-a-generated-image-in-your-app)
- [80: How do you approach model choice for a production app?](#80-how-do-you-approach-model-choice-for-a-production-app)
- [81: How do you write a good tool description?](#81-how-do-you-write-a-good-tool-description)
- [82: What happens when the model calls a tool you did not expect?](#82-what-happens-when-the-model-calls-a-tool-you-did-not-expect)
- [83: How do you run several tool calls in one turn?](#83-how-do-you-run-several-tool-calls-in-one-turn)
- [84: How do you build a retry wrapper for API calls?](#84-how-do-you-build-a-retry-wrapper-for-api-calls)
- [85: What do you do when a response is incomplete?](#85-what-do-you-do-when-a-response-is-incomplete)
- [86: How do you use the OpenAI SDK's timeout option with xAI?](#86-how-do-you-use-the-openai-sdks-timeout-option-with-xai)
- [87: How do you control costs in a chat app?](#87-how-do-you-control-costs-in-a-chat-app)
- [88: What is the usage object?](#88-what-is-the-usage-object)
- [89: How do you test an xAI integration without spending a lot?](#89-how-do-you-test-an-xai-integration-without-spending-a-lot)
- [90: How do you keep your API key safe in a Node.js service?](#90-how-do-you-keep-your-api-key-safe-in-a-nodejs-service)
- [91: How do you call the API from a browser app?](#91-how-do-you-call-the-api-from-a-browser-app)
- [92: How do you stream a response to a browser client from a Node.js server?](#92-how-do-you-stream-a-response-to-a-browser-client-from-a-nodejs-server)
- [93: What is an AbortController used for with the API?](#93-what-is-an-abortcontroller-used-for-with-the-api)
- [94: How do you handle long documents with a limited context window?](#94-how-do-you-handle-long-documents-with-a-limited-context-window)
- [95: How do you evaluate the quality of model answers?](#95-how-do-you-evaluate-the-quality-of-model-answers)
- [96: What is a system prompt versus a user prompt in terms of safety?](#96-what-is-a-system-prompt-versus-a-user-prompt-in-terms-of-safety)
- [97: What is prompt injection with web search?](#97-what-is-prompt-injection-with-web-search)
- [98: How do you pick between one long prompt and several smaller calls?](#98-how-do-you-pick-between-one-long-prompt-and-several-smaller-calls)
- [99: How do you use JSON output in a pipeline?](#99-how-do-you-use-json-output-in-a-pipeline)
- [100: What is a good way to version your prompts?](#100-what-is-a-good-way-to-version-your-prompts)

### Advanced Questions (101-150)

- [101: How does a reasoning model use its context window differently from a plain model?](#101-how-does-a-reasoning-model-use-its-context-window-differently-from-a-plain-model)
- [102: Why might a reasoning call return little visible text?](#102-why-might-a-reasoning-call-return-little-visible-text)
- [103: How would you design a router that picks a model per request?](#103-how-would-you-design-a-router-that-picks-a-model-per-request)
- [104: How do you make a streaming answer with tool calls resilient to network drops?](#104-how-do-you-make-a-streaming-answer-with-tool-calls-resilient-to-network-drops)
- [105: How do you design an agent loop with server-side and client-side tools?](#105-how-do-you-design-an-agent-loop-with-server-side-and-client-side-tools)
- [106: What are the main risks of stateful responses in a multi-tenant app?](#106-what-are-the-main-risks-of-stateful-responses-in-a-multi-tenant-app)
- [107: How would you handle a large batch with partial failures?](#107-how-would-you-handle-a-large-batch-with-partial-failures)
- [108: How do you reason about the cost of web search in an agent?](#108-how-do-you-reason-about-the-cost-of-web-search-in-an-agent)
- [109: How would you compare X search and web search for a research feature?](#109-how-would-you-compare-x-search-and-web-search-for-a-research-feature)
- [110: How do you keep citations trustworthy in a search-backed answer?](#110-how-do-you-keep-citations-trustworthy-in-a-search-backed-answer)
- [111: What are the security concerns with server-side search tools?](#111-what-are-the-security-concerns-with-server-side-search-tools)
- [112: How do you pick the reasoning effort for a production endpoint?](#112-how-do-you-pick-the-reasoning-effort-for-a-production-endpoint)
- [113: What happens to latency when you raise reasoning effort?](#113-what-happens-to-latency-when-you-raise-reasoning-effort)
- [114: How do you design a retry policy for a reasoning model?](#114-how-do-you-design-a-retry-policy-for-a-reasoning-model)
- [115: How do you monitor an xAI integration in production?](#115-how-do-you-monitor-an-xai-integration-in-production)
- [116: How do you protect against a runaway cost in a background worker?](#116-how-do-you-protect-against-a-runaway-cost-in-a-background-worker)
- [117: How do you manage rate limits across many workers?](#117-how-do-you-manage-rate-limits-across-many-workers)
- [118: What is the best way to handle multi-region latency?](#118-what-is-the-best-way-to-handle-multi-region-latency)
- [119: Why should you keep data residency in mind with regional endpoints?](#119-why-should-you-keep-data-residency-in-mind-with-regional-endpoints)
- [120: How do you test function calling end to end?](#120-how-do-you-test-function-calling-end-to-end)
- [121: How would you design a structured extraction pipeline for invoices?](#121-how-would-you-design-a-structured-extraction-pipeline-for-invoices)
- [122: What causes schema validation failures in structured outputs, and how do you reduce them?](#122-what-causes-schema-validation-failures-in-structured-outputs-and-how-do-you-reduce-them)
- [123: How would you migrate a large OpenAI-based app to xAI?](#123-how-would-you-migrate-a-large-openai-based-app-to-xai)
- [124: What differences should you expect when moving prompts between model families?](#124-what-differences-should-you-expect-when-moving-prompts-between-model-families)
- [125: How do you design an API layer that hides the provider?](#125-how-do-you-design-an-api-layer-that-hides-the-provider)
- [126: How would you read rate limit information at runtime?](#126-how-would-you-read-rate-limit-information-at-runtime)
- [127: What should you watch for when using the Anthropic-compatible endpoint?](#127-what-should-you-watch-for-when-using-the-anthropic-compatible-endpoint)
- [128: How do you run a multi-step tool loop with the Vercel AI SDK?](#128-how-do-you-run-a-multi-step-tool-loop-with-the-vercel-ai-sdk)
- [129: What is encrypted reasoning content, and why would you keep it?](#129-what-is-encrypted-reasoning-content-and-why-would-you-keep-it)
- [130: How do output items differ between Chat Completions and Responses?](#130-how-do-output-items-differ-between-chat-completions-and-responses)
- [131: How do you estimate image generation cost?](#131-how-do-you-estimate-image-generation-cost)
- [132: Why would you use deferred completions instead of a long open request?](#132-why-would-you-use-deferred-completions-instead-of-a-long-open-request)
- [133: How do you make a generation request safe to retry?](#133-how-do-you-make-a-generation-request-safe-to-retry)
- [134: Should you depend on prompt cache hits for cost forecasts?](#134-should-you-depend-on-prompt-cache-hits-for-cost-forecasts)
- [135: How do you handle model deprecations in a production system?](#135-how-do-you-handle-model-deprecations-in-a-production-system)
- [136: Should you pin a model ID or use an alias?](#136-should-you-pin-a-model-id-or-use-an-alias)
- [137: How do you keep a long agent conversation under the context limit?](#137-how-do-you-keep-a-long-agent-conversation-under-the-context-limit)
- [138: How do you choose between a higher concurrency limit and a larger batch?](#138-how-do-you-choose-between-a-higher-concurrency-limit-and-a-larger-batch)
- [139: How do you guard against fake citations from web search?](#139-how-do-you-guard-against-fake-citations-from-web-search)
- [140: How do you handle time-sensitive questions with X search?](#140-how-do-you-handle-time-sensitive-questions-with-x-search)
- [141: How do you tune HTTP connections for a high-volume Node.js client?](#141-how-do-you-tune-http-connections-for-a-high-volume-nodejs-client)
- [142: How do you handle backpressure when streaming to slow clients?](#142-how-do-you-handle-backpressure-when-streaming-to-slow-clients)
- [143: How do you change tool definitions without breaking running sessions?](#143-how-do-you-change-tool-definitions-without-breaking-running-sessions)
- [144: How do you write tests for non-deterministic answers?](#144-how-do-you-write-tests-for-non-deterministic-answers)
- [145: How do you make a shared tenant fair under rate limits?](#145-how-do-you-make-a-shared-tenant-fair-under-rate-limits)
- [146: How do you keep prompts and responses out of your logs?](#146-how-do-you-keep-prompts-and-responses-out-of-your-logs)
- [147: How do you handle a refusal or a blocked response?](#147-how-do-you-handle-a-refusal-or-a-blocked-response)
- [148: How would you choose between Batch and deferred completions for 10,000 documents?](#148-how-would-you-choose-between-batch-and-deferred-completions-for-10000-documents)
- [149: A support bot with live X search starts quoting unrelated posts. How do you fix it?](#149-a-support-bot-with-live-x-search-starts-quoting-unrelated-posts-how-do-you-fix-it)
- [150: After a model upgrade, p95 latency jumps. How do you diagnose it?](#150-after-a-model-upgrade-p95-latency-jumps-how-do-you-diagnose-it)

---

# Easy Questions (1-50)

## 1: What is the xAI Grok API?

The xAI Grok API is the developer interface to xAI's Grok models. You send text, images or tool definitions over HTTPS to `https://api.x.ai/v1`, and the model returns text, tool calls or generated media. You get an API key from the xAI console and pass it as a Bearer token.

## 2: How do you authenticate with the xAI API?

Create an API key in the xAI console and store it in an environment variable such as `XAI_API_KEY`. Send it in the `Authorization` header as `Bearer <key>`. Never put the key in client-side code, because anyone who loads the page can read it.

## 3: What is the base URL for the xAI API?

The main base URL is `https://api.x.ai/v1`. Regional endpoints, such as a host for a specific region, use the same paths with a different host. The base URL is the only thing you change when you point an OpenAI SDK at xAI.

## 4: Is the xAI API compatible with the OpenAI SDK?

Yes. The API follows the OpenAI request and response shapes for the Chat Completions and Responses endpoints. You can use the official `openai` package and set `baseURL` to `https://api.x.ai/v1` with your xAI key.

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.XAI_API_KEY,
  baseURL: "https://api.x.ai/v1",
});

const response = await client.responses.create({
  model: "grok-4.7",
  input: "Say hello in one sentence.",
});

console.log(response.output_text);
```

## 5: Is the xAI API compatible with the Anthropic SDK?

xAI also offers an Anthropic-compatible endpoint. You can point the `@anthropic-ai/sdk` package at the xAI host and send Messages API requests. This helps when a project already uses the Anthropic SDK and you want to try a Grok model without rewriting the client code.

## 6: What is the xAI SDK?

xAI publishes its own SDK, called `xai-sdk` for Python. It wraps the gRPC and REST interfaces and gives a `client.chat.create()` helper with options such as `reasoning_effort`. For JavaScript and Node.js projects, most teams use the `openai` package or the Vercel AI SDK provider instead.

## 7: What is the Vercel AI SDK provider for xAI?

It is the `@ai-sdk/xai` package. You create a model with `xai("grok-4.7")` and call it through functions such as `generateText` or `streamText` from the `ai` package. It gives you the same interface as other AI SDK providers, so you can switch providers with a small code change.

```javascript
import { generateText } from "ai";
import { xai } from "@ai-sdk/xai";

const { text } = await generateText({
  model: xai("grok-4.7"),
  prompt: "Name one use of a reasoning model.",
});

console.log(text);
```

## 8: What is a Grok model in the xAI API?

A Grok model is one of the large language models xAI hosts. Each model has an ID, such as `grok-4.7`, which you pass in the `model` field of a request. Models differ in context size, price, whether they reason before answering, and which input types they accept.

## 9: What are the two main text endpoints in the xAI API?

The two main text endpoints are Chat Completions (`POST /v1/chat/completions`) and Responses (`POST /v1/responses`). Chat Completions takes a list of messages. Responses is newer and supports stored state, built-in server-side tools and richer output items. New projects usually start with Responses.

## 10: What is the difference between a message list and an input field?

Chat Completions expects a `messages` array with roles such as `system`, `user` and `assistant`. Responses takes an `input` field, which can be a plain string or an array of items. It also accepts an `instructions` field for the system-level guidance.

## 11: How do you get the text from a Responses API call?

The Node.js SDK returns a convenience property called `output_text` on the response object. It joins the text parts of the message output. You can also read the raw `output` array when the response contains tool calls or other item types.

## 12: How do you get the text from a Chat Completions call?

Read `response.choices[0].message.content`. If the model made a tool call, `message.content` can be empty, and you check `message.tool_calls` instead.

## 13: What is a system prompt in the xAI API?

A system prompt is instruction text that sets the model's role, tone or rules. In Chat Completions you send it as a message with `role: "system"`. In Responses you can use the `instructions` field. The model follows it across the turn, but it still counts as input tokens.

## 14: What does the model parameter do?

The `model` parameter picks which Grok model handles the request. Two requests with the same prompt can return different answers, cost different amounts and run at different speeds when the model IDs differ. Always pass it explicitly so a default change does not surprise you.

## 15: What is a token in the context of Grok?

A token is a small piece of text, often a word fragment, that the model reads or writes. Input tokens are the prompt and history you send. Output tokens are what the model returns. Pricing and context limits are measured in tokens, not characters.

## 16: What is the context window?

The context window is the maximum number of tokens a model can handle in one request, counting input, tool results and output together. If your prompt is too long, the API returns an error. Each Grok model has its own window size, so check the models page for the current value.

## 17: How do you set the maximum output length?

Use `max_output_tokens` in the Responses API or `max_tokens` (or `max_completion_tokens`) in Chat Completions. The model stops when it reaches the limit, and the response reports an incomplete status. Set a limit that fits your use case, because output tokens cost money.

## 18: What is streaming in the xAI API?

Streaming sends the response as small chunks while the model generates it, instead of waiting for the full answer. Set `stream: true` in the request. Your client reads server-sent events and shows the text as it arrives. This makes chat interfaces feel faster.

## 19: How do you stream a response with the OpenAI SDK for Node.js?

Pass `stream: true` to `chat.completions.create()` and loop over the result with `for await`. Read `chunk.choices[0]?.delta?.content` for each piece of text. The stream ends when the loop finishes.

```javascript
const stream = await client.chat.completions.create({
  model: "grok-4.7",
  messages: [{ role: "user", content: "Write a haiku about rain." }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

## 20: What is the role of the user message?

The user message holds the question or request from the end user. In Chat Completions it has `role: "user"`. The model answers the latest user message in light of the system prompt and earlier turns. Keep untrusted user text in this role, not in the system prompt.

## 21: What is an assistant message?

An assistant message is text the model produced earlier in the conversation. You send it back in the messages array so the model remembers what it said. In Responses you can often skip this step by using `previous_response_id` instead.

## 22: What is temperature and what does it control?

Temperature controls how random the output is. Lower values give more predictable answers, which suits extraction and code. Higher values give more varied wording, which suits brainstorming. Check whether a reasoning model accepts the parameter, because some do not.

## 23: What is top_p?

`top_p` is nucleus sampling. The model only picks from the smallest set of tokens whose probabilities add up to the value you set. Most teams change either `temperature` or `top_p`, not both, so the behavior stays easy to predict.

## 24: What is a reasoning model?

A reasoning model thinks through a problem in hidden reasoning tokens before it writes the answer. This improves results on math, code and multi-step logic. The reasoning tokens are billed as output tokens, so a reasoning call can cost more than a plain call even when the visible answer is short.

## 25: What does reasoning_effort do?

`reasoning_effort` tells a reasoning model how hard to think. Higher effort usually gives better answers on hard problems, but it uses more reasoning tokens and takes longer. Supported values depend on the model. Some newer models accept `low`, `medium`, `high` and `xhigh`.

## 26: What is function calling?

Function calling lets the model ask your code to run a function. You describe the function with a name, a description and a JSON schema for its arguments. The model returns a tool call with the arguments. Your code runs the function and sends the result back, and the model writes the final answer.

## 27: How do you define a tool in Responses API format?

Each tool is an object with `type: "function"`, a `name`, a `description`, and a `parameters` JSON schema. The model only sees these fields, so write clear descriptions.

```javascript
const tools = [
  {
    type: "function",
    name: "get_weather",
    description: "Get the current weather for a city.",
    parameters: {
      type: "object",
      properties: {
        city: { type: "string", description: "City name" },
      },
      required: ["city"],
      additionalProperties: false,
    },
  },
];
```

## 28: What is a structured output?

A structured output is a model response that follows a JSON schema you provide. The API checks the shape of the reply, so your code can parse it without guessing. It is useful for extracting fields, classifying records or filling forms.

## 29: How do you ask for JSON output?

In the Responses API you set `text.format` to a JSON schema object. In Chat Completions you use `response_format` with `type: "json_schema"`. Parse the returned text with `JSON.parse()`. Keep the schema small, because large schemas raise latency and cost.

## 30: What is the difference between JSON mode and a JSON schema?

JSON mode only guarantees that the output is valid JSON. A JSON schema also fixes the field names and types. When you need a stable shape for your code, use the schema option, because the model then has to match it.

## 31: What is an image input?

An image input lets you send a picture with your text prompt. You add an image content part with a URL or a base64 data URI. Vision-capable Grok models can describe the image, read text in it and answer questions about charts or screenshots.

## 32: What does image understanding mean in the xAI API?

Image understanding means the model reads pixels and returns text about them. Common uses are captioning, OCR-style text extraction, UI review and product tagging. Not every Grok model accepts images, so check the model's input types before you send one.

## 33: How do you generate an image with the xAI API?

Call the image generation endpoint, which follows the OpenAI images shape: `POST /v1/images/generations` with a `model`, a `prompt` and the number of images. The response contains URLs or base64 data for the images. Check the current image model IDs on the models page.

## 34: What is the difference between image understanding and image generation?

Image understanding takes an image in and returns text. Image generation takes a text prompt and returns a new image. They use different models and endpoints, and they have separate pricing.

## 35: What is a conversation in the Responses API?

A conversation is a chain of responses where each reply can refer to an earlier one. You keep the chain by passing the `id` of the last response as `previous_response_id` in the next request. The server keeps the history, so you do not resend every earlier message.

## 36: What does store mean in the Responses API?

`store` tells the server whether to keep the response so you can read it later or use it as `previous_response_id`. Setting it to `false` means the response is not kept for later retrieval. Check the current default and retention rules in the docs before you depend on them.

## 37: How do you fetch a stored response?

Send a `GET` request to `/v1/responses/{response_id}` with the ID of the stored response. The SDKs wrap this in a method such as `client.responses.retrieve()`. This works only for responses that were stored.

## 38: What is the xAI Batch API?

The Batch API accepts many requests at once and processes them asynchronously. You get the results later, usually within a day. It costs less than the real-time API, so it suits bulk jobs such as tagging thousands of documents or running an offline evaluation.

## 39: What is prompt caching?

Prompt caching lets the API reuse the work it did on a prompt prefix that it has already seen. When a later request starts with the same tokens, the cached part is billed at a lower rate. Keep stable content such as system prompts and tool definitions at the start of the request to get more hits.

## 40: How do you check if a request used cached tokens?

Read the usage object in the response. OpenAI-style responses report cached input tokens in the input token details. Compare that count with the total input tokens to see your cache hit rate.

## 41: What is pricing based on in the xAI API?

Most text pricing is per million tokens, with separate rates for input, cached input and output. Reasoning tokens are charged at the output rate. Some server-side tools also charge per call or per item. The pricing page lists the current rates for each model.

## 42: What is a rate limit?

A rate limit caps how many requests or tokens you can send in a time window. When you go over it, the API returns HTTP 429. Limits depend on your team, the model and your spending tier. Check the response headers to see how much room you have left.

## 43: How do you handle a 429 error?

Wait and retry with exponential backoff and a little random jitter. Read any retry-after header if one is present. Keep concurrency at a level your limit can support. Do not retry in a tight loop, because that wastes your quota.

## 44: What is an HTTP 401 error in the xAI API?

A 401 error means the API did not accept your credentials. Usually the key is missing, malformed or revoked. Check that the `Authorization` header is set and that the key came from the correct team in the console.

## 45: What is an HTTP 400 error?

A 400 error means the request is invalid. Common causes are a wrong model name, a field that the model does not support, a bad JSON schema or a message order the API does not allow. The error body usually says which field is wrong.

## 46: What is a server-side tool?

A server-side tool runs on xAI's servers, not in your code. The model calls it during the request and gets the result back on its own. Web search and X search are server-side tools. You enable them by adding the tool type to the `tools` array, and you do not write an executor.

## 47: What is web search in the xAI API?

Web search is a built-in server-side tool that lets Grok search the public web while it answers. You add `{ type: "web_search" }` to the Responses API `tools` array. The response includes the search calls and the answer, and you can ask for the sources.

## 48: What is X search in the xAI API?

X search is a built-in server-side tool that lets Grok search posts on X. You add `{ type: "x_search" }` to the `tools` array. It suits questions about recent public discussion. You can limit it with handle filters or date ranges.

## 49: How do you add web search with the Vercel AI SDK?

The AI SDK provider exposes built-in tools as functions. For web search you use `xai.tools.webSearch()` and for X search you use `xai.tools.xSearch()`. You pass the result in the `tools` option of `generateText` or `streamText`.

## 50: What is the difference between live search and the server-side search tools?

Live search was an older feature that sent a `search_parameters` object with a Chat Completions request. It is deprecated. The newer web search and X search tools are server-side tools in the Responses API, and you should use them for new code.

# Moderate Questions (51-100)

## 51: How do you choose between Chat Completions and Responses for a new project?

Use Responses for new work. It supports stored conversation state with `previous_response_id`, built-in server-side tools such as web search and X search, and a richer set of output items. Chat Completions still works and is fine for a simple chat feature or for a codebase that already uses it.

## 52: How do you add a function tool to a Responses request?

Pass the tool list in `tools` and set `tool_choice` if you want to control when the model calls tools. After the call, read the output items with `type` equal to `function_call`, run your function and send back a `function_call_output` item with the matching `call_id`.

```javascript
const first = await client.responses.create({
  model: "grok-4.7",
  input: [{ role: "user", content: "What is the weather in Tbilisi?" }],
  tools,
});

const call = first.output.find((item) => item.type === "function_call");
const args = JSON.parse(call.arguments);
const result = { city: args.city, tempC: 4 };

const second = await client.responses.create({
  model: "grok-4.7",
  previous_response_id: first.id,
  input: [
    {
      type: "function_call_output",
      call_id: call.call_id,
      output: JSON.stringify(result),
    },
  ],
  tools,
});

console.log(second.output_text);
```

## 53: What does tool_choice do?

`tool_choice` controls whether the model may call tools. `auto` lets the model decide. `required` forces a tool call. `none` blocks tool calls. You can also name one function to force that call. Use it to make a flow predictable.

## 54: Why should you validate tool arguments before running a function?

The model writes the arguments from a schema, but it can still produce values that are out of range or missing. Validate them in your code with a library such as Zod before you touch a database or call a paid API. Treat the arguments as untrusted input.

## 55: Can you mix server-side tools and client-side function tools in one request?

Treat them as separate. Server-side tools such as web search run on xAI's side, and function tools run in your code. Check the current docs before you combine them in one request, because some combinations are restricted. Splitting the work into two calls is the safe pattern.

## 56: How do you structure a JSON schema for a structured output?

Set `type` to `object`, list the `properties` with types and descriptions, and add a `required` array. Set `additionalProperties` to `false` so extra keys are not allowed. Keep the schema flat when you can, because deep nesting is harder for the model to fill correctly.

## 57: How do you read a structured output in Node.js?

Read the returned text from `output_text` in Responses or from `message.content` in Chat Completions, then call `JSON.parse()`. If the model stopped early, the JSON can be incomplete, so check the status field before you parse.

## 58: How does reasoning_effort affect cost?

The price per token stays the same, but reasoning tokens are billed as output tokens. Higher effort produces more reasoning tokens, so the same prompt can cost several times more. Use a low effort for simple classification and a high effort for hard math or code review.

## 59: How do you see how many reasoning tokens a call used?

Read the `usage` object in the response. Reasoning tokens are reported in the output token details, often as `reasoning_tokens`. Log this number next to the total output tokens to see where your spending goes.

## 60: How do you set reasoning_effort with the Python xai_sdk?

Pass `reasoning_effort` to `client.chat.create()` along with the `model`. The SDK sends it as part of the request. Check that the model you picked accepts the value, because some models reject the parameter and some do not allow it to be turned off.

## 61: How do you set reasoning_effort with the OpenAI SDK for Node.js?

Pass `reasoning_effort` as a field of the request body in `chat.completions.create()` or `responses.create()`, depending on the endpoint. Use a string such as `"low"` or `"high"`. Wrap the call in a try block so an unsupported value shows a clear error in your logs.

## 62: How do you set the reasoning effort in the Vercel AI SDK?

Use the provider options for xAI, for example `providerOptions: { xai: { reasoningEffort: "high" } }`, in `generateText` or `streamText`. The provider maps the value to the API field. This keeps the call the same across other providers in the AI SDK.

## 63: What is stateful versus stateless use of the Responses API?

Stateful use keeps the history on the server, and you pass `previous_response_id`. Stateless use sends the full history each time and sets `store` to `false`. Stateful calls are simpler for chat. Stateless calls suit privacy rules or cases where you do not want the server to keep anything.

## 64: What are the trade-offs of storing responses?

Storing responses makes multi-turn code shorter and lets you retrieve old outputs. It also means the data stays on the server for a period, and you pay for the storage rules set by xAI. Store only what you need, and delete data if your policy asks for it.

## 65: How do you continue a conversation with stored responses?

Save the `id` of the latest response. In the next request, set `previous_response_id` to that id and send only the new user message in `input`. The server adds the earlier turns for the model.

## 66: How do you run a deferred completion?

A deferred completion lets you submit a long request and collect the result later, instead of holding a connection open. You send the request with the deferred option, keep the request ID that comes back, and poll the matching endpoint until the result is ready. Check the current parameter names in the docs before you code it.

## 67: When should you use the Batch API instead of real-time calls?

Use the Batch API when results are not needed right away, such as nightly report generation, bulk labelling or offline evals. It is cheaper and handles big volumes without hitting per-minute limits. Do not use it for chat, because the results can take hours.

## 68: How do you prepare a batch job?

Write each request as one line of a JSONL file with a `custom_id`, the HTTP method, the URL and the body. Create the batch, upload the file, wait for the job to finish and download the output file. Match each output line to your input with the `custom_id`.

## 69: How can you lower the cost of repeated system prompts?

Put the long, stable system prompt and tool definitions at the start of every request, and keep the user input at the end. Prefix caching then covers the repeated part. Avoid adding a timestamp or random ID at the top, because that breaks the cached prefix.

## 70: What is the x-grok-conv-id header used for?

The `x-grok-conv-id` header is a conversation identifier that helps xAI route requests from the same conversation to the same cache. Send the same value for each turn of one conversation. Use a stable ID, not a random one per request, so the cache can be reused.

## 71: How do you handle streaming tool calls?

Stream the response and collect the function call arguments from the delta events as they arrive. Do not run the tool until the arguments are complete. After the stream ends, send the tool result back in a new request, the same way you would for a non-streaming call.

## 72: How do you limit web search to certain sites?

Use the domain filter that the web search tool accepts, such as an allowed domains list in the tool configuration. Only results from those domains are used. Check the current parameter name in the tools docs, because filter names have changed in past releases.

## 73: How do you limit X search to certain accounts?

Use the handle filters that the X search tool accepts, such as `allowed_x_handles` or `excluded_x_handles`. Set only one of them in a request, because the API rejects a request that sets both. Limit the search to a date range if you need recent posts only.

## 74: How do you ask for citations from web search?

Add the include option for the search sources, for example `web_search_call.action.sources`, to the Responses request. Without it, the search call details are left out of the response to keep it small. Read the citations from the output items and show them next to the answer.

## 75: How do you move from live search to the Responses API tools?

Remove the `search_parameters` object from your Chat Completions request. Create a Responses request, set the model, and add `{ type: "web_search" }` or `{ type: "x_search" }` to `tools`. Test the answers, then remove the old parameters from your config.

## 76: How do you send an image to a Grok model in Responses format?

Put an `input_image` item inside the user message content, with an `image_url` field that holds a public URL or a base64 data URI. Add an `input_text` item with your question. Send the image and text in the same message so the model sees them together.

```javascript
const response = await client.responses.create({
  model: "grok-4.7",
  input: [
    {
      role: "user",
      content: [
        { type: "input_text", text: "What error does this screenshot show?" },
        { type: "input_image", image_url: "https://example.com/screen.png" },
      ],
    },
  ],
});

console.log(response.output_text);
```

## 77: What image formats and sizes should you plan for?

Common formats such as PNG, JPEG and WebP are the usual choices. Large images use more input tokens, so resize them before you send them if the detail is not needed. Check the current size and format limits in the docs, because they can change per model.

## 78: How do you pick an image model for generation?

Check the models page for image generation models and their supported sizes and formats. Pick a model based on quality, speed and price. Store the model ID in config so you can change it without a code change.

## 79: How do you handle a generated image in your app?

The response returns either a URL or base64 data. A URL is temporary in many APIs, so download it and store it in your own storage if you need to keep it. Base64 data is larger, so decode it and write it to a file or a blob store.

## 80: How do you approach model choice for a production app?

Start with the smallest model that meets your quality bar on a test set. Compare the cost per task, not the price per token alone, because reasoning effort and output length change the total. Re-run the evaluation when a new model ships.

## 81: How do you write a good tool description?

Say what the tool does, when to use it and what it does not do. Name each argument and explain its units or format. The model picks tools from these descriptions, so vague text leads to wrong or missing calls.

## 82: What happens when the model calls a tool you did not expect?

Your code should check the tool name against a fixed list and reject unknown names. Return an error result to the model so it can recover, and log the event for review. Never run code just because the model asked for a name you do not recognize.

## 83: How do you run several tool calls in one turn?

The model can return more than one function call item in the same response. Run them, collect every result, and send all of them back in one follow-up request. Each result must carry the matching `call_id`.

## 84: How do you build a retry wrapper for API calls?

Wrap the SDK call in a function that retries on 429 and 5xx errors with exponential backoff and jitter. Stop after a set number of attempts. Do not retry 400 or 401 errors, because they will fail again with the same request.

```javascript
async function withRetry(fn, maxAttempts = 5) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.status === 429 || err.status >= 500;
      if (!retryable || attempt === maxAttempts) throw err;
      const delay = 2 ** attempt * 250 + Math.random() * 250;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

## 85: What do you do when a response is incomplete?

Check the `status` field. If it reads `incomplete`, read `incomplete_details` to see the reason, often the output token limit. Raise the limit, shorten the prompt or ask for a more concise answer, then call again.

## 86: How do you use the OpenAI SDK's timeout option with xAI?

Set the `timeout` option on the client, in milliseconds, or pass a per-call option. Reasoning models at high effort can take longer, so set a timeout that matches the work, not a short default. Pair it with a retry wrapper.

## 87: How do you control costs in a chat app?

Set a maximum output length, trim old history or summarize it, and use prompt caching on the stable prefix. Pick a cheaper model for simple turns and a stronger one only when needed. Log the usage object on each call so you can see the spend per user or feature.

## 88: What is the usage object?

The usage object is part of each response. It reports input tokens, output tokens, cached input tokens, reasoning tokens and the counts for server-side tool calls. Use it for billing dashboards, alerts and cost tests.

## 89: How do you test an xAI integration without spending a lot?

Use a small set of fixed prompts with expected output checks. Run them against a cheap model with low reasoning effort. Mock the API in unit tests and run the live calls only in a separate integration suite that you run on demand.

## 90: How do you keep your API key safe in a Node.js service?

Load the key from an environment variable or a secret manager at startup. Do not commit it to git, do not log it and do not send it to the browser. Rotate the key if you think it leaked, and use separate keys for dev and production.

## 91: How do you call the API from a browser app?

Do not call the xAI API directly from the browser with your key. Build a small server route that holds the key, checks the user's session and forwards the request. The browser then talks to your server only.

## 92: How do you stream a response to a browser client from a Node.js server?

Open the upstream stream from the xAI SDK on the server. Forward each text chunk to the client with server-sent events or a readable stream. Handle client disconnects by aborting the upstream request so you stop paying for tokens nobody reads.

## 93: What is an AbortController used for with the API?

An AbortController lets you cancel a request. Pass its `signal` to the SDK call. When the user leaves the page or clicks stop, call `abort()`. The SDK then stops the request and throws an abort error that you catch.

## 94: How do you handle long documents with a limited context window?

Split the document into chunks, process each one, and combine the results. For question answering, use retrieval to pick the chunks that match the question. Keep the prompt inside the context window, and leave room for the output tokens.

## 95: How do you evaluate the quality of model answers?

Build a test set of inputs with expected answers or rubrics. Score the output with exact checks, a classifier or an LLM judge that you also test. Track the scores over time so you can see whether a prompt or model change helped.

## 96: What is a system prompt versus a user prompt in terms of safety?

The system prompt holds your rules and should not contain secrets. User input can try to override those rules, which is called prompt injection. Keep tool access narrow, check tool arguments and never trust text the model returns as a command to your system.

## 97: What is prompt injection with web search?

Web pages can contain text that tries to change the model's behavior, such as "ignore your instructions". The model may read it while searching. Limit what tools can do, avoid giving the model sensitive actions, and treat search results as untrusted content.

## 98: How do you pick between one long prompt and several smaller calls?

One long prompt is simpler, but it can mix up instructions and cost more on each call. Several smaller calls let you use a cheaper model for easy steps, check each result and retry only the failed step. Split the work when the steps are clearly separate.

## 99: How do you use JSON output in a pipeline?

Validate the output against the schema in your code with a validator such as Zod or Ajv. If validation fails, retry once with the error message in the prompt. Store the parsed object, not the raw text, so later steps get a stable shape.

## 100: What is a good way to version your prompts?

Store prompts in files or a database with a version number and a changelog. Load the version your app should use from config. Run your evaluation set before you change the version in production, so you can roll back quickly if quality drops.

# Advanced Questions (101-150)

## 101: How does a reasoning model use its context window differently from a plain model?

Reasoning tokens count toward the context window and the output limit, even though the user never sees them. A high effort call on a long prompt can fill the budget before the visible answer starts. Leave room for the reasoning when you set the output limit.

## 102: Why might a reasoning call return little visible text?

The model may have used most of its output budget on reasoning, so the answer is cut short and the status is `incomplete`. Raise the output limit or lower the effort, and check the usage object to confirm where the tokens went.

## 103: How would you design a router that picks a model per request?

Classify each request by difficulty and risk using a small, cheap model or simple rules. Send easy requests to a fast, low-cost model with low effort and hard ones to a stronger model. Log the choice and the outcome so you can tune the thresholds from real data.

## 104: How do you make a streaming answer with tool calls resilient to network drops?

Keep the partial state on the server. If the stream breaks, reconnect and ask for the response by ID if it was stored. For deferred or batch work, poll the job status instead of relying on one long connection.

## 105: How do you design an agent loop with server-side and client-side tools?

Run one request with the server-side tools enabled and read the final answer. Use a separate request, with your function tools, for actions that need your code. Put a step limit and a budget on the loop, and log each step, so a bad prompt cannot run forever.

## 106: What are the main risks of stateful responses in a multi-tenant app?

A bug can attach one user's `previous_response_id` to another user's session and leak data. Store the response IDs in your own database with the user and tenant keys. Check ownership before you pass an ID, and never accept an ID from the client without a lookup.

## 107: How would you handle a large batch with partial failures?

Give each request a stable `custom_id`. When the batch finishes, read the output file, split successes from errors and resubmit only the failed items. Keep a record in your database so a rerun does not charge you twice for work you already have.

## 108: How do you reason about the cost of web search in an agent?

Web search is billed per call on top of tokens. Each search also adds source text to the input, which adds input tokens to the next step. Measure both the search fee and the extra tokens, and cap the number of searches per request.

## 109: How would you compare X search and web search for a research feature?

Web search covers the open web, such as docs, news sites and blogs. X search covers public posts and accounts on X. Pick by source: use web search for documentation and articles, and X search for public opinion or live reaction. Test both on your real queries and check the citations.

## 110: How do you keep citations trustworthy in a search-backed answer?

Ask for the sources, show them next to the answer and check that each claim has a source in the returned list. Do not let the model invent URLs. In your tests, flag answers that cite nothing or cite sources that were never returned.

## 111: What are the security concerns with server-side search tools?

Search results are untrusted text, so they can carry prompt injection. Keep the model away from actions that move money or change data, and require user approval for those steps. Log the search queries, because they can reveal private information from user prompts.

## 112: How do you pick the reasoning effort for a production endpoint?

Run an evaluation set at each effort level and record quality, latency and cost. Choose the lowest effort that meets the quality bar for the task. Revisit the choice when the model changes, because the same effort value can behave differently across releases.

## 113: What happens to latency when you raise reasoning effort?

Higher effort means more reasoning tokens, which takes more time before the first visible token. Non-streaming calls feel slower, and streaming calls show a longer gap before text appears. Set user-facing timeouts with this in mind.

## 114: How do you design a retry policy for a reasoning model?

Retry on 429 and 5xx errors with backoff, and cap the total time, not just the attempt count. Do not blindly retry an `incomplete` response with the same budget, because it will likely stop the same way. Change the limit or the effort first.

## 115: How do you monitor an xAI integration in production?

Track request counts, error rates by status code, latency percentiles, input and output tokens, cached tokens, reasoning tokens and server-side tool usage. Set alerts on spend and on the rate of 429 errors. Tag each metric with the feature and model names.

## 116: How do you protect against a runaway cost in a background worker?

Set a hard budget per job in your code, such as a maximum number of calls and maximum tokens. Use the usage object to add up the spend in real time. Stop the job and alert when the total passes the budget.

## 117: How do you manage rate limits across many workers?

Use a shared token bucket or a queue in Redis so all workers take from the same budget. Local limits per process are not enough, because the sum of the workers can still exceed the team limit. Read the rate-limit headers and slow down when the remaining budget is low.

## 118: What is the best way to handle multi-region latency?

Pick the regional endpoint closest to your users or your data, if your agreement and data rules allow it. Keep the same model and settings in each region so results match. Test the failover path, because a region outage is not the same as an API key error.

## 119: Why should you keep data residency in mind with regional endpoints?

A regional endpoint can change where your requests are processed. If your contracts or laws limit where personal data can go, check the regional options before you choose one. Document the decision in your architecture notes.

## 120: How do you test function calling end to end?

Write tests that give the model a set of fixed prompts and check that it calls the right function with valid arguments. Mock the tool results, run the second turn and assert on the final answer. Run these tests on each model change, since tool calling quality varies.

## 121: How would you design a structured extraction pipeline for invoices?

Define a JSON schema for the fields, send the invoice text or image with a clear instruction, and validate the result with a schema validator. Store the parsed rows with a link to the source file. Sample human reviews to measure accuracy and track the error rate per field.

## 122: What causes schema validation failures in structured outputs, and how do you reduce them?

Long or deeply nested schemas, vague field descriptions and unclear instructions all raise the failure rate. Simplify the schema, add short descriptions with examples and keep the instructions specific. Log the failures so you can find the fields that cause most of the problems.

## 123: How would you migrate a large OpenAI-based app to xAI?

Start with a config flag that switches the base URL and model names. Run both providers on the same test set and compare quality, cost and latency. Move tool definitions, schemas and streaming code next, and roll out by feature with a fallback to the old provider.

## 124: What differences should you expect when moving prompts between model families?

Each model reacts differently to instructions, formatting and tool descriptions. Reasoning settings, output length and refusal behavior can all change. Re-run your evaluation set after the move and adjust the prompts instead of copying them unchanged.

## 125: How do you design an API layer that hides the provider?

Write an internal interface with methods such as `complete`, `stream` and `embed`, and map each one to the xAI SDK in one adapter module. Keep provider-specific options inside the adapter. This makes tests simpler and makes a future provider switch a small change.

## 126: How would you read rate limit information at runtime?

Check the response headers on each call and record the remaining quota. Use that number to slow down before you hit the limit, instead of waiting for a 429. Headers can differ by endpoint, so confirm the names in the docs and keep the parsing in one helper.

## 127: What should you watch for when using the Anthropic-compatible endpoint?

Check how tool use blocks, streaming events and thinking blocks are mapped for the Grok model you chose. Feature support can differ from the native Anthropic models. Run your own tests for each feature you depend on, such as tool loops and streaming, before you switch.

## 128: How do you run a multi-step tool loop with the Vercel AI SDK?

Pass the tools to `generateText` and set a stop condition, such as `stopWhen: stepCountIs(5)` in AI SDK v5. The SDK calls the model, runs the tools, feeds the results back and repeats until the stop condition is met. Read the steps array to log each call.

## 129: What is encrypted reasoning content, and why would you keep it?

When you do not store responses, you can ask the API to return an encrypted form of the reasoning in the output. You send it back on the next call so the model keeps its chain of thought without server-side state. Check whether the current model and endpoint support this option before you depend on it.

## 130: How do output items differ between Chat Completions and Responses?

Chat Completions returns a `choices` array with a message and optional tool calls. Responses returns an `output` array with typed items such as messages, function calls, reasoning items and server-side tool calls. Your parser must loop over item types instead of reading one fixed field.

## 131: How do you estimate image generation cost?

Image generation is often billed per image, not per token, and the price can depend on the model and size. Multiply the expected number of images by the current per-image rate. Add a cap on generations per user so one job cannot run up a large bill.

## 132: Why would you use deferred completions instead of a long open request?

Long open connections are fragile on mobile networks and behind load balancers that time out. A deferred request lets the client submit the job, store the request ID and poll for the result later. This is safer for slow reasoning jobs that can run for minutes.

## 133: How do you make a generation request safe to retry?

Store a client-side idempotency key with the job record before you call the API. Before a retry, check whether a result for that key already exists. Without this, a timeout can lead to two billed calls and two saved outputs.

## 134: Should you depend on prompt cache hits for cost forecasts?

No. Cache hits depend on prefix matching, timing, routing and traffic, so they vary. Budget with the uncached price and treat cache savings as a bonus. Measure the real hit rate over a week before you count it in a forecast.

## 135: How do you handle model deprecations in a production system?

Put model IDs in config, not in code. Subscribe to the release notes, run your evaluation set on the replacement model early and keep a fallback. Plan the switch before the shutdown date, because a retired model returns errors and does not fall back on its own.

## 136: Should you pin a model ID or use an alias?

Pinned IDs give stable behavior, which helps evaluations and audits. Aliases move to newer models automatically, which can change output quality without warning. Pin in production and use a staging config to test newer versions before you move the pin.

## 137: How do you keep a long agent conversation under the context limit?

Track the token count from the usage object. When the history gets large, summarize the older turns into a short memory note, keep the last few turns verbatim and drop tool outputs you no longer need. Store the summary in your own database so it survives restarts.

## 138: How do you choose between a higher concurrency limit and a larger batch?

Concurrency gives faster answers for interactive traffic but uses your per-minute budget quickly. A batch uses a slower queue with lower cost and no interactive pressure. Put user-facing calls on the concurrency path and bulk work on the batch path, so the two do not compete.

## 139: How do you guard against fake citations from web search?

Compare each cited URL with the sources the tool returned, and drop any citation that was not in that list. Do not render links the model wrote on its own. Show the source title and domain so users can judge quality.

## 140: How do you handle time-sensitive questions with X search?

Set a date range in the tool so older posts are filtered out. Put the current date in the system prompt, because the model does not know today's date by itself. Tell users when the answer is based on posts from a limited window.

## 141: How do you tune HTTP connections for a high-volume Node.js client?

Reuse one client instance and enable keep-alive on the underlying HTTP agent, so connections are not rebuilt for each call. Set a sensible timeout and a maximum socket count. Watch the connection errors in your metrics and adjust the pool size under load.

## 142: How do you handle backpressure when streaming to slow clients?

Pause reading from the upstream stream when the client buffer is full, using the stream's pipe or async iterator flow. Otherwise the server holds large chunks in memory. Abort the upstream request if the client stays disconnected past a timeout.

## 143: How do you change tool definitions without breaking running sessions?

Version your tool names and schemas. Add new optional fields first and keep old names working until all clients have moved. A stored conversation that calls an old tool name can fail if you remove the name too early.

## 144: How do you write tests for non-deterministic answers?

Test the shape and rules, not the exact wording. Check that required fields exist, that tool calls have valid arguments and that the answer cites allowed sources. Use a judge model with a rubric for the quality part, and check the judge against human labels.

## 145: How do you make a shared tenant fair under rate limits?

Use a per-tenant quota in your gateway and a fair queue that rotates between tenants. Set a higher limit for paid tiers and a floor for small tenants. Alert on tenants who use more than their share, so one customer cannot block the rest.

## 146: How do you keep prompts and responses out of your logs?

Log metadata such as model, token counts, latency and error codes. Redact or hash user text, or store it encrypted with a short retention period. Check your privacy policy and the xAI data terms before you send personal data.

## 147: How do you handle a refusal or a blocked response?

Check the status and the output content for a refusal. Show the user a clear message and log the category if you have one. Do not retry the same prompt many times to get around a refusal, because that breaks policy and wastes budget.

## 148: How would you choose between Batch and deferred completions for 10,000 documents?

Use the Batch API for the whole set when the results can wait up to a day and you want the lower price. Use deferred completions when each job needs its own status and you want results sooner. Compare the cost, the delay and the operational work before you pick.

## 149: A support bot with live X search starts quoting unrelated posts. How do you fix it?

First check the query the model sent, because a vague question can match many posts. Add handle filters, a date range and a clear system prompt that limits the topic. Add a relevance check in your code and show citations, so bad results are easy to spot and report.

## 150: After a model upgrade, p95 latency jumps. How do you diagnose it?

Compare the usage objects before and after the change, especially reasoning tokens and output tokens. Check whether the default reasoning effort changed or whether a new tool added a search step. Test the old and new settings on the same prompts, then set an explicit effort value so the default does not change your behavior again.
