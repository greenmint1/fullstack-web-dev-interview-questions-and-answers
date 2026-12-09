# OpenRouter and LLM Gateways Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about OpenRouter and LLM gateways: 50 easy, 50 moderate and 50 advanced. The answers describe the OpenRouter API as it works at the time of writing, with its OpenAI-compatible chat completions endpoint and JavaScript examples. Other gateways such as LiteLLM, Portkey, Cloudflare AI Gateway, Vercel AI Gateway, Kong and Envoy are covered where they compare to OpenRouter. Model names, prices and limits change often, so check the official docs before you rely on a specific value.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is OpenRouter?](#1-what-is-openrouter)
- [2: What is an LLM gateway?](#2-what-is-an-llm-gateway)
- [3: Why would a team use OpenRouter instead of calling each model provider directly?](#3-why-would-a-team-use-openrouter-instead-of-calling-each-model-provider-directly)
- [4: What is an OpenAI-compatible API?](#4-what-is-an-openai-compatible-api)
- [5: How do you point the OpenAI SDK for JavaScript at OpenRouter?](#5-how-do-you-point-the-openai-sdk-for-javascript-at-openrouter)
- [6: What base URL does the OpenRouter API use?](#6-what-base-url-does-the-openrouter-api-use)
- [7: How does OpenRouter name its models?](#7-how-does-openrouter-name-its-models)
- [8: How do you authenticate requests to OpenRouter?](#8-how-do-you-authenticate-requests-to-openrouter)
- [9: How do you call the OpenRouter chat endpoint with fetch in Node.js?](#9-how-do-you-call-the-openrouter-chat-endpoint-with-fetch-in-nodejs)
- [10: What does the messages array contain?](#10-what-does-the-messages-array-contain)
- [11: How do you stream a response from OpenRouter?](#11-how-do-you-stream-a-response-from-openrouter)
- [12: What is the openrouter/auto model?](#12-what-is-the-openrouterauto-model)
- [13: What is model routing?](#13-what-is-model-routing)
- [14: How does OpenRouter charge for usage?](#14-how-does-openrouter-charge-for-usage)
- [15: What are credits on OpenRouter?](#15-what-are-credits-on-openrouter)
- [16: What is the difference between prompt tokens and completion tokens?](#16-what-is-the-difference-between-prompt-tokens-and-completion-tokens)
- [17: What does the usage object in a response show?](#17-what-does-the-usage-object-in-a-response-show)
- [18: What do the HTTP-Referer and X-Title headers do?](#18-what-do-the-http-referer-and-x-title-headers-do)
- [19: What is BYOK in OpenRouter?](#19-what-is-byok-in-openrouter)
- [20: Why does the context window matter when you switch models?](#20-why-does-the-context-window-matter-when-you-switch-models)
- [21: What is a free model variant?](#21-what-is-a-free-model-variant)
- [22: How do you list the models available through OpenRouter?](#22-how-do-you-list-the-models-available-through-openrouter)
- [23: What is a temperature setting?](#23-what-is-a-temperature-setting)
- [24: What is max_tokens and why should you set it?](#24-what-is-max_tokens-and-why-should-you-set-it)
- [25: What is an LLM provider?](#25-what-is-an-llm-provider)
- [26: What is a system prompt?](#26-what-is-a-system-prompt)
- [27: What is tool calling, and does OpenRouter support it?](#27-what-is-tool-calling-and-does-openrouter-support-it)
- [28: What is structured output?](#28-what-is-structured-output)
- [29: What is a rate limit?](#29-what-is-a-rate-limit)
- [30: What does a 429 response mean?](#30-what-does-a-429-response-mean)
- [31: What does a 402 or insufficient credits error mean?](#31-what-does-a-402-or-insufficient-credits-error-mean)
- [32: What is an API key rotation?](#32-what-is-an-api-key-rotation)
- [33: What is an LLM gateway in terms of API gateways?](#33-what-is-an-llm-gateway-in-terms-of-api-gateways)
- [34: What is LiteLLM?](#34-what-is-litellm)
- [35: What is Portkey?](#35-what-is-portkey)
- [36: What is Cloudflare AI Gateway?](#36-what-is-cloudflare-ai-gateway)
- [37: What is Vercel AI Gateway?](#37-what-is-vercel-ai-gateway)
- [38: What do Kong and Envoy AI gateways add?](#38-what-do-kong-and-envoy-ai-gateways-add)
- [39: What is response caching in an LLM gateway?](#39-what-is-response-caching-in-an-llm-gateway)
- [40: What is the difference between exact-match caching and semantic caching?](#40-what-is-the-difference-between-exact-match-caching-and-semantic-caching)
- [41: What is a fallback in an LLM gateway?](#41-what-is-a-fallback-in-an-llm-gateway)
- [42: What is a retry, and when is it safe to retry an LLM call?](#42-what-is-a-retry-and-when-is-it-safe-to-retry-an-llm-call)
- [43: Why is observability important for LLM apps?](#43-why-is-observability-important-for-llm-apps)
- [44: What is a token, and why does it matter for cost?](#44-what-is-a-token-and-why-does-it-matter-for-cost)
- [45: What is the difference between a model slug and a model name?](#45-what-is-the-difference-between-a-model-slug-and-a-model-name)
- [46: Why can two models give different answers to the same prompt?](#46-why-can-two-models-give-different-answers-to-the-same-prompt)
- [47: What is an embeddings model?](#47-what-is-an-embeddings-model)
- [48: What is a chat model compared with a completion model?](#48-what-is-a-chat-model-compared-with-a-completion-model)
- [49: How do you set a per-request model in the OpenAI SDK?](#49-how-do-you-set-a-per-request-model-in-the-openai-sdk)
- [50: What is a common first step when you move an app to a gateway?](#50-what-is-a-common-first-step-when-you-move-an-app-to-a-gateway)

### Moderate Questions (51-100)

- [51: How does provider routing work in OpenRouter?](#51-how-does-provider-routing-work-in-openrouter)
- [52: What does the provider object look like in a request?](#52-what-does-the-provider-object-look-like-in-a-request)
- [53: What does the order field do in provider routing?](#53-what-does-the-order-field-do-in-provider-routing)
- [54: What does allow_fallbacks do?](#54-what-does-allow_fallbacks-do)
- [55: What does require_parameters do?](#55-what-does-require_parameters-do)
- [56: What does data_collection do?](#56-what-does-data_collection-do)
- [57: What is ZDR in OpenRouter routing?](#57-what-is-zdr-in-openrouter-routing)
- [58: What do only and ignore do?](#58-what-do-only-and-ignore-do)
- [59: What does the sort field do?](#59-what-does-the-sort-field-do)
- [60: What is max_price in provider routing?](#60-what-is-max_price-in-provider-routing)
- [61: What are quantizations in provider routing?](#61-what-are-quantizations-in-provider-routing)
- [62: How do fallback models work with the models array?](#62-how-do-fallback-models-work-with-the-models-array)
- [63: Are you charged for a failed attempt when a fallback model answers?](#63-are-you-charged-for-a-failed-attempt-when-a-fallback-model-answers)
- [64: How do you write your own fallback chain in JavaScript?](#64-how-do-you-write-your-own-fallback-chain-in-javascript)
- [65: How do you handle streaming when a fallback happens?](#65-how-do-you-handle-streaming-when-a-fallback-happens)
- [66: How do you add a BYOK key to OpenRouter?](#66-how-do-you-add-a-byok-key-to-openrouter)
- [67: What happens to BYOK requests when shared capacity is also available?](#67-what-happens-to-byok-requests-when-shared-capacity-is-also-available)
- [68: Can you limit how much a single API key can spend?](#68-can-you-limit-how-much-a-single-api-key-can-spend)
- [69: How do you track the cost of each user or feature in your app?](#69-how-do-you-track-the-cost-of-each-user-or-feature-in-your-app)
- [70: How do you read the cost of one request?](#70-how-do-you-read-the-cost-of-one-request)
- [71: How do you retry OpenRouter calls with exponential backoff?](#71-how-do-you-retry-openrouter-calls-with-exponential-backoff)
- [72: How do you set a timeout on an LLM request in Node.js?](#72-how-do-you-set-a-timeout-on-an-llm-request-in-nodejs)
- [73: How do you make model output match a JSON schema?](#73-how-do-you-make-model-output-match-a-json-schema)
- [74: How do you choose a model for a task?](#74-how-do-you-choose-a-model-for-a-task)
- [75: How do you build a simple evaluation harness through a gateway?](#75-how-do-you-build-a-simple-evaluation-harness-through-a-gateway)
- [76: How do you strip personal data before a prompt leaves your system?](#76-how-do-you-strip-personal-data-before-a-prompt-leaves-your-system)
- [77: How do you set a budget for each request?](#77-how-do-you-set-a-budget-for-each-request)
- [78: What is the difference between provider prompt caching and gateway response caching?](#78-what-is-the-difference-between-provider-prompt-caching-and-gateway-response-caching)
- [79: How do you use provider prompt caching through OpenRouter?](#79-how-do-you-use-provider-prompt-caching-through-openrouter)
- [80: How do you run an A/B test of two models through a gateway?](#80-how-do-you-run-an-ab-test-of-two-models-through-a-gateway)
- [81: How do you stream model output to a browser from a Node.js server?](#81-how-do-you-stream-model-output-to-a-browser-from-a-nodejs-server)
- [82: How do you run a tool-calling loop with OpenRouter?](#82-how-do-you-run-a-tool-calling-loop-with-openrouter)
- [83: What do tool_choice values like auto and required mean?](#83-what-do-tool_choice-values-like-auto-and-required-mean)
- [84: How do you unit test code that calls a gateway?](#84-how-do-you-unit-test-code-that-calls-a-gateway)
- [85: How do you run LiteLLM as a proxy and call it from JavaScript?](#85-how-do-you-run-litellm-as-a-proxy-and-call-it-from-javascript)
- [86: What are virtual keys in LiteLLM?](#86-what-are-virtual-keys-in-litellm)
- [87: How do fallbacks and load balancing work in Portkey?](#87-how-do-fallbacks-and-load-balancing-work-in-portkey)
- [88: How do you send OpenAI SDK calls through Cloudflare AI Gateway?](#88-how-do-you-send-openai-sdk-calls-through-cloudflare-ai-gateway)
- [89: How do you control caching per request in Cloudflare AI Gateway?](#89-how-do-you-control-caching-per-request-in-cloudflare-ai-gateway)
- [90: How do you call Vercel AI Gateway from the AI SDK?](#90-how-do-you-call-vercel-ai-gateway-from-the-ai-sdk)
- [91: What are guardrails in an LLM gateway?](#91-what-are-guardrails-in-an-llm-gateway)
- [92: What is token-based rate limiting?](#92-what-is-token-based-rate-limiting)
- [93: How do you track spend across several providers?](#93-how-do-you-track-spend-across-several-providers)
- [94: How do you give each customer its own API key in a multi-tenant app?](#94-how-do-you-give-each-customer-its-own-api-key-in-a-multi-tenant-app)
- [95: How do you set up budget alerts?](#95-how-do-you-set-up-budget-alerts)
- [96: How do you pin a model version in production?](#96-how-do-you-pin-a-model-version-in-production)
- [97: How do you handle a deprecated model?](#97-how-do-you-handle-a-deprecated-model)
- [98: Why should you keep model IDs in config instead of code?](#98-why-should-you-keep-model-ids-in-config-instead-of-code)
- [99: What is a good way to compare providers for the same model?](#99-what-is-a-good-way-to-compare-providers-for-the-same-model)
- [100: What is the most common mistake when first using a gateway?](#100-what-is-the-most-common-mistake-when-first-using-a-gateway)

### Advanced Questions (101-150)

- [101: How do you decide between buying a gateway and building your own?](#101-how-do-you-decide-between-buying-a-gateway-and-building-your-own)
- [102: What latency does a gateway add, and how do you measure it?](#102-what-latency-does-a-gateway-add-and-how-do-you-measure-it)
- [103: Should the gateway be a central service or a sidecar?](#103-should-the-gateway-be-a-central-service-or-a-sidecar)
- [104: How do you design a fallback strategy for provider outages?](#104-how-do-you-design-a-fallback-strategy-for-provider-outages)
- [105: How do you build a circuit breaker for LLM providers?](#105-how-do-you-build-a-circuit-breaker-for-llm-providers)
- [106: Are LLM calls idempotent, and what does that mean for retries?](#106-are-llm-calls-idempotent-and-what-does-that-mean-for-retries)
- [107: What happens when a stream breaks halfway through?](#107-what-happens-when-a-stream-breaks-halfway-through)
- [108: How do you set timeouts across the client, gateway and provider?](#108-how-do-you-set-timeouts-across-the-client-gateway-and-provider)
- [109: What data does a gateway see, and why does that matter?](#109-what-data-does-a-gateway-see-and-why-does-that-matter)
- [110: How do you keep data out of model training when you use a gateway?](#110-how-do-you-keep-data-out-of-model-training-when-you-use-a-gateway)
- [111: How do you store BYOK provider keys safely in a multi-tenant system?](#111-how-do-you-store-byok-provider-keys-safely-in-a-multi-tenant-system)
- [112: How do you deploy a gateway across several regions?](#112-how-do-you-deploy-a-gateway-across-several-regions)
- [113: What are the risks of semantic caching?](#113-what-are-the-risks-of-semantic-caching)
- [114: How do you design a cache key for LLM responses?](#114-how-do-you-design-a-cache-key-for-llm-responses)
- [115: How do you enforce rate limits for many tenants?](#115-how-do-you-enforce-rate-limits-for-many-tenants)
- [116: What are the pitfalls of estimating tokens before a call?](#116-what-are-the-pitfalls-of-estimating-tokens-before-a-call)
- [117: How do you attribute costs to teams or features?](#117-how-do-you-attribute-costs-to-teams-or-features)
- [118: How do you detect cost anomalies?](#118-how-do-you-detect-cost-anomalies)
- [119: Should guardrails run before or after the model call?](#119-should-guardrails-run-before-or-after-the-model-call)
- [120: What can a gateway do against prompt injection, and what can it not do?](#120-what-can-a-gateway-do-against-prompt-injection-and-what-can-it-not-do)
- [121: What should you log for each LLM request, and what should you leave out?](#121-what-should-you-log-for-each-llm-request-and-what-should-you-leave-out)
- [122: How do you roll out a new model safely through a gateway?](#122-how-do-you-roll-out-a-new-model-safely-through-a-gateway)
- [123: What is a canary release for models?](#123-what-is-a-canary-release-for-models)
- [124: How do you catch silent quality drops from a provider?](#124-how-do-you-catch-silent-quality-drops-from-a-provider)
- [125: Why does the choice of provider change output quality for the same model?](#125-why-does-the-choice-of-provider-change-output-quality-for-the-same-model)
- [126: How do you set budgets and quotas for a multi-tenant SaaS product?](#126-how-do-you-set-budgets-and-quotas-for-a-multi-tenant-saas-product)
- [127: What happens to billing and output when a fallback returns a partial answer?](#127-what-happens-to-billing-and-output-when-a-fallback-returns-a-partial-answer)
- [128: Is the gateway a single point of failure, and how do you avoid that?](#128-is-the-gateway-a-single-point-of-failure-and-how-do-you-avoid-that)
- [129: What compliance points should you check before using a gateway for regulated data?](#129-what-compliance-points-should-you-check-before-using-a-gateway-for-regulated-data)
- [130: How do you avoid vendor lock-in with a gateway?](#130-how-do-you-avoid-vendor-lock-in-with-a-gateway)
- [131: What features differ across providers and break portability?](#131-what-features-differ-across-providers-and-break-portability)
- [132: How do you plan capacity for LLM traffic?](#132-how-do-you-plan-capacity-for-llm-traffic)
- [133: How should you separate interactive and batch traffic?](#133-how-should-you-separate-interactive-and-batch-traffic)
- [134: When does a provider batch API make sense through a gateway?](#134-when-does-a-provider-batch-api-make-sense-through-a-gateway)
- [135: How do you compare the total cost of a gateway?](#135-how-do-you-compare-the-total-cost-of-a-gateway)
- [136: What must a minimal gateway in Node.js include?](#136-what-must-a-minimal-gateway-in-nodejs-include)
- [137: How do you test a gateway and its routing rules?](#137-how-do-you-test-a-gateway-and-its-routing-rules)
- [138: How do you manage connections to providers from Node.js?](#138-how-do-you-manage-connections-to-providers-from-nodejs)
- [139: How do you handle SDK upgrades and API changes without breaking production?](#139-how-do-you-handle-sdk-upgrades-and-api-changes-without-breaking-production)
- [140: What security risks does a gateway admin area bring?](#140-what-security-risks-does-a-gateway-admin-area-bring)
- [141: How do you handle a data deletion request for prompts stored in logs?](#141-how-do-you-handle-a-data-deletion-request-for-prompts-stored-in-logs)
- [142: How would you choose a gateway for a startup with three providers and about 50,000 requests a day?](#142-how-would-you-choose-a-gateway-for-a-startup-with-three-providers-and-about-50000-requests-a-day)
- [143: A primary provider goes down during peak hours. What should the system do?](#143-a-primary-provider-goes-down-during-peak-hours-what-should-the-system-do)
- [144: A customer reports a big cost spike. How do you investigate?](#144-a-customer-reports-a-big-cost-spike-how-do-you-investigate)
- [145: How would you move an app from the OpenAI SDK to OpenRouter with minimal risk?](#145-how-would-you-move-an-app-from-the-openai-sdk-to-openrouter-with-minimal-risk)
- [146: How do you make sure PII never reaches a third-party provider?](#146-how-do-you-make-sure-pii-never-reaches-a-third-party-provider)
- [147: How would you cut LLM spend by 40 percent without losing quality?](#147-how-would-you-cut-llm-spend-by-40-percent-without-losing-quality)
- [148: How do you stream output from several providers that send different event formats?](#148-how-do-you-stream-output-from-several-providers-that-send-different-event-formats)
- [149: Should the routing decision use a rule or a router model?](#149-should-the-routing-decision-use-a-rule-or-a-router-model)
- [150: How will LLM gateways change as standard protocols spread?](#150-how-will-llm-gateways-change-as-standard-protocols-spread)

---

# Easy Questions (1-50)

## 1: What is OpenRouter?

OpenRouter is a hosted API that gives you access to many LLMs from different providers through one endpoint and one API key. You send a request in one format, and OpenRouter sends it to the model you picked, then returns the answer. You pay OpenRouter for usage, and it passes through the provider prices for most models.

## 2: What is an LLM gateway?

An LLM gateway is a service that sits between your application and one or more LLM providers. Your app sends all model calls to the gateway, and the gateway handles things like picking the provider, retrying failed calls, caching, rate limits, logging and cost tracking. Your app code stays the same when you change providers.

## 3: Why would a team use OpenRouter instead of calling each model provider directly?

Each provider has its own API, its own keys, its own billing and its own model names. With OpenRouter, one integration covers many models, and you can switch models by changing a string. The trade-off is one more company in the path, one more fee layer and less control over some provider-specific features.

## 4: What is an OpenAI-compatible API?

An OpenAI-compatible API accepts the same request and response shape as the OpenAI Chat Completions API. The main parts are a `model` field, a `messages` array and a `choices` array in the response. Many providers and gateways offer this shape, so the same client library works with all of them by changing the base URL.

## 5: How do you point the OpenAI SDK for JavaScript at OpenRouter?

Create the client with the OpenRouter base URL and your OpenRouter key. The rest of the code stays the same as an OpenAI call.

```js
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://openrouter.ai/api/v1",
  apiKey: process.env.OPENROUTER_API_KEY,
});

const completion = await client.chat.completions.create({
  model: "openai/gpt-4o-mini",
  messages: [{ role: "user", content: "Say hello in one sentence." }],
});

console.log(completion.choices[0].message.content);
```

## 6: What base URL does the OpenRouter API use?

The base URL is `https://openrouter.ai/api/v1`. Chat requests go to `POST /api/v1/chat/completions` under that base. Use the base URL in your SDK config or build the full URL yourself when you call the API with `fetch`.

## 7: How does OpenRouter name its models?

OpenRouter uses a `vendor/model` format, such as `openai/gpt-4o-mini` or `anthropic/claude-sonnet-4.5`. The part before the slash is the model maker, and the part after it is the model. Some models also have variant suffixes, such as a free variant with `:free` at the end. Get the current list from the models page or the models API, because names change over time.

## 8: How do you authenticate requests to OpenRouter?

You send your API key in the `Authorization` header as a bearer token: `Authorization: Bearer <key>`. Keys are created in the OpenRouter dashboard. Store the key in an environment variable or a secret store, and never put it in front-end code, because anyone can read it from the browser.

## 9: How do you call the OpenRouter chat endpoint with fetch in Node.js?

Send a `POST` request with a JSON body that has a `model` and a `messages` array. Read the reply from `choices[0].message.content`.

```js
const res = await fetch("https://openrouter.ai/api/v1/chat/completions", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.OPENROUTER_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "openai/gpt-4o-mini",
    messages: [{ role: "user", content: "Hello" }],
  }),
});

if (!res.ok) {
  throw new Error(`OpenRouter request failed with status ${res.status}`);
}

const data = await res.json();
console.log(data.choices[0].message.content);
```

## 10: What does the messages array contain?

The `messages` array is the conversation sent to the model. Each item has a `role` and `content`. Common roles are `system` for instructions, `user` for the person's input and `assistant` for earlier model replies. The model reads the whole array on each call, so the model has no memory beyond what you send.

## 11: How do you stream a response from OpenRouter?

Set `stream: true` in the request body. The response comes back as server-sent events, where each event holds a small chunk of the reply. With the OpenAI SDK, you use `for await` over the returned stream and read `chunk.choices[0]?.delta?.content`.

```js
const stream = await client.chat.completions.create({
  model: "openai/gpt-4o-mini",
  messages: [{ role: "user", content: "Write a haiku about rain." }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

## 12: What is the openrouter/auto model?

`openrouter/auto` is a special model name where OpenRouter picks a model for each request based on the prompt. It is useful when you want a good answer without choosing a model by hand. You lose control over which model answers, so use fixed model names when you need predictable quality or cost.

## 13: What is model routing?

Model routing means choosing which model or provider handles a request. It can be static, where your code always uses one model, or dynamic, where a rule or a router model picks the model based on the task, the length of the input or the cost limit. OpenRouter does routing at the provider level, and your code can do routing at the model level.

## 14: How does OpenRouter charge for usage?

OpenRouter uses prepaid credits. You add credits to your account, and each request takes off the cost of the tokens used, priced per model and per provider. Prices for each model are listed on its page, and they are usually given per million input tokens and per million output tokens.

## 15: What are credits on OpenRouter?

Credits are the prepaid balance your account uses to pay for model calls. When you buy credits, OpenRouter charges a fee on the purchase, so the amount you get is a little less than the amount you pay. If the balance reaches zero, requests fail until you add more credits.

## 16: What is the difference between prompt tokens and completion tokens?

Prompt tokens are the tokens in the input you send, including the system prompt, earlier messages and tool definitions. Completion tokens are the tokens the model writes back. Output tokens often cost more than input tokens, so long answers can cost more than long prompts.

## 17: What does the usage object in a response show?

The `usage` object tells you how many tokens the request used. It usually includes `prompt_tokens`, `completion_tokens` and `total_tokens`. OpenRouter can also return cost details in the same object. Store these values with each request if you need to track spend.

## 18: What do the HTTP-Referer and X-Title headers do?

These optional headers tell OpenRouter which app sent the request. The app name and site can then show up on the OpenRouter app rankings and in your usage views. They do not change how the model answers, and you can leave them out, but they help with attribution when many apps use the same account.

## 19: What is BYOK in OpenRouter?

BYOK means "bring your own key." You add your own API key for a provider, such as your own OpenAI or Anthropic key, to your OpenRouter account. Requests for that provider then use your key and your provider account. OpenRouter charges a separate usage fee on BYOK requests, so check the current pricing page for the rate.

## 20: Why does the context window matter when you switch models?

Each model has a maximum context window, which is the total number of tokens it can read in one request. A prompt that fits one model may be too long for another. When you switch or fall back to a different model, check its context length, or the request can fail or get cut off.

## 21: What is a free model variant?

Some models on OpenRouter have a free variant, usually marked with a `:free` suffix, such as `vendor/model:free`. Free variants are often rate limited more strictly and may use your prompts to improve the model, so they are better for testing than for production data. Check the model page for the exact limits and data policy.

## 22: How do you list the models available through OpenRouter?

Send a `GET` request to `https://openrouter.ai/api/v1/models`. The response lists each model with its ID, name, context length and pricing. Use it to build a model picker or to check whether a model ID still exists before you deploy a change.

```js
const res = await fetch("https://openrouter.ai/api/v1/models");
const { data } = await res.json();

const names = data.map((model) => model.id);
console.log(names.slice(0, 5));
```

## 23: What is a temperature setting?

Temperature controls how random the output is. A low value, such as 0, makes the output more steady and repeatable, which suits extraction and classification. A higher value makes the output more varied, which suits brainstorming. Not every model supports every sampling setting, so check the model's supported parameters.

## 24: What is max_tokens and why should you set it?

`max_tokens` sets the upper limit on how many output tokens the model can produce in one reply. It protects you from long, costly answers and from runaway loops. If the model hits the limit, the reply stops early, so check the `finish_reason` field to see whether the answer was cut off.

## 25: What is an LLM provider?

An LLM provider is a company or cloud service that runs the models and serves them through an API. Examples include OpenAI, Anthropic, Google and hosting platforms that run open-weight models. The same model can be served by several providers, and each one can have different prices, speed, limits and data policies.

## 26: What is a system prompt?

A system prompt is a message with the `system` role that sets the rules, tone and task for the model. It goes first in the `messages` array and applies to the whole conversation. Keep it short and specific, and put the same system prompt in every request that needs it.

## 27: What is tool calling, and does OpenRouter support it?

Tool calling lets the model ask your code to run a function, such as looking up an order. You describe the tools in the `tools` field using JSON Schema, the model returns a `tool_calls` entry, and your code runs the function and sends the result back in a `tool` message. OpenRouter uses the same format as OpenAI for this, but support depends on the model, so check the model's supported features.

## 28: What is structured output?

Structured output means asking the model to return JSON that follows a schema, so your code can parse it without guessing. OpenRouter supports this through the `response_format` field for models that support it. Even with a schema, validate the output in your code, because a model can still return data that does not match what you expected.

## 29: What is a rate limit?

A rate limit is the maximum number of requests or tokens you can send in a time window. OpenRouter and each provider set their own limits, and free models usually have lower ones. When you go over a limit, the API returns an HTTP `429 Too Many Requests` status, and your code should wait and retry.

## 30: What does a 429 response mean?

A `429` status means you sent too many requests in a short time. It is a signal to slow down, not a failure of the request itself. Read the response headers and body for retry hints, then wait before you try again, using exponential backoff with a small random delay.

## 31: What does a 402 or insufficient credits error mean?

This error means your OpenRouter account does not have enough credits for the request. The request is not processed, and retrying will not help until you add credits. Monitor your balance and set alerts, so production traffic does not stop without warning.

## 32: What is an API key rotation?

Rotation means replacing an old API key with a new one on a regular schedule or after a leak. In OpenRouter you can create a new key, deploy it to your app, and then disable the old one. Keep keys in a secret manager, and give each app or environment its own key so you can revoke one without breaking the others.

## 33: What is an LLM gateway in terms of API gateways?

A general API gateway handles HTTP traffic for many services, with routing, authentication and rate limits. An LLM gateway does the same jobs, but it also knows about tokens, model names, streaming, provider failover and prompt cost. Some LLM gateways are built on top of a general API gateway, and others are separate products.

## 34: What is LiteLLM?

LiteLLM is an open-source Python library and proxy server that gives one OpenAI-style interface to many LLM providers. You can run the proxy yourself, define your models in a config file, and add features such as virtual keys, budgets and logging. It is a good choice when you want to host the gateway in your own infrastructure.

## 35: What is Portkey?

Portkey is an AI gateway product that sits in front of many LLM providers. It offers features such as routing, fallbacks, retries, load balancing, caching, guardrails and a dashboard for logs and costs. It can be used as a hosted service or run as an open-source gateway that you deploy yourself.

## 36: What is Cloudflare AI Gateway?

Cloudflare AI Gateway is a proxy that runs on Cloudflare's network and sits in front of AI providers. You send your normal provider requests to a gateway URL, and the gateway adds caching, rate limiting, request logs, analytics and fallbacks. It is a good fit when your app already runs on Cloudflare.

## 37: What is Vercel AI Gateway?

Vercel AI Gateway is a gateway that gives one endpoint for many model providers and works with the Vercel AI SDK. You pick a model with a provider-prefixed string, and the gateway handles auth, routing and usage tracking. It fits best with apps already hosted on Vercel, but check the current docs for supported features and limits.

## 38: What do Kong and Envoy AI gateways add?

Kong and Envoy are general-purpose API gateway and proxy platforms, and both have AI gateway features built on top. They can add token-based rate limits, prompt guards, request logging and routing to LLM backends. They suit teams that already run Kong or Envoy and want to manage AI traffic with the same tools.

## 39: What is response caching in an LLM gateway?

Response caching stores the model's answer for a request and returns the saved answer when the same request comes in again. It saves money and time, and it works best for repeated questions with fixed prompts. It is not useful when every prompt is unique or when the answer must change on each call.

## 40: What is the difference between exact-match caching and semantic caching?

Exact-match caching only returns a saved answer when the request is identical, byte for byte, after your key is built. Semantic caching uses embeddings to find a past request with a similar meaning and returns its answer. Semantic caching can hit more often, but it can also return a wrong answer when two questions look alike but need different replies.

## 41: What is a fallback in an LLM gateway?

A fallback is a backup model or provider that the gateway uses when the first choice fails. A failure can be an error, a timeout, a rate limit or a provider outage. Fallbacks keep your app working, but the backup model may give different answers, so test the fallback path too.

## 42: What is a retry, and when is it safe to retry an LLM call?

A retry sends the same request again after a failure. It is safe for errors where the request was not processed, such as a `429` or a `503`, and for timeouts when you can accept a second charge. Use exponential backoff with jitter, and set a maximum number of attempts so one request does not loop forever.

## 43: Why is observability important for LLM apps?

Observability means you can see what each request did: which model answered, how many tokens it used, how long it took, what it cost and whether it failed. Without it, you cannot find slow prompts, cost spikes or quality drops. A gateway is a good place to collect these numbers because every call goes through it.

## 44: What is a token, and why does it matter for cost?

A token is a small piece of text, often a word part, that the model reads and writes. Providers charge per token, so the length of prompts and answers sets the cost. Different models use different tokenizers, so the same text can have different token counts on two models.

## 45: What is the difference between a model slug and a model name?

A model slug is the exact ID used in API calls, such as `openai/gpt-4o-mini`. A model name is the human-friendly label on a docs page or dashboard, such as "GPT-4o mini". Always use the slug in code, because the name can change while the ID stays the same.

## 46: Why can two models give different answers to the same prompt?

Models differ in training data, size, instruction tuning and safety rules, so they can answer the same prompt in very different ways. Sampling settings such as temperature also add randomness. When you compare models, fix the settings and use a test set, instead of judging by one answer.

## 47: What is an embeddings model?

An embeddings model turns text into a list of numbers, called a vector, where similar texts get similar vectors. Embeddings power search, semantic caching and retrieval for RAG. An embeddings model is a different kind of model from a chat model, and it is called through its own endpoint and returns vectors instead of text.

## 48: What is a chat model compared with a completion model?

A chat model takes a list of messages with roles and returns the next assistant message. A completion model takes a single text prompt and continues it. Most modern models are chat models, and the OpenRouter chat completions endpoint is built for them.

## 49: How do you set a per-request model in the OpenAI SDK?

Set the `model` field on each call to `chat.completions.create`. You can pick a different model for each request, which makes it easy to test or route by task. Keep the model IDs in one config file so you can change them without editing many code paths.

```js
const models = {
  summary: "openai/gpt-4o-mini",
  coding: "anthropic/claude-sonnet-4.5",
};

const completion = await client.chat.completions.create({
  model: models.summary,
  messages: [{ role: "user", content: "Summarize this text: ..." }],
});
```

## 50: What is a common first step when you move an app to a gateway?

Start by changing only the base URL and the API key, then run your existing tests and a small set of real prompts. Compare the answers, token counts and latency with the old setup before you change anything else. Once that works, add the gateway features you need, such as fallbacks or budgets.

# Moderate Questions (51-100)

## 51: How does provider routing work in OpenRouter?

A model is often served by several providers, and each one can have a different price, speed, uptime and data policy. OpenRouter picks a provider for each request, using defaults that you can change. You control the choice with a `provider` object in the request body, which sets the order, filters and sort rules.

## 52: What does the provider object look like in a request?

The `provider` object goes next to `model` and `messages` in the JSON body. Because the OpenAI SDK may reject unknown fields in its typed options, the most direct way to send it is with `fetch`. The fields below are the ones that matter most for routing.

```js
const res = await fetch("https://openrouter.ai/api/v1/chat/completions", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.OPENROUTER_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "meta-llama/llama-3.3-70b-instruct",
    messages: [{ role: "user", content: "List three uses for baking soda." }],
    provider: {
      order: ["Together", "DeepInfra"],
      allow_fallbacks: true,
      require_parameters: true,
      data_collection: "deny",
    },
  }),
});

const data = await res.json();
console.log(data.choices[0].message.content);
```

## 53: What does the order field do in provider routing?

The `order` field is a list of provider names that OpenRouter should try first, in that order. It is a preference, not a hard filter, so other providers can still serve the request if the first ones are unavailable. Use `only` if you want a hard filter instead.

## 54: What does allow_fallbacks do?

`allow_fallbacks` controls whether OpenRouter may move to a provider outside your `order` list when the listed ones fail. When it is `true`, a failed request keeps going to other providers. When it is `false`, the request fails if the providers you listed cannot serve it, which is useful when you must keep traffic with one vendor.

## 55: What does require_parameters do?

`require_parameters` tells OpenRouter to route only to providers that support every parameter in your request, such as `tools`, `response_format` or `temperature`. Without it, a provider may ignore a setting you depend on, and the answer changes without an error. Turn it on when your code relies on a feature like tool calling.

## 56: What does data_collection do?

`data_collection` tells OpenRouter whether to route requests only to providers that do not store or train on your prompts. Setting it to `deny` filters out providers that may collect data. It is a useful setting when your prompts contain customer data, but you should still read each provider's data policy.

## 57: What is ZDR in OpenRouter routing?

ZDR stands for zero data retention. When you enable the `zdr` option, OpenRouter routes only to providers that have agreed not to keep your prompts or responses. This is a stronger filter than `data_collection`, and it can leave fewer providers to choose from, so check that your model still has an option.

## 58: What do only and ignore do?

`only` is a hard allow list: OpenRouter may use only the providers you name. `ignore` is a block list: OpenRouter must skip the providers you name. Use them for compliance or quality reasons, and remember that a strict list can make a request fail when those providers are down.

## 59: What does the sort field do?

`sort` changes how OpenRouter ranks the eligible providers. Common values are `price`, `throughput` and `latency`, so you can favor the cheapest provider, the fastest one or the one that returns tokens at the highest rate. Sorting is applied after your `order` and filters, so it does not override a hard filter.

## 60: What is max_price in provider routing?

`max_price` sets a ceiling on what you are willing to pay per token or per request for the provider. Providers above the ceiling are filtered out. It protects you from a sudden price change on a provider, but a low limit can make some requests fail when no provider meets it.

## 61: What are quantizations in provider routing?

Quantization stores a model's weights with fewer bits to save memory and speed up inference. A provider may run a quantized version, which can have slightly lower quality than the full-precision model. The `quantizations` filter lets you allow only certain levels, such as `fp16` or `bf16`, when quality matters.

## 62: How do fallback models work with the models array?

The `models` array lists model IDs in priority order. OpenRouter tries the first model, and if it fails, it tries the next one. The response `model` field tells you which model actually answered, so log it and check it in your code.

```js
const res = await fetch("https://openrouter.ai/api/v1/chat/completions", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.OPENROUTER_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    models: ["openai/gpt-4o-mini", "anthropic/claude-3.5-haiku"],
    messages: [{ role: "user", content: "Name one planet." }],
  }),
});

const data = await res.json();
console.log("served by:", data.model);
```

## 63: Are you charged for a failed attempt when a fallback model answers?

You should be charged only for the model that produced the answer. A failed attempt that returned no tokens should not appear on your bill. Check the usage and cost fields in the response, and compare them with your dashboard during testing so you know the billing behavior for your account.

## 64: How do you write your own fallback chain in JavaScript?

Wrap the call in a function, loop over a list of models, and move to the next model when the call throws or returns a retryable status. This gives you full control over the rules, such as which errors trigger a fallback and how long to wait. Use it when the `models` array does not fit your rules.

```js
const MODELS = ["openai/gpt-4o-mini", "anthropic/claude-3.5-haiku"];

async function askWithFallback(messages) {
  let lastError;

  for (const model of MODELS) {
    try {
      const completion = await client.chat.completions.create({
        model,
        messages,
      });
      return { model, text: completion.choices[0].message.content };
    } catch (err) {
      lastError = err;
      if (err.status !== 429 && err.status < 500) throw err;
    }
  }

  throw lastError;
}
```

## 65: How do you handle streaming when a fallback happens?

A fallback before the first token is simple, because the failed stream sent nothing to the user. A failure after tokens have reached the user is harder, because the second model starts from scratch and the user sees a jump. Many teams fall back only before the stream starts, and show an error or a retry button after that.

## 66: How do you add a BYOK key to OpenRouter?

Open the integrations settings in the OpenRouter dashboard and add the key for the provider you want to use. After that, requests that can use the provider use your key, and the usage is billed to your provider account. Keep the key secret, and rotate it when people leave the team.

## 67: What happens to BYOK requests when shared capacity is also available?

OpenRouter gives BYOK endpoints priority in its routing, even when another provider appears earlier in your `order` list. If you want to stop fallback to shared OpenRouter capacity, you can turn on a setting for that provider key. Check the current docs, because the exact rules can change.

## 68: Can you limit how much a single API key can spend?

Yes. OpenRouter supports spending limits on API keys in the dashboard, so a leaked or runaway key cannot drain the whole account. Give each app, environment and customer group its own key, and set a limit that matches the expected usage.

## 69: How do you track the cost of each user or feature in your app?

OpenRouter reports cost per request, but it does not know your users or features. Save the cost and token usage from each response in your own database, along with a user ID, feature name and model. Then you can group the costs by any field you need.

```js
const completion = await client.chat.completions.create({
  model: "openai/gpt-4o-mini",
  messages: [{ role: "user", content: "Hi" }],
});

await saveUsage({
  userId: "user_123",
  feature: "chat",
  model: completion.model,
  promptTokens: completion.usage?.prompt_tokens,
  completionTokens: completion.usage?.completion_tokens,
});
```

## 70: How do you read the cost of one request?

The response `usage` object can include a cost value for the request. Field names can change over time, so check the current API reference before you rely on a name. If the cost is missing, you can calculate it from the token counts and the model's published price per million tokens.

## 71: How do you retry OpenRouter calls with exponential backoff?

Retry only errors that may succeed later, such as `429` and `5xx` responses. Wait a base delay that doubles on each attempt, add random jitter, and stop after a fixed number of tries. This avoids a retry storm when many clients fail at the same time.

```js
async function withRetry(fn, maxAttempts = 4) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.status === 429 || err.status >= 500;
      if (!retryable || attempt === maxAttempts) throw err;

      const delay = 500 * 2 ** attempt + Math.random() * 250;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

## 72: How do you set a timeout on an LLM request in Node.js?

Use an `AbortController` and pass its `signal` to `fetch`, or to the SDK's request options. Call `controller.abort()` after the time limit. Long model calls can take many seconds, so pick a limit that fits your product, and count an abort as a failure that can trigger a fallback.

```js
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 30_000);

try {
  const res = await fetch("https://openrouter.ai/api/v1/chat/completions", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.OPENROUTER_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      model: "openai/gpt-4o-mini",
      messages: [{ role: "user", content: "Hi" }],
    }),
    signal: controller.signal,
  });
  return await res.json();
} finally {
  clearTimeout(timer);
}
```

## 73: How do you make model output match a JSON schema?

Ask for structured output with `response_format` when the model supports it, and always validate the result in your code with a schema library such as Zod. If validation fails, you can send the error back to the model and ask for a fixed answer, but limit this to one or two retries.

## 74: How do you choose a model for a task?

Start with a small test set that matches your real inputs, then run several candidate models against it. Score quality, latency and cost for each one, and pick the cheapest model that meets your quality bar. Re-run the test when a model changes or when you add a new one.

## 75: How do you build a simple evaluation harness through a gateway?

Store test cases as JSON with an input and an expected result. Send each case to each model through the gateway, save the output and the model ID, then score the results with exact checks, a rule or a judge model. Keep the harness in the repo so you can run it in CI when you change prompts or models.

## 76: How do you strip personal data before a prompt leaves your system?

Run a redaction step in your own code before you call the gateway. Replace emails, phone numbers, card numbers and names with placeholders, and keep the mapping on your side so you can put the values back in the answer. Redaction is not perfect, so limit what goes into prompts in the first place.

```js
const PATTERNS = [
  { re: /[\w.+-]+@[\w-]+\.[\w.]+/g, token: "[EMAIL]" },
  { re: /\+?\d[\d\s-]{7,}\d/g, token: "[PHONE]" },
];

function redact(text) {
  return PATTERNS.reduce((out, { re, token }) => out.replace(re, token), text);
}
```

## 77: How do you set a budget for each request?

Set a limit on output size with `max_tokens`, choose a cheaper model for simple tasks, and cut the input to the parts that matter. You can also estimate the input cost before you send it and reject requests that would go over a budget. Enforce the budget per user or per day in your own store, because the gateway may not know your rules.

## 78: What is the difference between provider prompt caching and gateway response caching?

Provider prompt caching is done by the model provider. It reuses the processed form of a repeated prompt prefix, which lowers the cost and latency of the input, but the model still writes a new answer. Gateway response caching stores the final answer and returns it without calling the model at all.

## 79: How do you use provider prompt caching through OpenRouter?

Some providers support prompt caching, and some models need you to mark the cache points in the request. The rules differ by provider, so read the OpenRouter docs for the model you use. Put the static part of your prompt, such as the system prompt and tool list, first, so the cache can match it.

## 80: How do you run an A/B test of two models through a gateway?

Assign each user or request to a bucket with a stable hash, such as a hash of the user ID, and send each bucket to a different model. Log the bucket, model, cost and latency for each call, along with a quality signal such as thumbs-up rates. Keep the test long enough to cover normal traffic patterns.

```js
import { createHash } from "node:crypto";

function pickModel(userId) {
  const hash = createHash("sha256").update(userId).digest();
  return hash[0] % 2 === 0
    ? "openai/gpt-4o-mini"
    : "anthropic/claude-3.5-haiku";
}
```

## 81: How do you stream model output to a browser from a Node.js server?

Call the model with `stream: true` on the server, then write each chunk to the response as a server-sent event. The browser reads the events with `EventSource` or with `fetch` and a stream reader. Keep the API key on the server, and never send it to the browser.

## 82: How do you run a tool-calling loop with OpenRouter?

Send the messages and the tool definitions, check whether the reply has `tool_calls`, run each function in your code, and append a `tool` message with the result for each call. Send the updated messages back to the model, and repeat until the reply has no tool calls. Put a maximum number of loops in place so the model cannot loop forever.

```js
async function runWithTools(messages, tools, runTool, maxSteps = 5) {
  for (let step = 0; step < maxSteps; step++) {
    const completion = await client.chat.completions.create({
      model: "openai/gpt-4o-mini",
      messages,
      tools,
    });

    const message = completion.choices[0].message;
    if (!message.tool_calls?.length) return message.content;

    messages.push(message);
    for (const call of message.tool_calls) {
      const result = await runTool(
        call.function.name,
        JSON.parse(call.function.arguments),
      );
      messages.push({
        role: "tool",
        tool_call_id: call.id,
        content: JSON.stringify(result),
      });
    }
  }
  throw new Error("Too many tool steps");
}
```

## 83: What do tool_choice values like auto and required mean?

`auto` lets the model decide whether to call a tool. `none` stops tool calls. `required` forces the model to call at least one tool. A specific function name forces that one tool. Support for each value varies by provider, so test the setting with the models you plan to use.

## 84: How do you unit test code that calls a gateway?

Put the gateway client behind a small interface, and replace it in tests with a fake that returns fixed responses. Test your retry, fallback and parsing code with fake errors, such as a `429` or a timeout. Keep a small number of live tests in a separate suite that runs on a schedule, not on every commit.

## 85: How do you run LiteLLM as a proxy and call it from JavaScript?

Define your models in a `config.yaml` file, start the proxy, and point the OpenAI SDK at the proxy URL with a key that the proxy issues. Your JavaScript code then uses the same OpenAI calls, and the proxy forwards them to the real provider.

```yaml
model_list:
  - model_name: chat-default
    litellm_params:
      model: openai/gpt-4o-mini
      api_key: os.environ/OPENAI_API_KEY
```

```js
const client = new OpenAI({
  baseURL: "http://localhost:4000",
  apiKey: process.env.LITELLM_KEY,
});

const completion = await client.chat.completions.create({
  model: "chat-default",
  messages: [{ role: "user", content: "Hello" }],
});
```

## 86: What are virtual keys in LiteLLM?

A virtual key is a key the proxy issues to an app, team or user. The proxy maps the virtual key to a set of allowed models, a budget and rate limits, and the real provider keys stay on the proxy. This lets you give each team its own key and cut it off without changing the provider key.

## 87: How do fallbacks and load balancing work in Portkey?

Portkey lets you describe routing in a config object with targets, such as several providers or models, and a strategy like fallback or load balancing. If the first target fails, the gateway tries the next one, and load balancing spreads traffic across targets by weight. The exact config format is in Portkey's docs, so check it before you copy a pattern.

## 88: How do you send OpenAI SDK calls through Cloudflare AI Gateway?

Build the gateway URL from your account ID, gateway name and provider, then set it as the `baseURL`. The rest of your code stays the same, and your provider key is still sent to the provider. Check the current docs for the URL pattern of each provider.

```js
const accountId = process.env.CF_ACCOUNT_ID;
const gatewayId = process.env.CF_GATEWAY_ID;

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  baseURL: `https://gateway.ai.cloudflare.com/v1/${accountId}/${gatewayId}/openai`,
});
```

## 89: How do you control caching per request in Cloudflare AI Gateway?

Send the `cf-aig-cache-ttl` header to set how long a response stays in the cache, in seconds. Send `cf-aig-skip-cache` to bypass the cache for one request, such as one that must always be fresh. Check the current header names in the Cloudflare docs before you deploy.

```js
const completion = await client.chat.completions.create(
  {
    model: "gpt-4o-mini",
    messages: [{ role: "user", content: "What is 2 + 2?" }],
  },
  {
    headers: { "cf-aig-cache-ttl": "3600" },
  },
);
```

## 90: How do you call Vercel AI Gateway from the AI SDK?

With the Vercel AI SDK, you pass a provider-prefixed model string, and the AI SDK sends the call through the gateway when it is set up for it. This keeps the app code small and lets you change models without changing the call. Check the current Vercel docs for the model strings and the environment variables the gateway expects.

## 91: What are guardrails in an LLM gateway?

Guardrails are checks on prompts and responses that run in the gateway. Typical checks include PII detection, blocked topics, prompt injection detection and output filters. They can block a request, redact a value or log a warning, and they add some latency to each call.

## 92: What is token-based rate limiting?

Token-based rate limiting counts the tokens in each request and response instead of counting requests. A short request and a long one count very differently, so token limits match the real cost and load better. Gateways often estimate input tokens before the call and correct the count after the response.

## 93: How do you track spend across several providers?

Put all calls through one gateway or one logging layer, and record the provider, model, tokens and cost for each call. Map each provider's price to a common unit, such as dollars per million tokens, and update the price table when providers change them. Compare the totals against the provider invoices each month.

## 94: How do you give each customer its own API key in a multi-tenant app?

Create one virtual key or sub-key per customer in your gateway, and store the mapping in your database. Each key gets its own budget and rate limit, so one heavy customer cannot slow down the others. Keep the real provider keys in the gateway, never in the customer's hands.

## 95: How do you set up budget alerts?

Set a monthly or daily budget for each key or team in the gateway or in your own tracking. Send an alert at a set level, such as 80 percent of the budget, and a second alert at 100 percent. Decide in advance what the app does at the limit, such as switching to a cheaper model or stopping non-critical work.

## 96: How do you pin a model version in production?

Use the full model ID with its version, not a general alias, so an upgrade on the provider side does not change your output without your approval. Put the model ID in config, not in many code files. Test the new version in staging, then roll it out when your tests pass.

## 97: How do you handle a deprecated model?

Watch the provider's deprecation notices and the OpenRouter models list. When a model is going away, add its replacement to your eval set, compare quality and cost, and then change the config. Keep a fallback model in the config so an abrupt removal does not stop your app.

## 98: Why should you keep model IDs in config instead of code?

Config lets you change models and routing without a code deploy, which speeds up response to outages and price changes. It also makes it easy to review changes in one place and to use different models per environment. Use a config file in the repo, or a feature flag service if you need changes at runtime.

## 99: What is a good way to compare providers for the same model?

Run the same eval set against each provider for the model, then compare quality, latency, throughput and price. Watch for differences in context length, quantization and tool support, because a cheap provider can be a weaker choice for your task. Recheck the comparison from time to time, since providers change their setups.

## 100: What is the most common mistake when first using a gateway?

A common mistake is to trust the gateway's default routing without checking which provider and model answered. Teams often forget to set data policy filters, log the model that served each request, or set spending limits. Set these rules on day one, and test them with real traffic before you go live.

# Advanced Questions (101-150)

## 101: How do you decide between buying a gateway and building your own?

Buying makes sense when you need many providers, fast setup and features like dashboards, budgets and fallbacks without a team to run them. Building makes sense when you have strict data rules, unusual routing needs or enough scale that a per-token fee or a vendor's limits cost more than an in-house service. Compare total cost, including the on-call work and the time to add new providers, not only the license or the markup.

## 102: What latency does a gateway add, and how do you measure it?

A gateway adds a network hop and some processing for auth, logging, routing and guardrails. For a hosted gateway, that is usually small compared with model time, which is often seconds, but it can add up for short calls and time-to-first-token. Measure it by timing the same request direct to the provider and through the gateway, from the same region, and compare the p50 and p95 values.

## 103: Should the gateway be a central service or a sidecar?

A central gateway is one service that all apps call, which makes policy, keys and logs easy to manage. A sidecar runs next to each app and cuts the network hop, but each copy needs its own config and updates. Most teams start with a central service and move hot paths closer only when latency data shows the need.

## 104: How do you design a fallback strategy for provider outages?

Define which errors trigger a fallback, such as timeouts, `5xx` and `429`, and which ones fail fast, such as a bad request. Set a fallback order per task, and keep the fallback model's cost and quality in view. Test the fallback path under load, because a backup provider can fail when it suddenly gets all the traffic.

## 105: How do you build a circuit breaker for LLM providers?

A circuit breaker tracks recent failures for each provider. When the failure rate passes a limit, it opens and skips that provider for a cool-down time, then lets a few test calls through before it closes again. This stops your app from waiting on a provider that is clearly down.

```js
class CircuitBreaker {
  constructor({ failureThreshold = 5, coolDownMs = 30_000 } = {}) {
    this.failureThreshold = failureThreshold;
    this.coolDownMs = coolDownMs;
    this.failures = 0;
    this.openedAt = 0;
  }

  canCall() {
    if (this.failures < this.failureThreshold) return true;
    return Date.now() - this.openedAt > this.coolDownMs;
  }

  onSuccess() {
    this.failures = 0;
  }

  onFailure() {
    this.failures += 1;
    if (this.failures >= this.failureThreshold) {
      this.openedAt = Date.now();
    }
  }
}
```

This version is simple. A production version should also limit how many test calls run while the breaker is half open.

## 106: Are LLM calls idempotent, and what does that mean for retries?

An LLM call is not idempotent in the usual sense. Each retry can produce a different answer and bill again, even when the first call worked but the connection dropped before you got the response. Use an idempotency key in your own system for the business action, and store the result, so a retry at your layer does not write the same record twice.

## 107: What happens when a stream breaks halfway through?

The partial text has already been sent to the user, and the provider has billed for the tokens it produced. You can show the partial text with an error marker, retry from scratch with a fresh request, or continue with a prompt that includes the partial answer. Each choice has a cost and a UX trade-off, so decide it per feature.

## 108: How do you set timeouts across the client, gateway and provider?

Each layer needs its own timeout, and the outer timeout must be longer than the inner ones plus the retry time, or the outer layer cancels work that could still succeed. Pass a deadline down the chain, so each call knows how much time is left. Log which layer timed out, because the fix differs for each one.

## 109: What data does a gateway see, and why does that matter?

A gateway sees the full prompt, the response, the API keys in use, the model IDs and often the user metadata you send. It may also store logs for debugging and analytics. Before you choose one, check where logs are kept, how long they stay, who can read them and whether the vendor can use them for training.

## 110: How do you keep data out of model training when you use a gateway?

Use provider and gateway settings that block data collection, such as the `data_collection` and `zdr` options in OpenRouter, and turn off logging in other gateways where you can. Read the data processing terms of each provider, because the gateway's setting does not change the provider's policy. Keep a record of which setting was in force on each date.

## 111: How do you store BYOK provider keys safely in a multi-tenant system?

Keep provider keys in a secret manager, not in the database as plain text, and grant read access only to the service that makes model calls. Encrypt keys at rest with a key that is separate from the data, and log every read. Give each tenant a way to rotate its own key, and revoke it quickly when a tenant leaves.

## 112: How do you deploy a gateway across several regions?

Run stateless gateway instances in each region and send users to the nearest one. Keep the config and the key store replicated, and make sure budgets and rate limits are shared or split in a clear way. Choose the regions based on data residency rules as well as latency.

## 113: What are the risks of semantic caching?

Semantic caching can return an answer to a question that looks similar but needs a different answer, such as a different date or a different account. It can also leak data across tenants if the cache key does not include the tenant ID. Tune the similarity threshold on real data, and never share a cache entry across users with different permissions.

## 114: How do you design a cache key for LLM responses?

Include everything that changes the answer: the model ID, the full messages array, the system prompt, the temperature and other sampling settings, the tool list, the tenant ID and the version of your prompt template. Hash the normalized request into a fixed-length key. Leave out fields that do not change the output, such as a request ID.

## 115: How do you enforce rate limits for many tenants?

A token bucket per tenant works well: each tenant has a refill rate and a burst size, and a request takes tokens from the bucket before it runs. Keep the bucket state in a shared store such as Redis, so all gateway instances see the same count. Use an estimate of the input tokens before the call, then correct the bucket with the real count after the response.

```js
// Simple in-memory token bucket. For production, keep the state in a shared store.
function createBucket({ capacity, refillPerSecond }) {
  let tokens = capacity;
  let last = Date.now();

  return function take(cost) {
    const now = Date.now();
    tokens = Math.min(
      capacity,
      tokens + ((now - last) / 1000) * refillPerSecond,
    );
    last = now;

    if (tokens < cost) return false;
    tokens -= cost;
    return true;
  };
}
```

## 116: What are the pitfalls of estimating tokens before a call?

Different models use different tokenizers, so a count from one tokenizer can be off for another model. Tool definitions, images and hidden system text also add tokens that a simple character count misses. Use a conservative estimate for limits, and use the usage values from the response to correct the count after the call.

## 117: How do you attribute costs to teams or features?

Add tags to each request, such as team, feature and environment, and store them with the cost in your own data store. Some gateways accept metadata fields that show up in their logs, which helps with a first view. Make sure the tags are required in code, or the totals will not add up.

## 118: How do you detect cost anomalies?

Set a baseline for cost per day, per feature and per tenant, then flag values that go over a set multiple of that baseline. A sudden jump often points to a loop, a prompt that grew, or a bug that sends the full history on each call. Alert on the rate of change, not only on the total.

## 119: Should guardrails run before or after the model call?

Input checks run before the call and can stop a risky prompt or remove PII before it reaches the provider. Output checks run after the call and catch harmful or wrong text before the user sees it. Each check adds latency, so run cheap rule checks inline and heavier checks in parallel or as a second pass when the feature allows.

## 120: What can a gateway do against prompt injection, and what can it not do?

A gateway can flag known injection patterns, strip some content and limit what tools a model may call. It cannot understand the intent of every instruction hidden in a document or web page. Defense works best in layers: separate trusted and untrusted content, give the model only the tools it needs and require a user confirmation for risky actions.

## 121: What should you log for each LLM request, and what should you leave out?

Log the request ID, time, tenant, feature, model served, token counts, cost, latency, finish reason and error code. Store the prompt and response only if you need them for debugging, and then redact or encrypt them with a short retention. Sample full payloads, and never log the API keys or raw secrets.

## 122: How do you roll out a new model safely through a gateway?

Start with shadow traffic, where the new model gets a copy of real requests, and its answers are logged but not shown to users. Compare them with the current model using your eval set and a quality signal. Then send a small share of live traffic to the new model, and raise the share in steps while you watch cost, errors and quality.

## 123: What is a canary release for models?

A canary sends a small percentage of users to the new model while the rest stay on the old one. You watch the error rate, latency, cost and quality for the canary group, and stop the rollout if a number moves the wrong way. Choose the canary group with a stable hash, so the same user sees the same model.

## 124: How do you catch silent quality drops from a provider?

Errors are easy to see, but a provider can start giving worse answers without any error. Run a fixed set of golden prompts every hour or day, score the outputs, and alert when the score falls below a baseline. Compare results across providers for the same model, because the drop may be on one provider only.

## 125: Why does the choice of provider change output quality for the same model?

A provider can run a different quantization, a different context limit, a different system prompt or a different version of the model. Tool calling and JSON output can also differ in strictness. Use `require_parameters` and provider filters, and treat each provider as a separate option in your evaluation.

## 126: How do you set budgets and quotas for a multi-tenant SaaS product?

Give each plan a monthly token or cost quota, and enforce it at the gateway or in your own service before each call. Track usage per tenant in a store that updates in near real time, and show the balance in the product so customers can see it. Decide early what happens at the limit, such as a soft warning, a cheaper model or a hard stop.

## 127: What happens to billing and output when a fallback returns a partial answer?

A partial answer can come from a stream that stops early or a reply cut off by `max_tokens`. The tokens produced are billed, and the output may not be usable. Check the finish reason on each reply, and treat a non-complete finish as a failure that your fallback rules must handle.

## 128: Is the gateway a single point of failure, and how do you avoid that?

Yes, if all traffic goes through one gateway instance or one region. Run at least two instances across zones, keep a direct path to a provider for emergencies behind a feature flag, and test that path regularly. Make sure the direct path also has keys, budgets and logging, or it becomes a hidden risk.

## 129: What compliance points should you check before using a gateway for regulated data?

Check whether the vendor offers a data processing agreement, where data is stored, how long logs are kept, whether the vendor has SOC 2 or ISO 27001 reports and how sub-processors are listed. For personal data, check the transfer rules that apply to your users. Involve your security and legal teams before you send regulated data through any third party.

## 130: How do you avoid vendor lock-in with a gateway?

Keep your own interface in the app, and wrap the gateway client behind it, so the rest of the code calls your functions instead of the vendor SDK. Store prompts, eval sets and routing config in your repo, not in a vendor dashboard. Avoid features that only one gateway supports unless the benefit is clear.

## 131: What features differ across providers and break portability?

Tool calling formats, structured output rules, reasoning settings, prompt caching, image input limits and citation formats can all differ. A request that works on one provider can fail or change behavior on another. Use the `require_parameters` option and an eval suite that runs on each provider you plan to use.

## 132: How do you plan capacity for LLM traffic?

Work out the peak requests per minute, the average input and output tokens, and the concurrency each request holds open. Compare that with the rate limits of your gateway and each provider, and leave headroom for retries. Add a queue for work that can wait, so peak load does not hit the limits.

## 133: How should you separate interactive and batch traffic?

Interactive traffic needs low latency and gets priority, while batch traffic, such as nightly summaries, can wait. Send them through separate keys or queues, so a large batch job cannot starve chat users of rate limit or budget. Many providers also offer batch APIs at a lower price, which suits offline jobs.

## 134: When does a provider batch API make sense through a gateway?

A batch API suits work that does not need an answer right away, such as labeling a data set or running evals overnight. You send many requests as one job, and the provider returns results within a set time window at a lower price. Check whether the gateway passes batch jobs through, because many do not, and you may need to call the provider directly for batch work.

## 135: How do you compare the total cost of a gateway?

Add up the model cost, the gateway fee or markup, any credit purchase fee, any BYOK fee, the cost of retries and fallbacks, and the engineering time to run the setup. Then compare that total against a direct setup with the same models and the same traffic. Include the cost of lost traffic during outages, because routing can save money or lose it depending on how it is used.

## 136: What must a minimal gateway in Node.js include?

It needs authentication for callers, a per-tenant key store, a provider adapter per upstream, timeouts, retries with backoff, a circuit breaker, streaming support, logs with token counts and a budget check. It also needs a way to change model config without a deploy. Start with the features you need, and add the rest only when you see the need in production.

## 137: How do you test a gateway and its routing rules?

Write contract tests that check the request and response shapes, and run them against a fake provider that can return errors, slow replies and broken streams. Test each routing rule, including fallback order, filters and budget checks. Keep a small set of live tests that run on a schedule with a low budget.

## 138: How do you manage connections to providers from Node.js?

Reuse a keep-alive HTTP agent, so each request does not open a new TLS connection. The built-in `fetch` in Node.js pools connections by default, but long-running services should check for connection limits and idle timeouts. Set a maximum number of concurrent requests per provider to avoid overload and cascading failures.

## 139: How do you handle SDK upgrades and API changes without breaking production?

Pin the SDK version in the lockfile, read the release notes before you upgrade, and run your eval and contract tests against the new version in staging. Keep the gateway client behind your own interface, so a breaking change touches one file. Roll the upgrade out with a canary when the change touches streaming or tool calls.

## 140: What security risks does a gateway admin area bring?

The admin area can create keys, change routing and read logs, so it is a high-value target. Protect it with SSO, multi-factor authentication, least-privilege roles and an audit log. Never expose it on a public address without access control, and watch for keys that leak in logs or error messages.

## 141: How do you handle a data deletion request for prompts stored in logs?

Find every log store that holds the user's prompts, including the gateway, your own logs and backups, and map a user ID to the stored records. Delete or redact the records within the time your policy requires, and record that you did it. Keep prompts out of logs in the first place, so there is less to delete.

## 142: How would you choose a gateway for a startup with three providers and about 50,000 requests a day?

At that size, a hosted gateway such as OpenRouter or Portkey is likely to save time, since you get routing, logs and budgets without running infrastructure. Start with one integration, a config file of models, a budget per environment and a fallback list. Revisit the choice once the traffic, data rules or cost numbers show a clear need for a self-hosted option.

## 143: A primary provider goes down during peak hours. What should the system do?

The circuit breaker should open for that provider, and traffic should move to a fallback model that is already tested and within budget. Users should see a slower or simpler answer rather than an error, where that is acceptable. Alert the on-call team, watch the fallback provider's limits, and reset the breaker when the primary provider recovers.

## 144: A customer reports a big cost spike. How do you investigate?

Check the tenant's usage by day, model and feature, and compare it with the baseline. Look for a sudden growth in input tokens, which often means a history or document that grew, or a retry loop that sends the same long prompt many times. Fix the cause, set a limit to stop the same issue, and talk to the customer with the numbers.

## 145: How would you move an app from the OpenAI SDK to OpenRouter with minimal risk?

Change only the base URL, the API key and the model IDs, and keep the rest of the code the same. Run your tests and an eval set against both setups and compare the answers, tokens, latency and cost. Roll out behind a feature flag, starting with internal users, and keep the direct path available until the new one is stable.

## 146: How do you make sure PII never reaches a third-party provider?

Do not rely on one check. Redact or tokenize PII in your own code before the call, block any request that still contains a known pattern, and send data only to providers that meet your data rules. Test the path with synthetic PII, and log counts of blocked requests so you can see if a bug lets data through.

## 147: How would you cut LLM spend by 40 percent without losing quality?

Start with data: find the top features by cost, and check the input and output token counts. Shorten prompts, remove repeated context, cache answers where that is safe, set `max_tokens` where it fits, and move simple tasks to a cheaper model. Each change needs an eval run, so you can show that quality holds.

## 148: How do you stream output from several providers that send different event formats?

Normalize each provider's stream into one internal event type inside your gateway adapter. The app should see one format, with text deltas, tool call events and a final usage event. Test each adapter with recorded streams, including the error and cut-off cases.

## 149: Should the routing decision use a rule or a router model?

Rules are cheap, fast and easy to test, so use them when the task types are clear, such as "classify this ticket" or "summarize this long document." A router model fits messy inputs where the right model depends on the content, but it adds a call, latency and its own errors. Start with rules, measure the miss rate, and add a router only if the rules cannot meet your quality bar.

## 150: How will LLM gateways change as standard protocols spread?

Shared protocols for tools and context, such as MCP, and common API shapes make it easier to swap providers and gateways. Gateways will likely compete more on policy, observability, security and cost control than on the basic proxy job. Keep your app's interface stable and your config portable, so the choice of gateway stays a decision you can change later.
