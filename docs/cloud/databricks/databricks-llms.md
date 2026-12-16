# LLMs on Databricks (Mosaic AI) Interview Questions and Answers

_Last updated: December 16, 2026_

This file has 150 interview questions and answers about building with large language models on Databricks: 50 easy, 50 moderate and 50 advanced. It covers Foundation Model APIs, Model Serving, AI Gateway, the SQL AI functions, Vector Search for retrieval augmented generation, Agent Framework, MLflow 3 for GenAI, and cost and security. The answers target the Databricks platform as documented in late 2026. Product names and model lists change often, so check the official docs before you rely on a specific model name, limit or preview status.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Mosaic AI on Databricks?](#1-what-is-mosaic-ai-on-databricks)
- [2: What are Foundation Model APIs?](#2-what-are-foundation-model-apis)
- [3: What is the difference between pay-per-token and provisioned throughput?](#3-what-is-the-difference-between-pay-per-token-and-provisioned-throughput)
- [4: How do you call a Foundation Model API endpoint from Node.js?](#4-how-do-you-call-a-foundation-model-api-endpoint-from-nodejs)
- [5: What is a Model Serving endpoint?](#5-what-is-a-model-serving-endpoint)
- [6: What is an external model endpoint?](#6-what-is-an-external-model-endpoint)
- [7: What is the AI Playground used for?](#7-what-is-the-ai-playground-used-for)
- [8: What is ai_query and how do you use it?](#8-what-is-ai_query-and-how-do-you-use-it)
- [9: What does ai_summarize do?](#9-what-does-ai_summarize-do)
- [10: What does ai_extract do?](#10-what-does-ai_extract-do)
- [11: What does ai_classify do?](#11-what-does-ai_classify-do)
- [12: What does ai_parse_document do?](#12-what-does-ai_parse_document-do)
- [13: What is a Vector Search endpoint?](#13-what-is-a-vector-search-endpoint)
- [14: What is a vector search index?](#14-what-is-a-vector-search-index)
- [15: What is a Delta Sync index?](#15-what-is-a-delta-sync-index)
- [16: What is retrieval augmented generation?](#16-what-is-retrieval-augmented-generation)
- [17: What are embeddings?](#17-what-are-embeddings)
- [18: What is a token?](#18-what-is-a-token)
- [19: What is a context window?](#19-what-is-a-context-window)
- [20: What are the chat roles in a chat completion request?](#20-what-are-the-chat-roles-in-a-chat-completion-request)
- [21: What do temperature and max_tokens control?](#21-what-do-temperature-and-max_tokens-control)
- [22: What is MLflow tracing for GenAI?](#22-what-is-mlflow-tracing-for-genai)
- [23: What is an LLM judge?](#23-what-is-an-llm-judge)
- [24: What is the prompt registry?](#24-what-is-the-prompt-registry)
- [25: What is the review app?](#25-what-is-the-review-app)
- [26: How does Unity Catalog govern models?](#26-how-does-unity-catalog-govern-models)
- [27: What is Agent Bricks?](#27-what-is-agent-bricks)
- [28: What is the Mosaic AI Agent Framework?](#28-what-is-the-mosaic-ai-agent-framework)
- [29: What is a Unity Catalog function used as a tool?](#29-what-is-a-unity-catalog-function-used-as-a-tool)
- [30: What is a Model Context Protocol server?](#30-what-is-a-model-context-protocol-server)
- [31: What is fine-tuning?](#31-what-is-fine-tuning)
- [32: What is batch inference?](#32-what-is-batch-inference)
- [33: What is AI Gateway?](#33-what-is-ai-gateway)
- [34: How do you set a rate limit on an endpoint?](#34-how-do-you-set-a-rate-limit-on-an-endpoint)
- [35: What is an inference table?](#35-what-is-an-inference-table)
- [36: What are guardrails?](#36-what-are-guardrails)
- [37: What is a fallback?](#37-what-is-a-fallback)
- [38: What is hybrid search?](#38-what-is-hybrid-search)
- [39: What is chunking and why does RAG need it?](#39-what-is-chunking-and-why-does-rag-need-it)
- [40: What is scale to zero?](#40-what-is-scale-to-zero)
- [41: What is structured output?](#41-what-is-structured-output)
- [42: What is streaming in LLM responses?](#42-what-is-streaming-in-llm-responses)
- [43: What is tool calling?](#43-what-is-tool-calling)
- [44: What is hallucination?](#44-what-is-hallucination)
- [45: How do you choose between prompt engineering, RAG and fine-tuning?](#45-how-do-you-choose-between-prompt-engineering-rag-and-fine-tuning)
- [46: What are the supported model families on Foundation Model APIs?](#46-what-are-the-supported-model-families-on-foundation-model-apis)
- [47: What is a Databricks-hosted model endpoint name?](#47-what-is-a-databricks-hosted-model-endpoint-name)
- [48: What is the difference between a model and a model version?](#48-what-is-the-difference-between-a-model-and-a-model-version)
- [49: What is an MLflow run?](#49-what-is-an-mlflow-run)
- [50: Where do you see token usage and cost for LLM calls?](#50-where-do-you-see-token-usage-and-cost-for-llm-calls)

### Moderate Questions (51-100)

- [51: How do you send a chat request with a system prompt from Node.js?](#51-how-do-you-send-a-chat-request-with-a-system-prompt-from-nodejs)
- [52: How do you stream a response from a serving endpoint in Node.js?](#52-how-do-you-stream-a-response-from-a-serving-endpoint-in-nodejs)
- [53: How do you call a serving endpoint with plain fetch?](#53-how-do-you-call-a-serving-endpoint-with-plain-fetch)
- [54: How do you deploy a custom model to a Model Serving endpoint?](#54-how-do-you-deploy-a-custom-model-to-a-model-serving-endpoint)
- [55: How do you configure an external model endpoint?](#55-how-do-you-configure-an-external-model-endpoint)
- [56: How do you configure a fallback between two models?](#56-how-do-you-configure-a-fallback-between-two-models)
- [57: How do you enable guardrails on an endpoint?](#57-how-do-you-enable-guardrails-on-an-endpoint)
- [58: How do you set rate limits per user?](#58-how-do-you-set-rate-limits-per-user)
- [59: How do you enable and query inference tables?](#59-how-do-you-enable-and-query-inference-tables)
- [60: How do you track usage per team or application?](#60-how-do-you-track-usage-per-team-or-application)
- [61: How do you call ai_query over a Delta table in a batch job?](#61-how-do-you-call-ai_query-over-a-delta-table-in-a-batch-job)
- [62: How do you get structured output from ai_query?](#62-how-do-you-get-structured-output-from-ai_query)
- [63: How do you chunk documents for a RAG index?](#63-how-do-you-chunk-documents-for-a-rag-index)
- [64: How do you create a Delta Sync index with managed embeddings?](#64-how-do-you-create-a-delta-sync-index-with-managed-embeddings)
- [65: How do you create a Direct Vector Access index?](#65-how-do-you-create-a-direct-vector-access-index)
- [66: How do you query a vector index from Node.js?](#66-how-do-you-query-a-vector-index-from-nodejs)
- [67: How do you filter vector search results by metadata?](#67-how-do-you-filter-vector-search-results-by-metadata)
- [68: How do you run a hybrid search?](#68-how-do-you-run-a-hybrid-search)
- [69: How do you choose an embedding model?](#69-how-do-you-choose-an-embedding-model)
- [70: How do you measure retrieval quality?](#70-how-do-you-measure-retrieval-quality)
- [71: How do you build a RAG chatbot with the Agent Framework?](#71-how-do-you-build-a-rag-chatbot-with-the-agent-framework)
- [72: How do you write an agent with the ResponsesAgent interface in Python?](#72-how-do-you-write-an-agent-with-the-responsesagent-interface-in-python)
- [73: How do you deploy an agent?](#73-how-do-you-deploy-an-agent)
- [74: How do you add Unity Catalog functions as agent tools?](#74-how-do-you-add-unity-catalog-functions-as-agent-tools)
- [75: How do you connect an MCP server to an agent?](#75-how-do-you-connect-an-mcp-server-to-an-agent)
- [76: How do you store and load a prompt in the prompt registry?](#76-how-do-you-store-and-load-a-prompt-in-the-prompt-registry)
- [77: How do you trace a function with MLflow 3?](#77-how-do-you-trace-a-function-with-mlflow-3)
- [78: How do you capture traces from OpenAI SDK calls automatically?](#78-how-do-you-capture-traces-from-openai-sdk-calls-automatically)
- [79: How do you create an evaluation dataset?](#79-how-do-you-create-an-evaluation-dataset)
- [80: How do you run an evaluation with MLflow 3?](#80-how-do-you-run-an-evaluation-with-mlflow-3)
- [81: How do you write a custom scorer?](#81-how-do-you-write-a-custom-scorer)
- [82: How do you collect human feedback with the review app?](#82-how-do-you-collect-human-feedback-with-the-review-app)
- [83: How do you register a model in Unity Catalog from MLflow?](#83-how-do-you-register-a-model-in-unity-catalog-from-mlflow)
- [84: How do you grant users access to a model in Unity Catalog?](#84-how-do-you-grant-users-access-to-a-model-in-unity-catalog)
- [85: How do you monitor an LLM endpoint in production?](#85-how-do-you-monitor-an-llm-endpoint-in-production)
- [86: How do you fine-tune a model on Databricks?](#86-how-do-you-fine-tune-a-model-on-databricks)
- [87: How do you run batch scoring with ai_query on a schedule?](#87-how-do-you-run-batch-scoring-with-ai_query-on-a-schedule)
- [88: How do you handle HTTP 429 responses in Node.js?](#88-how-do-you-handle-http-429-responses-in-nodejs)
- [89: How do you compare models in the AI Playground?](#89-how-do-you-compare-models-in-the-ai-playground)
- [90: When should you choose provisioned throughput over pay-per-token?](#90-when-should-you-choose-provisioned-throughput-over-pay-per-token)
- [91: How do you estimate the cost of a workload?](#91-how-do-you-estimate-the-cost-of-a-workload)
- [92: How do you reduce latency of LLM calls?](#92-how-do-you-reduce-latency-of-llm-calls)
- [93: How do you reduce token usage?](#93-how-do-you-reduce-token-usage)
- [94: How do you store API keys for external models?](#94-how-do-you-store-api-keys-for-external-models)
- [95: How do you detect and mask PII in prompts?](#95-how-do-you-detect-and-mask-pii-in-prompts)
- [96: How do you roll back a serving endpoint?](#96-how-do-you-roll-back-a-serving-endpoint)
- [97: How do you test an agent locally before deployment?](#97-how-do-you-test-an-agent-locally-before-deployment)
- [98: How do you call a deployed agent endpoint from a Node.js app?](#98-how-do-you-call-a-deployed-agent-endpoint-from-a-nodejs-app)
- [99: How do you handle a prompt that exceeds the context window?](#99-how-do-you-handle-a-prompt-that-exceeds-the-context-window)
- [100: How do you make LLM output testable?](#100-how-do-you-make-llm-output-testable)

### Advanced Questions (101-150)

- [101: How does provisioned throughput sizing work?](#101-how-does-provisioned-throughput-sizing-work)
- [102: How do scale to zero and autoscaling affect latency?](#102-how-do-scale-to-zero-and-autoscaling-affect-latency)
- [103: How does batching affect latency and throughput in LLM serving?](#103-how-does-batching-affect-latency-and-throughput-in-llm-serving)
- [104: How would you design multi-team access and rate limits for a shared gateway?](#104-how-would-you-design-multi-team-access-and-rate-limits-for-a-shared-gateway)
- [105: How do guardrails interact with streaming responses?](#105-how-do-guardrails-interact-with-streaming-responses)
- [106: How do you design fallbacks across providers?](#106-how-do-you-design-fallbacks-across-providers)
- [107: How do you design a chunking strategy and evaluate it?](#107-how-do-you-design-a-chunking-strategy-and-evaluate-it)
- [108: How does hybrid search merge keyword and vector results?](#108-how-does-hybrid-search-merge-keyword-and-vector-results)
- [109: How does a Delta Sync index stay in sync, and what causes lag?](#109-how-does-a-delta-sync-index-stay-in-sync-and-what-causes-lag)
- [110: How do you switch to a new embedding model?](#110-how-do-you-switch-to-a-new-embedding-model)
- [111: How do you enforce access control in a RAG system?](#111-how-do-you-enforce-access-control-in-a-rag-system)
- [112: How do you defend a RAG agent against prompt injection?](#112-how-do-you-defend-a-rag-agent-against-prompt-injection)
- [113: How do you design an agent loop with safe limits?](#113-how-do-you-design-an-agent-loop-with-safe-limits)
- [114: How do you evaluate an agent end to end?](#114-how-do-you-evaluate-an-agent-end-to-end)
- [115: How do you keep a golden dataset up to date?](#115-how-do-you-keep-a-golden-dataset-up-to-date)
- [116: How do you calibrate an LLM judge?](#116-how-do-you-calibrate-an-llm-judge)
- [117: How do you compare two prompt versions safely?](#117-how-do-you-compare-two-prompt-versions-safely)
- [118: How do you decide between long context and RAG?](#118-how-do-you-decide-between-long-context-and-rag)
- [119: How does LoRA fine-tuning work, and what does it cost?](#119-how-does-lora-fine-tuning-work-and-what-does-it-cost)
- [120: How do you serve a fine-tuned model?](#120-how-do-you-serve-a-fine-tuned-model)
- [121: How do you audit who accessed a model or endpoint?](#121-how-do-you-audit-who-accessed-a-model-or-endpoint)
- [122: How do you protect personal data in inference logs?](#122-how-do-you-protect-personal-data-in-inference-logs)
- [123: How do you handle regional and data residency constraints?](#123-how-do-you-handle-regional-and-data-residency-constraints)
- [124: How do you route requests to cheaper models?](#124-how-do-you-route-requests-to-cheaper-models)
- [125: How do you estimate the cost of embedding a large corpus?](#125-how-do-you-estimate-the-cost-of-embedding-a-large-corpus)
- [126: How do you load test an LLM endpoint?](#126-how-do-you-load-test-an-llm-endpoint)
- [127: How do you measure time to first token?](#127-how-do-you-measure-time-to-first-token)
- [128: How does tool calling work at the wire level?](#128-how-does-tool-calling-work-at-the-wire-level)
- [129: How do you handle failed structured output?](#129-how-do-you-handle-failed-structured-output)
- [130: How do you make LLM results reproducible?](#130-how-do-you-make-llm-results-reproducible)
- [131: How do you debug a slow RAG pipeline with traces?](#131-how-do-you-debug-a-slow-rag-pipeline-with-traces)
- [132: How does MLflow store traces and how do you query them?](#132-how-does-mlflow-store-traces-and-how-do-you-query-them)
- [133: How do you run LLM evaluation in CI?](#133-how-do-you-run-llm-evaluation-in-ci)
- [134: How would you design an agent with human approval for risky actions?](#134-how-would-you-design-an-agent-with-human-approval-for-risky-actions)
- [135: How do you keep an index correct when source documents change?](#135-how-do-you-keep-an-index-correct-when-source-documents-change)
- [136: Scenario: design a support bot over two million internal documents that contain personal data](#136-scenario-design-a-support-bot-over-two-million-internal-documents-that-contain-personal-data)
- [137: Scenario: classify 100 million support messages with ai_query cheaply](#137-scenario-classify-100-million-support-messages-with-ai_query-cheaply)
- [138: Scenario: an endpoint returns many 429 errors at peak hours](#138-scenario-an-endpoint-returns-many-429-errors-at-peak-hours)
- [139: Scenario: an agent keeps calling the wrong tool](#139-scenario-an-agent-keeps-calling-the-wrong-tool)
- [140: Scenario: answers are fluent but not supported by the documents](#140-scenario-answers-are-fluent-but-not-supported-by-the-documents)
- [141: How do external model credentials and network egress work?](#141-how-do-external-model-credentials-and-network-egress-work)
- [142: How do you limit what an agent can do for a specific user?](#142-how-do-you-limit-what-an-agent-can-do-for-a-specific-user)
- [143: How do you handle model retirement and migration?](#143-how-do-you-handle-model-retirement-and-migration)
- [144: How do you attribute LLM cost to teams and products?](#144-how-do-you-attribute-llm-cost-to-teams-and-products)
- [145: How do you make a batch LLM job idempotent and restartable?](#145-how-do-you-make-a-batch-llm-job-idempotent-and-restartable)
- [146: How do you test guardrails and safety controls?](#146-how-do-you-test-guardrails-and-safety-controls)
- [147: How do Agent Bricks and a custom agent built with the Agent Framework differ?](#147-how-do-agent-bricks-and-a-custom-agent-built-with-the-agent-framework-differ)
- [148: How does the ResponsesAgent interface differ from chat completions?](#148-how-does-the-responsesagent-interface-differ-from-chat-completions)
- [149: How do you handle very long multi-turn conversations in an agent?](#149-how-do-you-handle-very-long-multi-turn-conversations-in-an-agent)
- [150: How do you choose a hosted model for a production workload?](#150-how-do-you-choose-a-hosted-model-for-a-production-workload)

---

# Easy Questions (1-50)

## 1: What is Mosaic AI on Databricks?

Mosaic AI is the set of generative AI and machine learning capabilities in the Databricks Data Intelligence Platform. It covers hosted and external foundation models, Model Serving, Vector Search, the Agent Framework, MLflow for tracking and evaluating GenAI apps, and fine-tuning. Governance comes from Unity Catalog, so models, functions, indexes and endpoints are managed with the same permissions as your data.

## 2: What are Foundation Model APIs?

Foundation Model APIs are managed endpoints that give you access to hosted foundation models, such as Llama, Claude or GPT models, without running the model yourself. You call them through an OpenAI-compatible API or through SQL functions. Databricks offers them in two billing modes: pay-per-token and provisioned throughput.

## 3: What is the difference between pay-per-token and provisioned throughput?

Pay-per-token bills you for each input and output token, with no capacity to reserve. It suits development, spiky traffic and low-volume workloads. Provisioned throughput reserves dedicated model capacity measured in throughput units, so latency is more predictable and it suits high-volume production workloads. It also supports fine-tuned and custom models of supported architectures. Some models are available only in pay-per-token mode, so check the supported models page for each one.

## 4: How do you call a Foundation Model API endpoint from Node.js?

Because the endpoints are OpenAI-compatible, you can use the official openai package and point baseURL at your workspace. The model name is the name of the serving endpoint.

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: `${process.env.DATABRICKS_HOST}/serving-endpoints`,
  apiKey: process.env.DATABRICKS_TOKEN,
});

const response = await client.chat.completions.create({
  model: "databricks-meta-llama-3-3-70b-instruct",
  messages: [{ role: "user", content: "Name three uses of a data lakehouse." }],
  max_tokens: 200,
});

console.log(response.choices[0].message.content);
```

## 5: What is a Model Serving endpoint?

A Model Serving endpoint is a managed REST endpoint that runs a model for inference. Databricks provides several kinds: Foundation Model API endpoints for hosted models, external model endpoints that proxy third-party providers, and custom endpoints that serve models you packaged and registered yourself. Endpoints scale automatically and can scale to zero when idle.

## 6: What is an external model endpoint?

An external model endpoint routes requests from Databricks to a model that runs outside Databricks, such as one from OpenAI, Anthropic, Azure OpenAI, Amazon Bedrock or Google Gemini. You store the provider API key as a Databricks secret, so clients never see it. Clients still call one Databricks endpoint, which lets you switch providers without changing application code.

## 7: What is the AI Playground used for?

The AI Playground is a chat interface in the Databricks workspace where you can try hosted and external models, compare answers from two models side by side, and tune system prompts and parameters such as temperature and max tokens. It is for experimentation. When you find a setup you like, you can export it to code or move the prompt into the prompt registry.

## 8: What is ai_query and how do you use it?

ai_query is a SQL function that calls a model serving endpoint for each row of a query. It is the general-purpose AI function and works in batch jobs as well as interactive queries.

```sql
SELECT
  review_id,
  ai_query(
    'databricks-meta-llama-3-3-70b-instruct',
    CONCAT('Classify the sentiment of this review as positive, negative or neutral: ', review_text)
  ) AS sentiment
FROM main.shop.reviews
LIMIT 100;
```

## 9: What does ai_summarize do?

ai_summarize is a built-in AI function that returns a short summary of a text column. You can pass an optional maximum number of words. It is the quickest way to summarize a column in SQL without writing a prompt, though ai_query gives you more control over the instructions and the model used.

## 10: What does ai_extract do?

ai_extract pulls structured fields out of unstructured text or documents, based on a schema you define. It returns the values as a structured result, so you can write them to a table. It works well for invoices, contracts and forms, and it can take the output of ai_parse_document as input.

## 11: What does ai_classify do?

ai_classify assigns each input text to one of the labels you supply. It is useful for ticket routing, topic tagging and simple sentiment work. Because you pass the labels in, the result is always one of your categories, which makes the output easy to aggregate.

## 12: What does ai_parse_document do?

ai_parse_document converts a document, such as a PDF or an image, into structured content that includes text, tables and layout elements. It is the first step in many document pipelines. You then chunk the parsed output for Vector Search or pass it to ai_extract.

## 13: What is a Vector Search endpoint?

A Vector Search endpoint is the compute resource that hosts one or more vector indexes. You create the endpoint first, and then create indexes on it. Clients query the indexes through the Vector Search REST API, the SQL vector_search function or the Python SDK. Databricks now calls the product AI Search in its newer documentation, but many APIs still use the Vector Search name.

## 14: What is a vector search index?

A vector search index stores embeddings for a set of documents, together with the source text and metadata, and answers nearest-neighbor queries. You query it with a text string or a precomputed vector and get back the closest rows. The index is stored in Unity Catalog and lives on a Vector Search endpoint.

## 15: What is a Delta Sync index?

A Delta Sync index is kept in sync with a Delta table. When the source table changes, Databricks updates the index automatically, either continuously or on a triggered schedule. You do not need to write your own pipeline to push changes into the index. The alternative is a Direct Vector Access index, where your application writes vectors itself.

## 16: What is retrieval augmented generation?

Retrieval augmented generation, or RAG, is a pattern where the application first retrieves relevant documents for a question and then passes them to an LLM as context for the answer. It lets a model answer from your own data without retraining. The usual pieces are a document source, a chunking step, an embedding model, a vector index and a generation model.

## 17: What are embeddings?

An embedding is a list of numbers that represents the meaning of a piece of text. Texts with similar meaning have vectors that are close together, usually by cosine similarity. Vector search depends on embeddings: you embed the documents once when you index them, and you embed each user question at query time.

## 18: What is a token?

A token is the unit a language model reads and writes. It is often a word piece rather than a whole word, so a long word may use several tokens. Pricing, rate limits and context window sizes are all measured in tokens, so you need token counts to estimate cost.

## 19: What is a context window?

The context window is the maximum number of tokens a model can process in one request, including the system prompt, the conversation history, any retrieved documents and the generated answer. If the input is too long, the request fails or the older content must be removed. Larger windows are not free, because cost and latency grow with the number of input tokens.

## 20: What are the chat roles in a chat completion request?

A chat completion request is a list of messages, and each message has a role. The system role sets the rules and persona for the model. The user role carries the question or input. The assistant role holds earlier model replies so the model sees the conversation so far. Tool messages carry the results of tool calls back to the model.

## 21: What do temperature and max_tokens control?

Temperature controls randomness in the output. A value near 0 gives more consistent answers, which suits extraction and classification. Higher values give more varied text, which suits brainstorming. The max_tokens parameter caps the length of the generated answer, which limits both cost and latency. A reply cut off at the limit usually ends with a finish reason of length.

## 22: What is MLflow tracing for GenAI?

MLflow tracing records every step of an LLM or agent run as a trace made of spans. A span can be a model call, a retrieval step, a tool call or a custom function. Traces show inputs, outputs, latency and token usage for each step, which makes it much easier to see why an answer was wrong or slow.

## 23: What is an LLM judge?

An LLM judge is a model that grades the output of another model against a rubric, for example whether the answer is correct, relevant or safe. It lets you score thousands of outputs without human reviewers. Judges are not perfect, so you should check their scores against human labels before you trust them.

## 24: What is the prompt registry?

The prompt registry is an MLflow feature that stores prompt templates as versioned objects, usually in Unity Catalog. Application code loads a prompt by name and version instead of hard-coding the text. That lets you change a prompt, compare versions and roll back without redeploying the app.

## 25: What is the review app?

The review app is an MLflow interface where subject matter experts review model outputs, label them and leave feedback. Reviewers can grade answers against criteria you define. The labels then become part of your evaluation dataset, so you can measure quality with real human judgments.

## 26: How does Unity Catalog govern models?

Models are registered as objects in Unity Catalog, in a catalog and schema, just like tables. Permissions such as EXECUTE on a model control who can load it or call its endpoint. Lineage shows which tables and runs produced a model, and audit logs record who used it. Use one registry, Unity Catalog, for both models and data.

## 27: What is Agent Bricks?

Agent Bricks is a Databricks product for building common agent use cases from a guided workflow. You describe the task and the data, and Agent Bricks proposes an agent, generates an evaluation benchmark for it and helps you optimize quality and cost. It is aimed at teams that want a working agent quickly, while custom agents built with the Agent Framework give full control.

## 28: What is the Mosaic AI Agent Framework?

The Agent Framework is the set of libraries and tools for authoring, evaluating and deploying AI agents on Databricks. It includes agent authoring with MLflow, tool integration with Unity Catalog functions and MCP servers, tracing, evaluation and deployment to Model Serving or Databricks Apps. Agents are logged as MLflow models so they can be versioned and governed like any other model.

## 29: What is a Unity Catalog function used as a tool?

A Unity Catalog function is a SQL or Python function registered in Unity Catalog. An agent can call it as a tool, so the model can ask for data or run logic without you writing a custom tool wrapper. Permissions on the function decide who and what can run it.

## 30: What is a Model Context Protocol server?

The Model Context Protocol, or MCP, is an open standard for connecting AI applications to external tools and data. An MCP server exposes tools, and a client discovers and calls them. Databricks hosts managed MCP servers for Unity Catalog functions and other resources, so an agent can use them without custom integration code.

## 31: What is fine-tuning?

Fine-tuning continues training a pretrained model on your own examples so it learns a task, style or format. It changes the model weights, unlike prompting or RAG, which only change the input. Fine-tuning helps with consistent output formats and specialized behavior, but it does not add new facts reliably, so RAG is usually better for knowledge.

## 32: What is batch inference?

Batch inference runs a model over a large set of rows in one job, instead of one request at a time. On Databricks, you usually do it with ai_query in a SQL query or notebook over a Delta table. Batch jobs trade latency for throughput and are often cheaper per row than interactive calls.

## 33: What is AI Gateway?

AI Gateway is the governance layer for model serving endpoints. It adds features such as rate limits, usage tracking, inference tables that log requests and responses, guardrails that filter unsafe content, and fallbacks to another model. Databricks has a newer Unity AI Gateway product as well, so check which generation your workspace uses.

## 34: How do you set a rate limit on an endpoint?

You configure rate limits in AI Gateway for an endpoint, usually as queries per minute or tokens per minute. Limits can apply to the whole endpoint or to individual users and groups. When a caller exceeds the limit, the endpoint returns HTTP 429, so clients should back off and retry.

## 35: What is an inference table?

An inference table is a Delta table in Unity Catalog where Databricks logs the requests and responses of a serving endpoint. You use it for debugging, auditing, monitoring and building evaluation datasets from real traffic. Because it records user content, you should restrict who can read it.

## 36: What are guardrails?

Guardrails are checks that run on the input and output of an endpoint to block unsafe or disallowed content. They can filter categories such as violence or self-harm, and they can detect personal data. Guardrails reduce risk, but they are not a complete defense, so you still need evaluation and access controls.

## 37: What is a fallback?

A fallback is a backup model that the gateway calls when the primary model fails or is unavailable. For example, if a provider returns an error or times out, the endpoint can send the request to a second model. Fallbacks improve availability, but the backup model may behave differently, so test answers from both.

## 38: What is hybrid search?

Hybrid search combines keyword search with vector similarity search in one query. Keyword matching finds exact terms, such as product codes or names, that embeddings can miss. Vector matching finds passages with similar meaning. Databricks combines the two result lists in one ranked list, so you get the strengths of both.

## 39: What is chunking and why does RAG need it?

Chunking splits long documents into smaller pieces, such as paragraphs or fixed-size windows, before you embed them. Embedding models have input limits, and a small chunk that matches a question gives the model more focused context. Chunks that are too small lose meaning, and chunks that are too large dilute the match, so chunk size is a tuning decision.

## 40: What is scale to zero?

Scale to zero lets a serving endpoint shut down its compute when it receives no traffic, so you pay nothing while it is idle. The trade-off is a cold start: the first request after an idle period waits while the endpoint starts. Scale to zero suits development and low-traffic endpoints, but production endpoints with strict latency targets often keep a minimum capacity.

## 41: What is structured output?

Structured output makes a model return data in a fixed format, usually JSON that matches a schema. Your code can then parse the reply without fragile text matching. Many endpoints support a response format or JSON schema parameter, and the SQL function ai_query accepts a response format too. You should still validate the parsed result.

## 42: What is streaming in LLM responses?

Streaming sends the reply to the client in chunks as the model generates it, instead of waiting for the full answer. Users see the first words sooner, which lowers the perceived latency. With the OpenAI SDK you set stream to true and read the chunks from an async iterator.

## 43: What is tool calling?

Tool calling, also called function calling, lets the model ask the application to run a function with arguments it chooses. The application runs the function and sends the result back in a tool message, and the model then writes the answer. The model never runs code itself, so the application stays in control of what runs.

## 44: What is hallucination?

A hallucination is an answer that sounds confident but is false or not supported by the source material. Models produce them because they generate likely text, not verified facts. RAG with citations, evaluation with groundedness scores, and clear instructions to say "I do not know" reduce hallucinations, but they do not remove them.

## 45: How do you choose between prompt engineering, RAG and fine-tuning?

Start with prompt engineering because it is cheap and fast to test. Add RAG when the model needs facts from your private or changing data. Consider fine-tuning when you need a consistent style, a specific output format or a narrow task that prompts cannot reach reliably. Many production systems combine RAG with careful prompts, and fine-tune only when measured quality demands it.

## 46: What are the supported model families on Foundation Model APIs?

Foundation Model APIs host open models such as Meta Llama and other open-weight families, and partner models from providers such as Anthropic and OpenAI, depending on region and date. The list changes often as models are added and retired. Check the supported models page for the exact endpoint names and their retirement dates before you build on one.

## 47: What is a Databricks-hosted model endpoint name?

Each hosted model has a serving endpoint name, which is the value you pass as the model parameter in an API call or as the first argument of ai_query. Hosted Databricks endpoint names usually start with the prefix databricks- so they are easy to spot. Using the exact name from the supported models list avoids errors from typos.

## 48: What is the difference between a model and a model version?

A model is a named registration in Unity Catalog, such as main.ml.support_bot. A model version is a numbered snapshot of that model, created each time you log and register a new run. Serving endpoints point at a specific version, so you can roll back by pointing the endpoint at an older one.

## 49: What is an MLflow run?

An MLflow run is one execution of a training or evaluation step, with its parameters, metrics, artifacts and the model it produced. Runs are grouped into experiments. For GenAI, a run might hold an evaluation result, and the traces it created can be linked to it so you can drill into a bad score.

## 50: Where do you see token usage and cost for LLM calls?

Token counts appear in the response body of each chat completion, in the usage field, and in MLflow traces. For workspace-wide cost, look at billing and usage system tables, and at AI Gateway usage tracking when it is enabled. Use these sources together, because the response shows one call, while the system tables show totals by endpoint, user or tag.

# Moderate Questions (51-100)

## 51: How do you send a chat request with a system prompt from Node.js?

Put the instructions in a message with the system role and the user input in a user message. Keep the system prompt stable, because it is the same for every request and can be cached by the provider where supported.

```javascript
const response = await client.chat.completions.create({
  model: "databricks-meta-llama-3-3-70b-instruct",
  temperature: 0,
  max_tokens: 300,
  messages: [
    {
      role: "system",
      content: "You answer billing questions in two sentences or fewer.",
    },
    { role: "user", content: "Why was I charged twice this month?" },
  ],
});
```

## 52: How do you stream a response from a serving endpoint in Node.js?

Pass stream set to true to the OpenAI client and iterate over the returned stream. Each chunk carries a small piece of the reply in its delta field.

```javascript
const stream = await client.chat.completions.create({
  model: "databricks-meta-llama-3-3-70b-instruct",
  messages: [
    { role: "user", content: "Explain Delta Lake in three sentences." },
  ],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

## 53: How do you call a serving endpoint with plain fetch?

Send a POST request to the invocations path of the endpoint with a bearer token. This is useful when you do not want an SDK dependency. The body uses the same messages format as the OpenAI-compatible API.

```javascript
const res = await fetch(
  `${process.env.DATABRICKS_HOST}/serving-endpoints/databricks-meta-llama-3-3-70b-instruct/invocations`,
  {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.DATABRICKS_TOKEN}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      messages: [{ role: "user", content: "Say hello." }],
      max_tokens: 50,
    }),
  },
);

const data = await res.json();
console.log(data.choices[0].message.content);
```

## 54: How do you deploy a custom model to a Model Serving endpoint?

Log the model with MLflow, register it in Unity Catalog, and then create a serving endpoint that points at a model version. You can do this in the UI, with the REST API or with the Databricks SDK. The endpoint has its own compute settings, so you choose the workload size and whether it scales to zero.

## 55: How do you configure an external model endpoint?

Create a secret that holds the provider API key, then create a serving endpoint with an external model entry. The entry names the provider, the provider model and a reference to the secret. Clients call the Databricks endpoint, and Databricks handles the provider call and credentials.

## 56: How do you configure a fallback between two models?

Add a second served model or external model to the endpoint configuration and enable fallbacks in AI Gateway. When the primary returns a server error or times out, the gateway retries on the fallback. Log the fallback use in inference tables, so you can see how often it happens and whether answers differ.

## 57: How do you enable guardrails on an endpoint?

Turn on the safety and PII guardrails in the AI Gateway settings for the endpoint. Choose which categories to block, and whether to apply filters to the input, the output or both. Guardrails are not supported on every endpoint type, so check the limitations for embeddings, streaming and custom model endpoints before you rely on them.

## 58: How do you set rate limits per user?

In AI Gateway, add a rate limit that scopes to user or group, with a queries-per-minute or tokens-per-minute value. Set a default for all users and higher limits for trusted groups. Where both an endpoint limit and a user limit apply, the stricter one wins.

## 59: How do you enable and query inference tables?

Turn on inference tables in the AI Gateway settings and pick a Unity Catalog catalog and schema for the table. Requests and responses are written to a Delta table after a short delay. You query it with SQL, for example to count requests per user per day or to find slow calls.

```sql
SELECT
  requester,
  DATE(request_time) AS day,
  COUNT(*) AS calls
FROM main.llm_logs.support_bot_payloads
GROUP BY requester, DATE(request_time)
ORDER BY day DESC;
```

## 60: How do you track usage per team or application?

Use usage tracking in AI Gateway, or tags on the endpoint and on jobs, and then query the billing and usage system tables. Group by the tag to see cost per team. Add a field to every request that names the application, so the logs show who made each call.

## 61: How do you call ai_query over a Delta table in a batch job?

Select the input column, build the prompt with a string concatenation and call ai_query per row. Write the results to a new Delta table, so the job can be rerun and the output can be reused.

```sql
CREATE OR REPLACE TABLE main.support.ticket_tags AS
SELECT
  ticket_id,
  ai_query(
    'databricks-meta-llama-3-3-70b-instruct',
    CONCAT('Return one tag from: billing, bug, feature, other. Ticket: ', ticket_body)
  ) AS tag
FROM main.support.tickets;
```

## 62: How do you get structured output from ai_query?

Pass a responseFormat argument to ai_query with a JSON schema, so the model returns a JSON string with the fields you expect. Then parse the field with from_json in a later step. Validate the parsed values, because a schema tells the model what to return, not what it will return.

## 63: How do you chunk documents for a RAG index?

Parse the documents first, using ai_parse_document or a loader for your format, and then split the text into chunks. A common starting point is 300 to 800 tokens per chunk with a small overlap, and splitting on headings or paragraphs when they exist. Store the chunk text, a document id and the source path, so answers can cite where the text came from.

## 64: How do you create a Delta Sync index with managed embeddings?

Create the index from a Delta table with a text column and name a Databricks-managed embedding model. Databricks computes the embeddings and keeps the index in sync when the table changes. The table needs change data feed or the required table properties, so check the prerequisites in the docs before you create it.

## 65: How do you create a Direct Vector Access index?

Create the index with a primary key, the vector dimension and the schema, and then write vectors and metadata with the upsert API. Your pipeline computes the embeddings itself. Use this when your embeddings come from a model you host elsewhere or when you need to control every write.

## 66: How do you query a vector index from Node.js?

Call the Vector Search query endpoint with the index name in the path and the query text, the columns to return and the number of results in the body. The result is a set of rows and scores that you can pass to a prompt.

```javascript
const indexName = "main.docs.handbook_index";

const res = await fetch(
  `${process.env.DATABRICKS_HOST}/api/2.0/vector-search/indexes/${indexName}/query`,
  {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.DATABRICKS_TOKEN}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      columns: ["chunk_id", "chunk_text", "source_path"],
      query_text: "How do I reset my password?",
      num_results: 5,
    }),
  },
);

const { result } = await res.json();
console.log(result.data_array);
```

## 67: How do you filter vector search results by metadata?

Pass a filter with the query, for example to restrict results to one product line or to rows the caller may see. Filters run against the stored metadata columns, so index those columns in your schema. Apply the filter before the model sees the chunks, not after, so restricted content never reaches the prompt.

## 68: How do you run a hybrid search?

Set the query type to hybrid and pass the query text. Keyword and vector results are merged with reciprocal rank fusion. Use hybrid search when users type product codes, error messages or names that pure semantic search can miss.

## 69: How do you choose an embedding model?

Pick a model that is strong on your language and domain, check its maximum input length, and compare its output dimension against storage and latency needs. Measure retrieval quality on a small set of real questions with known answers. Changing the embedding model means rebuilding the index, so make the choice early.

## 70: How do you measure retrieval quality?

Build a set of questions where you know which chunks should be returned. Then measure recall at k, which is the share of questions where a correct chunk appears in the top k results, and mean reciprocal rank, which rewards a correct chunk appearing near the top. Run this measurement after every change to chunking, the embedding model or the filters.

## 71: How do you build a RAG chatbot with the Agent Framework?

Write an agent that retrieves chunks from the vector index, builds a prompt with the chunks and calls the chat model. The Agent Framework logs it as an MLflow model, traces each step and lets you evaluate it. Keep retrieval and generation in separate traced steps, so you can tell which one failed.

## 72: How do you write an agent with the ResponsesAgent interface in Python?

Databricks agents are logged as MLflow models, and the ResponsesAgent interface is the recommended way to write one. The agent implements a predict method that takes the request and returns the response, and MLflow handles the wire format. This is Python, because the Agent Framework and MLflow APIs are Python libraries.

```python
from mlflow.pyfunc import ResponsesAgent

class SupportAgent(ResponsesAgent):
    def predict(self, request):
        question = request.input[-1].content
        answer = f"You asked: {question}"
        return self.create_text_output_item(answer)
```

## 73: How do you deploy an agent?

Log the agent with MLflow, register it in Unity Catalog and then call the agents deploy function from the Databricks agents library with the model name and version. Deployment creates a serving endpoint, a review app for feedback and inference logging. Clients then call the endpoint like any other model.

```python
from databricks import agents

agents.deploy(
    model_name="main.support.support_agent",
    model_version=3,
)
```

## 74: How do you add Unity Catalog functions as agent tools?

Create the function in Unity Catalog, then give the agent a toolkit that lists the functions it may use. The Agent Framework exposes them to the model as tools, and Unity Catalog permissions decide who can run them. Recent guidance also favors managed MCP servers for these functions, so check which approach your version of the docs recommends.

## 75: How do you connect an MCP server to an agent?

Add the MCP server URL as a tool resource in the agent definition. The agent lists the server's tools at startup and calls them when the model asks. Managed MCP servers on Databricks use workspace authentication, while external servers need their own credentials stored as secrets.

## 76: How do you store and load a prompt in the prompt registry?

Register a prompt template with a name, and the registry creates version 1. Load it by name and version inside the application, so the code never contains the prompt text. Changes create a new version, and you move an alias or version pointer to roll out a change.

```python
import mlflow

prompt = mlflow.genai.register_prompt(
    name="main.support.answer_prompt",
    template="Answer the question using only this context: {{context}}. Question: {{question}}",
)

loaded = mlflow.genai.load_prompt("prompts:/main.support.answer_prompt/1")
```

## 77: How do you trace a function with MLflow 3?

Decorate the function with the trace decorator. Each call becomes a span with its inputs, outputs and duration. Nested traced functions form a tree, which shows the whole path of a request.

```python
import mlflow

@mlflow.trace
def retrieve(question: str) -> list[str]:
    return ["Refunds take five business days."]

@mlflow.trace
def answer(question: str) -> str:
    context = retrieve(question)
    return f"Based on the policy: {context[0]}"
```

## 78: How do you capture traces from OpenAI SDK calls automatically?

Turn on the autologging integration for the OpenAI library before you make calls. MLflow then records each request and response as a span, with token usage and latency, without changes to your call sites. Use the integration for the SDK you actually call, because each library has its own autolog function.

## 79: How do you create an evaluation dataset?

Collect questions, expected answers or expected facts, and optionally the retrieved context. You can build the dataset from inference tables, from labels collected in the review app or from a spreadsheet. Keep a held-out split so you test changes on questions you did not tune against.

## 80: How do you run an evaluation with MLflow 3?

Call the GenAI evaluate function with the dataset, a predict function that runs your app, and a list of scorers. MLflow runs each row, applies the scorers and reports the scores along with links to the traces. Compare the results between two versions of the app to decide whether a change is an improvement.

```python
import mlflow
from mlflow.genai.scorers import Correctness, Safety

results = mlflow.genai.evaluate(
    data=eval_dataset,
    predict_fn=my_agent_predict,
    scorers=[Correctness(), Safety()],
)
```

## 81: How do you write a custom scorer?

Write a Python function and decorate it with the scorer decorator. The function receives the inputs, outputs and expectations for one row and returns a value, such as a boolean or a number. Custom scorers suit checks that are easy to code, such as "the answer must include a citation link", and they run faster and cheaper than LLM judges.

## 82: How do you collect human feedback with the review app?

Deploy the agent with the review app enabled, then open the app and rate responses, add labels or write expected answers. The feedback is stored with the trace. Pull those labels into an evaluation dataset so the scores reflect what your reviewers accept.

## 83: How do you register a model in Unity Catalog from MLflow?

Point the MLflow registry at Unity Catalog, then log and register the model with a three-level name. The registry URI tells MLflow to use Unity Catalog instead of the legacy workspace registry.

```python
import mlflow

mlflow.set_registry_uri("databricks-uc")

with mlflow.start_run():
    info = mlflow.pyfunc.log_model(
        artifact_path="model",
        python_model=my_model,
        registered_model_name="main.ml.support_bot",
    )
```

## 84: How do you grant users access to a model in Unity Catalog?

Use the GRANT statement on the registered model, the same way you grant access to a table or function. Grant EXECUTE to the groups that call the endpoint and keep write permissions for the team that deploys. Avoid granting access to individual users, because groups are easier to audit.

```sql
GRANT EXECUTE ON MODEL main.ml.support_bot TO `support-engineers`;
```

## 85: How do you monitor an LLM endpoint in production?

Watch the operational metrics first, such as request rate, error rate, latency and token counts. Add quality checks on a sample of traffic, such as an LLM judge for groundedness or a rule for missing citations. Alert when the error rate or the quality score moves outside an agreed range.

## 86: How do you fine-tune a model on Databricks?

Use Mosaic AI Model Training to run a supervised fine-tuning job on a hosted base model. You provide training data as a Delta table or a file in a Unity Catalog volume, choose the base model and the training settings, and the output is a model you can register and serve. Compare it against the base model on your evaluation set before you deploy.

## 87: How do you run batch scoring with ai_query on a schedule?

Put the ai_query statement in a SQL task of a Lakeflow job, and schedule the job. Write the output to a Delta table and set the job to retry on failure. Use an incremental filter, such as new rows since the last run, to avoid paying to classify the same data twice.

## 88: How do you handle HTTP 429 responses in Node.js?

Retry with exponential backoff and jitter, and honor the retry-after header when it is present. Cap the number of attempts, and surface the error to the user after the last try. Retrying without a delay makes the limit worse for every caller.

```javascript
async function callWithRetry(fn, attempts = 5) {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      if (err.status !== 429 || i === attempts - 1) throw err;
      const delay = 2 ** i * 500 + Math.random() * 250;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

## 89: How do you compare models in the AI Playground?

Open the Playground, pick two models, enter the same prompt and compare the replies side by side. Use it to shortlist models and tune the system prompt. Then run the same prompts through an evaluation set, because a few hand-picked prompts can mislead.

## 90: When should you choose provisioned throughput over pay-per-token?

Choose provisioned throughput when traffic is steady and high, when you need predictable latency, or when you serve a fine-tuned model. Pay-per-token is cheaper for low or unpredictable traffic. Compare the two costs at your real token volume, and include the idle time of reserved capacity.

## 91: How do you estimate the cost of a workload?

Multiply the expected number of requests by the average input and output tokens per request, then apply the per-token price of the model. For provisioned throughput, estimate the throughput units you need from peak tokens per second. Measure real token counts from a pilot, because prompts with retrieved context are often much longer than expected.

## 92: How do you reduce latency of LLM calls?

Use streaming so users see the first tokens early, pick a smaller model where quality allows, shorten the prompt and cap max tokens. Run independent retrieval and tool calls in parallel, and keep endpoints warm for latency-sensitive paths. Measure time to first token and total time separately, because they respond to different fixes.

## 93: How do you reduce token usage?

Keep system prompts short, send only the chunks that matter and trim the conversation history. Ask for concise output and set a sensible max tokens limit. Structured output with a short schema is often cheaper than free text when the consumer is code.

## 94: How do you store API keys for external models?

Store the key in a Databricks secret scope, reference it from the external model configuration and never put it in notebooks or code. Restrict who can read the scope with secret ACLs. Rotate the key by updating the secret, which avoids redeploying the endpoint.

## 95: How do you detect and mask PII in prompts?

Turn on the PII guardrail in AI Gateway for the endpoint, or run a detection step before the model call in your agent. Mask or replace detected values before they are logged or sent to a third-party provider. Check inference tables afterward to confirm that masking worked.

## 96: How do you roll back a serving endpoint?

Serving endpoints keep a history of configuration changes. To roll back, point the endpoint at the previous model version or the previous configuration. Test the rollback in a staging endpoint first, and keep the version number of each release in your deployment notes.

## 97: How do you test an agent locally before deployment?

Call the agent's predict method with a sample request in a notebook or a local Python process. Check the output format and any tool calls. Then log the agent to MLflow with a sample input and run the evaluation before you deploy, so the same checks run on the packaged version.

## 98: How do you call a deployed agent endpoint from a Node.js app?

Call the endpoint's invocations path with a bearer token, the same way you call a model endpoint. Send the conversation as input messages and read the response output. Handle streaming if the agent streams its answer, and keep the token on the server, not in the browser.

```javascript
const res = await fetch(
  `${process.env.DATABRICKS_HOST}/serving-endpoints/support-agent/invocations`,
  {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.DATABRICKS_TOKEN}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      input: [{ role: "user", content: "Where is my order?" }],
    }),
  },
);

console.log(await res.json());
```

## 99: How do you handle a prompt that exceeds the context window?

Measure the token count before the call and trim the least useful content first, such as old conversation turns or low-ranked chunks. Summarize older turns instead of dropping them when the history matters. Reject or split very large inputs with a clear message rather than letting the request fail at the provider.

## 100: How do you make LLM output testable?

Use temperature 0 for deterministic tasks, return structured output that code can check, and write scorers for the rules that must always hold. Save prompts in the registry with versions, and compare outputs across versions with a fixed evaluation set. Testable output turns a vague quality problem into a set of measurable checks.

# Advanced Questions (101-150)

## 101: How does provisioned throughput sizing work?

Provisioned throughput is sized in throughput units, and each unit gives a fixed amount of tokens per second for a given model. To size an endpoint, measure your peak input and output tokens per second, add headroom for bursts, and load test to confirm the p95 latency at that rate. Undersizing causes queueing and timeouts, and oversizing wastes reserved capacity, so load tests matter more than estimates.

## 102: How do scale to zero and autoscaling affect latency?

When an endpoint scales to zero, the first request must wait for compute and model loading, which can take minutes for large models. Autoscaling adds capacity as concurrency rises, but new capacity takes time to become ready, so a sudden spike still queues requests. For latency-sensitive production paths, keep a minimum capacity and set alerts on queue time.

## 103: How does batching affect latency and throughput in LLM serving?

Inference servers batch requests together on the GPU, which raises total throughput but can increase the time each request waits. Time to first token is mostly driven by prompt length and queueing, while time per output token depends on the batch size and model. Tune concurrency with a load test that reports both numbers, because a setting that improves cost can hurt the user experience.

## 104: How would you design multi-team access and rate limits for a shared gateway?

Give each team its own group and endpoint or its own endpoint tag, and set rate limits per group so one team cannot starve the others. Track usage per group with tags and system tables, and set budgets or alerts. Keep a shared default for unknown callers, and review limits when a team's traffic changes.

## 105: How do guardrails interact with streaming responses?

Output guardrails need the full text to judge it, so a streamed reply may be checked only after part of it has reached the user. Depending on the configuration, the endpoint can buffer output, which adds latency, or it can stop the stream part way. Check the supported combinations in the docs, and design the UI for a stream that may end with a block message.

## 106: How do you design fallbacks across providers?

Put the backup model on a different failure domain, such as a different provider or region, so one outage does not hit both. Decide which errors trigger a fallback, such as timeouts and 5xx responses, and which should not, such as invalid requests. Test the answer quality of the backup, because the prompts may behave differently, and log every fallback so you see the rate of degraded service.

## 107: How do you design a chunking strategy and evaluate it?

Treat chunking as a hypothesis to test. Compare fixed-size chunks with overlap, chunks split on headings, and chunks that keep parent sections for context. Score each strategy with retrieval recall on a labeled question set, and then score answer quality end to end. Pick the strategy that wins on both, and keep the labeled set so future changes are checked the same way.

## 108: How does hybrid search merge keyword and vector results?

Each retriever returns its own ranked list, and reciprocal rank fusion combines them by rank rather than by raw score. A document that ranks high in either list gets a good fused score, and one that ranks high in both rises to the top. Because RRF uses ranks, it does not need the keyword and vector scores to share a scale, which is why it works well for mixed retrievers.

## 109: How does a Delta Sync index stay in sync, and what causes lag?

The index reads changes from the source Delta table and recomputes embeddings for new or updated rows. Lag comes from the sync mode, the size of the change, the embedding throughput and the endpoint's capacity. Deleted rows must also propagate, so check that deletes are reflected in the index, especially when you rely on it for access control.

## 110: How do you switch to a new embedding model?

You cannot change the embedding model of an existing index in place. Create a new index with the new model on a new table or with a new name, backfill it, evaluate it against the old index on the labeled questions, and then switch the application to the new index. Keep the old index until the switch is confirmed, so you can roll back.

## 111: How do you enforce access control in a RAG system?

Do not rely on the prompt to hide data. Filter retrieval by the caller's permissions, either with metadata filters built from the caller's groups or with row-level security applied to the source tables. The model should only ever see chunks the caller may read, because anything in the prompt can appear in the answer.

## 112: How do you defend a RAG agent against prompt injection?

Treat retrieved documents and tool outputs as untrusted data, and say so in the system prompt. Limit what tools the agent can call and what they can do, and require approval for write actions. Filter or flag instructions found in retrieved text, and test the agent with known injection attacks as part of its evaluation suite.

## 113: How do you design an agent loop with safe limits?

Cap the number of model and tool calls per request, set a timeout for each tool and keep a clear stop condition. Log each step as a trace span, so you can see loops. Return a partial answer with an explanation when a limit is hit, instead of letting the loop run until the bill arrives.

## 114: How do you evaluate an agent end to end?

Score the final answer for correctness, relevance and safety, and also score the trajectory, meaning the tools called, their arguments and the order. A correct answer reached by the wrong tool path can break later, so both matter. Use traces to find the step where a failure starts, and turn each failure into a new test case.

## 115: How do you keep a golden dataset up to date?

Add a new example each time a real user question fails or a reviewer corrects an answer. Remove or update examples when the source documents or business rules change. Track which examples are used for tuning and which are held out, so the score stays honest.

## 116: How do you calibrate an LLM judge?

Have human reviewers label a sample of outputs, then compare the judge's scores with those labels and measure agreement. Tune the judge prompt and rubric until agreement is high enough for the decision the score supports. Recheck the calibration after you change the judge model, because a new judge can shift scores without any change in the app.

## 117: How do you compare two prompt versions safely?

Run both versions over the same evaluation set and compare the scores per criterion, not just the average. Look at the cases that changed from pass to fail, because a higher average can hide regressions. For live traffic, route a small share of requests to the new version and watch the quality and error metrics before you roll it out.

## 118: How do you decide between long context and RAG?

Long context is simple, because you put the whole document in the prompt, but cost and latency grow with every call, and the model can miss details in the middle. RAG scales to large corpora and cuts input tokens, but retrieval can miss the right chunk. Measure both on your labeled questions and compare quality, cost and latency before you choose.

## 119: How does LoRA fine-tuning work, and what does it cost?

LoRA trains small low-rank adapter matrices on top of frozen base weights, so it needs much less memory and compute than full fine-tuning. The adapters are small files that you can serve on top of the base model. Cost depends on the training data size, the number of epochs and the base model size, and serving a fine-tuned model may need provisioned throughput.

## 120: How do you serve a fine-tuned model?

Register the fine-tuned model in Unity Catalog with its base model lineage, then deploy it to a provisioned throughput endpoint if the architecture is supported. Check that the base model and the fine-tune are both allowed on the same billing mode. Evaluate it against the base model on your set before you send traffic.

## 121: How do you audit who accessed a model or endpoint?

Use the audit system tables to query access and management events on models, endpoints and functions. Combine them with inference tables for request-level detail. Make sure the audit records are retained for as long as your compliance rules require, and restrict who can read them.

## 122: How do you protect personal data in inference logs?

Decide before enabling inference tables whether they may contain personal data. Restrict table access to the people who need it, mask fields in an access-controlled view, and set a retention policy. If the logs must not hold raw personal data, apply PII guardrails or masking before the request is logged.

## 123: How do you handle regional and data residency constraints?

Check which models are available in the region of your workspace, because hosted models differ by region. Keep data in the region your rules require, and check whether external providers store or process data outside it. Document the data flow, and choose a model or deployment that meets the constraint even when it costs more.

## 124: How do you route requests to cheaper models?

Use a small, cheap model for easy steps such as classification, routing or extraction, and send only hard requests to a larger model. Decide the route with a rule or a small classifier, and measure quality on each route. The route should fail safe, so a wrong decision sends the request to the stronger model, not the weaker one.

## 125: How do you estimate the cost of embedding a large corpus?

Count the tokens in the corpus after chunking, multiply by the embedding price per token and add the cost of re-embedding after each change. Managed embeddings in Delta Sync indexes charge for the embedding work, so incremental updates keep the cost low. Estimate the cost for a full rebuild too, because you will need it when you change models.

## 126: How do you load test an LLM endpoint?

Write a load script that replays realistic prompts at a set rate, with a realistic mix of input and output lengths. Record time to first token, total latency, tokens per second and error rate at each rate step. Find the rate where p95 latency or the error rate crosses your target, and size capacity with a margin below that point.

## 127: How do you measure time to first token?

Time the gap between sending the request and receiving the first streamed chunk. Record it per request and report percentiles, not averages. It tells you how long users wait before they see anything, which matters more than total time for chat interfaces.

## 128: How does tool calling work at the wire level?

The request lists the tools with names, descriptions and JSON schemas. The model replies with a tool call that holds the function name and arguments as JSON, and the finish reason indicates a tool call. The application runs the function and adds a tool message with the same call id, then sends the conversation again. Malformed arguments are common, so parse them defensively.

## 129: How do you handle failed structured output?

Validate every reply against the schema in code. When validation fails, send the error back to the model once and ask for a corrected reply, and cap the number of retries. If it still fails, return a safe fallback or route the item to a review queue, rather than passing broken data downstream.

## 130: How do you make LLM results reproducible?

Pin the model version, use temperature 0, and fix the prompt version in the registry. Record the inputs, the retrieved chunks and the output in traces, so you can replay a case. Note that even at temperature 0, providers do not guarantee identical output, so design checks that tolerate small wording changes.

## 131: How do you debug a slow RAG pipeline with traces?

Open the trace and read the span durations. The slow step might be the embedding call, the vector query, a large context that makes the generation slow, or a retry. Add spans around each step if they are missing, and compare the slow traces with fast ones to find the difference.

## 132: How does MLflow store traces and how do you query them?

Traces are stored as spans with attributes, inputs, outputs and status, and they can be stored in an MLflow experiment or in Delta tables for analysis. You can search traces by time, status, tags or attributes. Storing them in tables lets you run SQL over latency and token use across many requests.

## 133: How do you run LLM evaluation in CI?

Keep a fixed evaluation set in the repository or a Delta table, and run the evaluation on every pull request that changes a prompt, a model or a retrieval setting. Compare the scores with the main branch and fail the build when a key metric drops by more than the agreed margin. Keep the run small enough to finish in minutes, and run the full set nightly.

## 134: How would you design an agent with human approval for risky actions?

Classify each tool as read-only or write, and let the agent run read-only tools freely. Pause write actions, such as sending a refund, and ask a person to approve the exact arguments. Log the approval with the trace, and keep the approval outside the model, so the model cannot approve its own action.

## 135: How do you keep an index correct when source documents change?

Use a Delta Sync index on the source table so updates and deletes flow through automatically. Remove the old chunks of a changed document, which requires a stable document id, and re-chunk the changed document. Check periodically that the index row count matches the source, because a missed delete leaves stale answers.

## 136: Scenario: design a support bot over two million internal documents that contain personal data

Start with access control, because documents may be restricted by team. Parse and chunk the documents with metadata for owner, team and sensitivity, and index them with a Delta Sync index. At query time, filter by the caller's groups, retrieve with hybrid search and generate with a guarded endpoint. Log requests in a governed table with restricted access, and evaluate answers with a labeled set before launch.

## 137: Scenario: classify 100 million support messages with ai_query cheaply

Start with a sample of 10,000 messages and a small labeled set to pick the cheapest model that meets the accuracy target. Run the job as a batch in SQL over a Delta table, process only new rows each night and write the labels to a table. Use provisioned throughput if the volume is steady, and track cost per thousand messages to see the trend.

## 138: Scenario: an endpoint returns many 429 errors at peak hours

First check whether the errors come from your endpoint's rate limit or from provider throughput, using the gateway logs and the error body. If the limit is too low for the peak, raise it or split traffic across endpoints. If the callers burst, add client-side queuing with backoff, and smooth the load in the job that triggers the burst.

## 139: Scenario: an agent keeps calling the wrong tool

Open the traces of failing requests and check the tool descriptions the model saw. Vague or overlapping descriptions are the usual cause, so rewrite them to say when to use each tool and when not to. Add examples to the system prompt, reduce the number of tools if possible, and add evaluation cases for the wrong choice.

## 140: Scenario: answers are fluent but not supported by the documents

Check whether retrieval returns the right chunks, because a model with the wrong context will invent details. If retrieval is right, tighten the prompt to answer only from the context and to cite sources, and add a groundedness judge to the evaluation. Require citations in the output and reject answers whose citations do not match the retrieved chunks.

## 141: How do external model credentials and network egress work?

The Databricks endpoint calls the provider on your behalf, so the provider key lives in a secret scope that only the endpoint can read. Traffic leaves the workspace to the provider's API, so check the network policy and the provider's data retention terms. Document which data leaves the platform, and restrict the models that sensitive workloads may call.

## 142: How do you limit what an agent can do for a specific user?

Use the user's own identity, not a shared service account, for tool calls that read or change data. Unity Catalog permissions then apply to the user's requests, so the agent cannot see more than the user can. Scope tokens to the minimum needed, and log every tool call with the user identity.

## 143: How do you handle model retirement and migration?

Track the retirement dates of every model you use, which the provider publishes in advance. Build an evaluation set for the replacement, run it side by side with the current model, and check prompts for behavior changes. Switch the endpoint or the alias in a controlled rollout, and keep the old version available until the new one is proven.

## 144: How do you attribute LLM cost to teams and products?

Tag every endpoint, job and request with the team and product, and use usage tracking or the billing system tables to group cost by those tags. Review the cost per successful task, not just per call, because a cheap model that needs retries can cost more overall. Share the reports with each team's budget owner.

## 145: How do you make a batch LLM job idempotent and restartable?

Write results to a table keyed by row id, and process only rows that do not yet have a result. Use a merge rather than an append, so a retry does not create duplicates. Record the model version and prompt version with each result, so a partial rerun does not mix outputs from two configurations.

## 146: How do you test guardrails and safety controls?

Build a red team set of attacks, such as jailbreaks, prompt injections, requests for personal data and off-topic abuse. Run it against the endpoint and measure the block rate and the false positive rate on normal questions. Repeat the test after each guardrail or model change, because blocking too much makes the product unusable.

## 147: How do Agent Bricks and a custom agent built with the Agent Framework differ?

Agent Bricks gives you a guided path, with generated evaluation benchmarks and an optimized agent for common tasks, so you get a working result quickly. A custom agent gives you full control over the code, tools and retrieval logic, and it suits complex workflows or unusual requirements. Many teams start with Agent Bricks to set a baseline and move to a custom agent when they need more control.

## 148: How does the ResponsesAgent interface differ from chat completions?

Chat completions works with a list of messages and returns one assistant message, and the caller manages tools and history. ResponsesAgent is the Databricks agent interface for multi-step agents, which can return several output items, including tool calls and intermediate steps. It lets MLflow trace and evaluate the agent as one unit, and it is the format the agent deployment expects.

## 149: How do you handle very long multi-turn conversations in an agent?

Keep the system prompt and the latest turns in full, and summarize older turns into a short memory. Store the full history in a table so the summary can be rebuilt, and retrieve earlier facts with search when they are needed. Test long conversations in the evaluation set, because quality often falls after many turns.

## 150: How do you choose a hosted model for a production workload?

Define the task, the latency target, the budget and the data rules first. Shortlist models that meet the rules and test them on a labeled evaluation set with the real prompts and retrieved context. Compare quality, p95 latency and cost per successful answer, and plan for retirement by keeping a second model ready. Re-run the comparison when the provider releases a new version.
