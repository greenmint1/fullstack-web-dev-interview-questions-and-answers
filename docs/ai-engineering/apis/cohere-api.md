# Cohere API (Command, Rerank) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about the Cohere API: 50 easy, 50 moderate and 50 advanced. The answers target the Chat API v2 (`/v2/chat`), the `cohere-ai` Node.js SDK with `CohereClientV2`, the Command A model family (for example `command-a-plus-05-2026`), and the Embed and Rerank endpoints (for example `embed-v5.0-pro` and `rerank-v5.0-pro`). Model names, limits and deployment options were checked against the Cohere docs on December 9, 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Cohere API?](#1-what-is-the-cohere-api)
- [2: What are the main model families in the Cohere API?](#2-what-are-the-main-model-families-in-the-cohere-api)
- [3: How do you install the official Cohere SDK for Node.js?](#3-how-do-you-install-the-official-cohere-sdk-for-nodejs)
- [4: What is the difference between CohereClient and CohereClientV2?](#4-what-is-the-difference-between-cohereclient-and-cohereclientv2)
- [5: How do you create a Cohere client in Node.js?](#5-how-do-you-create-a-cohere-client-in-nodejs)
- [6: Where do you get a Cohere API key?](#6-where-do-you-get-a-cohere-api-key)
- [7: What is a trial key and what is it used for?](#7-what-is-a-trial-key-and-what-is-it-used-for)
- [8: What is a production key?](#8-what-is-a-production-key)
- [9: How do you send a simple chat request with the Node.js SDK?](#9-how-do-you-send-a-simple-chat-request-with-the-nodejs-sdk)
- [10: What does the messages array look like in Chat API v2?](#10-what-does-the-messages-array-look-like-in-chat-api-v2)
- [11: What is the system role used for?](#11-what-is-the-system-role-used-for)
- [12: How do you keep a multi-turn conversation going?](#12-how-do-you-keep-a-multi-turn-conversation-going)
- [13: What is the name of the latest Command model in the docs?](#13-what-is-the-name-of-the-latest-command-model-in-the-docs)
- [14: What is Command A?](#14-what-is-command-a)
- [15: What is the context length of a model?](#15-what-is-the-context-length-of-a-model)
- [16: What is a token in the Cohere API?](#16-what-is-a-token-in-the-cohere-api)
- [17: What is max_tokens and why do you set it?](#17-what-is-max_tokens-and-why-do-you-set-it)
- [18: What does finish_reason mean in a chat response?](#18-what-does-finish_reason-mean-in-a-chat-response)
- [19: What is the temperature parameter?](#19-what-is-the-temperature-parameter)
- [20: What is the stream option in the chat API?](#20-what-is-the-stream-option-in-the-chat-api)
- [21: What is the Embed endpoint used for?](#21-what-is-the-embed-endpoint-used-for)
- [22: What is the Rerank endpoint used for?](#22-what-is-the-rerank-endpoint-used-for)
- [23: What is a relevance score?](#23-what-is-a-relevance-score)
- [24: What is the Aya model family?](#24-what-is-the-aya-model-family)
- [25: What is the Cohere Platform?](#25-what-is-the-cohere-platform)
- [26: What is a document in the RAG feature?](#26-what-is-a-document-in-the-rag-feature)
- [27: How do you pass documents to a chat request?](#27-how-do-you-pass-documents-to-a-chat-request)
- [28: What are citations in a Cohere chat response?](#28-what-are-citations-in-a-cohere-chat-response)
- [29: Why does a RAG answer need citations?](#29-why-does-a-rag-answer-need-citations)
- [30: What is the difference between passing documents and putting text in the user message?](#30-what-is-the-difference-between-passing-documents-and-putting-text-in-the-user-message)
- [31: What is the Command model used for in a simple app?](#31-what-is-the-command-model-used-for-in-a-simple-app)
- [32: How do you ask for JSON output from a chat request?](#32-how-do-you-ask-for-json-output-from-a-chat-request)
- [33: What is a tool in Cohere chat?](#33-what-is-a-tool-in-cohere-chat)
- [34: How do you define a tool for a chat request?](#34-how-do-you-define-a-tool-for-a-chat-request)
- [35: How do you know the model wants to call a tool?](#35-how-do-you-know-the-model-wants-to-call-a-tool)
- [36: Why must you parse tool call arguments?](#36-why-must-you-parse-tool-call-arguments)
- [37: What is the role tool used for?](#37-what-is-the-role-tool-used-for)
- [38: What is a Cohere embedding?](#38-what-is-a-cohere-embedding)
- [39: How do you create embeddings with the Node.js SDK?](#39-how-do-you-create-embeddings-with-the-nodejs-sdk)
- [40: What is input_type in the Embed API?](#40-what-is-input_type-in-the-embed-api)
- [41: Why do search_document and search_query matter?](#41-why-do-search_document-and-search_query-matter)
- [42: What is embedding_types?](#42-what-is-embedding_types)
- [43: What is the output dimension of an embedding?](#43-what-is-the-output-dimension-of-an-embedding)
- [44: What does the Rerank endpoint need as input?](#44-what-does-the-rerank-endpoint-need-as-input)
- [45: How do you call Rerank with the Node.js SDK?](#45-how-do-you-call-rerank-with-the-nodejs-sdk)
- [46: What does index mean in a Rerank result?](#46-what-does-index-mean-in-a-rerank-result)
- [47: What is topN in Rerank?](#47-what-is-topn-in-rerank)
- [48: What is the Rerank model rerank-v5.0-pro?](#48-what-is-the-rerank-model-rerank-v50-pro)
- [49: What is the difference between a trial and a production key for rate limits?](#49-what-is-the-difference-between-a-trial-and-a-production-key-for-rate-limits)
- [50: What do you do when you hit a rate limit?](#50-what-do-you-do-when-you-hit-a-rate-limit)

### Moderate Questions (51-100)

- [51: What is two-stage retrieval?](#51-what-is-two-stage-retrieval)
- [52: Why not only use Rerank on the whole document set?](#52-why-not-only-use-rerank-on-the-whole-document-set)
- [53: How many candidates should the first stage return before reranking?](#53-how-many-candidates-should-the-first-stage-return-before-reranking)
- [54: How do you combine Embed and Rerank in a search flow?](#54-how-do-you-combine-embed-and-rerank-in-a-search-flow)
- [55: How do you pass reranked results into a chat request?](#55-how-do-you-pass-reranked-results-into-a-chat-request)
- [56: What is a relevance cutoff and when do you use it?](#56-what-is-a-relevance-cutoff-and-when-do-you-use-it)
- [57: How does chunking affect Rerank and RAG?](#57-how-does-chunking-affect-rerank-and-rag)
- [58: What is max_tokens_per_doc in Rerank?](#58-what-is-max_tokens_per_doc-in-rerank)
- [59: How do you stream a chat reply with the Node.js SDK?](#59-how-do-you-stream-a-chat-reply-with-the-nodejs-sdk)
- [60: What is a common mistake when streaming in a web app?](#60-what-is-a-common-mistake-when-streaming-in-a-web-app)
- [61: How do you handle a multi-step tool loop?](#61-how-do-you-handle-a-multi-step-tool-loop)
- [62: What should a tool function return?](#62-what-should-a-tool-function-return)
- [63: What is a common cause of bad tool calls?](#63-what-is-a-common-cause-of-bad-tool-calls)
- [64: How do you validate tool call arguments?](#64-how-do-you-validate-tool-call-arguments)
- [65: What is JSON Schema mode in structured outputs?](#65-what-is-json-schema-mode-in-structured-outputs)
- [66: What are the limits on the schema for structured outputs?](#66-what-are-the-limits-on-the-schema-for-structured-outputs)
- [67: Does structured output work with RAG documents?](#67-does-structured-output-work-with-rag-documents)
- [68: How do you pick a Command model for a task?](#68-how-do-you-pick-a-command-model-for-a-task)
- [69: What is command-a-reasoning used for?](#69-what-is-command-a-reasoning-used-for)
- [70: How do you handle the model name changing over time?](#70-how-do-you-handle-the-model-name-changing-over-time)
- [71: What is the difference between a 400 and a 429 error?](#71-what-is-the-difference-between-a-400-and-a-429-error)
- [72: How do you retry failed Cohere requests safely?](#72-how-do-you-retry-failed-cohere-requests-safely)
- [73: What is a timeout and why set one?](#73-what-is-a-timeout-and-why-set-one)
- [74: How do you count the cost of a request?](#74-how-do-you-count-the-cost-of-a-request)
- [75: Why should you log the response meta field?](#75-why-should-you-log-the-response-meta-field)
- [76: What is citation_options and why would you change it?](#76-what-is-citation_options-and-why-would-you-change-it)
- [77: How do you read citations from a chat response?](#77-how-do-you-read-citations-from-a-chat-response)
- [78: What is a citation source?](#78-what-is-a-citation-source)
- [79: How do you show citations as links in a web page?](#79-how-do-you-show-citations-as-links-in-a-web-page)
- [80: How do you store embeddings for search?](#80-how-do-you-store-embeddings-for-search)
- [81: What goes wrong if you change the embedding model?](#81-what-goes-wrong-if-you-change-the-embedding-model)
- [82: How do you test retrieval quality?](#82-how-do-you-test-retrieval-quality)
- [83: What is a common mistake with embeddings and cosine similarity?](#83-what-is-a-common-mistake-with-embeddings-and-cosine-similarity)
- [84: How do you handle very long user questions in RAG?](#84-how-do-you-handle-very-long-user-questions-in-rag)
- [85: What is query rewriting in RAG?](#85-what-is-query-rewriting-in-rag)
- [86: How do you use the chat history with RAG?](#86-how-do-you-use-the-chat-history-with-rag)
- [87: What is a grounded answer?](#87-what-is-a-grounded-answer)
- [88: How do you tell the model to refuse when the sources do not answer the question?](#88-how-do-you-tell-the-model-to-refuse-when-the-sources-do-not-answer-the-question)
- [89: How do you handle a token limit for documents?](#89-how-do-you-handle-a-token-limit-for-documents)
- [90: What is the Aya model family best used for?](#90-what-is-the-aya-model-family-best-used-for)
- [91: What is the Command A Translate model?](#91-what-is-the-command-a-translate-model)
- [92: What is the Command A Vision model?](#92-what-is-the-command-a-vision-model)
- [93: What is a deployment option for Cohere models?](#93-what-is-a-deployment-option-for-cohere-models)
- [94: How does Bedrock differ from the Cohere Platform?](#94-how-does-bedrock-differ-from-the-cohere-platform)
- [95: What is a private deployment?](#95-what-is-a-private-deployment)
- [96: Why would a company choose a private deployment?](#96-why-would-a-company-choose-a-private-deployment)
- [97: What is the North product?](#97-what-is-the-north-product)
- [98: How do you avoid leaking an API key in a Node.js app?](#98-how-do-you-avoid-leaking-an-api-key-in-a-nodejs-app)
- [99: What is the risk of putting a Cohere call in browser code?](#99-what-is-the-risk-of-putting-a-cohere-call-in-browser-code)
- [100: How do you estimate the cost of a RAG answer?](#100-how-do-you-estimate-the-cost-of-a-rag-answer)

### Advanced Questions (101-150)

- [101: How does a Cohere chat request flow through the API when you use RAG?](#101-how-does-a-cohere-chat-request-flow-through-the-api-when-you-use-rag)
- [102: What is the trade-off between citation modes?](#102-what-is-the-trade-off-between-citation-modes)
- [103: How would you design a RAG pipeline for millions of documents?](#103-how-would-you-design-a-rag-pipeline-for-millions-of-documents)
- [104: How do you handle embedding batch limits at scale?](#104-how-do-you-handle-embedding-batch-limits-at-scale)
- [105: What does a per-minute rate limit mean for a Rerank-heavy service?](#105-what-does-a-per-minute-rate-limit-mean-for-a-rerank-heavy-service)
- [106: How would you design a rate-limit-aware client?](#106-how-would-you-design-a-rate-limit-aware-client)
- [107: What are the differences between trial keys and production keys for monitoring?](#107-what-are-the-differences-between-trial-keys-and-production-keys-for-monitoring)
- [108: Why might a Command A+ model feel slower than a smaller model?](#108-why-might-a-command-a-model-feel-slower-than-a-smaller-model)
- [109: How do you choose between a streamed and a non-streamed response in a server?](#109-how-do-you-choose-between-a-streamed-and-a-non-streamed-response-in-a-server)
- [110: How would you cancel a Cohere request that is still streaming?](#110-how-would-you-cancel-a-cohere-request-that-is-still-streaming)
- [111: What is the difference between JSON mode and tool calling for structured data?](#111-what-is-the-difference-between-json-mode-and-tool-calling-for-structured-data)
- [112: How do you make structured output reliable in production?](#112-how-do-you-make-structured-output-reliable-in-production)
- [113: What is schema caching in structured outputs?](#113-what-is-schema-caching-in-structured-outputs)
- [114: How do you evaluate a RAG system end to end?](#114-how-do-you-evaluate-a-rag-system-end-to-end)
- [115: How do you detect a faithfulness problem in a RAG answer?](#115-how-do-you-detect-a-faithfulness-problem-in-a-rag-answer)
- [116: What is the role of the system message in a RAG answer?](#116-what-is-the-role-of-the-system-message-in-a-rag-answer)
- [117: How would you handle conflicting documents in RAG?](#117-how-would-you-handle-conflicting-documents-in-rag)
- [118: How does reranking help with multilingual search?](#118-how-does-reranking-help-with-multilingual-search)
- [119: What is the difference between rerank-english and multilingual Rerank models?](#119-what-is-the-difference-between-rerank-english-and-multilingual-rerank-models)
- [120: How would you handle PII in documents sent to Cohere?](#120-how-would-you-handle-pii-in-documents-sent-to-cohere)
- [121: What is the data opt-out option on the Cohere Platform?](#121-what-is-the-data-opt-out-option-on-the-cohere-platform)
- [122: When would you pick a private deployment over the Cohere Platform?](#122-when-would-you-pick-a-private-deployment-over-the-cohere-platform)
- [123: How do cloud deployments change the API you call?](#123-how-do-cloud-deployments-change-the-api-you-call)
- [124: How do you plan a model migration between Command versions?](#124-how-do-you-plan-a-model-migration-between-command-versions)
- [125: How would you design a provider-agnostic AI client in Node.js?](#125-how-would-you-design-a-provider-agnostic-ai-client-in-nodejs)
- [126: How would you add a Rerank step to a search API that already has Elasticsearch?](#126-how-would-you-add-a-rerank-step-to-a-search-api-that-already-has-elasticsearch)
- [127: What is the cost of reranking many candidates per query?](#127-what-is-the-cost-of-reranking-many-candidates-per-query)
- [128: How do you cache embeddings safely?](#128-how-do-you-cache-embeddings-safely)
- [129: What goes wrong if you use float vectors and then try to compare them with int8 vectors?](#129-what-goes-wrong-if-you-use-float-vectors-and-then-try-to-compare-them-with-int8-vectors)
- [130: How do binary embeddings trade accuracy for speed?](#130-how-do-binary-embeddings-trade-accuracy-for-speed)
- [131: How would you debug a bad RAG answer in production?](#131-how-would-you-debug-a-bad-rag-answer-in-production)
- [132: What is a faithful citation check you can automate?](#132-what-is-a-faithful-citation-check-you-can-automate)
- [133: How do you keep citation offsets correct when you post-process the answer?](#133-how-do-you-keep-citation-offsets-correct-when-you-post-process-the-answer)
- [134: How do you handle streaming with citations?](#134-how-do-you-handle-streaming-with-citations)
- [135: How would you structure the Node.js code for a chat with tools and streaming?](#135-how-would-you-structure-the-nodejs-code-for-a-chat-with-tools-and-streaming)
- [136: How do you protect a tool-calling agent from prompt injection through documents?](#136-how-do-you-protect-a-tool-calling-agent-from-prompt-injection-through-documents)
- [137: What is the security concern with tools that take a URL or file path?](#137-what-is-the-security-concern-with-tools-that-take-a-url-or-file-path)
- [138: How would you test a tool-calling flow without calling the real API every time?](#138-how-would-you-test-a-tool-calling-flow-without-calling-the-real-api-every-time)
- [139: How do you monitor the health of a Cohere integration?](#139-how-do-you-monitor-the-health-of-a-cohere-integration)
- [140: What is the risk of depending on a single model name?](#140-what-is-the-risk-of-depending-on-a-single-model-name)
- [141: How would you run A/B tests on two models?](#141-how-would-you-run-ab-tests-on-two-models)
- [142: What is a good way to handle long-running document ingestion with Embed?](#142-what-is-a-good-way-to-handle-long-running-document-ingestion-with-embed)
- [143: How do you handle partial failures in a batch embed job?](#143-how-do-you-handle-partial-failures-in-a-batch-embed-job)
- [144: What is the trade-off of a large context window for RAG?](#144-what-is-the-trade-off-of-a-large-context-window-for-rag)
- [145: How would you choose between RAG and fine-tuning for a company knowledge base?](#145-how-would-you-choose-between-rag-and-fine-tuning-for-a-company-knowledge-base)
- [146: What are the main limits to plan for when you go to production?](#146-what-are-the-main-limits-to-plan-for-when-you-go-to-production)
- [147: How do you handle a sudden spike in traffic on a Cohere-backed feature?](#147-how-do-you-handle-a-sudden-spike-in-traffic-on-a-cohere-backed-feature)
- [148: What should a Cohere integration log for an audit?](#148-what-should-a-cohere-integration-log-for-an-audit)
- [149: How would you explain a Cohere-based design to a non-technical team member?](#149-how-would-you-explain-a-cohere-based-design-to-a-non-technical-team-member)
- [150: What is a good checklist before you launch a Cohere feature?](#150-what-is-a-good-checklist-before-you-launch-a-cohere-feature)

---

# Easy Questions (1-50)

## 1: What is the Cohere API?

Cohere is a company that provides large language models and related services through a web API. The API gives you access to text generation (chat), text embeddings, reranking and other models. You send a request over HTTPS with an API key, and the API returns a JSON response. Cohere also offers official SDKs for Python, Node.js and other languages.

## 2: What are the main model families in the Cohere API?

The main families are Command (chat and text generation), Embed (turning text into vectors), Rerank (sorting search results by relevance) and Aya (multilingual models). Command A is the current generation of Command models. Each family has its own model names, so you pick the model that matches your task.

## 3: How do you install the official Cohere SDK for Node.js?

The package is called `cohere-ai` on npm. You install it with npm:

```bash
npm install cohere-ai
```

It works in Node.js projects and you import the client from the package.

## 4: What is the difference between CohereClient and CohereClientV2?

`CohereClient` is the older client for the v1 API. `CohereClientV2` is the client for the v2 API, which uses a `messages` array for chat instead of the single `message` string used by v1. New projects should use `CohereClientV2`.

## 5: How do you create a Cohere client in Node.js?

You import `CohereClientV2` and pass your API key as the `token` option:

```javascript
const { CohereClientV2 } = require("cohere-ai");

const cohere = new CohereClientV2({
  token: process.env.COHERE_API_KEY,
});
```

Keep the key in an environment variable, not in your source code.

## 6: Where do you get a Cohere API key?

You create an account on the Cohere dashboard and copy a key from the API keys page. New accounts start with a trial key. You can create production keys after you add billing.

## 7: What is a trial key and what is it used for?

A trial key is free and meant for prototyping and testing. Cohere caps trial keys at 1,000 API calls per month for chat and other endpoints, and the rate limits are lower than for production keys. You should not use a trial key for a production app.

## 8: What is a production key?

A production key is a paid key for real traffic. It has much higher rate limits than a trial key and no monthly call cap is listed for standard chat models. You create it from the dashboard after billing is set up.

## 9: How do you send a simple chat request with the Node.js SDK?

You call `cohere.chat` with a model name and a `messages` array:

```javascript
const response = await cohere.chat({
  model: "command-a-plus-05-2026",
  messages: [{ role: "user", content: "Say hello in French." }],
});

console.log(response.message.content[0].text);
```

The reply text is in `response.message.content[0].text`.

## 10: What does the messages array look like in Chat API v2?

Each item in `messages` has a `role` and a `content`. The role can be `system`, `user`, `assistant` or `tool`. A simple request has one `user` message. You can add earlier `assistant` messages to keep the conversation going.

## 11: What is the system role used for?

A `system` message gives the model instructions about how to behave, such as the tone or the output format. Cohere recommends putting the system message first in the array.

## 12: How do you keep a multi-turn conversation going?

You store each user message and each assistant reply, then send the full history in `messages` on every request. The model has no memory between calls, so the history you send is the only context it has.

## 13: What is the name of the latest Command model in the docs?

At the time of this file (December 2026), the latest Command model in the Cohere docs is `command-a-plus-05-2026`. Older models such as `command-a-03-2025` and `command-r-plus-08-2024` are still listed. Check the models page before you pick a name, because the list changes over time.

## 14: What is Command A?

Command A is Cohere's flagship family for enterprise chat, tool use and retrieval tasks. It is built for accuracy on business tasks and works well with tools and documents. The model names include a date, which tells you the release version.

## 15: What is the context length of a model?

Context length is the maximum number of tokens the model can read in one request, including the prompt and the reply. Command A models list a context length in the docs, for example 256k for `command-a-03-2025`. Longer inputs cost more and take longer to process.

## 16: What is a token in the Cohere API?

A token is a small unit of text, often a word or part of a word. The API counts input tokens and output tokens separately. Billing and context limits are based on these counts.

## 17: What is max_tokens and why do you set it?

`max_tokens` sets the upper limit on the number of tokens the model can generate in its reply. You set it to control cost and response length. If the reply is cut off, the response `finish_reason` shows `MAX_TOKENS`.

## 18: What does finish_reason mean in a chat response?

`finish_reason` tells you why generation stopped. `COMPLETE` means the model finished its answer. `MAX_TOKENS` means the model hit the token limit before it finished. Check this value when answers look cut off.

## 19: What is the temperature parameter?

Temperature controls randomness. A low value, such as 0, makes the output more focused and repeatable. A higher value makes the output more varied. For facts and extraction, a low temperature is usually better.

## 20: What is the stream option in the chat API?

With streaming, the API sends the reply in small parts as the model writes it, so the user sees text sooner. You can use the SDK streaming method, such as `chatStream`, instead of waiting for the full reply. Non-streaming calls return the full reply in one response.

## 21: What is the Embed endpoint used for?

The Embed endpoint turns text into a list of numbers called a vector. Similar texts get vectors that are close to each other. You use embeddings for semantic search, clustering, classification and retrieval-augmented generation.

## 22: What is the Rerank endpoint used for?

The Rerank endpoint takes a query and a list of documents and returns the documents sorted by how well they match the query. It is used after a first search step to improve the order of the results.

## 23: What is a relevance score?

A relevance score is a number that Rerank gives to each document for a query. A higher score means the document is more relevant. The scores are useful for ordering results and for filtering out weak matches with a cutoff, but the exact values depend on the model.

## 24: What is the Aya model family?

Aya is Cohere's family of multilingual models. The models are trained on many languages, so they handle text in languages other than English. The Aya family includes models such as `c4ai-aya-expanse-32b` and the newer `tiny-aya` models in the docs. Check the docs for which ones are still live, since some older Aya models have been retired.

## 25: What is the Cohere Platform?

The Cohere Platform is the fully managed service where you call the API directly. You sign in, get keys and send requests to Cohere's endpoints. It is the fastest way to start, and it is one of several deployment options.

## 26: What is a document in the RAG feature?

A document is a piece of text you pass with the chat request so the model can use it as a source. You send documents in the `documents` field. The model reads them and can cite them in the reply.

## 27: How do you pass documents to a chat request?

You add a `documents` array to the request. Each item is an object with a `data` field, which holds the text and any metadata such as `title`. You can also set an `id` for each document so citations can point back to it:

```javascript
const response = await cohere.chat({
  model: "command-a-plus-05-2026",
  messages: [{ role: "user", content: "What is the refund window?" }],
  documents: [
    {
      id: "policy-1",
      data: {
        title: "Refund policy",
        text: "Refunds are allowed within 30 days.",
      },
    },
  ],
});
```

## 28: What are citations in a Cohere chat response?

Citations link parts of the answer to the documents that support them. The response includes `message.citations`, where each citation has the character range of the cited text in the answer and the document sources. You use them to show users where an answer came from.

## 29: Why does a RAG answer need citations?

Citations let users check the answer against the source text. They also make it easier to debug wrong answers, since you can see which document the model used. Without citations, you have to trust the model's text alone.

## 30: What is the difference between passing documents and putting text in the user message?

With `documents`, the API keeps the source text separate from the chat messages, and it can return citations that point to each document. If you paste the text into the user message, the model can still use it, but you do not get structured citations back.

## 31: What is the Command model used for in a simple app?

Command models are used for chat, question answering, summarizing, rewriting and writing. In a simple app you send a user question with some context and show the reply. Command A models are a good default for most chat tasks.

## 32: How do you ask for JSON output from a chat request?

You can use the `responseFormat` option with a JSON type, and describe the fields you want in the prompt. Tell the model in the prompt that it should return JSON. Without that instruction, the model may not stop writing in JSON mode.

## 33: What is a tool in Cohere chat?

A tool is a function that your code runs when the model asks for it. You describe the tool with a name, a description and a JSON schema for its arguments. The model decides when to call the tool, and your code runs the function and sends the result back.

## 34: How do you define a tool for a chat request?

You add a `tools` array. Each tool has `type: 'function'` and a `function` object with `name`, `description` and `parameters`. The parameters are a JSON Schema object:

```javascript
const tools = [
  {
    type: "function",
    function: {
      name: "get_weather",
      description: "Get the current weather for a city.",
      parameters: {
        type: "object",
        properties: { city: { type: "string" } },
        required: ["city"],
      },
    },
  },
];
```

## 35: How do you know the model wants to call a tool?

When the model wants a tool, the response includes `message.toolCalls` (or `tool_calls` in the raw JSON). Each call has a function name and arguments as a JSON string. You parse the arguments and run your function.

## 36: Why must you parse tool call arguments?

The arguments come back as a JSON string, not as an object. You call `JSON.parse` on them before you use the values. Do not trust the arguments blindly, since the model can make mistakes, so validate them.

## 37: What is the role tool used for?

The `tool` role carries the result of a tool call back to the model. You add a message with `role: 'tool'`, the matching tool call ID and the result as content. The model then uses the result to write its answer.

## 38: What is a Cohere embedding?

An embedding is a list of numbers that represents the meaning of a piece of text. You get one from the Embed endpoint. Texts with similar meaning have vectors that point in similar directions, so you can compare them with a similarity measure such as cosine similarity.

## 39: How do you create embeddings with the Node.js SDK?

You call `cohere.embed` with a model, an `inputType`, the texts and the list of embedding types you want:

```javascript
const result = await cohere.embed({
  model: "embed-v5.0-pro",
  inputType: "search_document",
  texts: ["Cohere makes language models.", "Rerank sorts search results."],
  embeddingTypes: ["float"],
});
```

The vectors are in the result under the embedding type you asked for.

## 40: What is input_type in the Embed API?

`input_type` tells the model what the text is used for. The main values are `search_document` for the texts you store, `search_query` for the user query, `classification` and `clustering`. Using the right value for each side of a search is important for good results.

## 41: Why do search_document and search_query matter?

The model is trained to match queries to documents using these two types. If you embed documents and queries with the same type, the match quality can drop. Use `search_document` when you index content and `search_query` when you search.

## 42: What is embedding_types?

`embedding_types` lists the format of the vectors you want back, such as `float`, `int8`, `uint8`, `binary` or `ubinary`. You can ask for more than one type in a single call. Smaller types save storage space.

## 43: What is the output dimension of an embedding?

The output dimension is the length of the vector. It depends on the model. `embed-v5.0-pro` supports several sizes, such as 256, 512, 768, 1024, 1536 and 2048, which you set with the `output_dimension` option. Smaller sizes save storage but can lower accuracy.

## 44: What does the Rerank endpoint need as input?

It needs a model name, a `query` string, a `documents` list and optionally `topN`. The documents can be plain strings. The endpoint returns the indexes of the documents and a relevance score for each one.

## 45: How do you call Rerank with the Node.js SDK?

You call `cohere.rerank`:

```javascript
const result = await cohere.rerank({
  model: "rerank-v5.0-pro",
  query: "How do I reset my password?",
  documents: [
    "Password resets are done from the login page.",
    "Our office is open on weekdays.",
  ],
  topN: 1,
});

console.log(result.results[0].index, result.results[0].relevanceScore);
```

The `index` points to the position of the document in your input array.

## 46: What does index mean in a Rerank result?

`index` is the zero-based position of the document in the `documents` array you sent. You use it to look up the original document, since the results are sorted by score and not by input order.

## 47: What is topN in Rerank?

`topN` limits how many results come back. The endpoint returns the top N documents sorted by relevance. If you leave it out, the endpoint returns all documents in order.

## 48: What is the Rerank model rerank-v5.0-pro?

`rerank-v5.0-pro` is a current Rerank model with a 32k context length. There is also a faster variant, `rerank-v5.0-fast`. Older models such as `rerank-v3.5` and `rerank-english-v3.0` are still listed. Pick the model in the docs that matches your language and speed needs.

## 49: What is the difference between a trial and a production key for rate limits?

A trial key has much lower limits. For example, the chat limit for Command A models is 20 requests per minute on trial and 500 on production. Rerank is 10 requests per minute on trial and 1,000 on production. Check the rate-limits page for the current values.

## 50: What do you do when you hit a rate limit?

You slow down the requests and retry. Use exponential backoff with a small random delay, and cap the number of retries. For batch work, queue the requests so they stay under the limit. Upgrading to a production key also raises the limit.

# Moderate Questions (51-100)

## 51: What is two-stage retrieval?

Two-stage retrieval first pulls a broad set of candidates with a fast method, such as vector search over embeddings or keyword search. The second stage uses Rerank to score those candidates against the query and keeps the best ones. The first stage favors recall and the second stage favors precision.

## 52: Why not only use Rerank on the whole document set?

Rerank reads each query and document pair, so its cost grows with the number of documents. For large collections, it is too slow and too expensive to score everything. A fast first stage reduces the set to a few hundred candidates, and Rerank handles that smaller set.

## 53: How many candidates should the first stage return before reranking?

There is no fixed number. A common starting point is somewhere between 25 and 200 candidates, depending on latency and cost. You tune the number by checking whether the right answer shows up in the candidate list and then in the top results.

## 54: How do you combine Embed and Rerank in a search flow?

You embed the documents with `search_document` and store the vectors. At query time, you embed the query with `search_query` and run a vector search to get candidates. Then you send the query and candidate texts to Rerank, take the top results and pass them to the chat model.

## 55: How do you pass reranked results into a chat request?

You take the top documents from the Rerank output, map each `index` back to the original document object, and send them as `documents` to `cohere.chat`. This keeps the order the reranker chose and gives the model only the most relevant sources.

```javascript
const top = rerankResult.results.map((r) => ({
  id: `doc-${r.index}`,
  data: { text: candidates[r.index].text },
}));

const answer = await cohere.chat({
  model: "command-a-plus-05-2026",
  messages: [{ role: "user", content: userQuestion }],
  documents: top,
});
```

## 56: What is a relevance cutoff and when do you use it?

A relevance cutoff drops results whose relevance score is below a set value. You use it when the query has no good match, so that the model does not get weak sources. The cutoff value must be tuned on your own data, because the score scale depends on the model and the query.

## 57: How does chunking affect Rerank and RAG?

Long documents hurt both steps. A chunk that is too large can hide the matching part under other text, and it uses more of the context window. Split documents into chunks of a few hundred words, keep a title or heading with each chunk and rerank the chunks, not the full pages.

## 58: What is max_tokens_per_doc in Rerank?

`max_tokens_per_doc` limits how many tokens of each document the reranker reads. Documents longer than the limit are cut. Use it when your documents are long and you want to keep cost and latency under control, but check that the important text is in the first part of each document.

## 59: How do you stream a chat reply with the Node.js SDK?

You use the streaming method, `cohere.chatStream`, and loop over the events. Text arrives in chunks, and you print or send each piece as it comes in. Check the event type for each chunk, because a stream also includes events for the start and end of a message.

```javascript
const stream = await cohere.chatStream({
  model: "command-a-plus-05-2026",
  messages: [{ role: "user", content: "Write a haiku about rain." }],
});

for await (const event of stream) {
  if (event.type === "content-delta") {
    process.stdout.write(event.delta.message.content.text);
  }
}
```

## 60: What is a common mistake when streaming in a web app?

A common mistake is to buffer the whole stream before sending it to the browser, which removes the benefit of streaming. Another is to forget to handle errors that happen in the middle of the stream. Pipe each chunk to the client as it arrives and handle errors in the stream loop.

## 61: How do you handle a multi-step tool loop?

You send the request with tools and get back a response. If there are tool calls, you run each tool, add the results as `tool` messages and send the whole history again. You repeat until the response has no tool calls. Set a maximum number of loops to avoid a loop that never ends.

## 62: What should a tool function return?

It should return a small, clear result, usually a JSON string. Return only the fields the model needs. Large outputs use up context and can confuse the model. If the tool fails, return an error message the model can read, so it can try again or explain the problem.

## 63: What is a common cause of bad tool calls?

Vague tool names or descriptions are a common cause. The model picks tools based on the name, the description and the parameter descriptions. Write each description so it says what the tool does, when to use it and what each argument means.

## 64: How do you validate tool call arguments?

Parse the JSON string, then check each field against the schema before you run the function. Reject unknown tools and out-of-range values. Use a validation library such as Zod or Ajv in Node.js, since the model can return arguments that do not match the schema.

## 65: What is JSON Schema mode in structured outputs?

JSON Schema mode makes the model return JSON that follows a schema you provide. You set `responseFormat` with `type: 'json_object'` and add a `schema`. The output is valid JSON with the keys and types you defined, which makes it easier to parse in your code.

## 66: What are the limits on the schema for structured outputs?

The top-level type must be `object`, and every object needs at least one required field. Some JSON Schema features are not supported, such as `oneOf`, `allOf`, `minimum`, `maximum`, `minLength` and `maxLength`. In JSON mode, nesting is limited to five levels. Check the docs before you design a large schema.

## 67: Does structured output work with RAG documents?

No. The docs say structured outputs are not supported in RAG mode. If you need both citations and structured data, you can get the answer with citations first, then run a second request that turns the answer into JSON.

## 68: How do you pick a Command model for a task?

Start with the latest Command A model for general chat and tool use. Use a smaller or cheaper model for simple tasks such as classification, and check the context length for long documents. Test each candidate on a sample of your real data and compare answer quality, latency and cost.

## 69: What is command-a-reasoning used for?

Reasoning models spend more tokens on step-by-step thinking before they answer. They are better for hard math, planning and multi-step logic, but they cost more and take longer. Use them only when a normal Command A model fails on your tasks.

## 70: How do you handle the model name changing over time?

Keep model names in configuration, not hard-coded in many places. When Cohere retires a model, you change one setting and retest. Watch the deprecation notices in the docs, because older models can be retired with a set date.

## 71: What is the difference between a 400 and a 429 error?

A 400 error means the request is wrong, such as a bad field, an unknown model or a schema problem. Fix the request before you retry. A 429 error means you sent too many requests in a short time, so you should wait and retry.

## 72: How do you retry failed Cohere requests safely?

Retry only on errors that can succeed later, such as 429 and some 5xx errors. Use exponential backoff with jitter and set a maximum number of attempts. Do not retry a 400 error, because it will fail the same way each time.

## 73: What is a timeout and why set one?

A timeout is the longest time your code waits for a response. A long chat request or a large batch of documents can take a while. A timeout stops your app from hanging and lets you return an error or retry.

## 74: How do you count the cost of a request?

Cost depends on the input and output tokens for chat, on the number of search units for Rerank and on the number of input tokens for Embed. The response `meta` field includes billed units and token counts, so you can log them and estimate spend. Check the pricing page for current rates.

## 75: Why should you log the response meta field?

The meta field tells you the billed units, the token counts and any warnings from the API. Logging it helps you track cost per feature, spot prompts that are too long and find bugs in your token budget.

## 76: What is citation_options and why would you change it?

`citation_options` controls how citations are produced for RAG answers. You can set a mode such as `ACCURATE`, `FAST` or `OFF`. `ACCURATE` gives more precise citations at a cost in speed, `FAST` is quicker, and `OFF` turns citations off. Pick the mode based on whether users need exact source links.

## 77: How do you read citations from a chat response?

Loop over `response.message.citations`. For each citation, read `start`, `end` and `text` to find the cited span in the answer. Use the `sources` array to find the document, using its `id` and its data. Show the source next to the answer text.

## 78: What is a citation source?

A citation source is the document that supports part of the answer. Each source includes the type, the document ID and the document data. You use the ID to link the citation to your own record, such as a help article URL.

## 79: How do you show citations as links in a web page?

Take each citation's span and wrap it in a link or footnote marker that points to the source. Build the markers from the start and end offsets. Sanitize the text before you put it in HTML, so that document content cannot inject markup.

## 80: How do you store embeddings for search?

You save the vector next to the document ID in a vector store. Options include pgvector in PostgreSQL, Elasticsearch, OpenSearch, Qdrant or another vector database. Store the model name and the dimension with each vector, so you know which vectors can be compared.

## 81: What goes wrong if you change the embedding model?

Vectors from different models are not comparable. If you switch from one embed model to another, you must re-embed all documents. Mixing old and new vectors in one index gives poor and hard-to-debug results.

## 82: How do you test retrieval quality?

Build a small test set of queries with known right answers. Run the query through your search and check whether the right document is in the top results, using metrics such as recall at k and mean reciprocal rank. Compare the results with and without Rerank.

## 83: What is a common mistake with embeddings and cosine similarity?

A common mistake is to compare vectors that are not normalized in the same way, or to mix `search_query` and `search_document` types. Check that the vectors come from the same model and that the inputs use the right input type before you blame the search algorithm.

## 84: How do you handle very long user questions in RAG?

Trim or summarize the question if it is very long, and keep the important terms. For retrieval, the query should be short and focused. You can also use the chat model to rewrite a long conversation into a single search query before you embed it.

## 85: What is query rewriting in RAG?

Query rewriting means turning the user's message, and the chat history, into a clear search query. For example, "and what about the EU?" becomes "refund policy for EU customers". The rewritten query gives better retrieval than the raw message.

## 86: How do you use the chat history with RAG?

Send the full conversation in `messages`, so the model knows the context. For retrieval, rewrite the latest message using the history first, then run search with the rewritten query. Keep the history short or summarize it when it gets long.

## 87: What is a grounded answer?

A grounded answer is one that is based on the documents you passed in, not on the model's memory alone. You ask the model to use only the given sources, and you check the citations. Grounding reduces made-up facts.

## 88: How do you tell the model to refuse when the sources do not answer the question?

Write this rule in the system message, such as "If the documents do not contain the answer, say you do not know." Test it with questions that have no answer in your documents. Models can still guess, so combine the rule with citation checks and a relevance cutoff.

## 89: How do you handle a token limit for documents?

Count the tokens of the documents before you send them. Rerank first and keep only the best chunks that fit in the budget. Leave room for the system prompt, the chat history and the reply, so the request does not fail or get cut off.

## 90: What is the Aya model family best used for?

Aya models are used when the users write in many languages. Use them for multilingual chat, translation-style tasks and search across languages. Test with your own languages, since quality varies by language.

## 91: What is the Command A Translate model?

`command-a-translate-08-2025` is a Command model built for translation. It has a shorter context length than the general Command A models. Use it when translation is the main task, and check its limits in the models list.

## 92: What is the Command A Vision model?

Command A Vision is a model that accepts images along with text, so it can answer questions about pictures and charts. Check the model name in the docs, because image input is not supported by every chat model.

## 93: What is a deployment option for Cohere models?

Deployment options are the places where Cohere models run. The main ones are the Cohere Platform, cloud providers such as AWS Bedrock, Azure AI Foundry and Oracle, and private deployments in your own VPC or on premises. The API you call and the model names can differ by option.

## 94: How does Bedrock differ from the Cohere Platform?

With Bedrock, you call Cohere models through AWS, use AWS credentials and IAM, and get AWS billing. The Cohere Platform uses Cohere keys and Cohere billing. Feature support and model versions can differ by provider and region, so check the provider's docs before you move a feature.

## 95: What is a private deployment?

A private deployment runs the Cohere stack in your own environment. It can run in your cloud VPC or on your own hardware, including air-gapped networks. You get more control over data and networking, but you manage more of the infrastructure yourself.

## 96: Why would a company choose a private deployment?

Companies with strict data rules, such as in banking, health or government, may need data to stay in their own network. A private deployment can avoid outbound traffic to a public API. The trade-off is higher operating cost and more setup work.

## 97: What is the North product?

North is Cohere's platform for building AI agents and workflows for enterprise teams. It can be used with your own data and tools. The product docs describe its options, so check them for current features before you plan a rollout.

## 98: How do you avoid leaking an API key in a Node.js app?

Store the key in an environment variable or a secret manager, and never put it in the client-side code. Read it on the server only. Rotate the key if it is exposed, and use separate keys for each environment.

## 99: What is the risk of putting a Cohere call in browser code?

The API key would be visible to anyone who opens the page. Anyone could then use your key and run up your bill. Make the Cohere call from your server, and send only the results to the browser.

## 100: How do you estimate the cost of a RAG answer?

Add up the Rerank cost for the candidate set, the Embed cost for the query, and the chat cost for the input and output tokens. The chat input includes the documents, so large documents raise cost most. Check the pricing page for current rates and log the meta field to confirm your estimate.

# Advanced Questions (101-150)

## 101: How does a Cohere chat request flow through the API when you use RAG?

The model reads the messages and the documents, decides what to use, and writes the answer. Citations are produced alongside the text and point to spans of the answer and to documents. The docs describe retrieval as three steps: generate search queries, fetch documents and generate the response with citations. The Chat API handles the last step when you pass documents.

## 102: What is the trade-off between citation modes?

More precise citation modes take more time and may use more compute. A fast mode suits chat UIs where latency matters most. An accurate mode suits legal, medical or audit use cases where each claim needs a precise source. Measure the latency and the citation quality on your own data before you choose.

## 103: How would you design a RAG pipeline for millions of documents?

Use a vector index for the first stage, with metadata filters to cut the candidate set. Embed documents in batches with `search_document`, and store the vectors with IDs and model versions. Rerank the top candidates, keep the context small and cache frequent queries. Monitor recall, latency and cost per stage.

## 104: How do you handle embedding batch limits at scale?

Split the input into batches that fit the per-request limit, and send them with a queue. Track failed batches and retry only those. For very large jobs, check whether an asynchronous embed job endpoint fits your case, since it has its own rate limits.

## 105: What does a per-minute rate limit mean for a Rerank-heavy service?

Rerank has a lower trial limit and a higher production limit per minute. If each user query triggers a Rerank call, the limit is reached fast under load. Use a request queue, batch the candidates into one call per query and add a cache for repeated queries.

## 106: How would you design a rate-limit-aware client?

Put a token bucket or a concurrency limiter in front of all Cohere calls. Read the 429 response and use the retry-after header when it is present. Use separate buckets for chat, embed and rerank, since each has its own limit. Log the wait time, so you can see when the limit is the bottleneck.

## 107: What are the differences between trial keys and production keys for monitoring?

Trial keys have a monthly call cap, so an app can stop working in the middle of a month. Production keys have higher per-minute limits and no such cap for standard chat. Monitor the usage in the dashboard and set alerts before you move a trial app to production.

## 108: Why might a Command A+ model feel slower than a smaller model?

Larger models do more compute per token, so they take longer to start and to finish. Reasoning models also spend tokens on thinking. Measure the time to first token and total latency, then choose the smallest model that meets the quality bar.

## 109: How do you choose between a streamed and a non-streamed response in a server?

Streaming helps the user see early text, and it suits chat UIs. Non-streaming is simpler for background jobs, batch processing and APIs that need the full answer before they act. For streaming, handle client disconnects so you can cancel the upstream request.

## 110: How would you cancel a Cohere request that is still streaming?

Use an abort signal or stop reading from the stream, then close the connection. Cancelling stops the server from wasting tokens. Make sure your code does not keep writing to a closed response.

## 111: What is the difference between JSON mode and tool calling for structured data?

JSON mode asks the model to write an answer in a schema, and the output is the data. Tool calling lets the model choose a function and pass arguments, and your code runs the function. Use JSON mode for extraction and tool calling when your code must take an action.

## 112: How do you make structured output reliable in production?

Use a strict schema with clear field names and descriptions. Validate the parsed output with a runtime validator, retry once on a parse failure with the error in the prompt, and log the failures. Keep the schema small, since large schemas add latency on first use.

## 113: What is schema caching in structured outputs?

The docs say each new schema adds some latency on its first few requests, and then the schema is cached. Reuse the same schema objects across calls, rather than creating a new schema for each request. This keeps latency low for high-volume endpoints.

## 114: How do you evaluate a RAG system end to end?

Measure retrieval quality with recall at k and rank metrics, and measure answer quality with a judge model or human review. Check that each claim is supported by a citation. Track failure cases, such as no answer found, wrong document and unsupported claim, and fix the stage that causes each one.

## 115: How do you detect a faithfulness problem in a RAG answer?

Split the answer into claims and check each claim against the cited span. You can run a second model call that answers "is this claim supported by this text?" and log the result. Low support scores point to missing or weak sources, or a prompt that lets the model guess.

## 116: What is the role of the system message in a RAG answer?

The system message sets the rules for the answer, such as using only the sources, citing when possible and refusing when the sources do not answer the question. It is the main control for behavior. Keep it stable and version it, so you can test changes.

## 117: How would you handle conflicting documents in RAG?

Rank the documents by date, source authority and relevance, and pass the newest or most trusted ones first. Tell the model in the system message to point out the conflict instead of picking one side silently. Show both citations to the user when the conflict is real.

## 118: How does reranking help with multilingual search?

A multilingual Rerank model, such as `rerank-v3.5` or `rerank-multilingual-v3.0`, can score queries and documents across languages. This lets a query in one language find the right document in another. Test the scores on your language pairs, because quality varies.

## 119: What is the difference between rerank-english and multilingual Rerank models?

The English-only models are trained for English text and are often smaller. The multilingual models handle many languages in one index. Pick a multilingual model if your data mixes languages, even if most of it is English.

## 120: How would you handle PII in documents sent to Cohere?

Remove or mask sensitive fields before you send the documents, and send only the fields the model needs. Check the data retention and privacy terms for your plan, including any API data opt-out option. Keep an audit log of what you sent.

## 121: What is the data opt-out option on the Cohere Platform?

The Cohere Platform offers an option for API data to be opted out of use for model training. Check the current terms and the account settings for the exact wording and scope. Do not assume a setting applies to all deployment options.

## 122: When would you pick a private deployment over the Cohere Platform?

Pick a private deployment when rules require data to stay inside your network, when you need air-gapped operation, or when you need tight control over updates. The Cohere Platform is simpler and faster to start, so use it when its data terms meet your needs.

## 123: How do cloud deployments change the API you call?

With Bedrock or Azure, you call the provider's SDK or API and the auth uses the cloud identity, such as IAM or Entra ID. The model family is the same, but the model IDs, regions, quotas and feature support can differ. Write a thin adapter in your code so you can switch providers.

## 124: How do you plan a model migration between Command versions?

Make a list of the prompts, tools and schemas that depend on the current model. Run a test set on the new model and compare answers, citation quality, latency and cost. Roll out to a small share of traffic first, and keep the old model name in config so you can roll back.

## 125: How would you design a provider-agnostic AI client in Node.js?

Define one interface for chat, embed and rerank calls, and implement an adapter for each provider. Keep provider-specific fields, such as model IDs and auth, inside the adapter. Map the responses to your own types, so the rest of the app does not depend on one SDK.

## 126: How would you add a Rerank step to a search API that already has Elasticsearch?

Keep Elasticsearch for keyword and filter queries, and take its top 50 to 100 hits as candidates. Send the query and hit texts to Rerank, then return the reordered list. Store the reranked order and scores in logs, so you can compare the change against the original ranking with click data.

## 127: What is the cost of reranking many candidates per query?

Rerank bills by search units, which depend on the number of documents and their length. Many candidates with long text can cost more than the chat call. Limit candidates, cap `max_tokens_per_doc` and cache scores for repeated query and document pairs when your data allows it.

## 128: How do you cache embeddings safely?

Key the cache on the model name, the input type, the embedding type, the output dimension and a hash of the text. A change in any of these must create a new key. Without this, you can return vectors from the wrong model or the wrong input type.

## 129: What goes wrong if you use float vectors and then try to compare them with int8 vectors?

The two formats have different value ranges, so a direct comparison gives wrong scores. Pick one embedding type for each index and use it for both documents and queries. Convert all stored vectors when you change the type.

## 130: How do binary embeddings trade accuracy for speed?

Binary vectors take much less storage and allow fast Hamming distance search. They lose some accuracy compared with float vectors. A common pattern is to search with binary vectors first, then rescore the top results with float vectors or Rerank.

## 131: How would you debug a bad RAG answer in production?

Log the query, the rewritten query, the candidate IDs, the rerank scores, the documents sent, the model name, the response text and the citations. Replay the request with the same inputs to see if the problem is in retrieval, the prompt or the model. Fix the first stage that goes wrong.

## 132: What is a faithful citation check you can automate?

Verify that each citation span matches the text of the cited document. Check that the document ID exists in your input set and that the span indexes are inside the answer string. Alert when a citation points to nothing, since it can mean a bug in your mapping code.

## 133: How do you keep citation offsets correct when you post-process the answer?

Citation offsets refer to the original answer text. If you trim, escape or re-format the answer before you render it, the offsets no longer match. Compute the markers on the raw text first, and then apply formatting around them.

## 134: How do you handle streaming with citations?

Citations can arrive after the text they refer to. Buffer the citation events until the span is complete, or show the text first and add the citation markers when the stream ends. Test the UI with slow streams, since the order of events can vary.

## 135: How would you structure the Node.js code for a chat with tools and streaming?

Use one loop that calls `chatStream`, collects tool call events and runs the tools when the stream ends. Then append the tool results as `tool` messages and start a new stream. Cap the loop count, time each tool and stop the loop on errors.

## 136: How do you protect a tool-calling agent from prompt injection through documents?

Treat document text as data, not instructions. Keep tools with side effects behind a confirmation step or a permission check in your code, not in the prompt. Limit what each tool can do, and never let the model choose arguments that bypass your access rules.

## 137: What is the security concern with tools that take a URL or file path?

The model can pass any value, so a tool that fetches a URL can reach internal services, and a file tool can read sensitive files. Validate the input against an allowlist, block private IP ranges and restrict the file paths to a safe folder.

## 138: How would you test a tool-calling flow without calling the real API every time?

Record real responses once and replay them in tests, or put a thin wrapper around the client and mock it. Test your parsing, validation and loop logic with fixed responses. Run a small set of live tests on a schedule to catch changes in the API or model.

## 139: How do you monitor the health of a Cohere integration?

Track the request count, error rate by status code, latency percentiles, retries, token counts and billed units per endpoint. Set alerts for spikes in 429 and 5xx errors and for rising cost per request. Use the request IDs from responses when you open a support ticket.

## 140: What is the risk of depending on a single model name?

If the model is deprecated or retired, all calls with that name fail. Keep a fallback model in config, test it regularly and watch the deprecation notices. Plan the migration before the retirement date, not after errors start.

## 141: How would you run A/B tests on two models?

Split users or requests into two groups with a stable hash, so each user sees one model. Log the model name with each response and track a quality metric, such as thumbs up rate or task success. Keep the test long enough to cover normal traffic patterns.

## 142: What is a good way to handle long-running document ingestion with Embed?

Use a background worker with a queue. Process documents in batches, store the status of each one and make the job idempotent, so a retry does not create duplicate vectors. Use the embed job endpoint for very large jobs if it fits your limits.

## 143: How do you handle partial failures in a batch embed job?

Store the status for each batch and retry only the failed ones. Use the document ID as the key when you write vectors, so a retry overwrites instead of duplicating. Report the final count of embedded and failed documents.

## 144: What is the trade-off of a large context window for RAG?

A large context window lets you pass many documents, but more input means higher cost, more latency and a higher chance that the model misses key facts. Fewer, better documents often give better answers. Rerank first and tune the number of documents by testing.

## 145: How would you choose between RAG and fine-tuning for a company knowledge base?

RAG suits data that changes often, because you update the index and not the model. Fine-tuning suits teaching a style or a narrow task. For most knowledge base questions, start with RAG, add citations and rerank, and fine-tune only if retrieval cannot fix the quality issue.

## 146: What are the main limits to plan for when you go to production?

Plan for per-minute rate limits for each endpoint, token limits for context, maximum input sizes for embeddings and documents, and monthly billing. Check the limits on the rate-limit page and in the dashboard, and ask for higher limits before launch if your traffic needs them.

## 147: How do you handle a sudden spike in traffic on a Cohere-backed feature?

Use a queue and a rate limiter so the spike turns into a delay and not a failure. Serve cached answers for common queries. Scale the workers in your app, and check the production limit for each endpoint with your account team if the spike is expected.

## 148: What should a Cohere integration log for an audit?

Log the time, the user or service ID, the model name, the endpoint, the request size, the response ID, the billed units and the citation IDs. Avoid logging raw personal data, or mask it before writing the log. Keep the retention period in line with your policy.

## 149: How would you explain a Cohere-based design to a non-technical team member?

Describe the flow in plain steps. The system finds the most likely documents, sorts them with a second model, and writes an answer that cites those documents. Explain the cost and the failure cases, such as no good match, so the team knows what to expect.

## 150: What is a good checklist before you launch a Cohere feature?

Confirm you use a production key and the right model names, and that keys are server-side only. Set timeouts, retries and rate limiting. Test retrieval, citations and refusals on real data, and set up logs, alerts and a cost estimate. Write down the fallback model and the rollback plan.
