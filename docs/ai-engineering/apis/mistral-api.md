# Mistral API Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about the Mistral API: 50 easy, 50 moderate and 50 advanced. The answers target the `@mistralai/mistralai` TypeScript SDK (v2) and the public REST API at `https://api.mistral.ai`. Model names, limits and prices change often, so check the official Mistral docs before you depend on a specific value.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Mistral AI and what is La Plateforme?](#1-what-is-mistral-ai-and-what-is-la-plateforme)
- [2: What is the Mistral API?](#2-what-is-the-mistral-api)
- [3: How do you install the Mistral SDK for JavaScript?](#3-how-do-you-install-the-mistral-sdk-for-javascript)
- [4: How do you create a Mistral client in Node.js?](#4-how-do-you-create-a-mistral-client-in-nodejs)
- [5: Where should you keep your Mistral API key?](#5-where-should-you-keep-your-mistral-api-key)
- [6: How do you send a first chat request with the SDK?](#6-how-do-you-send-a-first-chat-request-with-the-sdk)
- [7: What is the chat completions endpoint?](#7-what-is-the-chat-completions-endpoint)
- [8: What roles can a message have in a chat request?](#8-what-roles-can-a-message-have-in-a-chat-request)
- [9: What is a system message?](#9-what-is-a-system-message)
- [10: What does the model name "mistral-large-latest" mean?](#10-what-does-the-model-name-mistral-large-latest-mean)
- [11: What is the difference between the Large, Medium, Small and Ministral models?](#11-what-is-the-difference-between-the-large-medium-small-and-ministral-models)
- [12: What is Codestral?](#12-what-is-codestral)
- [13: Which sampling parameters does the chat endpoint accept?](#13-which-sampling-parameters-does-the-chat-endpoint-accept)
- [14: What does max_tokens do?](#14-what-does-max_tokens-do)
- [15: How do you stream a chat response?](#15-how-do-you-stream-a-chat-response)
- [16: What does a chat response contain?](#16-what-does-a-chat-response-contain)
- [17: What values can finish_reason have?](#17-what-values-can-finish_reason-have)
- [18: What is an embedding?](#18-what-is-an-embedding)
- [19: How do you create embeddings with the SDK?](#19-how-do-you-create-embeddings-with-the-sdk)
- [20: What is the fill-in-the-middle (FIM) endpoint for?](#20-what-is-the-fill-in-the-middle-fim-endpoint-for)
- [21: What is a context window?](#21-what-is-a-context-window)
- [22: What is a token, and how is it counted?](#22-what-is-a-token-and-how-is-it-counted)
- [23: How does the API authenticate requests?](#23-how-does-the-api-authenticate-requests)
- [24: How do you call the chat endpoint with plain fetch?](#24-how-do-you-call-the-chat-endpoint-with-plain-fetch)
- [25: What is an open-weight model?](#25-what-is-an-open-weight-model)
- [26: What are the main endpoints of the API?](#26-what-are-the-main-endpoints-of-the-api)
- [27: What does the OCR endpoint do?](#27-what-does-the-ocr-endpoint-do)
- [28: What is the moderation endpoint for?](#28-what-is-the-moderation-endpoint-for)
- [29: What is the Batch API?](#29-what-is-the-batch-api)
- [30: What is an agent in the Mistral API?](#30-what-is-an-agent-in-the-mistral-api)
- [31: What is the difference between chat completions and the Agents API?](#31-what-is-the-difference-between-chat-completions-and-the-agents-api)
- [32: What can you do with the models endpoint?](#32-what-can-you-do-with-the-models-endpoint)
- [33: What is function calling?](#33-what-is-function-calling)
- [34: What is JSON mode?](#34-what-is-json-mode)
- [35: What is the difference between a "latest" alias and a dated model version?](#35-what-is-the-difference-between-a-latest-alias-and-a-dated-model-version)
- [36: What is the Files API used for?](#36-what-is-the-files-api-used-for)
- [37: What does the server option do in the SDK?](#37-what-does-the-server-option-do-in-the-sdk)
- [38: What does a 401 error from the Mistral API mean?](#38-what-does-a-401-error-from-the-mistral-api-mean)
- [39: What does a 422 error from the Mistral API mean?](#39-what-does-a-422-error-from-the-mistral-api-mean)
- [40: What does a 429 error mean?](#40-what-does-a-429-error-mean)
- [41: What does HTTP 402 mean on Mistral?](#41-what-does-http-402-mean-on-mistral)
- [42: What is a rate limit in the Mistral API?](#42-what-is-a-rate-limit-in-the-mistral-api)
- [43: How does automatic retry work in the SDK?](#43-how-does-automatic-retry-work-in-the-sdk)
- [44: Is Le Chat the same as the Mistral API?](#44-is-le-chat-the-same-as-the-mistral-api)
- [45: What is the Responses endpoint?](#45-what-is-the-responses-endpoint)
- [46: What is a stop sequence?](#46-what-is-a-stop-sequence)
- [47: How do you send an image to a multimodal model?](#47-how-do-you-send-an-image-to-a-multimodal-model)
- [48: What is the difference between a prompt and a message?](#48-what-is-the-difference-between-a-prompt-and-a-message)
- [49: Why does the model sometimes not know recent events?](#49-why-does-the-model-sometimes-not-know-recent-events)
- [50: Why should you not call the Mistral API directly from browser code?](#50-why-should-you-not-call-the-mistral-api-directly-from-browser-code)

### Moderate Questions (51-100)

- [51: How does the function calling loop work from start to finish?](#51-how-does-the-function-calling-loop-work-from-start-to-finish)
- [52: What do the tool_choice values mean?](#52-what-do-the-tool_choice-values-mean)
- [53: What does parallel_tool_calls control?](#53-what-does-parallel_tool_calls-control)
- [54: Why must each tool result carry the tool call ID?](#54-why-must-each-tool-result-carry-the-tool-call-id)
- [55: Why should you validate the arguments from a tool call?](#55-why-should-you-validate-the-arguments-from-a-tool-call)
- [56: What is JSON mode and how does it differ from a JSON schema?](#56-what-is-json-mode-and-how-does-it-differ-from-a-json-schema)
- [57: How do you parse and check a JSON mode reply?](#57-how-do-you-parse-and-check-a-json-mode-reply)
- [58: How do you pick a model for a task?](#58-how-do-you-pick-a-model-for-a-task)
- [59: How do you control randomness for repeatable output?](#59-how-do-you-control-randomness-for-repeatable-output)
- [60: How do you use FIM to complete code in an editor?](#60-how-do-you-use-fim-to-complete-code-in-an-editor)
- [61: How do you build a basic RAG pipeline with Mistral embeddings?](#61-how-do-you-build-a-basic-rag-pipeline-with-mistral-embeddings)
- [62: How do you embed a large list of texts?](#62-how-do-you-embed-a-large-list-of-texts)
- [63: How do you extract text from a PDF with the OCR endpoint?](#63-how-do-you-extract-text-from-a-pdf-with-the-ocr-endpoint)
- [64: How do you OCR a file that is on your own disk?](#64-how-do-you-ocr-a-file-that-is-on-your-own-disk)
- [65: What does the OCR response contain besides text?](#65-what-does-the-ocr-response-contain-besides-text)
- [66: How do you use the moderation endpoint in a chat app?](#66-how-do-you-use-the-moderation-endpoint-in-a-chat-app)
- [67: What is the classifications endpoint?](#67-what-is-the-classifications-endpoint)
- [68: How do you make a batch job?](#68-how-do-you-make-a-batch-job)
- [69: What should a batch input line look like?](#69-what-should-a-batch-input-line-look-like)
- [70: When is the Batch API a good choice?](#70-when-is-the-batch-api-a-good-choice)
- [71: How do you create an agent with the SDK?](#71-how-do-you-create-an-agent-with-the-sdk)
- [72: How do you start and continue a conversation with an agent?](#72-how-do-you-start-and-continue-a-conversation-with-an-agent)
- [73: What is the difference between starting a conversation with an agent and with a model?](#73-what-is-the-difference-between-starting-a-conversation-with-an-agent-and-with-a-model)
- [74: How do you count tokens before you send a request?](#74-how-do-you-count-tokens-before-you-send-a-request)
- [75: How do you track the cost of your API calls?](#75-how-do-you-track-the-cost-of-your-api-calls)
- [76: How do you handle errors from the SDK?](#76-how-do-you-handle-errors-from-the-sdk)
- [77: How do you change the retry behavior of the SDK?](#77-how-do-you-change-the-retry-behavior-of-the-sdk)
- [78: How do you limit how many requests run at once?](#78-how-do-you-limit-how-many-requests-run-at-once)
- [79: How do you back off when you get a rate limit error?](#79-how-do-you-back-off-when-you-get-a-rate-limit-error)
- [80: How do you stop a streamed response early?](#80-how-do-you-stop-a-streamed-response-early)
- [81: When should you use streaming instead of a normal call?](#81-when-should-you-use-streaming-instead-of-a-normal-call)
- [82: How do you keep system prompts maintainable?](#82-how-do-you-keep-system-prompts-maintainable)
- [83: How do you test prompts?](#83-how-do-you-test-prompts)
- [84: What should you do when a model is deprecated?](#84-what-should-you-do-when-a-model-is-deprecated)
- [85: When would you choose the Responses endpoint instead of chat completions?](#85-when-would-you-choose-the-responses-endpoint-instead-of-chat-completions)
- [86: What are built-in connectors in the agents API?](#86-what-are-built-in-connectors-in-the-agents-api)
- [87: How do you keep personal data out of model calls?](#87-how-do-you-keep-personal-data-out-of-model-calls)
- [88: How do you handle documents longer than the context window?](#88-how-do-you-handle-documents-longer-than-the-context-window)
- [89: How do you keep a multi-turn chat history in a web backend?](#89-how-do-you-keep-a-multi-turn-chat-history-in-a-web-backend)
- [90: How do you stream a chat reply to a browser from a Node.js server?](#90-how-do-you-stream-a-chat-reply-to-a-browser-from-a-nodejs-server)
- [91: When should you fine-tune a model instead of using prompts?](#91-when-should-you-fine-tune-a-model-instead-of-using-prompts)
- [92: How do you start a fine-tuning job?](#92-how-do-you-start-a-fine-tuning-job)
- [93: What makes good fine-tuning data?](#93-what-makes-good-fine-tuning-data)
- [94: How do you evaluate a fine-tuned model?](#94-how-do-you-evaluate-a-fine-tuned-model)
- [95: How is fine-tuning different from RAG?](#95-how-is-fine-tuning-different-from-rag)
- [96: How do you read the results of a batch job?](#96-how-do-you-read-the-results-of-a-batch-job)
- [97: How do you pick max_tokens for a task?](#97-how-do-you-pick-max_tokens-for-a-task)
- [98: What is the chat moderation endpoint?](#98-what-is-the-chat-moderation-endpoint)
- [99: How do you test code that calls the Mistral API without spending money?](#99-how-do-you-test-code-that-calls-the-mistral-api-without-spending-money)
- [100: How do you handle a request that takes too long?](#100-how-do-you-handle-a-request-that-takes-too-long)

### Advanced Questions (101-150)

- [101: Why do output tokens cost more and arrive slower than input tokens?](#101-why-do-output-tokens-cost-more-and-arrive-slower-than-input-tokens)
- [102: What is a KV cache and why does it matter for latency?](#102-what-is-a-kv-cache-and-why-does-it-matter-for-latency)
- [103: What is a mixture-of-experts model, and how do Mistral's sparse models use it?](#103-what-is-a-mixture-of-experts-model-and-how-do-mistrals-sparse-models-use-it)
- [104: What is sliding window attention?](#104-what-is-sliding-window-attention)
- [105: How does grouped-query attention reduce memory use?](#105-how-does-grouped-query-attention-reduce-memory-use)
- [106: How would you design a provider layer that can switch between Mistral and another vendor?](#106-how-would-you-design-a-provider-layer-that-can-switch-between-mistral-and-another-vendor)
- [107: Is a Mistral chat call safe to retry?](#107-is-a-mistral-chat-call-safe-to-retry)
- [108: How do you design for EU data residency?](#108-how-do-you-design-for-eu-data-residency)
- [109: How do you scope API keys and workspaces for multiple services?](#109-how-do-you-scope-api-keys-and-workspaces-for-multiple-services)
- [110: What is prompt injection and how does it affect OCR and tool outputs?](#110-what-is-prompt-injection-and-how-does-it-affect-ocr-and-tool-outputs)
- [111: Why should you never run model output as code or as a command?](#111-why-should-you-never-run-model-output-as-code-or-as-a-command)
- [112: How do you give a tool the right level of access?](#112-how-do-you-give-a-tool-the-right-level-of-access)
- [113: How do you plan throughput against rate limits?](#113-how-do-you-plan-throughput-against-rate-limits)
- [114: What are the trade-offs between a semantic cache and an exact cache?](#114-what-are-the-trade-offs-between-a-semantic-cache-and-an-exact-cache)
- [115: How do you separate time to first token from total latency?](#115-how-do-you-separate-time-to-first-token-from-total-latency)
- [116: How do you trace LLM calls in production?](#116-how-do-you-trace-llm-calls-in-production)
- [117: What are the risks of using an LLM as a judge in evaluations?](#117-what-are-the-risks-of-using-an-llm-as-a-judge-in-evaluations)
- [118: How do you recover from a stream that breaks halfway?](#118-how-do-you-recover-from-a-stream-that-breaks-halfway)
- [119: How do you bound an agent loop?](#119-how-do-you-bound-an-agent-loop)
- [120: What are the trade-offs between the Agents API and your own tool loop?](#120-what-are-the-trade-offs-between-the-agents-api-and-your-own-tool-loop)
- [121: What does server-side conversation state mean for data deletion?](#121-what-does-server-side-conversation-state-mean-for-data-deletion)
- [122: How do you handle structured output that is cut off?](#122-how-do-you-handle-structured-output-that-is-cut-off)
- [123: When is a long context window better than RAG, and when is it worse?](#123-when-is-a-long-context-window-better-than-rag-and-when-is-it-worse)
- [124: What happens to your index when you change the embedding model?](#124-what-happens-to-your-index-when-you-change-the-embedding-model)
- [125: How do you roll out a model upgrade safely?](#125-how-do-you-roll-out-a-model-upgrade-safely)
- [126: How do you design a fallback from one model to another?](#126-how-do-you-design-a-fallback-from-one-model-to-another)
- [127: What is a circuit breaker, and where would you use one with the Mistral API?](#127-what-is-a-circuit-breaker-and-where-would-you-use-one-with-the-mistral-api)
- [128: How do retries at several layers multiply?](#128-how-do-retries-at-several-layers-multiply)
- [129: How would you mitigate prompt injection in an agent that reads email and calls tools?](#129-how-would-you-mitigate-prompt-injection-in-an-agent-that-reads-email-and-calls-tools)
- [130: What do Mistral's open-weight models give you that the hosted API does not?](#130-what-do-mistrals-open-weight-models-give-you-that-the-hosted-api-does-not)
- [131: How do you estimate GPU memory for self-hosting a model?](#131-how-do-you-estimate-gpu-memory-for-self-hosting-a-model)
- [132: What is quantization, and what does it cost in quality?](#132-what-is-quantization-and-what-does-it-cost-in-quality)
- [133: How do you serve an open-weight Mistral model behind an OpenAI-compatible endpoint?](#133-how-do-you-serve-an-open-weight-mistral-model-behind-an-openai-compatible-endpoint)
- [134: How do you decide between self-hosting and the hosted API?](#134-how-do-you-decide-between-self-hosting-and-the-hosted-api)
- [135: Why do token counts differ between models and providers?](#135-why-do-token-counts-differ-between-models-and-providers)
- [136: How do you process a large document set with the OCR endpoint?](#136-how-do-you-process-a-large-document-set-with-the-ocr-endpoint)
- [137: How do you keep a document pipeline reproducible after an OCR model change?](#137-how-do-you-keep-a-document-pipeline-reproducible-after-an-ocr-model-change)
- [138: How do you verify that a cited passage really came from the source?](#138-how-do-you-verify-that-a-cited-passage-really-came-from-the-source)
- [139: How do you reproduce a bad answer from production?](#139-how-do-you-reproduce-a-bad-answer-from-production)
- [140: What should you do when cost suddenly spikes?](#140-what-should-you-do-when-cost-suddenly-spikes)
- [141: How do you version tool schemas so older clients keep working?](#141-how-do-you-version-tool-schemas-so-older-clients-keep-working)
- [142: How do you isolate tenants in a multi-tenant app that uses Mistral?](#142-how-do-you-isolate-tenants-in-a-multi-tenant-app-that-uses-mistral)
- [143: How would you decide whether a feature needs an agent at all?](#143-how-would-you-decide-whether-a-feature-needs-an-agent-at-all)
- [144: How do you handle moderation false positives?](#144-how-do-you-handle-moderation-false-positives)
- [145: What should an audit log for LLM calls contain?](#145-what-should-an-audit-log-for-llm-calls-contain)
- [146: How do you test resilience to API errors?](#146-how-do-you-test-resilience-to-api-errors)
- [147: How do you prevent a stream consumer from blocking the server?](#147-how-do-you-prevent-a-stream-consumer-from-blocking-the-server)
- [148: How do you keep evaluation results stable across runs in CI?](#148-how-do-you-keep-evaluation-results-stable-across-runs-in-ci)
- [149: How do you explain the cost of a batch job to a product manager?](#149-how-do-you-explain-the-cost-of-a-batch-job-to-a-product-manager)
- [150: How would you take a Mistral-based feature from prototype to production?](#150-how-would-you-take-a-mistral-based-feature-from-prototype-to-production)

---

# Easy Questions (1-50)

## 1: What is Mistral AI and what is La Plateforme?

Mistral AI is a company that builds large language models, some of them open weight. La Plateforme is Mistral's hosted platform where developers get an API key, call the models over HTTP, and pay for what they use. The SDK and the REST API both talk to La Plateforme.

## 2: What is the Mistral API?

The Mistral API is an HTTP API for using Mistral models from your own code. You send a JSON request with a model name and your input, and you get back JSON with the model's output. It covers chat, embeddings, OCR, moderation, agents, batch jobs and more.

## 3: How do you install the Mistral SDK for JavaScript?

The official TypeScript SDK is published as `@mistralai/mistralai`. You install it with npm, pnpm, yarn or bun.

```bash
npm install @mistralai/mistralai
```

The package is ESM only. A CommonJS project can load it with `await import("@mistralai/mistralai")`.

## 4: How do you create a Mistral client in Node.js?

Import the `Mistral` class and create an instance with your API key. The SDK reads the key from the `apiKey` option you pass in.

```javascript
import { Mistral } from "@mistralai/mistralai";

const client = new Mistral({
  apiKey: process.env.MISTRAL_API_KEY,
});
```

## 5: Where should you keep your Mistral API key?

Keep it in an environment variable or a secret manager, never in source code or in front-end code. The SDK's default variable name is `MISTRAL_API_KEY`. If the key leaks, revoke it in the Mistral console and create a new one.

## 6: How do you send a first chat request with the SDK?

Call `client.chat.complete` with a model name and a `messages` array. The method returns a promise that resolves to the completion.

```javascript
const result = await client.chat.complete({
  model: "mistral-large-latest",
  messages: [{ role: "user", content: "Say hello in French." }],
});

console.log(result.choices[0].message.content);
```

## 7: What is the chat completions endpoint?

The chat completions endpoint is `POST https://api.mistral.ai/v1/chat/completions`. It takes a model name and a list of messages, and returns one or more choices. The SDK method for it is `client.chat.complete`.

## 8: What roles can a message have in a chat request?

The main roles are `system`, `user`, `assistant` and `tool`. A `user` message holds what the person asked. An `assistant` message holds a reply from the model, and a `tool` message holds the result of a function call.

## 9: What is a system message?

A system message gives the model its instructions, such as its tone, its limits or the output format. It goes first in the `messages` array. The model treats it as background rules, not as something the user said.

## 10: What does the model name "mistral-large-latest" mean?

It is an alias. Mistral points the alias at the newest version of the Large model. Aliases are handy for trying things out, but a dated model name gives you a fixed version, so your results change less over time.

## 11: What is the difference between the Large, Medium, Small and Ministral models?

The models trade quality for speed and cost. Large models handle the hardest reasoning and writing tasks. Small and Ministral models are cheaper and faster, and they fit simple jobs such as classification, extraction and short answers. Ministral models are built to be small enough for edge devices.

## 12: What is Codestral?

Codestral is Mistral's model for code. It is tuned for writing, completing and explaining code. It is also the model that the fill-in-the-middle endpoint uses, so you can use it for editor autocomplete.

## 13: Which sampling parameters does the chat endpoint accept?

The chat endpoint accepts `temperature`, `top_p`, `max_tokens`, `stop`, `random_seed` and a few others. Temperature controls how random the output is. Lower values give more predictable answers, and higher values give more varied ones.

## 14: What does max_tokens do?

It sets the largest number of tokens the model may generate in its reply. It does not limit the input. If the reply hits the limit, `finish_reason` is `length`, so the answer may be cut off.

## 15: How do you stream a chat response?

Call `client.chat.stream` instead of `complete`. It returns an async iterable, so you read the chunks with `for await`. Each chunk holds the new text in `delta.content`.

```javascript
const stream = await client.chat.stream({
  model: "mistral-small-latest",
  messages: [{ role: "user", content: "Write a haiku about rain." }],
});

for await (const event of stream) {
  const text = event.data.choices[0].delta.content;
  if (text) process.stdout.write(text);
}
```

## 16: What does a chat response contain?

The response has an `id`, a `model` name, a `choices` array, and a `usage` object. Each choice has a `message` with the reply text and a `finish_reason`. The `usage` object gives `prompt_tokens`, `completion_tokens` and `total_tokens`, which you use to track cost.

## 17: What values can finish_reason have?

Common values are `stop` (the model finished on its own), `length` (it hit `max_tokens` or the context limit), and `tool_calls` (it wants you to run a function). Check it before you trust the reply, because `length` means the text is probably incomplete.

## 18: What is an embedding?

An embedding is a list of numbers that represents the meaning of a piece of text. Texts with similar meaning get vectors that are close together. You use embeddings for search, clustering, and retrieval in RAG systems.

## 19: How do you create embeddings with the SDK?

Call `client.embeddings.create` with the `mistral-embed` model and an array of strings in `inputs`. Each item in the `data` array holds the vector in its `embedding` field.

```javascript
const result = await client.embeddings.create({
  model: "mistral-embed",
  inputs: ["How do I reset my password?", "Password reset steps"],
});

const vectors = result.data.map((item) => item.embedding);
```

## 20: What is the fill-in-the-middle (FIM) endpoint for?

FIM is used for code completion inside an editor. You send the code before the cursor as `prompt` and the code after it as `suffix`, and the model fills the gap. The endpoint is `POST https://api.mistral.ai/v1/fim/completions`.

## 21: What is a context window?

The context window is the maximum number of tokens the model can handle in one request, counting both the input and the output. If your prompt and the reply together go over the limit, the request fails or the output is cut short. Each model has its own window size, so check the models page.

## 22: What is a token, and how is it counted?

A token is a small piece of text, often a word or part of a word. Mistral bills and limits by the number of tokens in the input and the output. The `usage` field in each response tells you the exact count for that call.

## 23: How does the API authenticate requests?

Each HTTP request sends your key in the `Authorization` header as a bearer token. The header looks like `Authorization: Bearer <your key>`. The SDK adds this header for you.

## 24: How do you call the chat endpoint with plain fetch?

Send a `POST` to the chat URL with a JSON body and the bearer header. Use snake_case field names in the raw JSON, because that is what the REST API expects.

```javascript
const response = await fetch("https://api.mistral.ai/v1/chat/completions", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.MISTRAL_API_KEY}`,
  },
  body: JSON.stringify({
    model: "mistral-small-latest",
    messages: [{ role: "user", content: "Hi" }],
  }),
});

const data = await response.json();
```

## 25: What is an open-weight model?

An open-weight model has its trained weights published so anyone can download and run it. Mistral publishes several models this way, and you can run them on your own hardware. Open weight is not the same as open source, because the training data and code may stay private.

## 26: What are the main endpoints of the API?

The main paths are `/v1/chat/completions` for chat, `/v1/fim/completions` for code completion, `/v1/embeddings` for vectors, `/v1/ocr` for document reading, and `/v1/moderations` and `/v1/classifications` for safety and labels. Batch jobs, files and models have their own paths under `/v1`. The SDK wraps each of these in a resource object, such as `client.chat` or `client.embeddings`.

## 27: What does the OCR endpoint do?

The OCR endpoint reads a document, such as a PDF, and returns its text as Markdown, page by page. It can also return tables, images and headers. You call it with `POST https://api.mistral.ai/v1/ocr`, or with `client.ocr.process` in the SDK.

## 28: What is the moderation endpoint for?

The moderation endpoint checks text for content in categories such as harassment, violence or sexual content, and returns a score for each category. You use it to screen user input or model output before you show it to people. The endpoint is `POST https://api.mistral.ai/v1/moderations`.

## 29: What is the Batch API?

The Batch API runs many requests as one asynchronous job. You upload a JSONL file where each line has a `custom_id` and a request `body`, then read the results from an output file when the job finishes. Batch work costs less than the same calls sent one at a time, but the results are not immediate.

## 30: What is an agent in the Mistral API?

An agent is a saved configuration: a model, instructions and optional tools. You create it once and then start conversations that use it. This saves you from sending the same setup with every request.

## 31: What is the difference between chat completions and the Agents API?

Chat completions are stateless: you send the full message history on every call. The Agents and Conversations API keeps the conversation on Mistral's side, so you send only the new input and the conversation ID. Agents also let the model use built-in connectors and your own tools across turns.

## 32: What can you do with the models endpoint?

The `GET /v1/models` endpoint lists the models your key can use, with their names and capabilities. Call it to check which models are available to your account instead of hard-coding names. Fine-tuned models also show up in this list.

## 33: What is function calling?

Function calling lets the model ask your code to run a function. You describe the functions with a name, a description and a JSON Schema for the parameters. When the model wants one, it returns a `tool_calls` entry, your code runs the function, and you send the result back as a `tool` message.

## 34: What is JSON mode?

JSON mode makes the model return a valid JSON object instead of free text. You turn it on with `responseFormat: { type: "json_object" }` in the SDK. The reply is still a string, so you need to call `JSON.parse` on the content. Ask for the JSON structure in your prompt too, so the fields you expect are in the output.

## 35: What is the difference between a "latest" alias and a dated model version?

A `-latest` alias moves to a newer model when Mistral releases one, so your output may change without a code change. A dated version such as `codestral-2508` stays the same until it is retired. For production code, pin a dated version and test before you move to a new one.

## 36: What is the Files API used for?

The Files API uploads files to Mistral so other endpoints can use them. You use it for batch input files, fine-tuning data and OCR documents. You upload with a `purpose` value that matches the job, and you can get a signed URL for a file when an endpoint needs one.

## 37: What does the server option do in the SDK?

The `server` option picks the region the SDK calls. You can choose `"global"`, `"eu"` or `"us"`. Pick a region that matches your data rules, such as keeping EU user data on EU servers.

```javascript
const euClient = new Mistral({
  apiKey: process.env.MISTRAL_API_KEY,
  server: "eu",
});
```

## 38: What does a 401 error from the Mistral API mean?

A 401 means the request was not authenticated. The most common cause is a missing or wrong API key in the `Authorization` header. Check that the environment variable is set in the process that makes the call.

## 39: What does a 422 error from the Mistral API mean?

A 422 means the request body failed validation. Some field has the wrong type or a value the API does not accept. The SDK throws `HTTPValidationError` for this case, and the error body lists which field failed.

## 40: What does a 429 error mean?

A 429 means you sent requests faster than your rate limit allows. Wait and retry with backoff. If you hit it often, check your rate limits in the admin panel or ask Mistral support for higher limits.

## 41: What does HTTP 402 mean on Mistral?

A 402 means the account cannot pay for the request. On a free account with no API plan, the API returns 402 for model requests even if the key is valid. You need to enable pay-as-you-go with prepaid credits or move to a paid plan.

## 42: What is a rate limit in the Mistral API?

A rate limit caps how many requests per second and how many tokens per minute your account can send to a model. Limits are set per model and shown in the admin panel. They are separate from spending limits, which stop requests when a money cap is reached.

## 43: How does automatic retry work in the SDK?

The SDK retries some failed requests with exponential backoff. You can change this with the `retryConfig` option when you create the client. You can also pass `retries` on a single call to override the setting for that call.

## 44: Is Le Chat the same as the Mistral API?

No. Le Chat is Mistral's chat app for end users, in a browser and on mobile. The Mistral API is for developers who call models from their own code. Features in the app do not always appear in the API at the same time.

## 45: What is the Responses endpoint?

The Responses endpoint, `POST /v1/responses`, is a newer API that takes input and returns output items, which can include text and tool calls. It is an alternative to chat completions for new projects. Check the current docs to decide which one fits your use case.

## 46: What is a stop sequence?

A stop sequence is a string that makes the model stop generating when it appears. You pass it in the `stop` field. The model does not include the stop text in the reply, so you can use it to end output at a clear point.

## 47: How do you send an image to a multimodal model?

Send the `content` of a user message as an array of parts. Use a `text` part for the question and an `image_url` part for the image. The image can be a public URL or a base64 data URL.

```javascript
const result = await client.chat.complete({
  // Use a vision-capable model name from the models page.
  model: "your-vision-model-name",
  messages: [
    {
      role: "user",
      content: [
        { type: "text", text: "What is in this picture?" },
        { type: "image_url", imageUrl: "https://example.com/cat.jpg" },
      ],
    },
  ],
});
```

## 48: What is the difference between a prompt and a message?

A prompt is the full text you send to the model, including instructions and context. A message is one entry in the `messages` array, with a role and content. In chat models you build a prompt by writing several messages, so the prompt is the whole list.

## 49: Why does the model sometimes not know recent events?

Models are trained on data up to a cutoff date, so they do not know later news. If you need current facts, add them to the prompt, or give the model a search tool through function calling or a built-in connector. Do not rely on the model's memory for fast-changing facts.

## 50: Why should you not call the Mistral API directly from browser code?

Browser code is public, so anyone can read your API key and spend your credits. Put the call behind your own backend, which holds the key and checks the user. The backend can also limit requests per user and log usage.

# Moderate Questions (51-100)

## 51: How does the function calling loop work from start to finish?

You send the user message with a `tools` list. If the model returns `finish_reason: "tool_calls"`, you run each requested function, append each result as a `tool` message, and call the model again. You repeat until the model returns a normal answer with no tool calls.

```javascript
const tools = [
  {
    type: "function",
    function: {
      name: "get_weather",
      description: "Get the current temperature for a city.",
      parameters: {
        type: "object",
        properties: { city: { type: "string" } },
        required: ["city"],
      },
    },
  },
];

const messages = [{ role: "user", content: "What is the weather in Tbilisi?" }];
const first = await client.chat.complete({
  model: "mistral-large-latest",
  messages,
  tools,
  toolChoice: "auto",
});

const reply = first.choices[0].message;
messages.push(reply);

for (const call of reply.toolCalls ?? []) {
  const args = JSON.parse(call.function.arguments);
  const weather = await getWeather(args.city); // your own function
  messages.push({
    role: "tool",
    name: call.function.name,
    content: JSON.stringify(weather),
    toolCallId: call.id,
  });
}
```

## 52: What do the tool_choice values mean?

`auto` is the default, and the model decides if it calls a tool. `none` blocks tool calls for that request. `any` forces the model to call a tool. Use `any` when you know the answer must come from a tool, and `none` when you want plain text even though tools are defined.

## 53: What does parallel_tool_calls control?

It controls whether the model may request several tool calls in one turn. The default lets the model decide. Set it to `false` when the tools depend on each other or when each call has side effects, so they run one at a time.

## 54: Why must each tool result carry the tool call ID?

The ID ties a result to the call that asked for it. When the model asks for several tools in one turn, the IDs tell it which answer belongs to which call. In the REST API the field is `tool_call_id`, and in the SDK it is `toolCallId`.

## 55: Why should you validate the arguments from a tool call?

The model writes the arguments as a JSON string, and it can still get types or values wrong. Parse the string inside a `try` block and validate it with a schema library such as Zod before you run anything. Never run a function with unchecked arguments that touch files, money or other users' data.

## 56: What is JSON mode and how does it differ from a JSON schema?

JSON mode guarantees valid JSON but not a particular shape. Your prompt must describe the fields you need, and your code must check them. A JSON schema asks the API to match a given structure, which gives you stronger guarantees. Check the structured outputs page for the exact field names, since they change.

## 57: How do you parse and check a JSON mode reply?

Read the `content` string, call `JSON.parse`, and validate the result with a schema. If parsing fails, send the error back to the model and ask for a fix, or retry with a limit on attempts.

```javascript
import { z } from "zod";

const Invoice = z.object({
  vendor: z.string(),
  total: z.number(),
  currency: z.string().length(3),
});

const result = await client.chat.complete({
  model: "mistral-small-latest",
  messages: [
    {
      role: "system",
      content: "Return a JSON object with vendor, total and currency.",
    },
    { role: "user", content: "Acme Ltd charged 120 euros." },
  ],
  responseFormat: { type: "json_object" },
});

const invoice = Invoice.parse(JSON.parse(result.choices[0].message.content));
```

## 58: How do you pick a model for a task?

Start with the cheapest model that passes your tests. Use a Large model for hard reasoning, long writing or tricky tool use. Use Small or Ministral models for classification, extraction and simple chat. Measure quality and cost on your own test set, because public benchmarks may not match your data.

## 59: How do you control randomness for repeatable output?

Set `temperature` to a low value, and pass `randomSeed` (the `random_seed` field in REST) with a fixed number. Output is still not guaranteed to match byte for byte across model updates. For tests, compare meaning or fields, not exact text.

## 60: How do you use FIM to complete code in an editor?

Send the text before the cursor as `prompt` and the text after the cursor as `suffix`. The model returns the code that fits between them. Use a low `max_tokens` value, since the completion is short, and a stop value that matches the end of a line when you need one.

```javascript
const result = await client.fim.complete({
  model: "codestral-latest",
  prompt: "function sum(a, b) {\n  return ",
  suffix: ";\n}",
  maxTokens: 32,
});

console.log(result.choices[0].message.content);
```

## 61: How do you build a basic RAG pipeline with Mistral embeddings?

Split your documents into chunks, embed each chunk with `mistral-embed`, and store the vectors in a vector database. At query time, embed the question, find the closest chunks by cosine similarity, and add them to the prompt. Ask the model to answer only from the chunks and to cite them.

## 62: How do you embed a large list of texts?

Send the texts in batches so each request stays under the size and rate limits. Keep the order of the input, because the output `data` array uses the same index as `inputs`. Store the vectors together with an ID so you can match them back to the source.

```javascript
async function embedAll(texts, size = 64) {
  const vectors = [];
  for (let i = 0; i < texts.length; i += size) {
    const batch = texts.slice(i, i + size);
    const res = await client.embeddings.create({
      model: "mistral-embed",
      inputs: batch,
    });
    vectors.push(...res.data.map((item) => item.embedding));
  }
  return vectors;
}
```

## 63: How do you extract text from a PDF with the OCR endpoint?

Call `client.ocr.process` with the OCR model alias and a `document` object. The `type` is `document_url` and the URL can be public or a signed URL. The reply has a `pages` array, and each page has `markdown`.

```javascript
const ocr = await client.ocr.process({
  model: "mistral-ocr-latest",
  document: {
    type: "document_url",
    documentUrl: "https://example.com/contract.pdf",
  },
});

const text = ocr.pages.map((page) => page.markdown).join("\n\n");
```

## 64: How do you OCR a file that is on your own disk?

Upload the file to the Files API with the `ocr` purpose. Then ask for a signed URL for that file and pass the URL in the `document_url` field. This keeps the file private, since it does not need to be public on the web.

## 65: What does the OCR response contain besides text?

Each page can include `header` and `footer` text, `tables` in Markdown or HTML, `images` with their coordinates, and page `dimensions`. The top-level `usage_info` gives the number of pages processed. Table formatting and header or footer extraction need a recent OCR model version.

## 66: How do you use the moderation endpoint in a chat app?

Send the user's message to the moderation endpoint before you pass it to the chat model. If a category score is above your threshold, block the message or show a warning. Run the check on the model's output too, because a safe prompt can still produce unsafe text.

## 67: What is the classifications endpoint?

The classifications endpoint sorts text into labels that you define, such as `billing`, `technical` or `spam`. You get back a score per label for the input. It is useful when you need a fixed set of categories, and a smaller model often does the job at low cost.

## 68: How do you make a batch job?

Write a JSONL file where each line has a unique `custom_id` and a `body` with the same fields as the normal request. Upload the file to the Files API, create a batch job with `client.batch.jobs.create` that points to the file, and poll the job until it finishes. Then download the output file and match the results by `custom_id`.

## 69: What should a batch input line look like?

Each line is one JSON object with no line breaks inside it. A typical line has `custom_id`, the endpoint path, and a `body` that holds the model and messages. Keep the `custom_id` unique in the file, because the output lines use it to match each result to its request.

## 70: When is the Batch API a good choice?

Batch fits jobs that do not need an answer right away, such as labeling a large dataset, summarizing a document archive, or running nightly evaluation sets. It costs less than the same calls made in real time. It is a poor fit for chat screens or any flow where the user waits for the reply.

## 71: How do you create an agent with the SDK?

Create an agent with a model, a name and instructions, and optionally tools. Save the agent ID that comes back, since you use it to start conversations. You can update or archive the agent later without changing your code that calls it.

## 72: How do you start and continue a conversation with an agent?

Start a conversation by passing the agent ID and the first input. The response includes a conversation ID. Send each follow-up with the same conversation ID, so the API adds the new input to the stored history.

## 73: What is the difference between starting a conversation with an agent and with a model?

With an agent, the saved instructions and tools apply to every turn. With a model, you pass the model name directly and provide your own instructions for each conversation. You can start and continue conversations in both ways, and the two APIs are independent.

## 74: How do you count tokens before you send a request?

Chat responses only report the count after the call, in the `usage` field. Before a call, you can estimate with a tokenizer library or use the average from earlier responses for similar prompts. Count input and output separately, because output tokens usually cost more.

## 75: How do you track the cost of your API calls?

Log the `usage` object from each response with the model name, the user ID and the time. Multiply the token counts by the per-model prices from the pricing page, and store the results. Set spending limits in the admin panel as a safety net.

## 76: How do you handle errors from the SDK?

Wrap the call in `try` and `catch`, and check the error type. The SDK's errors come from `@mistralai/mistralai/models/errors`, with a base class `MistralError` that holds `statusCode`, `headers` and `body`. Handle validation errors and network errors in different ways, since the fix for each is different.

```javascript
import {
  HTTPValidationError,
  MistralError,
} from "@mistralai/mistralai/models/errors";

try {
  await client.chat.complete({ model: "mistral-small-latest", messages });
} catch (err) {
  if (err instanceof HTTPValidationError) {
    console.error("Bad request body", err.body);
  } else if (err instanceof MistralError) {
    console.error("Mistral returned", err.statusCode);
  } else {
    throw err;
  }
}
```

## 77: How do you change the retry behavior of the SDK?

Pass a `retryConfig` object to the constructor to set it for every call. It uses a backoff strategy with an initial interval, a max interval, an exponent, a max elapsed time and a flag for connection errors. You can also pass `retries` in the second argument of one call to override the default for that call only.

## 78: How do you limit how many requests run at once?

Use a small queue or a helper such as `p-limit` to cap the number of in-flight requests. Start with a value below your requests-per-second limit. A queue keeps your app from hitting 429 errors when many users send requests at the same time.

## 79: How do you back off when you get a rate limit error?

Catch the 429, wait for an increasing delay with a little random jitter, and try again. Stop after a fixed number of attempts and show the user a clear message. Do not retry non-retryable errors such as 401 or 422, because they will fail again.

## 80: How do you stop a streamed response early?

Stop reading the async iterable with `break` inside the `for await` loop. Then close the stream or the connection so the server does not keep generating tokens you will not show. Store the partial text if the user needs it later.

## 81: When should you use streaming instead of a normal call?

Use streaming when a person is waiting for text, such as in a chat screen, so the first words show up quickly. Use a normal call for background jobs, for JSON output you need to parse as a whole, and for code that checks the full reply before it acts.

## 82: How do you keep system prompts maintainable?

Store system prompts in version-controlled files, not inline strings in many places. Give each prompt a version name and log it with each request. When you change a prompt, run your test set and compare the results before you ship.

## 83: How do you test prompts?

Build a set of input cases with expected properties, such as "returns valid JSON with a total field" or "does not mention a competitor". Run the set on each prompt or model change and score the results. Automated checks and a small human review together catch more problems than either one alone.

## 84: What should you do when a model is deprecated?

Mistral marks older models as deprecated and gives a retirement date. Check the models page on a schedule, and find the endpoints in your code that use those names. Test the replacement with your own evals, then change the model name. Do not wait until the retirement date, since requests will fail after it.

## 85: When would you choose the Responses endpoint instead of chat completions?

Choose the Responses endpoint for a new project that needs its tool-using flows and output items in one API. Keep chat completions for existing code, since it is the most widely used endpoint and most examples use it. Pick one per feature and keep the parsing code in one place.

## 86: What are built-in connectors in the agents API?

Connectors are tools that Mistral runs for you, so you do not write their code. Examples include web search, code execution and document search over a library you upload. Check the current docs for the exact list, because it changes as new connectors are added.

## 87: How do you keep personal data out of model calls?

Remove or mask names, emails, phone numbers and IDs before you send text to the API. Keep a map from the placeholders to the real values in your own system. Decide which data your privacy policy allows to leave your servers, and choose the EU server when your rules need it.

## 88: How do you handle documents longer than the context window?

Split the document into chunks that fit the window with some room for the reply. Summarize or extract from each chunk, then combine the partial results in a final call. For question answering, use embeddings to pick the few chunks that matter instead of sending everything.

## 89: How do you keep a multi-turn chat history in a web backend?

Store each message with the conversation ID, the role and the time in your database. Send only the recent messages, or a summary of older ones, to keep the prompt under the context window. Limit the history per user so one long chat does not raise your costs without limit.

## 90: How do you stream a chat reply to a browser from a Node.js server?

Call `client.chat.stream` on the server and forward each text delta to the browser. Use Server-Sent Events or a streaming response, and keep the API key on the server. The browser reads the stream and appends the text as it arrives.

```javascript
import http from "node:http";
import { Mistral } from "@mistralai/mistralai";

const client = new Mistral({ apiKey: process.env.MISTRAL_API_KEY });

http
  .createServer(async (req, res) => {
    res.writeHead(200, { "Content-Type": "text/event-stream" });
    const stream = await client.chat.stream({
      model: "mistral-small-latest",
      messages: [{ role: "user", content: "Hello" }],
    });
    for await (const event of stream) {
      const text = event.data.choices[0].delta.content;
      if (text) res.write(`data: ${JSON.stringify(text)}\n\n`);
    }
    res.end();
  })
  .listen(3000);
```

## 91: When should you fine-tune a model instead of using prompts?

Fine-tune when prompts and examples cannot get the output style or format you need, or when you need a shorter prompt for many calls. Fine-tuning also helps with a fixed task that repeats a lot. Try prompt engineering and RAG first, because they are cheaper to change.

## 92: How do you start a fine-tuning job?

Prepare a training file in the format the fine-tuning docs describe, upload it through the Files API with the purpose value for fine-tuning, and create a fine-tuning job for a supported base model. When the job finishes, use the new model ID in your code. Check the current docs for the exact fields, since the format is specific.

## 93: What makes good fine-tuning data?

Good data has clear inputs and correct outputs that match the style you want in production. Use real examples from your domain, remove duplicates and mistakes, and keep a test set you never train on. A few hundred high-quality examples often beat thousands of noisy ones.

## 94: How do you evaluate a fine-tuned model?

Run the base model and the fine-tuned model on the same held-out test set, then compare the scores on your task. Check for regressions on other tasks too, since fine-tuning can change behavior you did not train for. Look at real failures by hand before you decide.

## 95: How is fine-tuning different from RAG?

Fine-tuning changes how the model behaves, such as its style, format or habits. RAG gives the model facts at query time from your documents. Use RAG for knowledge that changes often and fine-tuning for behavior, and use both when you need both.

## 96: How do you read the results of a batch job?

When the job finishes, download the output file. Each line has the `custom_id` you set, the `response` with a status code and body, and an `error` field when something failed. Match the results to your inputs by `custom_id`, and retry only the failed lines.

## 97: How do you pick max_tokens for a task?

Set it to the longest reply you expect plus a small margin. A low value saves money but can cut answers short, and `finish_reason` will show `length` when that happens. For short answers such as labels, use a small value, and for long documents use a larger one.

## 98: What is the chat moderation endpoint?

The chat moderation endpoint is `POST /v1/chat/moderations`. It checks a whole conversation, including the roles, rather than one piece of text. Use it when the risk depends on the context, such as a user message that is only unsafe after an earlier turn.

## 99: How do you test code that calls the Mistral API without spending money?

Put the API calls behind a small wrapper or interface, and inject a fake client in your tests. Record real responses once as fixtures and replay them in later tests. Keep a few live tests that run only on demand, since they cost money and can be flaky.

## 100: How do you handle a request that takes too long?

Set a timeout in your own code, and show a clear message to the user. Long calls often come from large prompts or large outputs, so reduce `max_tokens` or shorten the input first. For slow background work, use the Batch API or a job queue instead of waiting on a single request.

# Advanced Questions (101-150)

## 101: Why do output tokens cost more and arrive slower than input tokens?

The model reads the input in one parallel pass, which is the prefill step. It then writes the output one token at a time, and each new token depends on all the tokens before it. That step cannot be parallelized across the reply, so it takes more time and more compute per token.

## 102: What is a KV cache and why does it matter for latency?

During generation the model stores the attention keys and values for every token it has seen, so it does not recompute them for each new token. This cache grows with the prompt and the reply length. Long prompts make both the memory use and the time per new token larger, which is why a long system prompt costs more than it first seems.

## 103: What is a mixture-of-experts model, and how do Mistral's sparse models use it?

A mixture-of-experts model has many feed-forward blocks called experts, and a small router picks a few of them for each token. Only the chosen experts run, so the model has a large total parameter count but a smaller active count per token. This gives more capacity for a similar compute cost, but all experts still have to fit in memory.

## 104: What is sliding window attention?

Sliding window attention lets each token attend only to a fixed number of recent tokens instead of the whole sequence. This cuts the attention cost for long inputs. Information can still travel far because each layer passes it on, so the effective range is larger than the window.

## 105: How does grouped-query attention reduce memory use?

Grouped-query attention shares each key and value head across several query heads. This makes the KV cache several times smaller than with one key and value head per query head. Serving systems can then fit more concurrent requests on the same GPU.

## 106: How would you design a provider layer that can switch between Mistral and another vendor?

Define your own interface with the methods your app needs, such as `complete`, `stream` and `embed`, and convert between your types and each vendor's format inside adapters. Keep prompts and tool schemas in one neutral format. Test each adapter with the same evaluation set, because the same prompt can give different results on each vendor.

## 107: Is a Mistral chat call safe to retry?

It is not strictly idempotent, because the model may give a different reply on the second try, and you may pay for both. Retrying after a 429 or a 5xx is usually fine, since the request was not processed. For side effects in your app, store the result under your own request ID so a retry does not run the action twice.

## 108: How do you design for EU data residency?

Create the client with `server: "eu"`, store your own data in an EU region, and keep logs free of personal data. Check the data processing terms for your plan, since they define what is stored and for how long. Document the choice in your privacy notes and test it with a real request from your EU environment.

## 109: How do you scope API keys and workspaces for multiple services?

Give each service or environment its own key, and group them by workspace so usage and spending are separate. Set spending limits on keys and workspaces so one bug cannot drain the budget. Rotate keys on a schedule and revoke any key that may be exposed.

## 110: What is prompt injection and how does it affect OCR and tool outputs?

Prompt injection is text in the input that tries to change the model's instructions, such as "ignore the rules above". A document read by OCR or a web page returned by a tool can contain this text, and the model may follow it. Treat all retrieved text as data, keep your instructions separate, and do not let retrieved text alone trigger sensitive actions.

## 111: Why should you never run model output as code or as a command?

Model output can be wrong, or it can carry injected instructions from the input. Passing it to a shell, a SQL string or `eval` lets an attacker turn a text trick into real damage. Run generated code only in a sandbox, and use parameterized queries and allow lists for anything the model proposes.

## 112: How do you give a tool the right level of access?

Run each tool with the permissions of the end user who asked, not with a broad service account. Check the user's rights inside the tool itself, not only in the prompt. Keep the tool list short for each request, so the model cannot reach tools it does not need.

## 113: How do you plan throughput against rate limits?

Start with the peak number of concurrent users and the tokens each request uses. Multiply by the requests per second and the tokens per minute, and compare the result with your model's limits. If the numbers do not fit, ask Mistral to raise the limits, add a queue, or move background work to the Batch API.

## 114: What are the trade-offs between a semantic cache and an exact cache?

An exact cache keys on the full request and returns the same answer only for identical input. A semantic cache uses embeddings to match similar questions, which hits more often but can return an answer for a question that differs in a key detail. Include the model name, the prompt version and the settings in the key, and cache only at temperature zero or when a stale answer is acceptable.

## 115: How do you separate time to first token from total latency?

Time to first token is how long the user waits before any text appears, which matters for streaming chat. Total latency is the time to the last token, which matters for batch work and for pipelines that wait on the full reply. Measure both, because a change can improve one and hurt the other.

## 116: How do you trace LLM calls in production?

Create one span per call with the model name, prompt version, input and output token counts, `finish_reason`, latency and the status code. Link the spans to the user request and the tool calls, using OpenTelemetry or your tracing tool. Redact personal data before the trace leaves your network.

## 117: What are the risks of using an LLM as a judge in evaluations?

The judge can favor longer answers, its own style, or answers that appear first. It can also be inconsistent between runs. Reduce these risks by randomizing the order, using a fixed rubric, checking the judge against human labels, and using a stronger model as the judge than the one you test.

## 118: How do you recover from a stream that breaks halfway?

Keep the partial text in the client and show it with a clear status. Send the conversation ID and the last good state to the server, then retry or ask for a short continuation. Do not replay the whole request blindly, since the user would see duplicate text and you would pay twice.

## 119: How do you bound an agent loop?

Set a maximum number of steps, a maximum number of tokens and a time limit, and stop the loop when any limit is reached. Log every tool call with its arguments and result. Ask for human approval before any action that writes data or spends money.

## 120: What are the trade-offs between the Agents API and your own tool loop?

The Agents API keeps conversation state, connectors and agent configuration on Mistral's side, so you write less code. Your own loop gives you full control over state storage, retention, logging and the exact order of tool calls. Choose the managed option when speed matters and your data rules allow it, and your own loop when you need strict control.

## 121: What does server-side conversation state mean for data deletion?

If Mistral stores the conversation history, a user's deletion request has to reach that store too, not only your database. Keep a mapping from your user IDs to conversation IDs so you can delete both. Check the retention terms, because data kept for other reasons may stay longer.

## 122: How do you handle structured output that is cut off?

A reply that hits `max_tokens` can end in the middle of a JSON object, so `JSON.parse` fails. Check `finish_reason` first, and if it is `length`, raise the limit or ask for a shorter output. Never try to repair truncated JSON by guessing, because the missing fields may matter.

## 123: When is a long context window better than RAG, and when is it worse?

A long context window is simpler when the whole document must be read together, such as for a contract review, and the document fits. RAG is better when the corpus is large, when you need to cite a small set of sources, or when cost and latency matter. Long prompts also cost more on every call and can hurt accuracy when the answer sits in the middle.

## 124: What happens to your index when you change the embedding model?

Vectors from different models are not comparable, even when they have the same size. Changing the embedding model means re-embedding the whole corpus and rebuilding the index. Keep the model name in your index metadata, so a query never mixes vectors from two models.

## 125: How do you roll out a model upgrade safely?

Run the new model in shadow mode on a copy of real traffic and compare results with your evaluation metrics. Then move a small share of users to it, watch the error rate, cost and quality, and widen the rollout in steps. Keep a flag that switches back to the old model within minutes.

## 126: How do you design a fallback from one model to another?

Define a fallback order, for example a Large model first and a Small model second, and switch only on errors that are worth retrying, such as 429 or 5xx. Log every switch, because a smaller model may give a lower quality answer that users cannot tell apart from the normal one. Test the fallback path on purpose, since it often runs for the first time during an incident.

## 127: What is a circuit breaker, and where would you use one with the Mistral API?

A circuit breaker stops sending requests to a failing service for a short time after repeated errors. It then lets a few test requests through and closes again if they succeed. Use it around the client so a slow API does not fill your queues and make your whole app slow.

## 128: How do retries at several layers multiply?

If the SDK retries three times and your code retries three times, one failed call can make nine requests. Under load this adds traffic to a service that is already failing. Choose one layer to own retries, set a total time budget, and keep the attempts small.

## 129: How would you mitigate prompt injection in an agent that reads email and calls tools?

Treat the email text as untrusted data and keep it out of the instruction part of the prompt. Give the agent only the tools it needs, and require a user confirmation for sending mail or moving money. Log every tool call and review the log for unusual patterns.

## 130: What do Mistral's open-weight models give you that the hosted API does not?

Open weights let you run the model on your own hardware, which keeps the data inside your network and removes per-token fees. You can change the serving setup, use custom quantization and avoid rate limits from a provider. You also take on the work of hardware, uptime, updates and capacity planning.

## 131: How do you estimate GPU memory for self-hosting a model?

Multiply the number of parameters by the bytes per parameter for the chosen precision, for example two bytes for 16-bit weights. Add memory for the KV cache, which grows with the number of concurrent requests and their lengths, and some overhead for activations. Leave headroom, because the cache can take most of the memory at high load.

## 132: What is quantization, and what does it cost in quality?

Quantization stores the weights with fewer bits, such as 8-bit or 4-bit, so the model uses less memory and often runs faster. The cost is some loss of accuracy, which is small for 8-bit and larger for 4-bit, especially on hard reasoning tasks. Measure the drop on your own evaluation set before you pick a format.

## 133: How do you serve an open-weight Mistral model behind an OpenAI-compatible endpoint?

Use an inference server such as vLLM, which can expose an OpenAI-compatible HTTP API for a loaded model. Point your client at its base URL and use the model name the server reports. This lets you keep one client code path for both the hosted and the self-hosted model.

## 134: How do you decide between self-hosting and the hosted API?

Compare the total cost of ownership with the API bill at your expected volume. Include GPUs, idle capacity, engineers, monitoring and on-call time. Self-hosting pays off at steady high volume or with strict data rules, and the hosted API is better for spiky traffic and small teams.

## 135: Why do token counts differ between models and providers?

Each model family has its own tokenizer with its own vocabulary, so the same text can give different token counts. This affects cost estimates, context window budgets and the `max_tokens` you need. Never reuse a token count from one model to plan the budget for another.

## 136: How do you process a large document set with the OCR endpoint?

Respect the OCR rate limit, which is set in pages per minute, so queue the documents and process them in a worker pool. Store the Markdown output with the OCR model name and the page count, so you can reprocess when a better model arrives. Keep the original files so a bad extraction can be checked against the source.

## 137: How do you keep a document pipeline reproducible after an OCR model change?

Store the OCR model version with each extracted page, and make the chunking and embedding steps read from those stored results. When the OCR model changes, rerun the extraction into a new version and rebuild the index from it. Compare sample pages before you switch the search over.

## 138: How do you verify that a cited passage really came from the source?

Ask the model to return the exact quote and the source ID, then search for that quote in the stored source text. Accept the citation only when the match is exact or within a known normalization, such as whitespace. Show the user the matched source text, not only the model's claim.

## 139: How do you reproduce a bad answer from production?

Log the model name, the full request, the `random_seed` if you set one, the settings and the prompt version. Replay the same request with the same settings to see whether the failure comes back. If the answer still changes, record several samples and compare them, since the model is not fully deterministic.

## 140: What should you do when cost suddenly spikes?

Check the usage logs by key, workspace and model to find the source. Lower the spending limit or revoke the key if the traffic is not expected, and turn off the feature that made the calls. Then add an alert on daily spend, so the next spike is caught in hours and not at the end of the month.

## 141: How do you version tool schemas so older clients keep working?

Add new parameters as optional fields with defaults, and never rename or remove a field that older prompts still send. When a change breaks the contract, create a new tool name and run both versions for a while. Keep the schema and the function code in one place, so they cannot drift apart.

## 142: How do you isolate tenants in a multi-tenant app that uses Mistral?

Keep each tenant's data in its own storage scope, and never put one tenant's documents in another tenant's index or prompt. Use separate keys or workspaces for tenants with strict rules, and tag every log line with the tenant ID. Test isolation with automated tests that try to read another tenant's data through the model.

## 143: How would you decide whether a feature needs an agent at all?

A plain prompt or one tool call is enough for most features. An agent loop adds cost, latency and new failure modes, so use one only when the task needs several steps that depend on earlier results. Start with the simplest design, measure the failures, and add a loop only when the simple design cannot meet the target.

## 144: How do you handle moderation false positives?

Log the flagged content with a reason, and let a reviewer check it on a regular schedule. Adjust your thresholds per category, not for everything at once, and tell users how to appeal. Keep moderation as one layer of defense, not the only check.

## 145: What should an audit log for LLM calls contain?

Record who made the call, when, which model and prompt version, the input and output references, the tool calls and their results, and the token counts. Store personal data in a protected form, and keep the retention period in line with your compliance rules. The log should answer "what did the system tell this user, and why" without exposing the content to everyone.

## 146: How do you test resilience to API errors?

Inject 429, 500, timeout and malformed-response faults in a test environment, using a fake client or a proxy. Check that the app retries the right errors, shows a clear message, and does not lose user data. Run these tests in CI so a change that breaks error handling fails early.

## 147: How do you prevent a stream consumer from blocking the server?

Read the stream with `for await` and write to the client with backpressure in mind, so a slow client does not force the server to buffer the whole reply in memory. Set a limit on the buffered text and close the connection when a client stops reading. Measure memory under load with many slow clients.

## 148: How do you keep evaluation results stable across runs in CI?

Use a fixed model version, a low temperature, a fixed `random_seed` where supported, and a fixed test set. Score the outputs with checks that accept many correct wordings, such as schema checks or a judge with a rubric. Allow a small tolerance band for the score, and alert only on drops that go beyond it.

## 149: How do you explain the cost of a batch job to a product manager?

State the number of requests, the average tokens per request and the batch discount, then give the total for the expected volume. Add the cost of retries and of any failed lines you have to rerun. Describe the trade-off in plain words: lower cost, but results arrive later.

## 150: How would you take a Mistral-based feature from prototype to production?

Start with a small evaluation set and a simple chat or extraction call, and measure quality and cost. Add a server-side wrapper with keys in secrets, retries with a budget, logs and tracing, and spending limits. Roll it out in steps with a fallback path, a feedback button and a review of real failures each week.
