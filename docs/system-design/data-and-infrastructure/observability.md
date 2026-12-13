# System Design with Observability (OpenTelemetry, Prometheus) Interview Questions and Answers

_Last updated: December 13, 2026_

This file covers 150 system design questions about observability: 50 easy, 50 moderate and 50 advanced. The questions focus on how to design, scale and run telemetry in real systems, not on syntax. The code targets the OpenTelemetry JavaScript SDK 3.x (stable `@opentelemetry/*` packages at 3.0.0, which needs Node.js 22.15 or newer), Prometheus 3.x, the OpenTelemetry Collector and the Grafana stack (Loki, Tempo, Grafana).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is observability and how does it differ from monitoring?](#1-what-is-observability-and-how-does-it-differ-from-monitoring)
- [2: What are the three pillars of observability, and what does each one answer?](#2-what-are-the-three-pillars-of-observability-and-what-does-each-one-answer)
- [3: What is a metric, and which metric types does Prometheus support?](#3-what-is-a-metric-and-which-metric-types-does-prometheus-support)
- [4: What is a log, and what makes a log useful during an incident?](#4-what-is-a-log-and-what-makes-a-log-useful-during-an-incident)
- [5: What is a distributed trace, and what is a span?](#5-what-is-a-distributed-trace-and-what-is-a-span)
- [6: What is OpenTelemetry, and what part of it does an application use?](#6-what-is-opentelemetry-and-what-part-of-it-does-an-application-use)
- [7: How do OpenTelemetry and Prometheus relate?](#7-how-do-opentelemetry-and-prometheus-relate)
- [8: What is Grafana, and what role does it play in an observability stack?](#8-what-is-grafana-and-what-role-does-it-play-in-an-observability-stack)
- [9: What is a trace ID and how does it connect logs to traces?](#9-what-is-a-trace-id-and-how-does-it-connect-logs-to-traces)
- [10: What is context propagation?](#10-what-is-context-propagation)
- [11: What is the W3C Trace Context standard?](#11-what-is-the-w3c-trace-context-standard)
- [12: What is structured logging, and why prefer it over plain text?](#12-what-is-structured-logging-and-why-prefer-it-over-plain-text)
- [13: What is cardinality in metrics?](#13-what-is-cardinality-in-metrics)
- [14: What is an SLI, an SLO and an error budget?](#14-what-is-an-sli-an-slo-and-an-error-budget)
- [15: What is the RED method?](#15-what-is-the-red-method)
- [16: What is the USE method?](#16-what-is-the-use-method)
- [17: What are the four golden signals?](#17-what-are-the-four-golden-signals)
- [18: What is the OpenTelemetry Collector?](#18-what-is-the-opentelemetry-collector)
- [19: What is OTLP?](#19-what-is-otlp)
- [20: What is the difference between a span attribute and a metric label?](#20-what-is-the-difference-between-a-span-attribute-and-a-metric-label)
- [21: What is a resource in OpenTelemetry?](#21-what-is-a-resource-in-opentelemetry)
- [22: Why do tracing systems sample, and what is sampling?](#22-why-do-tracing-systems-sample-and-what-is-sampling)
- [23: What is a histogram, and how does it differ from a summary?](#23-what-is-a-histogram-and-how-does-it-differ-from-a-summary)
- [24: When should you use a counter instead of a gauge?](#24-when-should-you-use-a-counter-instead-of-a-gauge)
- [25: What is a Prometheus time series?](#25-what-is-a-prometheus-time-series)
- [26: What is the Prometheus pull model, and what is a scrape?](#26-what-is-the-prometheus-pull-model-and-what-is-a-scrape)
- [27: What is the up metric?](#27-what-is-the-up-metric)
- [28: What is an alert, and how does it differ from a notification?](#28-what-is-an-alert-and-how-does-it-differ-from-a-notification)
- [29: What is alert fatigue?](#29-what-is-alert-fatigue)
- [30: What is the difference between liveness and readiness checks?](#30-what-is-the-difference-between-liveness-and-readiness-checks)
- [31: What is the difference between an instrumentation library and an exporter?](#31-what-is-the-difference-between-an-instrumentation-library-and-an-exporter)
- [32: What is auto-instrumentation?](#32-what-is-auto-instrumentation)
- [33: What is manual instrumentation?](#33-what-is-manual-instrumentation)
- [34: When should a span be marked as an error?](#34-when-should-a-span-be-marked-as-an-error)
- [35: What is a span event, and when do you record an exception?](#35-what-is-a-span-event-and-when-do-you-record-an-exception)
- [36: What log levels should a production service emit?](#36-what-log-levels-should-a-production-service-emit)
- [37: What is a correlation ID?](#37-what-is-a-correlation-id)
- [38: What makes a dashboard useful during an incident?](#38-what-makes-a-dashboard-useful-during-an-incident)
- [39: What is a service map?](#39-what-is-a-service-map)
- [40: What is retention, and why does it matter for observability?](#40-what-is-retention-and-why-does-it-matter-for-observability)
- [41: What is a metric label, and what is a good label?](#41-what-is-a-metric-label-and-what-is-a-good-label)
- [42: What does the node_exporter do?](#42-what-does-the-node_exporter-do)
- [43: What are job and instance in Prometheus?](#43-what-are-job-and-instance-in-prometheus)
- [44: What does rate() do in PromQL?](#44-what-does-rate-do-in-promql)
- [45: What is an observability backend?](#45-what-is-an-observability-backend)
- [46: What is a log aggregator?](#46-what-is-a-log-aggregator)
- [47: What is Loki?](#47-what-is-loki)
- [48: What are Jaeger and Tempo?](#48-what-are-jaeger-and-tempo)
- [49: What is a baseline in monitoring?](#49-what-is-a-baseline-in-monitoring)
- [50: What is instrumentation in a Node.js service?](#50-what-is-instrumentation-in-a-nodejs-service)

### Moderate Questions (51-100)

- [51: How do you set up the OpenTelemetry Node.js SDK with auto-instrumentation?](#51-how-do-you-set-up-the-opentelemetry-nodejs-sdk-with-auto-instrumentation)
- [52: How do you export traces and metrics over OTLP/HTTP from Node.js?](#52-how-do-you-export-traces-and-metrics-over-otlphttp-from-nodejs)
- [53: How do you create a custom span around a business operation?](#53-how-do-you-create-a-custom-span-around-a-business-operation)
- [54: How do you record request latency with prom-client?](#54-how-do-you-record-request-latency-with-prom-client)
- [55: How do you expose a /metrics endpoint in Express with prom-client?](#55-how-do-you-expose-a-metrics-endpoint-in-express-with-prom-client)
- [56: How do you propagate trace context across HTTP and a message queue?](#56-how-do-you-propagate-trace-context-across-http-and-a-message-queue)
- [57: How do you put trace IDs into logs with pino?](#57-how-do-you-put-trace-ids-into-logs-with-pino)
- [58: How do you choose histogram buckets?](#58-how-do-you-choose-histogram-buckets)
- [59: How do you keep metric label cardinality under control?](#59-how-do-you-keep-metric-label-cardinality-under-control)
- [60: How do you configure head-based sampling in the Node.js SDK?](#60-how-do-you-configure-head-based-sampling-in-the-nodejs-sdk)
- [61: Why use tail-based sampling, and what does it cost?](#61-why-use-tail-based-sampling-and-what-does-it-cost)
- [62: How do you structure an OpenTelemetry Collector pipeline?](#62-how-do-you-structure-an-opentelemetry-collector-pipeline)
- [63: When do you run the Collector as an agent and when as a gateway?](#63-when-do-you-run-the-collector-as-an-agent-and-when-as-a-gateway)
- [64: Why does the order of processors in a pipeline matter?](#64-why-does-the-order-of-processors-in-a-pipeline-matter)
- [65: How does the memory_limiter processor protect a Collector?](#65-how-does-the-memory_limiter-processor-protect-a-collector)
- [66: How do you compute a p99 latency from a histogram in PromQL?](#66-how-do-you-compute-a-p99-latency-from-a-histogram-in-promql)
- [67: How do you compute an error ratio with PromQL?](#67-how-do-you-compute-an-error-ratio-with-promql)
- [68: How do you design an SLO alert with multi-window burn rates?](#68-how-do-you-design-an-slo-alert-with-multi-window-burn-rates)
- [69: How do you write a Prometheus alert rule?](#69-how-do-you-write-a-prometheus-alert-rule)
- [70: How does Alertmanager group, inhibit and silence alerts?](#70-how-does-alertmanager-group-inhibit-and-silence-alerts)
- [71: What are recording rules, and when should you use them?](#71-what-are-recording-rules-and-when-should-you-use-them)
- [72: How do exemplars link a metric to a trace?](#72-how-do-exemplars-link-a-metric-to-a-trace)
- [73: How do you structure logs so that Loki queries are cheap?](#73-how-do-you-structure-logs-so-that-loki-queries-are-cheap)
- [74: How do Loki and Elasticsearch differ for logs?](#74-how-do-loki-and-elasticsearch-differ-for-logs)
- [75: How do you control log volume and cost?](#75-how-do-you-control-log-volume-and-cost)
- [76: How do you instrument a background worker or async job?](#76-how-do-you-instrument-a-background-worker-or-async-job)
- [77: How do you keep personal data out of telemetry?](#77-how-do-you-keep-personal-data-out-of-telemetry)
- [78: When do you use a span link instead of a parent span?](#78-when-do-you-use-a-span-link-instead-of-a-parent-span)
- [79: How do you measure queue lag as a metric?](#79-how-do-you-measure-queue-lag-as-a-metric)
- [80: How do you monitor Node.js event loop lag?](#80-how-do-you-monitor-nodejs-event-loop-lag)
- [81: How do you debug missing traces in a service?](#81-how-do-you-debug-missing-traces-in-a-service)
- [82: How do you debug a metric that shows no data?](#82-how-do-you-debug-a-metric-that-shows-no-data)
- [83: How do you use Grafana variables for multi-service dashboards?](#83-how-do-you-use-grafana-variables-for-multi-service-dashboards)
- [84: How do you design RED dashboards for a service?](#84-how-do-you-design-red-dashboards-for-a-service)
- [85: How do you apply the USE method to a database connection pool?](#85-how-do-you-apply-the-use-method-to-a-database-connection-pool)
- [86: How do you monitor endpoints from outside with synthetic checks?](#86-how-do-you-monitor-endpoints-from-outside-with-synthetic-checks)
- [87: What are the trade-offs between pull and push for metrics?](#87-what-are-the-trade-offs-between-pull-and-push-for-metrics)
- [88: How do you monitor short-lived batch jobs?](#88-how-do-you-monitor-short-lived-batch-jobs)
- [89: How do you handle clock skew in traces?](#89-how-do-you-handle-clock-skew-in-traces)
- [90: How should resource attributes be set in a service?](#90-how-should-resource-attributes-be-set-in-a-service)
- [91: How do you use OpenTelemetry in serverless functions?](#91-how-do-you-use-opentelemetry-in-serverless-functions)
- [92: How do you flush telemetry on shutdown?](#92-how-do-you-flush-telemetry-on-shutdown)
- [93: How do you redact or drop attributes in the Collector?](#93-how-do-you-redact-or-drop-attributes-in-the-collector)
- [94: How do you control trace storage cost?](#94-how-do-you-control-trace-storage-cost)
- [95: How do you separate telemetry for multiple tenants?](#95-how-do-you-separate-telemetry-for-multiple-tenants)
- [96: How do you send Prometheus data to long-term storage?](#96-how-do-you-send-prometheus-data-to-long-term-storage)
- [97: How do you use metrics to compare a canary release with the stable version?](#97-how-do-you-use-metrics-to-compare-a-canary-release-with-the-stable-version)
- [98: How do you link runbooks to alerts?](#98-how-do-you-link-runbooks-to-alerts)
- [99: How do you test Prometheus alert rules before shipping them?](#99-how-do-you-test-prometheus-alert-rules-before-shipping-them)
- [100: How does Prometheus discover targets in Kubernetes?](#100-how-does-prometheus-discover-targets-in-kubernetes)

### Advanced Questions (101-150)

- [101: How would you design an observability platform for 500 microservices?](#101-how-would-you-design-an-observability-platform-for-500-microservices)
- [102: How does Prometheus store data internally?](#102-how-does-prometheus-store-data-internally)
- [103: How do you scale Prometheus horizontally?](#103-how-do-you-scale-prometheus-horizontally)
- [104: What are the trade-offs between Thanos, Mimir and Cortex?](#104-what-are-the-trade-offs-between-thanos-mimir-and-cortex)
- [105: How does Loki index logs, and why does label cardinality matter?](#105-how-does-loki-index-logs-and-why-does-label-cardinality-matter)
- [106: How would you design a log pipeline for 10 TB per day?](#106-how-would-you-design-a-log-pipeline-for-10-tb-per-day)
- [107: How does tail sampling scale across a Collector cluster?](#107-how-does-tail-sampling-scale-across-a-collector-cluster)
- [108: Why does tail sampling need every span of a trace on one instance?](#108-why-does-tail-sampling-need-every-span-of-a-trace-on-one-instance)
- [109: What failure modes does the telemetry export pipeline have?](#109-what-failure-modes-does-the-telemetry-export-pipeline-have)
- [110: How does the batch span processor drop data, and how do you detect it?](#110-how-does-the-batch-span-processor-drop-data-and-how-do-you-detect-it)
- [111: How do you design SLOs for a system with dependencies?](#111-how-do-you-design-slos-for-a-system-with-dependencies)
- [112: How do you calculate burn rate and choose alert windows?](#112-how-do-you-calculate-burn-rate-and-choose-alert-windows)
- [113: Should alerts be based on symptoms or on causes?](#113-should-alerts-be-based-on-symptoms-or-on-causes)
- [114: How do you design alerting for a flapping service?](#114-how-do-you-design-alerting-for-a-flapping-service)
- [115: What security risks does telemetry data introduce?](#115-what-security-risks-does-telemetry-data-introduce)
- [116: How do you secure the OTLP endpoint?](#116-how-do-you-secure-the-otlp-endpoint)
- [117: How do you design multi-region observability with data residency rules?](#117-how-do-you-design-multi-region-observability-with-data-residency-rules)
- [118: How do you handle high-cardinality data without losing it?](#118-how-do-you-handle-high-cardinality-data-without-losing-it)
- [119: What is the cost model of metrics, logs and traces?](#119-what-is-the-cost-model-of-metrics-logs-and-traces)
- [120: How does observability fit into incident response?](#120-how-does-observability-fit-into-incident-response)
- [121: How does context propagation work across async boundaries in Node.js?](#121-how-does-context-propagation-work-across-async-boundaries-in-nodejs)
- [122: How does the OpenTelemetry context object work internally?](#122-how-does-the-opentelemetry-context-object-work-internally)
- [123: How would you migrate a service from a vendor SDK to OpenTelemetry without losing continuity?](#123-how-would-you-migrate-a-service-from-a-vendor-sdk-to-opentelemetry-without-losing-continuity)
- [124: How do you monitor the monitoring system?](#124-how-do-you-monitor-the-monitoring-system)
- [125: How do you keep observability working through a breaking release?](#125-how-do-you-keep-observability-working-through-a-breaking-release)
- [126: Why can you not average percentiles across instances?](#126-why-can-you-not-average-percentiles-across-instances)
- [127: What are native histograms in Prometheus, and why do they matter?](#127-what-are-native-histograms-in-prometheus-and-why-do-they-matter)
- [128: How does Prometheus handle out-of-order samples?](#128-how-does-prometheus-handle-out-of-order-samples)
- [129: How do you govern metric names and labels across many teams?](#129-how-do-you-govern-metric-names-and-labels-across-many-teams)
- [130: How do you design a telemetry schema for an organization?](#130-how-do-you-design-a-telemetry-schema-for-an-organization)
- [131: How does telemetry itself affect Node.js performance?](#131-how-does-telemetry-itself-affect-nodejs-performance)
- [132: How do you observe a WebSocket or streaming system?](#132-how-do-you-observe-a-websocket-or-streaming-system)
- [133: How do you measure user-facing SLIs from the browser?](#133-how-do-you-measure-user-facing-slis-from-the-browser)
- [134: How do you diagnose a p99 regression that does not show in averages?](#134-how-do-you-diagnose-a-p99-regression-that-does-not-show-in-averages)
- [135: How would you design observability for a checkout flow across services?](#135-how-would-you-design-observability-for-a-checkout-flow-across-services)
- [136: How do you design alerts that account for shared dependencies?](#136-how-do-you-design-alerts-that-account-for-shared-dependencies)
- [137: How do you connect Kubernetes events with metrics and logs?](#137-how-do-you-connect-kubernetes-events-with-metrics-and-logs)
- [138: How does the Collector handle partial failures and retries?](#138-how-does-the-collector-handle-partial-failures-and-retries)
- [139: How do you enforce a cardinality budget at ingest?](#139-how-do-you-enforce-a-cardinality-budget-at-ingest)
- [140: How do Prometheus relabeling rules work?](#140-how-do-prometheus-relabeling-rules-work)
- [141: How do you design observability for a Kafka-based event pipeline?](#141-how-do-you-design-observability-for-a-kafka-based-event-pipeline)
- [142: How do you design long-term retention with downsampling?](#142-how-do-you-design-long-term-retention-with-downsampling)
- [143: What are the failure modes of the Prometheus pull model at scale?](#143-what-are-the-failure-modes-of-the-prometheus-pull-model-at-scale)
- [144: How do you avoid sampling bias in traces?](#144-how-do-you-avoid-sampling-bias-in-traces)
- [145: How do you attribute telemetry costs to teams?](#145-how-do-you-attribute-telemetry-costs-to-teams)
- [146: How would you use SLOs as a release gate?](#146-how-would-you-use-slos-as-a-release-gate)
- [147: How do you handle a right-to-erasure request for logs and traces?](#147-how-do-you-handle-a-right-to-erasure-request-for-logs-and-traces)
- [148: How would you design observability for a multi-tenant SaaS where each tenant needs its own dashboards?](#148-how-would-you-design-observability-for-a-multi-tenant-saas-where-each-tenant-needs-its-own-dashboards)
- [149: How do you evaluate whether an observability investment pays off?](#149-how-do-you-evaluate-whether-an-observability-investment-pays-off)
- [150: How would you migrate an observability platform from ELK to Loki and Grafana with no blind spots?](#150-how-would-you-migrate-an-observability-platform-from-elk-to-loki-and-grafana-with-no-blind-spots)

---

# Easy Questions (1-50)

## 1: What is observability and how does it differ from monitoring?

Monitoring watches for known failure modes. You decide in advance what to measure, set thresholds and get alerted when a threshold is crossed. Observability is the property of a system that lets you ask new questions about its behavior without shipping new code. A system is observable when its telemetry (metrics, logs and traces) is rich enough to explain an unknown failure after the fact. Monitoring answers "is it broken?", and observability helps answer "why is it broken, for these users, in this region?"

## 2: What are the three pillars of observability, and what does each one answer?

- **Metrics** are numeric measurements aggregated over time, such as request counts, error ratios and latency histograms. They answer "how much" and "is it getting worse?" and they are cheap to store.
- **Logs** are records of discrete events, such as a payment failure with its context. They answer "what exactly happened in this case?"
- **Traces** follow one request across services as a tree of spans. They answer "where did the time go, and which service caused the error?"

Each pillar is weak on its own. Good designs link them with shared identifiers, such as a trace ID that appears in the logs and an exemplar that points from a metric to a trace.

## 3: What is a metric, and which metric types does Prometheus support?

A metric is a named numeric series with a set of labels, such as `http_requests_total{method="GET", status="200"}`. Prometheus supports four types:

- **Counter**: a value that only goes up (or resets on restart), used with `rate()`.
- **Gauge**: a value that can go up and down, such as memory in use or queue depth.
- **Histogram**: counts observations in buckets and also stores a sum and a count, so you can compute quantiles on the server.
- **Summary**: computes quantiles on the client. It cannot be aggregated across instances, so histograms are usually the better choice.

## 4: What is a log, and what makes a log useful during an incident?

A log is a timestamped record of an event. A useful log carries enough context to act on without guessing: a severity level, a message, a stable event name, the service and version, and identifiers such as a request ID, trace ID, user or tenant ID (where privacy rules allow). A log that says "error occurred" is noise. A log that says "payment capture failed, provider timeout after 5000 ms, orderId=... traceId=..." lets you jump straight to the trace.

## 5: What is a distributed trace, and what is a span?

A trace records the path of one request through many services. It is made of spans. A span is one unit of work with a name, a start time, an end time, a status, attributes and a parent span ID (except for the root span). The spans form a tree that shows the call graph and where latency accumulates. All spans in one trace share the same trace ID.

## 6: What is OpenTelemetry, and what part of it does an application use?

OpenTelemetry (OTel) is a vendor-neutral project that defines APIs, SDKs, a wire protocol (OTLP) and semantic conventions for traces, metrics and logs. An application depends on the API package (`@opentelemetry/api` in Node.js) to create spans and metrics, and on the SDK and exporters to send that data somewhere. Because the API is separate from the SDK, a library can emit telemetry without forcing a backend choice on the app.

## 7: How do OpenTelemetry and Prometheus relate?

They overlap but do different jobs. Prometheus is a metrics storage and query system with its own pull-based scrape model and query language (PromQL). OpenTelemetry is a set of instrumentation APIs, SDKs and a protocol for all three signals. A common design uses OpenTelemetry to instrument the code and exports metrics to Prometheus, either by letting Prometheus scrape an endpoint or by receiving OTLP through the Prometheus OTLP receiver or the Collector.

## 8: What is Grafana, and what role does it play in an observability stack?

Grafana is a visualization and alerting front end. It does not store the data itself. It connects to data sources such as Prometheus, Loki (logs), Tempo (traces) and many others, and it draws dashboards and explores data across them. Teams use it as the one place to look, with links between panels, logs and traces so that an engineer can move from a latency spike to the matching logs without switching tools.

## 9: What is a trace ID and how does it connect logs to traces?

The trace ID is a 128-bit value (32 hex characters in the W3C format) that every span in a request shares. If the application writes the active trace ID into each log line, a query for that ID in the log store returns every log written while handling that request, across all services. The same ID in the trace backend returns the matching spans. Writing the trace ID into logs is one of the cheapest and most valuable observability changes a team can make.

## 10: What is context propagation?

Context propagation passes trace identity from one service to the next. When service A calls service B over HTTP, A writes the trace ID and parent span ID into request headers, and B reads them so that its spans join the same trace. The same idea applies inside a process, where the active span must follow an async call chain. Without propagation, each service produces disconnected traces, and the distributed view is lost.

## 11: What is the W3C Trace Context standard?

W3C Trace Context is a web standard that defines two HTTP headers: `traceparent`, which carries the version, trace ID, parent span ID and trace flags, and `tracestate`, which carries vendor-specific data. Most OpenTelemetry SDKs use it by default. In a mixed environment, you need to confirm that every proxy, gateway and queue producer forwards these headers, since a single service that drops them breaks the trace.

## 12: What is structured logging, and why prefer it over plain text?

Structured logging writes each event as a machine-readable record, usually JSON, with fixed keys such as `level`, `time`, `msg`, `service` and `traceId`. Plain text lines need regular expressions to parse, and they break when someone changes the wording. Structured logs can be filtered, aggregated and joined on any field. In Node.js, libraries such as pino write JSON by default and are fast enough for high-volume services.

## 13: What is cardinality in metrics?

Cardinality is the number of distinct time series a metric produces. Each unique combination of metric name and label values is one series. A label such as `status_code` has a few values, so it is cheap. A label such as `user_id` can have millions, so it multiplies the number of series. High cardinality increases memory use, query time and storage cost in Prometheus, and it is the most common reason metric systems fail at scale.

## 14: What is an SLI, an SLO and an error budget?

An SLI (service level indicator) is a measured ratio of good events to total events, such as "the share of requests that succeed in under 300 ms". An SLO (service level objective) is the target for that SLI over a window, such as "99.9% over 30 days". The error budget is the allowed failure, which is 0.1% of requests in this example. Teams spend the budget on risky releases and stop risky work when it runs out.

## 15: What is the RED method?

RED is a checklist for request-driven services, introduced by Tom Wilkie. It measures:

- **Rate**: requests per second.
- **Errors**: failed requests per second or as a ratio.
- **Duration**: the latency distribution, usually as a histogram.

RED works per service and per endpoint, and it answers "is this service healthy from the user's point of view?" It pairs well with the USE method, which covers resources.

## 16: What is the USE method?

USE is a checklist for resources such as CPUs, disks, network interfaces, connection pools and queues, introduced by Brendan Gregg. For each resource it checks:

- **Utilization**: the share of time the resource is busy.
- **Saturation**: work waiting for the resource, such as a run queue or a pool wait list.
- **Errors**: error counts for the resource.

USE finds bottlenecks in the infrastructure, while RED describes the experience of the service.

## 17: What are the four golden signals?

The Google SRE book defines four golden signals: latency, traffic, errors and saturation. They overlap with RED (rate, errors, duration) and USE (saturation and utilization). Teams often pick one framework as the default for dashboards and alerts, then add resource metrics where a signal points to a bottleneck.

## 18: What is the OpenTelemetry Collector?

The Collector is a standalone process that receives, processes and exports telemetry. It has three kinds of component wired together in pipelines: receivers (such as OTLP), processors (such as batch, filter and tail sampling) and exporters (such as OTLP, Prometheus remote write or a Loki endpoint). Applications send data to the Collector instead of directly to a backend, so the team can change backends, add redaction or sampling and retry failed exports without touching application code.

## 19: What is OTLP?

OTLP (OpenTelemetry Protocol) is the native wire protocol for traces, metrics and logs. It runs over gRPC (port 4317 by default) or HTTP with protobuf or JSON (port 4318 by default). Most modern backends accept OTLP directly, including Tempo, Loki and Prometheus through its OTLP endpoint, so OTLP lets you avoid vendor-specific exporters in application code.

## 20: What is the difference between a span attribute and a metric label?

Both are key-value pairs, but they are stored differently. Span attributes are attached to one span, stored with the trace and can hold many distinct values, so a user ID or order ID is fine there. Metric labels define series in a time-series database, so each distinct value adds a new series. The rule of thumb is to put high-cardinality identifiers on spans and logs, and keep metric labels to small, bounded sets.

## 21: What is a resource in OpenTelemetry?

A resource describes the entity that produced the telemetry, such as the service name, version, deployment environment, host and cloud region. Every span, metric and log from the same process shares the same resource. Attributes such as `service.name` and `deployment.environment.name` (or the older `deployment.environment`) let backends group and filter data correctly, so getting them right is one of the first setup tasks.

## 22: Why do tracing systems sample, and what is sampling?

Sampling records only a subset of traces. A busy service can produce millions of spans per minute, and storing all of them is expensive. Sampling reduces the volume by keeping a fraction of traces, for example 10%. The decision can be made at the start of a request (head sampling) or after the trace is complete (tail sampling). The trade-off is that you lose some traces, so you need a plan for keeping the important ones, such as errors and slow requests.

## 23: What is a histogram, and how does it differ from a summary?

A histogram records observations into predefined buckets, for example counts of requests under 0.1 s, 0.25 s, 0.5 s and so on. From the bucket counts, Prometheus estimates quantiles with `histogram_quantile`. Because buckets are summed across instances, histograms can be aggregated, which is essential in a fleet. A summary computes quantiles in the client, which is accurate for one instance but cannot be merged across instances.

## 24: When should you use a counter instead of a gauge?

Use a counter for anything that accumulates over time, such as the total number of requests, bytes sent or errors. Prometheus functions such as `rate()` and `increase()` expect counters, and they handle resets when a process restarts. Use a gauge for values that move in both directions, such as current memory, the number of open connections or the length of a queue. Using a gauge for a running total makes rate calculations wrong.

## 25: What is a Prometheus time series?

A time series is the sequence of samples (timestamp and value) for one unique combination of metric name and labels. Prometheus stores each series separately, compresses the samples and indexes the series by their labels. A query such as `http_requests_total{job="api"}` selects many series at once. The number of series, not the number of samples per second, is the main factor in memory use.

## 26: What is the Prometheus pull model, and what is a scrape?

Prometheus pulls metrics from targets instead of receiving pushed data. At a set interval (the scrape interval, often 15 s or 30 s), Prometheus sends an HTTP GET to each target's `/metrics` endpoint and stores the response. Pull makes it easy to see which targets are down (a failed scrape is recorded as `up == 0`) and keeps application code simple. Pull is harder for short-lived jobs, which is why the Pushgateway exists for that case.

## 27: What is the up metric?

Prometheus creates an `up` series for every scrape target. It has the value 1 when the last scrape succeeded and 0 when it failed. It is the first check during an incident: a target with `up == 0` is unreachable or unhealthy, and a dashboard that shows zero targets up points to a discovery or network problem rather than an application bug.

## 28: What is an alert, and how does it differ from a notification?

An alert is a rule that evaluates an expression over time and fires when the condition holds for a set duration. A notification is the message that reaches a person or system, such as a Slack message or a page. In Prometheus, the rule produces the alert, and Alertmanager routes, groups and delivers the notification. Separating the two lets one rule notify different teams through different channels.

## 29: What is alert fatigue?

Alert fatigue happens when engineers receive so many alerts that they ignore them, including the important ones. The usual causes are alerts on causes that do not affect users, thresholds that flap around a normal value and alerts with no clear action. The fix is to page only on symptoms that affect users, such as a burning SLO, and to send everything else to a ticket queue or dashboard.

## 30: What is the difference between liveness and readiness checks?

A liveness check asks "should the process be restarted?" A readiness check asks "should this instance receive traffic right now?" Kubernetes uses both. A readiness probe that depends on a database lets the orchestrator take a broken instance out of rotation without restarting it, while a liveness probe should stay simple so that a slow dependency does not cause restart loops.

## 31: What is the difference between an instrumentation library and an exporter?

An instrumentation library hooks into a framework or library (such as HTTP, Express, or a database driver) and creates spans or metrics when calls happen. An exporter takes the finished telemetry and sends it to a destination, such as an OTLP endpoint or a Prometheus `/metrics` endpoint. The two are separate: you can use auto-instrumentation with any exporter, and an exporter can carry data from any instrumentation.

## 32: What is auto-instrumentation?

Auto-instrumentation adds spans and metrics without changing application code. In Node.js, `@opentelemetry/auto-instrumentations-node` patches popular modules at load time, including HTTP, Express, database clients and message clients. It is the fastest way to get baseline traces. Its drawbacks are that it can create noisy spans, adds some startup cost and cannot describe business operations, so teams add manual spans for those.

## 33: What is manual instrumentation?

Manual instrumentation means the developer writes the spans and metrics in application code. It is needed for business operations, such as "charge customer" or "reserve inventory", which library hooks cannot know about. A good design uses auto-instrumentation for the framework and library calls and adds manual spans at a small number of meaningful boundaries, so the trace reads as a business story.

## 34: When should a span be marked as an error?

Set the span status to error when the operation failed in a way the caller cares about, such as a failed payment or a timeout. Do not mark expected outcomes as errors. For example, a 404 that the client asked for is not a server error. In OpenTelemetry, a span with `SpanStatusCode.ERROR` counts toward error metrics and tail sampling, so incorrect status skews both the dashboards and the sampled data.

## 35: What is a span event, and when do you record an exception?

A span event is a timestamped annotation on a span, such as "cache miss" or "retry scheduled". Recording an exception with `span.recordException(err)` adds an event with the exception type, message and stack trace. Record the exception and set the status together, so the trace shows both the failure and where it happened, and avoid recording the same exception at every layer, since that clutters the trace.

## 36: What log levels should a production service emit?

Use `error` for failures that need attention, `warn` for unexpected conditions the service handled, `info` for significant business events and lifecycle changes, and `debug` or `trace` for details you turn on only during investigations. Production usually runs at `info` with the option to raise a single service or tenant to `debug` at runtime. Leaving `debug` on everywhere is one of the most common causes of log cost overruns.

## 37: What is a correlation ID?

A correlation ID is an identifier that links the work done for one user action across systems. It is often a request ID generated at the edge and passed in a header. Traces already provide a trace ID, so many teams use the trace ID as the correlation ID. Where a legacy system does not support tracing, a separate request ID keeps logs connected during an investigation.

## 38: What makes a dashboard useful during an incident?

A useful incident dashboard puts the user-facing signals (RED for each service and the SLO burn) at the top, uses the same time range and labels as the alerts, links to logs and traces, and shows dependencies beside the affected service. It avoids dozens of panels that nobody understands. A good test is whether a new on-call engineer can name the failing component within five minutes of opening it.

## 39: What is a service map?

A service map is a graph built from traces or metrics that shows which services call which, with request rate, error rate and latency on each edge. Tempo and other trace backends can generate service graphs from spans. A service map is most valuable when it is built from production traffic, because it shows the real dependencies, which often differ from the architecture diagram.

## 40: What is retention, and why does it matter for observability?

Retention is how long telemetry is kept before deletion. Traces, logs and high-resolution metrics are expensive, so most teams keep them for days or weeks, and keep lower-resolution metrics for months or years. Retention is a business decision as much as a technical one: it should match the time needed for incident reviews, audit requirements and capacity planning, and it should be set per signal rather than once for everything.

## 41: What is a metric label, and what is a good label?

A label is a key-value pair attached to a metric series, such as `method`, `route`, `status_code` or `region`. Good labels have a small, known set of values, describe a dimension you will filter or group by, and are the same across instances. Route templates such as `/orders/:id` are good labels. Raw URLs with IDs are bad labels because each ID creates a new series.

## 42: What does the node_exporter do?

The Prometheus node_exporter runs on Linux or other hosts and exposes CPU, memory, disk, filesystem and network metrics in Prometheus format. It is a standard way to get USE-style resource metrics for machines. In containers, many teams rely on cAdvisor or the kubelet metrics instead, because those expose metrics per container rather than per host.

## 43: What are job and instance in Prometheus?

`job` and `instance` are two labels that Prometheus adds to every scraped series. `job` names a group of targets with the same role, such as `checkout-api`. `instance` identifies one target, usually as host and port. Together they let you aggregate across a fleet (`sum by (job)`) or inspect one process. Setting these labels consistently is part of a good naming design.

## 44: What does rate() do in PromQL?

`rate()` takes a counter over a time range and returns the per-second average increase, handling counter resets. For example, `rate(http_requests_total[5m])` gives the request rate averaged over the last five minutes. Use `rate()` for counters only, and choose a range that contains at least two scrapes, usually four times the scrape interval or more.

## 45: What is an observability backend?

An observability backend is the storage and query system for telemetry. Examples include Prometheus or Mimir for metrics, Loki or Elasticsearch for logs and Tempo or Jaeger for traces. Commercial products bundle these together. The backend choice affects cost, query speed, retention and how easily the data can move later, so the design should keep the instrumentation vendor-neutral and treat the backend as a replaceable part.

## 46: What is a log aggregator?

A log aggregator collects logs from many hosts or containers into one place for search and analysis. A typical pipeline has a collector (such as Fluent Bit, Vector or the OpenTelemetry Collector) on each node, a transport layer, and a storage and query system. Aggregation turns logs on a dozen machines into one searchable stream, which is the basic requirement for any fleet larger than a few hosts.

## 47: What is Loki?

Loki is Grafana's log storage system. Instead of indexing the full text of every line, it indexes only a set of labels, such as `namespace`, `app` and `level`, and stores the log lines compressed in chunks. Queries select streams by label and then filter the lines with a pattern. The design makes storage cheap and writes fast, but it means that high-cardinality labels should never be used as stream labels.

## 48: What are Jaeger and Tempo?

Both are distributed tracing backends. Jaeger, originally from Uber, stores and searches traces and has its own UI. Grafana Tempo stores traces in object storage and finds them mainly by trace ID, with search by attributes added on top, and it integrates with Grafana, Loki and Prometheus. Both accept OTLP. Tempo's object storage design is cheap at scale, while Jaeger is often chosen for its built-in UI and search.

## 49: What is a baseline in monitoring?

A baseline is the normal behavior of a metric, such as typical traffic by hour of the day and day of the week. Alerts based on a baseline detect unusual changes, such as traffic dropping by half at a time when it normally rises. Static thresholds are simpler, but a baseline avoids false alarms during predictable peaks. Prometheus can express baselines with offset comparisons, such as comparing to the same time last week.

## 50: What is instrumentation in a Node.js service?

Instrumentation is the code and configuration that make a service emit telemetry. In Node.js it includes an SDK setup module that runs before the application loads, auto-instrumentation for frameworks and clients, manual spans at business boundaries, metrics such as request histograms and a structured logger that carries trace IDs. Keeping this setup in one module, loaded first, avoids the common mistake of loading libraries before their patches are applied.

# Moderate Questions (51-100)

## 51: How do you set up the OpenTelemetry Node.js SDK with auto-instrumentation?

Put the SDK setup in its own file and load it before the application code, so the patches apply before libraries are required. With Node.js 22 you can use the `--import` flag:

```javascript
// instrumentation.js
import { NodeSDK } from "@opentelemetry/sdk-node";
import { getNodeAutoInstrumentations } from "@opentelemetry/auto-instrumentations-node";

const sdk = new NodeSDK({
  serviceName: "checkout-api",
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();
```

Start the app with `node --import ./instrumentation.js server.js`. The auto-instrumentation package also covers the common Node.js frameworks and database clients, so most HTTP and database calls produce spans without other changes.

## 52: How do you export traces and metrics over OTLP/HTTP from Node.js?

Create OTLP exporters and pass them to the SDK. Read the endpoint from the standard environment variable so the same code works in every environment:

```javascript
import { NodeSDK } from "@opentelemetry/sdk-node";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { OTLPMetricExporter } from "@opentelemetry/exporter-metrics-otlp-http";
import { PeriodicExportingMetricReader } from "@opentelemetry/sdk-metrics";

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter(), // reads OTEL_EXPORTER_OTLP_ENDPOINT
  metricReader: new PeriodicExportingMetricReader({
    exporter: new OTLPMetricExporter(),
    exportIntervalMillis: 15000,
  }),
});

sdk.start();
```

Point `OTEL_EXPORTER_OTLP_ENDPOINT` at the Collector, usually `http://otel-collector:4318`. Send data to the Collector rather than to the backend, so you can change the backend later without redeploying services.

## 53: How do you create a custom span around a business operation?

Get a tracer from the API and wrap the operation in `startActiveSpan`. The span becomes the active span for the callback, so child calls, including auto-instrumented database calls, become its children:

```javascript
import { trace, SpanStatusCode } from "@opentelemetry/api";

const tracer = trace.getTracer("checkout");

export async function reserveInventory(order) {
  return tracer.startActiveSpan("reserve-inventory", async (span) => {
    try {
      span.setAttribute("order.item_count", order.items.length);
      const result = await inventory.reserve(order.items);
      span.setAttribute("inventory.reserved", result.ok);
      return result;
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

Keep span names low-cardinality (a verb and noun, not an order ID) and put identifiers in attributes.

## 54: How do you record request latency with prom-client?

Use a histogram with buckets that match your SLO threshold, and label it with the route template rather than the raw URL:

```javascript
import { Histogram, Counter } from "prom-client";

export const httpDuration = new Histogram({
  name: "http_request_duration_seconds",
  help: "HTTP request latency in seconds",
  labelNames: ["method", "route", "status_code"],
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
});

export const httpErrors = new Counter({
  name: "http_request_errors_total",
  help: "Requests that returned a 5xx status",
  labelNames: ["method", "route"],
});
```

Include a bucket at the SLO threshold (here 0.25 s), so you can compute the share of requests under the threshold exactly. Buckets between thresholds only give an estimate.

## 55: How do you expose a /metrics endpoint in Express with prom-client?

Create a registry, collect the default Node.js metrics once and serve the registry's text format from an endpoint. Protect the endpoint at the network level or with a separate port, since it reveals internal details:

```javascript
import express from "express";
import { register, collectDefaultMetrics } from "prom-client";

collectDefaultMetrics({ prefix: "nodejs_" });

const app = express();

app.get("/metrics", async (req, res) => {
  res.set("Content-Type", register.contentType);
  res.end(await register.metrics());
});
```

`collectDefaultMetrics` adds process CPU, memory, handle counts and event loop lag. Start it once at boot, not per request. Serve `/metrics` on an internal port when the service is public-facing.

## 56: How do you propagate trace context across HTTP and a message queue?

For HTTP, auto-instrumentation handles the `traceparent` header on both sides. For a queue, the producer must inject the context into the message headers, and the consumer must extract it and start a span as a child:

```javascript
import { context, propagation, trace, SpanKind } from "@opentelemetry/api";

const tracer = trace.getTracer("orders-producer");

export function publish(channel, payload) {
  tracer.startActiveSpan(
    "publish order-created",
    { kind: SpanKind.PRODUCER },
    (span) => {
      const headers = {};
      propagation.inject(context.active(), headers);
      channel.sendMessage({ payload, headers });
      span.end();
    },
  );
}

export function handle(message) {
  const parent = propagation.extract(context.active(), message.headers);
  return context.with(parent, () =>
    tracer.startActiveSpan(
      "process order-created",
      { kind: SpanKind.CONSUMER },
      (span) => {
        try {
          // process the message
        } finally {
          span.end();
        }
      },
    ),
  );
}
```

Use the `PRODUCER` and `CONSUMER` span kinds so backends can draw the queue hop correctly.

## 57: How do you put trace IDs into logs with pino?

Read the active span context on each log call with a mixin. The mixin runs for every log line, so the trace ID appears without the developer adding it by hand:

```javascript
import pino from "pino";
import { trace } from "@opentelemetry/api";

export const logger = pino({
  mixin() {
    const ctx = trace.getActiveSpan()?.spanContext();
    if (!ctx) return {};
    return { traceId: ctx.traceId, spanId: ctx.spanId };
  },
});
```

Keep the field names stable (`traceId` and `spanId`), since the Grafana derived-field setup and log queries depend on them. Use the same names across all services.

## 58: How do you choose histogram buckets?

Start from the SLO thresholds and the expected latency range. Include a bucket at each threshold you alert on, then add buckets that show the shape of the distribution around the typical value and the tail. Avoid many buckets: each bucket is a separate series per label set, so 20 buckets across 10 routes and 5 status codes adds 1,000 series. For new metrics, native histograms in Prometheus avoid this trade-off, as covered later in this file.

## 59: How do you keep metric label cardinality under control?

Use label values from a fixed set. Replace raw paths with route templates, map user agents to a small list of families and drop IDs entirely. Set a series budget per metric and check it in CI or with `count by (__name__) ({__name__=~".+"})` in Prometheus. Put the detailed identifiers on traces and logs, where high cardinality is affordable.

## 60: How do you configure head-based sampling in the Node.js SDK?

Use a parent-based sampler with a ratio at the root. Child services then follow the parent's decision, which keeps traces whole:

```javascript
import { NodeSDK } from "@opentelemetry/sdk-node";
import {
  ParentBasedSampler,
  TraceIdRatioBasedSampler,
} from "@opentelemetry/sdk-trace";

const sdk = new NodeSDK({
  sampler: new ParentBasedSampler({
    root: new TraceIdRatioBasedSampler(0.1), // keep 10% of new traces
  }),
});
```

The root service decides, and downstream services honor it through the sampled flag in `traceparent`. The main limit is that the decision is made before the outcome is known, so errors and slow requests can be lost.

## 61: Why use tail-based sampling, and what does it cost?

Tail sampling decides after the trace is complete, so it can keep every error, every slow trace and a small random share of the rest. The Collector's tail sampling processor does this. The cost is memory and coordination: the Collector must hold spans until the trace finishes (a decision wait such as 10 s), and every span of one trace must reach the same Collector instance. Plan for the memory this uses and for the load-balancing layer that routes by trace ID.

## 62: How do you structure an OpenTelemetry Collector pipeline?

Define receivers, processors and exporters, then wire them into pipelines per signal:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 80
    spike_limit_percentage: 20
  batch:
    send_batch_size: 8192
    timeout: 5s

exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp/tempo]
```

Components are defined in the file but only run when a pipeline lists them, so an unused definition does nothing. Check the component names against the Collector distribution you ship, since some processors are in the contrib build only.

## 63: When do you run the Collector as an agent and when as a gateway?

An agent runs next to each workload, on every node or as a sidecar. It handles local collection, host metadata and light processing, and it sends data onward. A gateway is a shared, scaled-out pool that receives from agents and does heavy work such as tail sampling, routing and remote write. A common design uses agents for collection and a gateway tier for the decisions that need a view of whole traces or whole tenants.

## 64: Why does the order of processors in a pipeline matter?

Processors run in the order listed. Put `memory_limiter` first, so it can refuse data before other processors use memory. Put `batch` near the end, so it groups data that is already filtered and enriched. Put redaction and attribute changes before exporters, so sensitive values never leave the Collector. A filter placed after a batch processor may not drop what you intended because the batch has already formed.

## 65: How does the memory_limiter processor protect a Collector?

It checks memory use at a fixed interval. Above a soft limit it starts refusing new data, and above a hard limit it forces garbage collection. The result is backpressure to the senders instead of an out-of-memory crash that loses everything in flight. Set the limit below the container memory limit, with headroom for spikes, and alert when the refused-data counters rise.

## 66: How do you compute a p99 latency from a histogram in PromQL?

Aggregate the buckets across instances, keeping the `le` label, and pass them to `histogram_quantile`:

```promql
histogram_quantile(
  0.99,
  sum by (le, route) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

The `sum by (le)` step is required. Dropping `le` or summing after the quantile gives meaningless numbers. The result is an estimate that depends on bucket boundaries, so the answer is only as precise as the buckets near the value.

## 67: How do you compute an error ratio with PromQL?

Divide the rate of failed requests by the rate of all requests, keeping the same labels on both sides:

```promql
sum by (route) (rate(http_requests_total{status_code=~"5.."}[5m]))
/
sum by (route) (rate(http_requests_total[5m]))
```

Use a range long enough to smooth out noise, such as 5 minutes for alerts and 1 hour for dashboards. Note the division returns no data when there are no requests, which should be handled in alert rules.

## 68: How do you design an SLO alert with multi-window burn rates?

A burn rate is how fast the error budget is spent compared with the rate that would use it up exactly at the end of the window. A burn rate of 14.4 over one hour spends 2% of a 30-day budget. The Google SRE workbook pairs a fast window with a slow one so that alerts fire quickly on big spikes and do not fire on brief blips:

```promql
# Page when the 1h and 5m error ratios both exceed 14.4x the budget
(
  sum(rate(http_requests_total{status_code=~"5.."}[1h]))
  / sum(rate(http_requests_total[1h]))
  > (14.4 * 0.001)
)
and
(
  sum(rate(http_requests_total{status_code=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))
  > (14.4 * 0.001)
)
```

Here 0.001 is the error budget for a 99.9% SLO. Add a second, slower rule (for example 6x over 6h and 30m) that opens a ticket instead of a page.

## 69: How do you write a Prometheus alert rule?

A rule has an expression, a `for` duration that the condition must hold, labels for routing and annotations for humans:

```yaml
groups:
  - name: checkout
    rules:
      - alert: CheckoutHighErrorRate
        expr: |
          sum(rate(http_requests_total{job="checkout-api",status_code=~"5.."}[5m]))
          / sum(rate(http_requests_total{job="checkout-api"}[5m])) > 0.02
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "Checkout error ratio above 2% for 10 minutes"
          runbook_url: "https://runbooks.example.com/checkout-errors"
```

The `for` clause stops single bad scrapes from paging anyone. Put a runbook link in the annotations, so the on-call engineer starts with the steps rather than a blank screen.

## 70: How does Alertmanager group, inhibit and silence alerts?

Alertmanager receives firing alerts from Prometheus and routes them. Grouping combines related alerts into one notification, for example all alerts for one cluster. Inhibition suppresses dependent alerts when a root alert fires, such as hiding service latency alerts while a cluster is unreachable. Silences mute alerts for a fixed time, usually during planned maintenance. Routing trees send each group to the right team by label, which is where an alert reaches the correct on-call rotation.

## 71: What are recording rules, and when should you use them?

A recording rule precomputes an expression and stores the result as a new series. Use one when a dashboard or alert runs an expensive query many times, such as a per-route error ratio across hundreds of series. Name them with the level:metric:operation convention, for example `route:http_requests:error_ratio_rate5m`. The trade-off is extra storage and a delay of one evaluation interval, but dashboards and alerts become fast and consistent.

## 72: How do exemplars link a metric to a trace?

An exemplar is a sample on a histogram bucket that carries a trace ID. When a latency bucket spikes, Grafana can show exemplar dots on the graph, and clicking one opens the trace that caused the slow request. Exemplar support depends on the client library and the metrics SDK version, so confirm that your client emits them before relying on this. Adding the trace ID as a normal label is a common mistake, because every trace then creates a new series.

## 73: How do you structure logs so that Loki queries are cheap?

Loki's cost depends on the number of streams. Use a few stream labels that are bounded, such as `namespace`, `app`, `container` and `level`. Put everything else in the log body as structured JSON, and filter it at query time with a parser:

```logql
{namespace="checkout", app="api"} | json | level="error" | orderId="o_123"
```

The `| json` stage parses the body only for the lines that match the stream selector, so the query stays fast. Adding `orderId` as a stream label would create a stream per order and overload the ingesters.

## 74: How do Loki and Elasticsearch differ for logs?

Elasticsearch indexes the full text of each log line in inverted indexes. It supports fast free-text search and rich aggregations, but it needs more storage and memory, and it is harder to run at very high volume. Loki indexes only labels and stores the log text in compressed chunks in object storage. It is cheaper and simpler to operate, but it answers unlabeled full-text searches by scanning the chunks. Choose Elasticsearch when ad hoc search across all fields is a core workflow, and Loki when logs are mostly accessed by known labels and the cost of indexing everything is too high.

## 75: How do you control log volume and cost?

Start by measuring which services and levels produce the most bytes. Then reduce volume at the source: lower the default level, remove repeated lines in hot loops, sample verbose success logs, and drop noisy health-check requests. In the pipeline, the Collector can filter and sample logs before they reach storage. Keep errors and audit logs complete, and set retention per stream so that high-volume debug logs expire quickly.

## 76: How do you instrument a background worker or async job?

Treat each job as a trace. Start a root span when the job is dequeued, record the job type, attempt number and queue name as attributes, and record the outcome as the span status. If the job was enqueued inside a request, link the job span to the producing span instead of making it a child, since the job may run long after the request ended:

```javascript
import {
  trace,
  SpanKind,
  SpanStatusCode,
  propagation,
  context,
} from "@opentelemetry/api";

const tracer = trace.getTracer("jobs");

export async function runJob(job) {
  const parent = propagation.extract(context.active(), job.headers ?? {});
  return context.with(parent, () =>
    tracer.startActiveSpan(
      `job ${job.type}`,
      { kind: SpanKind.CONSUMER, attributes: { "job.attempt": job.attempt } },
      async (span) => {
        try {
          await job.handler(job.payload);
        } catch (err) {
          span.recordException(err);
          span.setStatus({ code: SpanStatusCode.ERROR });
          throw err;
        } finally {
          span.end();
        }
      },
    ),
  );
}
```

Also emit a counter for completed and failed jobs and a histogram for duration, so the queue has RED-style dashboards.

## 77: How do you keep personal data out of telemetry?

Decide what counts as personal data before instrumenting. Remove or hash fields such as email, name, IP address and card numbers at the source, in the logger and the span processor, not only in the storage layer. The Collector can add a second line of defense with the `attributes` processor (delete or hash keys) and the `redaction` processor. Review request body logging carefully, since bodies often contain secrets and personal data that were never meant for logs.

## 78: When do you use a span link instead of a parent span?

Use a parent when the work is a direct, synchronous part of the caller's operation, such as an HTTP call that the caller waits for. Use a span link when one operation triggers work that runs separately, such as a batch job that handles many requests, or a message consumer that processes events from several producers. A link keeps the causal relation without forcing the child to sit inside the parent's time range, and it keeps the trace of each producer readable.

## 79: How do you measure queue lag as a metric?

Record the age of each message at consumption time: the difference between now and the enqueue timestamp carried in the message. Expose it as a histogram, and also expose a gauge for the current backlog if the broker does not provide one. Alert on sustained lag rather than on a single value, because a short spike is normal after a deploy. For brokers such as Kafka, the consumer group lag metric from the exporter is usually the better signal.

## 80: How do you monitor Node.js event loop lag?

`collectDefaultMetrics` from prom-client includes event loop lag and handle metrics. Lag matters because a blocked event loop delays every request in the process, including health checks and metrics scrapes. For finer detail, use the `perf_hooks` event loop histogram and export its percentiles:

```javascript
import { monitorEventLoopDelay } from "node:perf_hooks";
import { Gauge } from "prom-client";

const loop = monitorEventLoopDelay({ resolution: 20 });
loop.enable();

const p99 = new Gauge({
  name: "nodejs_eventloop_delay_p99_ms",
  help: "Event loop delay p99 in milliseconds",
  collect() {
    this.set(loop.percentile(99) / 1e6);
    loop.reset();
  },
});
```

Alert on sustained p99 lag above a threshold, and link it with CPU and garbage collection panels to find the cause.

## 81: How do you debug missing traces in a service?

Work from the source to the backend, one hop at a time. Confirm the SDK starts before any other code loads, that the exporter endpoint resolves from the pod, and that the Collector logs show received spans. Then check sampling, because a low ratio looks like missing traces. Check propagation at each hop by logging the `traceparent` header. Finally check whether a proxy or gateway strips the header. Most "missing" traces turn out to be a proxy that drops context or a sampler set to a low ratio.

## 82: How do you debug a metric that shows no data?

Check the query in three steps. First, confirm the target is up with `up{job="..."}`. Second, check that the metric exists under that name, since a rename in the code (or a unit change from milliseconds to seconds) is a common cause. Third, check the labels: a changed route template or an added label breaks matching. A query that returns nothing is often a label mismatch, not a missing metric, so compare the output of `count by (__name__) ({job="..."})` with the expected names.

## 83: How do you use Grafana variables for multi-service dashboards?

Create template variables for the dimensions that change: `namespace`, `service`, `region` and `environment`. Build the variable's query from the metric itself, for example `label_values(http_requests_total{namespace="$namespace"}, job)`, so the list stays current. Use a multi-value setting with `All` for overview dashboards, and reference variables in panel queries with regex matching, such as `job=~"$service"`. Keep one dashboard per service type rather than one per service, so changes apply to everything.

## 84: How do you design RED dashboards for a service?

Give each service one top row with the three RED signals: request rate, error ratio and latency percentiles (p50, p95, p99 from one histogram). Add a row of breakdowns by route and by downstream dependency. Show the SLO line on the latency and error panels, so the viewer sees whether the service meets its target at a glance. Keep resource (USE) panels in a separate row below, so the user experience comes first.

## 85: How do you apply the USE method to a database connection pool?

Utilization is the number of connections in use divided by the pool size. Saturation is the number of requests waiting for a connection, which is the key signal, because a non-zero queue means users are waiting. Errors include connection timeouts and failed checkouts. Most client libraries expose these as gauges and counters, so export them with prom-client or the OpenTelemetry metrics API, and alert on a sustained queue rather than on high utilization alone, since a pool at 90% with no queue is working as designed.

## 86: How do you monitor endpoints from outside with synthetic checks?

Synthetic checks run from outside your network, usually on a schedule, to confirm that users can reach the service. The Prometheus blackbox exporter probes HTTP, TCP, DNS and ICMP targets and reports `probe_success` and `probe_duration_seconds`. Run probes from more than one region, so a regional network problem is not confused with an outage. Synthetic checks catch problems that internal metrics miss, such as DNS, certificates and load balancer errors.

## 87: What are the trade-offs between pull and push for metrics?

Pull makes the monitoring system decide the scrape rate, shows down targets clearly and keeps producers simple. Push lets short-lived or firewalled workloads send data without being reachable. The Prometheus Pushgateway supports push for batch jobs, but it keeps the last value forever unless someone deletes it, so it can hide a failed job. Use the Pushgateway only for batch jobs that end, and push a job-completion timestamp so alerts can detect missing runs.

## 88: How do you monitor short-lived batch jobs?

Have the job record its own metrics and push them when it finishes. The most useful series are the last success timestamp (`batch_last_success_timestamp_seconds`), the duration, and the processed and failed record counts. Alert when the last success is older than the expected schedule, using `time() - batch_last_success_timestamp_seconds > 2 * 86400`. This catches a job that stopped running, which a failure counter alone cannot detect.

## 89: How do you handle clock skew in traces?

Spans store timestamps from the local clock of each host, so a host with a clock that is a few hundred milliseconds off can show a child span starting before its parent. Keep hosts synchronized with NTP or chrony, and monitor clock offset with the node_exporter's time collector. When reading traces, treat small negative gaps as skew, not as a bug in the code, and check the host clock before reporting an issue in the instrumentation.

## 90: How should resource attributes be set in a service?

Set attributes that identify the service once, at the SDK level, through environment variables or the resource API. Use `service.name`, `service.version` and `deployment.environment.name`, and let the platform add `k8s.pod.name` and the cloud region with resource detectors. Do not set these per span, since every span then carries repeated and possibly inconsistent values. Consistent resource attributes are what make service maps and environment filters work.

## 91: How do you use OpenTelemetry in serverless functions?

Functions are short-lived, so the default batch exporter can lose data when the runtime freezes. Flush the pending telemetry before the handler returns, using the provider's `forceFlush` method, or use a Lambda layer with the Collector that runs as an extension. Cold starts add startup cost, so initialize the SDK once per container, not per invocation. Keep the span count per invocation small, since serverless platforms bill for ingestion.

## 92: How do you flush telemetry on shutdown?

Stop accepting traffic, then shut the SDK down so the batch processors send what is queued. The `NodeSDK` object has a `shutdown` method that returns a promise. Call it on `SIGTERM` after the HTTP server closes, and set a timeout so the process does not hang if the backend is slow:

```javascript
const sdk = new NodeSDK({/* exporters */});
sdk.start();

async function shutdown() {
  await new Promise((resolve) => server.close(resolve));
  await Promise.race([
    sdk.shutdown(),
    new Promise((resolve) => setTimeout(resolve, 5000)),
  ]);
  process.exit(0);
}

process.on("SIGTERM", shutdown);
```

Kubernetes gives a pod a grace period (30 s by default), so the timeout should sit well inside it.

## 93: How do you redact or drop attributes in the Collector?

Use the `attributes` processor with `delete` or `hash` actions on keys that must not leave the cluster, and the `redaction` processor for pattern-based masking, such as card numbers in string values. Place these processors before the exporter, and test them with sample data, because a processor that runs after the exporter has no effect on what was already sent. Log the number of removed attributes to confirm the rule is active.

## 94: How do you control trace storage cost?

Trace cost grows with span count and span size. Reduce both: sample successful, fast requests at a low rate, keep all errors and slow requests through tail sampling, avoid instrumenting internal helper functions, and trim large attributes such as full request bodies. Measure ingestion per service and set a budget. Tracing everything at a high rate for a week often costs more than the whole metrics stack, so decide what the traces are for before choosing the rate.

## 95: How do you separate telemetry for multiple tenants?

Decide whether tenants need isolation for security, for cost or only for filtering. For filtering, add a `tenant.id` attribute on spans and logs, but keep it off metric labels when there are many tenants. For isolation, use separate tenants in the backend (Mimir and Loki support per-tenant headers through the `X-Scope-OrgID` header) and enforce that each team's dashboards query only its own tenant. Always check that the tenant header cannot be spoofed by the client.

## 96: How do you send Prometheus data to long-term storage?

Configure `remote_write` in the Prometheus configuration. Prometheus then streams samples to the receiver, which can be Mimir, Thanos Receive or a managed service:

```yaml
remote_write:
  - url: https://mimir.example.internal/api/v1/push
    queue_config:
      max_samples_per_send: 2000
      capacity: 20000
    write_relabel_configs:
      - source_labels: [__name__]
        regex: "go_.*|process_.*"
        action: drop
```

The `write_relabel_configs` section drops series before they leave Prometheus, which is the cheapest place to control volume. Watch the remote write lag metrics, since a slow receiver makes Prometheus buffer data in its WAL.

## 97: How do you use metrics to compare a canary release with the stable version?

Run the new version on a small share of traffic and label its metrics with the version or track label. Compare the RED signals and resource use for the canary and stable series over the same window. A query such as `sum by (version) (rate(http_requests_total{status_code=~"5.."}[10m])) / sum by (version) (rate(http_requests_total[10m]))` shows the error ratios side by side. Automated canary analysis tools compare these signals statistically and roll back when the canary is worse, which avoids judgment errors under pressure.

## 98: How do you link runbooks to alerts?

Put a `runbook_url` annotation in each alert rule, and make it point to a page with the symptom, likely causes, the first queries to run and the escalation path. Alerts without a runbook force the on-call engineer to start from scratch. Review the runbook after each incident, and remove alerts that no runbook can make actionable, since an alert nobody can act on only adds noise.

## 99: How do you test Prometheus alert rules before shipping them?

Use `promtool`, which ships with Prometheus. Check the syntax with `promtool check rules rules.yml`, then write unit tests that feed synthetic series and assert which alerts fire and when:

```yaml
rule_files:
  - rules.yml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'http_requests_total{job="checkout-api",status_code="500"}'
        values: "0+10x20"
      - series: 'http_requests_total{job="checkout-api",status_code="200"}'
        values: "0+10x20"
    alert_rule_test:
      - eval_time: 15m
        alertname: CheckoutHighErrorRate
        exp_alerts: []
```

Run the tests in CI with `promtool test rules`. Tests catch label typos and wrong thresholds before they page someone at night.

## 100: How does Prometheus discover targets in Kubernetes?

Prometheus uses `kubernetes_sd_configs` to query the Kubernetes API for pods, services, endpoints or nodes, and it builds scrape targets from their annotations and labels through relabeling. The Prometheus Operator makes this declarative with `ServiceMonitor` and `PodMonitor` resources, which select services or pods by label. Discovery keeps targets in sync during deploys, so new pods are scraped without editing a config file. Limit discovery to the namespaces you need, since scanning a whole large cluster increases load on the API server.

# Advanced Questions (101-150)

## 101: How would you design an observability platform for 500 microservices?

Start with the requirements: how many services, how much telemetry per day, which teams query it, and what the retention and compliance rules are. Then set the architecture in layers. Every service uses OpenTelemetry SDKs with one shared setup package and semantic conventions. Each Kubernetes node runs a Collector agent for local collection. A regional gateway tier does routing, redaction and tail sampling. Metrics go to a horizontally scaled, multi-tenant store such as Mimir, logs go to Loki and traces go to Tempo, all behind Grafana. The design should also define ownership: a platform team runs the pipeline and the shared dashboards, while each service team owns its metrics, alerts and SLOs. Cost attribution per team and a cardinality budget are part of the design from day one, not later additions.

## 102: How does Prometheus store data internally?

Prometheus writes incoming samples first to a write-ahead log (WAL) on disk, which lets it recover after a crash. The most recent data sits in the in-memory head block, indexed by series. Every two hours, the head is compacted into an immutable block on disk, which holds chunks of compressed samples and an inverted index from label pairs to series IDs. Queries read the index to find matching series, then read their chunks. Memory use scales mainly with the number of active series in the head, not with the sample rate, which is why cardinality is the main capacity limit. Retention is enforced by deleting old blocks.

## 103: How do you scale Prometheus horizontally?

A single Prometheus is limited by its series count and disk. The usual options are functional sharding, where each Prometheus scrapes a different set of services or clusters, and hashing, where a relabeling rule assigns targets to shards. For a global view, federation pulls summarized series from shards, or a remote storage layer (Thanos, Mimir or Cortex) receives data from all shards and answers queries across them. Federation works for aggregated data but loses detail, while remote storage keeps the full detail at the cost of running another system.

## 104: What are the trade-offs between Thanos, Mimir and Cortex?

All three extend Prometheus with long-term, multi-tenant storage and a global query view. Thanos keeps the Prometheus servers as the scrape layer and adds sidecars that upload blocks to object storage, which makes it easy to adopt incrementally. Mimir and Cortex are write-path systems that accept remote write from Prometheus or the Collector, split the data into ingesters and store-gateways, and scale out as separate components. Mimir is the Grafana Labs successor to Cortex, and it is the usual choice in Grafana stacks. Thanos fits teams that want to keep their existing Prometheus setup, while Mimir fits teams that want a central metrics service.

## 105: How does Loki index logs, and why does label cardinality matter?

Loki builds an index that maps each stream (a unique set of labels) to the chunks that hold its lines. Each new stream creates index entries, and each chunk is flushed for each stream on a timer, so the number of active streams drives memory use in the ingesters and the size of the index. A label with a value per request, such as a trace ID, creates millions of tiny streams with tiny chunks, which slows ingestion and queries. The fix is to keep stream labels to a small set of bounded values, and to filter on the content of the log line instead.

## 106: How would you design a log pipeline for 10 TB per day?

First reduce the volume: most of the bytes usually come from a few noisy services and debug output. Then design the pipeline in stages. Agents on each node (Fluent Bit or the Collector) parse, add the minimal labels and forward over a buffered transport such as Kafka, which absorbs spikes and lets the storage fall behind without losing data. Consumers write to object-storage-backed storage such as Loki or an Elasticsearch cluster with hot and cold tiers. Sizing follows from the ingest rate, compression ratio (often 5 to 10 times for text logs) and retention. Monitor the lag of each stage, the dropped-line counters and the ingestion error rate, because logs that never arrive cannot be debugged later.

## 107: How does tail sampling scale across a Collector cluster?

Tail sampling needs every span of a trace in one Collector instance. A load-balancing exporter in the agent tier hashes the trace ID and sends all spans for that trace to the same gateway. The gateways then hold spans in memory for the decision window and export only the sampled traces. Scale is limited by memory per gateway (spans times trace count times decision wait), so you size the tier by trace rate and by the average number of spans per trace. Changing the number of gateways reshuffles trace IDs, so a rolling change can split traces for the decision window; plan scaling changes during quiet periods.

## 108: Why does tail sampling need every span of a trace on one instance?

A sampling policy such as "keep traces with any error" is only true when the processor sees the whole trace. If one span of a trace goes to another instance, that instance sees a partial trace and decides on incomplete information. The partial trace may be dropped, or a fragment may be kept without its root. The consistent-hashing step is therefore not an optimization. It is the correctness requirement that makes tail sampling produce whole traces.

## 109: What failure modes does the telemetry export pipeline have?

The pipeline can fail at the application (a full in-memory queue drops spans), in the network (retries and timeouts), in the Collector (memory pressure refuses data), and at the backend (rejected writes, rate limits and slow queries). Each stage needs a bounded queue with a defined drop policy, retries with exponential backoff and jitter, and counters for refused, dropped and failed items. Exporters in the Collector support a persistent sending queue on disk, which survives restarts at the cost of disk I/O. Design the system so that telemetry loss degrades gracefully: losing some traces during an outage is acceptable, while blocking the application on telemetry export is not.

## 110: How does the batch span processor drop data, and how do you detect it?

The batch span processor in the SDK keeps a bounded queue of finished spans. When the exporter cannot keep up, the queue fills, and new spans are dropped instead of blocking the caller. The drop is silent unless you measure it. Watch the SDK's diagnostic logs, the exporter's failure counters and the Collector's refused-spans metrics, and compare span counts at the application and the backend for a sample of services. Tune the queue size and batch timeout for the traffic level, and avoid synchronous exporters in request paths.

## 111: How do you design SLOs for a system with dependencies?

A service's availability cannot exceed the availability of its critical dependencies, unless it has a fallback. Start by drawing the dependency graph for each user journey and computing the composite availability from the critical path. For a checkout that calls payments at 99.9% and inventory at 99.95%, the best achievable path is about 99.85%. Set SLOs that are reachable given the dependencies, and make dependency failures visible in the budget, for example by measuring the user journey and not each service alone. Where a dependency cannot meet its share, invest in a fallback, such as a cached response or a queued write, and then the SLO can count the degraded path as success.

## 112: How do you calculate burn rate and choose alert windows?

Burn rate is the observed error ratio divided by the allowed error ratio (1 minus the SLO). A burn rate of 1 uses the budget exactly over the SLO window. Choose the windows by how much budget each alert should represent before it fires. A 1-hour window at a burn rate of 14.4 spends 2% of a 30-day budget, which is worth a page. A 6-hour window at a burn rate of 6 spends 5%, which is worth a ticket. Use two windows with a short confirmation window to stop alerts from firing after the problem ends, and test the thresholds against past incidents to see how often each would have fired.

## 113: Should alerts be based on symptoms or on causes?

Page on symptoms that users feel, such as a high error ratio, slow checkouts or a burning SLO. Cause alerts, such as high CPU or a full disk, are useful for tickets and dashboards, and they should page only when they predict a user symptom soon, such as a disk that fills in four hours. The reason is that a cause can exist with no user impact, so a page on high CPU wakes someone for no reason, while a symptom alert always means something is wrong. Each page should have a runbook, and the team should review the pages each week and remove any that did not require action.

## 114: How do you design alerting for a flapping service?

A flapping service repeatedly crosses the threshold, which sends a stream of notifications. Use a `for` duration so brief spikes do not fire, add hysteresis by using a lower threshold for resolution than for firing, and group alerts with Alertmanager so repeated notifications are merged. Use `keep_firing_for` (in newer Prometheus versions) to hold the alert state for a while after the condition clears, which stops rapid firing and resolving. If the flapping is real, the alert is correct, and the fix belongs in the service.

## 115: What security risks does telemetry data introduce?

Telemetry is often less protected than production data, yet it can contain secrets such as tokens in URLs, personal data in logs and internal topology in metrics and traces. The `/metrics` endpoint can reveal routes, versions and dependencies to anyone who can reach it. Mitigate with several controls: filter secrets at the source and in the Collector, restrict access to the metrics and logs endpoints with network policies, limit who can query production telemetry in Grafana, and audit access. Treat telemetry storage as a data store with its own retention, encryption and access rules.

## 116: How do you secure the OTLP endpoint?

Use TLS on the OTLP receiver, and require client authentication. Options include mutual TLS between services and the Collector, bearer tokens validated by an authentication extension in the Collector, and network policies that allow only the namespaces that send telemetry. Never expose the OTLP port to the public internet. Rotate certificates automatically, since expired certificates silently stop all telemetry, and alert when the refused-data counters rise, because an authentication failure looks like a sudden drop in data.

## 117: How do you design multi-region observability with data residency rules?

Keep telemetry in the region where it is produced when residency rules require it. Each region runs its own Collector gateway and storage, and a global Grafana queries the regional stores through a federated data source. Not all data can stay local: a global SLO and cross-region dashboards need aggregated metrics, so ship only the aggregates and strip personal data before export. Make the residency rules explicit in the Collector configuration, test that no raw logs leave the region, and document which data types are global and which are local.

## 118: How do you handle high-cardinality data without losing it?

Use the signal that fits the question. Metrics are for aggregates and must have bounded labels. High-cardinality detail, such as a user ID or order ID, belongs in traces and in wide structured log events that contain many attributes per event. Exemplars link an aggregate bucket to a single trace that caused it. Use tail sampling to keep the traces that matter, and recording rules to precompute the dimensions that dashboards need. Some backends also support high-cardinality metrics with a cost model, but the design should not depend on them.

## 119: What is the cost model of metrics, logs and traces?

Metrics cost depends on series count and scrape frequency, and storage is cheap per sample but grows with cardinality. Logs cost depends on bytes ingested and bytes stored, and indexing adds cost in Elasticsearch-style systems. Traces cost depends on span count and span size, so a single request in a deep call graph can cost more than a hundred log lines. Control cost by setting budgets per signal and per team, reducing the input (cardinality limits, log levels, sampling), tiering storage (hot and cold), and shortening retention for the most verbose data. Show cost per team in dashboards, since teams change behavior when they see their numbers.

## 120: How does observability fit into incident response?

Telemetry is the evidence for the incident timeline. The on-call engineer starts with the SLO dashboard, uses the error budget to decide whether to roll back, and follows exemplars and trace IDs to the failing component. Each incident should produce data for the postmortem: when the alert fired, when it was acknowledged and what the first hypothesis was. Good teams also measure detection and recovery times (MTTD and MTTR), so the post-incident review shows whether the telemetry helped. Add a missing signal to the backlog after each incident, so the next one is faster to diagnose.

## 121: How does context propagation work across async boundaries in Node.js?

Node.js runs callbacks and promises on an event loop, so there is no thread-local storage that follows a request. OpenTelemetry's Node.js context manager uses `AsyncLocalStorage` from `node:async_hooks`, which keeps a store value across asynchronous continuations. When you call `context.with(ctx, fn)`, the store is set for everything started inside `fn`, including timers, promises and callbacks. Problems arise with code that runs outside this chain, such as work scheduled by a native module or a shared worker pool. In those cases, capture the context at the entry point and pass it explicitly, as the queue consumer example earlier in this file does.

## 122: How does the OpenTelemetry context object work internally?

The context is an immutable map of keys to values. The active span is one value stored under a key the tracing API defines. `context.with` returns a new context and runs a function with it active, while `context.active` reads the current one. Because the object is immutable, a child operation cannot change the parent's span by accident. The Node.js context manager stores the current context in `AsyncLocalStorage`, which is why each concurrent request sees its own span. This design also means that a library can read the active span without knowing which SDK created it.

## 123: How would you migrate a service from a vendor SDK to OpenTelemetry without losing continuity?

Run both in parallel for a period. Keep the vendor agent for the existing dashboards and alerts, and add OpenTelemetry with the same service name and resource attributes, so the data lines up. Compare the signal counts and key metric values for a week to confirm parity. Map the old metric names to the new ones with recording rules or relabeling, so dashboards and alerts keep working. Migrate one service at a time, starting with low-risk ones, and remove the vendor agent only after the dashboards and alerts are moved and verified. Document the mapping, because the new names will diverge from the old ones over time.

## 124: How do you monitor the monitoring system?

The observability pipeline is a production system, so it needs its own alerts. Monitor the scrape health of Prometheus (`up` for each target, scrape duration and failure counts), the rule evaluation duration, the remote write lag, the Collector refused and dropped counters, the Loki and Tempo ingestion errors and the disk and memory use of each component. Send these alerts through a different path from the application alerts, such as a separate Alertmanager or an external dead man's switch, so a failure of the pipeline does not hide itself.

## 125: How do you keep observability working through a breaking release?

Breaking changes often rename metrics, change labels or drop spans, and they silently break dashboards and alerts. Include telemetry in the release checklist: list the metric and span names that the release changes, add the new names alongside the old ones for one release, and run recording rules that map old names to new ones. Test alert rules with promtool on the new metrics before deploy, and compare the dashboards before and after in a staging environment. Announce the change to the owners of dashboards and alerts, and remove the old names only after the window passes.

## 126: Why can you not average percentiles across instances?

A p99 is a rank statistic, and the p99 of a set of instances is not the average of each instance's p99. If one instance handles ten times the traffic, the average of percentiles gives it the same weight as the others, which hides the real tail. Histograms solve this because bucket counts add up across instances, and `histogram_quantile` runs on the summed buckets. Summaries cannot be merged, which is why dashboards that show a fleet-wide percentile should always aggregate the histogram first.

## 127: What are native histograms in Prometheus, and why do they matter?

Native histograms store a histogram as one sparse sample with exponential bucket boundaries, instead of one series per bucket. They are part of Prometheus 3 and are the direction the project is taking for histograms. They remove the need to pick bucket boundaries in advance, they keep a useful resolution across a wide range, and they reduce the number of series because each histogram is one series. The trade-off is that clients, queries and dashboards must support them, so check the versions of your client libraries and Grafana before switching, migrate one metric at a time and test the dashboards.

## 128: How does Prometheus handle out-of-order samples?

Prometheus expects samples to arrive in timestamp order for each series. Late samples, for example from a remote write queue that retries after a network problem, are rejected by default. The out-of-order ingestion option accepts samples within a configured time window, stored in a separate buffer until compaction. This is useful for remote writers and for systems that batch telemetry, but it adds memory and compaction work. Enable it only with a bounded window that matches the real delay, and monitor the rejected-sample counters.

## 129: How do you govern metric names and labels across many teams?

Without rules, teams create names with different units, label sets and meanings, which breaks shared dashboards. Publish a naming guide that follows the OpenTelemetry semantic conventions and the Prometheus naming rules: base units (seconds, bytes), a `_total` suffix on counters and unit suffixes on histograms. Enforce the rules automatically, with linting in CI (such as the Prometheus `promtool check metrics` command) and with an ingest-time policy that rejects names that break the rules. Review new metrics through a lightweight process, and keep a catalog that lists the owner of each metric.

## 130: How do you design a telemetry schema for an organization?

A telemetry schema defines the names, types, units, labels and attributes that every service emits. Start from the OpenTelemetry semantic conventions for HTTP, database and messaging, and add organization-specific attributes such as `tenant.id` and `business.unit`. Version the schema, so changes go through a deprecation path, and provide a shared SDK package that sets the required resource attributes and naming helpers. Validate the schema against live data periodically, because services drift from the schema over time.

## 131: How does telemetry itself affect Node.js performance?

Instrumentation runs on the same event loop as the application, so each span, log line and metric update costs CPU time, and bursts of export can delay requests. Measure the overhead with a load test that runs with and without instrumentation. Reduce the cost with batching (which the SDK does by default for exports), avoiding synchronous logging to slow streams, keeping attribute values small and excluding low-value spans such as health checks. Export on a separate thread when the volume is high: the OpenTelemetry Collector can run as a sidecar, so the application sends data over a local socket, not to a remote endpoint.

## 132: How do you observe a WebSocket or streaming system?

Long-lived connections break the request model, so RED metrics for requests do not fit. Count connections and their duration as gauges and histograms, record messages sent and received as counters per message type and measure delivery latency from the producer timestamp to the consumer. Use one span per connection or per subscription, with events for significant messages rather than a span per message. Watch for memory growth from abandoned connections, and alert on the gap between connections opened and closed over time.

## 133: How do you measure user-facing SLIs from the browser?

Browsers report what users experience, including network time, rendering and third-party scripts, which server metrics never see. Use the Performance API and the web-vitals measures (such as Largest Contentful Paint and Interaction to Next Paint) and send them as sampled events to an ingestion endpoint. Aggregate the results by page and region, and define the SLI as the share of page loads that meet the target. Browser data is noisy and sampled, so confirm trends over large volumes, and respect privacy rules when collecting user identifiers.

## 134: How do you diagnose a p99 regression that does not show in averages?

Averages hide tail behavior, so look at the histogram directly. Compare the bucket distribution before and after the change, and check whether the regression affects one route, one instance, one region or one tenant. Use exemplars or tail-sampled traces from the slow bucket to see which span grew. Common causes are a slow dependency with retries, lock contention, garbage collection pauses and a cache miss storm that affects only some requests. Check the event loop lag and the connection pool wait metrics, which often explain tail latency in Node.js services.

## 135: How would you design observability for a checkout flow across services?

Define the user journey first: from the cart submit to the payment confirmation. Create one SLI for the journey, measured at the edge, such as the share of checkouts that succeed within 3 seconds. Add RED metrics for each service in the path, and a trace that starts at the gateway and includes the payment provider and inventory calls. Put the order ID on spans and logs, but not on metrics. Build an SLO dashboard for the journey that links to the per-service dashboards, and add alerts on the journey SLO so the team is paged for user impact rather than for each service separately.

## 136: How do you design alerts that account for shared dependencies?

When a shared database fails, every service that uses it raises alerts, which floods the on-call team. Tag each alert with the dependency it relies on, and use Alertmanager inhibition so that dependent service alerts are suppressed while the root dependency alert is firing. Keep the root alert owned by the team that runs the dependency, and make it a symptom alert on the dependency's clients, such as a rising error rate across callers. Test inhibition rules with the same care as alert rules, since a broken inhibition rule either hides real incidents or floods pages.

## 137: How do you connect Kubernetes events with metrics and logs?

Kubernetes events, such as pod restarts, OOM kills and failed scheduling, explain sudden changes in metrics. Export them with an event exporter or the Collector's Kubernetes events receiver, and store them with the same resource labels as the metrics, such as namespace, pod and node. Then a graph of restart counts can show an annotation for each event, and a log query can filter by the same pod name. Keep the label names identical across signals, since the correlation depends on exact matches.

## 138: How does the Collector handle partial failures and retries?

Exporters use a retry policy with exponential backoff and a maximum elapsed time. Data that cannot be sent is kept in a sending queue, which is in memory by default and can be made persistent on disk. When the queue is full, the Collector refuses new data, which pushes backpressure to the senders. Partial failures happen when a batch is accepted in part, so the exporter retries only the failed items where the protocol supports it. Monitor the queue size, the retry count and the failed-send counters, and size the queue for the outage time you want to survive.

## 139: How do you enforce a cardinality budget at ingest?

Set a limit on series per tenant or per metric, and enforce it where the data enters the system. Mimir and Grafana Cloud support per-tenant series limits that reject new series past the limit. Prometheus relabeling can drop labels such as user IDs before they are stored. Report the top series counts per metric in a dashboard, and send alerts when a metric's series count grows quickly after a release. The enforcement point matters: a limit applied at query time does not reduce storage or ingest cost.

## 140: How do Prometheus relabeling rules work?

Relabeling rules transform labels on targets before scraping (`relabel_configs`) and on series before remote write (`write_relabel_configs`). A rule reads source labels, matches them with a regular expression and then keeps, drops, renames or replaces labels. A common use is to keep only the targets with an annotation, to rename the `instance` label, or to drop a high-cardinality label before storage. Rules run in order, and a `drop` action removes the target or series for the rest of the pipeline. Test rules against a sample of real target labels before rollout, because a wrong regular expression can silently drop all data.

## 141: How do you design observability for a Kafka-based event pipeline?

Measure each stage as its own service. For producers, track publish latency, retries and the rate of failed sends. For brokers, track under-replicated partitions, request latency and disk use. For consumers, track consumer group lag, processing time per message and the rate of retries and dead-letter events. Propagate the trace context in message headers, so a trace follows an event from the producer to each consumer. Use span links for fan-out, since one event can trigger many consumers. Alert on consumer lag growth over time, and on the age of the oldest unprocessed message, because lag in messages does not show the business delay.

## 142: How do you design long-term retention with downsampling?

Keep high-resolution data for a short time, such as 15 seconds for 15 days, and keep downsampled data for longer. A downsampler stores the minimum, maximum, sum and count for each interval, such as 5 minutes, so averages and rates remain accurate while storage drops by orders of magnitude. Keep the original resolution where it supports incident analysis, and state in the dashboards which resolution a query uses. Downsampling does not preserve exact percentiles unless the stored data includes the histogram buckets, so check which queries survive the change.

## 143: What are the failure modes of the Prometheus pull model at scale?

Scrapes can time out when a target is slow, which leaves gaps in the data and sets `up` to 0 even when the service works. A target with a very large `/metrics` output can overload the scraper, and an accidental scrape of many targets in one cycle can spike CPU. Service discovery can add thousands of targets at once after a deploy, which overloads the Prometheus shard. Mitigate with scrape timeouts, limits on sample count per scrape, sharding by target, and monitoring of scrape duration. When pull is not suitable, use push through the Collector.

## 144: How do you avoid sampling bias in traces?

Head sampling that keeps a fixed share of traces is unbiased for average behavior but loses rare events, and a random sample can miss the one tenant or route that is failing. Tail sampling can keep all errors and slow traces, but it can also overrepresent them, so dashboards built only on sampled traces show inflated error rates. Store the sampling rate as an attribute, and scale the sampled counts back up when computing rates. Compare the sampled error ratio with the metric error ratio periodically to confirm the sample still represents production.

## 145: How do you attribute telemetry costs to teams?

Tag each series, log stream and trace with the owning team through a label such as `team` or a resource attribute that the platform sets from the service catalog. Then compute cost per team with queries on ingest and storage counters, for example the active series per team or the bytes ingested per team. Show the numbers in a monthly report and in a dashboard the team can see, and attach budgets with alerts when a team exceeds its share. Cost attribution changes behavior only when the teams own the bill, so connect the report to their planning process.

## 146: How would you use SLOs as a release gate?

Add the SLO check to the deployment pipeline. Before promoting a release, compare the SLI of the canary with the stable version and with the SLO target. The gate blocks the rollout when the canary's error ratio or latency exceeds the threshold for the test window, or when the error budget is already low. Make the gate explicit and version it, so teams can see why a release was blocked. Start with advisory gates, collect data on false blocks, and then make them enforced once the thresholds are trusted.

## 147: How do you handle a right-to-erasure request for logs and traces?

Erasing a person's data from telemetry is hard because it is spread across stores and indexes. Prevent the problem first by not storing personal data in telemetry, using pseudonymous IDs that map to personal data only in the system of record. When erasure is required, the request must reach every store, including object storage chunks, search indexes and backups. Many log systems support delete by query, but it can be slow and costly, so the usual practice is to set retention short enough that the data expires on its own, and to document the exceptions. Keep a record of each erasure request and its completion.

## 148: How would you design observability for a multi-tenant SaaS where each tenant needs its own dashboards?

Separate the concerns: tenants need views of their own data, and the operator needs the fleet view. Use tenant IDs as a resource or tenant label on spans and logs, and multi-tenant storage (such as per-tenant headers in Mimir and Loki) to isolate reads. Give each tenant a Grafana organization or folder with dashboards that filter by tenant, and enforce the filter on the server side with the data source permissions, not in the dashboard variable, since a user can edit the variable. Keep metric labels free of tenant IDs when the tenant count is large, and use recording rules or exported per-tenant aggregates instead. Set quotas per tenant so one tenant's spike cannot push out the others.

## 149: How do you evaluate whether an observability investment pays off?

Track outcomes that matter to the business and to the on-call engineers: mean time to detect (MTTD) and mean time to recover (MTTR) for incidents, the share of incidents found by alerts versus customer reports, the number of pages per on-call shift and the share of pages that needed action. Track the cost per signal and the query latency for the main dashboards. Compare these numbers before and after major changes, such as adding tracing or changing alert rules. If the numbers do not move after a change, the investment is in the wrong place, even if the telemetry looks richer.

## 150: How would you migrate an observability platform from ELK to Loki and Grafana with no blind spots?

Treat it as a dual-run migration. First inventory the logs and dashboards in ELK: the sources, parsers, index patterns, alerts and the saved searches people use. Set up the new pipeline with the same sources feeding both systems, using the Collector or an agent with two outputs, and compare the volumes and the parsed fields for each source. Map the Elasticsearch queries to LogQL, and rebuild the most used dashboards and alerts first, verifying that each alert fires on a replayed incident. Keep the old system read-only for the retention window, cut over one team at a time, and switch the alerts last. Document the field mapping and the known gaps, such as full-text searches that need a different approach in Loki, so no team discovers a blind spot during an incident.
