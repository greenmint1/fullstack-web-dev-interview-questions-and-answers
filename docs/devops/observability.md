# Observability Interview Questions and Answers

_Last updated: December 3, 2026_

This file has 450 interview questions and answers about observability: 150 easy, 150 moderate and 150 advanced. It covers logs, metrics and traces, OpenTelemetry (JavaScript SDK 2.x), Prometheus 3.x, Grafana 12 and its LGTM stack, structured logging in Node.js with Pino, and how to pick between RED and USE metrics. Code examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-150)](#easy-questions-1-150)
- [Moderate Questions (151-300)](#moderate-questions-151-300)
- [Advanced Questions (301-450)](#advanced-questions-301-450)

### Easy Questions (1-150)

- [1: What is observability?](#1-what-is-observability)
- [2: Where does the word observability come from?](#2-where-does-the-word-observability-come-from)
- [3: What is the difference between monitoring and observability?](#3-what-is-the-difference-between-monitoring-and-observability)
- [4: What are the three pillars of observability?](#4-what-are-the-three-pillars-of-observability)
- [5: What is a log?](#5-what-is-a-log)
- [6: What is a metric?](#6-what-is-a-metric)
- [7: What is a trace?](#7-what-is-a-trace)
- [8: What is a span?](#8-what-is-a-span)
- [9: What is a trace ID and a span ID?](#9-what-is-a-trace-id-and-a-span-id)
- [10: What is OpenTelemetry?](#10-what-is-opentelemetry)
- [11: Why is OpenTelemetry important?](#11-why-is-opentelemetry-important)
- [12: What is OTLP?](#12-what-is-otlp)
- [13: What is the OpenTelemetry Collector?](#13-what-is-the-opentelemetry-collector)
- [14: What is instrumentation?](#14-what-is-instrumentation)
- [15: What is automatic instrumentation in OpenTelemetry for Node.js?](#15-what-is-automatic-instrumentation-in-opentelemetry-for-nodejs)
- [16: What is Prometheus?](#16-what-is-prometheus)
- [17: What does scraping mean in Prometheus?](#17-what-does-scraping-mean-in-prometheus)
- [18: What is Grafana?](#18-what-is-grafana)
- [19: What is the Grafana LGTM stack?](#19-what-is-the-grafana-lgtm-stack)
- [20: What is Loki?](#20-what-is-loki)
- [21: What is Tempo?](#21-what-is-tempo)
- [22: What is Jaeger?](#22-what-is-jaeger)
- [23: What is structured logging?](#23-what-is-structured-logging)
- [24: Why is structured logging better than plain text logs?](#24-why-is-structured-logging-better-than-plain-text-logs)
- [25: What is Pino?](#25-what-is-pino)
- [26: What other Node.js logging libraries are common?](#26-what-other-nodejs-logging-libraries-are-common)
- [27: What are log levels?](#27-what-are-log-levels)
- [28: When should you use each log level?](#28-when-should-you-use-each-log-level)
- [29: Why should logs go to stdout in containers?](#29-why-should-logs-go-to-stdout-in-containers)
- [30: What is a time series?](#30-what-is-a-time-series)
- [31: What is a label in Prometheus?](#31-what-is-a-label-in-prometheus)
- [32: What are the four Prometheus metric types?](#32-what-are-the-four-prometheus-metric-types)
- [33: What is a counter?](#33-what-is-a-counter)
- [34: What is a gauge?](#34-what-is-a-gauge)
- [35: What is a histogram?](#35-what-is-a-histogram)
- [36: What is a summary metric and why is it used less?](#36-what-is-a-summary-metric-and-why-is-it-used-less)
- [37: What is PromQL?](#37-what-is-promql)
- [38: What does the rate() function do?](#38-what-does-the-rate-function-do)
- [39: What is the difference between rate() and increase()?](#39-what-is-the-difference-between-rate-and-increase)
- [40: What is a percentile and why use p95 or p99 instead of the average?](#40-what-is-a-percentile-and-why-use-p95-or-p99-instead-of-the-average)
- [41: What is latency?](#41-what-is-latency)
- [42: What is throughput?](#42-what-is-throughput)
- [43: What is error rate?](#43-what-is-error-rate)
- [44: What is saturation?](#44-what-is-saturation)
- [45: What are the RED metrics?](#45-what-are-the-red-metrics)
- [46: What are the USE metrics?](#46-what-are-the-use-metrics)
- [47: When do you use RED and when do you use USE?](#47-when-do-you-use-red-and-when-do-you-use-use)
- [48: What are the four golden signals?](#48-what-are-the-four-golden-signals)
- [49: What is an alert?](#49-what-is-an-alert)
- [50: What is a dashboard?](#50-what-is-a-dashboard)
- [51: What is an SLI?](#51-what-is-an-sli)
- [52: What is an SLO?](#52-what-is-an-slo)
- [53: What is an error budget?](#53-what-is-an-error-budget)
- [54: What is cardinality?](#54-what-is-cardinality)
- [55: What is telemetry?](#55-what-is-telemetry)
- [56: What is context propagation?](#56-what-is-context-propagation)
- [57: What is W3C Trace Context?](#57-what-is-w3c-trace-context)
- [58: What is baggage in OpenTelemetry?](#58-what-is-baggage-in-opentelemetry)
- [59: What is sampling in tracing?](#59-what-is-sampling-in-tracing)
- [60: What is a resource in OpenTelemetry?](#60-what-is-a-resource-in-opentelemetry)
- [61: How do you set the service name in OpenTelemetry?](#61-how-do-you-set-the-service-name-in-opentelemetry)
- [62: What are semantic conventions?](#62-what-are-semantic-conventions)
- [63: What is an exporter?](#63-what-is-an-exporter)
- [64: What is a span attribute?](#64-what-is-a-span-attribute)
- [65: What is a span event?](#65-what-is-a-span-event)
- [66: What is span status?](#66-what-is-span-status)
- [67: What is span kind?](#67-what-is-span-kind)
- [68: What is a service map?](#68-what-is-a-service-map)
- [69: What is APM?](#69-what-is-apm)
- [70: What is a log aggregator?](#70-what-is-a-log-aggregator)
- [71: What is the ELK stack?](#71-what-is-the-elk-stack)
- [72: What is Fluent Bit?](#72-what-is-fluent-bit)
- [73: What is Grafana Alloy?](#73-what-is-grafana-alloy)
- [74: What is an exporter in the Prometheus world?](#74-what-is-an-exporter-in-the-prometheus-world)
- [75: What is node_exporter?](#75-what-is-node_exporter)
- [76: What is the /metrics endpoint?](#76-what-is-the-metrics-endpoint)
- [77: What is prom-client?](#77-what-is-prom-client)
- [78: What is a Grafana panel?](#78-what-is-a-grafana-panel)
- [79: What is a Grafana data source?](#79-what-is-a-grafana-data-source)
- [80: What is Grafana Explore?](#80-what-is-grafana-explore)
- [81: What is an exception tracker like Sentry?](#81-what-is-an-exception-tracker-like-sentry)
- [82: What is uptime monitoring?](#82-what-is-uptime-monitoring)
- [83: What is black-box vs white-box monitoring?](#83-what-is-black-box-vs-white-box-monitoring)
- [84: What is a heartbeat or dead man's switch alert?](#84-what-is-a-heartbeat-or-dead-mans-switch-alert)
- [85: What is MTTD?](#85-what-is-mttd)
- [86: What is an observability backend?](#86-what-is-an-observability-backend)
- [87: What does vendor-neutral instrumentation mean?](#87-what-does-vendor-neutral-instrumentation-mean)
- [88: What is the OpenTelemetry API vs SDK?](#88-what-is-the-opentelemetry-api-vs-sdk)
- [89: How do you create a span manually in Node.js?](#89-how-do-you-create-a-span-manually-in-nodejs)
- [90: Why must you always end a span?](#90-why-must-you-always-end-a-span)
- [91: What is a parent span and a child span?](#91-what-is-a-parent-span-and-a-child-span)
- [92: What is a root span?](#92-what-is-a-root-span)
- [93: What is a trace waterfall view?](#93-what-is-a-trace-waterfall-view)
- [94: What is distributed tracing?](#94-what-is-distributed-tracing)
- [95: What is a log correlation ID?](#95-what-is-a-log-correlation-id)
- [96: What is log retention?](#96-what-is-log-retention)
- [97: What is log rotation?](#97-what-is-log-rotation)
- [98: What is an observability pipeline?](#98-what-is-an-observability-pipeline)
- [99: What is the Prometheus text exposition format?](#99-what-is-the-prometheus-text-exposition-format)
- [100: What is a scrape interval?](#100-what-is-a-scrape-interval)
- [101: What is a scrape target?](#101-what-is-a-scrape-target)
- [102: What is service discovery in Prometheus?](#102-what-is-service-discovery-in-prometheus)
- [103: What is the Prometheus Operator?](#103-what-is-the-prometheus-operator)
- [104: What is a ServiceMonitor?](#104-what-is-a-servicemonitor)
- [105: What is Alertmanager?](#105-what-is-alertmanager)
- [106: What is a silence in Alertmanager?](#106-what-is-a-silence-in-alertmanager)
- [107: What is Grafana Alerting?](#107-what-is-grafana-alerting)
- [108: What is a recording rule?](#108-what-is-a-recording-rule)
- [109: What is a Grafana dashboard variable?](#109-what-is-a-grafana-dashboard-variable)
- [110: What is a heatmap and when is it useful?](#110-what-is-a-heatmap-and-when-is-it-useful)
- [111: What is an exemplar?](#111-what-is-an-exemplar)
- [112: What is profiling?](#112-what-is-profiling)
- [113: What is a flame graph?](#113-what-is-a-flame-graph)
- [114: What is RUM?](#114-what-is-rum)
- [115: What is synthetic monitoring?](#115-what-is-synthetic-monitoring)
- [116: What is the difference between an event and a log?](#116-what-is-the-difference-between-an-event-and-a-log)
- [117: What is a wide event?](#117-what-is-a-wide-event)
- [118: What is high-cardinality data and why is it useful for debugging?](#118-what-is-high-cardinality-data-and-why-is-it-useful-for-debugging)
- [119: What is an observability tool's query language?](#119-what-is-an-observability-tools-query-language)
- [120: What is LogQL?](#120-what-is-logql)
- [121: What is TraceQL?](#121-what-is-traceql)
- [122: What is the up metric in Prometheus?](#122-what-is-the-up-metric-in-prometheus)
- [123: What does instance and job mean in Prometheus labels?](#123-what-does-instance-and-job-mean-in-prometheus-labels)
- [124: What is a histogram bucket?](#124-what-is-a-histogram-bucket)
- [125: What does histogram_quantile do?](#125-what-does-histogram_quantile-do)
- [126: What are native histograms in Prometheus?](#126-what-are-native-histograms-in-prometheus)
- [127: What is OpenMetrics?](#127-what-is-openmetrics)
- [128: What is a push gateway?](#128-what-is-a-push-gateway)
- [129: What is remote write in Prometheus?](#129-what-is-remote-write-in-prometheus)
- [130: What is Thanos?](#130-what-is-thanos)
- [131: What is Grafana Mimir?](#131-what-is-grafana-mimir)
- [132: What is VictoriaMetrics?](#132-what-is-victoriametrics)
- [133: What is OpenSearch?](#133-what-is-opensearch)
- [134: What is ClickHouse used for in observability?](#134-what-is-clickhouse-used-for-in-observability)
- [135: What is SigNoz?](#135-what-is-signoz)
- [136: What is Honeycomb?](#136-what-is-honeycomb)
- [137: What is Datadog?](#137-what-is-datadog)
- [138: What is CloudWatch?](#138-what-is-cloudwatch)
- [139: What is AWS X-Ray?](#139-what-is-aws-x-ray)
- [140: What is the AWS Distro for OpenTelemetry (ADOT)?](#140-what-is-the-aws-distro-for-opentelemetry-adot)
- [141: What does "instrument once, export anywhere" mean?](#141-what-does-instrument-once-export-anywhere-mean)
- [142: What is noise in alerting?](#142-what-is-noise-in-alerting)
- [143: What is alert fatigue?](#143-what-is-alert-fatigue)
- [144: What is a runbook link in an alert?](#144-what-is-a-runbook-link-in-an-alert)
- [145: What is an on-call tool?](#145-what-is-an-on-call-tool)
- [146: What is the difference between a symptom and a cause alert?](#146-what-is-the-difference-between-a-symptom-and-a-cause-alert)
- [147: Why do you need observability for serverless and Kubernetes apps?](#147-why-do-you-need-observability-for-serverless-and-kubernetes-apps)
- [148: What is a health dashboard?](#148-what-is-a-health-dashboard)
- [149: Why add deploy markers or annotations to dashboards?](#149-why-add-deploy-markers-or-annotations-to-dashboards)
- [150: What makes a good observability culture?](#150-what-makes-a-good-observability-culture)

### Moderate Questions (151-300)

- [151: How do you set up the OpenTelemetry Node.js SDK in code?](#151-how-do-you-set-up-the-opentelemetry-nodejs-sdk-in-code)
- [152: Why must OpenTelemetry be loaded before the rest of the app?](#152-why-must-opentelemetry-be-loaded-before-the-rest-of-the-app)
- [153: What are the challenges of OpenTelemetry auto-instrumentation with ES modules?](#153-what-are-the-challenges-of-opentelemetry-auto-instrumentation-with-es-modules)
- [154: How do you disable noisy auto-instrumentations?](#154-how-do-you-disable-noisy-auto-instrumentations)
- [155: How do you add Pino logs with trace IDs?](#155-how-do-you-add-pino-logs-with-trace-ids)
- [156: How do you add request context to every log line in Express with Pino?](#156-how-do-you-add-request-context-to-every-log-line-in-express-with-pino)
- [157: What is a Pino child logger?](#157-what-is-a-pino-child-logger)
- [158: How do you redact sensitive fields in Pino?](#158-how-do-you-redact-sensitive-fields-in-pino)
- [159: What are Pino transports and why do they run in worker threads?](#159-what-are-pino-transports-and-why-do-they-run-in-worker-threads)
- [160: Why should you not use pino-pretty in production?](#160-why-should-you-not-use-pino-pretty-in-production)
- [161: How do you log errors properly in Pino?](#161-how-do-you-log-errors-properly-in-pino)
- [162: How do you keep context across async calls for logging in Node.js?](#162-how-do-you-keep-context-across-async-calls-for-logging-in-nodejs)
- [163: What fields should a good structured log line have?](#163-what-fields-should-a-good-structured-log-line-have)
- [164: How do you make log field names consistent across many services?](#164-how-do-you-make-log-field-names-consistent-across-many-services)
- [165: How do you change log level at runtime without a restart?](#165-how-do-you-change-log-level-at-runtime-without-a-restart)
- [166: How do you handle logs from uncaught exceptions in Node.js?](#166-how-do-you-handle-logs-from-uncaught-exceptions-in-nodejs)
- [167: How do you design metrics for an HTTP API?](#167-how-do-you-design-metrics-for-an-http-api)
- [168: How do you create custom metrics with the OpenTelemetry API in Node.js?](#168-how-do-you-create-custom-metrics-with-the-opentelemetry-api-in-nodejs)
- [169: What instrument types does OpenTelemetry metrics have?](#169-what-instrument-types-does-opentelemetry-metrics-have)
- [170: How do you create an observable gauge in OpenTelemetry?](#170-how-do-you-create-an-observable-gauge-in-opentelemetry)
- [171: How do you expose OpenTelemetry metrics for Prometheus to scrape?](#171-how-do-you-expose-opentelemetry-metrics-for-prometheus-to-scrape)
- [172: How does Prometheus 3 handle OpenTelemetry metric names?](#172-how-does-prometheus-3-handle-opentelemetry-metric-names)
- [173: How do you choose histogram bucket boundaries?](#173-how-do-you-choose-histogram-bucket-boundaries)
- [174: How do you configure histogram buckets in OpenTelemetry JS?](#174-how-do-you-configure-histogram-buckets-in-opentelemetry-js)
- [175: How do you calculate p99 latency per route in PromQL?](#175-how-do-you-calculate-p99-latency-per-route-in-promql)
- [176: How do you calculate an error ratio in PromQL?](#176-how-do-you-calculate-an-error-ratio-in-promql)
- [177: What are common PromQL mistakes?](#177-what-are-common-promql-mistakes)
- [178: What do the without and by clauses do in PromQL aggregations?](#178-what-do-the-without-and-by-clauses-do-in-promql-aggregations)
- [179: How does vector matching work in PromQL?](#179-how-does-vector-matching-work-in-promql)
- [180: What is the absent() function used for?](#180-what-is-the-absent-function-used-for)
- [181: How do you detect a counter reset or a restarting service in PromQL?](#181-how-do-you-detect-a-counter-reset-or-a-restarting-service-in-promql)
- [182: What is kube-state-metrics?](#182-what-is-kube-state-metrics)
- [183: What is cAdvisor?](#183-what-is-cadvisor)
- [184: How do you apply the USE method to a Kubernetes node?](#184-how-do-you-apply-the-use-method-to-a-kubernetes-node)
- [185: How do you apply the USE method to a database connection pool?](#185-how-do-you-apply-the-use-method-to-a-database-connection-pool)
- [186: How do you apply the RED method to a queue consumer?](#186-how-do-you-apply-the-red-method-to-a-queue-consumer)
- [187: What is a good Grafana dashboard layout for a service?](#187-what-is-a-good-grafana-dashboard-layout-for-a-service)
- [188: How do you avoid misleading charts in Grafana?](#188-how-do-you-avoid-misleading-charts-in-grafana)
- [189: What is $__rate_interval in Grafana?](#189-what-is-__rate_interval-in-grafana)
- [190: How do you manage Grafana dashboards as code?](#190-how-do-you-manage-grafana-dashboards-as-code)
- [191: What is Grafana's correlation between logs, metrics and traces?](#191-what-is-grafanas-correlation-between-logs-metrics-and-traces)
- [192: How do you write good alert rules?](#192-how-do-you-write-good-alert-rules)
- [193: How do you route alerts to the right team in Alertmanager?](#193-how-do-you-route-alerts-to-the-right-team-in-alertmanager)
- [194: What is alert grouping and inhibition?](#194-what-is-alert-grouping-and-inhibition)
- [195: How do you test alert rules?](#195-how-do-you-test-alert-rules)
- [196: How do you define an SLO with Prometheus?](#196-how-do-you-define-an-slo-with-prometheus)
- [197: How do you define a latency SLI with a histogram?](#197-how-do-you-define-a-latency-sli-with-a-histogram)
- [198: What is the difference between head sampling and tail sampling?](#198-what-is-the-difference-between-head-sampling-and-tail-sampling)
- [199: How do you configure head sampling in OpenTelemetry Node.js?](#199-how-do-you-configure-head-sampling-in-opentelemetry-nodejs)
- [200: How do you configure tail sampling in the OpenTelemetry Collector?](#200-how-do-you-configure-tail-sampling-in-the-opentelemetry-collector)
- [201: What does a basic OpenTelemetry Collector config look like?](#201-what-does-a-basic-opentelemetry-collector-config-look-like)
- [202: Why put memory_limiter first and batch last in Collector pipelines?](#202-why-put-memory_limiter-first-and-batch-last-in-collector-pipelines)
- [203: What are Collector distributions like core and contrib?](#203-what-are-collector-distributions-like-core-and-contrib)
- [204: What is the k8sattributes processor?](#204-what-is-the-k8sattributes-processor)
- [205: How do you deploy the OpenTelemetry Collector in Kubernetes?](#205-how-do-you-deploy-the-opentelemetry-collector-in-kubernetes)
- [206: What is the OpenTelemetry Operator's auto-instrumentation injection?](#206-what-is-the-opentelemetry-operators-auto-instrumentation-injection)
- [207: How do you collect container logs with the OpenTelemetry Collector?](#207-how-do-you-collect-container-logs-with-the-opentelemetry-collector)
- [208: How do you send logs from Node.js through the OpenTelemetry Logs SDK?](#208-how-do-you-send-logs-from-nodejs-through-the-opentelemetry-logs-sdk)
- [209: What are the pros and cons of sending logs via OTLP vs stdout?](#209-what-are-the-pros-and-cons-of-sending-logs-via-otlp-vs-stdout)
- [210: How do you trace calls to an external HTTP API from Node.js?](#210-how-do-you-trace-calls-to-an-external-http-api-from-nodejs)
- [211: How do you trace database queries in Node.js?](#211-how-do-you-trace-database-queries-in-nodejs)
- [212: How do you trace across a message queue like SQS or Kafka?](#212-how-do-you-trace-across-a-message-queue-like-sqs-or-kafka)
- [213: What are span links and when do you use them?](#213-what-are-span-links-and-when-do-you-use-them)
- [214: How do you add business attributes to the active span?](#214-how-do-you-add-business-attributes-to-the-active-span)
- [215: What naming conventions should you follow for custom attributes?](#215-what-naming-conventions-should-you-follow-for-custom-attributes)
- [216: How do you name spans well?](#216-how-do-you-name-spans-well)
- [217: What is a span processor?](#217-what-is-a-span-processor)
- [218: Why should you use BatchSpanProcessor in production?](#218-why-should-you-use-batchspanprocessor-in-production)
- [219: How do you make sure telemetry is flushed on shutdown?](#219-how-do-you-make-sure-telemetry-is-flushed-on-shutdown)
- [220: What OpenTelemetry environment variables should you know?](#220-what-opentelemetry-environment-variables-should-you-know)
- [221: How do you debug when traces don't show up?](#221-how-do-you-debug-when-traces-dont-show-up)
- [222: What is the debug exporter in the Collector?](#222-what-is-the-debug-exporter-in-the-collector)
- [223: What is resource detection?](#223-what-is-resource-detection)
- [224: How do you add version and environment to all telemetry?](#224-how-do-you-add-version-and-environment-to-all-telemetry)
- [225: How do you instrument a Next.js app with OpenTelemetry?](#225-how-do-you-instrument-a-nextjs-app-with-opentelemetry)
- [226: How do you instrument a browser app?](#226-how-do-you-instrument-a-browser-app)
- [227: How do you avoid leaking trace headers to third-party APIs from the browser?](#227-how-do-you-avoid-leaking-trace-headers-to-third-party-apis-from-the-browser)
- [228: How do you monitor Node.js runtime health?](#228-how-do-you-monitor-nodejs-runtime-health)
- [229: What is event loop utilization (ELU)?](#229-what-is-event-loop-utilization-elu)
- [230: How do you measure event loop delay in Node.js?](#230-how-do-you-measure-event-loop-delay-in-nodejs)
- [231: How do you use logs to find the cause of an error spike?](#231-how-do-you-use-logs-to-find-the-cause-of-an-error-spike)
- [232: How do you write a LogQL query to count errors per service?](#232-how-do-you-write-a-logql-query-to-count-errors-per-service)
- [233: Why should Loki labels be low cardinality?](#233-why-should-loki-labels-be-low-cardinality)
- [234: What is structured metadata in Loki?](#234-what-is-structured-metadata-in-loki)
- [235: How do you search traces effectively in Tempo?](#235-how-do-you-search-traces-effectively-in-tempo)
- [236: What are span metrics and service graphs?](#236-what-are-span-metrics-and-service-graphs)
- [237: What is a connector in the OpenTelemetry Collector?](#237-what-is-a-connector-in-the-opentelemetry-collector)
- [238: How do you reduce trace volume without losing important data?](#238-how-do-you-reduce-trace-volume-without-losing-important-data)
- [239: How do you handle health check noise in telemetry?](#239-how-do-you-handle-health-check-noise-in-telemetry)
- [240: How do you filter data in the Collector?](#240-how-do-you-filter-data-in-the-collector)
- [241: What is OTTL?](#241-what-is-ottl)
- [242: How do you redact personal data in telemetry centrally?](#242-how-do-you-redact-personal-data-in-telemetry-centrally)
- [243: How do you monitor the OpenTelemetry Collector itself?](#243-how-do-you-monitor-the-opentelemetry-collector-itself)
- [244: How do you make the Collector resilient to backend outages?](#244-how-do-you-make-the-collector-resilient-to-backend-outages)
- [245: How do you scale the Collector?](#245-how-do-you-scale-the-collector)
- [246: What does a Prometheus scrape config with Kubernetes service discovery look like?](#246-what-does-a-prometheus-scrape-config-with-kubernetes-service-discovery-look-like)
- [247: What is the difference between relabel_configs and metric_relabel_configs?](#247-what-is-the-difference-between-relabel_configs-and-metric_relabel_configs)
- [248: How do you drop an expensive metric at scrape time?](#248-how-do-you-drop-an-expensive-metric-at-scrape-time)
- [249: How do you find which metrics use the most series?](#249-how-do-you-find-which-metrics-use-the-most-series)
- [250: How do you monitor Prometheus itself?](#250-how-do-you-monitor-prometheus-itself)
- [251: How do you run Prometheus with high availability?](#251-how-do-you-run-prometheus-with-high-availability)
- [252: What is the Prometheus Agent mode?](#252-what-is-the-prometheus-agent-mode)
- [253: How long should Prometheus keep data locally?](#253-how-long-should-prometheus-keep-data-locally)
- [254: How do you alert when a Kubernetes Pod keeps restarting?](#254-how-do-you-alert-when-a-kubernetes-pod-keeps-restarting)
- [255: How do you monitor a Postgres database?](#255-how-do-you-monitor-a-postgres-database)
- [256: How do you monitor Redis?](#256-how-do-you-monitor-redis)
- [257: How do you monitor a queue like SQS or RabbitMQ?](#257-how-do-you-monitor-a-queue-like-sqs-or-rabbitmq)
- [258: How do you monitor background jobs and cron jobs?](#258-how-do-you-monitor-background-jobs-and-cron-jobs)
- [259: How do you monitor external dependencies?](#259-how-do-you-monitor-external-dependencies)
- [260: How do you set up synthetic checks with Prometheus?](#260-how-do-you-set-up-synthetic-checks-with-prometheus)
- [261: How do you alert on TLS certificate expiry?](#261-how-do-you-alert-on-tls-certificate-expiry)
- [262: How do you monitor front-end performance in production?](#262-how-do-you-monitor-front-end-performance-in-production)
- [263: How do you send Web Vitals from the browser to your backend?](#263-how-do-you-send-web-vitals-from-the-browser-to-your-backend)
- [264: How do you connect front-end errors to back-end traces?](#264-how-do-you-connect-front-end-errors-to-back-end-traces)
- [265: How do you use observability during a deploy?](#265-how-do-you-use-observability-during-a-deploy)
- [266: What is a "golden signals" dashboard for a team's services?](#266-what-is-a-golden-signals-dashboard-for-a-teams-services)
- [267: How do you choose between RED and USE for a Node.js worker that reads from a queue and writes to a database?](#267-how-do-you-choose-between-red-and-use-for-a-nodejs-worker-that-reads-from-a-queue-and-writes-to-a-database)
- [268: Why isn't CPU utilization a good alert for a web service?](#268-why-isnt-cpu-utilization-a-good-alert-for-a-web-service)
- [269: How do you handle metrics for short-lived containers or jobs?](#269-how-do-you-handle-metrics-for-short-lived-containers-or-jobs)
- [270: What is delta vs cumulative temporality?](#270-what-is-delta-vs-cumulative-temporality)
- [271: How do you measure user-facing latency vs server latency?](#271-how-do-you-measure-user-facing-latency-vs-server-latency)
- [272: How do you find slow endpoints quickly?](#272-how-do-you-find-slow-endpoints-quickly)
- [273: How do you debug a latency spike with traces?](#273-how-do-you-debug-a-latency-spike-with-traces)
- [274: How do you measure the cost of observability per team?](#274-how-do-you-measure-the-cost-of-observability-per-team)
- [275: What is the difference between sampling logs and sampling traces?](#275-what-is-the-difference-between-sampling-logs-and-sampling-traces)
- [276: How do you handle multi-tenant telemetry?](#276-how-do-you-handle-multi-tenant-telemetry)
- [277: How do you give developers access to production logs safely?](#277-how-do-you-give-developers-access-to-production-logs-safely)
- [278: How do you correlate a deploy with an incident automatically?](#278-how-do-you-correlate-a-deploy-with-an-incident-automatically)
- [279: How do you monitor an API gateway or load balancer?](#279-how-do-you-monitor-an-api-gateway-or-load-balancer)
- [280: What is the difference between 4xx and 5xx for alerting?](#280-what-is-the-difference-between-4xx-and-5xx-for-alerting)
- [281: How do you monitor Kubernetes cluster health overall?](#281-how-do-you-monitor-kubernetes-cluster-health-overall)
- [282: How do you capture Kubernetes events?](#282-how-do-you-capture-kubernetes-events)
- [283: What should you include in a service's observability checklist before going live?](#283-what-should-you-include-in-a-services-observability-checklist-before-going-live)
- [284: How do you instrument a GraphQL API?](#284-how-do-you-instrument-a-graphql-api)
- [285: How do you track N+1 query problems with traces?](#285-how-do-you-track-n1-query-problems-with-traces)
- [286: What is the difference between distributed tracing and logging request IDs?](#286-what-is-the-difference-between-distributed-tracing-and-logging-request-ids)
- [287: How do you trace a request that goes through a CDN or load balancer?](#287-how-do-you-trace-a-request-that-goes-through-a-cdn-or-load-balancer)
- [288: How do you add tracing to NGINX or Envoy?](#288-how-do-you-add-tracing-to-nginx-or-envoy)
- [289: How do you monitor a service mesh?](#289-how-do-you-monitor-a-service-mesh)
- [290: How do you pick between Loki and Elasticsearch for logs?](#290-how-do-you-pick-between-loki-and-elasticsearch-for-logs)
- [291: How do you migrate from a vendor agent to OpenTelemetry?](#291-how-do-you-migrate-from-a-vendor-agent-to-opentelemetry)
- [292: What is the OpenTelemetry Demo?](#292-what-is-the-opentelemetry-demo)
- [293: How do you test that your instrumentation works?](#293-how-do-you-test-that-your-instrumentation-works)
- [294: How do you instrument a NestJS app?](#294-how-do-you-instrument-a-nestjs-app)
- [295: How do you instrument Fastify?](#295-how-do-you-instrument-fastify)
- [296: What is Grafana Pyroscope?](#296-what-is-grafana-pyroscope)
- [297: How do you profile a Node.js app with Pyroscope?](#297-how-do-you-profile-a-nodejs-app-with-pyroscope)
- [298: What is Grafana Beyla or OpenTelemetry eBPF instrumentation?](#298-what-is-grafana-beyla-or-opentelemetry-ebpf-instrumentation)
- [299: How do you document the telemetry a service produces?](#299-how-do-you-document-the-telemetry-a-service-produces)
- [300: What is OpenTelemetry Weaver?](#300-what-is-opentelemetry-weaver)

### Advanced Questions (301-450)

- [301: How would you design an observability platform for 200 microservices?](#301-how-would-you-design-an-observability-platform-for-200-microservices)
- [302: How does OpenTelemetry context propagation work inside a Node.js process?](#302-how-does-opentelemetry-context-propagation-work-inside-a-nodejs-process)
- [303: Why do you sometimes see orphaned spans or broken traces in Node.js?](#303-why-do-you-sometimes-see-orphaned-spans-or-broken-traces-in-nodejs)
- [304: How do you bind context to an EventEmitter or callback-based library?](#304-how-do-you-bind-context-to-an-eventemitter-or-callback-based-library)
- [305: How does the OpenTelemetry JS SDK 2.x differ from 1.x?](#305-how-does-the-opentelemetry-js-sdk-2x-differ-from-1x)
- [306: How do you design a sampling strategy for a high-traffic system?](#306-how-do-you-design-a-sampling-strategy-for-a-high-traffic-system)
- [307: What is consistent probability sampling?](#307-what-is-consistent-probability-sampling)
- [308: How do you scale tail sampling across many Collector instances?](#308-how-do-you-scale-tail-sampling-across-many-collector-instances)
- [309: What are the downsides of tail sampling?](#309-what-are-the-downsides-of-tail-sampling)
- [310: How do you keep RED metrics accurate when traces are sampled?](#310-how-do-you-keep-red-metrics-accurate-when-traces-are-sampled)
- [311: How does Prometheus store data internally?](#311-how-does-prometheus-store-data-internally)
- [312: Why is high cardinality so expensive in Prometheus?](#312-why-is-high-cardinality-so-expensive-in-prometheus)
- [313: What is series churn and how do you reduce it?](#313-what-is-series-churn-and-how-do-you-reduce-it)
- [314: How do native histograms work and why are they better?](#314-how-do-native-histograms-work-and-why-are-they-better)
- [315: What is histogram_fraction and why is it useful for SLOs?](#315-what-is-histogram_fraction-and-why-is-it-useful-for-slos)
- [316: How accurate is histogram_quantile on classic histograms?](#316-how-accurate-is-histogram_quantile-on-classic-histograms)
- [317: Why can't you average percentiles across instances?](#317-why-cant-you-average-percentiles-across-instances)
- [318: How does Prometheus handle staleness?](#318-how-does-prometheus-handle-staleness)
- [319: What changed in Prometheus 3.0?](#319-what-changed-in-prometheus-30)
- [320: What is Remote Write 2.0?](#320-what-is-remote-write-20)
- [321: How do you design recording rules for a large setup?](#321-how-do-you-design-recording-rules-for-a-large-setup)
- [322: How do you query metrics across many Prometheus servers?](#322-how-do-you-query-metrics-across-many-prometheus-servers)
- [323: How does Grafana Mimir scale writes and reads?](#323-how-does-grafana-mimir-scale-writes-and-reads)
- [324: How do you enforce cardinality limits in a multi-tenant metrics system?](#324-how-do-you-enforce-cardinality-limits-in-a-multi-tenant-metrics-system)
- [325: How does Loki store and query logs at scale?](#325-how-does-loki-store-and-query-logs-at-scale)
- [326: How do you make Loki queries fast?](#326-how-do-you-make-loki-queries-fast)
- [327: How does Tempo find traces without a full index?](#327-how-does-tempo-find-traces-without-a-full-index)
- [328: How do you choose a trace backend for very high volume?](#328-how-do-you-choose-a-trace-backend-for-very-high-volume)
- [329: What are wide events and how do they compare to the three pillars?](#329-what-are-wide-events-and-how-do-they-compare-to-the-three-pillars)
- [330: What does "observability 2.0" mean?](#330-what-does-observability-20-mean)
- [331: How do you instrument a Node.js service to emit wide events?](#331-how-do-you-instrument-a-nodejs-service-to-emit-wide-events)
- [332: How do you control the cost of a large observability setup?](#332-how-do-you-control-the-cost-of-a-large-observability-setup)
- [333: How do you find unused metrics?](#333-how-do-you-find-unused-metrics)
- [334: What is Adaptive Metrics or adaptive telemetry?](#334-what-is-adaptive-metrics-or-adaptive-telemetry)
- [335: How do you redesign alerting for a team drowning in alerts?](#335-how-do-you-redesign-alerting-for-a-team-drowning-in-alerts)
- [336: How do you build multi-window, multi-burn-rate alerts for a 99.9% SLO?](#336-how-do-you-build-multi-window-multi-burn-rate-alerts-for-a-999-slo)
- [337: Why does an SLO burn rate alert use two windows?](#337-why-does-an-slo-burn-rate-alert-use-two-windows)
- [338: How do you handle SLOs for low-traffic services?](#338-how-do-you-handle-slos-for-low-traffic-services)
- [339: How do you define SLOs for user journeys rather than single services?](#339-how-do-you-define-slos-for-user-journeys-rather-than-single-services)
- [340: How do you choose between RED and USE when designing alerts?](#340-how-do-you-choose-between-red-and-use-when-designing-alerts)
- [341: Where do RED and USE fall short?](#341-where-do-red-and-use-fall-short)
- [342: How do you apply USE to software resources like locks, thread pools and the Node.js event loop?](#342-how-do-you-apply-use-to-software-resources-like-locks-thread-pools-and-the-nodejs-event-loop)
- [343: How do you detect libuv thread pool saturation in Node.js?](#343-how-do-you-detect-libuv-thread-pool-saturation-in-nodejs)
- [344: How do you build business metrics into observability?](#344-how-do-you-build-business-metrics-into-observability)
- [345: How do you alert on anomalies like a sudden traffic drop?](#345-how-do-you-alert-on-anomalies-like-a-sudden-traffic-drop)
- [346: How do you use the predict_linear function?](#346-how-do-you-use-the-predict_linear-function)
- [347: How do you instrument and observe a system using event sourcing or streaming (Kafka)?](#347-how-do-you-instrument-and-observe-a-system-using-event-sourcing-or-streaming-kafka)
- [348: How do you measure end-to-end latency in an async pipeline?](#348-how-do-you-measure-end-to-end-latency-in-an-async-pipeline)
- [349: How do you trace long-running or batch workflows?](#349-how-do-you-trace-long-running-or-batch-workflows)
- [350: How do you handle trace context across a WebSocket connection?](#350-how-do-you-handle-trace-context-across-a-websocket-connection)
- [351: How do you instrument a Node.js service that uses worker threads?](#351-how-do-you-instrument-a-nodejs-service-that-uses-worker-threads)
- [352: How do you get observability for a third-party library that has no instrumentation?](#352-how-do-you-get-observability-for-a-third-party-library-that-has-no-instrumentation)
- [353: How do libraries add native OpenTelemetry support?](#353-how-do-libraries-add-native-opentelemetry-support)
- [354: What is diagnostics_channel and why does it matter for observability?](#354-what-is-diagnostics_channel-and-why-does-it-matter-for-observability)
- [355: How do you protect application performance from instrumentation overhead?](#355-how-do-you-protect-application-performance-from-instrumentation-overhead)
- [356: What happens if the telemetry backend is down? Should the app slow down?](#356-what-happens-if-the-telemetry-backend-is-down-should-the-app-slow-down)
- [357: How do you secure telemetry pipelines?](#357-how-do-you-secure-telemetry-pipelines)
- [358: What personal data risks exist in traces and logs?](#358-what-personal-data-risks-exist-in-traces-and-logs)
- [359: How do you handle "right to be forgotten" requests with telemetry data?](#359-how-do-you-handle-right-to-be-forgotten-requests-with-telemetry-data)
- [360: How do you build an incident investigation workflow with observability?](#360-how-do-you-build-an-incident-investigation-workflow-with-observability)
- [361: How do you investigate a problem that affects only some users?](#361-how-do-you-investigate-a-problem-that-affects-only-some-users)
- [362: How do you debug intermittent timeouts between two services?](#362-how-do-you-debug-intermittent-timeouts-between-two-services)
- [363: Why can keep-alive timeouts between Node.js and a load balancer cause random 502s?](#363-why-can-keep-alive-timeouts-between-nodejs-and-a-load-balancer-cause-random-502s)
- [364: How do you debug memory growth in a Node.js service using observability data?](#364-how-do-you-debug-memory-growth-in-a-nodejs-service-using-observability-data)
- [365: How do you use continuous profiling together with traces?](#365-how-do-you-use-continuous-profiling-together-with-traces)
- [366: What is the OpenTelemetry profiles signal?](#366-what-is-the-opentelemetry-profiles-signal)
- [367: How do you monitor and alert on GC behavior in Node.js?](#367-how-do-you-monitor-and-alert-on-gc-behavior-in-nodejs)
- [368: How do you design dashboards that scale to hundreds of services?](#368-how-do-you-design-dashboards-that-scale-to-hundreds-of-services)
- [369: How do you structure Grafana for many teams?](#369-how-do-you-structure-grafana-for-many-teams)
- [370: What are the trade-offs of running your own LGTM stack vs using a SaaS?](#370-what-are-the-trade-offs-of-running-your-own-lgtm-stack-vs-using-a-saas)
- [371: How do you estimate observability data volume for a new system?](#371-how-do-you-estimate-observability-data-volume-for-a-new-system)
- [372: How do you prevent an incident from causing a telemetry flood?](#372-how-do-you-prevent-an-incident-from-causing-a-telemetry-flood)
- [373: How do you make sure your monitoring works when the system it monitors is down?](#373-how-do-you-make-sure-your-monitoring-works-when-the-system-it-monitors-is-down)
- [374: How do you monitor the monitoring system?](#374-how-do-you-monitor-the-monitoring-system)
- [375: How do you detect missing telemetry from a service?](#375-how-do-you-detect-missing-telemetry-from-a-service)
- [376: What is the cost of high-cardinality labels in OpenTelemetry metrics in the SDK itself?](#376-what-is-the-cost-of-high-cardinality-labels-in-opentelemetry-metrics-in-the-sdk-itself)
- [377: How do you migrate dashboards when moving from prom-client names to OpenTelemetry semantic conventions?](#377-how-do-you-migrate-dashboards-when-moving-from-prom-client-names-to-opentelemetry-semantic-conventions)
- [378: How do you handle units consistently in metrics?](#378-how-do-you-handle-units-consistently-in-metrics)
- [379: How do you handle observability for multi-region deployments?](#379-how-do-you-handle-observability-for-multi-region-deployments)
- [380: How do you meet data residency requirements for telemetry?](#380-how-do-you-meet-data-residency-requirements-for-telemetry)
- [381: How do you use the Collector's routing connector?](#381-how-do-you-use-the-collectors-routing-connector)
- [382: How do you observe a Kubernetes control plane problem?](#382-how-do-you-observe-a-kubernetes-control-plane-problem)
- [383: How do you troubleshoot why the HPA isn't scaling?](#383-how-do-you-troubleshoot-why-the-hpa-isnt-scaling)
- [384: How do you get application metrics into the HPA?](#384-how-do-you-get-application-metrics-into-the-hpa)
- [385: How do you observe autoscaling behavior for cost and performance?](#385-how-do-you-observe-autoscaling-behavior-for-cost-and-performance)
- [386: How do you build a reliable alert for "service is slow" without false positives?](#386-how-do-you-build-a-reliable-alert-for-service-is-slow-without-false-positives)
- [387: How do you backtest an alert rule?](#387-how-do-you-backtest-an-alert-rule)
- [388: How do you deal with alerts from many environments (dev, staging, prod)?](#388-how-do-you-deal-with-alerts-from-many-environments-dev-staging-prod)
- [389: How do you choose what to page on for a database?](#389-how-do-you-choose-what-to-page-on-for-a-database)
- [390: How do you measure and alert on data freshness?](#390-how-do-you-measure-and-alert-on-data-freshness)
- [391: How would you observe a feature flag rollout?](#391-how-would-you-observe-a-feature-flag-rollout)
- [392: How do you use OpenFeature hooks for observability?](#392-how-do-you-use-openfeature-hooks-for-observability)
- [393: What does good on-call observability tooling look like?](#393-what-does-good-on-call-observability-tooling-look-like)
- [394: How do you measure the quality of your observability?](#394-how-do-you-measure-the-quality-of-your-observability)
- [395: How do you handle clock skew in distributed traces?](#395-how-do-you-handle-clock-skew-in-distributed-traces)
- [396: How does OpenTelemetry measure span duration accurately in Node.js?](#396-how-does-opentelemetry-measure-span-duration-accurately-in-nodejs)
- [397: How do you instrument serverless functions differently from long-running services?](#397-how-do-you-instrument-serverless-functions-differently-from-long-running-services)
- [398: How do you observe an LLM-powered feature in a Node.js app?](#398-how-do-you-observe-an-llm-powered-feature-in-a-nodejs-app)
- [399: What are OpenTelemetry GenAI semantic conventions?](#399-what-are-opentelemetry-genai-semantic-conventions)
- [400: How do you design observability for a system with strict latency SLOs (like p99 under 50 ms)?](#400-how-do-you-design-observability-for-a-system-with-strict-latency-slos-like-p99-under-50-ms)
- [401: How do you find the cause of p99 latency when p50 is fine?](#401-how-do-you-find-the-cause-of-p99-latency-when-p50-is-fine)
- [402: How do you correlate infrastructure metrics with application traces?](#402-how-do-you-correlate-infrastructure-metrics-with-application-traces)
- [403: What problems do mismatched label names cause, and how do you fix them?](#403-what-problems-do-mismatched-label-names-cause-and-how-do-you-fix-them)
- [404: How do you observe and debug a cache layer?](#404-how-do-you-observe-and-debug-a-cache-layer)
- [405: How do you monitor rate limiting and its impact on users?](#405-how-do-you-monitor-rate-limiting-and-its-impact-on-users)
- [406: How do you get visibility into a black-box legacy service?](#406-how-do-you-get-visibility-into-a-black-box-legacy-service)
- [407: What is eBPF-based observability and what are its limits?](#407-what-is-ebpf-based-observability-and-what-are-its-limits)
- [408: How do you compare OpenTelemetry Collector with Fluent Bit and Vector?](#408-how-do-you-compare-opentelemetry-collector-with-fluent-bit-and-vector)
- [409: What is OpAMP?](#409-what-is-opamp)
- [410: What is declarative configuration in OpenTelemetry?](#410-what-is-declarative-configuration-in-opentelemetry)
- [411: How do you design telemetry for a public API used by many customers?](#411-how-do-you-design-telemetry-for-a-public-api-used-by-many-customers)
- [412: How do you observe database query performance from the application side?](#412-how-do-you-observe-database-query-performance-from-the-application-side)
- [413: How do you add trace IDs to SQL queries for correlation with database logs?](#413-how-do-you-add-trace-ids-to-sql-queries-for-correlation-with-database-logs)
- [414: How do you make observability part of the development workflow?](#414-how-do-you-make-observability-part-of-the-development-workflow)
- [415: What is the grafana/otel-lgtm image?](#415-what-is-the-grafanaotel-lgtm-image)
- [416: How do you test observability in staging?](#416-how-do-you-test-observability-in-staging)
- [417: How do you handle an incident where telemetry is missing or misleading?](#417-how-do-you-handle-an-incident-where-telemetry-is-missing-or-misleading)
- [418: How do you evaluate a new observability vendor?](#418-how-do-you-evaluate-a-new-observability-vendor)
- [419: What are common pricing traps in observability SaaS?](#419-what-are-common-pricing-traps-in-observability-saas)
- [420: How would you reduce a log bill by 50% without losing important data?](#420-how-would-you-reduce-a-log-bill-by-50-without-losing-important-data)
- [421: How do you handle observability when moving to a service mesh or eBPF networking?](#421-how-do-you-handle-observability-when-moving-to-a-service-mesh-or-ebpf-networking)
- [422: How do you know if your distributed traces are complete?](#422-how-do-you-know-if-your-distributed-traces-are-complete)
- [423: How does context propagation fail across different tracing formats?](#423-how-does-context-propagation-fail-across-different-tracing-formats)
- [424: What is the trace context security risk with incoming requests from the internet?](#424-what-is-the-trace-context-security-risk-with-incoming-requests-from-the-internet)
- [425: How do you trace through an API gateway that you don't control (like a managed cloud gateway)?](#425-how-do-you-trace-through-an-api-gateway-that-you-dont-control-like-a-managed-cloud-gateway)
- [426: How do you build a service catalog that links to observability?](#426-how-do-you-build-a-service-catalog-that-links-to-observability)
- [427: How do you set observability standards across an organization?](#427-how-do-you-set-observability-standards-across-an-organization)
- [428: How do you score services on observability maturity?](#428-how-do-you-score-services-on-observability-maturity)
- [429: How do you detect performance regressions automatically after each release?](#429-how-do-you-detect-performance-regressions-automatically-after-each-release)
- [430: How do you measure CPU cost per request?](#430-how-do-you-measure-cpu-cost-per-request)
- [431: How do you observe a system for capacity planning?](#431-how-do-you-observe-a-system-for-capacity-planning)
- [432: How do you use exemplars end to end in a Node.js app with Prometheus and Grafana?](#432-how-do-you-use-exemplars-end-to-end-in-a-nodejs-app-with-prometheus-and-grafana)
- [433: What happens to exemplars when traces are tail-sampled?](#433-what-happens-to-exemplars-when-traces-are-tail-sampled)
- [434: How do you debug an incident that started in a third-party SaaS?](#434-how-do-you-debug-an-incident-that-started-in-a-third-party-saas)
- [435: What is the relation between observability and chaos engineering?](#435-what-is-the-relation-between-observability-and-chaos-engineering)
- [436: How do you observe a canary deployment with OpenTelemetry?](#436-how-do-you-observe-a-canary-deployment-with-opentelemetry)
- [437: What is the role of observability in progressive delivery automation?](#437-what-is-the-role-of-observability-in-progressive-delivery-automation)
- [438: How do you handle observability data during a security incident?](#438-how-do-you-handle-observability-data-during-a-security-incident)
- [439: How do you differentiate security logs from operational logs?](#439-how-do-you-differentiate-security-logs-from-operational-logs)
- [440: How would you explain the value of observability to management?](#440-how-would-you-explain-the-value-of-observability-to-management)
- [441: How do you avoid dashboard sprawl?](#441-how-do-you-avoid-dashboard-sprawl)
- [442: When is a log better than a metric, and when is a trace better than a log?](#442-when-is-a-log-better-than-a-metric-and-when-is-a-trace-better-than-a-log)
- [443: How do you handle verbose debug logging for one tenant or request?](#443-how-do-you-handle-verbose-debug-logging-for-one-tenant-or-request)
- [444: What is the impact of compression and batching on telemetry export?](#444-what-is-the-impact-of-compression-and-batching-on-telemetry-export)
- [445: How do you handle egress costs for telemetry sent to a SaaS?](#445-how-do-you-handle-egress-costs-for-telemetry-sent-to-a-saas)
- [446: How would you observe a multi-tenant SaaS for both platform health and per-tenant experience?](#446-how-would-you-observe-a-multi-tenant-saas-for-both-platform-health-and-per-tenant-experience)
- [447: What are the hardest observability problems in event-driven architectures?](#447-what-are-the-hardest-observability-problems-in-event-driven-architectures)
- [448: How do you know if you have too much telemetry?](#448-how-do-you-know-if-you-have-too-much-telemetry)
- [449: What's your approach to observability for a brand-new startup?](#449-whats-your-approach-to-observability-for-a-brand-new-startup)
- [450: Tell me about a time observability helped you solve a hard production problem.](#450-tell-me-about-a-time-observability-helped-you-solve-a-hard-production-problem)

---

# Easy Questions (1-150)

## 1: What is observability?

Observability is how well you can understand what is going on inside a system by looking at the data it sends out: logs, metrics, traces and sometimes profiles. A system is observable if you can answer new questions about its behavior ("why are users in Germany seeing slow checkouts?") without adding new code first.

## 2: Where does the word observability come from?

It comes from control theory, where a system is "observable" if you can work out its internal state from its outputs. In software it became popular around 2016-2018 as systems moved to microservices and old dashboards were not enough to debug them.

## 3: What is the difference between monitoring and observability?

Monitoring watches for known problems with fixed dashboards and alerts, like "CPU above 90%". Observability lets you explore unknown problems by slicing rich data in new ways. Monitoring tells you that something is wrong; observability helps you find why. You need both.

## 4: What are the three pillars of observability?

Logs, metrics and traces. Logs are records of events, metrics are numbers over time, and traces follow one request across services. Many people now add profiles as a fourth signal. The "pillars" idea is useful, but the real value comes from linking the signals together.

## 5: What is a log?

A log is a timestamped record of something that happened in a program, like "payment failed for order 123" with an error message. Logs give the most detail about single events. They can be plain text or structured (usually JSON).

## 6: What is a metric?

A metric is a number measured over time, like requests per second, error count, memory used or queue length. Metrics are cheap to store and fast to query, so they are great for dashboards and alerts. They lose details about single events.

## 7: What is a trace?

A trace shows the full path of one request through your system, for example from the browser to the API, to the database and to a payment service. It is made of spans, each with a start time, duration and attributes. Traces show where time is spent and where errors start.

## 8: What is a span?

A span is one unit of work inside a trace, like "HTTP GET /orders" or "SELECT from orders". It has a name, start and end time, a status, attributes (key-value data), events and a parent span. Spans nest to form a tree that makes up the trace.

## 9: What is a trace ID and a span ID?

A trace ID is a unique ID shared by all spans of one request. A span ID is unique for each span. Each span also stores its parent's span ID, which is how the tree is built. In W3C Trace Context, the trace ID is 16 bytes and the span ID is 8 bytes, written as hex.

## 10: What is OpenTelemetry?

OpenTelemetry (OTel) is an open-source, vendor-neutral standard and set of tools for creating and sending telemetry: traces, metrics, logs and profiles. It includes APIs, SDKs for many languages, automatic instrumentation, a wire protocol (OTLP) and the Collector. It is a CNCF project and is supported by almost every observability vendor.

## 11: Why is OpenTelemetry important?

Before OTel, each vendor had its own agents and libraries, so switching tools meant changing code everywhere. With OTel you instrument once and can send data to any backend: Jaeger, Grafana, Datadog, Honeycomb, New Relic and others. It also gives one common set of attribute names.

## 12: What is OTLP?

OTLP (OpenTelemetry Protocol) is the protocol OTel uses to send telemetry from apps to Collectors and backends. It works over gRPC (port 4317) or HTTP (port 4318) with protobuf or JSON. Most observability tools now accept OTLP directly.

## 13: What is the OpenTelemetry Collector?

The Collector is a separate program that receives telemetry, processes it, and sends it to one or more backends. It has receivers (how data comes in), processors (batching, filtering, adding metadata) and exporters (where data goes). It lets you change backends or add filtering without touching app code.

## 14: What is instrumentation?

Instrumentation is the code that creates telemetry: logs, metrics and spans. It can be manual (you write it) or automatic (a library patches popular frameworks like Express, `http`, `pg` and Redis clients to create spans for you).

## 15: What is automatic instrumentation in OpenTelemetry for Node.js?

The `@opentelemetry/auto-instrumentations-node` package bundles instrumentations for many popular libraries. When loaded before your app code, it creates spans for incoming and outgoing HTTP calls, database queries and more with no code changes. You can turn it on with a single flag:

```bash
npm install @opentelemetry/api @opentelemetry/auto-instrumentations-node
export OTEL_SERVICE_NAME=orders-api
export OTEL_TRACES_EXPORTER=otlp
node --require @opentelemetry/auto-instrumentations-node/register server.js
```

## 16: What is Prometheus?

Prometheus is an open-source monitoring system and time series database. It scrapes metrics from your services over HTTP, stores them, lets you query them with PromQL and evaluates alert rules. It is a CNCF graduated project and the standard for metrics in Kubernetes. Version 3 came out in late 2024.

## 17: What does scraping mean in Prometheus?

Scraping means Prometheus regularly sends an HTTP request (usually to `/metrics`) to each target and reads the current metric values. This is a pull model: services expose metrics, and Prometheus fetches them at a set interval like every 15 or 30 seconds.

## 18: What is Grafana?

Grafana is an open-source tool for dashboards, exploring data and alerting. It connects to many data sources like Prometheus, Loki, Tempo, Elasticsearch, PostgreSQL and CloudWatch. Teams use it to see metrics, logs and traces in one place.

## 19: What is the Grafana LGTM stack?

LGTM stands for Loki (logs), Grafana (visualization), Tempo (traces) and Mimir (metrics). Grafana Labs builds all four, and they work well together. Pyroscope (profiles) and Alloy (a collector) are often added too.

## 20: What is Loki?

Grafana Loki is a log storage system. Unlike Elasticsearch, it doesn't index the full text of logs; it only indexes a small set of labels (like `app` and `namespace`) and stores compressed log chunks in object storage. That makes it cheap to run. You query it with LogQL.

## 21: What is Tempo?

Grafana Tempo is a distributed tracing backend. It stores traces in object storage like S3 and needs very little indexing, so it is cheap at large scale. It accepts OTLP, Jaeger and Zipkin formats, and you query it with TraceQL.

## 22: What is Jaeger?

Jaeger is an open-source distributed tracing system, created at Uber and now a CNCF graduated project. It stores and shows traces in a web UI. Jaeger v2 is built on top of the OpenTelemetry Collector and uses OTLP natively.

## 23: What is structured logging?

Structured logging means writing logs as data with named fields, usually JSON, instead of free text.

```json
{
  "level": "error",
  "time": 1764748800000,
  "msg": "payment failed",
  "orderId": 123,
  "reason": "card_declined"
}
```

Tools can then filter and group by fields, like all errors where `reason` is `card_declined`.

## 24: Why is structured logging better than plain text logs?

Plain text needs regex parsing that breaks when the message format changes. Structured logs are easy to search, filter, aggregate and turn into metrics. They also make it easy to add context like request ID, user ID and trace ID to every line.

## 25: What is Pino?

Pino is a very fast JSON logger for Node.js. It writes structured logs with little overhead, and moves heavy work like formatting and shipping to separate worker threads using "transports".

```js
import pino from "pino";

const logger = pino({ level: process.env.LOG_LEVEL ?? "info" });
logger.info({ userId: 42 }, "user logged in");
```

## 26: What other Node.js logging libraries are common?

Winston is the other big one; it is flexible with many transports but slower than Pino. Bunyan was popular earlier but is not active. Frameworks have their own: Fastify uses Pino built in, and NestJS has a logger you can swap for Pino with `nestjs-pino`.

## 27: What are log levels?

Log levels tell how important a log is. Pino's levels from lowest to highest are `trace`, `debug`, `info`, `warn`, `error` and `fatal`. You set a minimum level, and lower ones are skipped. Production usually runs at `info`.

## 28: When should you use each log level?

- **debug/trace**: detailed info for developers, usually off in production.
- **info**: normal important events, like "server started" or "order created".
- **warn**: something unexpected that the app handled, like a retry.
- **error**: an operation failed and needs attention.
- **fatal**: the app can't continue and will exit.

## 29: Why should logs go to stdout in containers?

The twelve-factor app says an app should write logs to stdout and not manage log files itself. The container runtime captures stdout, and a log agent ships it to a backend. This keeps the app simple and works the same everywhere.

## 30: What is a time series?

A time series is a list of values over time for one metric with one exact set of labels, for example `http_requests_total{method="GET", route="/orders", status="200"}`. Each unique combination of metric name and labels is a separate series.

## 31: What is a label in Prometheus?

A label is a key-value pair attached to a metric, like `method="GET"` or `status="500"`. Labels let you filter and group metrics in queries. Every unique label combination creates a new time series, so labels must have a limited set of values.

## 32: What are the four Prometheus metric types?

- **Counter**: a number that only goes up (or resets to zero on restart), like total requests.
- **Gauge**: a number that goes up and down, like memory used or queue size.
- **Histogram**: counts observations in buckets, like request durations, so you can compute percentiles.
- **Summary**: computes quantiles on the client side.

## 33: What is a counter?

A counter only increases, for example `http_requests_total` or `errors_total`. You almost never look at its raw value; you use `rate()` or `increase()` to see how fast it grows. By convention counter names end with `_total`.

## 34: What is a gauge?

A gauge is a value that can go up or down, like current temperature, active connections, memory in use or items in a queue. You look at its current value or use functions like `avg_over_time()` and `max_over_time()`.

## 35: What is a histogram?

A histogram records observations (like request durations) into buckets, for example "under 0.1s", "under 0.5s", "under 1s". It exposes a count, a sum and a counter per bucket. You use `histogram_quantile()` to estimate percentiles like p95 across many instances.

## 36: What is a summary metric and why is it used less?

A summary computes quantiles like p50 and p99 inside the app. The problem is that you can't combine quantiles from many instances (you can't average p99s). Histograms can be aggregated, so they are usually preferred.

## 37: What is PromQL?

PromQL is Prometheus's query language. It selects time series by name and labels and applies functions and aggregations.

```promql
sum by (route) (rate(http_requests_total{status=~"5.."}[5m]))
```

This shows 5xx errors per second per route over the last 5 minutes.

## 38: What does the rate() function do?

`rate()` takes a counter over a time range and returns the average per-second increase. It handles counter resets automatically. For example, `rate(http_requests_total[5m])` gives requests per second averaged over 5 minutes.

## 39: What is the difference between rate() and increase()?

`rate()` gives a per-second value; `increase()` gives the total increase over the range. `increase(x[1h])` is roughly `rate(x[1h]) * 3600`. Use `rate` for "per second" charts and `increase` for "how many in the last hour".

## 40: What is a percentile and why use p95 or p99 instead of the average?

A percentile tells you the value below which a given share of observations fall. p95 latency of 300 ms means 95% of requests were faster than 300 ms. Averages hide slow outliers; a few very slow requests can ruin user experience while the average still looks fine.

## 41: What is latency?

Latency is how long something takes, usually measured as request duration from start to end. It is often shown as percentiles (p50, p95, p99). You should track latency of successful and failed requests separately, because fast errors can make latency look better than it is.

## 42: What is throughput?

Throughput is how much work a system does per unit of time, like requests per second or messages processed per minute. It is the "traffic" or "rate" signal in most monitoring methods.

## 43: What is error rate?

Error rate is the share of requests that fail, for example 5xx responses divided by all responses. It can also be shown as errors per second. It is one of the most important signals for users.

## 44: What is saturation?

Saturation is how "full" a resource is: CPU at 95%, a connection pool with all connections in use, or a queue that keeps growing. High saturation usually comes before latency goes up and errors start.

## 45: What are the RED metrics?

RED is a method for monitoring request-driven services:

- **Rate**: requests per second
- **Errors**: failed requests per second
- **Duration**: how long requests take (as a histogram)

It was described by Tom Wilkie and works well for APIs and microservices.

## 46: What are the USE metrics?

USE is a method by Brendan Gregg for monitoring resources:

- **Utilization**: how busy the resource is (percent of time or capacity)
- **Saturation**: how much extra work is waiting (queue length)
- **Errors**: error events for that resource

It works well for CPUs, disks, memory, network interfaces and connection pools.

## 47: When do you use RED and when do you use USE?

Use RED for services that handle requests, like APIs, web servers and queue consumers, because it tells you what users feel. Use USE for resources, like hosts, disks, databases and pools, because it tells you why things are slow. A good setup uses RED on each service and USE on the infrastructure under it.

## 48: What are the four golden signals?

From the Google SRE book: latency, traffic, errors and saturation. They are like RED plus saturation. They are a good default set of things to watch for any user-facing service.

## 49: What is an alert?

An alert is a rule that fires when a condition is met, like "error rate over 5% for 10 minutes", and sends a notification to people or systems. Alerts should be actionable and linked to a runbook.

## 50: What is a dashboard?

A dashboard is a page of charts and numbers about a system. In Grafana it is made of panels, each showing the result of a query. Good dashboards answer one question clearly, like "is the checkout service healthy?".

## 51: What is an SLI?

A service level indicator is a measurement of how well a service works for users, like "share of requests that succeed" or "share of requests faster than 300 ms". It is usually a ratio of good events to total events.

## 52: What is an SLO?

A service level objective is a target for an SLI over a time window, like "99.9% of requests succeed over 30 days". It tells the team how reliable is reliable enough, and it is the base for good alerts.

## 53: What is an error budget?

The error budget is the amount of failure your SLO allows. With a 99.9% SLO you can fail 0.1% of requests in the window. When the budget is nearly used up, the team should focus on reliability over new features.

## 54: What is cardinality?

Cardinality is the number of unique values a label (or a combination of labels) can have. Low cardinality: `method` with a few values. High cardinality: `userId` with millions. In metrics, high cardinality creates huge numbers of time series and gets expensive.

## 55: What is telemetry?

Telemetry is the data a system sends out about itself: logs, metrics, traces, profiles and events. OpenTelemetry is named after it.

## 56: What is context propagation?

Context propagation passes the trace ID and parent span ID from one service to the next, usually in HTTP headers or message metadata. That's how spans from different services end up in the same trace. Inside a Node.js process, OTel uses `AsyncLocalStorage` to keep the current context across async calls.

## 57: What is W3C Trace Context?

It is a web standard for passing trace context in HTTP headers. The main header is `traceparent`:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The parts are version, trace ID, parent span ID and flags (01 means sampled). An optional `tracestate` header carries vendor data. OpenTelemetry uses it by default.

## 58: What is baggage in OpenTelemetry?

Baggage is a set of key-value pairs passed along with the context to all downstream services, like `tenantId=acme`. Services can read it and add it to their own spans or logs. Don't put secrets or large values in baggage, since it is sent in headers to every service, including third parties if you're not careful.

## 59: What is sampling in tracing?

Sampling means keeping only some traces instead of all of them, to save cost. For example, keep 10% of traces. Head sampling decides at the start of the trace; tail sampling decides after it ends, so it can keep all errors and slow traces.

## 60: What is a resource in OpenTelemetry?

A resource describes the thing producing telemetry: service name, version, environment, host, container, Kubernetes Pod and so on. It is attached to every span, metric and log from that process. `service.name` is the most important resource attribute.

## 61: How do you set the service name in OpenTelemetry?

The easiest way is the environment variable:

```bash
export OTEL_SERVICE_NAME=orders-api
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.4.2,deployment.environment.name=prod
```

You can also set it in code when creating the SDK. Without it, services show up as `unknown_service:node`.

## 62: What are semantic conventions?

Semantic conventions are standard names for attributes and metrics defined by OpenTelemetry, like `http.request.method`, `http.response.status_code`, `url.path`, `db.system.name` and `http.server.request.duration`. Using them means all tools and dashboards understand your data the same way.

## 63: What is an exporter?

An exporter sends telemetry from an SDK or Collector to a destination: OTLP, Prometheus, the console, Zipkin and so on. In Node.js you might use `@opentelemetry/exporter-trace-otlp-http` to send traces to a Collector.

## 64: What is a span attribute?

An attribute is a key-value pair on a span that adds detail, like `http.response.status_code: 200` or `order.id: "123"`. Attributes let you filter and group traces. Keep them meaningful and avoid putting secrets or huge payloads in them.

## 65: What is a span event?

A span event is a timestamped note inside a span, like "cache miss" or "retry started", with optional attributes. Exceptions are often recorded as span events with `span.recordException(err)`. OpenTelemetry is moving toward sending events as log records linked to the span.

## 66: What is span status?

Span status is `Unset`, `Ok` or `Error`. Instrumentation sets `Error` when an operation fails, for example an HTTP server span with a 5xx status. You can set it yourself:

```js
import { SpanStatusCode } from "@opentelemetry/api";
span.setStatus({ code: SpanStatusCode.ERROR, message: "payment declined" });
```

## 67: What is span kind?

Span kind tells the role of a span: `SERVER` (handles an incoming request), `CLIENT` (makes an outgoing call), `PRODUCER` and `CONSUMER` (messaging), and `INTERNAL` (work inside a process). Backends use it to draw service maps and compute metrics correctly.

## 68: What is a service map?

A service map is a diagram of which services call which, built from trace data. It often shows request rates, error rates and latency on each connection. Grafana Tempo, Jaeger and most APM tools can build one automatically.

## 69: What is APM?

APM (application performance monitoring) tools show how apps perform: request rates, latency, errors, slow database queries, traces and often profiles. Datadog APM, New Relic, Dynatrace, Elastic APM and Grafana Application Observability are examples. Many now accept OpenTelemetry data.

## 70: What is a log aggregator?

A log aggregator collects logs from many machines and containers into one place where you can search them. Examples are Grafana Loki, Elasticsearch/OpenSearch, Splunk, Datadog Logs and AWS CloudWatch Logs.

## 71: What is the ELK stack?

ELK is Elasticsearch (storage and search), Logstash (log processing) and Kibana (UI). With Beats added, it's often called the Elastic Stack. OpenSearch is an open-source fork of Elasticsearch and Kibana run by the Linux Foundation.

## 72: What is Fluent Bit?

Fluent Bit is a fast, lightweight agent for collecting, processing and forwarding logs (and also metrics and traces). It is often run as a DaemonSet in Kubernetes to read container logs from each node and send them to Loki, Elasticsearch, CloudWatch or an OTel Collector.

## 73: What is Grafana Alloy?

Grafana Alloy is Grafana Labs' distribution of the OpenTelemetry Collector with extra Prometheus and Loki features. It replaced the older Grafana Agent and Promtail. It can scrape metrics, collect logs and receive traces, and send everything to Grafana backends or any OTLP endpoint.

## 74: What is an exporter in the Prometheus world?

In Prometheus, an exporter is a small program that exposes metrics for a system that doesn't have them built in, like `node_exporter` for Linux hosts, `postgres_exporter` for PostgreSQL or `blackbox_exporter` for probing URLs. Note this is a different meaning from an OpenTelemetry exporter.

## 75: What is node_exporter?

`node_exporter` exposes hardware and OS metrics from Linux hosts: CPU, memory, disk, filesystem and network. It's the usual way to get USE metrics for servers into Prometheus.

## 76: What is the /metrics endpoint?

It's the HTTP endpoint where an app exposes its metrics in the Prometheus text format (or OpenMetrics) for scraping. Example output:

```
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",status="200"} 1027
```

## 77: What is prom-client?

`prom-client` is the most popular Prometheus client library for Node.js. It supports counters, gauges, histograms and summaries, plus default Node.js metrics like event loop lag, heap size and GC time.

```js
import client from "prom-client";
client.collectDefaultMetrics();
```

## 78: What is a Grafana panel?

A panel is one visualization in a dashboard: a time series chart, stat, gauge, table, heatmap, logs view and so on. Each panel has one or more queries to a data source and display settings like units and thresholds.

## 79: What is a Grafana data source?

A data source is a connection to a backend Grafana can query, like Prometheus, Loki, Tempo, MySQL or CloudWatch. Dashboards and Explore use data sources to fetch data.

## 80: What is Grafana Explore?

Explore is a Grafana view for ad hoc queries without building a dashboard. You can run PromQL, LogQL or TraceQL queries, look at results, and jump between related logs, metrics and traces. It's the main tool during debugging.

## 81: What is an exception tracker like Sentry?

Sentry collects errors and crashes from apps, groups them by issue, shows stack traces with source code, and tracks which releases they appeared in. It also has performance tracing and session replay. It's very common for front-end and Node.js apps. Sentry's SDKs now use OpenTelemetry under the hood for tracing.

## 82: What is uptime monitoring?

Uptime monitoring checks from outside whether a site or API responds, for example every minute from several regions. It alerts when the check fails. Tools: Grafana Synthetic Monitoring, UptimeRobot, Pingdom, Checkly and Prometheus `blackbox_exporter`.

## 83: What is black-box vs white-box monitoring?

Black-box monitoring tests the system from outside like a user would (synthetic checks, pings). White-box monitoring uses data from inside the system (metrics, logs, traces). Black-box tells you users are affected; white-box helps find why.

## 84: What is a heartbeat or dead man's switch alert?

It's an alert that fires when an expected signal stops arriving, like a cron job that should report every hour. In Prometheus, a common pattern is an always-firing `Watchdog` alert; if your paging system stops receiving it, the alerting pipeline itself is broken.

## 85: What is MTTD?

Mean time to detect is the average time from when a problem starts to when the team knows about it. Good alerting and observability lower MTTD. It's one part of total recovery time.

## 86: What is an observability backend?

It is the system that stores telemetry and lets you query it, like Prometheus or Mimir for metrics, Loki or Elasticsearch for logs, Tempo or Jaeger for traces, or a commercial all-in-one tool like Datadog or Honeycomb.

## 87: What does vendor-neutral instrumentation mean?

It means your code uses a standard API (OpenTelemetry) instead of a vendor's own SDK. You can change where data goes by changing config, not code. It protects you from lock-in and makes migrations easier.

## 88: What is the OpenTelemetry API vs SDK?

The API (`@opentelemetry/api`) is what libraries and app code call to create spans and metrics. It does nothing on its own. The SDK (`@opentelemetry/sdk-node` and friends) is the implementation that samples, processes and exports data. Libraries depend only on the API, and the app owner chooses the SDK setup.

## 89: How do you create a span manually in Node.js?

```js
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("orders");

export async function chargeOrder(order) {
  return tracer.startActiveSpan("chargeOrder", async (span) => {
    try {
      span.setAttribute("order.id", order.id);
      return await paymentClient.charge(order);
    } catch (err) {
      span.recordException(err);
      span.setStatus({ code: 2, message: err.message });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

Status code `2` is `SpanStatusCode.ERROR`.

## 90: Why must you always end a span?

A span is only exported after `span.end()` is called. If you forget, the span never shows up, and child spans may look orphaned. Use `try/finally` so the span ends even when an error is thrown.

## 91: What is a parent span and a child span?

A parent span is the operation that started another one. For example, an HTTP server span is the parent of a database query span made while handling the request. Child spans store the parent's span ID, which builds the trace tree.

## 92: What is a root span?

The root span is the first span of a trace and has no parent. It often represents the incoming request to the first service, like the API gateway or the front-end. Its duration is usually the full request time.

## 93: What is a trace waterfall view?

It's the common way to show a trace: each span is a horizontal bar on a timeline, nested under its parent. You can see which steps ran in sequence, which ran in parallel, and which took the longest.

## 94: What is distributed tracing?

Distributed tracing follows requests across many services, processes and machines, joining their spans into one trace through context propagation. It is the main tool for debugging latency and errors in microservices.

## 95: What is a log correlation ID?

It's an ID added to every log line for one request so you can find them all together, even across services. With OpenTelemetry, the trace ID and span ID serve this purpose, and logger integrations add them automatically.

## 96: What is log retention?

Retention is how long logs are kept before deletion. Short retention saves money; longer retention helps with investigations and compliance. A common setup is 7-30 days of searchable logs and longer, cheaper archives for audit needs.

## 97: What is log rotation?

Log rotation means closing a log file when it gets big or old, starting a new one, and deleting or compressing old ones. On Linux, `logrotate` does it. In containers, the runtime rotates stdout log files on the node.

## 98: What is an observability pipeline?

It's the path telemetry takes from apps to backends, often through agents and collectors that filter, enrich, sample, redact and route data. OpenTelemetry Collector, Vector, Fluent Bit and Cribl are pipeline tools. Pipelines help control cost and data quality.

## 99: What is the Prometheus text exposition format?

It's a simple text format where each line is a metric name, optional labels in braces, and a value, with `# HELP` and `# TYPE` comments. OpenMetrics is a standardized version of it with extras like exemplars. Prometheus can also accept OTLP natively in version 3.

## 100: What is a scrape interval?

It's how often Prometheus scrapes a target, like every 15 seconds. Shorter intervals give finer detail but more storage and load. Your `rate()` ranges should be at least 4 times the scrape interval to get stable results.

## 101: What is a scrape target?

A target is an endpoint Prometheus scrapes, like `http://10.0.1.5:3000/metrics`. Targets can be listed statically or found automatically with service discovery (Kubernetes, EC2, Consul, DNS).

## 102: What is service discovery in Prometheus?

Service discovery lets Prometheus find targets automatically instead of hardcoding IPs. In Kubernetes it watches Pods, Services and endpoints and gets labels like namespace and Pod name. Relabeling rules then decide which targets to keep and how to label them.

## 103: What is the Prometheus Operator?

The Prometheus Operator runs Prometheus on Kubernetes using custom resources like `ServiceMonitor`, `PodMonitor` and `PrometheusRule`. Teams add a `ServiceMonitor` next to their app to get scraped. The `kube-prometheus-stack` Helm chart installs it with Grafana, Alertmanager and default dashboards.

## 104: What is a ServiceMonitor?

A ServiceMonitor is a custom resource that tells the Prometheus Operator which Services to scrape and how.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: orders-api
spec:
  selector:
    matchLabels:
      app: orders-api
  endpoints:
    - port: http
      path: /metrics
      interval: 30s
```

## 105: What is Alertmanager?

Alertmanager receives alerts from Prometheus (and other sources), groups and de-duplicates them, applies silences and inhibition rules, and routes notifications to Slack, PagerDuty, email, webhooks and more.

## 106: What is a silence in Alertmanager?

A silence mutes alerts matching certain labels for a set time, like during planned maintenance. It doesn't stop the alert rule from firing; it just stops notifications. Silences should have a reason and an expiry.

## 107: What is Grafana Alerting?

Grafana Alerting lets you create alert rules from queries on any data source (Prometheus, Loki, SQL and others), and route notifications through contact points and notification policies. It can also manage Prometheus-style alert rules in Mimir or Loki.

## 108: What is a recording rule?

A recording rule runs a PromQL query on a schedule and saves the result as a new time series. It makes expensive queries cheap for dashboards and alerts.

```yaml
groups:
  - name: api
    rules:
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
```

## 109: What is a Grafana dashboard variable?

A variable is a dropdown at the top of a dashboard, like `service` or `environment`, whose value goes into queries (`{service="$service"}`). It lets one dashboard work for many services. Values can come from a query like `label_values(up, job)`.

## 110: What is a heatmap and when is it useful?

A heatmap shows how a distribution changes over time, with time on the x-axis, buckets (like latency ranges) on the y-axis and color for count. It's great for histogram data because you can see shifts, like a group of slow requests appearing, that percentiles can hide.

## 111: What is an exemplar?

An exemplar is a sample trace ID attached to a metric value, for example to a latency histogram bucket. In Grafana you can click a dot on a latency chart and jump straight to a trace that had that latency. Prometheus and OpenTelemetry both support exemplars.

## 112: What is profiling?

Profiling measures where a program spends CPU time or memory, down to functions and lines. Continuous profiling does this in production all the time with low overhead. Tools are Grafana Pyroscope, Parca, Datadog Profiler, and OpenTelemetry's new profiles signal.

## 113: What is a flame graph?

A flame graph shows profiling data as stacked bars: each bar is a function, its width is how much time was spent in it (including children), and the stack shows who called whom. Wide bars at the top are hot spots to optimize.

## 114: What is RUM?

Real user monitoring collects data from real users' browsers or mobile apps: page load times, Core Web Vitals, JS errors, and user actions. It shows actual user experience. Grafana Faro, Sentry, Datadog RUM and the OpenTelemetry browser SDK can do it.

## 115: What is synthetic monitoring?

Synthetic monitoring runs scripted checks against your app on a schedule from different places, like loading a page or calling an API flow. It finds problems even when there's no real traffic and gives a steady baseline.

## 116: What is the difference between an event and a log?

The words are often used the same way. Sometimes "event" means a structured record with many fields that describes one unit of work (a "wide event"), while "log" means any line a program writes. OpenTelemetry defines events as log records with an event name.

## 117: What is a wide event?

A wide event is one structured record per request (or unit of work) with many fields: user, route, status, duration, feature flags, cache hits, build ID and so on. Instead of many small log lines, you get one rich record you can slice in any direction. Honeycomb made this style popular.

## 118: What is high-cardinality data and why is it useful for debugging?

High-cardinality fields have many unique values, like user ID, request ID or build ID. They let you find exactly which users or requests are affected. They're bad for metric labels, but traces, logs and event stores that are built for them handle them fine.

## 119: What is an observability tool's query language?

Each backend has one: PromQL for Prometheus metrics, LogQL for Loki, TraceQL for Tempo, KQL or Lucene for Elasticsearch/Kibana, and SQL in tools like ClickHouse-based backends. Learning the basics of each is part of being good at observability.

## 120: What is LogQL?

LogQL is Loki's query language. You select streams by labels, then filter and parse lines.

```logql
{app="orders-api"} | json | level="error" | line_format "{{.msg}}"
```

You can also make metrics from logs:

```logql
sum by (route) (rate({app="orders-api"} | json | status >= 500 [5m]))
```

## 121: What is TraceQL?

TraceQL is Tempo's query language for finding traces by span attributes and structure.

```traceql
{ resource.service.name = "orders-api" && span.http.response.status_code >= 500 && duration > 1s }
```

This finds spans from `orders-api` that returned 5xx and took more than a second.

## 122: What is the up metric in Prometheus?

Prometheus creates `up` for every target: 1 if the last scrape worked, 0 if it failed. `up == 0` is a simple alert for "this target is down or not reachable".

## 123: What does instance and job mean in Prometheus labels?

`job` is the name of a scrape config, often meaning the service, like `orders-api`. `instance` is the specific target, usually `host:port`. Prometheus adds both to every scraped series.

## 124: What is a histogram bucket?

A bucket counts how many observations were less than or equal to a boundary, given by the `le` label. Buckets are cumulative: `le="0.5"` includes everything in `le="0.1"`. There's always a `le="+Inf"` bucket equal to the total count.

## 125: What does histogram_quantile do?

It estimates a quantile from histogram buckets:

```promql
histogram_quantile(0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

This is p95 latency across all instances. The result is an estimate, and its accuracy depends on bucket boundaries.

## 126: What are native histograms in Prometheus?

Native histograms store buckets in an efficient, exponential layout inside one series instead of one series per bucket. They give better accuracy and much lower cost, and you don't have to pick bucket boundaries. They became stable in recent Prometheus 3.x releases and match OpenTelemetry's exponential histograms.

## 127: What is OpenMetrics?

OpenMetrics is a standard based on the Prometheus text format, with extras like exemplars, `_created` timestamps and a clear spec. Prometheus can scrape it. In practice the Prometheus format and OpenMetrics are close enough that most tools support both.

## 128: What is a push gateway?

The Prometheus Pushgateway lets short-lived batch jobs push metrics that Prometheus then scrapes. It's only meant for jobs that finish before they can be scraped. It shouldn't be used to turn Prometheus into a push system for normal services.

## 129: What is remote write in Prometheus?

Remote write sends samples from Prometheus to another system for long-term or central storage, like Mimir, Thanos Receive, Cortex, VictoriaMetrics or a SaaS. It lets each cluster's Prometheus forward data to one global store.

## 130: What is Thanos?

Thanos adds long-term storage, a global query view and high availability on top of Prometheus. It uploads Prometheus data blocks to object storage and queries across many Prometheus servers. It's a CNCF project.

## 131: What is Grafana Mimir?

Mimir is Grafana Labs' horizontally scalable, multi-tenant metrics store compatible with Prometheus. It accepts remote write and OTLP, stores data in object storage, and runs PromQL queries at very large scale.

## 132: What is VictoriaMetrics?

VictoriaMetrics is a fast, resource-efficient time series database compatible with Prometheus queries and remote write. It's popular as a cheaper Prometheus long-term store. It has its own query language, MetricsQL, which extends PromQL.

## 133: What is OpenSearch?

OpenSearch is an open-source fork of Elasticsearch and Kibana, created by AWS in 2021 and now run by the OpenSearch Software Foundation under the Linux Foundation. It's used for logs, search and traces.

## 134: What is ClickHouse used for in observability?

ClickHouse is a fast columnar database that handles huge volumes of logs, traces and wide events well. Several modern tools use it as storage, like SigNoz, HyperDX (now ClickStack) and others. It is good for high-cardinality queries.

## 135: What is SigNoz?

SigNoz is an open-source observability platform built natively on OpenTelemetry, with logs, metrics and traces in one UI and ClickHouse for storage. It's an alternative to Datadog or New Relic that you can self-host.

## 136: What is Honeycomb?

Honeycomb is a hosted observability tool built around wide events and traces, with fast queries on high-cardinality data. It helped popularize the modern meaning of "observability". It accepts OpenTelemetry data.

## 137: What is Datadog?

Datadog is a large SaaS monitoring platform: infrastructure metrics, APM, logs, RUM, synthetics, security and more, in one product. It has its own agent and also accepts OpenTelemetry. It's powerful but can get expensive at scale.

## 138: What is CloudWatch?

Amazon CloudWatch is AWS's built-in monitoring: metrics from AWS services, logs (CloudWatch Logs), alarms, dashboards and tracing through X-Ray and Application Signals. Lambda and many AWS services send data there by default.

## 139: What is AWS X-Ray?

X-Ray is AWS's distributed tracing service. AWS now recommends sending traces with OpenTelemetry (for example through the AWS Distro for OpenTelemetry), and the old X-Ray SDKs are in maintenance mode. CloudWatch shows these traces under Application Signals and Transaction Search.

## 140: What is the AWS Distro for OpenTelemetry (ADOT)?

ADOT is AWS's supported distribution of the OpenTelemetry SDKs, Collector and Lambda layers, with AWS-specific features like X-Ray ID support and resource detectors for EC2, ECS, EKS and Lambda.

## 141: What does "instrument once, export anywhere" mean?

It's the promise of OpenTelemetry: you add instrumentation once with the OTel API and SDK, and send the data to any backend by changing exporter or Collector config. You can even send it to two backends at once during a migration.

## 142: What is noise in alerting?

Noise is alerts that fire but don't need action, like short spikes, known issues, or alerts on causes that don't affect users. Noise leads to alert fatigue, where people start ignoring alerts, including real ones.

## 143: What is alert fatigue?

Alert fatigue happens when on-call engineers get so many alerts, many of them not useful, that they stop paying attention or slow down. It leads to missed real incidents and burnout. Fix it by deleting or tuning noisy alerts and alerting on symptoms.

## 144: What is a runbook link in an alert?

It's a URL in the alert's annotations that points to a document explaining what the alert means and what to do. It helps on-call engineers act fast, especially at 3 AM or for services they don't know well.

## 145: What is an on-call tool?

Tools like PagerDuty, Opsgenie, incident.io, Rootly and Grafana OnCall (now Grafana IRM) manage on-call schedules, escalation policies and notifications by phone, SMS and app. Alertmanager or Grafana sends alerts to them.

## 146: What is the difference between a symptom and a cause alert?

A symptom alert fires on what users feel: errors, slow responses, failed checkouts. A cause alert fires on possible reasons, like high CPU or a full disk. Page on symptoms; use cause signals for dashboards, tickets or early warnings.

## 147: Why do you need observability for serverless and Kubernetes apps?

In these systems, instances come and go, requests cross many services, and you can't SSH in to look around. You need telemetry that is collected automatically, tagged with where it came from, and stored centrally. Without it, debugging is guessing.

## 148: What is a health dashboard?

A health dashboard gives a quick overview of key services: RED metrics, SLO status, recent deploys and active alerts. It's the first place people look during an incident to see what's broken.

## 149: Why add deploy markers or annotations to dashboards?

An annotation is a vertical line on charts at the time of a deploy, config change or incident. When a metric jumps, you can see right away if a change happened at the same time. Grafana supports annotations from APIs, queries or alerts.

## 150: What makes a good observability culture?

Teams own their services' telemetry, add instrumentation as part of every feature, check dashboards after deploys, write useful alerts with runbooks, share what they learned in postmortems and keep improving. Tools help, but habits matter most.

# Moderate Questions (151-300)

## 151: How do you set up the OpenTelemetry Node.js SDK in code?

Create an `instrumentation.js` file that starts the SDK before your app loads:

```js
// instrumentation.js
import { NodeSDK } from "@opentelemetry/sdk-node";
import { getNodeAutoInstrumentations } from "@opentelemetry/auto-instrumentations-node";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { OTLPMetricExporter } from "@opentelemetry/exporter-metrics-otlp-http";
import { PeriodicExportingMetricReader } from "@opentelemetry/sdk-metrics";

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter(),
  metricReader: new PeriodicExportingMetricReader({
    exporter: new OTLPMetricExporter(),
  }),
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();
process.on("SIGTERM", () => sdk.shutdown().finally(() => process.exit(0)));
```

Run it with `node --import ./instrumentation.js server.js`. The exporter URL comes from `OTEL_EXPORTER_OTLP_ENDPOINT`.

## 152: Why must OpenTelemetry be loaded before the rest of the app?

Auto-instrumentation works by patching modules like `http`, `express` and `pg` when they are first loaded. If your app imports them before the SDK starts, they aren't patched and you get no spans. That's why you use `--import` or `--require` to load instrumentation first.

## 153: What are the challenges of OpenTelemetry auto-instrumentation with ES modules?

For CommonJS, OTel patches `require`. For ESM, it needs a loader hook, which is registered through `@opentelemetry/instrumentation/hook.mjs` or the newer `module.register()` API that `--import` setups use. Some instrumentations still work better with CommonJS. Bundlers like esbuild can also break instrumentation unless you mark instrumented packages as external.

## 154: How do you disable noisy auto-instrumentations?

Pass config to `getNodeAutoInstrumentations`:

```js
getNodeAutoInstrumentations({
  "@opentelemetry/instrumentation-fs": { enabled: false },
  "@opentelemetry/instrumentation-dns": { enabled: false },
  "@opentelemetry/instrumentation-http": {
    ignoreIncomingRequestHook: (req) => req.url === "/healthz",
  },
});
```

`fs` and `dns` spans are very noisy and rarely useful. You can also use `OTEL_NODE_DISABLED_INSTRUMENTATIONS=fs,dns`.

## 155: How do you add Pino logs with trace IDs?

Add `@opentelemetry/instrumentation-pino` (included in auto-instrumentations). It injects `trace_id`, `span_id` and `trace_flags` into each log record made inside an active span, and it can also send logs through the OTel Logs SDK.

```json
{
  "level": 30,
  "msg": "order created",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "trace_flags": "01"
}
```

Now you can jump from a log line to its trace.

## 156: How do you add request context to every log line in Express with Pino?

Use `pino-http`, which creates a child logger per request with a request ID and logs each request when it finishes.

```js
import express from "express";
import pinoHttp from "pino-http";
import { randomUUID } from "node:crypto";

const app = express();
app.use(
  pinoHttp({
    genReqId: (req) => req.headers["x-request-id"] ?? randomUUID(),
  }),
);

app.get("/orders/:id", (req, res) => {
  req.log.info({ orderId: req.params.id }, "loading order");
  res.json({ id: req.params.id });
});
```

## 157: What is a Pino child logger?

A child logger adds fixed fields to every log it writes, without repeating them in each call.

```js
const log = logger.child({ module: "billing", tenantId: "acme" });
log.info({ invoiceId: 7 }, "invoice sent");
```

It's cheap to create, so you can make one per request or per job.

## 158: How do you redact sensitive fields in Pino?

Use the `redact` option with paths to hide:

```js
const logger = pino({
  redact: {
    paths: ["password", "*.token", "req.headers.authorization", "card.number"],
    censor: "[REDACTED]",
  },
});
```

Redaction is fast because Pino compiles the paths once. It still doesn't replace the habit of not logging secrets at all.

## 159: What are Pino transports and why do they run in worker threads?

Transports send logs to places like files, Loki, Elasticsearch or pretty-print to the console. Pino runs them in a worker thread so formatting and network calls don't block the main event loop.

```js
const logger = pino({
  transport: {
    targets: [
      { target: "pino/file", options: { destination: 1 } },
      { target: "pino-pretty", level: "debug", options: { colorize: true } },
    ],
  },
});
```

In containers, the usual choice is plain JSON to stdout and let an agent ship it.

## 160: Why should you not use pino-pretty in production?

It formats logs for humans, which is slow and turns structured JSON into text that log tools can't parse. Use it only in local development. In production keep raw JSON lines.

## 161: How do you log errors properly in Pino?

Pass the error under the `err` key so Pino's serializer keeps the message, type and stack:

```js
try {
  await chargeCard(order);
} catch (err) {
  logger.error({ err, orderId: order.id }, "charge failed");
}
```

Logging `err.message` alone loses the stack trace and cause.

## 162: How do you keep context across async calls for logging in Node.js?

Use `AsyncLocalStorage` from `node:async_hooks` to store a per-request logger or context and read it anywhere down the call chain.

```js
import { AsyncLocalStorage } from "node:async_hooks";
const als = new AsyncLocalStorage();

app.use((req, res, next) => {
  als.run({ log: logger.child({ reqId: req.id }) }, next);
});

export const log = () => als.getStore()?.log ?? logger;
```

OpenTelemetry uses the same mechanism for trace context.

## 163: What fields should a good structured log line have?

At least: timestamp, level, message, service name, environment and version, and trace ID / span ID. Then event-specific fields like `orderId`, `userId` (if allowed), `durationMs` and `errorCode`. Use consistent field names across services so queries work everywhere.

## 164: How do you make log field names consistent across many services?

Agree on a shared schema, ideally based on OpenTelemetry semantic conventions or Elastic Common Schema. Provide a shared logger package that sets standard fields. Add linting or review checks, and normalize in the Collector for legacy services.

## 165: How do you change log level at runtime without a restart?

Pino lets you set `logger.level = "debug"` while running. You can trigger it with an admin endpoint, a signal handler or a config watcher. Make sure the endpoint is protected and has a timeout so debug logs don't stay on forever.

```js
process.on("SIGUSR2", () => {
  logger.level = logger.level === "debug" ? "info" : "debug";
  logger.info({ level: logger.level }, "log level changed");
});
```

## 166: How do you handle logs from uncaught exceptions in Node.js?

Log them and exit, because the process may be in a bad state.

```js
process.on("uncaughtException", (err) => {
  logger.fatal({ err }, "uncaught exception");
  process.exit(1);
});
process.on("unhandledRejection", (reason) => {
  logger.fatal({ err: reason }, "unhandled rejection");
  process.exit(1);
});
```

Pino writes synchronously to stdout by default, so the line is written before exit. With transports, call `logger.flush()` or use `pino.final`-style patterns from the docs.

## 167: How do you design metrics for an HTTP API?

Follow RED with OpenTelemetry semantic conventions: a duration histogram `http.server.request.duration` with attributes `http.request.method`, `http.route` and `http.response.status_code`. Rate and errors come from the histogram's count. Avoid raw URLs as labels; use the route template.

## 168: How do you create custom metrics with the OpenTelemetry API in Node.js?

```js
import { metrics } from "@opentelemetry/api";

const meter = metrics.getMeter("checkout");
const ordersCounter = meter.createCounter("orders.created", {
  description: "Number of orders created",
});
const cartValue = meter.createHistogram("cart.value", { unit: "USD" });

export function recordOrder(order) {
  ordersCounter.add(1, { "payment.method": order.paymentMethod });
  cartValue.record(order.total);
}
```

## 169: What instrument types does OpenTelemetry metrics have?

- **Counter**: only increases (requests).
- **UpDownCounter**: goes up and down (items in a queue).
- **Histogram**: distribution of values (durations, sizes).
- **Gauge**: records the current value synchronously.
- **Observable (async) Counter, UpDownCounter and Gauge**: values read by a callback at collection time, like memory or CPU.

## 170: How do you create an observable gauge in OpenTelemetry?

```js
const meter = metrics.getMeter("worker");
const queueDepth = meter.createObservableGauge("queue.depth");

queueDepth.addCallback(async (result) => {
  const depth = await queue.size();
  result.observe(depth, { "queue.name": "emails" });
});
```

The callback runs each time the metric reader collects.

## 171: How do you expose OpenTelemetry metrics for Prometheus to scrape?

Use the Prometheus exporter, which starts a `/metrics` endpoint:

```js
import { PrometheusExporter } from "@opentelemetry/exporter-prometheus";
import { NodeSDK } from "@opentelemetry/sdk-node";

const sdk = new NodeSDK({
  metricReader: new PrometheusExporter({ port: 9464 }),
});
sdk.start();
```

Or push OTLP to a Collector or to Prometheus 3, which can receive OTLP directly when started with `--web.enable-otlp-receiver`.

## 172: How does Prometheus 3 handle OpenTelemetry metric names?

Prometheus 3 supports UTF-8 metric and label names, so names like `http.server.request.duration` can be stored as-is instead of being converted to underscores. By default, many setups still translate to the classic style (`http_server_request_duration_seconds`) for compatibility. In PromQL, UTF-8 names are quoted: `{"http.server.request.duration"}`.

## 173: How do you choose histogram bucket boundaries?

Pick boundaries around your SLO thresholds and typical latencies, like `[0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]` seconds for HTTP. Make sure there's a boundary at the SLO target (like 0.3s) so you can count "good" requests exactly. Native or exponential histograms avoid this choice.

## 174: How do you configure histogram buckets in OpenTelemetry JS?

Use a view in the meter provider:

```js
import { NodeSDK } from "@opentelemetry/sdk-node";
import { AggregationType } from "@opentelemetry/sdk-metrics";

const sdk = new NodeSDK({
  views: [
    {
      instrumentName: "http.server.request.duration",
      aggregation: {
        type: AggregationType.EXPLICIT_BUCKET_HISTOGRAM,
        options: { boundaries: [0.05, 0.1, 0.3, 0.5, 1, 2.5, 5] },
      },
    },
  ],
});
```

Views can also rename metrics, drop attributes or drop instruments entirely. The exact view config shape changed in SDK 2.x, so check the docs for your version.

## 175: How do you calculate p99 latency per route in PromQL?

```promql
histogram_quantile(0.99,
  sum by (le, http_route) (
    rate(http_server_request_duration_seconds_bucket{job="api"}[5m])
  )
)
```

Always keep `le` in the `by` clause, and aggregate rates, not raw counters.

## 176: How do you calculate an error ratio in PromQL?

```promql
sum(rate(http_server_request_duration_seconds_count{job="api", http_response_status_code=~"5.."}[5m]))
/
sum(rate(http_server_request_duration_seconds_count{job="api"}[5m]))
```

The histogram's `_count` series gives request counts, so you don't need a separate counter.

## 177: What are common PromQL mistakes?

- Using `rate()` on a gauge, or not using it on a counter.
- `sum(rate(x[5m]))` vs `rate(sum(x)[5m])`: always rate first, then sum.
- Averaging percentiles across instances.
- Range windows smaller than about 4 scrape intervals.
- Forgetting `le` when aggregating histogram buckets.
- Matching labels that don't exist, which silently returns nothing.

## 178: What do the without and by clauses do in PromQL aggregations?

`sum by (route) (...)` keeps only the `route` label and sums over everything else. `sum without (instance, pod) (...)` drops those labels and keeps the rest. `without` is handy when you want to keep all labels except a few.

## 179: How does vector matching work in PromQL?

When you divide or compare two vectors, Prometheus matches series with the same labels. If label sets differ, use `on(...)` or `ignoring(...)`, and `group_left` / `group_right` for one-to-many matches.

```promql
sum by (job) (rate(errors_total[5m]))
/ on(job)
sum by (job) (rate(requests_total[5m]))
```

## 180: What is the absent() function used for?

`absent(x)` returns 1 when the series `x` doesn't exist. It's used to alert when a metric disappears, for example because a service stopped reporting or a scrape config broke.

```promql
absent(up{job="payments"})
```

## 181: How do you detect a counter reset or a restarting service in PromQL?

Use `resets()` for counters, or `changes(process_start_time_seconds[1h])` to count restarts. In Kubernetes, `kube_pod_container_status_restarts_total` from kube-state-metrics works too.

## 182: What is kube-state-metrics?

kube-state-metrics listens to the Kubernetes API and exposes metrics about object state: Deployment replicas, Pod phases, container restarts, resource requests, HPA status and more. It complements cAdvisor (container resource usage) and node_exporter (host metrics).

## 183: What is cAdvisor?

cAdvisor collects resource usage per container: CPU, memory, network and filesystem. It's built into the kubelet, and Prometheus scrapes it to get metrics like `container_cpu_usage_seconds_total` and `container_memory_working_set_bytes`.

## 184: How do you apply the USE method to a Kubernetes node?

- **Utilization**: CPU used / allocatable, memory working set / allocatable, disk and network usage.
- **Saturation**: CPU throttling, load average vs cores, memory pressure and evictions, disk I/O wait, Pods pending.
- **Errors**: node conditions, disk errors, network drops, OOM kills.

Sources are node_exporter, cAdvisor and kube-state-metrics.

## 185: How do you apply the USE method to a database connection pool?

- **Utilization**: connections in use / pool size.
- **Saturation**: requests waiting for a connection, and wait time.
- **Errors**: connection timeouts and failed acquisitions.

A full pool with a growing wait queue often explains API latency spikes even when the database itself looks fine.

## 186: How do you apply the RED method to a queue consumer?

- **Rate**: messages processed per second.
- **Errors**: messages failed or sent to a dead-letter queue per second.
- **Duration**: time to process each message.

Add queue depth and message age as saturation signals, which come from the USE side.

## 187: What is a good Grafana dashboard layout for a service?

Top row: SLO status and error budget. Then RED: request rate, error rate, latency percentiles (or a heatmap), split by route. Then saturation and resources: CPU, memory, event loop lag, pool usage. Then dependencies: downstream call latency and errors. Add deploy annotations and links to logs and traces.

## 188: How do you avoid misleading charts in Grafana?

Set correct units (seconds vs milliseconds, bytes), start y-axes at zero for rates, use the right aggregation, show percentiles not averages for latency, label legends clearly, and use `$__rate_interval` in rate queries so ranges match the zoom level.

## 189: What is $__rate_interval in Grafana?

It's a built-in variable that picks a good range for `rate()` based on the dashboard time range, step and scrape interval. It avoids empty or jumpy graphs when you zoom in or out.

```promql
sum(rate(http_requests_total[$__rate_interval]))
```

## 190: How do you manage Grafana dashboards as code?

Options: export JSON and store it in Git with provisioning from files, use the Grafana Terraform provider, generate dashboards with Grafonnet (Jsonnet) or the Grafana Foundation SDK (TypeScript, Go, Python), or use Grafana 12's Git Sync feature. This gives review and history for dashboards.

## 191: What is Grafana's correlation between logs, metrics and traces?

You set data source links so Grafana knows how to move between signals: Loki's derived fields turn a `trace_id` in a log into a link to Tempo, Tempo's "trace to logs" and "trace to metrics" open related queries, and exemplars on Prometheus charts link to traces. This lets you move from a spike to a trace to its logs in a few clicks.

## 192: How do you write good alert rules?

Alert on SLO burn or user-facing symptoms, require the condition to last (`for: 5m`), include labels for routing (team, severity) and annotations with summary, description, dashboard and runbook links. Avoid alerts that fire on every single failure or on causes that don't hurt users.

## 193: How do you route alerts to the right team in Alertmanager?

```yaml
route:
  receiver: default
  group_by: [alertname, service]
  routes:
    - matchers: [team="payments", severity="page"]
      receiver: payments-pagerduty
    - matchers: [team="payments"]
      receiver: payments-slack
receivers:
  - name: default
    slack_configs:
      - channel: "#alerts"
  - name: payments-pagerduty
    pagerduty_configs:
      - routing_key: <secret>
  - name: payments-slack
    slack_configs:
      - channel: "#payments-alerts"
```

Put a `team` label on every alert rule so routing works.

## 194: What is alert grouping and inhibition?

Grouping bundles related alerts into one notification, like all Pods of one service failing. Inhibition mutes some alerts when another is firing, like muting "service down" alerts when the whole cluster is unreachable. Both cut noise during big incidents.

## 195: How do you test alert rules?

Use `promtool test rules` with unit test files that feed fake series and check which alerts fire:

```yaml
rule_files: [alerts.yml]
tests:
  - interval: 1m
    input_series:
      - series: 'http_requests_total{job="api",status="500"}'
        values: "0+10x20"
      - series: 'http_requests_total{job="api",status="200"}'
        values: "0+10x20"
    alert_rule_test:
      - eval_time: 15m
        alertname: HighErrorRate
        exp_alerts:
          - exp_labels: { severity: page, job: api }
```

Run it in CI with `promtool check rules` too.

## 196: How do you define an SLO with Prometheus?

Define good and total events, then compute the ratio over the window.

```promql
# availability SLI over 30 days
sum(rate(http_server_request_duration_seconds_count{job="api", http_response_status_code!~"5.."}[30d]))
/
sum(rate(http_server_request_duration_seconds_count{job="api"}[30d]))
```

Use recording rules for shorter windows and tools like Sloth, Pyrra or Grafana SLO to generate the rules and dashboards.

## 197: How do you define a latency SLI with a histogram?

Count requests faster than the threshold using the bucket at that boundary:

```promql
sum(rate(http_server_request_duration_seconds_bucket{job="api", le="0.3"}[5m]))
/
sum(rate(http_server_request_duration_seconds_count{job="api"}[5m]))
```

This needs a bucket boundary exactly at 0.3 seconds.

## 198: What is the difference between head sampling and tail sampling?

Head sampling decides at the start of a trace, usually randomly by trace ID, and passes the decision to downstream services in the `traceparent` flags. It's cheap but can drop interesting traces. Tail sampling decides after the whole trace is collected, in the Collector, so it can keep all errors and slow traces. It needs more memory and routing.

## 199: How do you configure head sampling in OpenTelemetry Node.js?

Use environment variables:

```bash
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

`parentbased` means: if the incoming request has a sampled parent, follow it; otherwise sample 10% of new traces. This keeps traces complete across services.

## 200: How do you configure tail sampling in the OpenTelemetry Collector?

```yaml
processors:
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow
        type: latency
        latency: { threshold_ms: 1000 }
      - name: some-of-the-rest
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }
```

A trace is kept if any policy matches. All spans of a trace must reach the same Collector instance.

## 201: What does a basic OpenTelemetry Collector config look like?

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
  batch: {}

exporters:
  otlphttp/tempo:
    endpoint: http://tempo:4318
  prometheusremotewrite:
    endpoint: http://mimir:9009/api/v1/push

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlphttp/tempo]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [prometheusremotewrite]
```

## 202: Why put memory_limiter first and batch last in Collector pipelines?

`memory_limiter` should run first so it can refuse data before it uses memory when the Collector is under pressure. `batch` groups data into bigger requests for efficient export, so it usually comes after filtering and enrichment. Order matters because processors run in sequence.

## 203: What are Collector distributions like core and contrib?

The core distribution has a small set of stable components. Contrib has hundreds of receivers, processors and exporters from the community and vendors. There's also a Kubernetes distribution. You can build your own minimal distribution with the OpenTelemetry Collector Builder (`ocb`) to include only what you need.

## 204: What is the k8sattributes processor?

It adds Kubernetes metadata to telemetry, like namespace, Pod name, Deployment, node and labels, by matching the sender's IP or Pod UID. This makes it easy to filter traces and logs by Kubernetes objects without app changes.

## 205: How do you deploy the OpenTelemetry Collector in Kubernetes?

Common pattern: an agent DaemonSet on each node that receives OTLP from local Pods, collects node and container logs, and adds Kubernetes metadata; plus a gateway Deployment that does heavier work like tail sampling and exports to backends. The OpenTelemetry Operator manages Collectors with a custom resource and can also inject auto-instrumentation into Pods.

## 206: What is the OpenTelemetry Operator's auto-instrumentation injection?

You create an `Instrumentation` resource, then add an annotation to a Pod or namespace:

```yaml
metadata:
  annotations:
    instrumentation.opentelemetry.io/inject-nodejs: "true"
```

The operator adds an init container that copies the Node.js auto-instrumentation and sets `NODE_OPTIONS` so it loads at startup. No code or image changes are needed.

## 207: How do you collect container logs with the OpenTelemetry Collector?

Use the `filelog` receiver to read `/var/log/pods/*/*/*.log` on each node, with the container parser to handle the runtime format, then `k8sattributes` for metadata, and export to Loki, Elasticsearch or another OTLP backend. Loki 3 accepts OTLP logs natively.

## 208: How do you send logs from Node.js through the OpenTelemetry Logs SDK?

Set up a logger provider in the SDK and let the Pino or Winston instrumentation bridge logs into it:

```js
import { NodeSDK } from "@opentelemetry/sdk-node";
import { OTLPLogExporter } from "@opentelemetry/exporter-logs-otlp-http";
import { BatchLogRecordProcessor } from "@opentelemetry/sdk-logs";
import { PinoInstrumentation } from "@opentelemetry/instrumentation-pino";

const sdk = new NodeSDK({
  logRecordProcessors: [new BatchLogRecordProcessor(new OTLPLogExporter())],
  instrumentations: [new PinoInstrumentation()],
});
sdk.start();
```

Logs then go out as OTLP with trace IDs attached. Many teams still prefer stdout plus a node agent, which survives app crashes better.

## 209: What are the pros and cons of sending logs via OTLP vs stdout?

OTLP from the app: rich structure, trace context and resource attributes without parsing, but logs can be lost if the app crashes before export, and you add network work in the app. Stdout plus agent: simple and robust, captures everything including crashes, but needs parsing and metadata enrichment. Many setups use stdout JSON with trace IDs injected, which gets most of both.

## 210: How do you trace calls to an external HTTP API from Node.js?

Auto-instrumentation creates client spans for `http`, `https` and `undici` (which powers global `fetch`) and injects `traceparent` headers. Make sure `@opentelemetry/instrumentation-undici` is enabled so `fetch` calls show up. For third parties, you may want to stop sending trace headers to avoid leaking IDs.

## 211: How do you trace database queries in Node.js?

Instrumentations exist for `pg`, `mysql2`, `mongodb`, `ioredis`, `redis` and Prisma (via its own OTel package). They create client spans with attributes like `db.system.name`, `db.namespace` and a sanitized `db.query.text`. Check that query parameters aren't recorded if they can contain personal data.

## 212: How do you trace across a message queue like SQS or Kafka?

The producer injects context into message attributes or headers, and the consumer extracts it and starts a span linked to or parented by the producer span. The AWS SDK and `kafkajs` instrumentations do this. Manually:

```js
import { context, propagation, trace } from "@opentelemetry/api";

const headers = {};
propagation.inject(context.active(), headers);
await producer.send({ topic: "orders", messages: [{ value, headers }] });

// consumer
const parentCtx = propagation.extract(context.active(), message.headers);
context.with(parentCtx, () =>
  tracer.startActiveSpan("process order", (span) => {
    handle(message);
    span.end();
  }),
);
```

## 213: What are span links and when do you use them?

A link connects a span to other spans that are related but not its parent, possibly in other traces. Use them for batch processing (one span processing 100 messages links to 100 producer spans) or when a new trace starts from an async trigger but should point back to the cause.

## 214: How do you add business attributes to the active span?

```js
import { trace } from "@opentelemetry/api";

app.post("/checkout", async (req, res) => {
  const span = trace.getActiveSpan();
  span?.setAttributes({
    "app.cart.items": req.body.items.length,
    "app.customer.tier": req.user.tier,
  });
  // ...
});
```

Business attributes make traces much more useful for debugging ("is it only premium customers?").

## 215: What naming conventions should you follow for custom attributes?

Use dot-separated, lowercase names with a namespace for your company or app, like `app.cart.items` or `acme.tenant.id`. Don't invent names that clash with official semantic conventions; use the official ones when they exist (`user.id`, `http.route`). Keep units in the name or metadata (`_ms`, `_bytes`).

## 216: How do you name spans well?

Span names should be low-cardinality and describe the operation: `GET /orders/:id`, `SELECT orders`, `chargeCard`. Don't put IDs or full URLs in the name; put them in attributes. High-cardinality span names break grouping and span metrics.

## 217: What is a span processor?

A span processor hooks into span start and end in the SDK. `BatchSpanProcessor` buffers ended spans and exports them in batches (use it in production). `SimpleSpanProcessor` exports each span right away (good for tests and debugging). You can write custom ones to add attributes or filter spans.

## 218: Why should you use BatchSpanProcessor in production?

Exporting each span immediately adds network calls and latency to every request. Batching reduces overhead a lot. You can tune queue size, batch size and delay with `OTEL_BSP_*` env vars. Remember to flush on shutdown so the last batch isn't lost.

## 219: How do you make sure telemetry is flushed on shutdown?

Call `sdk.shutdown()` (or `forceFlush()` on providers) in your SIGTERM handler before exiting, and give it time within the container grace period. In serverless, you must flush before the function returns, since the environment can freeze right after.

## 220: What OpenTelemetry environment variables should you know?

- `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES`
- `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_EXPORTER_OTLP_HEADERS`
- `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER`
- `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG`
- `OTEL_PROPAGATORS`
- `OTEL_LOG_LEVEL` for SDK debug logs

There's also a newer declarative YAML config file format (`OTEL_CONFIG_FILE`) being adopted by SDKs.

## 221: How do you debug when traces don't show up?

Set `OTEL_LOG_LEVEL=debug` to see SDK logs, try the console exporter (`OTEL_TRACES_EXPORTER=console`) to check spans are created, check the endpoint URL and protocol (4317 gRPC vs 4318 HTTP), check the SDK loads before the app, check sampling isn't 0, and check Collector logs and its `debug` exporter.

## 222: What is the debug exporter in the Collector?

It prints received telemetry to the Collector's own logs, with `verbosity: detailed` showing full spans, metrics and logs. It's very useful to confirm data reaches the Collector and see its shape. It replaced the old `logging` exporter.

## 223: What is resource detection?

Resource detectors find attributes about the environment automatically: host name, OS, process, container ID, cloud provider, region, Kubernetes Pod. In Node.js, `@opentelemetry/resource-detector-*` packages and the Collector's `resourcedetection` processor do it.

## 224: How do you add version and environment to all telemetry?

Set resource attributes: `service.version` and `deployment.environment.name`. In CI, inject the version (Git SHA or SemVer) as an env var.

```bash
OTEL_RESOURCE_ATTRIBUTES=service.version=$GIT_SHA,deployment.environment.name=prod
```

Then you can compare errors and latency by version during a rollout.

## 225: How do you instrument a Next.js app with OpenTelemetry?

Next.js has an `instrumentation.ts` file with a `register()` function that runs at server startup. The `@vercel/otel` package gives a simple setup, or you can use the Node SDK directly for the Node.js runtime. Next.js creates spans for routes, rendering and fetches out of the box once tracing is enabled.

```ts
// instrumentation.ts
import { registerOTel } from "@vercel/otel";
export function register() {
  registerOTel({ serviceName: "web" });
}
```

## 226: How do you instrument a browser app?

Use the OpenTelemetry browser packages (web SDK with document-load, fetch and user-interaction instrumentations), or a RUM tool like Grafana Faro, which builds on OTel. Send data to a Collector endpoint with CORS enabled. Propagate `traceparent` to your own APIs so front-end and back-end spans join one trace.

## 227: How do you avoid leaking trace headers to third-party APIs from the browser?

Configure fetch and XHR instrumentations with `propagateTraceHeaderCorsUrls` listing only your own API domains. Otherwise third parties get your trace headers, and some will reject requests with unknown headers because of CORS preflight rules.

## 228: How do you monitor Node.js runtime health?

Track event loop delay, event loop utilization, heap used vs limit, GC pause time, active handles, RSS memory, CPU and open file descriptors. `prom-client` default metrics or `@opentelemetry/instrumentation-runtime-node` expose most of them. Event loop delay is the most important Node-specific signal.

## 229: What is event loop utilization (ELU)?

ELU is the share of time the event loop is busy vs idle, from `performance.eventLoopUtilization()`. It's a better saturation signal for Node.js than CPU, because a process can be at 100% ELU (fully busy) even when overall machine CPU is low. Some teams scale on ELU.

## 230: How do you measure event loop delay in Node.js?

```js
import { monitorEventLoopDelay } from "node:perf_hooks";

const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();

setInterval(() => {
  logger.info(
    {
      p50ms: h.percentile(50) / 1e6,
      p99ms: h.percentile(99) / 1e6,
    },
    "event loop delay",
  );
  h.reset();
}, 10_000);
```

Values are in nanoseconds. In practice you'd export these as metrics, not logs.

## 231: How do you use logs to find the cause of an error spike?

Filter by service, time range and `level=error`, then group by error type or message to see the top errors. Compare with the period before the spike. Check if errors cluster on one host, version, route or customer. Then open a trace ID from one error log to see the full request.

## 232: How do you write a LogQL query to count errors per service?

```logql
sum by (service_name) (
  count_over_time({env="prod"} | json | level="error" [5m])
)
```

Use `json` or `logfmt` parsers to extract fields, and keep label selectors narrow for speed.

## 233: Why should Loki labels be low cardinality?

Each unique label set is a separate stream with its own chunks and index entries. High-cardinality labels like `user_id` or `request_id` create millions of tiny streams, which makes ingestion and queries slow and expensive. Keep labels like `namespace`, `app`, `env` and put the rest in the log line or structured metadata.

## 234: What is structured metadata in Loki?

Structured metadata (Loki 3) lets you attach key-value pairs like `trace_id` or `pod` to log lines without making them index labels. You can still filter on them in queries. It's the right place for high-cardinality fields that you want to query sometimes.

## 235: How do you search traces effectively in Tempo?

Use TraceQL to filter by resource and span attributes, status and duration, and use structural operators to find relationships, like a slow DB span under a specific endpoint:

```traceql
{ span.http.route = "/checkout" } >> { span.db.system.name = "postgresql" && duration > 500ms }
```

Tempo's search also supports aggregations like `| count() > 3`.

## 236: What are span metrics and service graphs?

They are metrics generated from traces: request rate, errors and duration per service and operation (span metrics), and calls between services (service graph). The Collector's `spanmetrics` and `servicegraph` connectors, or Tempo's metrics generator, produce them. They give RED metrics for every traced service with no extra code, but they need unsampled data or careful handling with sampling.

## 237: What is a connector in the OpenTelemetry Collector?

A connector links two pipelines: it acts as an exporter in one and a receiver in another. For example, the `spanmetrics` connector reads traces and outputs metrics into a metrics pipeline. `routing` and `count` connectors are other examples.

## 238: How do you reduce trace volume without losing important data?

Use parent-based head sampling at a modest rate, tail sampling to keep all errors and slow traces, drop noisy spans (health checks, `fs`), limit attributes, and generate span metrics before sampling so RED metrics stay accurate. Review the top span producers regularly.

## 239: How do you handle health check noise in telemetry?

Exclude health check routes from tracing (`ignoreIncomingRequestHook`), don't log each probe request, and filter them in the Collector with the `filter` processor. Probes run every few seconds per Pod and can make up a big share of data otherwise.

## 240: How do you filter data in the Collector?

Use the `filter` processor with OTTL conditions:

```yaml
processors:
  filter/drop-health:
    error_mode: ignore
    traces:
      span:
        - 'attributes["url.path"] == "/healthz"'
    logs:
      log_record:
        - "severity_number < SEVERITY_NUMBER_INFO"
```

Matching items are dropped.

## 241: What is OTTL?

OTTL (OpenTelemetry Transformation Language) is a small language used in Collector processors like `filter` and `transform` to select and change telemetry. You can rename attributes, redact values, set fields or drop data.

```yaml
processors:
  transform:
    trace_statements:
      - context: span
        statements:
          - replace_pattern(attributes["url.full"], "token=[^&]+", "token=***")
```

## 242: How do you redact personal data in telemetry centrally?

Use Collector processors: `transform` with OTTL to hash or mask values, `attributes` processor to delete keys, and `redaction` processor to allow only listed attributes or block patterns like card numbers. Central redaction catches mistakes from many services, but you should also avoid collecting such data in code.

## 243: How do you monitor the OpenTelemetry Collector itself?

The Collector exposes its own metrics (received, refused, dropped and exported items per component, queue sizes, memory) on an internal telemetry endpoint. Alert on refused or dropped data, export failures and a growing queue. It also has `health_check`, `pprof` and `zpages` extensions.

## 244: How do you make the Collector resilient to backend outages?

Turn on the exporter sending queue and retry with backoff, and use a persistent queue (`file_storage` extension) so data survives a Collector restart. Size queues based on how long an outage you want to survive. Use `memory_limiter` to avoid crashes, and run several replicas behind a load balancer.

## 245: How do you scale the Collector?

Stateless pipelines scale horizontally behind a load balancer (OTLP over gRPC needs L7 balancing or client-side balancing since connections are long-lived). For tail sampling or span metrics, use the `loadbalancing` exporter in a first tier to route by trace ID or service to a second tier. Use the HPA on CPU and memory.

## 246: What does a Prometheus scrape config with Kubernetes service discovery look like?

```yaml
scrape_configs:
  - job_name: pods
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: "true"
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
```

With the Prometheus Operator, you'd use `PodMonitor` or `ServiceMonitor` instead.

## 247: What is the difference between relabel_configs and metric_relabel_configs?

`relabel_configs` runs before scraping, on target labels, to decide which targets to scrape and how to label them. `metric_relabel_configs` runs after scraping, on each sample, to drop or rename metrics and labels before storage. Use the second to drop expensive metrics you don't need.

## 248: How do you drop an expensive metric at scrape time?

```yaml
metric_relabel_configs:
  - source_labels: [__name__]
    regex: "http_request_duration_seconds_bucket"
    action: drop
  - regex: "pod_template_hash"
    action: labeldrop
```

This removes a high-volume series and a useless label before they're stored.

## 249: How do you find which metrics use the most series?

Check the Prometheus TSDB status page (`/tsdb-status`) for top metric names and labels by series count, or query:

```promql
topk(10, count by (__name__) ({__name__=~".+"}))
```

That query is heavy, so run it carefully. Grafana Cloud and Mimir have cardinality management pages too.

## 250: How do you monitor Prometheus itself?

Watch `prometheus_tsdb_head_series`, ingestion rate, scrape duration and failures (`up`, `scrape_duration_seconds`), rule evaluation duration and failures, WAL and disk usage, remote write lag and dropped samples, and memory. Run a second Prometheus or a meta-monitoring setup so you know if the main one dies.

## 251: How do you run Prometheus with high availability?

Run two identical Prometheus servers scraping the same targets. Alertmanager de-duplicates alerts from both. For queries, use Thanos Query or a remote store like Mimir that de-duplicates the two series by an external `replica` label. Alertmanager itself runs as a cluster of 2-3 instances.

## 252: What is the Prometheus Agent mode?

Agent mode runs Prometheus without local querying or alerting: it only scrapes and remote-writes to a central store. It uses less memory and disk and is good for edge clusters. Grafana Alloy and the OTel Collector can do the same job.

## 253: How long should Prometheus keep data locally?

Local retention is often 15 days to a few weeks, limited by disk. For longer history, use remote storage (Thanos, Mimir, VictoriaMetrics) with downsampling. Keeping local retention short keeps the server fast and easy to replace.

## 254: How do you alert when a Kubernetes Pod keeps restarting?

```yaml
- alert: PodCrashLooping
  expr: increase(kube_pod_container_status_restarts_total[15m]) > 3
  for: 5m
  labels:
    severity: ticket
  annotations:
    summary: "{{ $labels.namespace }}/{{ $labels.pod }} restarted more than 3 times in 15m"
```

The `kube-prometheus-stack` chart already includes rules like this.

## 255: How do you monitor a Postgres database?

Use `postgres_exporter` or the cloud provider's metrics, and track connections vs max, transactions per second, slow queries (`pg_stat_statements`), cache hit ratio, replication lag, locks and deadlocks, table bloat and disk usage. Trace queries from the app side to tie slow queries to endpoints.

## 256: How do you monitor Redis?

Track memory usage vs maxmemory, evictions, hit ratio (`keyspace_hits` / total lookups), connected and blocked clients, commands per second, latency, replication status and slow log entries. `redis_exporter` exposes these for Prometheus. App-side spans show which calls are slow.

## 257: How do you monitor a queue like SQS or RabbitMQ?

Watch queue depth (visible messages), age of the oldest message, publish and consume rates, consumer count, errors and dead-letter queue size. Oldest message age is often the best alert signal because it tells you how delayed work is.

## 258: How do you monitor background jobs and cron jobs?

Emit metrics for each run: start, success or failure, duration, and items processed. Alert if a job hasn't succeeded in its expected window (using a "last success timestamp" gauge), not just when it fails. Heartbeat services like Healthchecks.io or Cronitor also work.

```promql
time() - job_last_success_timestamp_seconds{job="nightly-report"} > 26 * 3600
```

## 259: How do you monitor external dependencies?

Instrument outgoing calls with client spans and metrics per dependency (rate, errors, latency, timeouts), add synthetic checks for critical third parties, and follow their status pages. Alert on your own experience of the dependency, because their status page may lag.

## 260: How do you set up synthetic checks with Prometheus?

Use `blackbox_exporter` to probe HTTP, TCP, DNS or ICMP endpoints and get `probe_success`, `probe_duration_seconds` and TLS expiry metrics.

```yaml
- job_name: blackbox-http
  metrics_path: /probe
  params:
    module: [http_2xx]
  static_configs:
    - targets: [https://shop.example.com/healthz]
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox-exporter:9115
```

## 261: How do you alert on TLS certificate expiry?

With blackbox_exporter:

```promql
probe_ssl_earliest_cert_expiry - time() < 14 * 86400
```

This fires when a certificate expires in less than 14 days. cert-manager also exposes expiry metrics.

## 262: How do you monitor front-end performance in production?

Collect Core Web Vitals (LCP, INP, CLS) from real users with the `web-vitals` library or a RUM tool, plus JS errors and failed requests. Segment by page, device, country and release. Track the 75th percentile, which is what Google uses for Web Vitals.

## 263: How do you send Web Vitals from the browser to your backend?

```js
import { onLCP, onINP, onCLS } from "web-vitals";

function send(metric) {
  const body = JSON.stringify({
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    page: location.pathname,
  });
  navigator.sendBeacon("/rum", body);
}

onLCP(send);
onINP(send);
onCLS(send);
```

`sendBeacon` delivers data even when the page is closing.

## 264: How do you connect front-end errors to back-end traces?

Propagate `traceparent` from the browser to your API so the back-end trace starts with the browser's trace ID, and attach the trace ID to front-end error reports. Then a Sentry or Faro error links to the full back-end trace. Make sure CORS allows the `traceparent` header.

## 265: How do you use observability during a deploy?

Watch RED metrics and errors split by `service.version`, compare the new version with the old one, check logs for new error types, and set up automated canary analysis that rolls back on regressions. Add a deploy annotation so later investigations see the change.

## 266: What is a "golden signals" dashboard for a team's services?

One row per service with rate, error ratio, p95 latency and saturation (CPU or event loop), using the same layout for every service. It lets on-call quickly spot which service is unhealthy. Templated dashboards with a `service` variable keep them consistent.

## 267: How do you choose between RED and USE for a Node.js worker that reads from a queue and writes to a database?

Use both, for different layers. RED for the worker's work: messages processed per second, failures, processing duration. USE for its resources: event loop utilization and delay, memory, database pool usage and waiting, and queue depth as saturation. RED tells you "jobs are slow"; USE tells you "because the DB pool is full".

## 268: Why isn't CPU utilization a good alert for a web service?

High CPU doesn't always hurt users, and low CPU doesn't mean users are fine (a service can be blocked on I/O or a lock). Users feel latency and errors, so alert on those. Use CPU as a capacity planning and debugging signal.

## 269: How do you handle metrics for short-lived containers or jobs?

Short-lived things may die before being scraped. Options: push metrics via OTLP to a Collector that aggregates them, use the Pushgateway for batch jobs, or record results in a durable place (like a "last success" timestamp). For Kubernetes Jobs, kube-state-metrics gives job status.

## 270: What is delta vs cumulative temporality?

Cumulative metrics report totals since start (Prometheus counters). Delta metrics report the change since the last export. OpenTelemetry supports both; Prometheus expects cumulative, while some vendors (like Datadog) prefer delta. Set `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE` to match your backend.

## 271: How do you measure user-facing latency vs server latency?

Server latency is measured inside the service from request received to response sent. User latency includes network, TLS, CDN, load balancer queues and browser rendering. Measure at multiple points: RUM in the browser, load balancer metrics and server spans. Large gaps point to network or queueing problems.

## 272: How do you find slow endpoints quickly?

Sort by p95 or p99 latency per route over a recent window, weighted by traffic (a slow endpoint called once a day matters less). Then look at exemplars or trace search for slow requests on the top routes, and check which child spans take the time.

## 273: How do you debug a latency spike with traces?

Search traces in the spike window with high duration, compare them to normal traces of the same route, and look for the span that grew: a slow query, a retry, a new external call, a lock wait. Check attributes on slow ones (region, customer, version) for patterns. Then confirm with metrics that the pattern explains the spike.

## 274: How do you measure the cost of observability per team?

Tag telemetry with team or service (resource attributes), and use backend usage reports (series count, log GB, spans ingested) grouped by those tags. Collector metrics can count items per service. Show the numbers to teams monthly with the top contributors.

## 275: What is the difference between sampling logs and sampling traces?

Trace sampling keeps or drops whole traces consistently across services. Log sampling drops individual lines, often by level or pattern (keep all errors, 1% of debug). If you sample logs, try to sample by trace ID too, so the logs you keep match the traces you keep.

## 276: How do you handle multi-tenant telemetry?

Add a tenant attribute to traces and logs (not as a metric label if there are many tenants), use backend multi-tenancy (Mimir, Loki and Tempo use an `X-Scope-OrgID` header) to separate data per team or customer, set limits per tenant, and control access in Grafana with teams and folders.

## 277: How do you give developers access to production logs safely?

Use a central log tool with SSO and role-based access, redact secrets and personal data before storage, restrict sensitive log streams (like audit or payment logs) to small groups, and log who searched what. This is much safer than giving people SSH access to servers.

## 278: How do you correlate a deploy with an incident automatically?

Send deploy events to Grafana annotations or your incident tool, include version labels on all telemetry, and alert rules can include the latest deploy in their notification. Some tools compare metrics before and after each deploy and flag regressions.

## 279: How do you monitor an API gateway or load balancer?

Track request rate, 4xx and 5xx counts (split between gateway-generated and backend-generated), latency at the gateway and backend, active connections, TLS handshake errors and rejected requests from rate limits. AWS ALB, for example, exposes `HTTPCode_ELB_5XX_Count` separately from `HTTPCode_Target_5XX_Count`.

## 280: What is the difference between 4xx and 5xx for alerting?

5xx errors usually mean your service failed, so they count against availability SLOs. 4xx errors usually mean client mistakes, but a sudden jump in 4xx (like 401s or 404s after a deploy) can also mean a bug. Track both, but page mostly on 5xx and SLO burn.

## 281: How do you monitor Kubernetes cluster health overall?

Use kube-state-metrics, node_exporter, cAdvisor, control plane metrics (API server latency and errors, etcd, scheduler) and events. The `kube-prometheus-stack` chart includes standard dashboards and alerts. Key signals: nodes not ready, Pods pending or crashlooping, API server errors, resource pressure, and persistent volume usage.

## 282: How do you capture Kubernetes events?

Kubernetes events (like `FailedScheduling`, `OOMKilled`, `BackOff`) only live about an hour in the API. Use the Collector's `k8sobjects` or `k8s_events` receiver, an event exporter, or Grafana Alloy to send them to your log backend so you can see them during and after incidents.

## 283: What should you include in a service's observability checklist before going live?

Structured logs with trace IDs, RED metrics with route templates, runtime metrics, tracing with propagation, a dashboard, SLOs and burn rate alerts, runbooks for each alert, synthetic checks for key flows, version and environment attributes, log redaction, and an owner in the service catalog.

## 284: How do you instrument a GraphQL API?

HTTP spans alone show only `POST /graphql`, which isn't useful. Use the GraphQL instrumentation to add spans for parse, validate and resolve, and name spans or add attributes with the operation name and type. Metrics should be per operation name. Watch out for resolver-level spans creating huge traces; sample or limit depth.

## 285: How do you track N+1 query problems with traces?

A trace for one request will show dozens of nearly identical database spans in a row. You can search for traces where one span has many child DB spans, or count DB spans per request as a metric. Tools like Sentry also detect N+1 patterns automatically.

## 286: What is the difference between distributed tracing and logging request IDs?

Request IDs in logs let you find all log lines for a request, but you don't get timing, parent-child structure or a waterfall view. Tracing gives structure and timing for every step and powers service maps and span metrics. Use both: put the trace ID in logs.

## 287: How do you trace a request that goes through a CDN or load balancer?

Many load balancers and CDNs add their own trace headers (like AWS ALB's `X-Amzn-Trace-Id`) or support W3C `traceparent`. Some (like Envoy, NGINX with the OTel module, Cloudflare) can create spans themselves. Otherwise, the trace starts at your first service and you rely on the load balancer's own logs and metrics.

## 288: How do you add tracing to NGINX or Envoy?

NGINX has an official OpenTelemetry module (`ngx_otel_module`) that creates spans and propagates context. Envoy has built-in OpenTelemetry tracing. Ingress controllers and service meshes like Istio expose settings to turn it on. This adds the proxy's time to traces.

## 289: How do you monitor a service mesh?

Meshes like Istio and Linkerd emit standard RED metrics for every service-to-service call from their proxies, plus mTLS status and traces if headers are propagated. Apps must still forward trace headers for full traces. Watch proxy resource usage and control plane health too.

## 290: How do you pick between Loki and Elasticsearch for logs?

Loki is cheaper and simpler: it indexes only labels and stores logs in object storage, but full-text searches scan more data. Elasticsearch/OpenSearch indexes full text, so searches are fast and flexible, but storage and operations cost more. Pick Loki for cost-effective Kubernetes logs with Grafana; pick Elasticsearch for heavy search and analytics needs.

## 291: How do you migrate from a vendor agent to OpenTelemetry?

Start with new services on OTel, run OTel and the vendor agent side by side for one service and compare data, point the OTel exporter or Collector at the same vendor (most accept OTLP), then switch services one by one. Map vendor-specific tags to semantic conventions and rebuild dashboards on the new names.

## 292: What is the OpenTelemetry Demo?

It's an official sample app made of many microservices in different languages (including Node.js), fully instrumented with OpenTelemetry and preloaded with Grafana, Jaeger, Prometheus and OpenSearch. It's a great way to learn and test observability tools with realistic traffic and built-in failure scenarios.

## 293: How do you test that your instrumentation works?

In unit or integration tests, use the in-memory span exporter to check spans and attributes:

```js
import {
  InMemorySpanExporter,
  SimpleSpanProcessor,
} from "@opentelemetry/sdk-trace-base";
import { NodeTracerProvider } from "@opentelemetry/sdk-trace-node";

const exporter = new InMemorySpanExporter();
const provider = new NodeTracerProvider({
  spanProcessors: [new SimpleSpanProcessor(exporter)],
});
provider.register();

await chargeOrder({ id: "o1" });
const spans = exporter.getFinishedSpans();
assert.equal(spans[0].name, "chargeOrder");
assert.equal(spans[0].attributes["order.id"], "o1");
```

## 294: How do you instrument a NestJS app?

Use the Node.js SDK with auto-instrumentations, which include `@opentelemetry/instrumentation-nestjs-core` for controller and handler spans. Load it with `--import` before Nest starts. For logs, use `nestjs-pino` so logs are JSON and get trace IDs.

## 295: How do you instrument Fastify?

Fastify uses Pino as its logger, so you get structured logs and request IDs out of the box. For tracing, use `@fastify/otel` (the Fastify team's OpenTelemetry instrumentation) registered with the SDK, or auto-instrumentations. Add `onRequest`/`onResponse` hooks if you need custom metrics.

## 296: What is Grafana Pyroscope?

Pyroscope is an open-source continuous profiling database from Grafana Labs. Apps send CPU and memory profiles using the Pyroscope SDK (there's a Node.js one) or through eBPF agents or Alloy, and you see flame graphs over time in Grafana. It can link profiles to traces for slow spans.

## 297: How do you profile a Node.js app with Pyroscope?

```js
import Pyroscope from "@pyroscope/nodejs";

Pyroscope.init({
  serverAddress: process.env.PYROSCOPE_URL,
  appName: "orders-api",
  tags: { env: "prod" },
});
Pyroscope.start();
```

It collects CPU (wall) and heap profiles continuously with low overhead.

## 298: What is Grafana Beyla or OpenTelemetry eBPF instrumentation?

Beyla is an eBPF-based tool that automatically creates RED metrics and basic traces for HTTP and gRPC services by watching network calls in the kernel, with no code changes. Grafana donated it to OpenTelemetry, where it continues as OpenTelemetry eBPF Instrumentation (OBI). It's useful for services you can't change, but SDK instrumentation gives more detail.

## 299: How do you document the telemetry a service produces?

List the custom metrics with names, types, units and labels, key span names and attributes, important log events, and dashboards and alerts that use them. OpenTelemetry Weaver lets you define this in a schema registry and generate code and docs from it. Good docs stop people from breaking dashboards by renaming things.

## 300: What is OpenTelemetry Weaver?

Weaver is an OpenTelemetry tool for managing semantic conventions as code. You define your own attributes and metrics in YAML, and Weaver checks them, generates documentation and typed constants for code, and can verify that real telemetry matches the schema. It's how the official semantic conventions are maintained.

# Advanced Questions (301-450)

## 301: How would you design an observability platform for 200 microservices?

Standardize instrumentation with OpenTelemetry SDKs through a shared internal package that sets resource attributes, propagators, sampling and log correlation. Run Collector agents per node and a gateway tier for tail sampling, redaction and routing. Store metrics in Mimir or a SaaS, logs in Loki or ClickHouse, traces in Tempo or similar, all in object storage. Give teams templated RED/USE dashboards, SLO tooling, cost reports per team, and guardrails like cardinality limits. Treat it as a product with docs and support.

## 302: How does OpenTelemetry context propagation work inside a Node.js process?

The OTel API keeps the "active context" (which holds the current span and baggage) in a context manager. In Node.js, `@opentelemetry/context-async-hooks` uses `AsyncLocalStorage`, so context follows async work like promises, timers and callbacks. `context.with(ctx, fn)` runs `fn` with `ctx` active, and `startActiveSpan` does this for you. Libraries that pool callbacks or use custom queues can lose context, which shows up as broken or orphaned spans.

## 303: Why do you sometimes see orphaned spans or broken traces in Node.js?

Common causes: the SDK loaded after the instrumented module, context lost through connection pools, custom promise libraries or event emitters, missing propagation in a proxy or queue that drops headers, different propagators between services (B3 vs W3C), or sampling decisions not honored downstream. Fix by loading OTel first, using `context.bind` for emitters, and checking headers at each hop.

## 304: How do you bind context to an EventEmitter or callback-based library?

```js
import { context } from "@opentelemetry/api";

const emitter = createLegacyEmitter();
context.bind(context.active(), emitter);

legacyLib.doWork(
  context.bind(context.active(), (err, result) => {
    // spans created here have the right parent
  }),
);
```

`context.bind` wraps the function or emitter so it runs with the given context.

## 305: How does the OpenTelemetry JS SDK 2.x differ from 1.x?

SDK 2.0 (2025) raised the minimum Node.js version and TypeScript target, removed many deprecated APIs, changed providers to take span processors in the constructor (no `addSpanProcessor`), replaced `new Resource()` with `resourceFromAttributes()`, and made other cleanups. Most auto-instrumentation setups work after updating packages, but custom SDK setup code often needs changes.

## 306: How do you design a sampling strategy for a high-traffic system?

Combine: parent-based head sampling at a rate you can afford (say 1-10%), always-sample rules for important routes or customers, tail sampling in the Collector to keep all errors and slow traces, and span metrics computed before sampling so RED numbers stay complete. Record the sampling rate on spans so backends can scale counts. Revisit as traffic and budget change.

## 307: What is consistent probability sampling?

It's an OpenTelemetry approach where the sampling decision is based on randomness in the trace ID (or a value in `tracestate`) so every service makes the same decision for the same trace, even with different sampling rates, and backends can calculate accurate counts. The W3C Trace Context Level 2 "random" flag and OTel's threshold encoding (`th` in `tracestate`) support it.

## 308: How do you scale tail sampling across many Collector instances?

Use two tiers. Tier one receives spans and uses the `loadbalancing` exporter with `routing_key: traceID` to send all spans of a trace to the same tier-two instance. Tier two runs the `tail_sampling` processor. Size `decision_wait` for your longest typical traces, and plan memory as `spans per second × decision_wait × average span size`. Changes in tier-two membership briefly split traces, so scale carefully.

## 309: What are the downsides of tail sampling?

Memory and CPU cost to buffer all spans, added latency before data shows up, traces split when Collector instances scale or restart, long-running traces that exceed `decision_wait`, and complex operations. Also, span-derived metrics must be computed before sampling. For many teams, head sampling plus error-focused rules is enough.

## 310: How do you keep RED metrics accurate when traces are sampled?

Generate metrics from all spans before sampling (Collector `spanmetrics` connector placed before the tail sampler), or collect metrics directly in the app with the metrics SDK, which isn't sampled. If you derive counts from sampled spans, multiply by the inverse sampling probability, which needs the sampling rate recorded on spans.

## 311: How does Prometheus store data internally?

Prometheus has a TSDB with an in-memory "head block" for the most recent ~2 hours, backed by a write-ahead log (WAL) for crash recovery. Every 2 hours the head is written to an immutable block on disk with compressed chunks (Gorilla-style delta-of-delta timestamps and XOR values) and an inverted index from labels to series. Blocks are compacted into larger ones over time and deleted after retention.

## 312: Why is high cardinality so expensive in Prometheus?

Each series has an in-memory entry in the head block with its labels, recent chunk and index entries, costing a few KB. Millions of series mean gigabytes of RAM, slower queries (more series to scan), bigger indexes, and slow compaction. Series churn (new series appearing often, like per-Pod labels with frequent deploys) adds cost even if the active count looks fine.

## 313: What is series churn and how do you reduce it?

Churn is the rate at which new series are created and old ones stop. Pod names, container IDs and version labels cause churn on every deploy or autoscaling event. Each new series costs memory until the head block is compacted. Reduce it by dropping unneeded per-instance labels, aggregating with recording rules, and avoiding labels that change often.

## 314: How do native histograms work and why are they better?

A native histogram stores a whole distribution in one series using exponential buckets set by a schema (resolution) factor, with sparse buckets so only non-empty ones cost space. You get high resolution for all ranges without picking boundaries, much lower series counts than classic histograms, and they can be merged across instances. PromQL functions like `histogram_quantile` and `histogram_fraction` work on them directly.

## 315: What is histogram_fraction and why is it useful for SLOs?

`histogram_fraction(lower, upper, h)` gives the share of observations between two values in a native histogram. For latency SLOs you can compute "share of requests under 300 ms" without needing a classic bucket boundary exactly at 300 ms:

```promql
histogram_fraction(0, 0.3,
  sum(rate(http_server_request_duration_seconds{job="api"}[5m])))
```

## 316: How accurate is histogram_quantile on classic histograms?

It assumes observations are spread evenly inside each bucket and interpolates linearly. If buckets are wide, the error can be large: with buckets at 0.5s and 1s, a p99 of "0.95s" might really be anywhere in that range. Values above the highest finite bucket return the bucket boundary. Pick buckets densely around the values you care about, or use native histograms.

## 317: Why can't you average percentiles across instances?

Percentiles aren't additive. If instance A has p99 = 100 ms with 1,000 requests and instance B has p99 = 2 s with 10 requests, the average (1.05 s) means nothing. Combine the underlying distributions first (sum histogram bucket rates), then compute the percentile once.

## 318: How does Prometheus handle staleness?

If a series disappears from a scrape (or the target fails), Prometheus writes a staleness marker so queries stop returning that series after it's gone, instead of repeating the last value for 5 minutes. Without a marker (like for remote data), the lookback delta (5 minutes by default) decides how long an old sample counts as current.

## 319: What changed in Prometheus 3.0?

Major points: a new web UI, UTF-8 metric and label names, a native OTLP receiver, Remote Write 2.0 (with metadata, exemplars and native histograms, and string interning for efficiency), native histograms moving toward stable, changes to range selectors being left-open, and removal of old flags and features. Later 3.x releases (3.5 and 3.13 are LTS) kept improving native histograms and OTLP support.

## 320: What is Remote Write 2.0?

It's a new version of the Prometheus remote write protocol. It sends metadata, exemplars, created timestamps and native histograms, and uses a symbol table so label strings are sent once per request instead of with every series. It cuts bandwidth and fixes long-standing gaps. Receivers negotiate which version to use.

## 321: How do you design recording rules for a large setup?

Use the naming convention `level:metric:operations` (for example `job:http_requests:rate5m`), precompute what dashboards and alerts use most, aggregate away high-cardinality labels, build SLO windows from shorter ones (5m, 30m, 1h, 6h), and keep rule groups small enough to finish well within the evaluation interval. Monitor rule evaluation duration and missed iterations.

## 322: How do you query metrics across many Prometheus servers?

Use a global query layer: Thanos Query (fans out to Prometheus sidecars and object storage), Mimir or Cortex (central storage via remote write), or VictoriaMetrics cluster. Each Prometheus adds external labels like `cluster` and `replica` so series stay unique and replicas can be de-duplicated. Federation is an older option suitable only for small aggregated sets.

## 323: How does Grafana Mimir scale writes and reads?

Distributors receive remote write and split series across ingesters using a hash ring with replication (usually 3). Ingesters keep recent data in memory and upload blocks to object storage. Queriers and query-frontends split, cache and parallelize queries; store-gateways serve old blocks from object storage; compactors merge blocks. Each part scales on its own. Newer Mimir versions add a Kafka-based ingest storage option to decouple reads and writes.

## 324: How do you enforce cardinality limits in a multi-tenant metrics system?

Set per-tenant limits on active series, series per metric, labels per series, label name and value length, and ingestion rate in Mimir, Cortex or VictoriaMetrics. Return clear errors to senders, alert tenants when they approach limits, and give them tools to see their top metrics. Combine with Collector-side filtering to drop or aggregate before data is sent.

## 325: How does Loki store and query logs at scale?

Logs are grouped into streams by label set. Ingesters batch lines into compressed chunks per stream and flush them to object storage; a small TSDB index maps labels to chunks. Queries first find streams by labels, then scan chunk contents in parallel across queriers, with query-frontends splitting by time and caching. Bloom filters (in newer versions) help skip chunks for needle-in-haystack searches.

## 326: How do you make Loki queries fast?

Use narrow label selectors (namespace, app, env) and short time ranges, put line filters (`|=`, `!=`, `|~`) before parsers, avoid parsing every line with `json` when a substring filter would do, and use recording rules for repeated metric queries. Set good query splitting and caching. Check query stats to see bytes scanned.

## 327: How does Tempo find traces without a full index?

Tempo stores traces in blocks in object storage using the Parquet columnar format. For trace ID lookups, it uses bloom filters to find which block holds a trace. For TraceQL search, it scans the Parquet columns it needs, in parallel, and can use dedicated columns for common attributes. This is cheaper than indexing every attribute, at the cost of heavier searches over long ranges.

## 328: How do you choose a trace backend for very high volume?

Look at ingest cost per span, query needs (only trace ID lookups vs rich search and aggregation), storage cost (object storage is cheapest), operational effort, and whether it supports TraceQL or SQL-like analytics. Tempo and Jaeger with object storage are cheap at scale; ClickHouse-based tools give strong analytics on high-cardinality data; SaaS tools save effort but charge per span or GB.

## 329: What are wide events and how do they compare to the three pillars?

A wide event is one record per unit of work with dozens or hundreds of fields. From wide events you can derive metrics (aggregate fields), logs (the event itself) and traces (if events carry trace and parent IDs). Proponents argue this beats separate pillars because you never lose detail by pre-aggregating. The cost is storage and query engines that can handle high-cardinality columns, like ClickHouse or Honeycomb.

## 330: What does "observability 2.0" mean?

It's a term used by some in the industry (notably Honeycomb) for moving from separate logs, metrics and traces stored in different tools toward one source of truth made of wide, structured events, with everything else derived from them. The idea is more context per event, fewer tools and lower confusion. Not everyone agrees on the term, but the trend toward unified, high-cardinality data is real.

## 331: How do you instrument a Node.js service to emit wide events?

Create one context object per request, add fields as the request goes, and log or emit it once at the end.

```js
app.use((req, res, next) => {
  const start = performance.now();
  req.event = { route: null, userId: req.user?.id, cacheHits: 0 };
  res.on("finish", () => {
    logger.info(
      {
        ...req.event,
        route: req.route?.path,
        method: req.method,
        status: res.statusCode,
        durationMs: Math.round(performance.now() - start),
        version: process.env.GIT_SHA,
      },
      "request",
    );
  });
  next();
});
```

Handlers add fields like `req.event.cacheHits++` or `req.event.plan = "pro"`. Adding the same fields as span attributes gives the same benefit in traces.

## 332: How do you control the cost of a large observability setup?

Measure first: volume and cost per signal, per team, per service. Then: drop unused metrics and labels, aggregate with recording rules, sample traces smartly, filter and sample logs at the Collector, shorten retention for low-value data, tier storage (hot vs archive), use object-storage-based backends, and set budgets and limits per team. Make cost visible so teams act on it.

## 333: How do you find unused metrics?

Compare stored metric names with the ones referenced in dashboards, alert rules and recording rules. Tools like `mimirtool analyze` (Grafana, Prometheus rules) or Grafana Cloud's Adaptive Metrics list metrics that nothing queries. Drop or aggregate them at the source or in relabeling.

## 334: What is Adaptive Metrics or adaptive telemetry?

It's a feature in some platforms (like Grafana Cloud) that analyzes which metrics and labels are actually queried and recommends aggregation rules to drop unused labels or series, cutting cost without breaking dashboards. Similar ideas exist for logs (Adaptive Logs) and traces. You can do a basic version yourself with usage analysis and relabeling.

## 335: How do you redesign alerting for a team drowning in alerts?

Inventory all alerts with fire counts and actions taken over the last month. Delete alerts that never led to action, move cause-based alerts to tickets or dashboards, add SLOs for key user journeys with multi-window burn rate pages, group and inhibit related alerts, require owners and runbooks for each page, and review weekly. Track pages per shift as a key metric.

## 336: How do you build multi-window, multi-burn-rate alerts for a 99.9% SLO?

Use recording rules for error ratios over 5m, 30m, 1h, 6h, 1d and 3d. Then:

```yaml
- alert: ApiSLOFastBurn
  expr: |
    (job:slo_errors:ratio_rate1h{job="api"} > 14.4 * 0.001
      and job:slo_errors:ratio_rate5m{job="api"} > 14.4 * 0.001)
    or
    (job:slo_errors:ratio_rate6h{job="api"} > 6 * 0.001
      and job:slo_errors:ratio_rate30m{job="api"} > 6 * 0.001)
  labels:
    severity: page
- alert: ApiSLOSlowBurn
  expr: |
    job:slo_errors:ratio_rate3d{job="api"} > 1 * 0.001
      and job:slo_errors:ratio_rate6h{job="api"} > 1 * 0.001
  labels:
    severity: ticket
```

The short window makes the alert stop soon after the problem ends.

## 337: Why does an SLO burn rate alert use two windows?

The long window (1h) makes sure enough budget has burned to matter, avoiding pages for brief blips. The short window (5m) makes sure the problem is still happening, so the alert resolves quickly after recovery instead of firing for an hour after a fix. Together they give good precision and fast reset.

## 338: How do you handle SLOs for low-traffic services?

With few requests, a couple of failures can blow the error ratio and cause noisy alerts. Options: use longer windows, add synthetic traffic so there's a steady base, group several low-traffic endpoints into one SLO, alert on absolute error counts with a minimum threshold, or use event-count-based conditions (for example at least 10 errors).

## 339: How do you define SLOs for user journeys rather than single services?

Pick key journeys (sign in, search, checkout), and measure success at the edge or from the client: the share of journeys that complete successfully and fast enough. This may combine several requests. RUM, synthetic checks or edge logs work as data sources. Service-level SLOs then support the journey SLO.

## 340: How do you choose between RED and USE when designing alerts?

Page on RED-based symptoms (errors and latency for request-driven services, ideally as SLOs), because that's what users feel. Use USE signals as early warnings and for diagnosis: saturation alerts that predict trouble (disk full in 4 hours, pool near exhaustion) can be tickets or low-urgency notifications. Resources that have no request semantics (disks, queues, batch hosts) get USE alerts directly.

## 341: Where do RED and USE fall short?

RED doesn't cover batch or streaming systems well (no request/response), and it can hide problems for specific users if aggregated too much. USE needs a clear notion of "resource" and saturation, which is fuzzy for things like locks or the event loop, and high utilization isn't always bad. Neither covers business correctness (wrong prices, missing emails); you need business metrics and checks for that.

## 342: How do you apply USE to software resources like locks, thread pools and the Node.js event loop?

- **Event loop**: utilization = ELU, saturation = event loop delay, errors = blocked request timeouts.
- **Thread pool (libuv)**: utilization = busy threads / pool size, saturation = queued tasks.
- **Locks / mutexes**: utilization = time held, saturation = waiters and wait time, errors = timeouts or deadlocks.

Brendan Gregg's original USE method explicitly covers software resources this way.

## 343: How do you detect libuv thread pool saturation in Node.js?

The libuv pool (default 4 threads) runs `fs`, `dns.lookup`, `crypto.pbkdf2`, `zlib` and similar work. When it's full, those calls queue and latency rises even though CPU and event loop look fine. Signs: slow DNS or file operations in traces, rising latency under load. Fix by raising `UV_THREADPOOL_SIZE`, caching DNS, or reducing heavy pool work. Direct pool queue metrics aren't exposed by default, so measure operation latency.

## 344: How do you build business metrics into observability?

Emit counters and histograms for business events (orders placed, payment failures by reason, signups, revenue), add business attributes to spans and wide events, and put them on the same dashboards as technical metrics. Alerting on business KPIs (like "checkouts dropped 50% vs last week at this hour") catches problems that technical metrics miss, like a broken button.

## 345: How do you alert on anomalies like a sudden traffic drop?

Compare current values with the same time last week or a moving baseline:

```promql
sum(rate(orders_created_total[10m]))
  < 0.5 * sum(rate(orders_created_total[10m] offset 1w))
```

Add a minimum traffic condition to avoid firing at night, and consider holidays. ML-based anomaly detection in commercial tools can help but often needs tuning to avoid noise.

## 346: How do you use the predict_linear function?

`predict_linear(v[range], seconds)` fits a line through the range and predicts the value in the future. It's often used for "disk will be full soon" alerts:

```promql
predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[6h], 4 * 3600) < 0
```

This fires if the disk will run out within 4 hours at the current rate.

## 347: How do you instrument and observe a system using event sourcing or streaming (Kafka)?

Track producer rates and errors, consumer lag per partition and group (as time, not just offsets), processing duration and failures, rebalances, and end-to-end latency from event time to processing time. Propagate trace context in message headers and use span links for batch consumers. Lag in seconds is usually the best SLO signal for streams.

## 348: How do you measure end-to-end latency in an async pipeline?

Put an event timestamp (and trace context) in each message when it's created, and at the final step record `now - eventTime` in a histogram. Make sure clocks are synced. For multi-step pipelines, record per-stage durations too. Traces with links show the path, and the histogram gives an SLO-friendly number.

## 349: How do you trace long-running or batch workflows?

A single trace lasting hours is hard for most backends. Split into a trace per step or per item, connected with span links or a shared workflow ID attribute. Record workflow-level status and duration as metrics and events. Workflow engines like Temporal have their own OTel integrations that do this.

## 350: How do you handle trace context across a WebSocket connection?

The HTTP upgrade request can carry `traceparent`, but each message after that doesn't have headers. Add trace context to the message payload (a `traceparent` field), and create a span per message on the server, extracting context from the payload. Keep the connection's own span short or don't create one, since a long-lived span isn't useful.

## 351: How do you instrument a Node.js service that uses worker threads?

Context doesn't cross into worker threads automatically. Inject context into the message sent to the worker with `propagation.inject`, and extract it in the worker to start a child span. The worker also needs its own SDK setup (or send spans back to the main thread to export). Metrics from workers should include a worker ID attribute only if the count is small.

## 352: How do you get observability for a third-party library that has no instrumentation?

Wrap its calls with manual spans and metrics at your boundary, write a small instrumentation using `@opentelemetry/instrumentation` with `InstrumentationNodeModuleDefinition` to patch the module, or use eBPF tools that see network traffic. Contributing an instrumentation upstream to `opentelemetry-js-contrib` helps everyone.

## 353: How do libraries add native OpenTelemetry support?

Library authors depend only on `@opentelemetry/api` and create spans and metrics with it. When the app has no SDK, the API is a no-op with almost zero cost. When an SDK is registered, telemetry flows. Node.js libraries also increasingly publish events through `diagnostics_channel` (like `undici` and Fastify), which instrumentations subscribe to instead of monkey patching.

## 354: What is diagnostics_channel and why does it matter for observability?

`node:diagnostics_channel` is a Node.js API where libraries publish named events (like "request start" and "request end") that tools can subscribe to. It lets instrumentation work without monkey patching, which is more robust and works with ESM. `undici`, `http` and some frameworks publish channels, and newer OTel instrumentations use them. `TracingChannel` gives a standard shape for start, end, asyncStart, asyncEnd and error.

## 355: How do you protect application performance from instrumentation overhead?

Use batch processors and async exporters, sample traces, avoid creating spans for tiny hot functions, limit attribute counts and sizes (`OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT`), disable noisy instrumentations like `fs`, avoid synchronous logging transports, and benchmark with and without instrumentation. Typical overhead with sensible settings is a few percent.

## 356: What happens if the telemetry backend is down? Should the app slow down?

No. Exporters should drop data when their bounded queues are full rather than block the app. OTel batch processors do this by default. The Collector near the app (sidecar or node agent) buffers more and retries. Observability failures must never take down production traffic, so test this explicitly.

## 357: How do you secure telemetry pipelines?

Use TLS (and mTLS where possible) between apps, Collectors and backends, authenticate senders (bearer tokens, OIDC with Collector auth extensions), restrict who can push to which tenant, redact secrets and personal data early, protect Collector endpoints from the public internet, and limit who can query sensitive data. Telemetry often contains more sensitive info than people expect.

## 358: What personal data risks exist in traces and logs?

URLs with emails or tokens in query strings, request headers (authorization, cookies), SQL statements with values, error messages with user input, IP addresses, and baggage passed to third parties. Mitigate by sanitizing URLs and queries in instrumentations, allowlisting attributes, Collector redaction, retention limits and access control. Under GDPR, telemetry with personal data is personal data.

## 359: How do you handle "right to be forgotten" requests with telemetry data?

It's hard to delete specific users from logs and traces in append-only object storage. Best approach: avoid storing personal identifiers (use pseudonymous IDs), keep retention short so data ages out within the legal response time, store identifiers that you must keep in a separate, deletable system, and document this in your privacy policy.

## 360: How do you build an incident investigation workflow with observability?

Start from the alert (SLO burn) → dashboard showing which service, route and version are affected → exemplars or trace search for failing requests → inspect slow or failed spans and attributes → linked logs for error details → profiles for CPU-bound issues → compare with a deploy or config change annotation. Each step is one click thanks to shared attributes and correlations.

## 361: How do you investigate a problem that affects only some users?

Use high-cardinality attributes in traces or wide events: group errors or latency by customer ID, region, device, app version, feature flag and plan. Look for the attribute value that is overrepresented in bad requests compared to good ones. Some tools automate this comparison (Honeycomb BubbleUp, Grafana's trace drilldown, Datadog Watchdog).

## 362: How do you debug intermittent timeouts between two services?

Check client and server spans for the same requests: if the server span is short but the client span is long, time is lost in the network, connection pool, DNS or proxy. Look at connection pool metrics, TCP retransmits, DNS latency, load balancer idle timeouts vs keep-alive settings, and whether timeouts cluster on one Pod or node. Node.js keep-alive mismatches with load balancers are a classic cause.

## 363: Why can keep-alive timeouts between Node.js and a load balancer cause random 502s?

If the Node.js server closes idle keep-alive connections before the load balancer does, the load balancer can send a request on a connection the server just closed, producing a 502. Set the Node `server.keepAliveTimeout` higher than the load balancer's idle timeout (and `headersTimeout` a bit higher still).

```js
server.keepAliveTimeout = 65_000; // ALB idle timeout is 60s by default
server.headersTimeout = 66_000;
```

## 364: How do you debug memory growth in a Node.js service using observability data?

Watch heap used, heap total, RSS and external memory over time by version. If heap grows steadily, take heap snapshots at two points and compare retained objects. If RSS grows but heap doesn't, look at native memory (Buffers, native addons, fragmentation). Correlate growth with traffic or specific routes, and check GC metrics for longer pauses. Continuous heap profiling makes this easier.

## 365: How do you use continuous profiling together with traces?

Some profilers tag samples with the active span ID (span profiles), so you can open a slow span in a trace and see a flame graph of exactly what the CPU did during it. Grafana Pyroscope and Tempo support this for some languages. It answers "why was this span slow?" when the span has no children explaining it.

## 366: What is the OpenTelemetry profiles signal?

Profiles are the fourth OTel signal, with a data model based on pprof, sent over OTLP, and linked to traces through span and trace IDs. OpenTelemetry also received an eBPF-based continuous profiling agent (donated by Elastic) that profiles whole hosts without code changes. Support in SDKs and backends is still maturing in 2026.

## 367: How do you monitor and alert on GC behavior in Node.js?

Use runtime metrics for GC duration by type (`nodejs_gc_duration_seconds` from prom-client, or OTel `v8js.gc.duration`). Alert or investigate when major GC time per minute grows or pauses get long, which often means the heap is near its limit or there's a leak. Compare with heap usage vs `--max-old-space-size`.

## 368: How do you design dashboards that scale to hundreds of services?

Use a few standard, templated dashboards (service overview with RED and SLOs, runtime, dependencies, infrastructure USE) driven by variables and consistent labels, generated as code. Add a high-level "fleet" view that ranks services by error budget burn or latency regressions. Avoid per-team snowflake dashboards for basics; let teams add custom panels on top.

## 369: How do you structure Grafana for many teams?

Folders per team with permissions, provisioned standard dashboards, data sources per tenant or environment with access control, Grafana teams synced from SSO groups, alert rules owned by teams with labels for routing, and naming conventions. Use Git-based provisioning so changes are reviewed.

## 370: What are the trade-offs of running your own LGTM stack vs using a SaaS?

Self-hosting costs engineering time for scaling, upgrades, on-call and storage tuning, but license cost is low and data stays with you. SaaS gives instant scale, managed features (SLOs, anomaly detection, adaptive telemetry) and support, but costs grow with volume and you depend on a vendor. Many companies start with SaaS and self-host only at very large scale, or the reverse for compliance reasons. OTel keeps both options open.

## 371: How do you estimate observability data volume for a new system?

Metrics: number of series = metrics × label combinations × instances; samples per second = series / scrape interval. Logs: requests per second × lines per request × average line size. Traces: requests per second × spans per request × average span size × sampling rate. Multiply by retention for storage. Add headroom for spikes and incidents, when volume often jumps.

## 372: How do you prevent an incident from causing a telemetry flood?

Error loops can create huge log and span volumes. Use rate limiting or sampling for repeated identical errors in the logger, Collector-side rate limits per service, bounded queues, and backend ingestion limits that drop rather than fall over. Make sure dashboards still load (metrics are more robust here than logs).

## 373: How do you make sure your monitoring works when the system it monitors is down?

Run the monitoring stack outside the failure domain it watches (separate cluster, account or region, or a SaaS), use external synthetic checks from another provider, have a dead man's switch (Watchdog alert to an external service), and make sure on-call notification doesn't depend on the broken system. Monitoring in the same cluster as the app can go down with it.

## 374: How do you monitor the monitoring system?

Meta-monitoring: a small separate Prometheus or SaaS that watches the main Prometheus, Alertmanager, Collectors, Loki and Tempo (up, ingestion rates, dropped data, rule evaluation, query errors). Plus a Watchdog alert that always fires and is checked by an external heartbeat service. Alert if telemetry from a service suddenly drops to zero.

## 375: How do you detect missing telemetry from a service?

Alert when a service's request rate or span rate goes to zero while it should be serving traffic (`absent()` or comparing with expected), monitor Collector `refused` and `dropped` counters per service, and compare logs, metrics and traces volumes for the same service. Silent data loss is a common blind spot.

## 376: What is the cost of high-cardinality labels in OpenTelemetry metrics in the SDK itself?

The SDK keeps an aggregation state per unique attribute set in memory. Unbounded attributes (like user IDs) make SDK memory grow without limit and slow down collection. Newer SDKs have a cardinality limit (default 2000 per metric) and put overflow into a special `otel.metric.overflow` series. Use views to drop attributes you don't need.

## 377: How do you migrate dashboards when moving from prom-client names to OpenTelemetry semantic conventions?

Map old metric and label names to new ones (for example `http_request_duration_seconds` with `route` to `http_server_request_duration_seconds` with `http_route`), run both instrumentations in parallel for a while, or add temporary recording rules that expose old names from new data. Update dashboards and alerts, then turn off the old metrics. Check units, since some old metrics used milliseconds.

## 378: How do you handle units consistently in metrics?

Use base units (seconds, bytes) as OTel and Prometheus recommend, put the unit in metric metadata and (for Prometheus) in the name suffix (`_seconds`, `_bytes`), and set Grafana panel units to match. Mixed milliseconds and seconds across services is a common source of wrong dashboards and broken alerts.

## 379: How do you handle observability for multi-region deployments?

Keep telemetry storage regional (for latency, cost and data residency) with a global query layer, or forward to a central store if allowed. Tag everything with region. Build global dashboards that show regions side by side and SLOs per region and globally. Synthetic checks should run from multiple regions to catch regional routing problems.

## 380: How do you meet data residency requirements for telemetry?

Keep telemetry from EU users in EU storage (separate Collector routing and backends per region), redact personal data before any cross-region transfer, choose SaaS vendors with regional hosting, and document data flows. The Collector's `routing` connector can send data to different backends based on resource attributes like region.

## 381: How do you use the Collector's routing connector?

```yaml
connectors:
  routing:
    default_pipelines: [traces/us]
    table:
      - context: resource
        condition: 'attributes["cloud.region"] == "eu-west-1"'
        pipelines: [traces/eu]

service:
  pipelines:
    traces/in:
      receivers: [otlp]
      exporters: [routing]
    traces/eu:
      receivers: [routing]
      exporters: [otlphttp/eu]
    traces/us:
      receivers: [routing]
      exporters: [otlphttp/us]
```

Older configs used `from_attribute` and a routing processor; the connector is the current approach.

## 382: How do you observe a Kubernetes control plane problem?

Look at API server request latency and error rates by verb and resource, etcd latency and leader changes, scheduler and controller manager queue depths, admission webhook latency (a slow webhook can stall all deploys), and API priority and fairness rejections. Managed Kubernetes exposes some of these through the cloud's metrics.

## 383: How do you troubleshoot why the HPA isn't scaling?

Check `kubectl describe hpa` for events and current metric values, verify metrics-server or the custom metrics adapter (Prometheus Adapter, KEDA) is working, confirm resource requests are set (utilization needs them), check `maxReplicas`, and look at kube-state-metrics `kube_horizontalpodautoscaler_status_*`. Graph desired vs current replicas next to the target metric.

## 384: How do you get application metrics into the HPA?

Expose them via the custom or external metrics API using Prometheus Adapter or KEDA, which query Prometheus. For example, scale on requests per second per Pod or queue depth. KEDA's Prometheus scaler is often simpler:

```yaml
triggers:
  - type: prometheus
    metadata:
      serverAddress: http://prometheus:9090
      query: sum(rate(http_requests_total{app="api"}[2m]))
      threshold: "100"
```

## 385: How do you observe autoscaling behavior for cost and performance?

Chart replica counts, target metric values, latency and error rates together, plus node counts and pending Pods. Look for flapping (scaling up and down quickly), slow reaction (latency spikes before scale-up), and over-provisioning (low utilization most of the time). Tune stabilization windows, targets and minimum replicas based on this.

## 386: How do you build a reliable alert for "service is slow" without false positives?

Base it on an SLO with a latency threshold (share of requests under X ms), use burn rate windows, exclude known slow endpoints from the general SLO (give them their own), require minimum traffic, and use percentiles from aggregated histograms, not averages. Test the rule against past incidents and quiet periods with `promtool` or backtesting.

## 387: How do you backtest an alert rule?

Run the alert expression as a range query over past weeks in Grafana or the Prometheus API and see when it would have fired. Compare with known incidents (did it catch them?) and quiet times (would it have been noisy?). Some tools like Grafana's alert preview and Sloth help. Adjust thresholds and windows before enabling.

## 388: How do you deal with alerts from many environments (dev, staging, prod)?

Label alerts with `env`, route non-prod alerts to chat or tickets only, never to pagers, and keep the same rules in all environments so you can test them before prod. Silence non-prod during known disruptive testing. Some teams only evaluate a subset of rules outside prod to limit noise.

## 389: How do you choose what to page on for a database?

Page on user impact and imminent failure: primary down or failover failed, replication broken for a replica serving reads, connections exhausted, storage about to run out (predictive), and sustained high query latency that affects SLOs. Things like a slow query or high CPU alone are tickets or dashboard items.

## 390: How do you measure and alert on data freshness?

Expose a gauge with the timestamp of the newest processed record or last successful sync, and alert when `time() - last_timestamp` exceeds the allowed delay. For pipelines, track freshness per table or topic. Freshness SLOs are common for analytics and search indexes.

## 391: How would you observe a feature flag rollout?

Add the flag variant as a span attribute and wide event field (OpenFeature has an OTel hook that does this), compare error rates and latency between variants, and show flag change events as annotations. Alert or auto-disable the flag when the treatment group is clearly worse. Don't add flag variants as metric labels if there are many flags.

## 392: How do you use OpenFeature hooks for observability?

OpenFeature supports hooks that run on flag evaluation. The OpenTelemetry hooks add a span event or attributes (`feature_flag.key`, `feature_flag.result.variant`) to the active span, and can record metrics on evaluations. This makes it easy to filter traces by flag variant.

## 393: What does good on-call observability tooling look like?

Alerts with clear titles, impact, links to the right dashboard filtered to the affected service and time, a runbook, recent deploys and related alerts. One click from the alert to traces and logs. An incident channel with a bot that posts this context. The less context on-call has to look up, the faster they fix things.

## 394: How do you measure the quality of your observability?

Track how incidents are detected (alert vs customer report), time to detect and to identify cause, alert precision (actionable share), share of services with SLOs and tracing, percentage of requests with full traces, and engineer survey results. Postmortems should note when missing telemetry slowed things down.

## 395: How do you handle clock skew in distributed traces?

Spans from different hosts use their own clocks, so a child can appear to start before its parent. Keep hosts in sync with NTP or the cloud's time service. Some backends adjust skew for display. Measure durations with monotonic clocks within a process (OTel SDKs do this) so durations stay correct even if wall clocks jump.

## 396: How does OpenTelemetry measure span duration accurately in Node.js?

The SDK records start time using `performance.timeOrigin` plus `performance.now()` (a high-resolution monotonic clock) and computes the end time the same way, so durations aren't affected by system clock changes. It reports timestamps in nanoseconds relative to the epoch for export.

## 397: How do you instrument serverless functions differently from long-running services?

You must flush telemetry before the function returns (the environment may freeze), cold starts add init overhead from SDK loading, and there's no persistent process for scraping metrics. Use OTel Lambda layers or lightweight SDK setups with `forceFlush`, export through an extension or Collector layer to avoid blocking, and use the platform's own metrics for invocation counts and durations.

## 398: How do you observe an LLM-powered feature in a Node.js app?

Trace each model call with attributes like model name, token counts, latency and finish reason (OpenTelemetry has GenAI semantic conventions for this), log prompts and responses only with care because of personal data, track cost per request as a metric, and add evaluation scores as events. Tools like Langfuse and OpenLLMetry build on OTel for this.

## 399: What are OpenTelemetry GenAI semantic conventions?

They're standard attribute and metric names for generative AI operations, such as `gen_ai.operation.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, and metrics like `gen_ai.client.token.usage` and `gen_ai.client.operation.duration`. They're still in development status but already used by many tools.

## 400: How do you design observability for a system with strict latency SLOs (like p99 under 50 ms)?

Use high-resolution histograms (native histograms) with fine buckets near the threshold, low-overhead instrumentation, short scrape or export intervals for fast detection, tail sampling that keeps slow outliers, continuous profiling for CPU hot spots, and measure at the edge too. Watch GC pauses and event loop delay closely, since they dominate tail latency in Node.js.

## 401: How do you find the cause of p99 latency when p50 is fine?

Tail latency often comes from GC pauses, cold caches, lock contention, noisy neighbors, slow dependency replicas, retries, large payloads or specific users. Use exemplars or tail-sampled traces of slow requests, compare their attributes with fast ones, check GC and event loop delay at those times, and look at per-instance latency for outlier hosts.

## 402: How do you correlate infrastructure metrics with application traces?

Make sure spans carry resource attributes like `k8s.pod.name`, `k8s.node.name` and `host.name`, and infrastructure metrics use the same labels. In Grafana, configure trace-to-metrics links that open CPU and memory charts for the Pod a span ran on. This shows if a slow span happened on a throttled or overloaded node.

## 403: What problems do mismatched label names cause, and how do you fix them?

If metrics use `pod`, traces use `k8s.pod.name` and logs use `kubernetes_pod_name`, correlation links break and queries need translation. Fix by standardizing on OTel semantic conventions in the Collector (`transform` or `k8sattributes`), mapping legacy names once at ingestion, and configuring Grafana correlations with the right field names.

## 404: How do you observe and debug a cache layer?

Measure hit ratio, latency for hits vs misses, evictions, memory, key counts and errors. Add cache hit or miss as a span attribute so you can see in traces when misses cause slowness. Watch for cache stampedes after deploys or expiry (spikes in misses and backend load at the same time).

## 405: How do you monitor rate limiting and its impact on users?

Count rejected requests by client, route and limit name, track how close top clients are to their limits, and include 429s in dashboards separately from 5xx. Alert if a large share of legit traffic is being limited after a config change. Log a sample of limited requests with client info for support.

## 406: How do you get visibility into a black-box legacy service?

Start from the outside: load balancer logs and metrics, network-level eBPF instrumentation, synthetic checks, and client-side spans and metrics in services that call it. Parse its existing logs into structured fields at the Collector. Then add an OTel agent or SDK if you can change its runtime, starting with automatic instrumentation.

## 407: What is eBPF-based observability and what are its limits?

eBPF programs in the kernel can observe syscalls, network traffic and function calls to produce metrics, traces and profiles without app changes, with low overhead. Limits: it sees less app context (no business attributes), encrypted traffic needs uprobes on TLS libraries, context propagation across services is limited, and it needs privileged access to nodes, which some managed platforms don't allow.

## 408: How do you compare OpenTelemetry Collector with Fluent Bit and Vector?

The Collector is the native choice for OTLP and all three signals, with rich processors and connectors. Fluent Bit is very lightweight and great for logs on nodes, with growing metrics and OTLP support. Vector (from Datadog) is fast with a powerful transform language (VRL) and strong log routing. Many setups mix them, for example Fluent Bit for node logs and the Collector as a gateway.

## 409: What is OpAMP?

OpAMP (Open Agent Management Protocol) is an OpenTelemetry protocol for managing fleets of agents like Collectors: pushing config, reporting health and status, and upgrading agents remotely. It helps when you run thousands of Collectors and want central control without redeploying each one.

## 410: What is declarative configuration in OpenTelemetry?

It's a standard YAML config file format for SDKs (and the Collector-like style) that describes resources, exporters, processors, samplers and views in one place, instead of many env vars or code. The SDK reads it at startup via `OTEL_CONFIG_FILE`. It aims to make config consistent across languages. Support is rolling out across SDKs, with Java furthest ahead.

## 411: How do you design telemetry for a public API used by many customers?

Track RED metrics per endpoint and customer tier (not per customer if there are many), put customer ID on spans and wide events, build per-customer views using trace or log queries for support, add SLOs per tier if contracts differ, and expose some data back to customers (status page, usage dashboards). Make sure you can answer "is customer X affected?" in minutes.

## 412: How do you observe database query performance from the application side?

Spans for each query with sanitized statement text and duration, metrics on query duration by operation and table (low cardinality), connection pool metrics, and slow query logging with trace IDs. Correlate with database-side views like `pg_stat_statements` for full query plans. Watch for regressions after ORM upgrades or schema changes.

## 413: How do you add trace IDs to SQL queries for correlation with database logs?

Add the trace ID as a SQL comment (the "sqlcommenter" approach), so database logs and query insights tools show which trace caused a query:

```sql
SELECT * FROM orders WHERE id = $1 /*traceparent='00-4bf9...-00f0...-01'*/
```

Some ORMs and OTel instrumentations support this, like the `pg` instrumentation's `addSqlCommenterCommentToQueries` option. Note this can break prepared statement caching in some setups.

## 414: How do you make observability part of the development workflow?

Run a local stack (Grafana's `otel-lgtm` Docker image or Jaeger all-in-one) so developers see traces while coding, check instrumentation in code review, include dashboards and alerts in the definition of done, test telemetry in CI with in-memory exporters, and look at production traces when picking performance work.

## 415: What is the grafana/otel-lgtm image?

It's a single Docker image with an OpenTelemetry Collector, Prometheus, Loki, Tempo, Pyroscope and Grafana preconfigured, meant for local development and demos. You point your app's OTLP exporter at it and see all signals at `localhost:3000`.

```bash
docker run -p 3000:3000 -p 4317:4317 -p 4318:4318 grafana/otel-lgtm
```

## 416: How do you test observability in staging?

Run load tests and failure injection in staging and verify that dashboards show the problem, alerts fire with the right routing and runbooks, traces are complete across services, logs have trace IDs and no secrets, and sampling keeps errors. Treat missing signals as bugs.

## 417: How do you handle an incident where telemetry is missing or misleading?

Fall back to other signals (load balancer logs, cloud provider metrics, database stats, customer reports), reproduce if safe, and add temporary debug logging carefully. After the incident, add the missing telemetry as a postmortem action item and test it. Misleading dashboards (wrong units or aggregations) should be fixed immediately since they cost time.

## 418: How do you evaluate a new observability vendor?

Check OTLP support (avoid proprietary agents), query power and speed on high-cardinality data, correlation between signals, pricing model and cost at your volume (per host, per GB, per span, per series), data retention, security and compliance, export options to avoid lock-in, and support quality. Run a proof of concept with real production data for a few weeks.

## 419: What are common pricing traps in observability SaaS?

Per-host pricing that grows with autoscaling, custom metrics billed per series (high cardinality explodes cost), log indexing vs ingestion fees, span ingestion and retention charges, overage fees during incidents when volume spikes, and charges for extra users or features. Model costs for peak, not average, and set up usage alerts.

## 420: How would you reduce a log bill by 50% without losing important data?

Measure volume by service and log type, then: drop health check and debug logs in production, sample repetitive info logs, turn high-volume patterns into metrics, shorten retention for chatty services, move audit logs to cheap archive storage, remove duplicated logs (app and proxy both logging each request), and trim huge fields like full request bodies. Keep all errors.

## 421: How do you handle observability when moving to a service mesh or eBPF networking?

You get uniform network metrics and possibly traces without code, but you still need app-level spans and context propagation for full traces. Avoid double-counting by being clear about which layer is the source of truth for RED metrics. Update dashboards and alerts for the new metric names. Watch the mesh's own resource use and failures.

## 422: How do you know if your distributed traces are complete?

Measure the share of traces with orphaned spans (spans whose parent never arrives), check that root spans exist for traced entry points, compare span counts with request counts, and verify propagation through each proxy, queue and language. Some backends report broken traces. Fix the hops where context is lost.

## 423: How does context propagation fail across different tracing formats?

If one service uses W3C `traceparent` and another uses B3 (Zipkin) or a vendor format, context doesn't pass and traces split. Configure composite propagators (`OTEL_PROPAGATORS=tracecontext,baggage,b3`) during migrations so services read and write both. Proxies and gateways must forward the headers too.

## 424: What is the trace context security risk with incoming requests from the internet?

Attackers can send their own `traceparent` headers, forcing sampling (sampled flag set) to raise your costs or inject fake trace IDs to confuse investigations. At the edge, consider ignoring or restarting traces from untrusted sources (start a new trace and link the incoming one), and don't trust baggage from outside.

## 425: How do you trace through an API gateway that you don't control (like a managed cloud gateway)?

Check if it forwards W3C headers (most do now) and whether it can emit its own spans (for example AWS API Gateway with X-Ray/OTel integration). If not, your backend span becomes the root, and you use gateway access logs with request IDs to fill the gap. Add the gateway's request ID as a span attribute to join the two.

## 426: How do you build a service catalog that links to observability?

Each service entry (Backstage or similar) lists owner, on-call rotation, repo, runbooks, SLOs, and links to its dashboards, logs and traces filtered by `service.name`. Use the same service name across the catalog and telemetry. This helps responders find the right team and data fast.

## 427: How do you set observability standards across an organization?

Publish a short standard: required resource attributes, naming conventions, log format and levels, which metrics every service must expose, tracing and propagation rules, sampling defaults, redaction rules and SLO requirements. Back it with a shared library, templates, linting (like Weaver checks) and a scorecard per service in the catalog.

## 428: How do you score services on observability maturity?

Use a scorecard with checks like: has structured logs with trace IDs, emits RED metrics, traces propagate, has a dashboard, has SLOs with burn alerts, alerts have runbooks, has an owner and on-call, no high-cardinality violations. Show it in the developer portal and track progress. Keep it simple so teams can act on it.

## 429: How do you detect performance regressions automatically after each release?

Compare key metrics (latency percentiles, error rate, CPU per request, memory) for the new version against the previous version under similar traffic, using version labels. Canary analysis tools do this during rollout. After full rollout, compare week-over-week at the same hours. Flag statistically significant regressions and link them to the release.

## 430: How do you measure CPU cost per request?

Divide CPU seconds by requests over the same window:

```promql
sum(rate(process_cpu_seconds_total{job="api"}[5m]))
/
sum(rate(http_server_request_duration_seconds_count{job="api"}[5m]))
```

Track it by version to see efficiency changes. It's a good capacity and cost metric that doesn't depend on traffic volume.

## 431: How do you observe a system for capacity planning?

Track peak traffic, saturation (CPU, memory, ELU, pool use) at peak, efficiency metrics like CPU per request, and growth trends over months. Find the point where latency rises with load from load tests. Use `predict_linear` or forecasting for storage. Keep long-term downsampled metrics for this.

## 432: How do you use exemplars end to end in a Node.js app with Prometheus and Grafana?

With OpenTelemetry metrics, exemplars are attached automatically to histogram data points when a sampled span is active. Export via OTLP to a backend that stores exemplars (Prometheus with OTLP receiver and `--enable-feature=exemplar-storage`, or Mimir), and turn on exemplars in the Grafana Prometheus data source with a link to Tempo. Then latency charts show dots linking to traces. With prom-client, you can pass exemplar labels manually to `observe`.

## 433: What happens to exemplars when traces are tail-sampled?

The exemplar's trace ID may point to a trace that was dropped by tail sampling, so the link opens nothing. To avoid this, tail sampling policies can keep traces referenced by exemplars, or you make sure exemplars mostly point to slow and error traces that your policies keep anyway.

## 434: How do you debug an incident that started in a third-party SaaS?

Your telemetry shows rising latency or errors on client spans to that vendor. Confirm with dependency dashboards and synthetic checks, check their status page, then mitigate: fail over to a backup provider, degrade gracefully, queue work for later, or turn off the feature with a flag. Track the vendor's reliability over time as an SLI to inform contracts.

## 435: What is the relation between observability and chaos engineering?

Chaos experiments need observability to define steady state (SLO-based metrics), to see the effect of injected faults, and to check that alerts fire. Experiments also test observability itself: if you kill a dependency and dashboards don't show it, you found a gap. Tag telemetry with experiment IDs to tell injected failures from real ones.

## 436: How do you observe a canary deployment with OpenTelemetry?

Set `service.version` on the canary, and compare RED metrics by version. Argo Rollouts analysis templates or Flagger query Prometheus for the canary's error rate and latency. Traces can be filtered by version to inspect canary errors directly. Make sure your metrics keep version as a label, which is usually low-cardinality during a rollout.

## 437: What is the role of observability in progressive delivery automation?

Automated rollouts rely on metrics as the decision signal: each step checks SLO-based queries and either promotes or aborts. Good, fast, accurate metrics make automation trustworthy; noisy or delayed metrics cause false aborts or missed regressions. You often need shorter scrape intervals and per-version metrics for this.

## 438: How do you handle observability data during a security incident?

Preserve logs and traces related to the incident (snapshot or extend retention), restrict access to the investigation team, look for unusual patterns (new endpoints hit, unusual user agents, data exports, privilege changes), and make sure audit logs are tamper-resistant. Observability data often becomes forensic evidence.

## 439: How do you differentiate security logs from operational logs?

Security and audit logs (authentication, authorization decisions, admin actions, data access) need integrity, long retention and restricted access, and often go to a SIEM. Operational logs need fast search and short retention. Route them separately at the Collector, with different storage and access policies, even if they start from the same app.

## 440: How would you explain the value of observability to management?

Tie it to business outcomes: faster detection and recovery mean less downtime and lost revenue, faster debugging means more time on features, SLOs give clear reliability targets, and cost data helps control cloud spend. Show before-and-after numbers from incidents, like time to resolution dropping after adding tracing.

## 441: How do you avoid dashboard sprawl?

Have a small set of official dashboards per service, generated from code, with owners. Mark personal or experimental dashboards clearly and clean up unused ones based on view counts. Use Explore for ad hoc questions instead of making new dashboards. Link official dashboards from alerts and the service catalog so people find them.

## 442: When is a log better than a metric, and when is a trace better than a log?

Use a metric when you need counts, rates or distributions over time cheaply and for alerting. Use a log when you need details of individual events, like an error message or an audit record. Use a trace when you need to understand timing and causality across steps or services for a request. Often the same event produces all three with shared IDs.

## 443: How do you handle verbose debug logging for one tenant or request?

Use dynamic log levels scoped by context: a flag or header that turns on debug logging for one tenant or one request (via baggage or a context value in `AsyncLocalStorage`), with a time limit. This gives deep detail without raising volume for everyone. Make sure the header can't be abused from outside.

## 444: What is the impact of compression and batching on telemetry export?

Batching cuts the number of requests and protocol overhead; compression (gzip, zstd) cuts network bytes a lot, often 5-10x for telemetry. Both add a little CPU and latency. For high volume, they save significant network and egress cost, especially across regions or to SaaS. Set `OTEL_EXPORTER_OTLP_COMPRESSION=gzip` in SDKs.

## 445: How do you handle egress costs for telemetry sent to a SaaS?

Telemetry leaving your cloud is billed as egress. Reduce volume at the Collector (filter, sample, aggregate) before sending, compress, use private connectivity if the vendor supports it (like AWS PrivateLink), and keep high-volume raw data in your own object storage with only aggregates sent out.

## 446: How would you observe a multi-tenant SaaS for both platform health and per-tenant experience?

Platform health uses RED and USE metrics without tenant labels (or only for a few big tenants). Per-tenant experience uses traces and wide events with tenant ID, plus tenant-level SLO reports built from logs or event stores, not metrics. Set alerts on platform SLOs and on big-tenant-specific SLOs if contracts require it.

## 447: What are the hardest observability problems in event-driven architectures?

Following causality through many async hops, fan-out and fan-in, retries and dead-letter queues; measuring end-to-end latency; knowing which consumer is behind; and correlating events that trigger other events much later. Solutions are consistent context propagation, span links, event IDs carried everywhere, lag metrics, and wide events at each step.

## 448: How do you know if you have too much telemetry?

Signs: most data is never queried, costs grow faster than traffic, queries are slow because of volume, on-call people can't find the signal in the noise, and teams avoid adding useful attributes because of budget. Use usage analytics to cut unqueried data and spend the savings on high-value context.

## 449: What's your approach to observability for a brand-new startup?

Keep it simple and cheap: OpenTelemetry auto-instrumentation, structured JSON logs with Pino, a SaaS or managed Grafana free tier, an uptime check, error tracking like Sentry, a few RED dashboards and one or two SLO-style alerts to a phone. Avoid running your own stack early. OTel keeps you free to change later as you grow.

## 450: Tell me about a time observability helped you solve a hard production problem.

Interviewers want a concrete story: what the symptom was (for example random p99 spikes), how you narrowed it down (metrics showed one route, traces showed long gaps before DB calls, pool metrics showed waiting), what the cause was (a connection pool too small after a traffic change), how you fixed it, and what you added afterwards (a USE alert on pool saturation and a dashboard panel). Show method, not just the answer.
