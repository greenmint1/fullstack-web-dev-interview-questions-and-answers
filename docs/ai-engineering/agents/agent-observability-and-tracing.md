# Agent Observability and Tracing Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about observability and tracing for AI agents, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers are not tied to one version. They target OpenTelemetry JavaScript (the `@opentelemetry/api` and SDK packages), the OpenTelemetry GenAI semantic conventions (`gen_ai.*` attributes, which are still marked as in development, so names can change), and the tracing features of Langfuse, LangSmith, Arize Phoenix, Helicone, Braintrust, the Vercel AI SDK telemetry option and the OpenAI Agents SDK, as they were in late 2026. These tools change quickly, so check the current docs before you rely on a detail.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is agent observability?](#1-what-is-agent-observability)
- [2: What is a trace and how is it different from a log?](#2-what-is-a-trace-and-how-is-it-different-from-a-log)
- [3: What is a span?](#3-what-is-a-span)
- [4: What are parent and child spans?](#4-what-are-parent-and-child-spans)
- [5: What is a trace ID and a span ID?](#5-what-is-a-trace-id-and-a-span-id)
- [6: What does a typical agent trace contain?](#6-what-does-a-typical-agent-trace-contain)
- [7: What is OpenTelemetry?](#7-what-is-opentelemetry)
- [8: How is OpenTelemetry different from a tool like Langfuse or LangSmith?](#8-how-is-opentelemetry-different-from-a-tool-like-langfuse-or-langsmith)
- [9: What are span attributes?](#9-what-are-span-attributes)
- [10: What are span events?](#10-what-are-span-events)
- [11: What is the status of a span and when do you set it to error?](#11-what-is-the-status-of-a-span-and-when-do-you-set-it-to-error)
- [12: What is an LLM span?](#12-what-is-an-llm-span)
- [13: What is a tool span?](#13-what-is-a-tool-span)
- [14: What does gen_ai.operation.name mean?](#14-what-does-gen_aioperationname-mean)
- [15: Which token usage attributes does the GenAI convention define?](#15-which-token-usage-attributes-does-the-genai-convention-define)
- [16: What is the difference between gen_ai.request.model and gen_ai.response.model?](#16-what-is-the-difference-between-gen_airequestmodel-and-gen_airesponsemodel)
- [17: Why should you record token usage on every model call?](#17-why-should-you-record-token-usage-on-every-model-call)
- [18: What are latency and time to first token in an LLM trace?](#18-what-are-latency-and-time-to-first-token-in-an-llm-trace)
- [19: What is a session or conversation ID?](#19-what-is-a-session-or-conversation-id)
- [20: How are traces different from metrics?](#20-how-are-traces-different-from-metrics)
- [21: What is an exporter in OpenTelemetry?](#21-what-is-an-exporter-in-opentelemetry)
- [22: What is the OpenTelemetry Collector?](#22-what-is-the-opentelemetry-collector)
- [23: What is the difference between a trace and an evaluation score?](#23-what-is-the-difference-between-a-trace-and-an-evaluation-score)
- [24: What is a generation in Langfuse?](#24-what-is-a-generation-in-langfuse)
- [25: Why do agents need more observability than a single LLM call?](#25-why-do-agents-need-more-observability-than-a-single-llm-call)
- [26: What does LangSmith record?](#26-what-does-langsmith-record)
- [27: What is Arize Phoenix?](#27-what-is-arize-phoenix)
- [28: What is Helicone and how does it differ from SDK-based tracing?](#28-what-is-helicone-and-how-does-it-differ-from-sdk-based-tracing)
- [29: What is Braintrust used for?](#29-what-is-braintrust-used-for)
- [30: What is the Vercel AI SDK telemetry option?](#30-what-is-the-vercel-ai-sdk-telemetry-option)
- [31: What is tracing in the OpenAI Agents SDK?](#31-what-is-tracing-in-the-openai-agents-sdk)
- [32: Can you turn off tracing in the OpenAI Agents SDK?](#32-can-you-turn-off-tracing-in-the-openai-agents-sdk)
- [33: Why is a trace ID useful when a user reports a bad answer?](#33-why-is-a-trace-id-useful-when-a-user-reports-a-bad-answer)
- [34: What is the difference between input tokens and output tokens for cost?](#34-what-is-the-difference-between-input-tokens-and-output-tokens-for-cost)
- [35: How do you compute the cost of a request from a trace?](#35-how-do-you-compute-the-cost-of-a-request-from-a-trace)
- [36: What is a sampling rate?](#36-what-is-a-sampling-rate)
- [37: What is head-based sampling?](#37-what-is-head-based-sampling)
- [38: What is personally identifiable information (PII) in agent traces?](#38-what-is-personally-identifiable-information-pii-in-agent-traces)
- [39: What is redaction?](#39-what-is-redaction)
- [40: What should a basic agent observability dashboard show?](#40-what-should-a-basic-agent-observability-dashboard-show)
- [41: What is a step count in an agent run?](#41-what-is-a-step-count-in-an-agent-run)
- [42: Why record a max-steps limit on a run?](#42-why-record-a-max-steps-limit-on-a-run)
- [43: What does a loop look like in a trace?](#43-what-does-a-loop-look-like-in-a-trace)
- [44: How do you record a timeout in a trace?](#44-how-do-you-record-a-timeout-in-a-trace)
- [45: What is tool call error rate?](#45-what-is-tool-call-error-rate)
- [46: What is a feedback score?](#46-what-is-a-feedback-score)
- [47: What is an online evaluation?](#47-what-is-an-online-evaluation)
- [48: What is an offline evaluation and how does it differ from an online one?](#48-what-is-an-offline-evaluation-and-how-does-it-differ-from-an-online-one)
- [49: What is a golden dataset?](#49-what-is-a-golden-dataset)
- [50: What does a W3C traceparent header look like?](#50-what-does-a-w3c-traceparent-header-look-like)

### Moderate Questions (51-100)

- [51: How do you create a span for an LLM call with OpenTelemetry JS?](#51-how-do-you-create-a-span-for-an-llm-call-with-opentelemetry-js)
- [52: How do you make tool spans children of the model step in Node.js?](#52-how-do-you-make-tool-spans-children-of-the-model-step-in-nodejs)
- [53: How do you record the tool call ID on a tool span?](#53-how-do-you-record-the-tool-call-id-on-a-tool-span)
- [54: How do you record an exception on a span?](#54-how-do-you-record-an-exception-on-a-span)
- [55: Which request settings should you add to a model span?](#55-which-request-settings-should-you-add-to-a-model-span)
- [56: How do you make each step of an agent loop a span?](#56-how-do-you-make-each-step-of-an-agent-loop-a-span)
- [57: How do you carry a trace across HTTP calls between services?](#57-how-do-you-carry-a-trace-across-http-calls-between-services)
- [58: How do parallel async tool calls keep the right parent in Node.js?](#58-how-do-parallel-async-tool-calls-keep-the-right-parent-in-nodejs)
- [59: How do you compute cost from token counts in a trace?](#59-how-do-you-compute-cost-from-token-counts-in-a-trace)
- [60: How do you attach a user ID and a session ID to traces?](#60-how-do-you-attach-a-user-id-and-a-session-id-to-traces)
- [61: What is a span processor and why does batching matter?](#61-what-is-a-span-processor-and-why-does-batching-matter)
- [62: How do you flush spans in a short-lived serverless function?](#62-how-do-you-flush-spans-in-a-short-lived-serverless-function)
- [63: How do you add metadata to the Vercel AI SDK telemetry?](#63-how-do-you-add-metadata-to-the-vercel-ai-sdk-telemetry)
- [64: How do you avoid logging secrets in tool arguments?](#64-how-do-you-avoid-logging-secrets-in-tool-arguments)
- [65: How do you set head sampling in the Node SDK?](#65-how-do-you-set-head-sampling-in-the-node-sdk)
- [66: How do you keep every failed trace while sampling the rest?](#66-how-do-you-keep-every-failed-trace-while-sampling-the-rest)
- [67: How do you debug an agent stuck in a loop using traces?](#67-how-do-you-debug-an-agent-stuck-in-a-loop-using-traces)
- [68: How do you find which prompt version caused a regression?](#68-how-do-you-find-which-prompt-version-caused-a-regression)
- [69: How do you connect user feedback to a trace?](#69-how-do-you-connect-user-feedback-to-a-trace)
- [70: How do you set up an online evaluation on production traces?](#70-how-do-you-set-up-an-online-evaluation-on-production-traces)
- [71: How do you compare two model versions using traces?](#71-how-do-you-compare-two-model-versions-using-traces)
- [72: How do you trace a streamed model response?](#72-how-do-you-trace-a-streamed-model-response)
- [73: How do you measure time to first token in a span?](#73-how-do-you-measure-time-to-first-token-in-a-span)
- [74: How should a tool span record a tool that returns an error message?](#74-how-should-a-tool-span-record-a-tool-that-returns-an-error-message)
- [75: How do you test that your instrumentation works?](#75-how-do-you-test-that-your-instrumentation-works)
- [76: How do you run an OpenTelemetry Collector with an agent app?](#76-how-do-you-run-an-opentelemetry-collector-with-an-agent-app)
- [77: Why use a collector instead of exporting spans straight from the app?](#77-why-use-a-collector-instead-of-exporting-spans-straight-from-the-app)
- [78: How do you redact PII before spans leave the process?](#78-how-do-you-redact-pii-before-spans-leave-the-process)
- [79: What is cardinality and why can it break metrics?](#79-what-is-cardinality-and-why-can-it-break-metrics)
- [80: Which data belongs in metrics and which in traces?](#80-which-data-belongs-in-metrics-and-which-in-traces)
- [81: How do you track cost per user or per tenant?](#81-how-do-you-track-cost-per-user-or-per-tenant)
- [82: How do you alert on a spike in token spend?](#82-how-do-you-alert-on-a-spike-in-token-spend)
- [83: How do you show a retry in an agent trace?](#83-how-do-you-show-a-retry-in-an-agent-trace)
- [84: How do you record a guardrail decision in a trace?](#84-how-do-you-record-a-guardrail-decision-in-a-trace)
- [85: How do you trace a handoff between agents?](#85-how-do-you-trace-a-handoff-between-agents)
- [86: How do you read a trace tree for a failed run?](#86-how-do-you-read-a-trace-tree-for-a-failed-run)
- [87: What is a prompt registry and how does it connect to traces?](#87-what-is-a-prompt-registry-and-how-does-it-connect-to-traces)
- [88: How do you version prompts so traces show the version?](#88-how-do-you-version-prompts-so-traces-show-the-version)
- [89: How do you capture a retrieval step in a RAG agent trace?](#89-how-do-you-capture-a-retrieval-step-in-a-rag-agent-trace)
- [90: How do you measure retrieval quality from traces?](#90-how-do-you-measure-retrieval-quality-from-traces)
- [91: How do you trace parallel tool calls in one model step?](#91-how-do-you-trace-parallel-tool-calls-in-one-model-step)
- [92: How do you record a model fallback in a trace?](#92-how-do-you-record-a-model-fallback-in-a-trace)
- [93: How do you find slow tools in a dashboard?](#93-how-do-you-find-slow-tools-in-a-dashboard)
- [94: How do you measure the task success rate of an agent?](#94-how-do-you-measure-the-task-success-rate-of-an-agent)
- [95: How do you build a golden dataset from traces?](#95-how-do-you-build-a-golden-dataset-from-traces)
- [96: How do you keep observability overhead low in a busy Node.js service?](#96-how-do-you-keep-observability-overhead-low-in-a-busy-nodejs-service)
- [97: What should you check before using OpenTelemetry in an Edge runtime?](#97-what-should-you-check-before-using-opentelemetry-in-an-edge-runtime)
- [98: How do you delete a user's trace data on request?](#98-how-do-you-delete-a-users-trace-data-on-request)
- [99: Why set a retention policy for traces?](#99-why-set-a-retention-policy-for-traces)
- [100: How would you choose between Langfuse, LangSmith, Phoenix and Helicone for a team?](#100-how-would-you-choose-between-langfuse-langsmith-phoenix-and-helicone-for-a-team)

### Advanced Questions (101-150)

- [101: How would you design the span hierarchy for a multi-agent system with retries and tools?](#101-how-would-you-design-the-span-hierarchy-for-a-multi-agent-system-with-retries-and-tools)
- [102: How does trace context move through a message queue?](#102-how-does-trace-context-move-through-a-message-queue)
- [103: When should you use span links instead of parent-child spans?](#103-when-should-you-use-span-links-instead-of-parent-child-spans)
- [104: How do you model an agent run that lasts for hours?](#104-how-do-you-model-an-agent-run-that-lasts-for-hours)
- [105: How do you keep trace context in async generators and streams?](#105-how-do-you-keep-trace-context-in-async-generators-and-streams)
- [106: How do you design tail-based sampling that keeps the expensive or slow traces?](#106-how-do-you-design-tail-based-sampling-that-keeps-the-expensive-or-slow-traces)
- [107: How do you avoid counting tokens twice when a framework and your code both record usage?](#107-how-do-you-avoid-counting-tokens-twice-when-a-framework-and-your-code-both-record-usage)
- [108: How do you make sure PII redaction happens before data leaves the service, and what can still leak?](#108-how-do-you-make-sure-pii-redaction-happens-before-data-leaves-the-service-and-what-can-still-leak)
- [109: How do you prove that your redaction policy works?](#109-how-do-you-prove-that-your-redaction-policy-works)
- [110: How does the GenAI convention handle message content?](#110-how-does-the-genai-convention-handle-message-content)
- [111: How do you design online evals with a judge model and keep the cost under control?](#111-how-do-you-design-online-evals-with-a-judge-model-and-keep-the-cost-under-control)
- [112: What biases does an LLM judge have and how do you calibrate it?](#112-what-biases-does-an-llm-judge-have-and-how-do-you-calibrate-it)
- [113: How do you feed a human review queue from traces?](#113-how-do-you-feed-a-human-review-queue-from-traces)
- [114: How do you detect agent drift over time from traces?](#114-how-do-you-detect-agent-drift-over-time-from-traces)
- [115: How do you build a replay harness from recorded traces?](#115-how-do-you-build-a-replay-harness-from-recorded-traces)
- [116: What is counterfactual evaluation of a prompt change?](#116-what-is-counterfactual-evaluation-of-a-prompt-change)
- [117: How would you instrument an agent that calls MCP tools across processes?](#117-how-would-you-instrument-an-agent-that-calls-mcp-tools-across-processes)
- [118: How do you set cost and latency objectives for an agent?](#118-how-do-you-set-cost-and-latency-objectives-for-an-agent)
- [119: How do you count prompt caching in token and cost accounting?](#119-how-do-you-count-prompt-caching-in-token-and-cost-accounting)
- [120: How do you attribute cost when an agent fans out to parallel sub-agents?](#120-how-do-you-attribute-cost-when-an-agent-fans-out-to-parallel-sub-agents)
- [121: How do you choose histogram buckets for agent latency?](#121-how-do-you-choose-histogram-buckets-for-agent-latency)
- [122: How do you scale an observability pipeline for millions of spans a day?](#122-how-do-you-scale-an-observability-pipeline-for-millions-of-spans-a-day)
- [123: How do you handle observability in a multi-tenant SaaS product?](#123-how-do-you-handle-observability-in-a-multi-tenant-saas-product)
- [124: How do you use traces to respond to an incident where agents took wrong actions?](#124-how-do-you-use-traces-to-respond-to-an-incident-where-agents-took-wrong-actions)
- [125: How do you make trace data useful for audit without storing raw content?](#125-how-do-you-make-trace-data-useful-for-audit-without-storing-raw-content)
- [126: How do you trace streamed partial results from a long tool?](#126-how-do-you-trace-streamed-partial-results-from-a-long-tool)
- [127: How do you handle clock skew and span ordering?](#127-how-do-you-handle-clock-skew-and-span-ordering)
- [128: How do you protect your code from changes in the GenAI conventions?](#128-how-do-you-protect-your-code-from-changes-in-the-genai-conventions)
- [129: How do you write a span processor that adds tenant tags safely?](#129-how-do-you-write-a-span-processor-that-adds-tenant-tags-safely)
- [130: How do you trace reasoning or thinking tokens?](#130-how-do-you-trace-reasoning-or-thinking-tokens)
- [131: How do you use traces to detect prompt injection?](#131-how-do-you-use-traces-to-detect-prompt-injection)
- [132: How do you find tool selection errors from traces?](#132-how-do-you-find-tool-selection-errors-from-traces)
- [133: How do you detect context window overflows or truncation in traces?](#133-how-do-you-detect-context-window-overflows-or-truncation-in-traces)
- [134: How do you turn production failures into a regression test suite?](#134-how-do-you-turn-production-failures-into-a-regression-test-suite)
- [135: How do you run an A/B test of two agent versions using traces?](#135-how-do-you-run-an-ab-test-of-two-agent-versions-using-traces)
- [136: What is the observer effect in agent tracing and how do you limit it?](#136-what-is-the-observer-effect-in-agent-tracing-and-how-do-you-limit-it)
- [137: How do you handle very large tool results in spans?](#137-how-do-you-handle-very-large-tool-results-in-spans)
- [138: How do you instrument background or cron agents without a request context?](#138-how-do-you-instrument-background-or-cron-agents-without-a-request-context)
- [139: How would you explain an agent cost increase to a finance team?](#139-how-would-you-explain-an-agent-cost-increase-to-a-finance-team)
- [140: How do you handle drift in the judge model when the provider updates it?](#140-how-do-you-handle-drift-in-the-judge-model-when-the-provider-updates-it)
- [141: How do you version the trace schema?](#141-how-do-you-version-the-trace-schema)
- [142: How do you choose between SDK instrumentation, a sidecar collector and a proxy for capturing agent data?](#142-how-do-you-choose-between-sdk-instrumentation-a-sidecar-collector-and-a-proxy-for-capturing-agent-data)
- [143: What are the failure modes of proxy-based capture?](#143-what-are-the-failure-modes-of-proxy-based-capture)
- [144: How do you scan a trace store for leaked secrets?](#144-how-do-you-scan-a-trace-store-for-leaked-secrets)
- [145: How do you measure the quality of your observability itself?](#145-how-do-you-measure-the-quality-of-your-observability-itself)
- [146: Walk through how you would debug a bad answer from a user, using a trace.](#146-walk-through-how-you-would-debug-a-bad-answer-from-a-user-using-a-trace)
- [147: Token costs doubled after a deploy. How do you investigate?](#147-token-costs-doubled-after-a-deploy-how-do-you-investigate)
- [148: An agent keeps calling the same tool with the same arguments. How do you instrument and alert on it?](#148-an-agent-keeps-calling-the-same-tool-with-the-same-arguments-how-do-you-instrument-and-alert-on-it)
- [149: Design observability for a customer support agent that handles personal data.](#149-design-observability-for-a-customer-support-agent-that-handles-personal-data)
- [150: How would you roll out agent observability across a company with many teams?](#150-how-would-you-roll-out-agent-observability-across-a-company-with-many-teams)

---

# Easy Questions (1-50)

## 1: What is agent observability?

Agent observability is the ability to see what an AI agent did during a run and why. You record each model call, tool call, retry and decision, plus the tokens, cost and time each one used. With that data you can debug a wrong answer, find slow or expensive steps and check the agent's quality over time.

## 2: What is a trace and how is it different from a log?

A trace is a record of one request or agent run, made of linked spans that show the order and timing of each step. A log is a single line of text with no built-in link to the other lines of the same run. Traces keep the parent and child relationships, so you can see that a tool call happened inside step 3 of a particular agent run.

## 3: What is a span?

A span is one timed operation inside a trace. It has a name, a start time, an end time, a status, a set of attributes (key and value pairs) and optionally events. An LLM call, a tool call, a database query or a retrieval step can each be a span.

## 4: What are parent and child spans?

A child span is started while its parent span is still running, and the link between them is stored in the span context. For an agent, the run is the root span, each model step is a child, and each tool call is a child of the step that asked for it. Viewers draw these as a tree so you can see which step caused which.

## 5: What is a trace ID and a span ID?

A trace ID identifies the whole trace and a span ID identifies one span. In OpenTelemetry the trace ID is 16 bytes (32 hex characters) and the span ID is 8 bytes (16 hex characters). Every span in the same trace shares the trace ID, so you can search by it to find all the work for one request.

## 6: What does a typical agent trace contain?

A typical agent trace has a root span for the whole run, then one span per model call and one span per tool call, sometimes with extra spans for retrieval, guardrails or handoffs. Each span has attributes such as the model name, token counts, the tool name and the error, if any. The trace lets you read the run from start to finish without guessing what the agent did.

## 7: What is OpenTelemetry?

OpenTelemetry (often written OTel) is an open standard and set of libraries for producing traces, metrics and logs. It defines the API for creating spans, the SDK that batches and exports them, and the wire format (OTLP) that backends accept. Because it is vendor neutral, you can change the backend without rewriting your code.

## 8: How is OpenTelemetry different from a tool like Langfuse or LangSmith?

OpenTelemetry is the instrumentation standard. It creates and exports spans, but it does not give you an AI-specific UI, prompt management or evaluation features on its own. Langfuse, LangSmith and similar tools receive trace data (often through OTLP or their own SDK) and add a UI, prompt versions, datasets and scores for AI work.

## 9: What are span attributes?

Span attributes are key and value pairs attached to a span, such as `gen_ai.request.model` or `http.response.status_code`. They let you filter and group spans in your tracing backend. Keep their names stable, because dashboards and alerts depend on them.

```javascript
const span = tracer.startSpan("chat gpt-4o");
span.setAttribute("gen_ai.request.model", "gpt-4o");
span.setAttribute("gen_ai.usage.input_tokens", 812);
span.end();
```

## 10: What are span events?

A span event is a timestamped message inside a span, such as "first token received" or "retry scheduled". Events are good for things that happen at one moment during a long operation. They are lighter than child spans and show up on the span's timeline.

## 11: What is the status of a span and when do you set it to error?

A span status is either unset, ok or error. You set it to error when the operation failed, for example when a tool threw an exception or a model call timed out. Setting the status matters because many backends use it to find failed runs and to compute error rates.

## 12: What is an LLM span?

An LLM span covers one call to a model. It records the operation name, the provider, the requested model, the tokens used, the finish reason and the duration. Some tools also store the prompt and the completion on this span, which is useful for debugging but needs care for privacy.

## 13: What is a tool span?

A tool span covers one execution of a tool or function the agent called, such as a search API or a database lookup. It usually stores the tool name, a call ID that matches the model's tool call and the result status. It is a child of the model step that asked for the tool, so you can see the cause and effect.

## 14: What does gen_ai.operation.name mean?

`gen_ai.operation.name` is a GenAI semantic convention attribute that says what kind of AI operation the span is. Common values include `chat` for a chat completion and `execute_tool` for a tool run. Backends use it to group spans, so setting it correctly helps your dashboards.

## 15: Which token usage attributes does the GenAI convention define?

The GenAI convention defines `gen_ai.usage.input_tokens` for prompt tokens and `gen_ai.usage.output_tokens` for completion tokens. Recording both on each model span is the basis for cost and token dashboards. Check the current spec for the exact names, because the GenAI conventions are still changing.

## 16: What is the difference between gen_ai.request.model and gen_ai.response.model?

`gen_ai.request.model` is the model name your code asked for, and `gen_ai.response.model` is the model name the provider says it used. They can differ when a provider maps an alias to a specific version or when a fallback model answers. Recording both lets you spot silent model changes.

## 17: Why should you record token usage on every model call?

Token usage is the main driver of cost and a common cause of latency. If you record input and output tokens per call, you can add them up per run, per user and per feature. Without them you only see a total bill at the end of the month, which is too late to find the cause.

## 18: What are latency and time to first token in an LLM trace?

Latency is the total time from the start of a model call to its end. Time to first token (TTFT) is the time until the first chunk of a streamed response arrives. TTFT matters for chat products because users notice a slow start more than a slow finish.

## 19: What is a session or conversation ID?

A session or conversation ID groups many traces that belong to one user conversation or chat session. It lets you see all the agent runs a user had in one chat, rather than a single request at a time. Most AI tracing tools have a field or attribute for this.

## 20: How are traces different from metrics?

Traces show the detail of one request. Metrics are numbers aggregated over time, such as request count, error rate or p95 latency. You use metrics to notice that something changed and traces to find out which request or step caused it.

## 21: What is an exporter in OpenTelemetry?

An exporter sends finished spans out of your process to a backend. Common exporters send data over OTLP (HTTP or gRPC) to a collector or a vendor endpoint. You can also have a console exporter for local testing.

## 22: What is the OpenTelemetry Collector?

The OpenTelemetry Collector is a separate process that receives telemetry, processes it and sends it to one or more backends. It can batch, filter, redact and sample data. Many teams run it between their apps and their vendors so they can change vendors without changing app code.

## 23: What is the difference between a trace and an evaluation score?

A trace records what happened. An evaluation score is a judgment about the quality of an output, such as "correct", a number from 0 to 1 or a thumbs-up from a user. Tracing tools let you attach scores to traces, so you can filter for bad runs and read what the agent did.

## 24: What is a generation in Langfuse?

In Langfuse, a generation is an observation that represents one model call. It has a model name, input, output, usage and optional cost. Langfuse also has traces (the whole run) and spans (other steps), so a generation is the AI-specific kind of span.

## 25: Why do agents need more observability than a single LLM call?

An agent makes many model calls and tool calls, and each step depends on the output of the previous one. A bad result can come from any step, such as a wrong tool choice, a bad search result or a wrong final answer. Without a trace you only see the final output and cannot tell which step went wrong.

## 26: What does LangSmith record?

LangSmith records runs, which are traces made of nested steps such as chain calls, model calls and tool calls. It stores inputs, outputs, token counts, latency and errors for each run. It also supports datasets, evaluators and feedback on runs, so you can connect production traces to quality checks.

## 27: What is Arize Phoenix?

Arize Phoenix is an open-source tool for tracing and evaluating LLM applications. It accepts OpenTelemetry traces, shows them in a local or hosted UI and has tools for running evaluations on spans. Teams often use it during development because it can run on a laptop.

## 28: What is Helicone and how does it differ from SDK-based tracing?

Helicone is an observability product that sits in front of model providers as a proxy or gateway. You change the base URL or add a header, and it logs requests, responses, costs and latency without changing your agent code much. SDK-based tracing gives you more detail about steps like tools and retrieval, because the SDK sees the whole run.

## 29: What is Braintrust used for?

Braintrust is a platform for evaluating and monitoring AI applications. It tracks experiments, datasets and scores, and it can log production traces so you can compare them against evaluation results. Teams use it to check whether a prompt or model change made quality better or worse.

## 30: What is the Vercel AI SDK telemetry option?

The Vercel AI SDK has an experimental telemetry setting, passed as `experimental_telemetry`, that emits OpenTelemetry spans for its model and tool calls. You turn it on with `isEnabled: true` in the call options. It records spans for AI SDK calls, so you can send them to any OpenTelemetry backend.

```javascript
import { generateText } from "ai";

const result = await generateText({
  model: myModel,
  prompt: "Summarize this ticket.",
  experimental_telemetry: { isEnabled: true },
});
```

## 31: What is tracing in the OpenAI Agents SDK?

The OpenAI Agents SDK records traces of agent runs by default. A trace contains spans for agents, model generations, function (tool) calls, guardrails, handoffs and custom steps. You can export them to the OpenAI dashboard or to other backends through a tracing processor.

## 32: Can you turn off tracing in the OpenAI Agents SDK?

Yes. The Python SDK lets you disable tracing with an environment variable or a function call, and you can disable it for one run through the run configuration. Organizations under a zero data retention policy may not be able to use the hosted trace storage. Check the current SDK docs for the exact switch in your language.

## 33: Why is a trace ID useful when a user reports a bad answer?

If your app returns the trace ID to the client or logs it with the user request, support can find the exact run later. They can open the trace, see each model and tool step and check where it went wrong. Without the ID they have to search by time and user, which is slow and often wrong.

## 34: What is the difference between input tokens and output tokens for cost?

Input tokens are the tokens you send, such as the system prompt, the chat history and tool results. Output tokens are the tokens the model generates. Providers usually price them differently, and output tokens often cost more, so you need both numbers to estimate cost correctly.

## 35: How do you compute the cost of a request from a trace?

Multiply the input tokens by the input price per token and the output tokens by the output price per token, then add them. Use the price table for the exact model that answered, which is why `gen_ai.response.model` matters. Sum this over all model spans in the trace to get the cost of the run.

## 36: What is a sampling rate?

A sampling rate is the share of traces you keep. A rate of 0.1 keeps about 10 percent of traces and drops the rest. Sampling lowers storage cost and the load on your pipeline, but you lose detail for the dropped requests.

## 37: What is head-based sampling?

Head-based sampling makes the keep-or-drop decision when the trace starts, before you know how it will end. It is cheap and simple, but it can drop the one slow or failed run you wanted. OpenTelemetry offers samplers such as the trace ID ratio sampler for this.

## 38: What is personally identifiable information (PII) in agent traces?

PII is data that can identify a person, such as names, email addresses, phone numbers, account numbers or health details. Agent traces often contain PII because user messages go into prompts, tool inputs and model outputs. You need to treat trace data as sensitive for that reason.

## 39: What is redaction?

Redaction removes or masks sensitive values before they are stored. For example, you can replace an email address in a prompt with `[EMAIL]`. You should redact in your app or collector before data leaves your network, not only in the vendor's UI.

## 40: What should a basic agent observability dashboard show?

A basic dashboard shows request count, error rate, latency percentiles, tokens and cost per model, and tool call error rates. Add a way to open a sample of traces from any spike. These panels tell you whether the agent is working and where to look first.

## 41: What is a step count in an agent run?

A step count is the number of model and tool iterations an agent took before it stopped. It shows how much work a run needed. A sudden rise in step counts often means the agent is looping or the tools return results that are hard to use.

## 42: Why record a max-steps limit on a run?

Agent loops can run for a long time if the model keeps asking for tools. A max-steps limit stops the loop, and recording the limit and whether it was hit lets you count how often it happens. A high rate of hitting the limit is a sign of a prompt or tool problem.

## 43: What does a loop look like in a trace?

A loop shows as many similar child spans under one run span, often calling the same tool with the same or similar arguments. The timeline has a repeating pattern. You can spot it quickly by sorting runs by span count or by the number of calls to one tool.

## 44: How do you record a timeout in a trace?

When a model or tool call times out, set the span status to error and record the error type, such as a timeout error name, as an attribute or event. Make sure the span ends in a `finally` block or after the error handler, so the duration still appears. This lets you count timeouts and see which step was slow.

## 45: What is tool call error rate?

Tool call error rate is the share of tool calls that failed, grouped by tool name. A tool with a high error rate may have a bad schema, a flaky API or wrong arguments from the model. Tracking it per tool tells you which integration to fix first.

## 46: What is a feedback score?

A feedback score is a value attached to a trace or run to record quality, such as a user thumbs-up, a rating or a grade from an evaluator. Scores connect a human or automated judgment to a specific run, so you can filter for bad outcomes.

## 47: What is an online evaluation?

An online evaluation scores live production traffic, usually on a sample of runs. A judge model or a rule checks each sampled output and writes a score back to the trace. It shows quality drift in real use, not only on test data.

## 48: What is an offline evaluation and how does it differ from an online one?

An offline evaluation runs the agent on a fixed dataset before you deploy. It is repeatable and good for comparing versions. An online evaluation runs on real production traffic, which is messier but shows what users actually see. Teams usually run both.

## 49: What is a golden dataset?

A golden dataset is a set of inputs with known good outputs or grading rules. You run your agent on it to check for regressions. Many teams build the dataset from real traces of hard or important cases.

## 50: What does a W3C traceparent header look like?

The `traceparent` header carries the trace context between services. Its format is `version-traceid-parentid-flags`, for example `00-<32 hex trace ID>-<16 hex span ID>-01`. OpenTelemetry uses it by default to link spans that cross HTTP calls.

# Moderate Questions (51-100)

## 51: How do you create a span for an LLM call with OpenTelemetry JS?

Get a tracer from the API and start a span with `startActiveSpan`. Set the GenAI attributes you know before the call, run the call inside the callback and record the usage after it returns. End the span in a `finally` block so it always closes.

```javascript
import { trace, SpanStatusCode } from "@opentelemetry/api";

const tracer = trace.getTracer("my-agent");

async function callModel(client, messages) {
  return tracer.startActiveSpan("chat gpt-4o", async (span) => {
    try {
      span.setAttribute("gen_ai.operation.name", "chat");
      span.setAttribute("gen_ai.request.model", "gpt-4o");

      const response = await client.chat.completions.create({
        model: "gpt-4o",
        messages,
      });

      span.setAttribute("gen_ai.response.model", response.model);
      span.setAttribute(
        "gen_ai.usage.input_tokens",
        response.usage.prompt_tokens,
      );
      span.setAttribute(
        "gen_ai.usage.output_tokens",
        response.usage.completion_tokens,
      );
      return response;
    } catch (err) {
      span.recordException(err);
      span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

## 52: How do you make tool spans children of the model step in Node.js?

Call the tool inside the active context of the model span, so the new span picks it up as its parent. With `startActiveSpan`, any span started inside the callback is a child automatically. You can also pass the context explicitly with `context.with` when the work runs in another function.

```javascript
import { context, trace } from "@opentelemetry/api";

async function runTool(tool, args) {
  const tracer = trace.getTracer("my-agent");
  return tracer.startActiveSpan(`execute_tool ${tool.name}`, async (span) => {
    try {
      span.setAttribute("gen_ai.operation.name", "execute_tool");
      span.setAttribute("gen_ai.tool.name", tool.name);
      return await tool.run(args);
    } finally {
      span.end();
    }
  });
}
```

## 53: How do you record the tool call ID on a tool span?

The model response contains an ID for each tool call. Put it on the tool span as `gen_ai.tool.call.id`, so you can match the span to the exact tool call in the model's message. This matters when the model calls the same tool more than once in one step.

## 54: How do you record an exception on a span?

Call `span.recordException(err)` to store the error type, message and stack as an event. Then call `span.setStatus({ code: SpanStatusCode.ERROR })` so the span is marked as failed. Recording the exception alone does not change the status, so do both.

## 55: Which request settings should you add to a model span?

Add settings that change the output, such as the model name, the temperature, the max output tokens and the top-p value, using the `gen_ai.request.*` attributes from the GenAI convention. These let you compare runs with different settings. Keep the list short and stable, because each attribute adds to the data you store.

## 56: How do you make each step of an agent loop a span?

Wrap the whole run in a root span, then start one child span for each loop iteration. Inside the iteration, create the model span and one span per tool call. End the iteration span when the step finishes, so the timeline shows the steps in order.

## 57: How do you carry a trace across HTTP calls between services?

OpenTelemetry instrumentation for HTTP clients and servers injects the `traceparent` header on outgoing requests and reads it on incoming ones. If you use a custom fetch or a low-level client, you can inject the context yourself with the propagation API. The result is one trace that spans the agent service and the tool service.

```javascript
import { context, propagation } from "@opentelemetry/api";

const headers = {};
propagation.inject(context.active(), headers);

await fetch("https://tools.internal.example/search", {
  method: "POST",
  headers: { "content-type": "application/json", ...headers },
  body: JSON.stringify({ query: "refund policy" }),
});
```

## 58: How do parallel async tool calls keep the right parent in Node.js?

Node uses `AsyncLocalStorage` under the hood to keep the active context across `await` calls. OpenTelemetry's Node SDK sets this up, so spans started inside each promise get the right parent. If you use callbacks, a third-party library, or a worker thread, the context can be lost, and you then need to pass it explicitly.

## 59: How do you compute cost from token counts in a trace?

Keep a price table keyed by model name, with input and output prices per million tokens. When a span ends, look up the price for `gen_ai.response.model` and multiply. Store the result as a custom attribute such as `app.cost.usd` so dashboards can sum it.

## 60: How do you attach a user ID and a session ID to traces?

Store them as attributes on the root span of the run, using names your team agrees on, such as `enduser.id` for the user and a session attribute for the conversation. Many AI tracing tools also have fields for user and session, and you can map your attributes to those fields. Avoid putting raw personal data in these values, use an internal ID instead.

## 61: What is a span processor and why does batching matter?

A span processor receives spans as they start and end and decides what to do with them. The batch span processor collects finished spans and exports them in groups, which uses far fewer network calls than exporting one span at a time. Batching is the default in the Node SDK for production, so you rarely need to change it.

## 62: How do you flush spans in a short-lived serverless function?

Serverless functions can stop before the batch exporter sends the spans. Call `forceFlush()` on the tracer provider before the function returns, or use a flush step in your handler. Without it, the last spans of a request can be lost.

```javascript
export async function handler(event) {
  try {
    return await runAgent(event);
  } finally {
    await provider.forceFlush();
  }
}
```

## 63: How do you add metadata to the Vercel AI SDK telemetry?

Pass `functionId` and `metadata` in `experimental_telemetry` to name the call and add custom key and value pairs. The SDK adds them to the spans it creates. Use this to tag calls with a feature name or a prompt version, so you can filter them later.

```javascript
const result = await generateText({
  model,
  prompt,
  experimental_telemetry: {
    isEnabled: true,
    functionId: "ticket-summary",
    metadata: { promptVersion: "v7" },
  },
});
```

## 64: How do you avoid logging secrets in tool arguments?

Do not record the whole argument object. Build the attributes from an allowlist of safe fields, such as the query text or the record type, and drop everything else. Treat any field that might hold a token, password or key as secret, even if it looks harmless.

## 65: How do you set head sampling in the Node SDK?

Pass a sampler to the tracer provider. The `ParentBasedSampler` respects the decision made by the calling service, and a `TraceIdRatioBasedSampler` keeps a fixed share of new traces. Setting both gives you a predictable rate for the root traces.

```javascript
import {
  ParentBasedSampler,
  TraceIdRatioBasedSampler,
} from "@opentelemetry/sdk-trace-base";

const sampler = new ParentBasedSampler({
  root: new TraceIdRatioBasedSampler(0.1),
});
```

## 66: How do you keep every failed trace while sampling the rest?

Use tail-based sampling in the OpenTelemetry Collector, which has a `tail_sampling` processor in the contrib distribution. It waits until a trace is complete and then applies policies, such as keeping all traces with an error status or a latency above a limit. Keep in mind that the collector has to see all spans of a trace, so you need to route them to the same instance.

## 67: How do you debug an agent stuck in a loop using traces?

Find runs with a high step count or a long duration, then open one and look at the repeated spans. Check the tool name, the arguments and the results of the repeated calls. Usually the tool returns the same unhelpful result, the model does not see an error, or the stop condition never becomes true.

## 68: How do you find which prompt version caused a regression?

Store a prompt version on every model span or on the root span, such as `app.prompt.version`. Then compare the quality scores or error rates for each version over the same time window. A change in the scores that lines up with a version change is strong evidence.

## 69: How do you connect user feedback to a trace?

When the user gives feedback, send the trace ID or the root span ID with the feedback event. Your backend or the tracing tool's API can then attach a score to that trace. Make sure the frontend gets the trace ID from your API response, or the link is lost.

## 70: How do you set up an online evaluation on production traces?

Pick a sample of traces, such as 5 percent of successful runs and all failed runs. Send each sampled output with its input and context to a judge prompt or rule set, and write the score back to the trace. Track the score trend and set an alert when it drops.

## 71: How do you compare two model versions using traces?

Tag each run with the model or prompt version, then run both versions on the same set of inputs and compare the scores, latency, token use and cost. Looking at traces for the runs where the two versions disagree shows you the reason for the difference. Keep the test inputs fixed so the comparison is fair.

## 72: How do you trace a streamed model response?

Start the span when the request is sent and end it when the stream finishes, not when the first chunk arrives. Record the time to first token as an event or attribute, and record the final token counts from the last chunk or usage report. If the stream fails in the middle, set the error status on the span.

## 73: How do you measure time to first token in a span?

Note the time when the request starts, then add an event with the time at the first chunk. The difference is the time to first token. Put it in an attribute so you can build a histogram, since averages hide slow starts.

```javascript
const startedAt = performance.now();
let firstChunkAt = null;

for await (const chunk of stream) {
  if (firstChunkAt === null) {
    firstChunkAt = performance.now();
    span.addEvent("first_token");
    span.setAttribute(
      "app.llm.time_to_first_token_ms",
      firstChunkAt - startedAt,
    );
  }
}
```

## 74: How should a tool span record a tool that returns an error message?

Some tools return an error string instead of throwing. Your code should check the result and mark the span as error when the tool reports a failure. Otherwise the span says ok, and the dashboard misses the failure rate.

## 75: How do you test that your instrumentation works?

Use an in-memory span exporter in your test setup, such as `InMemorySpanExporter` from the SDK trace base package. Run the agent code, then read the finished spans and check the names, parents and attributes. This catches broken instrumentation before it reaches production.

## 76: How do you run an OpenTelemetry Collector with an agent app?

Run the collector as a sidecar, a daemon or a separate service, and point your app's OTLP exporter at its endpoint. The collector config lists receivers (OTLP), processors (batch, redaction, sampling) and exporters (your backend). Changing the backend then means editing the collector config, not the app.

## 77: Why use a collector instead of exporting spans straight from the app?

A collector lets you change backends, add redaction and sampling in one place, and buffer data when a backend is slow. It also keeps API keys for vendors out of every app. Direct export is simpler for a small project, but it spreads that logic across each service.

## 78: How do you redact PII before spans leave the process?

Apply redaction at the point you set the attributes, for example by passing prompt text through a function that masks emails and phone numbers. A span processor can also change data, but attributes on a finished span are read-only in the SDK, so do not rely on `onEnd`. Use a collector redaction processor as a second layer for anything that slips through.

## 79: What is cardinality and why can it break metrics?

Cardinality is the number of distinct values a label can take. If you use user IDs or trace IDs as metric labels, every user creates a new time series, and the metrics backend slows down or costs a lot. Keep IDs in traces and use only small sets of values, such as model name or tool name, as metric labels.

## 80: Which data belongs in metrics and which in traces?

Metrics hold counts, sums and histograms with low-cardinality labels, such as tokens per model per minute. Traces hold the full detail of one run, including IDs, prompts and tool results. Put a value in a metric when you want to alert on it or chart it over time, and in a trace when you want to read it for one request.

## 81: How do you track cost per user or per tenant?

Store the cost on each model span and the tenant ID on the root span. Then group by tenant in the tracing backend or in a billing job that reads the traces. Do not use the tenant ID as a metric label if you have many tenants, because of cardinality.

## 82: How do you alert on a spike in token spend?

Export token counts as a metric with model and feature as labels, then set an alert on the rate of change over a rolling window. Compare against a baseline, not a fixed number, because traffic changes over the week. When the alert fires, open traces from the same window to see which feature or user caused it.

## 83: How do you show a retry in an agent trace?

Create a new span for each attempt, and link them to a common parent, such as the step that is retrying. Record the attempt number and the reason for the retry as attributes. This lets you see how many attempts each step needed and how long the retries added.

## 84: How do you record a guardrail decision in a trace?

Wrap the guardrail check in its own span, and store the guardrail name, the result (pass or block) and any reason as attributes. The OpenAI Agents SDK does this with guardrail spans. Recording the decision lets you count blocked requests and find guardrails that block too often.

## 85: How do you trace a handoff between agents?

In a multi-agent system, each agent run should be a span under the same trace, and each handoff should be a span or event that names the source and target agent. The OpenAI Agents SDK records handoff spans for this. The trace then shows the full path a request took through the agents.

## 86: How do you read a trace tree for a failed run?

Start at the root span and check its status and final output. Then walk down the tree to the first span that failed or produced a bad output, because later spans often just inherit the problem. Look at the inputs of that span to see what the model or tool saw.

## 87: What is a prompt registry and how does it connect to traces?

A prompt registry is a store of prompt templates with names and versions. Your app loads a version by name and records the name and version on each span. Then you can filter traces by prompt version, which is what most teams need when they debug a regression.

## 88: How do you version prompts so traces show the version?

Keep prompts in a file or registry with a version field, and pass the version into the function that builds the messages. Add it as an attribute on the model span or as metadata in the tracing tool. Bump the version on every change, even small ones, so you can tell runs apart.

## 89: How do you capture a retrieval step in a RAG agent trace?

Create a retrieval span before the search call, then record the query, the number of documents returned, the top scores and the latency. Store document IDs rather than full text, to keep the trace small and avoid leaking content. The span sits under the agent step that needed the context.

## 90: How do you measure retrieval quality from traces?

Log the retrieved document IDs and the final answer, then run an evaluator that checks whether the answer used the right documents. You can also record a hit rate when you know the correct document for a query, from a labeled set. Low scores with good answers, or the reverse, point to a retrieval or grading problem.

## 91: How do you trace parallel tool calls in one model step?

When the model asks for several tools in one step, start one tool span per call, all as children of the same model span. Run them in parallel with `Promise.all`, and let each span end when its call ends. The timeline then shows the calls overlapping, which tells you whether parallelism helped.

## 92: How do you record a model fallback in a trace?

When the primary model fails and the app uses a backup, record both attempts. Add a span event or attribute such as `app.fallback.used` with the reason, and set `gen_ai.response.model` to the model that answered. This shows how often you fall back and whether the backup gives worse results.

## 93: How do you find slow tools in a dashboard?

Build a latency histogram per tool name from the tool spans, and look at the p95 and p99 values. Sort the tools by their share of total run time, because a fast tool called ten times can matter more than one slow call. Click through to sample traces for the slowest tool.

## 94: How do you measure the task success rate of an agent?

Define what success means for each task type, such as "the ticket was closed without a human" or "the answer matched the reference". Record a success score on each run from a user action or an evaluator. Track the rate over time and split it by task type, so a drop in one area is not hidden by good results in another.

## 95: How do you build a golden dataset from traces?

Filter traces for the cases you care about, such as failures, low scores or high-value customers. Copy the inputs and the reviewed outputs into a dataset, removing personal data first. Tools like LangSmith and Langfuse have features for adding runs to a dataset from the UI.

## 96: How do you keep observability overhead low in a busy Node.js service?

Use the batch span processor, keep attributes short, avoid storing big payloads on spans, and apply sampling to high-volume routes. Measure the cost of the instrumentation with a load test before and after. Most of the overhead comes from large attributes and synchronous exporters, not from span creation.

## 97: What should you check before using OpenTelemetry in an Edge runtime?

Edge runtimes such as some serverless edge platforms do not support the full Node.js SDK or the same async context APIs. Check the runtime notes of your framework and the SDK before you add tracing. Some teams use a lighter client that sends spans over OTLP HTTP and skip the full SDK.

## 98: How do you delete a user's trace data on request?

Store the user ID on traces in a field you can search, then use the tracing vendor's deletion API or a scheduled job to remove matching traces. Check that backups and the collector's buffers are covered too. Keep a record that the deletion happened, without the content.

## 99: Why set a retention policy for traces?

Traces contain sensitive data, and keeping them forever raises risk and cost. A retention policy, such as 30 days for full traces and 1 year for aggregated metrics, limits the data you hold. Set it in the tracing backend and document it for your privacy team.

## 100: How would you choose between Langfuse, LangSmith, Phoenix and Helicone for a team?

Start with the needs: whether you want self-hosting, whether you need a proxy or an SDK, how strong the evaluation and dataset features are, and what your data policy allows. Test two candidates with real traces for a week and check the export options, so you can switch later. Also check the price at your expected trace volume, since it often grows faster than teams expect.

# Advanced Questions (101-150)

## 101: How would you design the span hierarchy for a multi-agent system with retries and tools?

Use one trace per user request, with the orchestrator run as the root span. Each sub-agent run is a child span, each model call and tool call is a child of its agent, and each retry is its own span under the step that retried. Keep names and attribute keys the same across agents, so a single query can filter the whole tree. This shape keeps the cost roll-up and the error path easy to read.

## 102: How does trace context move through a message queue?

A queue breaks the normal parent-child chain because the consumer may run much later. You inject the trace context into the message headers at publish time, then extract it in the consumer and start a span from it. OpenTelemetry messaging conventions describe the attribute names for the queue spans.

## 103: When should you use span links instead of parent-child spans?

Use a span link when a span is caused by or related to another span, but does not sit inside its time range. Examples are a batch job that processes many requests, or an agent run that resumes after a human approval hours later. A link keeps the relationship without forcing a false parent.

## 104: How do you model an agent run that lasts for hours?

A single root span that stays open for hours is hard to export, because many backends drop spans that never end. Split the run into a series of shorter spans, one per step or per resume, and link them with a shared session or run ID. Record checkpoints so each part can end on its own.

## 105: How do you keep trace context in async generators and streams?

Node keeps the active context across awaits, but a stream consumed in another place or a callback from an old library can lose it. Start the span before you create the generator and end it when the generator finishes. If the consumer runs in a different async scope, bind the context explicitly with `context.with` around the consumer.

## 106: How do you design tail-based sampling that keeps the expensive or slow traces?

Set policies in order: keep every trace with an error, keep traces above a latency limit, keep traces above a cost or token limit, and sample the rest at a low rate. Tail-based sampling needs all spans of a trace in one place, so you need load balancing by trace ID in front of the collectors. Watch memory use, because the collector holds traces until the decision wait ends.

## 107: How do you avoid counting tokens twice when a framework and your code both record usage?

Pick one layer as the source of truth for usage, usually the layer that talks to the provider. If a framework adds its own spans with usage, either disable its usage attributes or tag your spans with a source field. Then sum only one source in your dashboards, and test the total against the provider's billing report.

## 108: How do you make sure PII redaction happens before data leaves the service, and what can still leak?

Redact in the app before attributes are set, and again in the collector as a backup. Leaks often come from places you do not expect: exception messages that include the prompt, tool result payloads, error objects with headers, and logs printed next to the span. Review each place where your code reads user text, and check the collector config in a test environment with fake PII.

## 109: How do you prove that your redaction policy works?

Write tests that send canary strings, such as a fake email address and a fake card number, through the agent with tracing turned on. Then read the exported spans and assert that the canaries are gone. Run this test in CI, so a new tool or prompt that leaks data breaks the build.

## 110: How does the GenAI convention handle message content?

The GenAI spec treats prompts, completions and tool arguments as sensitive, so instrumentations do not capture them by default in many cases, or capture them only when you opt in. The exact switch depends on the library and the spec version. Read the current spec before you decide what to turn on in production, and document the choice for your privacy review.

## 111: How do you design online evals with a judge model and keep the cost under control?

Sample a fixed share of production traces, and put the judge on a queue so it never slows the user request. Use a small judge for simple checks, and a larger judge only for the sampled runs that a cheap check flagged. Record the judge's own token use as traces too, so you can see what evaluation costs.

## 112: What biases does an LLM judge have and how do you calibrate it?

LLM judges tend to prefer longer answers, answers that look confident, and answers similar to their own style. They can also change scores when the order of options changes. Calibrate by labeling a set of runs by hand, measuring the agreement with the judge, and adjusting the rubric or the judge model until the agreement is acceptable.

## 113: How do you feed a human review queue from traces?

Use rules to pick runs for review, such as a negative user score, a tool error or an evaluator that is unsure. Add those runs to a queue with the trace link and the reviewer's form. Store the reviewer's label on the trace, so it can later become part of a golden dataset.

## 114: How do you detect agent drift over time from traces?

Track a small set of stable signals per week: average steps per run, tool call mix, token counts, refusal rate, evaluator score and user feedback. Compare the current window to a fixed baseline. Changes in the tool mix or step count often show drift before quality scores do.

## 115: How do you build a replay harness from recorded traces?

Record the model inputs, the model settings, the tool inputs and the tool outputs for each run. The replay harness feeds the recorded tool outputs back to the agent instead of calling the real tools, and runs the agent with the same model settings. Non-determinism remains, so run each replay several times and compare the distributions, not single results.

## 116: What is counterfactual evaluation of a prompt change?

Counterfactual evaluation asks what would have happened if the agent had used a different prompt, using recorded runs. You replay the same inputs and recorded tool results with the new prompt, then compare the outputs and scores. It is cheaper than a live test, but the recorded tool results may not match what a new path would have produced.

## 117: How would you instrument an agent that calls MCP tools across processes?

Create a client span for each MCP request and inject the trace context into the request metadata, so the MCP server can continue the trace. The server creates a server span as a child of the client span. Use the tool name as the span name and record the server name, so you can see slow servers.

## 118: How do you set cost and latency objectives for an agent?

Define objectives per task type, such as "p95 under 8 seconds and cost under 0.02 dollars per resolved ticket". Use histograms and per-run totals from traces to compute the value over a window. Alerts should fire on the objective, not on single slow runs, so a noisy outlier does not wake the team.

## 119: How do you count prompt caching in token and cost accounting?

Providers report cached input tokens separately, often at a lower price, and some report cache writes at a higher price. Record each category as its own attribute and price it with the right rate. If you only count total input tokens, your cost estimate will be too high for cached traffic.

## 120: How do you attribute cost when an agent fans out to parallel sub-agents?

Each sub-agent's model spans carry their own token counts, so sum them by the root trace ID to get the run total. Watch for double counting if the orchestrator also records the sub-agent totals. Store the cost per sub-agent so you can see which branch made the run expensive.

## 121: How do you choose histogram buckets for agent latency?

Agent latency has a long tail, from one second for a simple answer to minutes for a long tool chain. Use buckets that cover that range on a log-like scale, and add boundaries around your SLO values, such as 2, 5, 10 and 30 seconds. Check the buckets against real data after a week, because bad buckets hide the important part of the distribution.

## 122: How do you scale an observability pipeline for millions of spans a day?

Use batching and compression in the exporter, run collectors as a horizontally scaled tier, and load balance by trace ID when you use tail sampling. Keep span attributes small and drop what you do not query. Set quotas per service, so one noisy service cannot fill the pipeline for others.

## 123: How do you handle observability in a multi-tenant SaaS product?

Put the tenant ID on the root span and use it to filter data in the query layer, so a support engineer only sees the tenant they are allowed to see. Use separate projects or keys per tenant if the vendor supports them and your contracts require it. Access to raw trace content should be logged and limited to people who need it.

## 124: How do you use traces to respond to an incident where agents took wrong actions?

First, stop or limit the affected agent or tool, then find the affected trace IDs with the tool name and the time window. Read the traces to see the input that triggered the action and the decision path. Once the cause is known, add a check or guardrail, add the cases to a golden dataset and write a short incident note with the trace links.

## 125: How do you make trace data useful for audit without storing raw content?

Store the decision path, the tool names, the policy checks, the approval events and the IDs of inputs and outputs, but not the full text. Put the raw content in a separate store with stricter access and a shorter retention period, and link it by ID. Auditors can then verify what happened without seeing personal content by default.

## 126: How do you trace streamed partial results from a long tool?

Create one tool span for the whole call, and add events for each partial result with a counter or the byte size, not the full content. Record the final status when the stream ends or breaks. This gives you the timing of the progress without storing every chunk.

## 127: How do you handle clock skew and span ordering?

Span times come from each host's clock, so spans from different machines can appear out of order. Check the host clocks with NTP and monitor drift. When you read a trace, trust the parent-child structure more than exact timestamps across hosts.

## 128: How do you protect your code from changes in the GenAI conventions?

Wrap the instrumentation in one small module that maps your internal names to the current `gen_ai.*` attribute names. When the spec changes, you update that module, not every call site. Keep a test that checks the attribute names, so an upgrade does not silently drop data.

## 129: How do you write a span processor that adds tenant tags safely?

Read the tenant ID from the active context or from the root span at span start, and set it in `onStart`, where attributes can still be added. Do not trust a tenant value sent by the client, and take it from your authenticated session. Keep the processor small, and test that spans without a tenant are flagged, not silently exported.

## 130: How do you trace reasoning or thinking tokens?

Some providers report reasoning tokens as a separate count, and some hide the reasoning text. Record the reasoning token count as its own attribute, and do not add it twice to the output count if the provider already includes it. Check the provider's usage fields in the current docs, because the names differ between providers.

## 131: How do you use traces to detect prompt injection?

Mark tool results and retrieved documents as untrusted in the trace, then run a classifier or rule set over them and record the verdict as an attribute. Look for runs where a tool result led to a sensitive tool call soon after. Traces alone do not stop injection, but they show the path an attack took so you can add a guardrail.

## 132: How do you find tool selection errors from traces?

Compare the tool the model chose with the expected tool for a labeled set of inputs, or flag runs where the model called a tool and got an error or an empty result, then called another tool to fix it. Count the tool calls per run by name. Patterns like "always picks search before the database" are easy to see in aggregate.

## 133: How do you detect context window overflows or truncation in traces?

Record the input token count against the model's context limit on each model span, and add a flag when the prompt is cut or summarized. Check for finish reasons that say the output was cut because of the length limit. These events often explain answers that stop in the middle.

## 134: How do you turn production failures into a regression test suite?

Export the failing runs with their inputs and tool results, remove personal data, and add the cases to a dataset with the expected behavior. Run the dataset on every change to the prompt, the tools or the model. Keep the suite small and fast, and add new cases after each incident.

## 135: How do you run an A/B test of two agent versions using traces?

Assign each user session to one version with a stable hash, and record the version on the root span. Compare the success scores, cost, latency and user actions for the two groups over the same period. Check that the groups are balanced in the kind of tasks they get, because a skewed mix can fake a win.

## 136: What is the observer effect in agent tracing and how do you limit it?

Observability adds work: it takes CPU time, memory and network calls, and large attributes can slow a request. It can also change behavior if your code reads from the telemetry objects. Limit it with small attributes, batching, async export and sampling, and measure latency with tracing on and off.

## 137: How do you handle very large tool results in spans?

Store a truncated preview on the span, such as the first few kilobytes, and put the full payload in a blob store. Record the blob reference as an attribute, so you can open the full result when needed. Check that the blob store has the same access rules as the trace store.

## 138: How do you instrument background or cron agents without a request context?

Start a root span at the beginning of each scheduled job, with the job name and run ID as attributes. Do not reuse a long-lived span across runs, because the trace would grow without limit. Add the schedule and the run ID to the metrics, so you can see missed or late runs.

## 139: How would you explain an agent cost increase to a finance team?

Break the increase down with traces: which model, which feature, which tenant and which step changed in token count. Show the before and after numbers for the same traffic, and separate volume effects from per-run cost effects. Give a short list of causes, such as a longer prompt or more steps, with the trace examples as evidence.

## 140: How do you handle drift in the judge model when the provider updates it?

Pin the judge to a specific model version where the provider allows it, and record the judge version on each score. Before you move to a new judge, run both judges on a labeled set and compare the scores. Keep the old scores, so trend charts show a break at the change rather than a false improvement.

## 141: How do you version the trace schema?

Put a schema version attribute on the root span, and change it when you rename or remove attributes. Keep old and new names for a short period when you can, so dashboards keep working. Write the changes down in a short changelog that the dashboard owners can read.

## 142: How do you choose between SDK instrumentation, a sidecar collector and a proxy for capturing agent data?

SDK instrumentation sees the whole agent run, including tools, retrieval and guardrails, so it gives the most detail. A proxy only sees model requests, but it needs no code changes and works for many apps at once. A sidecar or collector helps with redaction and routing. Many teams start with a proxy for quick wins and move to SDK spans when they need the full run.

## 143: What are the failure modes of proxy-based capture?

A proxy adds latency and becomes a single point of failure if it is down or slow. It sees only the requests that go through it, so calls made by other libraries or direct clients are missing. It also needs the provider's keys or a gateway key, which adds a security surface.

## 144: How do you scan a trace store for leaked secrets?

Run a secret scanner over exported spans on a schedule, using patterns for API keys, tokens and private keys. Report the matches with the trace ID, but do not print the secret. Fix the source in the instrumentation and then delete the affected traces.

## 145: How do you measure the quality of your observability itself?

Measure coverage: the share of agent runs that have a root span, all model spans with token counts, and an end status. Track missing attributes and dropped spans from the exporter metrics. A dashboard for these numbers shows when a deploy broke the instrumentation.

## 146: Walk through how you would debug a bad answer from a user, using a trace.

Start with the trace ID from the user report and open the root span to read the final output and status. Then move down the tree to the first step where the state went wrong, such as a bad search result, a wrong tool argument or a misread tool output. Reproduce that step with the recorded inputs, fix the cause, and add the case to the golden dataset so it stays fixed.

## 147: Token costs doubled after a deploy. How do you investigate?

Compare the token counts per model and per feature for the hour before and after the deploy, using the traces or the metrics. Check whether the number of steps per run changed, whether prompts got longer, or whether a retry loop started. Once you know which step changed, look at a few traces from that step and check the diff of the prompt or tool result.

## 148: An agent keeps calling the same tool with the same arguments. How do you instrument and alert on it?

Add an attribute with a hash of the tool name and arguments on each tool span, and count repeats within one run. Alert when a run has more than a set number of identical calls, or when the repeat rate for a tool rises across runs. Store the loop reason, such as the same error text, so you know why the model kept going.

## 149: Design observability for a customer support agent that handles personal data.

Redact personal data before spans are set, and keep raw content in a separate store with stricter access. Put the tenant, the agent version and the tool calls on each trace, and use scores from evaluators and customer feedback on each run. Set retention to match the privacy policy, and make deletion requests delete both the trace and the raw content.

## 150: How would you roll out agent observability across a company with many teams?

Start with a shared set of attribute names, a small library that wraps the instrumentation and a central collector. Pick one pilot team, measure coverage and overhead, and fix the problems before the next team joins. Give each team a dashboard template and an on-call runbook, and review the data policy with security before you turn on content capture for anyone.
