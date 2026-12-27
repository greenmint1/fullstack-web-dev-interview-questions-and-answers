# OpenTelemetry JS SDK Interview Questions and Answers

_Last updated: December 11, 2026_

This file has 150 questions about the OpenTelemetry JavaScript SDK: 50 easy, 50 moderate and 50 advanced. The answers target the 2.x generation of the stable JavaScript packages (for example `resourceFromAttributes` instead of the removed `Resource` class), and they note where the logs packages are still experimental. Examples use JavaScript and Node.js, with TypeScript only where the Next.js `instrumentation.ts` file needs it.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is OpenTelemetry?](#1-what-is-opentelemetry)
- [2: What are the signals in OpenTelemetry?](#2-what-are-the-signals-in-opentelemetry)
- [3: What is the difference between the OpenTelemetry API and the SDK?](#3-what-is-the-difference-between-the-opentelemetry-api-and-the-sdk)
- [4: Why should a library depend only on @opentelemetry/api?](#4-why-should-a-library-depend-only-on-opentelemetryapi)
- [5: What happens if an application calls the API but never registers an SDK?](#5-what-happens-if-an-application-calls-the-api-but-never-registers-an-sdk)
- [6: Which packages does a Node.js application install to export traces?](#6-which-packages-does-a-nodejs-application-install-to-export-traces)
- [7: What is a tracer provider?](#7-what-is-a-tracer-provider)
- [8: What is a meter provider?](#8-what-is-a-meter-provider)
- [9: What is a logger provider, and is the logs API stable?](#9-what-is-a-logger-provider-and-is-the-logs-api-stable)
- [10: What is a span?](#10-what-is-a-span)
- [11: What is a trace?](#11-what-is-a-trace)
- [12: How do you get a tracer in JavaScript?](#12-how-do-you-get-a-tracer-in-javascript)
- [13: How do you create a span with startActiveSpan?](#13-how-do-you-create-a-span-with-startactivespan)
- [14: What is the difference between startSpan and startActiveSpan?](#14-what-is-the-difference-between-startspan-and-startactivespan)
- [15: How do you set attributes on a span?](#15-how-do-you-set-attributes-on-a-span)
- [16: What are span events, and how do you add one?](#16-what-are-span-events-and-how-do-you-add-one)
- [17: How do you set the status of a span?](#17-how-do-you-set-the-status-of-a-span)
- [18: How do you record an exception on a span?](#18-how-do-you-record-an-exception-on-a-span)
- [19: Why must a span be ended?](#19-why-must-a-span-be-ended)
- [20: What are the span kinds?](#20-what-are-the-span-kinds)
- [21: What is a span link, and when do you use one?](#21-what-is-a-span-link-and-when-do-you-use-one)
- [22: What is a resource in OpenTelemetry?](#22-what-is-a-resource-in-opentelemetry)
- [23: What is the difference between a resource attribute and a span attribute?](#23-what-is-the-difference-between-a-resource-attribute-and-a-span-attribute)
- [24: How do you set the service name?](#24-how-do-you-set-the-service-name)
- [25: What is OTLP?](#25-what-is-otlp)
- [26: What is an instrumentation scope?](#26-what-is-an-instrumentation-scope)
- [27: What is the difference between a counter and an up-down counter?](#27-what-is-the-difference-between-a-counter-and-an-up-down-counter)
- [28: What is a histogram used for?](#28-what-is-a-histogram-used-for)
- [29: What is an observable instrument?](#29-what-is-an-observable-instrument)
- [30: What is context in OpenTelemetry?](#30-what-is-context-in-opentelemetry)
- [31: How do you read the active span?](#31-how-do-you-read-the-active-span)
- [32: How does context.with work?](#32-how-does-contextwith-work)
- [33: What is a context manager?](#33-what-is-a-context-manager)
- [34: What is AsyncLocalStorage, and why does OpenTelemetry use it on Node.js?](#34-what-is-asynclocalstorage-and-why-does-opentelemetry-use-it-on-nodejs)
- [35: What is context propagation?](#35-what-is-context-propagation)
- [36: What is the W3C traceparent header?](#36-what-is-the-w3c-traceparent-header)
- [37: What is the W3C baggage header?](#37-what-is-the-w3c-baggage-header)
- [38: What is the difference between baggage and span attributes?](#38-what-is-the-difference-between-baggage-and-span-attributes)
- [39: How do you inject trace context into an outgoing request?](#39-how-do-you-inject-trace-context-into-an-outgoing-request)
- [40: How do you extract trace context from an incoming request?](#40-how-do-you-extract-trace-context-from-an-incoming-request)
- [41: What is a propagator?](#41-what-is-a-propagator)
- [42: What does OTEL_PROPAGATORS control?](#42-what-does-otel_propagators-control)
- [43: What is a sampler?](#43-what-is-a-sampler)
- [44: What is the difference between head sampling and tail sampling?](#44-what-is-the-difference-between-head-sampling-and-tail-sampling)
- [45: What does ParentBasedSampler do?](#45-what-does-parentbasedsampler-do)
- [46: What does TraceIdRatioBasedSampler do?](#46-what-does-traceidratiobasedsampler-do)
- [47: What is a span processor?](#47-what-is-a-span-processor)
- [48: What is the difference between BatchSpanProcessor and SimpleSpanProcessor?](#48-what-is-the-difference-between-batchspanprocessor-and-simplespanprocessor)
- [49: What is an exporter?](#49-what-is-an-exporter)
- [50: Which environment variables configure the Node.js SDK?](#50-which-environment-variables-configure-the-nodejs-sdk)

### Moderate Questions (51-100)

- [51: How do you load instrumentation before your application code with --import?](#51-how-do-you-load-instrumentation-before-your-application-code-with---import)
- [52: How do you load instrumentation with --require in CommonJS?](#52-how-do-you-load-instrumentation-with---require-in-commonjs)
- [53: How do you set up NodeSDK?](#53-how-do-you-set-up-nodesdk)
- [54: What does getNodeAutoInstrumentations do?](#54-what-does-getnodeautoinstrumentations-do)
- [55: How do you disable a noisy auto-instrumentation?](#55-how-do-you-disable-a-noisy-auto-instrumentation)
- [56: How do you stop health check requests from creating spans?](#56-how-do-you-stop-health-check-requests-from-creating-spans)
- [57: Does auto-instrumentation work with ES modules?](#57-does-auto-instrumentation-work-with-es-modules)
- [58: How do you create a counter and record a value?](#58-how-do-you-create-a-counter-and-record-a-value)
- [59: How do you create an observable gauge?](#59-how-do-you-create-an-observable-gauge)
- [60: How do you create a histogram and choose bucket boundaries?](#60-how-do-you-create-a-histogram-and-choose-bucket-boundaries)
- [61: What is a view, and why would you configure one?](#61-what-is-a-view-and-why-would-you-configure-one)
- [62: How do you export metrics over OTLP HTTP?](#62-how-do-you-export-metrics-over-otlp-http)
- [63: How do you configure PeriodicExportingMetricReader?](#63-how-do-you-configure-periodicexportingmetricreader)
- [64: How do you export traces over OTLP gRPC?](#64-how-do-you-export-traces-over-otlp-grpc)
- [65: How do you configure the OTLP endpoint and headers?](#65-how-do-you-configure-the-otlp-endpoint-and-headers)
- [66: How do you correlate Pino logs with traces?](#66-how-do-you-correlate-pino-logs-with-traces)
- [67: How do you correlate Winston logs with traces?](#67-how-do-you-correlate-winston-logs-with-traces)
- [68: How do you emit a log record through the Logs API?](#68-how-do-you-emit-a-log-record-through-the-logs-api)
- [69: How do you configure a ratio sampler for a service?](#69-how-do-you-configure-a-ratio-sampler-for-a-service)
- [70: How do you tune BatchSpanProcessor?](#70-how-do-you-tune-batchspanprocessor)
- [71: How do you add a custom span around a database query?](#71-how-do-you-add-a-custom-span-around-a-database-query)
- [72: How do you propagate context through a message queue like BullMQ?](#72-how-do-you-propagate-context-through-a-message-queue-like-bullmq)
- [73: Does context follow timers, event emitters and callbacks?](#73-does-context-follow-timers-event-emitters-and-callbacks)
- [74: How do you add custom resource attributes without code changes?](#74-how-do-you-add-custom-resource-attributes-without-code-changes)
- [75: How do you use resource detectors?](#75-how-do-you-use-resource-detectors)
- [76: How should you name HTTP server spans?](#76-how-should-you-name-http-server-spans)
- [77: How do you keep sensitive data out of span attributes?](#77-how-do-you-keep-sensitive-data-out-of-span-attributes)
- [78: How do you turn on diagnostic logging?](#78-how-do-you-turn-on-diagnostic-logging)
- [79: How do you debug a span that never shows up in the backend?](#79-how-do-you-debug-a-span-that-never-shows-up-in-the-backend)
- [80: How do you run a local OpenTelemetry Collector for development?](#80-how-do-you-run-a-local-opentelemetry-collector-for-development)
- [81: What ports does the Collector use for OTLP?](#81-what-ports-does-the-collector-use-for-otlp)
- [82: Should the SDK send telemetry directly to a backend or through a Collector?](#82-should-the-sdk-send-telemetry-directly-to-a-backend-or-through-a-collector)
- [83: How do you add OpenTelemetry to a browser app?](#83-how-do-you-add-opentelemetry-to-a-browser-app)
- [84: How do you pass trace context from the browser to the backend?](#84-how-do-you-pass-trace-context-from-the-browser-to-the-backend)
- [85: How do you instrument fetch in the browser?](#85-how-do-you-instrument-fetch-in-the-browser)
- [86: How do you flush telemetry before a serverless function returns?](#86-how-do-you-flush-telemetry-before-a-serverless-function-returns)
- [87: Why must you await forceFlush in AWS Lambda?](#87-why-must-you-await-forceflush-in-aws-lambda)
- [88: How do you control cardinality in metric attributes?](#88-how-do-you-control-cardinality-in-metric-attributes)
- [89: Why is a user ID a bad metric attribute?](#89-why-is-a-user-id-a-bad-metric-attribute)
- [90: How do you reduce the cost of tracing in production?](#90-how-do-you-reduce-the-cost-of-tracing-in-production)
- [91: How do you test that a span was created?](#91-how-do-you-test-that-a-span-was-created)
- [92: How do you test that a metric was recorded?](#92-how-do-you-test-that-a-metric-was-recorded)
- [93: How do you isolate OpenTelemetry state between unit tests?](#93-how-do-you-isolate-opentelemetry-state-between-unit-tests)
- [94: How do you integrate OpenTelemetry with Next.js?](#94-how-do-you-integrate-opentelemetry-with-nextjs)
- [95: What does the register function do in Next.js instrumentation?](#95-what-does-the-register-function-do-in-nextjs-instrumentation)
- [96: How do you use @vercel/otel in a Next.js app?](#96-how-do-you-use-vercelotel-in-a-nextjs-app)
- [97: How do you add a custom span in a Next.js route handler?](#97-how-do-you-add-a-custom-span-in-a-nextjs-route-handler)
- [98: How do you handle the Edge runtime in Next.js instrumentation?](#98-how-do-you-handle-the-edge-runtime-in-nextjs-instrumentation)
- [99: How do you replace the removed Resource class in 2.x code?](#99-how-do-you-replace-the-removed-resource-class-in-2x-code)
- [100: How do you migrate away from the removed View and Aggregation classes?](#100-how-do-you-migrate-away-from-the-removed-view-and-aggregation-classes)

### Advanced Questions (101-150)

- [101: How does the API find the SDK at runtime?](#101-how-does-the-api-find-the-sdk-at-runtime)
- [102: Why can two copies of @opentelemetry/api cause missing spans?](#102-why-can-two-copies-of-opentelemetryapi-cause-missing-spans)
- [103: How does a library that bundles its own API copy behave?](#103-how-does-a-library-that-bundles-its-own-api-copy-behave)
- [104: How do you propagate context into a worker thread?](#104-how-do-you-propagate-context-into-a-worker-thread)
- [105: How does tail sampling differ from head sampling in practice?](#105-how-does-tail-sampling-differ-from-head-sampling-in-practice)
- [106: How do you design a sampling strategy for a high-traffic service?](#106-how-do-you-design-a-sampling-strategy-for-a-high-traffic-service)
- [107: What are exemplars, and why do they matter?](#107-what-are-exemplars-and-why-do-they-matter)
- [108: What does a span attribute cost, and how do you limit it?](#108-what-does-a-span-attribute-cost-and-how-do-you-limit-it)
- [109: How do you set span limits?](#109-how-do-you-set-span-limits)
- [110: How does BatchSpanProcessor behave under backpressure?](#110-how-does-batchspanprocessor-behave-under-backpressure)
- [111: How do you handle exporter failures and retries?](#111-how-do-you-handle-exporter-failures-and-retries)
- [112: How do you write a custom span processor?](#112-how-do-you-write-a-custom-span-processor)
- [113: How do you write a custom sampler?](#113-how-do-you-write-a-custom-sampler)
- [114: How do you write a custom propagator?](#114-how-do-you-write-a-custom-propagator)
- [115: How do you propagate context over Kafka or another message bus?](#115-how-do-you-propagate-context-over-kafka-or-another-message-bus)
- [116: When should a batch job use span links instead of parent spans?](#116-when-should-a-batch-job-use-span-links-instead-of-parent-spans)
- [117: How do you model a long-running job that outlives its request?](#117-how-do-you-model-a-long-running-job-that-outlives-its-request)
- [118: How do you shut down the SDK cleanly in Kubernetes?](#118-how-do-you-shut-down-the-sdk-cleanly-in-kubernetes)
- [119: What do the batch and memory_limiter processors do in the Collector?](#119-what-do-the-batch-and-memory_limiter-processors-do-in-the-collector)
- [120: How do you choose between histograms and summaries for latency?](#120-how-do-you-choose-between-histograms-and-summaries-for-latency)
- [121: What is the difference between delta and cumulative temporality?](#121-what-is-the-difference-between-delta-and-cumulative-temporality)
- [122: How do you keep trace IDs the same across logs, traces and metrics?](#122-how-do-you-keep-trace-ids-the-same-across-logs-traces-and-metrics)
- [123: How do you remove personal data from telemetry in the Collector?](#123-how-do-you-remove-personal-data-from-telemetry-in-the-collector)
- [124: How do you build SLO alerts from OpenTelemetry metrics?](#124-how-do-you-build-slo-alerts-from-opentelemetry-metrics)
- [125: How does clock skew affect traces?](#125-how-does-clock-skew-affect-traces)
- [126: How do you instrument a GraphQL server without flooding traces?](#126-how-do-you-instrument-a-graphql-server-without-flooding-traces)
- [127: How do you protect the OTLP receiver from abuse?](#127-how-do-you-protect-the-otlp-receiver-from-abuse)
- [128: How do you avoid double instrumentation?](#128-how-do-you-avoid-double-instrumentation)
- [129: How do you write a custom instrumentation for a library?](#129-how-do-you-write-a-custom-instrumentation-for-a-library)
- [130: What does a patch function do in a custom instrumentation?](#130-what-does-a-patch-function-do-in-a-custom-instrumentation)
- [131: How do you trace async iterators and streams?](#131-how-do-you-trace-async-iterators-and-streams)
- [132: How do you record event loop delay with OpenTelemetry?](#132-how-do-you-record-event-loop-delay-with-opentelemetry)
- [133: How do you avoid creating spans in a hot loop?](#133-how-do-you-avoid-creating-spans-in-a-hot-loop)
- [134: How do you run OpenTelemetry across a monorepo with many services?](#134-how-do-you-run-opentelemetry-across-a-monorepo-with-many-services)
- [135: How do you keep OpenTelemetry package versions consistent?](#135-how-do-you-keep-opentelemetry-package-versions-consistent)
- [136: How do you use the logs signal safely in production?](#136-how-do-you-use-the-logs-signal-safely-in-production)
- [137: How do you migrate from OpenTracing or OpenCensus?](#137-how-do-you-migrate-from-opentracing-or-opencensus)
- [138: How do you choose between OTLP and a vendor-specific exporter?](#138-how-do-you-choose-between-otlp-and-a-vendor-specific-exporter)
- [139: How do you trace a request across a service mesh?](#139-how-do-you-trace-a-request-across-a-service-mesh)
- [140: How do you return the trace ID in an HTTP error response?](#140-how-do-you-return-the-trace-id-in-an-http-error-response)
- [141: How do you name spans consistently across services?](#141-how-do-you-name-spans-consistently-across-services)
- [142: How do you handle multi-tenant telemetry?](#142-how-do-you-handle-multi-tenant-telemetry)
- [143: How do you add a custom metric for queue depth?](#143-how-do-you-add-a-custom-metric-for-queue-depth)
- [144: How do you find a broken context in a request pipeline?](#144-how-do-you-find-a-broken-context-in-a-request-pipeline)
- [145: How do you secure the OTLP export path?](#145-how-do-you-secure-the-otlp-export-path)
- [146: How do you test a custom instrumentation package?](#146-how-do-you-test-a-custom-instrumentation-package)
- [147: How do you use OpenTelemetry in a long-running worker?](#147-how-do-you-use-opentelemetry-in-a-long-running-worker)
- [148: How do you measure the overhead of instrumentation?](#148-how-do-you-measure-the-overhead-of-instrumentation)
- [149: What should you instrument first in a legacy codebase?](#149-what-should-you-instrument-first-in-a-legacy-codebase)
- [150: How do you decide what to instrument in a large service?](#150-how-do-you-decide-what-to-instrument-in-a-large-service)

---

# Easy Questions (1-50)

## 1: What is OpenTelemetry?

OpenTelemetry is an open source observability framework from the Cloud Native Computing Foundation. It gives you vendor-neutral APIs, SDKs and a wire protocol (OTLP) for producing traces, metrics and logs. You instrument your code once and send the data to any backend that accepts OTLP, such as Jaeger, Grafana Tempo, Datadog or Honeycomb.

## 2: What are the signals in OpenTelemetry?

OpenTelemetry defines three signals: traces, metrics and logs. Traces show the path of one request across services as a tree of spans. Metrics are numeric measurements aggregated over time, such as request counts or latency histograms. Logs are timestamped records, and the logs signal lets them carry the trace ID and span ID of the request that produced them.

## 3: What is the difference between the OpenTelemetry API and the SDK?

The API (`@opentelemetry/api`) defines interfaces and no-op behavior: `trace.getTracer()`, `metrics.getMeter()` and `context` helpers. The SDK (for example `@opentelemetry/sdk-node`) implements those interfaces, samples, processes and exports the data. If no SDK is registered, the API calls do nothing, so the application still runs.

## 4: Why should a library depend only on @opentelemetry/api?

A library that ships its own SDK would force that SDK, and its exporters, on every application that uses the library. Depending only on the API keeps the library small and lets the application choose the backend and configuration. When the application registers an SDK, the library's spans and metrics flow through it automatically. When it does not, the library costs almost nothing.

## 5: What happens if an application calls the API but never registers an SDK?

The API returns a no-op tracer and no-op meter. Calls such as `tracer.startActiveSpan()` still run your callback, but the spans are not recorded or exported. This is why instrumented libraries are safe to use in applications that have not enabled telemetry.

## 6: Which packages does a Node.js application install to export traces?

A typical setup installs `@opentelemetry/sdk-node` for the `NodeSDK` bootstrap class, `@opentelemetry/auto-instrumentations-node` for automatic instrumentation, and an OTLP exporter such as `@opentelemetry/exporter-trace-otlp-http`. The `@opentelemetry/api` package is needed only in the code that creates custom spans or metrics.

```bash
npm install @opentelemetry/api @opentelemetry/sdk-node \
  @opentelemetry/auto-instrumentations-node \
  @opentelemetry/exporter-trace-otlp-http
```

## 7: What is a tracer provider?

A tracer provider is the factory that creates tracers. It holds the configuration for the trace pipeline, including the sampler, the resource and the span processors. The SDK creates one for you, and your code asks the API for a tracer by name.

## 8: What is a meter provider?

A meter provider creates meters, which in turn create metric instruments such as counters and histograms. It owns the metric readers that collect and export the data, and any views that change how instruments are aggregated.

## 9: What is a logger provider, and is the logs API stable?

A logger provider creates loggers and sends log records to log record processors and exporters. The logs API and SDK packages are still experimental in the JavaScript SDK, and they are published on the 0.x version line. Check the current upgrade guide before using them in production.

## 10: What is a span?

A span represents one unit of work, such as an HTTP handler, a database query or an outgoing call. It has a name, a start time, an end time, a status, attributes, events, links and a parent span. Spans that share a trace ID form one trace.

## 11: What is a trace?

A trace is the set of spans that share one trace ID. The spans form a tree through parent-child relationships, so you can see the full path of a request across services. The trace ID travels between services in the propagation headers.

## 12: How do you get a tracer in JavaScript?

Call `trace.getTracer()` from `@opentelemetry/api` with a name, which is usually your package or module name, and an optional version. The tracer is cheap to keep in a module-level variable.

```js
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("checkout-service", "1.0.0");
```

## 13: How do you create a span with startActiveSpan?

`tracer.startActiveSpan(name, callback)` starts a span, makes it the active span for the callback, and passes the span to the callback. You must end the span yourself. The callback can be async, and the span stays active for the awaited work.

```js
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("checkout-service");

async function chargeCard(order) {
  return tracer.startActiveSpan("charge-card", async (span) => {
    try {
      span.setAttribute("order.id", order.id);
      return await paymentClient.charge(order);
    } finally {
      span.end();
    }
  });
}
```

## 14: What is the difference between startSpan and startActiveSpan?

`startSpan` creates a span and returns it, but it does not change the active context, so child spans will not be linked to it automatically. `startActiveSpan` also sets the span as active for the duration of the callback. Use `startSpan` only when you need to pass the span context explicitly, for example when the work runs in a different context.

## 15: How do you set attributes on a span?

Call `span.setAttribute(key, value)` for one attribute, or `span.setAttributes({...})` for several. Values must be strings, numbers, booleans or arrays of those types. Use the semantic convention names where they exist, such as `http.request.method`, so backends can understand the data.

## 16: What are span events, and how do you add one?

A span event is a timestamped message attached to a span, such as "cache miss" or "retry scheduled". Call `span.addEvent(name, attributes?)`. Events are useful for marking points inside a long operation without creating a child span.

```js
span.addEvent("cache.miss", { "cache.key": key });
```

## 17: How do you set the status of a span?

Call `span.setStatus({ code: SpanStatusCode.ERROR, message })` when the operation failed. `SpanStatusCode` comes from `@opentelemetry/api`, and it has `UNSET`, `OK` and `ERROR` values. Leave the status unset for successful spans unless you need to mark them explicitly as `OK`, because instrumentation libraries usually set the status for you.

## 18: How do you record an exception on a span?

Call `span.recordException(error)` inside a `catch` block, then set the status to `ERROR`. The exception is stored as a span event with the type, message and stack trace. Recording the exception and setting the status are separate steps, and you usually need both.

```js
try {
  await run();
} catch (error) {
  span.recordException(error);
  span.setStatus({ code: SpanStatusCode.ERROR, message: error.message });
  throw error;
} finally {
  span.end();
}
```

## 19: Why must a span be ended?

A span is only exported after it ends. If you never call `span.end()`, the span never reaches the processor, and the trace shows a gap or no trace at all. Ending in a `finally` block keeps the span closed even when the code throws.

## 20: What are the span kinds?

The kinds are `SERVER`, `CLIENT`, `PRODUCER`, `CONSUMER` and `INTERNAL`, defined by the `SpanKind` enum in `@opentelemetry/api`. Server spans handle incoming requests, client spans make outgoing calls, producer and consumer spans cover messaging, and internal spans cover work that does not cross a process boundary. Auto-instrumentation sets the kind for you on HTTP and database spans.

## 21: What is a span link, and when do you use one?

A span link points to another span's context without making it a parent. Links are useful when one operation is triggered by several others, such as a batch job that processes messages from many producers. Use `links` in the span options when you start the span.

## 22: What is a resource in OpenTelemetry?

A resource describes the entity that produces telemetry, such as the service name, its version, the host and the cloud region. Every span, metric and log from the process shares the same resource. Resource attributes are set once at startup, while span attributes are set per operation.

## 23: What is the difference between a resource attribute and a span attribute?

A resource attribute describes the process, so it applies to everything the process emits, for example `service.name`. A span attribute describes one operation, for example `http.route` for one request. Put data that never changes for the process in the resource, and per-request data on the span.

## 24: How do you set the service name?

Use the `OTEL_SERVICE_NAME` environment variable, or set the `service.name` attribute on the resource. The environment variable is the simplest option for deployments. The resource approach is better when the name is computed in code.

```js
import { resourceFromAttributes } from "@opentelemetry/resources";
import {
  ATTR_SERVICE_NAME,
  ATTR_SERVICE_VERSION,
} from "@opentelemetry/semantic-conventions";

const resource = resourceFromAttributes({
  [ATTR_SERVICE_NAME]: "checkout-service",
  [ATTR_SERVICE_VERSION]: "2.4.0",
});
```

## 25: What is OTLP?

OTLP is the OpenTelemetry Protocol, the wire format used to send traces, metrics and logs from an SDK to a collector or a backend. It runs over gRPC or HTTP with protobuf or JSON payloads. Most vendors and open source backends accept OTLP directly, so it is the default exporter choice.

## 26: What is an instrumentation scope?

An instrumentation scope identifies the library or module that produced a span, metric or log record. It has a name and an optional version. You set it when you call `trace.getTracer(name, version)` or `metrics.getMeter(name, version)`, and backends use it to group telemetry by source.

## 27: What is the difference between a counter and an up-down counter?

A counter only goes up, so it suits totals such as requests served or errors seen. An up-down counter can go up and down, so it suits values such as the number of open connections or items in a queue. Both are created with `meter.createCounter()` or `meter.createUpDownCounter()`.

```js
import { metrics } from "@opentelemetry/api";

const meter = metrics.getMeter("checkout-service");
const requests = meter.createCounter("checkout.requests", {
  description: "Checkout requests",
});
const openSockets = meter.createUpDownCounter("socket.open", {
  description: "Open sockets",
});

requests.add(1, { "http.route": "/checkout" });
openSockets.add(1);
```

## 28: What is a histogram used for?

A histogram records a distribution of values, such as request durations or payload sizes. It stores counts in buckets and a sum, so backends can compute percentiles and averages. Create one with `meter.createHistogram()` and call `record(value, attributes)`.

## 29: What is an observable instrument?

An observable instrument reports values through a callback that the SDK calls at each collection interval. It suits values you read from somewhere else, such as memory usage or the size of a cache. The callback reports values with `observableResult.observe(value, attributes)`.

## 30: What is context in OpenTelemetry?

Context is an immutable bag of values that travels with the current execution, and it holds the active span and any baggage. The API exposes it through the `context` object. Context lets code deep in the call stack find the current span without you passing it through every function.

## 31: How do you read the active span?

Call `trace.getActiveSpan()`. It returns the span that is active in the current context, or `undefined` if there is none. Use it to add attributes or events to the span that an auto-instrumentation library created, for example in a middleware.

```js
import { trace } from "@opentelemetry/api";

const active = trace.getActiveSpan();
active?.setAttribute("user.tier", "pro");
```

## 32: How does context.with work?

`context.with(ctx, fn, thisArg?, ...args)` runs `fn` with `ctx` as the active context and returns the result of `fn`. Use `trace.setSpan(context.active(), span)` to build a context that contains a span. This is how you run code under a span you created with `startSpan`.

## 33: What is a context manager?

A context manager is the object that stores the active context and makes it follow asynchronous work. The SDK registers one for you. On Node.js the default is based on `AsyncLocalStorage`, and browsers use a zone-based or other implementation.

## 34: What is AsyncLocalStorage, and why does OpenTelemetry use it on Node.js?

`AsyncLocalStorage` is a Node.js API that stores data for one asynchronous chain, so the value follows promises, timers and callbacks. OpenTelemetry uses it so that the active span survives `await` and callbacks without manual passing. The `NodeSDK` sets this up by default.

## 35: What is context propagation?

Context propagation carries trace identity and baggage across process boundaries, usually in HTTP headers or message headers. The sending service writes the context into the message, and the receiving service reads it. This lets the receiving service's spans join the same trace as the caller's spans.

## 36: What is the W3C traceparent header?

`traceparent` is a standard HTTP header that carries the trace ID, the parent span ID and trace flags, for example `00-<32 hex trace id>-<16 hex span id>-01`. The default propagator for OpenTelemetry is the W3C Trace Context propagator, which reads and writes this header.

## 37: What is the W3C baggage header?

The `baggage` header carries key-value pairs that travel with the request across services, such as a tenant ID or a feature flag. Baggage is separate from the trace identity. Any service that reads it can use the values, so keep baggage small and free of secrets.

## 38: What is the difference between baggage and span attributes?

Baggage travels with the request to every downstream service, while span attributes stay on the span where you set them. Use baggage when a downstream service needs a value to make a decision or to add it to its own telemetry. Use span attributes for data that only matters to the span itself.

## 39: How do you inject trace context into an outgoing request?

Call `propagation.inject(context.active(), carrier)`, where `carrier` is a plain object of headers. Pass the headers to your HTTP client. Auto-instrumentation for common HTTP clients does this for you, so you only need manual injection for clients or protocols that are not instrumented.

```js
import { context, propagation } from "@opentelemetry/api";

const headers = {};
propagation.inject(context.active(), headers);

await fetch("https://inventory.internal/stock", { headers });
```

## 40: How do you extract trace context from an incoming request?

Call `propagation.extract(context.active(), carrier)`, where `carrier` is the incoming headers. The function returns a new context that holds the remote parent. Start your server span with that context so it becomes a child of the caller's span.

```js
import { context, propagation, trace, SpanKind } from "@opentelemetry/api";

const tracer = trace.getTracer("inventory-service");

function handle(req) {
  const parentCtx = propagation.extract(context.active(), req.headers);
  return tracer.startActiveSpan(
    "GET /stock",
    { kind: SpanKind.SERVER },
    parentCtx,
    (span) => {
      try {
        return getStock(req);
      } finally {
        span.end();
      }
    },
  );
}
```

## 41: What is a propagator?

A propagator knows how to write and read context in a carrier, which is usually a set of headers. The W3C Trace Context propagator handles `traceparent` and `tracestate`, and the W3C Baggage propagator handles `baggage`. Composite propagators combine several of them.

## 42: What does OTEL_PROPAGATORS control?

`OTEL_PROPAGATORS` is a comma-separated list of propagators that the SDK registers. The default is `tracecontext,baggage`. Add `b3` or `jaeger` only if some of your services still use those formats, because every extra format adds headers and can break correlation with services that do not read it.

## 43: What is a sampler?

A sampler decides whether a new trace is recorded and exported. Sampling reduces cost and volume, but a dropped trace can not be recovered later. The sampler runs when the root span starts, and child spans follow the decision of their parent.

## 44: What is the difference between head sampling and tail sampling?

Head sampling decides at the start of a trace, before it is known whether the request was slow or failed. Tail sampling decides after the trace completes, so it can keep every error or slow trace. Head sampling runs in the SDK, while tail sampling usually runs in the OpenTelemetry Collector.

## 45: What does ParentBasedSampler do?

`ParentBasedSampler` follows the sampling decision of the remote or local parent when there is one, and uses a root sampler for new traces. This keeps all services in a trace consistent. Without it, one service could drop a span that another service kept, which leaves broken traces.

## 46: What does TraceIdRatioBasedSampler do?

`TraceIdRatioBasedSampler` keeps a fixed fraction of traces, based on the trace ID. A ratio of `0.1` keeps about 10 percent of traces. Because the decision depends on the trace ID, all services make the same decision for the same trace.

## 47: What is a span processor?

A span processor receives spans when they start and end, and decides what to do with them. It usually forwards finished spans to an exporter. You can chain processors, for example to add attributes to every span, and then batch and export them.

## 48: What is the difference between BatchSpanProcessor and SimpleSpanProcessor?

`BatchSpanProcessor` queues finished spans and exports them in groups on a timer or when the queue is full. `SimpleSpanProcessor` exports each span as it ends. Use the batch processor in production because it costs far less. The simple processor is useful in tests and debugging, where you want spans to appear at once.

## 49: What is an exporter?

An exporter sends telemetry out of the process. Examples are `OTLPTraceExporter` from `@opentelemetry/exporter-trace-otlp-http` for OTLP over HTTP, the same class name from `@opentelemetry/exporter-trace-otlp-grpc` for OTLP over gRPC, and `ConsoleSpanExporter` for printing spans during development. Exporters are wrapped by span or metric processors.

## 50: Which environment variables configure the Node.js SDK?

The standard variables include `OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG`, `OTEL_PROPAGATORS`, `OTEL_RESOURCE_ATTRIBUTES` and `OTEL_LOG_LEVEL`. `NodeSDK` reads them, so you can change the setup per environment without a code change.

# Moderate Questions (51-100)

## 51: How do you load instrumentation before your application code with --import?

Put the SDK setup in its own file and start Node with `--import`. The setup must run before any library is loaded, because auto-instrumentation patches modules when they are first imported. In an ES module project, `node --import ./instrumentation.mjs server.mjs` runs the setup file first.

```bash
node --import ./instrumentation.mjs ./server.mjs
```

## 52: How do you load instrumentation with --require in CommonJS?

In a CommonJS project, use `node --require ./instrumentation.js server.js`. The file must call `sdk.start()` at its top level. The same rule applies: the file has to load before the modules you want to instrument, so `--require` is the safest way to guarantee the order.

## 53: How do you set up NodeSDK?

Create a `NodeSDK` with the trace exporter, the instrumentations and optionally the resource and metric reader, then call `sdk.start()`. Shut it down on exit so buffered telemetry is flushed. Recent versions read many options from environment variables, so the code can stay short.

```js
// instrumentation.mjs
import { NodeSDK } from "@opentelemetry/sdk-node";
import { getNodeAutoInstrumentations } from "@opentelemetry/auto-instrumentations-node";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter(),
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();

process.on("SIGTERM", () => {
  sdk.shutdown().finally(() => process.exit(0));
});
```

## 54: What does getNodeAutoInstrumentations do?

It returns the list of instrumentation packages for common Node.js modules, such as `http`, `express`, `pg`, `redis`, `pino` and `dns`. Each instrumentation wraps its module and creates spans or metrics when the module is used. You pass the list to `NodeSDK` as the `instrumentations` option.

## 55: How do you disable a noisy auto-instrumentation?

Pass a config object keyed by the package name, and set `enabled: false` for the package you want off. The filesystem and DNS instrumentations can produce many short spans, so many teams turn them off.

```js
const instrumentations = [
  getNodeAutoInstrumentations({
    "@opentelemetry/instrumentation-fs": { enabled: false },
    "@opentelemetry/instrumentation-dns": { enabled: false },
  }),
];
```

## 56: How do you stop health check requests from creating spans?

Use the `ignoreIncomingRequestHook` option of the HTTP instrumentation. It receives the request and returns `true` to skip creating a span. This keeps load balancer and Kubernetes probe traffic out of your traces and your bill.

```js
getNodeAutoInstrumentations({
  "@opentelemetry/instrumentation-http": {
    ignoreIncomingRequestHook: (req) =>
      req.url === "/healthz" || req.url === "/readyz",
  },
});
```

## 57: Does auto-instrumentation work with ES modules?

Yes, from recent versions onward. The instrumentation hooks ES module loading with `import-in-the-middle`, so the setup file must run with `--import` before the app's imports. A common failure is calling `sdk.start()` after the app has already imported Express or the database driver, which leaves those modules uninstrumented.

## 58: How do you create a counter and record a value?

Get a meter from `metrics.getMeter()`, create the counter with a name, and call `add(value, attributes)` each time the event happens. Keep the attribute set small so the number of series stays bounded.

```js
import { metrics } from "@opentelemetry/api";

const meter = metrics.getMeter("payments");
const failed = meter.createCounter("payments.failed", { unit: "{payment}" });

failed.add(1, { "payment.provider": "stripe" });
```

## 59: How do you create an observable gauge?

Create the gauge with `createObservableGauge`, then attach a callback with `addCallback`. The callback runs at each collection, so it reads the current value rather than storing a new one on each change.

```js
const queue = meter.createObservableGauge("jobs.queue.depth", {
  unit: "{job}",
});

queue.addCallback((result) => {
  result.observe(jobQueue.size());
});
```

## 60: How do you create a histogram and choose bucket boundaries?

Call `meter.createHistogram()` and call `record()` for each measurement. Use the `advice` option to pass explicit bucket boundaries that suit the expected range. The default boundaries are general purpose, so a latency histogram usually needs custom ones.

```js
const duration = meter.createHistogram("http.server.request.duration", {
  unit: "s",
  advice: {
    explicitBucketBoundaries: [
      0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5,
    ],
  },
});
```

## 61: What is a view, and why would you configure one?

A view changes how a meter provider aggregates or names an instrument. You can drop an attribute, rename a metric, change the aggregation type or set bucket boundaries for a specific instrument. Views are the tool for cutting cardinality or matching an existing dashboard without changing the code that records the metric.

## 62: How do you export metrics over OTLP HTTP?

Install `@opentelemetry/exporter-metrics-otlp-http` and create a `PeriodicExportingMetricReader` that wraps it. Pass the reader to `NodeSDK` through the `metricReader` or `metricReaders` option. Metrics are then collected on a timer and sent to the endpoint from `OTEL_EXPORTER_OTLP_ENDPOINT`.

## 63: How do you configure PeriodicExportingMetricReader?

Set `exportIntervalMillis` to control how often the reader collects and exports. The default is one minute. Shorter intervals give fresher data and more requests, and some backends bill per data point, so pick the interval with cost in mind.

```js
import { PeriodicExportingMetricReader } from "@opentelemetry/sdk-metrics";
import { OTLPMetricExporter } from "@opentelemetry/exporter-metrics-otlp-http";

const metricReader = new PeriodicExportingMetricReader({
  exporter: new OTLPMetricExporter(),
  exportIntervalMillis: 15_000,
});
```

## 64: How do you export traces over OTLP gRPC?

Install `@opentelemetry/exporter-trace-otlp-grpc` and use its `OTLPTraceExporter` as the trace exporter. The gRPC endpoint is usually port 4317, while HTTP uses 4318. Make sure the endpoint and protocol match, because gRPC clients cannot talk to an HTTP-only port.

## 65: How do you configure the OTLP endpoint and headers?

Set `OTEL_EXPORTER_OTLP_ENDPOINT` for the base URL, and `OTEL_EXPORTER_OTLP_HEADERS` for headers such as an API key. The signal-specific variants, such as `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, override the general one. Keep secrets in environment variables or a secret manager, not in source code.

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
export OTEL_EXPORTER_OTLP_HEADERS="x-api-key=$OTEL_API_KEY"
```

## 66: How do you correlate Pino logs with traces?

Auto-instrumentation includes `@opentelemetry/instrumentation-pino`, which adds `trace_id`, `span_id` and `trace_flags` to each Pino record that is written inside an active span. You do not need to pass the IDs yourself. The fields let you jump from a log line to its trace in the backend.

```js
import pino from "pino";

const logger = pino();

app.get("/orders", (req, res) => {
  logger.info({ orderCount: 3 }, "listing orders");
  res.send("ok");
});
```

## 67: How do you correlate Winston logs with traces?

Install `@opentelemetry/instrumentation-winston`, which is part of the automatic set, and it adds the trace and span IDs to each record created inside an active span. Winston is then the same as Pino from the application's point of view, and you keep logging the same way.

## 68: How do you emit a log record through the Logs API?

Get a logger from `logs.getLogger()` and call `emit()` with a severity and a body. This is the path for telemetry sent through the logs signal. The logs API is still experimental, so pin the packages you use and check the release notes before upgrading.

```js
import { logs, SeverityNumber } from "@opentelemetry/api-logs";

const logger = logs.getLogger("billing");

logger.emit({
  severityNumber: SeverityNumber.WARN,
  severityText: "WARN",
  body: "invoice retry scheduled",
  attributes: { "invoice.id": "inv_123" },
});
```

## 69: How do you configure a ratio sampler for a service?

Pass a `ParentBasedSampler` with a `TraceIdRatioBasedSampler` as the root to the SDK. Set the ratio through the environment instead of code when you can, so you can change it without a deploy. The environment variables `OTEL_TRACES_SAMPLER=parentbased_traceidratio` and `OTEL_TRACES_SAMPLER_ARG=0.1` do the same thing.

```bash
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

## 70: How do you tune BatchSpanProcessor?

The main options are `maxQueueSize`, `maxExportBatchSize`, `scheduledDelayMillis` and `exportTimeoutMillis`. Raise the queue size if you see dropped spans under bursts, and lower the delay if you need faster delivery. Larger batches cost fewer requests but use more memory, so tune them against measured load.

## 71: How do you add a custom span around a database query?

Start a span with `startActiveSpan`, record the query shape as an attribute, and end the span in a `finally` block. Avoid putting the full SQL with literal values in the span, since it can contain personal data and creates high-cardinality names.

```js
async function findUser(db, id) {
  return tracer.startActiveSpan("db.findUser", async (span) => {
    try {
      span.setAttribute("db.system", "postgresql");
      return await db.query("select * from users where id = $1", [id]);
    } finally {
      span.end();
    }
  });
}
```

## 72: How do you propagate context through a message queue like BullMQ?

Inject the active context into the job data or job options when the producer adds the job, and extract it in the worker before starting the processing span. This links the worker's span to the request that created the job. Check whether your queue library has its own instrumentation before you write this by hand.

```js
import { context, propagation } from "@opentelemetry/api";

const carrier = {};
propagation.inject(context.active(), carrier);
await queue.add("send-email", { userId, traceCarrier: carrier });
```

## 73: Does context follow timers, event emitters and callbacks?

On Node.js, `AsyncLocalStorage` follows timers, promises, `process.nextTick` and most callbacks, so the active span stays correct. Some libraries that use their own thread pools or native callbacks can lose context. When that happens, run the callback inside `context.with()` using a context you saved earlier.

## 74: How do you add custom resource attributes without code changes?

Set `OTEL_RESOURCE_ATTRIBUTES` as a comma-separated list of key=value pairs, such as `deployment.environment.name=staging,team=payments`. This works for every signal and lets platform teams add attributes at deploy time. Use it for values that describe the deployment, not per-request data.

## 75: How do you use resource detectors?

Resource detectors read values from the environment, such as the container ID, the cloud provider or the Kubernetes pod name. Select them with the `OTEL_NODE_RESOURCE_DETECTORS` environment variable, which takes names such as `env`, `host`, `os` or `process`. Detected values are merged with the resource you set in code, so check for duplicate or conflicting keys.

## 76: How should you name HTTP server spans?

Use the method and the route template, such as `GET /users/:id`, not the raw URL. Auto-instrumentation for common frameworks does this, and it sets `http.route` so the backend can group requests. Raw URLs with IDs create one span name per user, which makes grouping and aggregation useless.

## 77: How do you keep sensitive data out of span attributes?

Do not add request bodies, tokens or full query strings to spans by default. Auto-instrumentation can capture headers and query strings, so review the options and drop fields you do not need. A span processor that removes or hashes known keys is a good safety net before data leaves the process.

```js
class RedactProcessor {
  onStart() {}
  onEnd(span) {
    for (const key of ["http.request.header.authorization", "user.email"]) {
      if (span.attributes[key] !== undefined) {
        delete span.attributes[key];
      }
    }
  }
  forceFlush() {
    return Promise.resolve();
  }
  shutdown() {
    return Promise.resolve();
  }
}
```

## 78: How do you turn on diagnostic logging?

Call `diag.setLogger()` with a logger and a level. `DiagConsoleLogger` prints to the console, and `DiagLogLevel.DEBUG` shows the most detail. The same effect comes from `OTEL_LOG_LEVEL=debug`. Turn it on only while debugging, because the output is verbose.

```js
import { diag, DiagConsoleLogger, DiagLogLevel } from "@opentelemetry/api";

diag.setLogger(new DiagConsoleLogger(), DiagLogLevel.DEBUG);
```

## 79: How do you debug a span that never shows up in the backend?

Check the pipeline in order: confirm `sdk.start()` runs before the app loads, turn on debug logging, confirm the endpoint is reachable, and confirm the span was ended. Then check the sampler and whether the trace is being dropped by a collector. Using `ConsoleSpanExporter` temporarily tells you whether the SDK creates the span at all.

## 80: How do you run a local OpenTelemetry Collector for development?

Run the collector container with a config file that defines an `otlp` receiver, a `batch` processor and an exporter, such as `debug` or a backend like Jaeger. Point the SDK at it with `OTEL_EXPORTER_OTLP_ENDPOINT`. This lets you see exactly what the SDK sends without changing application code.

## 81: What ports does the Collector use for OTLP?

The OTLP gRPC receiver listens on port 4317 by default, and the OTLP HTTP receiver listens on port 4318. These are the defaults in the sample configurations, and the SDK uses the matching ports when you set the base endpoint.

## 82: Should the SDK send telemetry directly to a backend or through a Collector?

A Collector is usually better in production. It batches, retries, scrubs data and lets you change the backend without redeploying services. Direct export is simpler for a small setup or a serverless function, where a sidecar collector is not practical.

## 83: How do you add OpenTelemetry to a browser app?

Install `@opentelemetry/sdk-trace-web`, create a `WebTracerProvider` with a span processor, and register it as the global tracer provider. Then add the instrumentations you need, such as fetch and document load. The browser does not use the Node.js bootstrap, so the setup code is different.

```js
import {
  WebTracerProvider,
  BatchSpanProcessor,
} from "@opentelemetry/sdk-trace-web";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { trace } from "@opentelemetry/api";

const provider = new WebTracerProvider({
  spanProcessors: [
    new BatchSpanProcessor(new OTLPTraceExporter({ url: "/otlp/v1/traces" })),
  ],
});

trace.setGlobalTracerProvider(provider);
```

## 84: How do you pass trace context from the browser to the backend?

Add the trace headers to same-origin requests automatically, and to cross-origin requests only for origins you list. In the fetch instrumentation, use `propagateTraceHeaderCorsUrls` for the API origins. Your server must also allow the `traceparent` and `baggage` headers in its CORS configuration, or the browser blocks the request.

## 85: How do you instrument fetch in the browser?

Use `FetchInstrumentation` from `@opentelemetry/instrumentation-fetch` and register it with `registerInstrumentations` from `@opentelemetry/instrumentation`. Each `fetch` call then creates a client span and sends the trace headers. Keep the number of spans low by ignoring analytics or asset requests.

```js
import { registerInstrumentations } from "@opentelemetry/instrumentation";
import { FetchInstrumentation } from "@opentelemetry/instrumentation-fetch";

registerInstrumentations({
  instrumentations: [
    new FetchInstrumentation({
      propagateTraceHeaderCorsUrls: [/https:\/\/api\.example\.com\//],
    }),
  ],
});
```

## 86: How do you flush telemetry before a serverless function returns?

Call `forceFlush()` on the tracer provider, or on the SDK, and await it before you return the response. Batch processors hold spans in memory, and a frozen function may never send them. Flush at the end of each invocation, because the runtime may not run the shutdown hook.

## 87: Why must you await forceFlush in AWS Lambda?

Lambda freezes the execution environment as soon as the handler returns, so spans still in the batch queue are lost or sent late. Awaiting `forceFlush()` before returning pushes them out while the function is still running. This adds latency, so many teams use the simple processor or a Lambda layer collector instead.

```js
export const handler = async (event) => {
  try {
    return await processEvent(event);
  } finally {
    await tracerProvider.forceFlush();
  }
};
```

## 88: How do you control cardinality in metric attributes?

Use a fixed, small set of values for each attribute, such as HTTP route templates, status classes and region names. Never use raw URLs, user IDs, request IDs or unbounded text. Each unique combination of attribute values creates a new time series, and that drives up storage and query cost.

## 89: Why is a user ID a bad metric attribute?

A user ID has one value per user, so a metric with that attribute creates one time series for every user. That number grows without limit and makes queries slow and expensive. Put user IDs on span attributes, where each span is a single record, and use metrics only for the aggregated view.

## 90: How do you reduce the cost of tracing in production?

Sample traces at the head with a ratio, always keep errors and slow traces through tail sampling in the collector, drop health checks, and disable noisy instrumentations. Keep span attributes short and avoid large payloads. Review the volume each month, because cost usually grows with traffic and new instrumentation.

## 91: How do you test that a span was created?

Use `InMemorySpanExporter` from `@opentelemetry/sdk-trace-base` with a `SimpleSpanProcessor`, so spans are available immediately. Register the provider in the test setup, run the code, and then check `exporter.getFinishedSpans()`. Call `exporter.reset()` between tests so spans from earlier tests do not leak in.

```js
import {
  BasicTracerProvider,
  InMemorySpanExporter,
  SimpleSpanProcessor,
} from "@opentelemetry/sdk-trace-base";
import { trace } from "@opentelemetry/api";

const exporter = new InMemorySpanExporter();
const provider = new BasicTracerProvider({
  spanProcessors: [new SimpleSpanProcessor(exporter)],
});
trace.setGlobalTracerProvider(provider);

// run the code under test, then:
const names = exporter.getFinishedSpans().map((span) => span.name);
```

## 92: How do you test that a metric was recorded?

Use `InMemoryMetricExporter` with a `PeriodicExportingMetricReader`, record the value, and call `forceFlush()` on the reader or the meter provider. Then read the exported metrics from the exporter. Use a short export interval in tests so you do not wait a minute.

## 93: How do you isolate OpenTelemetry state between unit tests?

The API stores one global provider, so once a test registers a provider, later tests see it too. Create a fresh provider per test file, register it in a setup hook, and shut it down in a teardown hook. Avoid testing the whole SDK bootstrap in unit tests; test your own spans with a fake exporter instead.

## 94: How do you integrate OpenTelemetry with Next.js?

Add an `instrumentation.ts` (or `.js`) file at the project root, or in `src` when you use that layout, and export a `register()` function. Next.js calls it once when the server starts. Put the SDK setup inside `register()`, and load it only for the Node.js runtime, because the Edge runtime does not support the Node SDK.

## 95: What does the register function do in Next.js instrumentation?

`register()` runs once per server process before any requests are served. It is the place to start the tracer, meter or `@vercel/otel` setup. It runs for each runtime, so check `process.env.NEXT_RUNTIME` before loading Node-only packages.

```ts
// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === "nodejs") {
    await import("./instrumentation.node");
  }
}
```

## 96: How do you use @vercel/otel in a Next.js app?

Install `@vercel/otel` and call `registerOTel` from inside `register()`. It sets up tracing for the Next.js server and route handlers with a sensible default, and it reads the service name and exporter from the standard environment variables. It is the shortest path for a Next.js app that does not need a custom SDK setup.

```ts
// instrumentation.ts
import { registerOTel } from "@vercel/otel";

export function register() {
  registerOTel({ serviceName: "storefront" });
}
```

## 97: How do you add a custom span in a Next.js route handler?

Get a tracer with `trace.getTracer()` in the route file and start a span with `startActiveSpan`. The span becomes a child of the request span that Next.js creates, so it shows up in the same trace. Keep the span name short and add only the attributes you will query on.

```ts
// app/api/orders/route.ts
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("storefront");

export async function GET() {
  return tracer.startActiveSpan("load-orders", async (span) => {
    try {
      return Response.json(await loadOrders());
    } finally {
      span.end();
    }
  });
}
```

## 98: How do you handle the Edge runtime in Next.js instrumentation?

The Node SDK uses Node APIs such as `AsyncLocalStorage` and `require` hooks, so it does not run on the Edge runtime. Guard the Node setup with `NEXT_RUNTIME === 'nodejs'`, and use only the API package in code that may run at the Edge. Edge traces are limited, so measure them from the Node side when you can.

## 99: How do you replace the removed Resource class in 2.x code?

Replace `new Resource({...})` with `resourceFromAttributes({...})`. Replace `Resource.default()` with `defaultResource()` and `Resource.empty()` with `emptyResource()`. To keep the detected host and runtime values, merge the custom resource into the default one.

```js
import {
  defaultResource,
  resourceFromAttributes,
} from "@opentelemetry/resources";

const resource = defaultResource().merge(
  resourceFromAttributes({ "service.name": "checkout-service" }),
);
```

## 100: How do you migrate away from the removed View and Aggregation classes?

In 2.x the `View` class and the `*Aggregation` classes are removed. Pass plain `ViewOptions` objects to the `views` option of the meter provider, and select the aggregation with `AggregationType`. The `attributeKeys` option is replaced by `attributesProcessors`, for example with `createAllowListAttributesProcessor()`. Check the upgrade guide for the exact option shape in your version.

# Advanced Questions (101-150)

## 101: How does the API find the SDK at runtime?

The API keeps a global registry, stored on `globalThis`, where each signal's provider is registered under a key that includes the API version. When your code calls `trace.getTracer()`, the API looks up the registered provider and returns a proxy tracer if none exists yet. This is why library code can be written against the API alone and still pick up the SDK registered later.

## 102: Why can two copies of @opentelemetry/api cause missing spans?

The global registry is keyed by the API major version, but two copies with the same major version can still hold different context managers or propagators. A span started in one copy is then invisible to the other, so child spans lose their parent. Fix this with a single version in the lockfile, checked with `npm ls @opentelemetry/api`.

## 103: How does a library that bundles its own API copy behave?

If a bundler inlines its own copy of the API, the library's calls go to a different registry and see no SDK, so its spans disappear. Mark the API as an external or peer dependency in the bundler config. This keeps one shared registry in the process.

## 104: How do you propagate context into a worker thread?

`AsyncLocalStorage` does not follow data into a `worker_threads` worker. Inject the context into a plain object with `propagation.inject()`, send it with `postMessage`, and extract it in the worker with `propagation.extract()`. The worker then starts its spans under the same remote parent.

## 105: How does tail sampling differ from head sampling in practice?

Tail sampling sees the whole trace, so it can keep every trace with an error or a latency above a threshold, and keep a small share of the rest. The cost is memory and routing: all spans of one trace must reach the same collector instance. Head sampling is cheaper but blind to the outcome, so it loses rare failures.

## 106: How do you design a sampling strategy for a high-traffic service?

Combine a low head ratio for the bulk of traffic with a collector tail policy that keeps errors and slow traces. Give important routes a higher ratio if they matter for business reporting. Measure the dropped share and the storage cost each month, and adjust the policy from the numbers rather than guesses.

## 107: What are exemplars, and why do they matter?

An exemplar is a sample measurement attached to a metric data point that carries a trace ID and span ID. It lets you jump from a latency spike on a dashboard to a representative trace. Exemplars need the trace to be sampled, so they fit well with a ratio sampler that keeps enough traces.

## 108: What does a span attribute cost, and how do you limit it?

Each attribute is stored and sent, so large values inflate memory and export size. The SDK can cap attribute values, counts and the number of events and links through span limits in the tracer provider configuration. Keep attribute values short and avoid storing payloads.

## 109: How do you set span limits?

Pass `spanLimits` in the tracer provider configuration, with values such as `attributeCountLimit`, `attributeValueLengthLimit`, `eventCountLimit` and `linkCountLimit`. Limits protect against unbounded growth, for example from a loop that adds an event on every iteration. Check the defaults for your version, because they changed across releases.

## 110: How does BatchSpanProcessor behave under backpressure?

When the exporter is slow, the queue fills up, and new spans are dropped rather than blocking the application. The processor counts the drops in its internal state, but it does not raise an error. Watch the exporter's failure rate and the collector's accepted counts, and raise `maxQueueSize` only after you find the real bottleneck.

## 111: How do you handle exporter failures and retries?

The OTLP exporters retry transient failures with backoff for a limited time, and they drop the batch after that. Set `exportTimeoutMillis` so a stuck exporter does not block shutdown. For durable delivery, send to a local collector with its own queue and retry settings, because the application process is a poor place to keep data.

## 112: How do you write a custom span processor?

Implement `onStart`, `onEnd`, `forceFlush` and `shutdown`. `onStart` can add attributes to every new span, such as a tenant ID from the request context. `onEnd` receives a finished span, and it should return quickly, because it runs on the request path.

```js
class TenantProcessor {
  onStart(span) {
    const tenant = currentTenant();
    if (tenant) span.setAttribute("tenant.id", tenant);
  }
  onEnd() {}
  forceFlush() {
    return Promise.resolve();
  }
  shutdown() {
    return Promise.resolve();
  }
}
```

## 113: How do you write a custom sampler?

Implement the `Sampler` interface with a `shouldSample()` method that returns a decision and attributes. Use the parent span context and the span name to decide. Wrap the custom sampler in `ParentBasedSampler` so remote parents still win, or the trace will break across services.

## 114: How do you write a custom propagator?

Implement the `TextMapPropagator` interface with `inject()` and `extract()`, and `fields()` to list the headers you use. Register it through the SDK's propagator setting. Use it only when you must interoperate with a legacy header format, because the W3C formats are the standard.

## 115: How do you propagate context over Kafka or another message bus?

Treat message headers as the carrier. Inject into a plain object on the producer, copy the values into the Kafka headers, and on the consumer extract from those headers before starting the processing span. Use the consumer's span kind for the receiving side, so backends draw the producer-consumer relationship correctly.

## 116: When should a batch job use span links instead of parent spans?

Use links when one batch processes messages from many producers, because a single span cannot have many parents. Add a link for each message's span context when you start the batch span. This keeps the batch trace readable while still letting you find the originating requests.

## 117: How do you model a long-running job that outlives its request?

Start a new trace for the job, and link it back to the request span that queued it. Do not keep the request span open for the duration of the job, because it would hold memory and skew latency metrics. The link gives you the path from the request to the job without keeping the request alive.

## 118: How do you shut down the SDK cleanly in Kubernetes?

Handle `SIGTERM`, call `sdk.shutdown()`, and wait for it before exiting. Kubernetes waits for the termination grace period, so the flush must finish within that time. Keep `exportTimeoutMillis` below the grace period and stop accepting new traffic before the flush starts.

```js
process.on("SIGTERM", async () => {
  await server.close();
  await sdk.shutdown();
  process.exit(0);
});
```

## 119: What do the batch and memory_limiter processors do in the Collector?

The `batch` processor groups telemetry before export, which cuts request count and cost. The `memory_limiter` processor refuses data when the collector runs out of memory, which protects it from crashing under load. Put `memory_limiter` first in the pipeline and `batch` near the end, so the limiter sees data before it is grouped.

## 120: How do you choose between histograms and summaries for latency?

OTLP has a legacy summary type that the JavaScript SDK does not produce, so latency is recorded as a histogram. Percentiles are computed by the backend from the buckets, which means bucket boundaries decide the accuracy. Pick boundaries around your SLO thresholds, because a percentile between two far apart buckets is only an estimate.

## 121: What is the difference between delta and cumulative temporality?

Cumulative metrics report the total since the process started, and delta metrics report the change since the last export. Some backends need one or the other. Set the temporality on the exporter, and remember that serverless functions and short-lived jobs usually suit delta, while long-running services usually suit cumulative.

## 122: How do you keep trace IDs the same across logs, traces and metrics?

Use the same SDK setup for all three signals, and let the logging library's instrumentation add the trace and span IDs. Metrics do not carry trace IDs, except through exemplars. The shared resource attributes, especially `service.name`, let you match signals in the backend even when IDs differ.

## 123: How do you remove personal data from telemetry in the Collector?

Use the `attributes` processor to delete or hash keys, or the `redaction` processor to remove values that match patterns such as email addresses. Run the scrubbing in the collector so one config covers every service, and keep an in-process guard for the most sensitive fields.

## 124: How do you build SLO alerts from OpenTelemetry metrics?

Record request counts split by status class and a latency histogram, then compute the good-request ratio and the percentile in the backend. Alert on the burn rate over two windows, a short one for fast incidents and a long one for slow leaks. Keep the attribute set small so the query stays cheap.

## 125: How does clock skew affect traces?

Each service stamps spans with its own clock, so a child span can appear to start before its parent when clocks disagree. Keep hosts synced with NTP or a managed time service. Backends usually display the skew but do not fix it, so treat impossible timings as a sign of a clock problem before blaming the code.

## 126: How do you instrument a GraphQL server without flooding traces?

Use the GraphQL instrumentation with the resolver spans turned off or limited to a depth, and keep the operation span with the operation name. Resolver-level spans for every field create thousands of spans per request on large schemas. Add resolver spans only for slow or expensive fields that you have measured.

## 127: How do you protect the OTLP receiver from abuse?

Put the Collector behind an authenticated gateway or a private network, and enforce limits on request size and rate. Reject unknown tenants and cap the number of spans per request. An open telemetry endpoint can be used to fill your storage or to hide real signals under fake data.

## 128: How do you avoid double instrumentation?

Framework plugins and auto-instrumentation can both create a span for the same request, which doubles the count and confuses the trace tree. Enable one of them for each library, and check the span tree in a test environment. Disable the duplicate instrumentation explicitly rather than hoping the order handles it.

## 129: How do you write a custom instrumentation for a library?

Extend `InstrumentationBase` from `@opentelemetry/instrumentation`, then implement `init()`, which returns module definitions. Each definition names the module and the versions it supports, and it provides a patch function that wraps the methods you want to trace. Keep the patch small and make sure `unpatch` restores the original methods.

## 130: What does a patch function do in a custom instrumentation?

The patch function receives the module's exports and returns a modified version. It replaces functions with wrappers that start a span, call the original function under the span's context, and end the span when the call completes or fails. Use `context.with()` and record errors on the span in the same wrapper.

## 131: How do you trace async iterators and streams?

Start the span when the stream is opened and end it when the stream closes, errors or is aborted. Ending the span on the first chunk gives the wrong duration, and never ending it leaks the span. Record the number of chunks as an attribute on the span for context.

```js
async function* traced(stream, span) {
  let chunks = 0;
  try {
    for await (const chunk of stream) {
      chunks += 1;
      yield chunk;
    }
  } catch (error) {
    span.recordException(error);
    throw error;
  } finally {
    span.setAttribute("stream.chunks", chunks);
    span.end();
  }
}
```

## 132: How do you record event loop delay with OpenTelemetry?

Use `monitorEventLoopDelay` from `node:perf_hooks` to collect delay samples, and expose the percentile through an observable gauge. The callback reads the histogram and reports the value. This shows when the process is blocked by CPU-heavy code, which request latency alone does not reveal.

```js
import { monitorEventLoopDelay } from "node:perf_hooks";

const loopDelay = monitorEventLoopDelay({ resolution: 20 });
loopDelay.enable();

meter
  .createObservableGauge("nodejs.eventloop.delay.p99", { unit: "ms" })
  .addCallback((result) => {
    result.observe(loopDelay.percentile(99) / 1e6);
  });
```

## 133: How do you avoid creating spans in a hot loop?

Creating a span has a cost in allocation and processing, so one span per loop iteration can dominate CPU time. Create one span around the whole loop, and add counts and totals as attributes. Use metrics for per-item measurements, because they aggregate without the per-span cost.

## 134: How do you run OpenTelemetry across a monorepo with many services?

Put the SDK bootstrap in one shared package and let each service import it with its own service name. Pin the OpenTelemetry packages to one version across the repository so the API copy is shared. Keep instrumentation configuration in that package so new services get the same defaults.

## 135: How do you keep OpenTelemetry package versions consistent?

Install the packages from the same release train, and check the changelog before upgrading. Use `npm ls @opentelemetry/api` to find duplicates, and use an override or resolution to force one copy. Upgrade the API, the SDK and the instrumentations together, because mixed versions are a frequent source of silent failures.

## 136: How do you use the logs signal safely in production?

The logs API and SDK are still experimental, so treat them as a moving target. Pin the exact versions, test the output with your backend, and keep the existing logger as the source of truth while you adopt the signal. Pino and Winston correlation via trace IDs is the safer path for now.

## 137: How do you migrate from OpenTracing or OpenCensus?

OpenTracing is archived and OpenCensus was merged into OpenTelemetry, so both should move to OpenTelemetry. Replace the tracer and span calls with the API, then switch the exporters to OTLP. Run the old and new instrumentation side by side for a short period and compare the span trees before removing the old one.

## 138: How do you choose between OTLP and a vendor-specific exporter?

OTLP keeps the code vendor-neutral, so you can change the backend without changing services. A vendor exporter can offer features the protocol does not cover, but it locks you in. Default to OTLP, and send it to a collector that can fan out to one or more vendors.

## 139: How do you trace a request across a service mesh?

Let the mesh proxies generate their own spans, and keep the application's spans as children of the same trace. The proxy must forward the `traceparent` and `baggage` headers, which most meshes do by default. Check the trace tree in a test, because a proxy that rewrites headers breaks the link silently.

## 140: How do you return the trace ID in an HTTP error response?

Read the trace ID from the active span's context, and add it to the error body or a response header such as `x-trace-id`. Support engineers can then search for the request in the backend. Expose only the ID, never the span contents.

```js
import { trace } from "@opentelemetry/api";

function errorBody(message) {
  const traceId = trace.getActiveSpan()?.spanContext().traceId;
  return { message, traceId };
}
```

## 141: How do you name spans consistently across services?

Use the pattern `<operation> <target>` for client and server spans, such as `GET /users/:id` or `SELECT orders`, and follow the semantic convention for the protocol. Document the rules in a shared guide and check them in code review. Consistent names make dashboards and alerts work across teams.

## 142: How do you handle multi-tenant telemetry?

Add the tenant ID as a span attribute, and use the resource only for values shared by the whole process. Avoid making the tenant ID a metric attribute when there are many tenants, because it multiplies the series count. For strict isolation, send each tenant's telemetry to a separate backend or project.

## 143: How do you add a custom metric for queue depth?

Use an observable gauge that reads the queue length in its callback. This is better than updating a gauge on every enqueue and dequeue, because the callback runs only at collection time and never adds work to the hot path.

```js
meter
  .createObservableGauge("jobs.queue.depth", { unit: "{job}" })
  .addCallback((result) => {
    result.observe(queue.length, { "queue.name": "emails" });
  });
```

## 144: How do you find a broken context in a request pipeline?

Look for spans that start a new trace when they should be children, which shows as a second root span with the same request. Common causes are a missing `await`, a callback that runs outside the context, or a library that replaces the context manager. Add a test that asserts one root span per request.

## 145: How do you secure the OTLP export path?

Use TLS for the connection to the collector, and authenticate with headers or mutual TLS. Keep API keys in a secret store, and rotate them on a schedule. Make sure the collector does not accept unauthenticated data from the public internet.

## 146: How do you test a custom instrumentation package?

Load the library with the instrumentation registered before requiring it, then assert on the spans it creates with an in-memory exporter. Test the error path, the async path and the unpatch path. Run the tests against each supported major version of the library in the CI matrix.

## 147: How do you use OpenTelemetry in a long-running worker?

Start the SDK once at boot, flush and shut it down on `SIGTERM`, and start one root span per job. Use links when a job came from a message. Long-running workers accumulate memory if spans are never ended, so add a guard that logs spans that stay open for too long.

## 148: How do you measure the overhead of instrumentation?

Run a load test with the SDK on and off, and compare throughput, CPU and p99 latency. Repeat it with each instrumentation enabled to find the expensive ones. Keep the results with the release notes, so you can see when a new library or setting changes the cost.

## 149: What should you instrument first in a legacy codebase?

Start with the entry points, such as HTTP servers, queue consumers and scheduled jobs, because they give the most value for the least code. Then add the outbound calls to databases and other services. Add custom spans for business operations last, once the basic traces are reliable.

## 150: How do you decide what to instrument in a large service?

Start from the questions you need to answer during an incident, such as which dependency is slow or which tenant is affected, and instrument the code paths that answer them. Review the span and metric volume after each change, and remove instrumentation that nobody queries. Treat telemetry like any other feature, with an owner and a cost budget.
