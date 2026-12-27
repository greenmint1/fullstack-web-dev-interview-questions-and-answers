# Hugging Face Inference API Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers: 50 easy, 50 moderate and 50 advanced. The answers cover Hugging Face Inference Providers, the OpenAI-compatible router, the `@huggingface/inference` JavaScript client, dedicated Inference Endpoints, and related tools such as transformers.js. The examples use Node.js and reflect the Hugging Face docs as of December 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Hugging Face Inference Providers?](#1-what-is-hugging-face-inference-providers)
- [2: How is the Hugging Face Hub related to inference?](#2-how-is-the-hugging-face-hub-related-to-inference)
- [3: How do you authenticate calls to Inference Providers?](#3-how-do-you-authenticate-calls-to-inference-providers)
- [4: What is a fine-grained token and why use one?](#4-what-is-a-fine-grained-token-and-why-use-one)
- [5: How do you install the JavaScript client for Inference Providers?](#5-how-do-you-install-the-javascript-client-for-inference-providers)
- [6: How do you create an InferenceClient in Node.js?](#6-how-do-you-create-an-inferenceclient-in-nodejs)
- [7: How do you send a chat message with chatCompletion?](#7-how-do-you-send-a-chat-message-with-chatcompletion)
- [8: What does the messages array contain?](#8-what-does-the-messages-array-contain)
- [9: Where do you read the reply text from a chat response?](#9-where-do-you-read-the-reply-text-from-a-chat-response)
- [10: How is Inference Providers different from the old serverless Inference API?](#10-how-is-inference-providers-different-from-the-old-serverless-inference-api)
- [11: What is the OpenAI-compatible router endpoint?](#11-what-is-the-openai-compatible-router-endpoint)
- [12: How do you call the router with the OpenAI Node.js SDK?](#12-how-do-you-call-the-router-with-the-openai-nodejs-sdk)
- [13: What does a model id look like?](#13-what-does-a-model-id-look-like)
- [14: What is the provider option in the JavaScript client?](#14-what-is-the-provider-option-in-the-javascript-client)
- [15: What does the :fastest suffix do?](#15-what-does-the-fastest-suffix-do)
- [16: What does the :cheapest suffix do?](#16-what-does-the-cheapest-suffix-do)
- [17: How do you pin a request to one provider through the model id?](#17-how-do-you-pin-a-request-to-one-provider-through-the-model-id)
- [18: How do you generate an image with textToImage?](#18-how-do-you-generate-an-image-with-texttoimage)
- [19: What does featureExtraction return?](#19-what-does-featureextraction-return)
- [20: What is a model card?](#20-what-is-a-model-card)
- [21: What is a gated model?](#21-what-is-a-gated-model)
- [22: What do the license and pipeline_tag fields in a model card tell you?](#22-what-do-the-license-and-pipeline_tag-fields-in-a-model-card-tell-you)
- [23: What is transformers.js?](#23-what-is-transformersjs)
- [24: How do you stream chat output with the JavaScript client?](#24-how-do-you-stream-chat-output-with-the-javascript-client)
- [25: What are the main task types on the Hub?](#25-what-are-the-main-task-types-on-the-hub)
- [26: What does max_tokens control in a chat request?](#26-what-does-max_tokens-control-in-a-chat-request)
- [27: What does temperature control?](#27-what-does-temperature-control)
- [28: What is a system message and how do you use one?](#28-what-is-a-system-message-and-how-do-you-use-one)
- [29: What does the stream option do in the OpenAI-compatible endpoint?](#29-what-does-the-stream-option-do-in-the-openai-compatible-endpoint)
- [30: How do you call the router with plain fetch in Node.js?](#30-how-do-you-call-the-router-with-plain-fetch-in-nodejs)
- [31: How can you list the models that the router serves?](#31-how-can-you-list-the-models-that-the-router-serves)
- [32: What is the difference between a model id and a provider name?](#32-what-is-the-difference-between-a-model-id-and-a-provider-name)
- [33: What is a Hugging Face token used for besides inference?](#33-what-is-a-hugging-face-token-used-for-besides-inference)
- [34: What happens if you call a model without a token?](#34-what-happens-if-you-call-a-model-without-a-token)
- [35: What is the Hugging Face CLI and how does it help with inference?](#35-what-is-the-hugging-face-cli-and-how-does-it-help-with-inference)
- [36: What does the text-generation task do?](#36-what-does-the-text-generation-task-do)
- [37: What does the summarization task do?](#37-what-does-the-summarization-task-do)
- [38: What does the automatic speech recognition task do?](#38-what-does-the-automatic-speech-recognition-task-do)
- [39: What is an embedding model?](#39-what-is-an-embedding-model)
- [40: What is cosine similarity and how do you use it with embeddings?](#40-what-is-cosine-similarity-and-how-do-you-use-it-with-embeddings)
- [41: What is a context window?](#41-what-is-a-context-window)
- [42: What is a token in the context of language models?](#42-what-is-a-token-in-the-context-of-language-models)
- [43: What is a Hugging Face Space?](#43-what-is-a-hugging-face-space)
- [44: What is Gradio?](#44-what-is-gradio)
- [45: What is Inference Endpoints?](#45-what-is-inference-endpoints)
- [46: What is the main difference between Inference Providers and Inference Endpoints?](#46-what-is-the-main-difference-between-inference-providers-and-inference-endpoints)
- [47: What is TGI?](#47-what-is-tgi)
- [48: What is TEI?](#48-what-is-tei)
- [49: What does the "auto" value of the provider option mean?](#49-what-does-the-auto-value-of-the-provider-option-mean)
- [50: How do you choose between chatCompletion and the OpenAI-compatible endpoint?](#50-how-do-you-choose-between-chatcompletion-and-the-openai-compatible-endpoint)

### Moderate Questions (51-100)

- [51: How does default routing choose a provider?](#51-how-does-default-routing-choose-a-provider)
- [52: When would you pick :fastest instead of the default routing?](#52-when-would-you-pick-fastest-instead-of-the-default-routing)
- [53: How does failover work for chat requests?](#53-how-does-failover-work-for-chat-requests)
- [54: How do you bill an organization instead of your personal account?](#54-how-do-you-bill-an-organization-instead-of-your-personal-account)
- [55: How do you bill an organization when you use the OpenAI SDK?](#55-how-do-you-bill-an-organization-when-you-use-the-openai-sdk)
- [56: How do organization settings affect provider routing?](#56-how-do-organization-settings-affect-provider-routing)
- [57: How do you handle 429 rate limit responses?](#57-how-do-you-handle-429-rate-limit-responses)
- [58: How do you add a timeout to a model call?](#58-how-do-you-add-a-timeout-to-a-model-call)
- [59: How do you use tool calling with chatCompletion?](#59-how-do-you-use-tool-calling-with-chatcompletion)
- [60: How do you ask for structured JSON output?](#60-how-do-you-ask-for-structured-json-output)
- [61: How do you send an image to a vision model?](#61-how-do-you-send-an-image-to-a-vision-model)
- [62: What is the Responses API and how does it differ from chat completions?](#62-what-is-the-responses-api-and-how-does-it-differ-from-chat-completions)
- [63: How do you create embeddings through the OpenAI-compatible router?](#63-how-do-you-create-embeddings-through-the-openai-compatible-router)
- [64: How would you batch embedding requests?](#64-how-would-you-batch-embedding-requests)
- [65: How do you check that a model is served before you ship?](#65-how-do-you-check-that-a-model-is-served-before-you-ship)
- [66: How can code check a model's license and gated status?](#66-how-can-code-check-a-models-license-and-gated-status)
- [67: What happens when your token cannot access a gated model?](#67-what-happens-when-your-token-cannot-access-a-gated-model)
- [68: How do you run a model in the browser with transformers.js?](#68-how-do-you-run-a-model-in-the-browser-with-transformersjs)
- [69: What do the dtype and device options do in transformers.js?](#69-what-do-the-dtype-and-device-options-do-in-transformersjs)
- [70: How does transformers.js cache model files?](#70-how-does-transformersjs-cache-model-files)
- [71: How do you call a Gradio Space from Node.js?](#71-how-do-you-call-a-gradio-space-from-nodejs)
- [72: Why should you keep the Hugging Face token on a backend server?](#72-why-should-you-keep-the-hugging-face-token-on-a-backend-server)
- [73: What is a backend proxy for inference, and what does it look like?](#73-what-is-a-backend-proxy-for-inference-and-what-does-it-look-like)
- [74: How do you call a dedicated Inference Endpoint with the JavaScript client?](#74-how-do-you-call-a-dedicated-inference-endpoint-with-the-javascript-client)
- [75: How do you estimate the cost of a chat call?](#75-how-do-you-estimate-the-cost-of-a-chat-call)
- [76: How does scale to zero work on an Inference Endpoint?](#76-how-does-scale-to-zero-work-on-an-inference-endpoint)
- [77: What happens to the first request after an endpoint scaled to zero?](#77-what-happens-to-the-first-request-after-an-endpoint-scaled-to-zero)
- [78: How do you handle the 502 responses that come during a cold start?](#78-how-do-you-handle-the-502-responses-that-come-during-a-cold-start)
- [79: How do you choose instance size and hardware for an endpoint?](#79-how-do-you-choose-instance-size-and-hardware-for-an-endpoint)
- [80: What access levels can an Inference Endpoint have?](#80-what-access-levels-can-an-inference-endpoint-have)
- [81: How do you pick an engine for a dedicated deployment?](#81-how-do-you-pick-an-engine-for-a-dedicated-deployment)
- [82: How do you run TEI locally for embeddings?](#82-how-do-you-run-tei-locally-for-embeddings)
- [83: How does the hf-inference provider bill requests?](#83-how-does-the-hf-inference-provider-bill-requests)
- [84: How do you turn off providers you do not want to use?](#84-how-do-you-turn-off-providers-you-do-not-want-to-use)
- [85: How should a chat UI handle a stream that is cut off?](#85-how-should-a-chat-ui-handle-a-stream-that-is-cut-off)
- [86: How do you keep a chat history within the context window?](#86-how-do-you-keep-a-chat-history-within-the-context-window)
- [87: How do you choose between a large model and a small model?](#87-how-do-you-choose-between-a-large-model-and-a-small-model)
- [88: How do you compare two models for your app?](#88-how-do-you-compare-two-models-for-your-app)
- [89: How does prompt caching affect cost?](#89-how-does-prompt-caching-affect-cost)
- [90: How do you transcribe audio through the OpenAI-compatible router?](#90-how-do-you-transcribe-audio-through-the-openai-compatible-router)
- [91: How do you generate speech through the router?](#91-how-do-you-generate-speech-through-the-router)
- [92: How can an organization attribute costs to a resource group?](#92-how-can-an-organization-attribute-costs-to-a-resource-group)
- [93: How can you see which models and providers cost the most?](#93-how-can-you-see-which-models-and-providers-cost-the-most)
- [94: What does the supported_parameters field tell you?](#94-what-does-the-supported_parameters-field-tell-you)
- [95: How do you handle errors from the router in a typed way?](#95-how-do-you-handle-errors-from-the-router-in-a-typed-way)
- [96: What retries does the OpenAI SDK do by default?](#96-what-retries-does-the-openai-sdk-do-by-default)
- [97: What should you log for inference calls?](#97-what-should-you-log-for-inference-calls)
- [98: What is a Space and how can you use one as a backend?](#98-what-is-a-space-and-how-can-you-use-one-as-a-backend)
- [99: How do you duplicate a Space to get your own copy?](#99-how-do-you-duplicate-a-space-to-get-your-own-copy)
- [100: How do you pick between a dedicated endpoint and the router for a new product?](#100-how-do-you-pick-between-a-dedicated-endpoint-and-the-router-for-a-new-product)

### Advanced Questions (101-150)

- [101: How does the router decide between providers in default routing, and what can you tune?](#101-how-does-the-router-decide-between-providers-in-default-routing-and-what-can-you-tune)
- [102: Why can a retry after a timeout double-charge a user?](#102-why-can-a-retry-after-a-timeout-double-charge-a-user)
- [103: How does failover interact with pinned providers in an SLA-sensitive app?](#103-how-does-failover-interact-with-pinned-providers-in-an-sla-sensitive-app)
- [104: What privacy questions should you ask before you send customer data through a router?](#104-what-privacy-questions-should-you-ask-before-you-send-customer-data-through-a-router)
- [105: How would you set up least-privilege tokens for a team?](#105-how-would-you-set-up-least-privilege-tokens-for-a-team)
- [106: What is the fastest safe way to respond to a leaked token?](#106-what-is-the-fastest-safe-way-to-respond-to-a-leaked-token)
- [107: How do you handle the risk of a token in a frontend bundle?](#107-how-do-you-handle-the-risk-of-a-token-in-a-frontend-bundle)
- [108: How do you limit concurrency when calling the router at scale?](#108-how-do-you-limit-concurrency-when-calling-the-router-at-scale)
- [109: How do you cache model responses safely?](#109-how-do-you-cache-model-responses-safely)
- [110: What are the limits of semantic caching with embeddings?](#110-what-are-the-limits-of-semantic-caching-with-embeddings)
- [111: How do you measure time to first token and total latency for a stream?](#111-how-do-you-measure-time-to-first-token-and-total-latency-for-a-stream)
- [112: How does batching help embedding throughput, and where does it stop helping?](#112-how-does-batching-help-embedding-throughput-and-where-does-it-stop-helping)
- [113: How do you estimate GPU memory for an LLM endpoint?](#113-how-do-you-estimate-gpu-memory-for-an-llm-endpoint)
- [114: How do quantized models change the trade-offs in transformers.js?](#114-how-do-quantized-models-change-the-trade-offs-in-transformersjs)
- [115: How do you pick between WebGPU and WebAssembly in transformers.js?](#115-how-do-you-pick-between-webgpu-and-webassembly-in-transformersjs)
- [116: Why run transformers.js in a Web Worker?](#116-why-run-transformersjs-in-a-web-worker)
- [117: How do you run transformers.js in a Node.js server, and what is the catch?](#117-how-do-you-run-transformersjs-in-a-nodejs-server-and-what-is-the-catch)
- [118: What is continuous batching and why do LLM servers use it?](#118-what-is-continuous-batching-and-why-do-llm-servers-use-it)
- [119: What is PagedAttention in vLLM?](#119-what-is-pagedattention-in-vllm)
- [120: How do LoRA adapters fit into a dedicated deployment?](#120-how-do-lora-adapters-fit-into-a-dedicated-deployment)
- [121: How do you decide between a dedicated endpoint and the shared router on cost?](#121-how-do-you-decide-between-a-dedicated-endpoint-and-the-shared-router-on-cost)
- [122: What autoscaling signals can an endpoint use?](#122-what-autoscaling-signals-can-an-endpoint-use)
- [123: How do you replace a model version on an endpoint with no downtime?](#123-how-do-you-replace-a-model-version-on-an-endpoint-with-no-downtime)
- [124: What health signals should you watch for a production endpoint?](#124-what-health-signals-should-you-watch-for-a-production-endpoint)
- [125: How do you verify that a new engine serves the same answers as the old one?](#125-how-do-you-verify-that-a-new-engine-serves-the-same-answers-as-the-old-one)
- [126: How do you guard a model's tool calls against prompt injection?](#126-how-do-you-guard-a-models-tool-calls-against-prompt-injection)
- [127: How do you validate model output before it reaches users or other systems?](#127-how-do-you-validate-model-output-before-it-reaches-users-or-other-systems)
- [128: Why should you prefer safetensors files over pickle-based weights?](#128-why-should-you-prefer-safetensors-files-over-pickle-based-weights)
- [129: How do you handle PII in prompts sent to a third-party provider?](#129-how-do-you-handle-pii-in-prompts-sent-to-a-third-party-provider)
- [130: How would you rate-limit users of an inference feature?](#130-how-would-you-rate-limit-users-of-an-inference-feature)
- [131: What does an organization gain from turning providers off in its settings?](#131-what-does-an-organization-gain-from-turning-providers-off-in-its-settings)
- [132: How do you design a multi-model fallback chain?](#132-how-do-you-design-a-multi-model-fallback-chain)
- [133: How do you detect quality drift in a model served by a provider?](#133-how-do-you-detect-quality-drift-in-a-model-served-by-a-provider)
- [134: How does a RAG service use feature extraction and chat completion together?](#134-how-does-a-rag-service-use-feature-extraction-and-chat-completion-together)
- [135: How would you migrate code from the legacy serverless API to Inference Providers?](#135-how-would-you-migrate-code-from-the-legacy-serverless-api-to-inference-providers)
- [136: How do you process a large batch of documents with a cost limit?](#136-how-do-you-process-a-large-batch-of-documents-with-a-cost-limit)
- [137: How do you handle a sudden spike in 502 errors from a dedicated endpoint?](#137-how-do-you-handle-a-sudden-spike-in-502-errors-from-a-dedicated-endpoint)
- [138: What causes an endpoint replica to restart repeatedly?](#138-what-causes-an-endpoint-replica-to-restart-repeatedly)
- [139: How do you test an app that calls the router without spending real money every run?](#139-how-do-you-test-an-app-that-calls-the-router-without-spending-real-money-every-run)
- [140: Why can the same prompt produce different answers across runs?](#140-why-can-the-same-prompt-produce-different-answers-across-runs)
- [141: How should you design the retry policy for a streaming chat endpoint?](#141-how-should-you-design-the-retry-policy-for-a-streaming-chat-endpoint)
- [142: What is a good way to use transformers.js for a privacy-first feature?](#142-what-is-a-good-way-to-use-transformersjs-for-a-privacy-first-feature)
- [143: How do you handle model weights that are gated or license-restricted in a CI build?](#143-how-do-you-handle-model-weights-that-are-gated-or-license-restricted-in-a-ci-build)
- [144: How do you pin a model revision so an update does not change your app?](#144-how-do-you-pin-a-model-revision-so-an-update-does-not-change-your-app)
- [145: How do you design an incident response for an upstream provider outage?](#145-how-do-you-design-an-incident-response-for-an-upstream-provider-outage)
- [146: What are the trade-offs of a Space versus a dedicated endpoint for a public demo?](#146-what-are-the-trade-offs-of-a-space-versus-a-dedicated-endpoint-for-a-public-demo)
- [147: How would you design a streaming chat service for thousands of users?](#147-how-would-you-design-a-streaming-chat-service-for-thousands-of-users)
- [148: How do you choose a chunk size and overlap for embedding long documents?](#148-how-do-you-choose-a-chunk-size-and-overlap-for-embedding-long-documents)
- [149: How do you decide when to use a reranker after embedding retrieval?](#149-how-do-you-decide-when-to-use-a-reranker-after-embedding-retrieval)
- [150: What would you check first in a code review of an app that uses Hugging Face inference?](#150-what-would-you-check-first-in-a-code-review-of-an-app-that-uses-hugging-face-inference)

---

# Easy Questions (1-50)

## 1: What is Hugging Face Inference Providers?

Inference Providers is the hosted service that runs open models for you through one Hugging Face account. You send a request to Hugging Face, and the request goes to a partner provider that serves the model, such as Together AI, Novita, fal or Replicate. You pay for the usage, and you do not have to manage GPUs. It replaced the older serverless Inference API.

## 2: How is the Hugging Face Hub related to inference?

The Hub is where models, datasets and Spaces are hosted, and each model has a page with its files, model card and license. Inference Providers reads the model id from the Hub, so any model that a provider serves can be called by its Hub id, such as `meta-llama/Llama-3.1-8B-Instruct`. The Hub is the catalog, and Inference Providers is the runtime that answers requests.

## 3: How do you authenticate calls to Inference Providers?

You send a Hugging Face access token with each request. In Node.js, the usual pattern is to keep the token in the `HF_TOKEN` environment variable and pass it to the client. The client sends it as a bearer token, so the token must never be placed in browser code.

```js
import { InferenceClient } from "@huggingface/inference";

const client = new InferenceClient(process.env.HF_TOKEN);
```

## 4: What is a fine-grained token and why use one?

A fine-grained token is a Hugging Face token where you choose exact permissions instead of getting full account access. For Inference Providers, the token needs the permission to make calls to Inference Providers. Fine-grained tokens are the safer choice for servers because a leaked token can only do what its permissions allow.

## 5: How do you install the JavaScript client for Inference Providers?

The package is `@huggingface/inference`. You install it with npm, pnpm or yarn.

```bash
npm install @huggingface/inference
```

## 6: How do you create an InferenceClient in Node.js?

You import the `InferenceClient` class and pass the token as the first argument. The constructor also accepts an options object, for example to set the organization that pays for requests. The client object then exposes methods such as `chatCompletion`, `textToImage` and `featureExtraction`.

```js
import { InferenceClient } from "@huggingface/inference";

const client = new InferenceClient(process.env.HF_TOKEN);
```

## 7: How do you send a chat message with chatCompletion?

You call `client.chatCompletion` with a model id and a `messages` array. The response follows the OpenAI chat format, so the reply text is in `choices[0].message.content`.

```js
import { InferenceClient } from "@huggingface/inference";

const client = new InferenceClient(process.env.HF_TOKEN);

const result = await client.chatCompletion({
  model: "deepseek-ai/DeepSeek-V4.1-Flash",
  messages: [{ role: "user", content: "Name three fruits in one line." }],
  max_tokens: 100,
});

console.log(result.choices[0].message.content);
```

## 8: What does the messages array contain?

Each item is an object with a `role` and a `content` field. The common roles are `system` for instructions, `user` for the person's input, and `assistant` for earlier model replies. You send the whole history on each call, because the model keeps no state between requests.

## 9: Where do you read the reply text from a chat response?

The reply text is in `choices[0].message.content`. The response also contains `usage` with token counts, and `finish_reason` tells you why the model stopped, for example `stop` when it finished or `length` when it hit the token limit.

## 10: How is Inference Providers different from the old serverless Inference API?

The old serverless Inference API ran models on Hugging Face's own shared hardware, and its endpoint was `api-inference.huggingface.co`. Inference Providers replaced it as the main way to call hosted models. The old provider is still reachable as `hf-inference`, but it is mostly used for CPU-friendly models, so new code should use Inference Providers and treat the old endpoint as legacy.

## 11: What is the OpenAI-compatible router endpoint?

The router is the base URL `https://router.huggingface.co/v1`. It accepts the same request shape as the OpenAI chat completions API, so existing OpenAI client code works after you change the base URL and the API key. The router chooses the provider for you unless you add a suffix to the model id.

## 12: How do you call the router with the OpenAI Node.js SDK?

You create an `OpenAI` client with the router as `baseURL` and your Hugging Face token as `apiKey`. After that, the call looks the same as any OpenAI chat call.

```js
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://router.huggingface.co/v1",
  apiKey: process.env.HF_TOKEN,
});

const completion = await client.chat.completions.create({
  model: "deepseek-ai/DeepSeek-V4.1-Flash",
  messages: [{ role: "user", content: "Say hello in French." }],
});

console.log(completion.choices[0].message.content);
```

## 13: What does a model id look like?

A model id is the owner name and the repo name joined with a slash, such as `deepseek-ai/DeepSeek-R1` or `black-forest-labs/FLUX.1-dev`. You can copy it from the model page on the Hub. A provider suffix can be added after the id, separated by a colon, for example `deepseek-ai/DeepSeek-R1:fastest`.

## 14: What is the provider option in the JavaScript client?

The `provider` option picks which partner serves the request. It defaults to `"auto"`, which means default routing picks a provider based on price, speed and reliability. You can set it to a provider name, such as `"novita"`, to force that provider.

```js
const result = await client.chatCompletion({
  model: "deepseek-ai/DeepSeek-R1",
  provider: "novita",
  messages: [{ role: "user", content: "Hello!" }],
});
```

## 15: What does the :fastest suffix do?

Adding `:fastest` to the model id tells the router to pick the provider with the highest throughput for that model, measured in tokens per second. It is a good choice for interactive chat where the response should start and finish quickly. It does not promise the lowest price.

## 16: What does the :cheapest suffix do?

Adding `:cheapest` to the model id tells the router to pick the provider with the lowest price for that model. It suits batch jobs or background tasks where speed matters less than cost. Use it with care, because a cheaper provider may be slower.

## 17: How do you pin a request to one provider through the model id?

You append the provider name to the model id after a colon, for example `deepseek-ai/DeepSeek-R1:novita`. The router then uses only that provider. If the provider does not serve the model or is turned off in your settings, the request fails with an error instead of moving to another provider.

## 18: How do you generate an image with textToImage?

You call `client.textToImage` with a model id and an `inputs` string that holds the prompt. The result is a `Blob`, so you convert it to a Buffer and write it to disk with `fs/promises`.

```js
import { InferenceClient } from "@huggingface/inference";
import { writeFile } from "node:fs/promises";

const client = new InferenceClient(process.env.HF_TOKEN);

const blob = await client.textToImage({
  model: "black-forest-labs/FLUX.1-dev",
  inputs: "A lighthouse on a cliff at dusk, oil painting",
});

await writeFile("lighthouse.png", Buffer.from(await blob.arrayBuffer()));
```

## 19: What does featureExtraction return?

The `featureExtraction` method turns text into an embedding, which is a list of floating point numbers. You use embeddings for semantic search, clustering and retrieval in RAG systems. When you pass one string you get one vector, and when you pass an array of strings you get one vector per string.

```js
const vector = await client.featureExtraction({
  model: "sentence-transformers/all-MiniLM-L6-v2",
  inputs: "Hello world",
});

console.log(vector.length);
```

## 20: What is a model card?

A model card is the README.md file of a model repo on the Hub. It starts with a YAML block of metadata and then has a text section that describes the model, its training data, intended use and known limits. The YAML block includes fields such as `license`, `pipeline_tag` and `library_name`.

## 21: What is a gated model?

A gated model is a model that asks you to accept its terms, such as a license agreement, before you can download or use it. You accept the terms on the model page while logged in. After that, your token can access the model, and calls for a gated model fail with an authorization error if you skip this step.

## 22: What do the license and pipeline_tag fields in a model card tell you?

The `license` field names the license that limits how you can use the weights, for example `apache-2.0` or `llama3.1`. Check it before you ship a product, because some licenses restrict commercial use. The `pipeline_tag` field names the task the model is built for, such as `text-generation` or `text-to-image`, which tells you which client method to call.

## 23: What is transformers.js?

Transformers.js is a JavaScript library that runs Hugging Face models directly in the browser or in Node.js, without a remote API. It is published as `@huggingface/transformers`. Use it when you want inference on the user's device or when you need to run a model with no network call.

## 24: How do you stream chat output with the JavaScript client?

You call `client.chatCompletionStream` without `await`. It returns an async iterable, and each chunk holds a small piece of the reply in `choices[0].delta.content`. Streaming lowers the time until the first words appear in a chat UI.

```js
const stream = client.chatCompletionStream({
  model: "deepseek-ai/DeepSeek-V4.1-Flash",
  messages: [{ role: "user", content: "Write a haiku about rain." }],
});

for await (const chunk of stream) {
  const text = chunk.choices[0]?.delta?.content;
  if (text) process.stdout.write(text);
}
```

## 25: What are the main task types on the Hub?

Each model has a task, shown as its `pipeline_tag`. Common tasks are `text-generation`, `conversational` for chat models, `text-to-image`, `feature-extraction` for embeddings, `text-classification`, `automatic-speech-recognition`, `summarization`, `translation`, `zero-shot-classification` and `image-classification`. The task tells you which client method and input shape to use.

## 26: What does max_tokens control in a chat request?

The `max_tokens` option sets the largest number of tokens the model may generate in its reply. It does not limit the input, and the input and output both count toward the model's context window. If the reply stops at this limit, `finish_reason` is `length`.

## 27: What does temperature control?

The `temperature` option controls how random the output is. A low value, such as 0.2, makes the reply more focused and repeatable, and a high value makes it more varied. Many providers also accept `top_p`, which limits sampling to the most likely tokens.

## 28: What is a system message and how do you use one?

A system message is a message with the role `system`. It sets the rules or persona for the model, for example "Answer in two sentences." You place it first in the `messages` array. Models follow it as a strong hint, but it is not a security boundary, so do not rely on it to hide secrets.

## 29: What does the stream option do in the OpenAI-compatible endpoint?

Setting `stream: true` makes the router send the reply as server-sent events, and the OpenAI SDK exposes them through an async iterable. Without it, the router sends one JSON response when the full reply is ready. Streaming and non-streaming replies have the same content, only the delivery differs.

## 30: How do you call the router with plain fetch in Node.js?

You send a POST request to `https://router.huggingface.co/v1/chat/completions` with an `Authorization` header that carries the token, and a JSON body with `model` and `messages`. This works in Node.js 18 and later, because `fetch` is built in.

```js
const response = await fetch(
  "https://router.huggingface.co/v1/chat/completions",
  {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.HF_TOKEN}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      model: "deepseek-ai/DeepSeek-V4.1-Flash",
      messages: [{ role: "user", content: "Hello!" }],
    }),
  },
);

const data = await response.json();
console.log(data.choices[0].message.content);
```

## 31: How can you list the models that the router serves?

The router has a `GET /v1/models` endpoint that returns the chat models it can serve. The response includes provider details, such as pricing, context length and supported parameters. The Hub also has a model filter for models served by at least one provider, and the `hf` command line tool can list them.

## 32: What is the difference between a model id and a provider name?

The model id names the model, such as `Qwen/Qwen3-8B`. The provider name names the company or service that runs the model, such as `together` or `novita`. The same model can be served by several providers, and each one may have its own price, speed and region.

## 33: What is a Hugging Face token used for besides inference?

The same token also works for downloading models and datasets, pushing repos and calling the Hub API, depending on its permissions. A token with only the Inference Providers permission cannot push to a repo. This is one reason to use a fine-grained token with only the permissions the app needs.

## 34: What happens if you call a model without a token?

Calls to the router need a token, so an anonymous request fails with an authorization error. The Hub may allow limited anonymous access to some public resources, but you should not rely on it for inference. Always send a token from the server side.

## 35: What is the Hugging Face CLI and how does it help with inference?

The `hf` command line tool handles login and Hub tasks from a terminal. You can run `hf auth login` to store a token locally, and `hf models ls` to list models. It helps you find the model ids and providers before you write code.

## 36: What does the text-generation task do?

Text generation takes a prompt and returns a continuation of it. It is the base task behind chat models, and in the JavaScript client you can call it with `client.textGeneration`. Modern chat apps usually use `chatCompletion` instead, because it handles the role-based message format.

## 37: What does the summarization task do?

The summarization task takes a long text and returns a shorter version of it. You call it with a model that has the `summarization` tag, such as a BART or T5 style model, and pass the text as `inputs`. For chat-style summaries, many teams use a chat model with a clear instruction instead.

## 38: What does the automatic speech recognition task do?

Automatic speech recognition, also called ASR, turns an audio file into text. Models with the `automatic-speech-recognition` tag, such as Whisper variants, handle it. Check the model card for the supported audio formats and languages before you choose one.

## 39: What is an embedding model?

An embedding model maps text to a vector that captures its meaning. Texts with similar meaning have vectors that are close to each other, measured with cosine similarity. Embedding models are the core of semantic search and RAG retrieval.

## 40: What is cosine similarity and how do you use it with embeddings?

Cosine similarity measures the angle between two vectors, and it ranges from -1 to 1. For embeddings, a value close to 1 means the texts are close in meaning. You compute it by taking the dot product of the two vectors and dividing by the product of their lengths.

```js
function cosineSimilarity(a, b) {
  let dot = 0;
  let normA = 0;
  let normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  return dot / (Math.sqrt(normA) * Math.sqrt(normB));
}
```

## 41: What is a context window?

The context window is the total number of tokens a model can read in one request, counting the system prompt, the message history, and the reply. If the input is too long, the provider rejects the request or cuts it off. The model card and the `/v1/models` response list the context length for each model.

## 42: What is a token in the context of language models?

A token is a small piece of text, often a word part or a short word. Models read and write tokens, not characters. Providers bill by the number of input and output tokens, and the response `usage` field reports those counts.

## 43: What is a Hugging Face Space?

A Space is a hosted app on the Hub, usually a demo built with Gradio or Streamlit, or a Docker app. Each Space has its own URL and can call models or other Spaces. Spaces are useful for demos, and you can call many of them from code with a client library.

## 44: What is Gradio?

Gradio is a Python library for building web UIs for models. Its apps are often hosted as Spaces. Gradio apps expose an API that clients can call, and there is a JavaScript client called `@gradio/client` for calling them from Node.js or a browser.

## 45: What is Inference Endpoints?

Inference Endpoints is a paid service that deploys a model on dedicated hardware that you choose, such as a GPU instance in a cloud region. You get your own URL and you pay for the time the endpoint runs. It fits production workloads that need fixed capacity or private access, unlike the shared Inference Providers pool.

## 46: What is the main difference between Inference Providers and Inference Endpoints?

Inference Providers is a shared, pay-per-request service where partners host the model. Inference Endpoints is a dedicated deployment that only you use, billed for the time the hardware runs. Choose Providers for quick access to many models and Endpoints for fixed capacity and control over the runtime.

## 47: What is TGI?

TGI stands for Text Generation Inference, a server from Hugging Face for serving large language models over HTTP. It was a common engine choice for Inference Endpoints deployments. As of 2026 it is in maintenance mode, so new projects should look at vLLM or SGLang, as covered later in this file.

## 48: What is TEI?

TEI stands for Text Embeddings Inference, a Hugging Face server for serving embedding and reranker models over HTTP. You run it in a container and call its REST route to get vectors. It is one of the engines you can pick when you deploy a model on Inference Endpoints.

## 49: What does the "auto" value of the provider option mean?

It means the client does not pick a provider itself, and the server applies default routing for each request. Default routing balances price, speed and reliability, and the router can move a chat request to another provider if the first one fails. It is the default for the JavaScript client.

## 50: How do you choose between chatCompletion and the OpenAI-compatible endpoint?

Use `chatCompletion` when you already use the Hugging Face client and want the client's extra task methods, such as `textToImage`. Use the OpenAI-compatible router when you have OpenAI SDK code, or you want to swap providers with minimal changes. Both reach the same chat models through the same routing.

# Moderate Questions (51-100)

## 51: How does default routing choose a provider?

When you do not set a suffix or a provider name, the router uses default routing. For each request it compares the effective price, the speed (throughput and time to first token) and the reliability of each provider that serves the model. The scores change over time, so a provider that becomes slow or starts failing stops getting traffic until it recovers.

## 52: When would you pick :fastest instead of the default routing?

Pick `:fastest` for user-facing chat, autocomplete or agent loops where each step waits for the model before the next one can run. Default routing already weighs speed, so the gain from `:fastest` is most visible when the time to first token matters a lot. Measure both options with your own prompts, because the best provider can change over time.

## 53: How does failover work for chat requests?

If a provider fails on a chat request, the router retries the request on another provider that serves the same model. This happens for unpinned requests, so default routing and `:fastest` or `:cheapest` can fail over. A pinned request, such as `model:novita`, is never moved to another provider, so the caller has to handle the error.

## 54: How do you bill an organization instead of your personal account?

Pass the organization name as the `billTo` option when you create the client. The request still uses your personal token, but the cost goes to the organization, and the organization's included credits are spent first. Only Team and Enterprise organizations can do this.

```js
import { InferenceClient } from "@huggingface/inference";

const client = new InferenceClient(process.env.HF_TOKEN, {
  billTo: "my-org-name",
});

const result = await client.chatCompletion({
  model: "deepseek-ai/DeepSeek-V3-0324",
  messages: [{ role: "user", content: "Hello!" }],
});

console.log(result.choices[0].message.content);
```

## 55: How do you bill an organization when you use the OpenAI SDK?

Set the `X-HF-Bill-To` header on each request, either with `defaultHeaders` when you create the client or with the `headers` option on a single call. The router reads the header and bills the named organization. The header is the same one you would send with plain HTTP.

```js
const completion = await client.chat.completions.create(
  {
    model: "deepseek-ai/DeepSeek-V3-0324",
    messages: [{ role: "user", content: "Hello!" }],
  },
  { headers: { "X-HF-Bill-To": "my-org-name" } },
);
```

## 56: How do organization settings affect provider routing?

When a request is billed to an organization, the provider settings of the organization apply, and the user's personal settings are ignored. If the organization turns off a provider, the router never sends billed requests there, and asking for that provider by name returns an error. This lets admins control which vendors receive company data.

## 57: How do you handle 429 rate limit responses?

A 429 status means you sent too many requests in a short time, or you used up your allowance. The right response is to wait and retry with exponential backoff and a little random jitter, and to stop after a fixed number of attempts. You can also check the response headers for a retry hint if the provider sends one.

```js
async function withBackoff(fn, maxRetries = 5) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.status === 429 || err.status >= 500;
      if (!retryable || attempt === maxRetries) throw err;
      const delay = 2 ** attempt * 500 + Math.random() * 250;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}

const result = await withBackoff(() =>
  client.chatCompletion({
    model: "deepseek-ai/DeepSeek-V4.1-Flash",
    messages: [{ role: "user", content: "Hi" }],
  }),
);
```

## 58: How do you add a timeout to a model call?

Create an `AbortController`, start a timer that calls `abort()`, and pass the signal in the request options. The JavaScript client passes the options object to `fetch`, so the request stops when the timer fires. Without a timeout, a slow provider can keep your server request open for a long time.

```js
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 20000);

try {
  const result = await client.chatCompletion(
    {
      model: "deepseek-ai/DeepSeek-V4.1-Flash",
      messages: [{ role: "user", content: "Summarize this report." }],
    },
    { signal: controller.signal },
  );
  console.log(result.choices[0].message.content);
} finally {
  clearTimeout(timer);
}
```

## 59: How do you use tool calling with chatCompletion?

You describe your functions in the `tools` array using the OpenAI JSON schema format. When the model wants to call one, the response has a `tool_calls` list in `message`. You run the function yourself, then send its result back as a message with the role `tool` and the matching `tool_call_id`.

```js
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

const first = await client.chatCompletion({
  model: "deepseek-ai/DeepSeek-V4.1-Flash",
  messages: [{ role: "user", content: "Weather in Tbilisi?" }],
  tools,
});

const call = first.choices[0].message.tool_calls?.[0];
console.log(call?.function.name, call?.function.arguments);
```

## 60: How do you ask for structured JSON output?

Pass a `response_format` option with the type `json_schema` and a schema, as the OpenAI API does. Not every provider supports the same options, so check the `supported_parameters` field from the `/v1/models` response before you rely on it. Always validate the parsed JSON in your code, because a model can still return a value that does not match the schema.

## 61: How do you send an image to a vision model?

Set the `content` of a user message to an array that mixes text parts and `image_url` parts. The image can be a public URL or a base64 data URL. The model must be a vision-language model, so check its task and supported input before you send images.

```js
const result = await client.chatCompletion({
  model: "Qwen/Qwen2.5-VL-7B-Instruct",
  messages: [
    {
      role: "user",
      content: [
        { type: "text", text: "What is in this picture?" },
        {
          type: "image_url",
          image_url: { url: "https://example.com/cat.jpg" },
        },
      ],
    },
  ],
});

console.log(result.choices[0].message.content);
```

## 62: What is the Responses API and how does it differ from chat completions?

The Responses API is OpenAI's newer interface where a request takes an `input` field and returns an `output` list, which can hold text, tool calls and other items. Its state handling and tool calling differ from chat completions. The router documents that chat completion models also work through the Responses API, including tool calling, so you can use the OpenAI SDK's `responses.create` with the router base URL.

## 63: How do you create embeddings through the OpenAI-compatible router?

Call `client.embeddings.create` with the router base URL. The request goes to `/v1/embeddings`, and the response has a `data` array where each item holds an `embedding` vector. Use the same token and an embedding model id from the Hub.

```js
// Assumes an OpenAI client created with the router base URL, as in question 12.
const result = await client.embeddings.create({
  model: "Qwen/Qwen3-Embedding-8B",
  input: ["first document", "second document"],
});

const vectors = result.data.map((item) => item.embedding);
```

## 64: How would you batch embedding requests?

Send many inputs in one request by passing an array to `input` (OpenAI style) or `inputs` (the JavaScript client). One request with 100 short texts costs less overhead than 100 separate calls. Keep each batch within the model's input limit and retry only the failed batch when something goes wrong.

## 65: How do you check that a model is served before you ship?

Call the router's `/v1/models` endpoint or use `hf models ls` with the warm filter, then look for your model id in the response. A model can be listed on the Hub but served by no provider right now, so check at startup or in a health check. The same list also shows which providers serve it and their prices.

## 66: How can code check a model's license and gated status?

The Hub API returns model metadata at `https://huggingface.co/api/models/<model-id>`. The response includes a `gated` field and tags such as `license:apache-2.0`. You can read these fields in a build script to block models whose license does not fit your product.

```js
const response = await fetch(
  "https://huggingface.co/api/models/meta-llama/Llama-3.1-8B-Instruct",
  { headers: { Authorization: `Bearer ${process.env.HF_TOKEN}` } },
);
const info = await response.json();
console.log(
  info.gated,
  info.tags.filter((t) => t.startsWith("license:")),
);
```

## 67: What happens when your token cannot access a gated model?

The router returns an authorization error, such as a 401 or 403 status, when the token's account has not accepted the model's terms. The fix is for the account owner to open the model page while logged in and accept the terms. Your code should show a clear message in this case, not retry, because a retry will fail the same way.

## 68: How do you run a model in the browser with transformers.js?

Import `pipeline` from `@huggingface/transformers` and create a pipeline for a task. The first call downloads the model files, and later calls reuse them. Run it from browser code or a web worker, so the user's data stays on the device.

```js
import { pipeline } from "@huggingface/transformers";

const classify = await pipeline("sentiment-analysis");
const result = await classify("I love this library.");
console.log(result); // [{ label: 'POSITIVE', score: 0.99 }]
```

## 69: What do the dtype and device options do in transformers.js?

The `dtype` option picks the precision of the model weights, such as `"fp32"`, `"fp16"` or quantized formats like `"q4"`. Smaller types download faster and use less memory, at some cost in quality. The `device` option picks the runtime, for example `"wasm"` for the CPU or `"webgpu"` for the GPU in browsers that support it.

```js
const generator = await pipeline(
  "text-generation",
  "onnx-community/Qwen2.5-0.5B-Instruct",
  {
    dtype: "q4",
    device: "webgpu",
  },
);
```

## 70: How does transformers.js cache model files?

In the browser, the library stores the downloaded model files in the Cache API, so a later visit can load them without downloading again. You can see the cache under the browser developer tools. Plan for the first load to be slow, and show a progress message while the files download.

## 71: How do you call a Gradio Space from Node.js?

Use the `@gradio/client` package. `Client.connect` opens a connection to a Space by its name, and `predict` calls one of its endpoints with an endpoint name and the input values. The endpoint names and argument order come from the Space's API page, so read them before you write the call.

```js
import { Client } from "@gradio/client";

const app = await Client.connect("your-user/your-space");
const result = await app.predict("/predict", ["Hello from Node.js"]);

console.log(result.data);
```

The endpoint name (`/predict` here) and the argument list must match the Space's API page, which lists each endpoint and its parameters.

## 72: Why should you keep the Hugging Face token on a backend server?

A token in browser code can be read by anyone who opens the page, and they can use it until you revoke it. Put a small backend route in front of the router, have the browser call that route, and let the server add the token from an environment variable. This also lets you add rate limits and logging for your users.

## 73: What is a backend proxy for inference, and what does it look like?

It is a server route that accepts the user's request, checks it, and forwards the call to the router with the server's token. The route should limit the input size, the model id and the number of requests per user. It returns only the reply text, so the provider's raw response does not leak.

## 74: How do you call a dedicated Inference Endpoint with the JavaScript client?

Create a client as usual, then call `client.endpoint` with the endpoint URL. The returned object has the same task methods, such as `chatCompletion`, and sends them to your dedicated deployment instead of the shared router. This keeps your traffic on hardware you pay for.

```js
const dedicated = client.endpoint(
  "https://your-endpoint-id.endpoints.huggingface.cloud",
);

const result = await dedicated.chatCompletion({
  messages: [{ role: "user", content: "Hello from my endpoint." }],
  max_tokens: 100,
});

console.log(result.choices[0].message.content);
```

## 75: How do you estimate the cost of a chat call?

Read the `usage` object in the response, which holds `prompt_tokens` and `completion_tokens`. Multiply each count by the provider's price per token, which you can read from the pricing fields in `/v1/models`. Store the totals per user or per feature so you can see which parts of the app cost the most.

## 76: How does scale to zero work on an Inference Endpoint?

Scale to zero is a setting that reduces an endpoint to zero replicas when it gets no requests for a set period. On Hugging Face Inference Endpoints the idle period is 15 minutes, and you turn the feature on in the endpoint settings under automatic scale-to-zero. It saves money on low-traffic endpoints, but the next request has to wait for a cold start.

## 77: What happens to the first request after an endpoint scaled to zero?

The first request starts a new replica, and while the replica initializes, the endpoint answers with a `502 Bad Gateway`. There is no request queue on the endpoint, so the request is not held until the model is ready. The wait depends on the model size, so plan for a delay of seconds to minutes.

## 78: How do you handle the 502 responses that come during a cold start?

Retry the request after a pause, and stop after a fixed number of attempts. Keep the retry logic in one helper so every call site behaves the same. Tell the user that the model is starting up if the wait is long, rather than showing a generic error.

```js
async function callWhenReady(fn, maxAttempts = 10, waitMs = 5000) {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (err) {
      const coldStart = err.status === 502 || err.status === 503;
      if (!coldStart || attempt === maxAttempts) throw err;
      await new Promise((resolve) => setTimeout(resolve, waitMs));
    }
  }
}
```

## 79: How do you choose instance size and hardware for an endpoint?

Start from the model's memory need: the weights, the KV cache for the context length you use, and some headroom. Pick the smallest GPU that fits, then load test with realistic prompts to see the latency and throughput. Choosing a larger instance costs more per hour, even when it is idle, so match the size to your real traffic.

## 80: What access levels can an Inference Endpoint have?

Endpoints can be public, where anyone with the URL can call them, or protected, where the caller must send a valid Hugging Face token. Private access, which keeps traffic inside a network link with a cloud provider, is available on some plans. For a backend service, protected access with a fine-grained token is the simple default.

## 81: How do you pick an engine for a dedicated deployment?

Pick the engine that fits the model and your needs, such as vLLM or SGLang for large language models, and TEI for embeddings. TGI is in maintenance mode, so it is a poor choice for a new deployment. Check the engine's supported model list and parameters before you deploy, because support varies by model family.

## 82: How do you run TEI locally for embeddings?

Run the official TEI container with the model id and a port, then send a POST request to the `/embed` route with an `inputs` field. Use the CPU or GPU image that matches your machine. This gives you an embedding server you control, with no per-request provider charge.

```js
const response = await fetch("http://localhost:8080/embed", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ inputs: ["first sentence", "second sentence"] }),
});

const vectors = await response.json();
console.log(vectors.length, vectors[0].length);
```

## 83: How does the hf-inference provider bill requests?

The `hf-inference` provider is the old serverless service, now listed as one provider among others. Beyond included credits, you pay for each request based on how long it ran on the hardware and that hardware's price per second. The provider focuses mostly on CPU work, such as embeddings and smaller classic models, so it is not the choice for large chat models.

## 84: How do you turn off providers you do not want to use?

Open the Inference Providers settings on the Hugging Face site and switch off the providers you want to exclude. The router never sends your requests to a provider that is off, and naming one in a model suffix returns an error. Organizations have their own provider settings that apply when requests are billed to them.

## 85: How should a chat UI handle a stream that is cut off?

Keep the partial text that already arrived, mark the message as incomplete, and offer a retry button. Use an `AbortController` when the user leaves the page or presses stop, so the server does not keep paying for tokens that nobody reads. Do not save a half-finished reply as if it were complete.

## 86: How do you keep a chat history within the context window?

Count the tokens of the system prompt and the newest messages, and drop the oldest user and assistant turns until the total fits the limit with room for the reply. A simple approach is to keep the system message and the last N turns. For long conversations, summarize the dropped turns into one short message instead of losing them.

## 87: How do you choose between a large model and a small model?

A larger model usually answers harder questions better, but it costs more and responds more slowly. Start with a small model for simple tasks such as classification or extraction, and test it against a set of real examples. Move up in size only where the quality gap is clear in your measurements.

## 88: How do you compare two models for your app?

Build a small test set of real inputs with expected outputs or a rubric, run both models with the same settings, and score the results. Keep the prompt, the temperature and the max tokens the same for both. The Inference Playground is useful for quick checks, but a scored test set gives results you can repeat.

## 89: How does prompt caching affect cost?

Some providers charge less for input tokens that match a recently seen prompt prefix. The `/v1/models` response lists the cached input price for each provider, when the provider offers it. Keep the static part of your prompt, such as a long system message, at the start so it can match the cache.

## 90: How do you transcribe audio through the OpenAI-compatible router?

Send the audio file to `/v1/audio/transcriptions` with the OpenAI SDK, using an ASR model id such as an open Whisper model with a provider suffix if you want to pin one. The audio file is read as a stream. The response has a `text` field with the transcript.

```js
import fs from "node:fs";

const transcript = await client.audio.transcriptions.create({
  model: "openai/whisper-large-v3",
  file: fs.createReadStream("meeting.wav"),
});

console.log(transcript.text);
```

## 91: How do you generate speech through the router?

Call `client.audio.speech.create` with a TTS model id, the text as `input`, and a voice name that the model supports. The OpenAI SDK returns a binary response, so read it as an `ArrayBuffer` and write it to a file. Check the model card for the voice names it accepts.

```js
import { writeFile } from "node:fs/promises";

const speech = await client.audio.speech.create({
  model: "hexgrad/Kokoro-82M",
  input: "Hello from Hugging Face!",
  voice: "af_heart",
});

await writeFile("speech.mp3", Buffer.from(await speech.arrayBuffer()));
```

## 92: How can an organization attribute costs to a resource group?

Enterprise organizations that use Resource Groups can pass the resource group's id in the `X-HF-Bill-To` header instead of the organization name, or as the `billTo` value in the client. The token's user must be a member of that resource group. This gives finance teams a cost split by team or project.

## 93: How can you see which models and providers cost the most?

Each user can open the Inference Providers usage view in their settings, which breaks down the past month by model and provider. Enterprise organizations can also call the organization billing usage endpoint, which returns a daily time series by member, model and provider. Use these numbers to decide where to cache, batch or switch models.

## 94: What does the supported_parameters field tell you?

The `/v1/models` response lists, for each model and provider, the request parameters that the provider accepts. If you send a parameter that a provider does not support, the request can fail or the value can be ignored. Read this list before you depend on options such as `response_format` or `tools`.

## 95: How do you handle errors from the router in a typed way?

Check the HTTP status first. A 401 or 403 means a token or access problem, a 404 often means the model is not served, a 429 means rate limiting, a payment or credit error means the account needs funds, and a 5xx means a provider or server problem. Map each class to a clear message and a retry decision, so the user is not shown the raw provider error.

## 96: What retries does the OpenAI SDK do by default?

The OpenAI SDK retries some failed requests automatically, including connection errors, 408, 409, 429 and 5xx responses, with backoff. You can change the count with the `maxRetries` option when you create the client. Do not add a second retry loop on top without checking the total number of attempts.

```js
const client = new OpenAI({
  baseURL: "https://router.huggingface.co/v1",
  apiKey: process.env.HF_TOKEN,
  maxRetries: 3,
});
```

## 97: What should you log for inference calls?

Log the model id, the provider used if the response reports it, the token counts, the latency, the status code and a request id from your side. Avoid logging the full prompt and reply by default, because they often contain personal or secret data. If you must keep prompts for debugging, store them with a retention limit and access controls.

## 98: What is a Space and how can you use one as a backend?

A Space is a hosted app, and a Gradio Space exposes an API that your server can call with `@gradio/client`. You can use a Space as a backend for a prototype, such as an image tool or a custom pipeline. For production traffic, use a dedicated endpoint or your own server, because a Space's hardware and uptime depend on its settings.

## 99: How do you duplicate a Space to get your own copy?

Open the Space page and choose the duplicate option, which copies its code to your account or organization. You can then change the hardware, secrets and settings without affecting the original. Store any API keys in the Space's secrets, not in the code.

## 100: How do you pick between a dedicated endpoint and the router for a new product?

Start with the router for a prototype, because it needs no deployment and gives access to many models. Move to a dedicated endpoint when you need a fixed latency target, a private setup, a custom model or predictable cost at high volume. Measure the router's cost and latency first, so the switch decision is based on your own numbers.

# Advanced Questions (101-150)

## 101: How does the router decide between providers in default routing, and what can you tune?

Default routing compares each provider's effective price, which takes cache hit rates and the typical mix of input and output tokens into account, along with throughput, time to first token and recent failure or malformed tool call rates. The scores update in near real time, so traffic shifts away from a degraded provider on its own. You cannot set the weights yourself, but you can restrict the pool by turning providers off in settings or by pinning one with a suffix.

## 102: Why can a retry after a timeout double-charge a user?

A non-streaming request can finish on the provider and bill you even if your client gave up before the response arrived. If you retry, the second call is a new request and is billed again. To limit this, set a sensible timeout, retry only on errors that clearly mean nothing ran, and avoid retrying generation calls that have side effects in your own system.

## 103: How does failover interact with pinned providers in an SLA-sensitive app?

Failover only applies to unpinned requests, so a pinned provider that goes down returns an error to your app. If your service needs high availability, do not pin for every call. Use default routing for the main path, and pin only where you need data or price guarantees, with your own fallback logic for those cases.

## 104: What privacy questions should you ask before you send customer data through a router?

Each provider has its own data retention and training policies, and the router can send your request to any provider that serves the model and that you have not turned off. Check the provider list and each provider's policy, then decide whether to limit the pool. The Inference Providers settings include an option to turn off other OpenRouter providers, which skips the ones that are not listed in the settings, and this option matters for zero data retention requirements.

## 105: How would you set up least-privilege tokens for a team?

Create one fine-grained token per service, give it only the Inference Providers permission and any other permission the service really needs, and store it in that service's secret manager. Do not share a personal token across services. When a team member leaves or a service changes, rotate the token and remove the old one.

## 106: What is the fastest safe way to respond to a leaked token?

Revoke the token in the Hugging Face token settings first, because revocation stops misuse right away. Then check the usage view for unexpected requests and billing spikes, and roll the new token into every place it was stored. Finally, look at how it leaked, such as a commit or a client bundle, and add a secret scanner in CI.

## 107: How do you handle the risk of a token in a frontend bundle?

Anything shipped to the browser is public, so a token there is effectively published. Move the call to a backend route, add per-user rate limits, and set a spending limit on the account or organization. If you must run inference in the browser, use a model with transformers.js instead of a remote call that needs a secret.

## 108: How do you limit concurrency when calling the router at scale?

Use a semaphore or a queue library to cap the number of in-flight requests, and choose the cap from the rate limits you observe and the latency you want. Without a cap, a burst from a job runner can trigger a wave of 429 responses that slows everything. Pair the cap with backoff and jitter so retries do not synchronize.

```js
import PQueue from "p-queue";

const queue = new PQueue({ concurrency: 8 });

const answers = await Promise.all(
  prompts.map((prompt) =>
    queue.add(() =>
      client.chatCompletion({
        model: "deepseek-ai/DeepSeek-V4.1-Flash",
        messages: [{ role: "user", content: prompt }],
      }),
    ),
  ),
);
```

## 109: How do you cache model responses safely?

Build the cache key from the model id, the provider policy, the full message list, the sampling options and any tool definitions, then hash it. Only cache requests whose output you can reuse, such as deterministic extraction, and set a time to live. Never cache replies that contain user-specific data under a shared key.

## 110: What are the limits of semantic caching with embeddings?

A semantic cache returns a stored answer when a new question is close to an old one in embedding space. Close does not mean equal, so two questions with different negations or numbers can match. Set a high similarity threshold, store the source question with the answer, and test the cache against pairs that should not match.

## 111: How do you measure time to first token and total latency for a stream?

Record a timestamp before the call, a second one when the first chunk with text arrives, and a third one when the stream ends. Time to first token is the gap between the first two, and the total latency is the gap between the first and third. Report percentiles such as p50 and p95 rather than averages, because a few slow calls hide in an average.

## 112: How does batching help embedding throughput, and where does it stop helping?

Batching reduces per-request overhead and lets the server use its hardware more efficiently. Past a certain batch size, the server runs out of memory or the request payload gets too large, and latency grows for every item in the batch. Measure the throughput at several batch sizes and pick the point before the curve flattens.

## 113: How do you estimate GPU memory for an LLM endpoint?

The weights take roughly the parameter count times the bytes per parameter, so an 8 billion parameter model in 16-bit precision needs about 16 GB. The KV cache grows with the number of concurrent requests and the context length, so it can take as much memory as the weights for long contexts. Add headroom for activations and the runtime, then test with the real context length.

## 114: How do quantized models change the trade-offs in transformers.js?

Quantized weights, such as 4-bit formats, cut download size and memory use, which matters a lot in a browser where the user waits for the download. The quality loss depends on the model and the task, so test the quantized variant on your own data. Choose the variant from the model repo, because a quantized build may be a different repo or a separate file set.

## 115: How do you pick between WebGPU and WebAssembly in transformers.js?

WebGPU runs the model on the GPU and is much faster on supported browsers, while WebAssembly runs on the CPU and works almost everywhere. Detect WebGPU support at runtime, and fall back to `wasm` when the adapter request fails. Show a note to the user when the fallback is slower, so the lower speed is not mistaken for a bug.

## 116: Why run transformers.js in a Web Worker?

Model loading and inference are heavy, and running them on the main thread freezes the page. A Web Worker runs the pipeline in its own thread and sends messages back with results and progress events. This keeps the UI responsive during the first download and during each call.

## 117: How do you run transformers.js in a Node.js server, and what is the catch?

The same package works in Node.js, and it runs the ONNX model on the CPU, so it needs no remote API call. The catch is that each worker process loads its own copy of the model into memory, so you must control the number of processes. Load the pipeline once at startup and reuse it for every request.

## 118: What is continuous batching and why do LLM servers use it?

Continuous batching lets a server add new requests into a batch while earlier requests are still generating tokens. A request that finishes early frees its slot right away, so the GPU stays busy and the queue moves faster. vLLM and SGLang both use this idea, and it is a main reason they outperform simple one-request-at-a-time serving for chat traffic.

## 119: What is PagedAttention in vLLM?

PagedAttention stores the KV cache in fixed-size blocks instead of one large contiguous buffer per request. This cuts memory waste from fragmentation and lets more requests share the GPU. For you as an app developer, it means more concurrent users per GPU at the same latency.

## 120: How do LoRA adapters fit into a dedicated deployment?

A LoRA adapter is a small set of extra weights trained on top of a base model. Some serving engines can load several adapters on one base model, so you can serve many fine-tuned variants without a separate GPU for each. Check the engine's documentation for the exact adapter support and the file format it accepts.

## 121: How do you decide between a dedicated endpoint and the shared router on cost?

Compare the hourly cost of the endpoint at your expected utilization with the per-token or per-request cost from the router for the same traffic. A dedicated endpoint that sits idle costs money with no output, while a busy one can be much cheaper per token. Include the cost of the cold-start delay and the engineering work to run the endpoint in the comparison.

## 122: What autoscaling signals can an endpoint use?

Endpoints can scale on utilization and on the number of pending requests, and the pending-request threshold is adjustable in the endpoint settings. Scale to zero adds a separate rule based on time with no traffic. Pick a signal that matches the bottleneck: utilization for steady load, and pending requests when the queue grows during bursts.

## 123: How do you replace a model version on an endpoint with no downtime?

Create a second endpoint with the new model version, send a small share of traffic to it, and watch error rates and latency. When the new one is healthy, move all traffic over and keep the old endpoint for a short rollback window before you delete it. Doing this in your router or load balancer keeps the change out of the app code.

## 124: What health signals should you watch for a production endpoint?

Track the rate of 5xx and 502 responses, request latency at p50 and p95, the time to first token for streaming calls, the queue depth or pending requests, and the replica count. A rising 502 rate during low traffic often means cold starts, and a rising queue during high traffic means you need more capacity. Alert on these signals, not on the total request count alone.

## 125: How do you verify that a new engine serves the same answers as the old one?

Run both endpoints on a fixed set of prompts with greedy or low-temperature sampling, then compare the outputs on exact match, a judge model, or a task score. Small numeric differences are normal across engines, so focus on regressions in format, tool calls and safety behavior. Record the results so the team can compare the next upgrade against the same baseline.

## 126: How do you guard a model's tool calls against prompt injection?

Treat text from retrieved pages, emails or user uploads as untrusted, even when it sits inside a tool result. Give the model a short allowlist of tools, validate every argument against a schema, and require a user confirmation for actions with side effects. Never let a tool call run a shell command or a query built from raw model output.

## 127: How do you validate model output before it reaches users or other systems?

Parse structured output with a schema validator such as Zod, and reject or retry when it fails. For free text, check length, language, and banned content with a separate rule or classifier. Log the rejects, because they show where the prompt or the model needs work.

## 128: Why should you prefer safetensors files over pickle-based weights?

Pickle files can run arbitrary code when they load, so a malicious repo can compromise the machine that loads it. Safetensors stores only tensors and metadata, so loading it does not execute code. When you choose a model, prefer repos that ship safetensors, and check the repo's files and author before you load anything from it.

## 129: How do you handle PII in prompts sent to a third-party provider?

Redact or pseudonymize personal data before the request leaves your server, and keep the mapping on your side. Choose providers with a data policy that fits your contracts, and turn off the ones that do not. Record which data classes each feature sends, so a privacy review can check the flow.

## 130: How would you rate-limit users of an inference feature?

Apply a limit per user and per organization, measured in requests and in tokens, using a sliding window in Redis or a similar store. Count the tokens from the usage object after each call, and reject new calls when the budget is spent. Return a clear message with the time when the budget resets.

## 131: What does an organization gain from turning providers off in its settings?

It gives admins one place to limit where company data goes and which vendors bill to the company. Requests billed to the organization follow those settings, even if a user has a different personal setting. Pinning a disabled provider returns an error, so the rule is enforced by the router and not only by a policy document.

## 132: How do you design a multi-model fallback chain?

Put the models in order of preference, and for each request try the first one with a timeout, then move to the next on a retryable error. Keep the prompt compatible across models, and check each model's supported parameters first. Log which model answered, so you can see how often the fallback runs and whether the quality is acceptable.

## 133: How do you detect quality drift in a model served by a provider?

Run a fixed evaluation set on a schedule, such as nightly, and track the scores over time. A change in the provider or the model's serving stack can shift the answers without a change in the model id. Pin the expected output format in your tests, so a silent change shows up as a failing check.

## 134: How does a RAG service use feature extraction and chat completion together?

Embed the documents once with a feature extraction model and store the vectors in a vector index. For each question, embed the question with the same model, retrieve the nearest chunks, and pass them to a chat model with clear instructions to answer only from that text. Use the same embedding model for indexing and querying, because mixing models breaks the similarity scores.

## 135: How would you migrate code from the legacy serverless API to Inference Providers?

Replace the old `api-inference.huggingface.co/models/<id>` URLs with the router base URL or the `@huggingface/inference` client, and send the token as a bearer header. Check each task's request and response shape, because the chat, embedding and image routes have different formats. Run the old and new paths side by side on a test set before you switch traffic.

## 136: How do you process a large batch of documents with a cost limit?

Read the documents in chunks, run a concurrency-limited queue, and record the token usage of each call. Stop the job when the running total reaches the budget, and save the results of each chunk so a restart does not pay twice. Choose a cheaper model for the first pass and a stronger one only for the chunks that need it.

## 137: How do you handle a sudden spike in 502 errors from a dedicated endpoint?

First check whether the endpoint scaled to zero or whether replicas are starting after a deploy, because both give 502 responses during initialization. Check the queue depth and the replica count, then raise the minimum replicas or the scaling threshold if the traffic is real. Add retry with backoff in the client, and check the endpoint logs for out-of-memory errors that restart the replica.

## 138: What causes an endpoint replica to restart repeatedly?

A common cause is out-of-memory errors, when the weights plus the KV cache for the chosen context length do not fit the GPU. Another cause is a bad engine argument or a model file that the engine cannot load. Read the container logs, lower the context length or pick a bigger instance, and test the change with a load test.

## 139: How do you test an app that calls the router without spending real money every run?

Put the model call behind an interface, and use a fake implementation in unit tests that returns recorded responses. Run a small set of live calls in a separate integration job with a spending cap. Record the real responses once, store them as fixtures, and refresh them on a schedule so the fakes do not drift.

## 140: Why can the same prompt produce different answers across runs?

Sampling with a temperature above zero is random by design, and the provider can also change batching or the hardware, which shifts floating point results. Even at temperature zero, the output can vary slightly across providers and versions. For tests, compare the structure and the key facts, not the exact wording.

## 141: How should you design the retry policy for a streaming chat endpoint?

Retry only before the first token arrives, because a retry after partial output sends the user a duplicate or a mix of two answers. After the stream has started, show an error and let the user ask again. Set a timeout for the first token separately from the total time.

## 142: What is a good way to use transformers.js for a privacy-first feature?

Load a small model such as a sentiment or entity model in the browser, so the text never leaves the device. Show the user what runs locally, cache the model after the first download, and fall back to a server call only with a clear opt-in. Test the model size against the devices your users have.

## 143: How do you handle model weights that are gated or license-restricted in a CI build?

Store the token as a CI secret with read access for the gated repos, and download the weights in a separate, cached step. Do not commit the weights to git. Record the model id, the revision and the license in your build output, so a later audit can tell which terms applied to each release.

## 144: How do you pin a model revision so an update does not change your app?

Pass a specific commit hash or tag as the revision when you download or load the model, instead of the default branch. Record that revision in your config and update it on purpose after testing. This prevents a silent change to the weights or the tokenizer from breaking production.

## 145: How do you design an incident response for an upstream provider outage?

Detect the outage with health checks and error-rate alerts, then switch unpinned traffic to the router's default routing or to another configured model. Degrade the feature with a visible message if no fallback exists, and keep a status page entry for users. After recovery, review which requests were affected and whether any were billed twice.

## 146: What are the trade-offs of a Space versus a dedicated endpoint for a public demo?

A Space is quick to publish, has a built-in UI, and is easy to share with the community, which suits demos and experiments. A dedicated endpoint is better for stable APIs with SLA-like expectations, private traffic and custom scaling. Plan for the Space's hardware limits and sleep behavior, and do not use it as the only path for paying customers.

## 147: How would you design a streaming chat service for thousands of users?

Use a stateless backend that forwards streams from the router, with a connection limit per instance and a load balancer that supports long-lived connections. Store the conversation in a database, not in memory, so any instance can resume it. Watch the concurrency, the first-token latency and the cost per user, and set per-user limits before launch.

## 148: How do you choose a chunk size and overlap for embedding long documents?

Choose a chunk size that fits the embedding model's input limit and keeps one idea together, often a few hundred tokens. Add a small overlap so a sentence cut at the boundary still appears in one chunk whole. Test retrieval quality on real questions, because the best size depends on the documents and the model.

## 149: How do you decide when to use a reranker after embedding retrieval?

Use a reranker when the first retrieval returns many loosely related chunks and the top results are not the best ones. A reranker scores each query and chunk pair more carefully than vector similarity, at a higher cost per pair. Measure recall at the top few results before and after adding the reranker, and keep it only if the gain is clear.

## 150: What would you check first in a code review of an app that uses Hugging Face inference?

Check that the token comes only from the server environment and never reaches the browser, and that the token has the fine-grained permissions it needs. Look for timeouts, retries with backoff, concurrency limits and a cap on tokens per request. Confirm the license and gating status of each model, the data policy of the providers in use, and that the code logs no raw personal data.
