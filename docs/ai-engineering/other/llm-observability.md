# LLM Observability (Langfuse, LangSmith, Helicone) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers on LLM observability: 50 easy, 50 moderate and 50 advanced. Code examples are in JavaScript and Node.js. The Langfuse answers follow the OpenTelemetry-based JS/TS SDK (`@langfuse/tracing` and `@langfuse/otel`), the LangSmith answers follow the `langsmith` npm package, and the Helicone answers follow its OpenAI proxy. Where it applies, the answers use the OpenTelemetry GenAI semantic conventions, which are still marked as experimental.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is LLM observability?](#1-what-is-llm-observability)
- [2: How is LLM observability different from normal application monitoring?](#2-how-is-llm-observability-different-from-normal-application-monitoring)
- [3: What do Langfuse, LangSmith, and Helicone each do?](#3-what-do-langfuse-langsmith-and-helicone-each-do)
- [4: What is a trace?](#4-what-is-a-trace)
- [5: What is a span?](#5-what-is-a-span)
- [6: What is a generation in Langfuse?](#6-what-is-a-generation-in-langfuse)
- [7: What is a session in LLM tracing?](#7-what-is-a-session-in-llm-tracing)
- [8: Why should you attach a user ID to your traces?](#8-why-should-you-attach-a-user-id-to-your-traces)
- [9: What data is usually captured for one LLM call?](#9-what-data-is-usually-captured-for-one-llm-call)
- [10: Why do you track token usage?](#10-why-do-you-track-token-usage)
- [11: How do you calculate the cost of a call?](#11-how-do-you-calculate-the-cost-of-a-call)
- [12: What does latency mean for an LLM call?](#12-what-does-latency-mean-for-an-llm-call)
- [13: What is time to first token?](#13-what-is-time-to-first-token)
- [14: What is a prompt version?](#14-what-is-a-prompt-version)
- [15: What is a score in LLM observability?](#15-what-is-a-score-in-llm-observability)
- [16: How do you collect user feedback for a trace?](#16-how-do-you-collect-user-feedback-for-a-trace)
- [17: What does self-hosting Langfuse mean?](#17-what-does-self-hosting-langfuse-mean)
- [18: What is the main trade-off between cloud and self-hosted observability?](#18-what-is-the-main-trade-off-between-cloud-and-self-hosted-observability)
- [19: How do you install the Langfuse JS SDK for tracing?](#19-how-do-you-install-the-langfuse-js-sdk-for-tracing)
- [20: Which environment variables does Langfuse read?](#20-which-environment-variables-does-langfuse-read)
- [21: How do you install the LangSmith JS package?](#21-how-do-you-install-the-langsmith-js-package)
- [22: Which environment variables turn on LangSmith tracing?](#22-which-environment-variables-turn-on-langsmith-tracing)
- [23: How do you send OpenAI calls through Helicone?](#23-how-do-you-send-openai-calls-through-helicone)
- [24: What is proxy-based observability?](#24-what-is-proxy-based-observability)
- [25: What is an SDK-based observability approach?](#25-what-is-an-sdk-based-observability-approach)
- [26: What does the traceable function do in LangSmith?](#26-what-does-the-traceable-function-do-in-langsmith)
- [27: What does wrapOpenAI do in LangSmith?](#27-what-does-wrapopenai-do-in-langsmith)
- [28: What is captured as the input and output of a span?](#28-what-is-captured-as-the-input-and-output-of-a-span)
- [29: What are tags and metadata, and how do they differ?](#29-what-are-tags-and-metadata-and-how-do-they-differ)
- [30: What is an error span?](#30-what-is-an-error-span)
- [31: What is a dashboard in an observability platform?](#31-what-is-a-dashboard-in-an-observability-platform)
- [32: Why does the model name matter in observability data?](#32-why-does-the-model-name-matter-in-observability-data)
- [33: What is a retrieval span in a RAG app?](#33-what-is-a-retrieval-span-in-a-rag-app)
- [34: What is a tool call span?](#34-what-is-a-tool-call-span)
- [35: What is sampling in tracing?](#35-what-is-sampling-in-tracing)
- [36: Why is redaction important for LLM traces?](#36-why-is-redaction-important-for-llm-traces)
- [37: What is a trace ID?](#37-what-is-a-trace-id)
- [38: Why should you flush traces before a serverless function exits?](#38-why-should-you-flush-traces-before-a-serverless-function-exits)
- [39: What is batching in a tracing SDK?](#39-what-is-batching-in-a-tracing-sdk)
- [40: What is OpenTelemetry?](#40-what-is-opentelemetry)
- [41: Why would you use OpenTelemetry for LLM tracing?](#41-why-would-you-use-opentelemetry-for-llm-tracing)
- [42: What is the Langfuse observe function?](#42-what-is-the-langfuse-observe-function)
- [43: What is a Helicone custom property?](#43-what-is-a-helicone-custom-property)
- [44: How do you tag a Helicone request with a user?](#44-how-do-you-tag-a-helicone-request-with-a-user)
- [45: How do you turn on response caching in Helicone?](#45-how-do-you-turn-on-response-caching-in-helicone)
- [46: What is the difference between observability and evaluation?](#46-what-is-the-difference-between-observability-and-evaluation)
- [47: What is an LLM gateway?](#47-what-is-an-llm-gateway)
- [48: Where do trace and span IDs come from?](#48-where-do-trace-and-span-ids-come-from)
- [49: What is an observation in Langfuse?](#49-what-is-an-observation-in-langfuse)
- [50: What is one common mistake when starting with LLM tracing?](#50-what-is-one-common-mistake-when-starting-with-llm-tracing)

### Moderate Questions (51-100)

- [51: How do you set up Langfuse tracing in a Node.js app?](#51-how-do-you-set-up-langfuse-tracing-in-a-nodejs-app)
- [52: How do you trace a function with the Langfuse observe wrapper?](#52-how-do-you-trace-a-function-with-the-langfuse-observe-wrapper)
- [53: How do you create a manual span with startActiveObservation?](#53-how-do-you-create-a-manual-span-with-startactiveobservation)
- [54: What is the difference between startObservation and startActiveObservation?](#54-what-is-the-difference-between-startobservation-and-startactiveobservation)
- [55: How do you record an LLM call as a generation with token usage?](#55-how-do-you-record-an-llm-call-as-a-generation-with-token-usage)
- [56: How do you flush Langfuse spans in a serverless handler?](#56-how-do-you-flush-langfuse-spans-in-a-serverless-handler)
- [57: How do you wrap an OpenAI client with LangSmith?](#57-how-do-you-wrap-an-openai-client-with-langsmith)
- [58: How do you nest LangSmith runs inside each other?](#58-how-do-you-nest-langsmith-runs-inside-each-other)
- [59: How do you add per-call metadata in LangSmith?](#59-how-do-you-add-per-call-metadata-in-langsmith)
- [60: How do you group LangSmith traces into a conversation?](#60-how-do-you-group-langsmith-traces-into-a-conversation)
- [61: How do you use Helicone with a provider other than OpenAI?](#61-how-do-you-use-helicone-with-a-provider-other-than-openai)
- [62: How do you filter Helicone dashboards by team or environment?](#62-how-do-you-filter-helicone-dashboards-by-team-or-environment)
- [63: How do you handle streaming responses in tracing?](#63-how-do-you-handle-streaming-responses-in-tracing)
- [64: How do you get token usage from an OpenAI stream?](#64-how-do-you-get-token-usage-from-an-openai-stream)
- [65: How do you model a RAG pipeline as a trace?](#65-how-do-you-model-a-rag-pipeline-as-a-trace)
- [66: How do you trace an agent loop?](#66-how-do-you-trace-an-agent-loop)
- [67: How do you mask sensitive data before sending it to a platform?](#67-how-do-you-mask-sensitive-data-before-sending-it-to-a-platform)
- [68: How do you link a prompt version to a trace?](#68-how-do-you-link-a-prompt-version-to-a-trace)
- [69: How do you send a user feedback score to Langfuse?](#69-how-do-you-send-a-user-feedback-score-to-langfuse)
- [70: How do you attribute cost to a feature in a dashboard?](#70-how-do-you-attribute-cost-to-a-feature-in-a-dashboard)
- [71: What alerts are useful for an LLM app?](#71-what-alerts-are-useful-for-an-llm-app)
- [72: How do you debug a bad answer with traces?](#72-how-do-you-debug-a-bad-answer-with-traces)
- [73: How do you compare two models with observability data?](#73-how-do-you-compare-two-models-with-observability-data)
- [74: How do Helicone retries and rate limits help?](#74-how-do-helicone-retries-and-rate-limits-help)
- [75: How do you limit the size of data stored in a trace?](#75-how-do-you-limit-the-size-of-data-stored-in-a-trace)
- [76: How do you record an error in a Langfuse span?](#76-how-do-you-record-an-error-in-a-langfuse-span)
- [77: How do you propagate trace context across services?](#77-how-do-you-propagate-trace-context-across-services)
- [78: How do you record GenAI attributes with plain OpenTelemetry?](#78-how-do-you-record-genai-attributes-with-plain-opentelemetry)
- [79: What is OpenLLMetry?](#79-what-is-openllmetry)
- [80: How do you choose between Langfuse, LangSmith, and Helicone?](#80-how-do-you-choose-between-langfuse-langsmith-and-helicone)
- [81: What should you check before you pick a tracing vendor?](#81-what-should-you-check-before-you-pick-a-tracing-vendor)
- [82: How do you test code that emits spans?](#82-how-do-you-test-code-that-emits-spans)
- [83: How do you turn off tracing in local development?](#83-how-do-you-turn-off-tracing-in-local-development)
- [84: How do you debug the tracing setup itself?](#84-how-do-you-debug-the-tracing-setup-itself)
- [85: How do you mark spans with a release version?](#85-how-do-you-mark-spans-with-a-release-version)
- [86: How do you use production traces to build an evaluation dataset?](#86-how-do-you-use-production-traces-to-build-an-evaluation-dataset)
- [87: What is an annotation queue?](#87-what-is-an-annotation-queue)
- [88: How do you sample traces in a Node.js app?](#88-how-do-you-sample-traces-in-a-nodejs-app)
- [89: How do you handle retries in traces?](#89-how-do-you-handle-retries-in-traces)
- [90: How do you record the provider's own request ID?](#90-how-do-you-record-the-providers-own-request-id)
- [91: What is the purpose of tags in LangSmith?](#91-what-is-the-purpose-of-tags-in-langsmith)
- [92: How do you monitor cache hit rate in Helicone?](#92-how-do-you-monitor-cache-hit-rate-in-helicone)
- [93: How do you keep observability overhead low?](#93-how-do-you-keep-observability-overhead-low)
- [94: How do you record a long chain of prompts as a single trace?](#94-how-do-you-record-a-long-chain-of-prompts-as-a-single-trace)
- [95: What is a session ID used for in Helicone?](#95-what-is-a-session-id-used-for-in-helicone)
- [96: How do you handle personal data in user IDs?](#96-how-do-you-handle-personal-data-in-user-ids)
- [97: How do you deal with multiple environments in one project?](#97-how-do-you-deal-with-multiple-environments-in-one-project)
- [98: How do you check that a prompt change did not break quality?](#98-how-do-you-check-that-a-prompt-change-did-not-break-quality)
- [99: What should a trace include for an agent that calls tools?](#99-what-should-a-trace-include-for-an-agent-that-calls-tools)
- [100: What is one way to keep observability costs under control?](#100-what-is-one-way-to-keep-observability-costs-under-control)

### Advanced Questions (101-150)

- [101: How is an OpenTelemetry tracing SDK structured internally?](#101-how-is-an-opentelemetry-tracing-sdk-structured-internally)
- [102: What happens when the export queue is full?](#102-what-happens-when-the-export-queue-is-full)
- [103: What is tail-based sampling and when do you use it?](#103-what-is-tail-based-sampling-and-when-do-you-use-it)
- [104: What are the risks of proxy-based observability at scale?](#104-what-are-the-risks-of-proxy-based-observability-at-scale)
- [105: How do you attribute cost in a multi-tenant SaaS app?](#105-how-do-you-attribute-cost-in-a-multi-tenant-saas-app)
- [106: What are the common pitfalls in token accounting?](#106-what-are-the-common-pitfalls-in-token-accounting)
- [107: What happens to usage data when a stream is cancelled?](#107-what-happens-to-usage-data-when-a-stream-is-cancelled)
- [108: How do you handle changing model prices?](#108-how-do-you-handle-changing-model-prices)
- [109: How do you correlate traces with logs and metrics?](#109-how-do-you-correlate-traces-with-logs-and-metrics)
- [110: How do you carry trace context into a background queue?](#110-how-do-you-carry-trace-context-into-a-background-queue)
- [111: How do you design a PII redaction step that works at scale?](#111-how-do-you-design-a-pii-redaction-step-that-works-at-scale)
- [112: How do you handle deletion requests for traces?](#112-how-do-you-handle-deletion-requests-for-traces)
- [113: What does it take to self-host Langfuse at high volume?](#113-what-does-it-take-to-self-host-langfuse-at-high-volume)
- [114: What are the security risks in observability data?](#114-what-are-the-security-risks-in-observability-data)
- [115: How do you protect the Helicone key?](#115-how-do-you-protect-the-helicone-key)
- [116: How do you make scores idempotent?](#116-how-do-you-make-scores-idempotent)
- [117: How do you run online evaluations on production traces?](#117-how-do-you-run-online-evaluations-on-production-traces)
- [118: What does LLM-as-judge cost in production?](#118-what-does-llm-as-judge-cost-in-production)
- [119: How do you evolve the trace schema without breaking dashboards?](#119-how-do-you-evolve-the-trace-schema-without-breaking-dashboards)
- [120: How do you visualize a multi-agent trace?](#120-how-do-you-visualize-a-multi-agent-trace)
- [121: How do you debug nondeterministic outputs?](#121-how-do-you-debug-nondeterministic-outputs)
- [122: What signals in traces can point to prompt injection?](#122-what-signals-in-traces-can-point-to-prompt-injection)
- [123: How do you set a latency budget for an LLM feature?](#123-how-do-you-set-a-latency-budget-for-an-llm-feature)
- [124: How do you handle very large context windows in traces?](#124-how-do-you-handle-very-large-context-windows-in-traces)
- [125: How do you add observability for a provider fallback?](#125-how-do-you-add-observability-for-a-provider-fallback)
- [126: How does the OpenTelemetry GenAI convention name the provider attribute?](#126-how-does-the-opentelemetry-genai-convention-name-the-provider-attribute)
- [127: Why does the OpenTelemetry GenAI spec avoid recording message content by default?](#127-why-does-the-opentelemetry-genai-spec-avoid-recording-message-content-by-default)
- [128: How do you measure time to first token and inter-token latency with spans?](#128-how-do-you-measure-time-to-first-token-and-inter-token-latency-with-spans)
- [129: How do you handle very large payloads such as images or audio?](#129-how-do-you-handle-very-large-payloads-such-as-images-or-audio)
- [130: How do you meet data residency rules for LLM traces?](#130-how-do-you-meet-data-residency-rules-for-llm-traces)
- [131: What are the risks of caching LLM responses based on observability data?](#131-what-are-the-risks-of-caching-llm-responses-based-on-observability-data)
- [132: How do you observe rate limit errors and retries?](#132-how-do-you-observe-rate-limit-errors-and-retries)
- [133: How do you detect input drift in an LLM app?](#133-how-do-you-detect-input-drift-in-an-llm-app)
- [134: How do you define SLOs for an LLM feature?](#134-how-do-you-define-slos-for-an-llm-feature)
- [135: How do you use traces in CI to catch regressions?](#135-how-do-you-use-traces-in-ci-to-catch-regressions)
- [136: How do you investigate a sudden cost spike?](#136-how-do-you-investigate-a-sudden-cost-spike)
- [137: How do you investigate a quality regression after a prompt change?](#137-how-do-you-investigate-a-quality-regression-after-a-prompt-change)
- [138: How do you find intermittent timeouts in an agent loop?](#138-how-do-you-find-intermittent-timeouts-in-an-agent-loop)
- [139: How do you keep tracing reliable in serverless functions with cold starts?](#139-how-do-you-keep-tracing-reliable-in-serverless-functions-with-cold-starts)
- [140: How would you migrate tracing from LangSmith to Langfuse?](#140-how-would-you-migrate-tracing-from-langsmith-to-langfuse)
- [141: How do you send LLM traces to an existing Grafana or Datadog setup?](#141-how-do-you-send-llm-traces-to-an-existing-grafana-or-datadog-setup)
- [142: Which data belongs in traces and which belongs in metrics?](#142-which-data-belongs-in-traces-and-which-belongs-in-metrics)
- [143: How do you trace multimodal inputs?](#143-how-do-you-trace-multimodal-inputs)
- [144: How do you propagate trace context from a browser into the LLM call?](#144-how-do-you-propagate-trace-context-from-a-browser-into-the-llm-call)
- [145: How do you keep sampling decisions consistent across services?](#145-how-do-you-keep-sampling-decisions-consistent-across-services)
- [146: How do clock skew and out-of-order spans affect LLM traces?](#146-how-do-clock-skew-and-out-of-order-spans-affect-llm-traces)
- [147: How do you build a feedback loop from production into datasets?](#147-how-do-you-build-a-feedback-loop-from-production-into-datasets)
- [148: How do you control access to traces in a shared platform?](#148-how-do-you-control-access-to-traces-in-a-shared-platform)
- [149: How do you measure the overhead of tracing itself?](#149-how-do-you-measure-the-overhead-of-tracing-itself)
- [150: How do you avoid lock-in to one observability vendor?](#150-how-do-you-avoid-lock-in-to-one-observability-vendor)

---

# Easy Questions (1-50)

## 1: What is LLM observability?

LLM observability is the practice of recording what an LLM application does while it runs. That includes the prompts sent, the responses received, the latency, the token usage, the cost, the errors, and the steps in between such as retrieval and tool calls. The data is grouped into traces so you can follow one user request from start to finish.

## 2: How is LLM observability different from normal application monitoring?

Normal monitoring mostly watches status codes, CPU, and response times. An LLM call can return HTTP 200 and still give a wrong or unhelpful answer, so you also need to see the prompt, the output, and a quality score. Cost is tied to tokens, not to requests, so you also track token counts per call.

## 3: What do Langfuse, LangSmith, and Helicone each do?

Langfuse is an open source platform for tracing, prompt management, datasets, and evaluations. You can use the cloud service or self-host it. LangSmith is a tracing and evaluation platform from the LangChain team, and it works with plain OpenAI calls too, not only LangChain code. Helicone is mainly a proxy in front of model providers. It logs requests and adds caching, rate limits, and cost dashboards with a change to the base URL.

## 4: What is a trace?

A trace is the full record of one unit of work, such as one user question or one chat turn. It is made of spans that form a tree. The root span is the entry point, and its children are the steps it called.

## 5: What is a span?

A span is one timed step inside a trace. It has a name, a start time, an end time, a parent, and attributes such as the model name or an error message. Retrieval, a database query, and an LLM call can each be a span.

## 6: What is a generation in Langfuse?

A generation is the Langfuse name for an observation that represents one model call. It stores the model name, the input messages, the output, the model parameters, and the token usage. LangSmith uses the name "run" with the type "llm" for the same idea.

## 7: What is a session in LLM tracing?

A session groups several traces that belong to one conversation or one user visit. It lets you read a whole chat as a sequence instead of as separate requests. Langfuse uses a session ID for this, and Helicone uses the `Helicone-Session-Id` header.

## 8: Why should you attach a user ID to your traces?

A user ID lets you answer questions like which users cost the most, which users hit errors, and what one user saw when they reported a bad answer. Without it, you can only look at aggregated numbers. Hash or pseudonymize the ID if your privacy rules require it.

## 9: What data is usually captured for one LLM call?

Most platforms record the model name, the input messages, the output text, the input and output token counts, the latency, the model settings such as temperature, the status, and any error. Some also record the computed cost. Together these let you debug a single answer and also compare many calls.

## 10: Why do you track token usage?

Providers bill by input and output tokens, so token counts are the main driver of cost. Tracking them shows which prompts are long, which features are expensive, and whether a prompt change made calls bigger. Token counts also help you set limits and budgets.

## 11: How do you calculate the cost of a call?

Multiply the input tokens by the model's input price, multiply the output tokens by the output price, and add the two. Observability platforms keep a price table for common models. You need to update the table or override it when a provider changes its prices or when you use a model the platform does not know.

## 12: What does latency mean for an LLM call?

Latency is the time between sending the request and receiving the response. For streamed responses, you also care about time to first token and the total time. Measure each span separately so you can see whether the model, the retrieval step, or your own code is slow.

## 13: What is time to first token?

Time to first token, often shortened to TTFT, is the time until the first piece of a streamed answer arrives. Users notice it most in chat interfaces, because a fast first token makes the app feel responsive even when the full answer takes longer. You measure it by recording the time when the first chunk arrives.

## 14: What is a prompt version?

A prompt version is a saved copy of a prompt template with its own ID or label. When each trace records which prompt version produced it, you can compare quality, cost, and latency before and after a change. Langfuse has built-in prompt management for this.

## 15: What is a score in LLM observability?

A score is a value attached to a trace or an observation that says how good the result was. It can be a number, a boolean, or a category. Scores can come from user feedback, from a human reviewer, or from an automated evaluator.

## 16: How do you collect user feedback for a trace?

Return the trace ID or the observation ID to the client with the answer. When the user clicks thumbs up or thumbs down, send a score request that points to that ID. This links the feedback to the exact prompt and output that caused it.

## 17: What does self-hosting Langfuse mean?

Self-hosting means you run Langfuse on your own servers or cluster instead of using the Langfuse cloud. Your trace data stays inside your network. Recent versions need a database stack such as Postgres and ClickHouse, so plan for that operational work.

## 18: What is the main trade-off between cloud and self-hosted observability?

The cloud service is quick to start and needs no operations work. Self-hosting keeps the data under your control and can help with compliance, but you then run and upgrade the databases and the web app. Pick based on your data rules and how much ops work your team can carry.

## 19: How do you install the Langfuse JS SDK for tracing?

Install the tracing packages and the OpenTelemetry Node SDK. The tracing functions come from `@langfuse/tracing`, and the exporter comes from `@langfuse/otel`.

```bash
npm install @langfuse/tracing @langfuse/otel @opentelemetry/sdk-node
```

## 20: Which environment variables does Langfuse read?

The SDK reads the public key, the secret key, and the base URL of your Langfuse project from the environment. Keep the secret key on the server only.

```bash
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
LANGFUSE_BASE_URL=https://cloud.langfuse.com
```

## 21: How do you install the LangSmith JS package?

Install the `langsmith` package, and install the provider SDK you want to trace. For OpenAI, that is the `openai` package.

```bash
npm install langsmith openai
```

## 22: Which environment variables turn on LangSmith tracing?

Set `LANGSMITH_TRACING` to `true`, set your API key, and optionally set the project name. Without the tracing flag, the SDK does not send runs, even when the wrapper is in place.

```bash
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=lsv2_...
LANGSMITH_PROJECT=my-app
```

## 23: How do you send OpenAI calls through Helicone?

Point the OpenAI client at Helicone's OpenAI proxy URL and add the `Helicone-Auth` header with your Helicone key. Your code then looks the same as before, apart from the client setup.

```js
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://oai.helicone.ai/v1",
  defaultHeaders: {
    "Helicone-Auth": `Bearer ${process.env.HELICONE_API_KEY}`,
  },
});
```

## 24: What is proxy-based observability?

Proxy-based observability puts a server between your app and the model provider. The proxy logs each request and response, so you get data without changing much application code. The trade-off is that every call now passes through another system, so you add a network hop and depend on the proxy being up.

## 25: What is an SDK-based observability approach?

An SDK-based approach runs inside your app. You wrap clients, decorate functions, or create spans in code, and the SDK sends the data to the platform in the background. It gives you more control over the trace shape than a proxy does, but it needs code changes in each place you want to trace.

## 26: What does the traceable function do in LangSmith?

The `traceable` function wraps a normal function so each call creates a run in LangSmith. The run records the inputs, the outputs, the timing, and any error. Nested traceable calls become child runs.

```js
import { traceable } from "langsmith/traceable";

const summarize = traceable(
  async (text) => {
    return text.slice(0, 100);
  },
  { name: "summarize" },
);

await summarize("A long article about queues and retries...");
```

## 27: What does wrapOpenAI do in LangSmith?

The `wrapOpenAI` helper takes an OpenAI client and returns a client that logs every call as an LLM run. Your calls look the same to the rest of the code. The wrapper is imported from `langsmith/wrappers`.

```js
import OpenAI from "openai";
import { wrapOpenAI } from "langsmith/wrappers";

const client = wrapOpenAI(new OpenAI());

const reply = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages: [{ role: "user", content: "Say hello." }],
});
```

## 28: What is captured as the input and output of a span?

The input is the set of arguments or request body that the step received. The output is what the step returned. Platforms store both so you can see exactly what the model was given and what it produced. Large payloads are often truncated, so check the limits of your platform.

## 29: What are tags and metadata, and how do they differ?

Tags are short strings used to filter traces, such as `"beta"` or `"checkout"`. Metadata is a set of key-value pairs with more detail, such as the feature name, the customer plan, or the git commit. Use tags for simple filters and metadata for richer context.

## 30: What is an error span?

An error span is a span that ended because something failed. It records the error message and the status so that you can filter for failures. A failed span inside a trace shows you which step broke and what the parent did next.

## 31: What is a dashboard in an observability platform?

A dashboard shows aggregated charts over many traces. Typical charts show total cost, token use, latency percentiles, and error rate, grouped by model, feature, or user. Dashboards tell you that something changed, and traces tell you why.

## 32: Why does the model name matter in observability data?

The model name determines the price per token, the speed, and the quality you get. Recording the exact model name, including the version or snapshot if the provider gives one, lets you compare results over time. Without it, a silent model upgrade looks like a random quality change.

## 33: What is a retrieval span in a RAG app?

A retrieval span wraps the step that searches for documents, such as a vector database query. It can record the query text, the number of results, the scores, and the document IDs. This makes it possible to tell whether a bad answer came from bad retrieval or from a bad generation.

## 34: What is a tool call span?

A tool call span wraps the execution of a tool that an agent called, such as a search API or a database lookup. It records the tool name, the arguments, and the result. In an agent loop, these spans show how many steps the agent took and where it got stuck.

## 35: What is sampling in tracing?

Sampling means you keep only a fraction of traces to lower storage and cost. The decision can be made at the start of a trace, which is head sampling, or after the trace ends, which is tail sampling. Always keep error traces if you can, because they are the ones you need most.

## 36: Why is redaction important for LLM traces?

Prompts often contain personal data, customer records, or secrets that users typed in. A trace stores those values, so they can leak through the observability platform. Redact or mask sensitive fields in your code before the data is sent.

## 37: What is a trace ID?

A trace ID is a unique identifier for one trace. You can return it to the client, write it into your application logs, or pass it to another service. With it, you can jump from a user report to the exact trace in the platform.

## 38: Why should you flush traces before a serverless function exits?

Tracing SDKs send data in batches in the background. If the process or function ends before the batch is sent, the last spans are lost. Call the flush or shutdown method of the span processor before the handler returns.

## 39: What is batching in a tracing SDK?

Batching means the SDK collects finished spans in a queue and sends them in groups. This avoids one network request per span and keeps the request path fast. The trade-off is that data can arrive a few seconds late, and a crash can lose spans still in the queue.

## 40: What is OpenTelemetry?

OpenTelemetry is an open standard and set of libraries for traces, metrics, and logs. It defines how spans are created, what attributes they carry, and how they are exported over OTLP. Many observability tools accept OpenTelemetry data, which keeps you from being locked to one vendor.

## 41: Why would you use OpenTelemetry for LLM tracing?

OpenTelemetry lets you send LLM traces to Langfuse, Jaeger, Grafana, or Datadog with the same code. It also makes it easy to connect LLM spans to the HTTP and database spans your app already emits. Langfuse's newer JavaScript SDK is built on OpenTelemetry.

## 42: What is the Langfuse observe function?

The `observe` function wraps an existing function and records its inputs, outputs, timing, and errors as an observation. You do not have to change the function body. It is the quickest way to add tracing to functions you already have.

## 43: What is a Helicone custom property?

A Helicone custom property is a header that adds your own label to a request. The header name has the form `Helicone-Property-<Name>`. You can then filter dashboards by that label, such as a feature name or a team.

```js
const client = new OpenAI({
  baseURL: "https://oai.helicone.ai/v1",
  defaultHeaders: {
    "Helicone-Auth": `Bearer ${process.env.HELICONE_API_KEY}`,
    "Helicone-Property-Feature": "support-chat",
  },
});
```

## 44: How do you tag a Helicone request with a user?

Send the `Helicone-User-Id` header with the user's ID for that request. Helicone then groups usage and cost by that user. Use a pseudonymous ID rather than an email address.

## 45: How do you turn on response caching in Helicone?

Send the `Helicone-Cache-Enabled` header set to `true` on the request. Helicone returns a stored answer for an identical request instead of calling the provider again. Cache only requests where the same input should always give the same answer.

## 46: What is the difference between observability and evaluation?

Observability records what happened: the prompt, the output, the tokens, and the time. Evaluation judges whether the output was good, using scores, rubrics, or an automated grader. The two work together, because evaluation needs the data that observability collects.

## 47: What is an LLM gateway?

An LLM gateway is a single endpoint that routes requests to several model providers. It can handle keys, retries, fallbacks, and logging in one place. Helicone offers a gateway, and it also offers the provider-specific proxy described earlier.

## 48: Where do trace and span IDs come from?

The tracing SDK generates them. Spans use IDs from the OpenTelemetry context, and the platform uses them to rebuild the tree. You rarely create them by hand, but you can read them to link logs and traces.

## 49: What is an observation in Langfuse?

An observation is the general Langfuse term for a span, a generation, or an event inside a trace. It has a type, such as span or generation, and it can have children. Langfuse uses this term in its docs and its SDK.

## 50: What is one common mistake when starting with LLM tracing?

A common mistake is to log only the final answer and not the prompt, the model name, or the parameters. Without these, you cannot reproduce a bad answer. Another mistake is to trace nothing about cost, so a price spike goes unnoticed until the bill arrives.

# Moderate Questions (51-100)

## 51: How do you set up Langfuse tracing in a Node.js app?

Create an OpenTelemetry Node SDK with a `LangfuseSpanProcessor` and start it before the rest of your code loads. The processor sends finished spans to Langfuse. Start the SDK once at process startup.

```js
// instrumentation.js
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";

export const langfuseSpanProcessor = new LangfuseSpanProcessor();

const sdk = new NodeSDK({
  spanProcessors: [langfuseSpanProcessor],
});

sdk.start();
```

## 52: How do you trace a function with the Langfuse observe wrapper?

Wrap the function with `observe` and give it a name. Every call then creates an observation with the arguments as input and the return value as output. The wrapper is imported from `@langfuse/tracing`.

```js
import { observe } from "@langfuse/tracing";

const translate = observe(
  async (text, language) => {
    return `${language}: ${text}`;
  },
  { name: "translate" },
);

await translate("Hello", "fr");
```

## 53: How do you create a manual span with startActiveObservation?

Use `startActiveObservation` with a name and a callback. The span is active inside the callback, so any observation you create there becomes its child. The span ends when the callback finishes.

```js
import { startActiveObservation } from "@langfuse/tracing";

await startActiveObservation("answer-question", async (span) => {
  span.update({ input: { question } });
  const answer = await askModel(question);
  span.update({ output: answer });
});
```

## 54: What is the difference between startObservation and startActiveObservation?

`startActiveObservation` takes a callback and ends the span for you, and it makes the span the parent of anything created inside. `startObservation` returns the observation right away, so you must call `end()` yourself. Use the active version for most code, and the manual one when the start and end happen in different places.

## 55: How do you record an LLM call as a generation with token usage?

Start an observation with `asType: "generation"`, send the model name and the input, and then update it with the output and the usage. Call `end()` when the call is done so the timing is correct.

```js
import { startObservation } from "@langfuse/tracing";

const gen = startObservation(
  "chat-call",
  { model: "gpt-4o-mini", input: messages },
  { asType: "generation" },
);

const completion = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages,
});

gen.update({
  output: completion.choices[0].message,
  usageDetails: {
    input: completion.usage.prompt_tokens,
    output: completion.usage.completion_tokens,
  },
});
gen.end();
```

## 56: How do you flush Langfuse spans in a serverless handler?

Call `forceFlush` on the span processor before the handler returns. This sends the queued spans and waits for the request to finish. Without it, the runtime can freeze before the batch is sent.

```js
import { langfuseSpanProcessor } from "./instrumentation.js";

export async function handler(event) {
  try {
    return await runWork(event);
  } finally {
    await langfuseSpanProcessor.forceFlush();
  }
}
```

## 57: How do you wrap an OpenAI client with LangSmith?

Pass the client to `wrapOpenAI`, then use the returned client as normal. Each chat or completion call is logged. The environment variables for tracing must also be set.

```js
import OpenAI from "openai";
import { wrapOpenAI } from "langsmith/wrappers";

const openai = wrapOpenAI(new OpenAI(), {
  project_name: "support-bot",
});
```

## 58: How do you nest LangSmith runs inside each other?

Call a wrapped client or another `traceable` function from inside a `traceable` function. LangSmith records the inner calls as child runs of the outer one. The nesting follows the call stack, so you do not need to pass parent IDs by hand.

```js
import { traceable } from "langsmith/traceable";
import OpenAI from "openai";
import { wrapOpenAI } from "langsmith/wrappers";

const client = wrapOpenAI(new OpenAI());

const answerQuestion = traceable(
  async (question) => {
    const res = await client.chat.completions.create({
      model: "gpt-4o-mini",
      messages: [{ role: "user", content: question }],
    });
    return res.choices[0].message.content;
  },
  { name: "answer-question" },
);
```

## 59: How do you add per-call metadata in LangSmith?

Pass a `langsmithExtra` object as the second argument to a wrapped method. It can carry a name, tags, and metadata for that one call. Use it for values that change per request, such as the user or the feature.

```js
await client.chat.completions.create(
  {
    model: "gpt-4o-mini",
    messages: [{ role: "user", content: "Hi" }],
  },
  {
    langsmithExtra: {
      metadata: { feature: "greeting", plan: "pro" },
    },
  },
);
```

## 60: How do you group LangSmith traces into a conversation?

LangSmith shows multi-turn chats as threads. To group runs, put the same conversation identifier in the metadata of each run, using the key that LangSmith documents for threads. Check the current docs for the exact key before you rely on it, because the name has changed across versions.

## 61: How do you use Helicone with a provider other than OpenAI?

Point the client at the Helicone gateway or proxy host for that provider and set the `Helicone-Target-URL` header to the real provider endpoint. Helicone forwards the request and logs it. The `Helicone-Auth` header still holds your Helicone key.

## 62: How do you filter Helicone dashboards by team or environment?

Send a `Helicone-Property-*` header for each label you need, such as `Helicone-Property-Team` or `Helicone-Property-Environment`. Then use those properties as filters in the dashboard. Keep the number of distinct values small, so the charts stay useful.

## 63: How do you handle streaming responses in tracing?

Start the observation before the request, record the time when the first chunk arrives, and collect the chunks as they come. Update the observation with the full text and the usage after the stream ends. If the provider does not send usage during streaming, ask for it, for example with the `stream_options` setting in OpenAI.

## 64: How do you get token usage from an OpenAI stream?

Set `stream_options` with `include_usage` set to `true`. OpenAI then sends a final chunk that carries the usage numbers. Read that chunk when the stream ends and send the numbers to your observation.

```js
const stream = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages,
  stream: true,
  stream_options: { include_usage: true },
});

let usage = null;
for await (const chunk of stream) {
  if (chunk.usage) usage = chunk.usage;
}
```

## 65: How do you model a RAG pipeline as a trace?

Use one root span for the request, a retrieval span for the search, and a generation for the model call. The retrieval span records the query and the document IDs, and the generation records the prompt that included those documents. This shape makes it easy to see where a wrong answer came from.

## 66: How do you trace an agent loop?

Wrap each model call as a generation and each tool execution as a span, and keep them under one root span for the agent run. Record the step number as metadata. Long loops then show up as many children, and a stuck loop is easy to spot.

## 67: How do you mask sensitive data before sending it to a platform?

Run a redaction function on the input and output before you pass them to the tracing call. Replace emails, phone numbers, and card numbers with placeholders. Pattern matching misses some cases, so combine it with clear rules about what your app is allowed to store.

## 68: How do you link a prompt version to a trace?

When you fetch a prompt from a prompt store, keep the version name or label. Put that value in the metadata of the generation. You can then filter traces by prompt version and compare quality between versions.

## 69: How do you send a user feedback score to Langfuse?

Keep the trace or observation ID from the original request. When feedback arrives, create a score for that ID with a name such as `user-feedback` and a value. The score then appears next to the trace in the Langfuse UI.

## 70: How do you attribute cost to a feature in a dashboard?

Tag every LLM call with a feature name in metadata or in a Helicone property. Group the cost chart by that field. This shows which product feature drives spend, not only which model does.

## 71: What alerts are useful for an LLM app?

Useful alerts include a spike in error rate, a jump in p95 latency, a sudden rise in daily cost, and a drop in average user feedback score. Set the thresholds from a normal week of data, not from a guess. Alerts on cost and error rate catch most incidents early.

## 72: How do you debug a bad answer with traces?

Open the trace for that answer and read it top to bottom. Check the input, the retrieved documents, the prompt that was sent, and the output. Find the first step where the data went wrong, then fix that step and add a test case for it.

## 73: How do you compare two models with observability data?

Run both models on the same set of inputs, tag each run with the model name, and compare cost, latency, and scores. Use a dataset of real or realistic inputs so the comparison is fair. Look at the distribution, not only the average.

## 74: How do Helicone retries and rate limits help?

Helicone can retry a failed request and can apply rate limits per user or per key. The retry setting is controlled with request headers. These features protect your provider quota and make transient errors less visible to users, but they also hide some failures, so keep the logs.

## 75: How do you limit the size of data stored in a trace?

Truncate long prompts and outputs before they reach the tracing call, or store a summary and a link to the full text in your own storage. Keep the fields you need for debugging, such as the model, the first part of the prompt, and the output. Large traces are slow to load and costly to store.

## 76: How do you record an error in a Langfuse span?

Catch the error in the span's callback and record its message, then rethrow it so the caller still sees the failure. The span then shows the error in the UI. Forgetting to rethrow hides real failures from the code above it.

```js
await startActiveObservation("call-model", async (span) => {
  try {
    return await askModel(prompt);
  } catch (err) {
    span.update({ level: "ERROR", statusMessage: err.message });
    throw err;
  }
});
```

## 77: How do you propagate trace context across services?

OpenTelemetry sends trace context in the `traceparent` HTTP header. The SDK injects it on the outgoing request and reads it on the incoming one, so the spans from both services join one trace. Use the OpenTelemetry HTTP instrumentation to do this automatically.

## 78: How do you record GenAI attributes with plain OpenTelemetry?

Create a span with the OpenTelemetry API and set the GenAI attributes on it. The main attributes are the operation name, the provider name, the request model, and the token counts. The names are experimental, so check the current spec before you pin them.

```js
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("support-bot");

await tracer.startActiveSpan("chat gpt-4o-mini", async (span) => {
  span.setAttribute("gen_ai.operation.name", "chat");
  span.setAttribute("gen_ai.provider.name", "openai");
  span.setAttribute("gen_ai.request.model", "gpt-4o-mini");

  const res = await client.chat.completions.create({
    model: "gpt-4o-mini",
    messages,
  });

  span.setAttribute("gen_ai.usage.input_tokens", res.usage.prompt_tokens);
  span.setAttribute("gen_ai.usage.output_tokens", res.usage.completion_tokens);
  span.end();
});
```

## 79: What is OpenLLMetry?

OpenLLMetry is an open source set of OpenTelemetry instrumentation libraries for LLM providers and frameworks, maintained by Traceloop. It adds spans to your existing client code, so the data can go to any OpenTelemetry backend. It is an alternative when you want vendor-neutral instrumentation.

## 80: How do you choose between Langfuse, LangSmith, and Helicone?

Choose Helicone if you want the fastest path to logs, caching, and cost dashboards with one base URL change. Choose LangSmith if your team already uses LangChain or LangGraph, or wants its evaluation tools. Choose Langfuse if you want open source code, self-hosting, and prompt management. Many teams compare the data model, the hosting options, and the price first.

## 81: What should you check before you pick a tracing vendor?

Check where the data is stored, whether you can self-host, how you export data, and how the vendor handles deletion. Also check the price per trace, the retention period, and the SDK support for your language and framework. Make sure you can export your data if you leave.

## 82: How do you test code that emits spans?

Use an in-memory span exporter in tests and check the spans it collects. The `InMemorySpanExporter` from `@opentelemetry/sdk-trace-base` is a common choice. Assert on the names, the parent links, and the attributes.

## 83: How do you turn off tracing in local development?

Use an environment variable to disable the tracing setup, for example by not creating the span processor when the variable is unset. Some teams keep tracing on locally and send it to a separate development project. Choose one approach and document it.

## 84: How do you debug the tracing setup itself?

Add a console span exporter for a short run to see whether spans are created. Then check the keys, the base URL, and the flush call. If nothing shows in the UI, the usual causes are wrong keys, a missing flush, or the SDK started after the code that creates spans.

## 85: How do you mark spans with a release version?

Add the app version or the git commit as a metadata field or a resource attribute on every span. Then filter dashboards by that version. This tells you whether a regression started with a particular release.

## 86: How do you use production traces to build an evaluation dataset?

Filter production traces by a score, a feature, or an error flag. Copy the inputs and, where you have them, the expected outputs into a dataset. Remove personal data first, and keep the sample varied so the dataset is not dominated by one case.

## 87: What is an annotation queue?

An annotation queue is a list of traces that human reviewers label in order. LangSmith and Langfuse both provide them. Reviewers add scores or corrections, and the labeled traces can feed later evaluations.

## 88: How do you sample traces in a Node.js app?

Configure the SDK with a sampler, or make the decision in your own code before you create spans. A common rule is to keep all error traces and a small percentage of normal traces. Document the rule, so analysts know that the counts are sampled.

## 89: How do you handle retries in traces?

Create one span per attempt and add the attempt number as an attribute. The final span shows the result. This makes it easy to see how often the provider fails and how much time the retries cost.

## 90: How do you record the provider's own request ID?

Read the request ID from the provider's response headers or the response body, and store it in the metadata of the generation. Provider support teams can use that ID to find the request on their side. Store it with each call, because it is the only link between your trace and their logs.

## 91: What is the purpose of tags in LangSmith?

Tags in LangSmith are short labels that help you find runs. You can add a tag for the environment, the feature, or the experiment name. Filtering by tag is faster and simpler than searching in metadata.

## 92: How do you monitor cache hit rate in Helicone?

Use the caching dashboard in Helicone, or filter requests by the cache status. A high hit rate saves money, but a sudden drop can mean that the request inputs changed. Compare the rate per feature, because some features will never be cached.

## 93: How do you keep observability overhead low?

Send data asynchronously in batches, keep payloads small, and sample high-volume paths. Avoid synchronous network calls inside the request path. Measure the latency before and after you add tracing, so you know the cost.

## 94: How do you record a long chain of prompts as a single trace?

Use one root span for the whole chain, and make each prompt a child generation. Give each generation a clear name, such as `summarize-section-2`. The tree then shows the order and the cost of each step.

## 95: What is a session ID used for in Helicone?

The `Helicone-Session-Id` header groups requests that belong to one session, such as one chat. Helicone then shows the session as a sequence of requests and sums the cost for it. Use a new ID for each new session.

## 96: How do you handle personal data in user IDs?

Do not put email addresses or names in user ID fields. Use a stable internal ID or a salted hash. This lets you group usage by user without storing personal details in the observability platform.

## 97: How do you deal with multiple environments in one project?

Use separate projects or separate keys for development, staging, and production. Also tag each trace with the environment. This keeps test traffic out of production dashboards and prevents mixed-up costs.

## 98: How do you check that a prompt change did not break quality?

Run the old and new prompt versions on the same dataset with automated scores. Compare the score distribution, the cost, and the latency. Then check a sample of traces by hand before you roll out the change.

## 99: What should a trace include for an agent that calls tools?

A trace should include the user request, each model call with its tool choices, each tool call with its arguments and result, the final answer, and the step count. With these fields, you can see the path the agent took and find the step that wasted time or money.

## 100: What is one way to keep observability costs under control?

Limit what you store per trace, sample routine traffic, and set retention periods. Also review which dashboards nobody uses and remove the spans they depend on. Cost control is easier when you check the storage size each month.

# Advanced Questions (101-150)

## 101: How is an OpenTelemetry tracing SDK structured internally?

A tracer creates spans, and each finished span goes to one or more span processors. A batch span processor queues spans and hands them to an exporter on a timer or when the queue is full. The exporter sends the data to a backend over OTLP or a vendor-specific protocol. Each stage can drop data, so each one needs monitoring.

## 102: What happens when the export queue is full?

The processor drops spans that do not fit, and the app keeps running. This protects the request path but loses data silently. Watch for dropped-span counts, and size the queue for your peak load.

## 103: What is tail-based sampling and when do you use it?

Tail-based sampling decides whether to keep a trace after all its spans have finished. It can keep every error and every slow trace while dropping most normal ones. It runs in a collector, because the decision needs the whole trace in one place, and that adds infrastructure.

## 104: What are the risks of proxy-based observability at scale?

The proxy adds latency to every call and becomes a single point of failure. It also sees all your prompts and keys, which raises the security and compliance bar. Measure the added latency, plan for a fallback path, and check the data handling terms before you send production traffic through it.

## 105: How do you attribute cost in a multi-tenant SaaS app?

Tag each call with the tenant ID and the feature, and compute the cost per tenant from the token counts and the price table. Store the price table version with the cost, so old reports stay correct after a price change. Use the numbers to set per-tenant limits.

## 106: What are the common pitfalls in token accounting?

Providers report cached input tokens, reasoning tokens, and image tokens in separate fields. If you only add the prompt and completion counts, you can under-count or over-count cost. Read the full usage object and price each field at its own rate.

## 107: What happens to usage data when a stream is cancelled?

If the client disconnects, the provider may stop the stream before the usage chunk arrives. The span then has no final token count, so you must either estimate the count or mark it as partial. Record the cancellation as a status, so the dashboard does not mix it with normal calls.

## 108: How do you handle changing model prices?

Keep a dated price table and attach the table version to each cost calculation. When prices change, update the table without rewriting old results. Recompute historical cost only when you need a fair comparison.

## 109: How do you correlate traces with logs and metrics?

Put the trace ID and span ID into each log line, and emit metrics with the same service and feature labels. Then you can move from a metric spike to a trace, and from the trace to the log lines. Use OpenTelemetry's log correlation to automate this.

## 110: How do you carry trace context into a background queue?

Serialize the trace context, for example the `traceparent` value, into the job payload. The worker restores it before it starts its spans. The job then appears as a child of the original request, even though it ran later.

## 111: How do you design a PII redaction step that works at scale?

Run redaction in a stage before export, combine pattern rules with a named-entity model, and test it against labeled samples. Pattern rules are fast but miss names and free-text details, and models are slower but catch more. Track the false negative rate, and keep the stage close to the data source so raw text does not travel further than needed.

## 112: How do you handle deletion requests for traces?

Store the user ID in each trace so you can find the traces, then call the platform's deletion API or use its retention controls. Keep a record that the deletion happened. Check whether backups and exports also need to be purged.

## 113: What does it take to self-host Langfuse at high volume?

You need to plan for the web service, the worker processes, Postgres for transactional data, ClickHouse for trace storage, Redis for queues, and blob storage for large payloads. Each component needs its own sizing, backups, and monitoring. Start with a load test that matches your real trace volume.

## 114: What are the security risks in observability data?

Traces can contain prompts with secrets, customer data, and model outputs that reveal internal logic. Access to the platform is therefore access to sensitive data. Use role-based access, separate projects per team, and short retention for raw payloads.

## 115: How do you protect the Helicone key?

Keep the key on the server, never in browser or mobile code. Anyone with the key can send requests billed to your account and read your logs. Rotate the key if it leaks, and use separate keys for each environment.

## 116: How do you make scores idempotent?

Give each score a stable external ID, built from the trace ID and the score name. If the same feedback is sent twice after a retry, the platform can detect the duplicate. Without this, a retry can double-count user feedback in your reports.

## 117: How do you run online evaluations on production traces?

Select a sample of traces, run an evaluator on them in a background job, and write the scores back to the traces. Keep the sample small enough that the evaluator cost is acceptable. Compare online scores with offline test results to check that the evaluator agrees with humans.

## 118: What does LLM-as-judge cost in production?

Each judged trace costs one or more extra model calls, often on a larger model. That cost can match or exceed the original call. Sample the traffic, use a smaller judge model when it is accurate enough, and cache judge results for identical inputs.

## 119: How do you evolve the trace schema without breaking dashboards?

Add new fields as optional, keep old field names working, and write a migration in the dashboard queries. Version the schema in metadata, so you know which fields a trace has. Remove old fields only after no dashboard or alert reads them.

## 120: How do you visualize a multi-agent trace?

Use the tree view that the platform provides, and group children by agent name. Check the depth and the number of model calls per agent. Look for loops, where the same tool is called with the same input several times.

## 121: How do you debug nondeterministic outputs?

Record the model name and snapshot, the parameters including temperature and seed where supported, the full prompt, and any retrieved context. With all of that stored, you can replay the call. Without it, two runs of the same input can look like different bugs.

## 122: What signals in traces can point to prompt injection?

Look for tool calls with unusual arguments, outputs that contain instructions, and sudden changes in the system behavior for one user. A flagged score from a classifier can also be recorded on the trace. These signals help you investigate, but they do not prove an attack.

## 123: How do you set a latency budget for an LLM feature?

Split the total budget across retrieval, the model call, and post-processing, and set a target for each span. Track the p50, p95, and p99 values per step. When one step grows past its budget, the trace shows which one it was.

## 124: How do you handle very large context windows in traces?

Store a hash of the context and a reference to the stored document, instead of the full text in every trace. Keep the first and last part of the context for debugging. This keeps trace size low while still letting you find the cause of a problem.

## 125: How do you add observability for a provider fallback?

Record the provider that answered, the one that failed, and the reason for the failure as span attributes. Then you can measure how often the fallback runs and whether it changes quality. A fallback that works silently can hide a provider outage for weeks.

## 126: How does the OpenTelemetry GenAI convention name the provider attribute?

The current GenAI attribute is `gen_ai.provider.name`. An earlier draft used `gen_ai.system`, so older instrumentation may still send that name. When you read data from several sources, map both names to one field before you build dashboards.

## 127: Why does the OpenTelemetry GenAI spec avoid recording message content by default?

Prompts and completions can contain personal data and secrets, and storing them everywhere is a privacy risk. The spec treats content as opt-in, so teams decide when to record it. Turn content capture on for debugging environments, and keep it off for production data unless you have a reason and the right controls.

## 128: How do you measure time to first token and inter-token latency with spans?

Record an event on the span when the first chunk arrives, and record the time between later chunks if you need inter-token latency. Use span events or a histogram metric, depending on the volume. Keep the number of events low, because a long answer can produce thousands of chunks.

## 129: How do you handle very large payloads such as images or audio?

Upload the payload to object storage and store only a reference, a size, and a content hash in the trace. This keeps trace size small and lets the platform show the link. Make sure the storage access rules match the trace access rules.

## 130: How do you meet data residency rules for LLM traces?

Choose a platform region or a self-hosted deployment in the required country or region, and send traces only to that endpoint. Check that backups, support access, and subprocessors follow the same rule. Test the setup with a trace from each region you serve.

## 131: What are the risks of caching LLM responses based on observability data?

A cache hit returns the stored answer, so a cache key that ignores user-specific data can leak one user's content to another. Caching also hides changes in model behavior if you do not refresh it. Include the relevant context in the key, set a time to live, and cache only deterministic or low-risk calls.

## 132: How do you observe rate limit errors and retries?

Record each 429 or 503 response as an error span, with the retry-after value if the provider sends one. Count retries per provider and per key. A growing retry count is an early warning that you need more quota or a slower request rate.

## 133: How do you detect input drift in an LLM app?

Embed a sample of inputs over time and compare the clusters or the distribution against a baseline. A shift can mean that users started asking about new topics, which can lower quality. Pair the drift check with quality scores, because drift alone does not prove a problem.

## 134: How do you define SLOs for an LLM feature?

Define an SLO for latency at a percentile, an SLO for availability, and an SLO for quality, measured by a score or a sampled evaluator. Each SLO needs a clear measurement from the trace data and a target agreed with the product team. Review the numbers each week and adjust the targets when the model or the product changes.

## 135: How do you use traces in CI to catch regressions?

Run a fixed dataset through the app in CI, record the traces, and compare scores, token counts, and latency with a stored baseline. Fail the build if a metric passes a threshold. Keep the dataset small enough that the run stays fast, and pin the model version to reduce noise.

## 136: How do you investigate a sudden cost spike?

Start with the cost dashboard and group by model, feature, and user. Look for a jump in input tokens, which often means a longer prompt or a context that grew without limit. Then open a sample of expensive traces to see the cause, and add a cap or a limit to stop the growth.

## 137: How do you investigate a quality regression after a prompt change?

Compare traces from before and after the change, using the prompt version as the split. Look at the scores, the failure categories, and a sample of outputs read by a person. Roll back the prompt if the regression is clear, then fix it in a new version with a test case.

## 138: How do you find intermittent timeouts in an agent loop?

Filter traces by duration and look at the slow ones. Check whether the slow time is in a model call, a tool, or the gap between spans. Gaps often mean a blocking call in your own code, which the spans do not show until you add a span around it.

## 139: How do you keep tracing reliable in serverless functions with cold starts?

Initialize the SDK once per container, not once per request, and flush before the handler returns. Cold starts add delay to the first trace, so record the init time as its own span. Keep the export call short, or move it to an extension, if the function has a strict time limit.

## 140: How would you migrate tracing from LangSmith to Langfuse?

Map the run types to observation types, move the tags and metadata to the new fields, and run both systems side by side for a short period. Keep the old traces for reference, and check that scores and dataset links still work. Test the migration with a sample of real traces before you switch the production traffic.

## 141: How do you send LLM traces to an existing Grafana or Datadog setup?

Export the spans with OTLP through an OpenTelemetry Collector to the existing backend. Use the GenAI attribute names so the backend can recognize them, if it supports them. Check that the backend handles the span size and the attribute volume.

## 142: Which data belongs in traces and which belongs in metrics?

Use metrics for counts and rates, such as total requests, tokens per minute, and error rate, because they are cheap to store and easy to alert on. Use traces for the detail of one request. Avoid putting high-cardinality values such as user IDs into metric labels, because that makes the metrics store grow too fast.

## 143: How do you trace multimodal inputs?

Record the type and size of each part, such as text, image, or audio, plus the model's token count for each part. Store large media as references instead of inline data. This keeps cost analysis accurate, because image and audio tokens are priced differently from text.

## 144: How do you propagate trace context from a browser into the LLM call?

Start a span in the browser, inject the `traceparent` header into the API request, and read it on the server. The server span then joins the same trace as the user action. This shows the full path from a button click to the model call.

## 145: How do you keep sampling decisions consistent across services?

Use parent-based sampling so child services follow the decision made at the root. If every service samples on its own, traces arrive with missing pieces. Make the root decision once and pass it in the trace context flags.

## 146: How do clock skew and out-of-order spans affect LLM traces?

Spans from different machines can have slightly different clocks, so a child can appear to start before its parent. Use the span start and end times from one service when you compare durations, and treat very small gaps as noise. Synchronize clocks with NTP to reduce the problem.

## 147: How do you build a feedback loop from production into datasets?

Collect flagged traces from user feedback and error signals, remove personal data, and deduplicate near-identical inputs. Add the cleaned cases to a dataset with the expected output or a rubric. Review the dataset regularly, so it reflects the current product and does not grow without limit.

## 148: How do you control access to traces in a shared platform?

Create a project for each team or product, give each service its own key, and grant roles that match the job. Read-only roles suit most analysts, and only a few people need the admin role. Audit who exports data, because an export is the fastest way for sensitive data to leave.

## 149: How do you measure the overhead of tracing itself?

Run a benchmark of the request path with tracing on and off, using the same input and load. Compare p50 and p95 latency and the CPU and memory use of the process. Record the numbers before you roll out a sampling or payload change, so you can check the effect.

## 150: How do you avoid lock-in to one observability vendor?

Use OpenTelemetry for the instrumentation, keep the attribute names in one place in your code, and store a copy of important data in your own storage. Build a small adapter layer around the vendor SDK, so you can switch exporters without changing the business code. Test the export path regularly, so it still works when you need it.
