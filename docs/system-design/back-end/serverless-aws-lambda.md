# System Design with Serverless (AWS Lambda) Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The questions treat AWS Lambda as a system design building block, covering triggers, scaling, failure handling, orchestration, cost and security. The answers target AWS Lambda on the Node.js 24 managed runtime (`nodejs24.x`, which is also the current recommended runtime), AWS SDK for JavaScript v3, Powertools for AWS Lambda (TypeScript) and AWS CDK v2.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AWS Lambda and what problem does it solve?](#1-what-is-aws-lambda-and-what-problem-does-it-solve)
- [2: What does serverless mean for system design?](#2-what-does-serverless-mean-for-system-design)
- [3: What is the execution model of a Lambda function?](#3-what-is-the-execution-model-of-a-lambda-function)
- [4: What is a Lambda handler and what do the event and context parameters contain?](#4-what-is-a-lambda-handler-and-what-do-the-event-and-context-parameters-contain)
- [5: What is a cold start?](#5-what-is-a-cold-start)
- [6: What is a warm start, and what can you reuse between invocations?](#6-what-is-a-warm-start-and-what-can-you-reuse-between-invocations)
- [7: Why should you create SDK clients outside the handler?](#7-why-should-you-create-sdk-clients-outside-the-handler)
- [8: How is Lambda billed?](#8-how-is-lambda-billed)
- [9: What is the difference between a synchronous and an asynchronous invocation?](#9-what-is-the-difference-between-a-synchronous-and-an-asynchronous-invocation)
- [10: What is an event source mapping?](#10-what-is-an-event-source-mapping)
- [11: Which triggers do Lambda functions commonly use in system design?](#11-which-triggers-do-lambda-functions-commonly-use-in-system-design)
- [12: How does API Gateway invoke a Lambda function?](#12-how-does-api-gateway-invoke-a-lambda-function)
- [13: What is the difference between a Lambda timeout and an API Gateway timeout?](#13-what-is-the-difference-between-a-lambda-timeout-and-an-api-gateway-timeout)
- [14: How does the memory setting affect CPU and cost?](#14-how-does-the-memory-setting-affect-cpu-and-cost)
- [15: What is the maximum execution time of a Lambda function?](#15-what-is-the-maximum-execution-time-of-a-lambda-function)
- [16: What is the /tmp directory in Lambda and how big is it?](#16-what-is-the-tmp-directory-in-lambda-and-how-big-is-it)
- [17: What are Lambda layers and why would you use them?](#17-what-are-lambda-layers-and-why-would-you-use-them)
- [18: What are Lambda versions and aliases?](#18-what-are-lambda-versions-and-aliases)
- [19: What is the execution role and why does every function need one?](#19-what-is-the-execution-role-and-why-does-every-function-need-one)
- [20: Where do Lambda logs go by default?](#20-where-do-lambda-logs-go-by-default)
- [21: What is the difference between SQS and SNS in an event-driven design?](#21-what-is-the-difference-between-sqs-and-sns-in-an-event-driven-design)
- [22: What is Amazon EventBridge and how does it differ from SNS?](#22-what-is-amazon-eventbridge-and-how-does-it-differ-from-sns)
- [23: What does it mean that Lambda scales by concurrency?](#23-what-does-it-mean-that-lambda-scales-by-concurrency)
- [24: What is a dead-letter queue in Lambda?](#24-what-is-a-dead-letter-queue-in-lambda)
- [25: What is reserved concurrency?](#25-what-is-reserved-concurrency)
- [26: What happens when Lambda is throttled?](#26-what-happens-when-lambda-is-throttled)
- [27: What is an S3 trigger, and what is a common pitfall?](#27-what-is-an-s3-trigger-and-what-is-a-common-pitfall)
- [28: What is a DynamoDB Stream?](#28-what-is-a-dynamodb-stream)
- [29: What is Amazon Kinesis Data Streams and when do you pick it over SQS?](#29-what-is-amazon-kinesis-data-streams-and-when-do-you-pick-it-over-sqs)
- [30: What is AWS Step Functions and why use it with Lambda?](#30-what-is-aws-step-functions-and-why-use-it-with-lambda)
- [31: How do Lambda functions differ from containers on ECS or Fargate?](#31-how-do-lambda-functions-differ-from-containers-on-ecs-or-fargate)
- [32: What is event-driven architecture?](#32-what-is-event-driven-architecture)
- [33: What is fan-out?](#33-what-is-fan-out)
- [34: What is idempotency and why does it matter for serverless?](#34-what-is-idempotency-and-why-does-it-matter-for-serverless)
- [35: What are environment variables used for, and what is a good practice?](#35-what-are-environment-variables-used-for-and-what-is-a-good-practice)
- [36: What is a Lambda function URL?](#36-what-is-a-lambda-function-url)
- [37: How do you deploy Lambda functions with AWS CDK at a high level?](#37-how-do-you-deploy-lambda-functions-with-aws-cdk-at-a-high-level)
- [38: What is a container image for Lambda and when would you use it?](#38-what-is-a-container-image-for-lambda-and-when-would-you-use-it)
- [39: What is the default Lambda concurrency quota and why does it matter?](#39-what-is-the-default-lambda-concurrency-quota-and-why-does-it-matter)
- [40: Which Node.js runtime should a new Lambda project use?](#40-which-nodejs-runtime-should-a-new-lambda-project-use)
- [41: What is a VPC-attached Lambda function?](#41-what-is-a-vpc-attached-lambda-function)
- [42: What is least privilege in a Lambda context?](#42-what-is-least-privilege-in-a-lambda-context)
- [43: What is a batch size in an SQS event source mapping?](#43-what-is-a-batch-size-in-an-sqs-event-source-mapping)
- [44: What does stateless mean for Lambda, and where should state live?](#44-what-does-stateless-mean-for-lambda-and-where-should-state-live)
- [45: How does Lambda retry asynchronous invocations by default?](#45-how-does-lambda-retry-asynchronous-invocations-by-default)
- [46: Which logs and metrics do you check first when a Lambda function misbehaves?](#46-which-logs-and-metrics-do-you-check-first-when-a-lambda-function-misbehaves)
- [47: What is a Lambda destination?](#47-what-is-a-lambda-destination)
- [48: What is API Gateway and what types does it offer?](#48-what-is-api-gateway-and-what-types-does-it-offer)
- [49: What is the difference between stateless and stateful workflows?](#49-what-is-the-difference-between-stateless-and-stateful-workflows)
- [50: When should you not use AWS Lambda?](#50-when-should-you-not-use-aws-lambda)

### Moderate Questions (51-100)

- [51: How does partial batch failure work with SQS and Lambda?](#51-how-does-partial-batch-failure-work-with-sqs-and-lambda)
- [52: How should you set the SQS visibility timeout for a Lambda consumer?](#52-how-should-you-set-the-sqs-visibility-timeout-for-a-lambda-consumer)
- [53: What is a redrive policy and how does it interact with Lambda?](#53-what-is-a-redrive-policy-and-how-does-it-interact-with-lambda)
- [54: How do you fan out an SNS topic to several SQS queues with filter policies?](#54-how-do-you-fan-out-an-sns-topic-to-several-sqs-queues-with-filter-policies)
- [55: How do EventBridge rules and event patterns work?](#55-how-do-eventbridge-rules-and-event-patterns-work)
- [56: When would you use EventBridge Scheduler instead of a scheduled rule?](#56-when-would-you-use-eventbridge-scheduler-instead-of-a-scheduled-rule)
- [57: How do you avoid recursive loops when a Lambda writes to the bucket that triggered it?](#57-how-do-you-avoid-recursive-loops-when-a-lambda-writes-to-the-bucket-that-triggered-it)
- [58: How do DynamoDB Stream consumers handle errors?](#58-how-do-dynamodb-stream-consumers-handle-errors)
- [59: How do Kinesis consumers scale with parallelization factor and shard count?](#59-how-do-kinesis-consumers-scale-with-parallelization-factor-and-shard-count)
- [60: How do you choose between REST APIs and HTTP APIs in API Gateway?](#60-how-do-you-choose-between-rest-apis-and-http-apis-in-api-gateway)
- [61: What payload limits must you design around?](#61-what-payload-limits-must-you-design-around)
- [62: How do you handle work that takes longer than the API Gateway timeout?](#62-how-do-you-handle-work-that-takes-longer-than-the-api-gateway-timeout)
- [63: How does reserved concurrency protect a downstream system?](#63-how-does-reserved-concurrency-protect-a-downstream-system)
- [64: What is provisioned concurrency and when is it worth paying for?](#64-what-is-provisioned-concurrency-and-when-is-it-worth-paying-for)
- [65: What practical steps reduce cold start latency for Node.js functions?](#65-what-practical-steps-reduce-cold-start-latency-for-nodejs-functions)
- [66: How does bundling with esbuild affect cold starts?](#66-how-does-bundling-with-esbuild-affect-cold-starts)
- [67: What does SnapStart do, and does it apply to Node.js?](#67-what-does-snapstart-do-and-does-it-apply-to-nodejs)
- [68: How does Powertools idempotency work with DynamoDB?](#68-how-does-powertools-idempotency-work-with-dynamodb)
- [69: What is Powertools batch processing and how does it differ from manual handling?](#69-what-is-powertools-batch-processing-and-how-does-it-differ-from-manual-handling)
- [70: What do the Powertools logger, tracer and metrics give you?](#70-what-do-the-powertools-logger-tracer-and-metrics-give-you)
- [71: What is the difference between Step Functions Standard and Express workflows?](#71-what-is-the-difference-between-step-functions-standard-and-express-workflows)
- [72: How do the Map and Parallel states support fan-out and fan-in?](#72-how-do-the-map-and-parallel-states-support-fan-out-and-fan-in)
- [73: What is the callback pattern in Step Functions with task tokens?](#73-what-is-the-callback-pattern-in-step-functions-with-task-tokens)
- [74: Why do Lambda functions exhaust database connections, and how does RDS Proxy help?](#74-why-do-lambda-functions-exhaust-database-connections-and-how-does-rds-proxy-help)
- [75: How do you configure Lambda to work with RDS Proxy securely?](#75-how-do-you-configure-lambda-to-work-with-rds-proxy-securely)
- [76: How do you cache secrets and configuration without calling the API on every request?](#76-how-do-you-cache-secrets-and-configuration-without-calling-the-api-on-every-request)
- [77: What does a VPC-attached Lambda need to reach the public internet?](#77-what-does-a-vpc-attached-lambda-need-to-reach-the-public-internet)
- [78: How do you trace a request across API Gateway, Lambda, SQS and DynamoDB?](#78-how-do-you-trace-a-request-across-api-gateway-lambda-sqs-and-dynamodb)
- [79: How do you debug a Lambda function that times out?](#79-how-do-you-debug-a-lambda-function-that-times-out)
- [80: How do you debug throttling errors in a Lambda system?](#80-how-do-you-debug-throttling-errors-in-a-lambda-system)
- [81: How do aliases and weighted traffic shifting support safe deployments?](#81-how-do-aliases-and-weighted-traffic-shifting-support-safe-deployments)
- [82: How do you structure a CDK stack for a Node.js Lambda with esbuild bundling?](#82-how-do-you-structure-a-cdk-stack-for-a-nodejs-lambda-with-esbuild-bundling)
- [83: How do you manage environment-specific configuration for Lambda?](#83-how-do-you-manage-environment-specific-configuration-for-lambda)
- [84: How do you choose the memory size for a Lambda function?](#84-how-do-you-choose-the-memory-size-for-a-lambda-function)
- [85: What is arm64 (Graviton) and what does it change for Lambda?](#85-what-is-arm64-graviton-and-what-does-it-change-for-lambda)
- [86: How do you implement fan-out and fan-in without Step Functions?](#86-how-do-you-implement-fan-out-and-fan-in-without-step-functions)
- [87: What is the transactional outbox pattern and how does it apply to serverless?](#87-what-is-the-transactional-outbox-pattern-and-how-does-it-apply-to-serverless)
- [88: How do you ingest webhooks safely with Lambda?](#88-how-do-you-ingest-webhooks-safely-with-lambda)
- [89: How do you test Lambda handlers locally and in CI?](#89-how-do-you-test-lambda-handlers-locally-and-in-ci)
- [90: How do you scope IAM permissions for many functions in one stack?](#90-how-do-you-scope-iam-permissions-for-many-functions-in-one-stack)
- [91: How do you encrypt Lambda data at rest and in transit?](#91-how-do-you-encrypt-lambda-data-at-rest-and-in-transit)
- [92: How do you keep event order when processing with Lambda?](#92-how-do-you-keep-event-order-when-processing-with-lambda)
- [93: How do you handle schema changes in events that many Lambdas consume?](#93-how-do-you-handle-schema-changes-in-events-that-many-lambdas-consume)
- [94: How do you send a Lambda's output to another system without polling?](#94-how-do-you-send-a-lambdas-output-to-another-system-without-polling)
- [95: How do you implement rate limiting in an API built on API Gateway and Lambda?](#95-how-do-you-implement-rate-limiting-in-an-api-built-on-api-gateway-and-lambda)
- [96: How do you process large S3 uploads in Lambda?](#96-how-do-you-process-large-s3-uploads-in-lambda)
- [97: How do you authenticate API Gateway requests to Lambda?](#97-how-do-you-authenticate-api-gateway-requests-to-lambda)
- [98: What is a Lambda authorizer and how does its caching work?](#98-what-is-a-lambda-authorizer-and-how-does-its-caching-work)
- [99: How do you run a scheduled batch job with Lambda and Step Functions?](#99-how-do-you-run-a-scheduled-batch-job-with-lambda-and-step-functions)
- [100: How do you calculate the cost of a Lambda workload?](#100-how-do-you-calculate-the-cost-of-a-lambda-workload)

### Advanced Questions (101-150)

- [101: How does a Lambda execution environment work under the hood?](#101-how-does-a-lambda-execution-environment-work-under-the-hood)
- [102: What happens during the init phase, and how is it billed?](#102-what-happens-during-the-init-phase-and-how-is-it-billed)
- [103: How does Lambda scale out, and what limits the scale-out rate?](#103-how-does-lambda-scale-out-and-what-limits-the-scale-out-rate)
- [104: How do you estimate the concurrency a workload needs?](#104-how-do-you-estimate-the-concurrency-a-workload-needs)
- [105: How do you design backpressure between SQS, Lambda and a database?](#105-how-do-you-design-backpressure-between-sqs-lambda-and-a-database)
- [106: How do you handle poison messages at scale?](#106-how-do-you-handle-poison-messages-at-scale)
- [107: Is exactly-once processing possible with Lambda?](#107-is-exactly-once-processing-possible-with-lambda)
- [108: How do you design an idempotency key and its TTL?](#108-how-do-you-design-an-idempotency-key-and-its-ttl)
- [109: How do you implement saga compensation with Step Functions?](#109-how-do-you-implement-saga-compensation-with-step-functions)
- [110: What are durable functions in Lambda and when would you use them over Step Functions?](#110-what-are-durable-functions-in-lambda-and-when-would-you-use-them-over-step-functions)
- [111: What are the cost trade-offs between Step Functions Standard and Express at high volume?](#111-what-are-the-cost-trade-offs-between-step-functions-standard-and-express-at-high-volume)
- [112: How do you design a multi-region serverless application?](#112-how-do-you-design-a-multi-region-serverless-application)
- [113: How do you handle conflicting writes in multi-region DynamoDB designs?](#113-how-do-you-handle-conflicting-writes-in-multi-region-dynamodb-designs)
- [114: How do you plan failover for API Gateway and Lambda during a regional outage?](#114-how-do-you-plan-failover-for-api-gateway-and-lambda-during-a-regional-outage)
- [115: How do you design a disaster recovery plan for serverless?](#115-how-do-you-design-a-disaster-recovery-plan-for-serverless)
- [116: How would you design an image processing pipeline on Lambda?](#116-how-would-you-design-an-image-processing-pipeline-on-lambda)
- [117: How would you design a webhook ingestion system for high volume?](#117-how-would-you-design-a-webhook-ingestion-system-for-high-volume)
- [118: How would you design a real-time notification system with WebSockets on API Gateway?](#118-how-would-you-design-a-real-time-notification-system-with-websockets-on-api-gateway)
- [119: How do you stream and process events with Kinesis and Lambda at scale?](#119-how-do-you-stream-and-process-events-with-kinesis-and-lambda-at-scale)
- [120: What are the failure modes of a Lambda timeout in the middle of a multi-write operation?](#120-what-are-the-failure-modes-of-a-lambda-timeout-in-the-middle-of-a-multi-write-operation)
- [121: How do you make a Lambda function resilient to throttling from a third-party API?](#121-how-do-you-make-a-lambda-function-resilient-to-throttling-from-a-third-party-api)
- [122: What is a retry storm and how do you prevent it?](#122-what-is-a-retry-storm-and-how-do-you-prevent-it)
- [123: How do you design least privilege IAM for a function that reads one table and writes one S3 prefix?](#123-how-do-you-design-least-privilege-iam-for-a-function-that-reads-one-table-and-writes-one-s3-prefix)
- [124: What are the main security risks of Lambda and how do you mitigate them?](#124-what-are-the-main-security-risks-of-lambda-and-how-do-you-mitigate-them)
- [125: What is the confused deputy problem for Lambda and how do you prevent it?](#125-what-is-the-confused-deputy-problem-for-lambda-and-how-do-you-prevent-it)
- [126: How do you protect API Gateway endpoints built on Lambda from abuse?](#126-how-do-you-protect-api-gateway-endpoints-built-on-lambda-from-abuse)
- [127: How do you rotate secrets for Lambda functions that use RDS?](#127-how-do-you-rotate-secrets-for-lambda-functions-that-use-rds)
- [128: How do you isolate tenants in a multi-tenant serverless SaaS?](#128-how-do-you-isolate-tenants-in-a-multi-tenant-serverless-saas)
- [129: How do you observe a serverless system at scale without drowning in logs?](#129-how-do-you-observe-a-serverless-system-at-scale-without-drowning-in-logs)
- [130: How do you control cost for a high-volume Lambda workload?](#130-how-do-you-control-cost-for-a-high-volume-lambda-workload)
- [131: When would you choose Fargate over Lambda, and how do you justify it?](#131-when-would-you-choose-fargate-over-lambda-and-how-do-you-justify-it)
- [132: How do you migrate a monolith to serverless without a big bang rewrite?](#132-how-do-you-migrate-a-monolith-to-serverless-without-a-big-bang-rewrite)
- [133: How do you evolve event contracts across producers and consumers?](#133-how-do-you-evolve-event-contracts-across-producers-and-consumers)
- [134: How do you avoid DynamoDB hot partitions caused by Lambda writes?](#134-how-do-you-avoid-dynamodb-hot-partitions-caused-by-lambda-writes)
- [135: How do you protect a relational database from a Lambda fleet that scales to thousands of executions?](#135-how-do-you-protect-a-relational-database-from-a-lambda-fleet-that-scales-to-thousands-of-executions)
- [136: How do you design a scheduled job that must run exactly once per day?](#136-how-do-you-design-a-scheduled-job-that-must-run-exactly-once-per-day)
- [137: How would you design a notification system for email, SMS and push on serverless?](#137-how-would-you-design-a-notification-system-for-email-sms-and-push-on-serverless)
- [138: How would you design a URL shortener on serverless?](#138-how-would-you-design-a-url-shortener-on-serverless)
- [139: How would you design a rate limiter with Lambda and DynamoDB?](#139-how-would-you-design-a-rate-limiter-with-lambda-and-dynamodb)
- [140: How do you route events across accounts with EventBridge?](#140-how-do-you-route-events-across-accounts-with-eventbridge)
- [141: How do you prevent duplicate side effects when a Lambda is retried after partial success?](#141-how-do-you-prevent-duplicate-side-effects-when-a-lambda-is-retried-after-partial-success)
- [142: How do you use chaos testing for serverless systems?](#142-how-do-you-use-chaos-testing-for-serverless-systems)
- [143: How do you request and manage Lambda quotas as a product grows?](#143-how-do-you-request-and-manage-lambda-quotas-as-a-product-grows)
- [144: How do you design an ETL pipeline on Lambda and Step Functions for large datasets?](#144-how-do-you-design-an-etl-pipeline-on-lambda-and-step-functions-for-large-datasets)
- [145: What are the limits of Lambda for long-running or CPU-heavy tasks, and what are the alternatives?](#145-what-are-the-limits-of-lambda-for-long-running-or-cpu-heavy-tasks-and-what-are-the-alternatives)
- [146: How do you design observability for asynchronous workflows where one request spans many events?](#146-how-do-you-design-observability-for-asynchronous-workflows-where-one-request-spans-many-events)
- [147: How do you handle a multi-step order flow that involves payments, inventory and email?](#147-how-do-you-handle-a-multi-step-order-flow-that-involves-payments-inventory-and-email)
- [148: How do you choose between SQS, SNS, EventBridge and Kinesis in a design review?](#148-how-do-you-choose-between-sqs-sns-eventbridge-and-kinesis-in-a-design-review)
- [149: How do you design an audit log pipeline on serverless?](#149-how-do-you-design-an-audit-log-pipeline-on-serverless)
- [150: A product team reports random 5-second latency spikes in a Lambda API. How do you investigate and fix it?](#150-a-product-team-reports-random-5-second-latency-spikes-in-a-lambda-api-how-do-you-investigate-and-fix-it)

---

# Easy Questions (1-50)

## 1: What is AWS Lambda and what problem does it solve?

AWS Lambda runs your code in response to events without you provisioning or managing servers. You upload a function, connect it to a trigger such as an HTTP request, a queue message or a file upload, and Lambda starts an isolated execution environment, runs the code and stops it when it is idle. The design benefit is that capacity follows demand automatically, so you do not size a fleet for peak traffic that happens for a few minutes a day.

## 2: What does serverless mean for system design?

Serverless means you design around managed services and event flows instead of long-running hosts. You stop thinking about machines and start thinking about triggers, concurrency limits, state storage and failure paths. Some servers still exist, but AWS owns their patching, scaling and placement, so your design effort goes into how components talk to each other and what happens when one of them fails.

## 3: What is the execution model of a Lambda function?

Each function runs inside an execution environment, a micro virtual machine created for it by Lambda. An environment handles one event at a time, so a function that gets ten simultaneous events needs ten environments. Lambda goes through three phases for a new environment: init (download code, start the runtime, run code outside the handler), invoke (run the handler) and shutdown. Environments are reused for later events while they stay warm.

## 4: What is a Lambda handler and what do the event and context parameters contain?

The handler is the exported function Lambda calls. In Node.js it has the form `export const handler = async (event, context) => { ... }`. The event holds the trigger payload, for example an API Gateway request or an SQS batch. The context object holds metadata such as the request ID, the remaining time in milliseconds (`context.getRemainingTimeInMillis()`) and the log group name.

## 5: What is a cold start?

A cold start happens when Lambda has to create a new execution environment before it can run an event. Lambda downloads the code, starts the runtime and runs the initialization code outside the handler. The extra delay is usually a few hundred milliseconds for Node.js, but it can be much longer for large bundles, VPC-attached functions or heavy SDK initialization. Cold starts affect latency only for the first request on a new environment, not for every request.

## 6: What is a warm start, and what can you reuse between invocations?

A warm start reuses an environment that already ran an earlier event. Module-level variables, database connections, SDK clients and anything under `/tmp` survive between invocations on the same environment. You should reuse these deliberately, but never treat them as shared state. Two concurrent events always run in different environments, so an in-memory value in one environment is invisible to the others.

## 7: Why should you create SDK clients outside the handler?

Code outside the handler runs once per environment during init, so a client created there is reused by every warm invocation. Creating an AWS SDK v3 client inside the handler repeats the setup work on every event, which adds latency and can open new connections needlessly. The pattern looks like this:

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";

const ddb = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async (event) => {
  const { Item } = await ddb.send(
    new GetCommand({
      TableName: process.env.TABLE_NAME,
      Key: { pk: event.id },
    }),
  );
  return Item ?? null;
};
```

## 8: How is Lambda billed?

Lambda charges for the number of requests and for compute time, measured in GB-seconds. Compute time is the memory size you configured multiplied by the billed duration, rounded to the millisecond. The free tier includes monthly request and GB-second allowances. Because you pay only while code runs, idle functions cost nothing, but a function that waits on a slow database still pays for that waiting time.

## 9: What is the difference between a synchronous and an asynchronous invocation?

A synchronous invocation, such as an API Gateway request, waits for the function's response and returns the result or error to the caller. An asynchronous invocation, such as an S3 notification or an EventBridge event, puts the event on an internal queue and returns immediately with a 202 status. For asynchronous calls Lambda retries failures itself and can send the event to a destination or dead-letter queue after the retries are exhausted.

## 10: What is an event source mapping?

An event source mapping is the Lambda resource that polls a stream or queue and invokes your function with batches of records. Amazon SQS, Kinesis, DynamoDB Streams and Amazon MQ use this model, so Lambda does the polling and your code receives the records. You control the batch size, the batching window, and how errors are handled, which means you do not write polling loops yourself.

## 11: Which triggers do Lambda functions commonly use in system design?

The usual triggers are API Gateway for HTTP traffic, SQS for work queues, SNS for pub/sub fan-out, EventBridge for routing events by pattern or schedule, S3 for object created or removed events, DynamoDB Streams for change data, and Kinesis for high-volume ordered streams. Each trigger has a different delivery guarantee, retry behavior and payload shape. The design choice is mostly about which guarantees your workflow needs.

## 12: How does API Gateway invoke a Lambda function?

API Gateway forwards the HTTP request to Lambda as a synchronous invocation. With the Lambda proxy integration, the whole request (headers, path, query string and body) arrives in the event object, and your function returns an object with `statusCode`, `headers` and `body` that API Gateway turns into the HTTP response. Without proxy integration you need to map request and response fields yourself.

## 13: What is the difference between a Lambda timeout and an API Gateway timeout?

The Lambda timeout is the maximum time your function may run, configured up to 15 minutes. The API Gateway integration timeout is the maximum time API Gateway waits for the backend before it returns an error to the client, and it is about 29 seconds for typical REST and HTTP integrations. If your function runs longer than the gateway limit, the client gets an error even though the function may keep running, so long jobs should run asynchronously.

## 14: How does the memory setting affect CPU and cost?

You choose memory from 128 MB to 10,240 MB, and Lambda allocates CPU power in proportion to it. More memory means more CPU, which can make a CPU-bound function finish faster and sometimes cost the same or less overall. Memory also sets the ceiling for the function's heap, so an out-of-memory error means you need more memory, not more time.

## 15: What is the maximum execution time of a Lambda function?

A single invocation can run for up to 15 minutes. Anything that needs longer, such as a large video transcode or a multi-hour data import, should move to a different design: split the work into smaller events, use Step Functions to chain steps, or use a container service such as AWS Fargate or AWS Batch. Setting the timeout to the maximum is not a good default because a stuck function then holds its concurrency for longer.

## 16: What is the /tmp directory in Lambda and how big is it?

Each execution environment has ephemeral storage at `/tmp`. The default size is 512 MB and you can configure it up to 10,240 MB. Files written there survive across warm invocations of the same environment but disappear when Lambda recycles the environment, so you cannot rely on them as durable storage. It is useful for caching downloaded assets or for temporary files during a single invocation.

## 17: What are Lambda layers and why would you use them?

A layer is a ZIP archive or set of files that Lambda extracts into the function's environment, which lets several functions share libraries or extensions without copying them into each deployment package. Layers help when the same dependency or monitoring extension is used by many functions. Be aware that layers count toward the total unzipped size limit of the function, and that bundling dependencies with a bundler such as esbuild often gives smaller and faster functions than layers.

## 18: What are Lambda versions and aliases?

A version is an immutable snapshot of a function's code and configuration, numbered 1, 2, 3 and so on. An alias is a named pointer, such as `live` or `prod`, to one version, and it can split traffic between two versions by weight. Event sources and API integrations should point at an alias rather than the unversioned function, so you can change which code runs without changing the trigger configuration.

## 19: What is the execution role and why does every function need one?

The execution role is the IAM role that Lambda assumes when it runs your function, and the permissions on that role define what your code may call on AWS. Every function needs one at minimum to write logs to CloudWatch. Everything else, such as reading a DynamoDB table or putting a message on SQS, must be added explicitly to this role, which is where least privilege design starts.

## 20: Where do Lambda logs go by default?

Lambda writes anything your code logs to standard output or standard error into a CloudWatch Logs log group named after the function, `/aws/lambda/<function-name>`. Each execution environment writes to its own log stream. The default Node.js runtime logs plain text, so structured JSON logs, for example through Powertools Logger, are easier to query later.

## 21: What is the difference between SQS and SNS in an event-driven design?

Amazon SQS is a queue: one consumer group reads each message, and the message is kept until it is deleted after successful processing. Amazon SNS is a publish and subscribe topic: each published message is pushed to every subscriber at once, and SNS does not store it for later processing. A common design uses SNS to fan out one event to several SQS queues, so each consumer gets its own buffer and retry behavior.

## 22: What is Amazon EventBridge and how does it differ from SNS?

EventBridge is an event bus that routes events to targets based on event patterns, which match fields inside the event JSON. It also supports scheduled rules, schema discovery and routing between accounts. SNS is simpler and built around topics with subscription filters, while EventBridge is better when you want rich pattern matching, many AWS service events or a central bus shared across accounts.

## 23: What does it mean that Lambda scales by concurrency?

Concurrency is the number of executions running at the same moment. If each invocation takes one second and you receive 100 requests per second, you need about 100 concurrent executions. Lambda adds environments as needed up to your account and function limits, and each environment handles one event at a time. Scaling is therefore measured in concurrent executions, not requests per second, and that number is what you plan around.

## 24: What is a dead-letter queue in Lambda?

For asynchronous invocations, a dead-letter queue (DLQ) is an SQS queue or SNS topic that receives an event after Lambda has used all its retries and still failed. It keeps the failed event so you can inspect and replay it later. Modern designs often use on-failure destinations instead, which can carry more context about the failure, but DLQs remain common in queue-based consumers.

## 25: What is reserved concurrency?

Reserved concurrency sets a maximum number of concurrent executions for one function and also sets aside that capacity from the account pool, so other functions cannot use it. A function with reserved concurrency of 10 never runs more than 10 copies at once. Setting it to 0 stops the function from running at all, which is a quick way to pause processing during an incident.

## 26: What happens when Lambda is throttled?

Throttling means Lambda refuses to start an execution because a concurrency limit is reached. For a synchronous call such as API Gateway, the caller receives a 429 TooManyRequestsException and the design must retry or shed load. For an asynchronous call, Lambda holds the event and retries it for up to six hours by default. For an SQS event source, Lambda slows polling and the messages wait in the queue.

## 27: What is an S3 trigger, and what is a common pitfall?

An S3 event notification invokes a function when an object is created, removed or restored under a configured prefix or suffix. The common pitfall is that S3 delivers notifications at least once, and it can deliver duplicates, so the handler must be idempotent. The second pitfall is recursion: if the function writes its output into the same bucket and prefix that triggers it, every output triggers another invocation.

## 28: What is a DynamoDB Stream?

A DynamoDB Stream is an ordered log of item changes for a table: inserts, updates and deletes, optionally with the old and new item images. Records are kept for 24 hours. A Lambda function can read the stream through an event source mapping, which lets you react to data changes, update materialized views or send changes to search indexes without touching the write path of the application.

## 29: What is Amazon Kinesis Data Streams and when do you pick it over SQS?

Kinesis Data Streams is a sharded, ordered stream for high-volume event data that can be read by several consumers and replayed within a retention window, which is 24 hours by default and up to 365 days. You pick Kinesis when you need ordering within a shard, replay of old events, or several independent consumers reading the same data. SQS is simpler when you only need a work queue with per-message deletion.

## 30: What is AWS Step Functions and why use it with Lambda?

Step Functions is a managed workflow service that runs a state machine, a series of steps with branching, retries, waits, parallel branches and error handling. Lambda functions are one kind of step. The workflow owns the control flow and the state, so each Lambda function can stay small and focused on a single task, and the execution history shows exactly where a multi-step process failed.

## 31: How do Lambda functions differ from containers on ECS or Fargate?

Lambda runs short, event-triggered code with per-invocation billing and no servers to manage, and it scales to zero when idle. ECS or Fargate runs long-lived containers that handle a steady request stream, billed per running task, with no 15-minute limit and full control over the process and its ports. Lambda fits spiky or event-driven work, while containers fit steady, long-running or heavy services.

## 32: What is event-driven architecture?

In an event-driven architecture, components communicate by publishing events that describe something that happened, such as OrderPlaced or FileUploaded, and other components react to them without a direct call. This decouples producers from consumers, so you can add a new consumer without changing the producer. The trade-off is that the flow of the system is spread across many events, which makes it harder to follow and to test end to end.

## 33: What is fan-out?

Fan-out means one event is delivered to several consumers that work in parallel. In AWS this is usually done by publishing to an SNS topic or EventBridge bus that feeds several SQS queues or Lambda functions. Each consumer has its own retry behavior and failure path, so a slow or broken consumer does not block the others.

## 34: What is idempotency and why does it matter for serverless?

An idempotent operation produces the same result when it runs more than once with the same input. Serverless platforms retry failed events and sometimes deliver duplicates, so a function that charges a card or sends an email on every delivery will eventually do it twice. Designers protect side effects with an idempotency key, such as an order ID, that is recorded before or with the side effect.

## 35: What are environment variables used for, and what is a good practice?

Environment variables hold configuration such as table names, queue URLs and feature flags, so the same code runs in dev, staging and production. Do not store secrets in them in plain text, because they are visible to anyone who can read the function configuration. Store secrets in AWS Secrets Manager or SSM Parameter Store and fetch them at runtime, or reference them by name. The total size of all environment variables for a function is limited to 4 KB.

## 36: What is a Lambda function URL?

A function URL is a dedicated HTTPS endpoint attached directly to a function, without API Gateway in between. You choose whether it requires IAM authentication or is public. It suits simple webhooks or internal tools. For public APIs that need throttling, usage plans, API keys, custom domains or request validation, API Gateway is still the better fit.

## 37: How do you deploy Lambda functions with AWS CDK at a high level?

With AWS CDK v2 you define functions, queues, tables and permissions as constructs in TypeScript or JavaScript, and CDK synthesizes an AWS CloudFormation template. The `NodejsFunction` construct from `aws-cdk-lib/aws-lambda-nodejs` bundles your handler with esbuild and sets the runtime. You deploy with `cdk deploy`, which creates or updates the stack. Keeping the stack in code lets reviewers see the trigger, permission and concurrency settings in one place.

## 38: What is a container image for Lambda and when would you use it?

A Lambda container image is a Docker-compatible image up to 10 GB that Lambda runs with the runtime interface client included. It is useful when your dependencies are larger than a ZIP package allows, when you need system libraries such as a specific build of ffmpeg, or when your team already builds images for other services. The image still runs with Lambda's scaling and billing model.

## 39: What is the default Lambda concurrency quota and why does it matter?

Each AWS account and Region has a default concurrent execution quota, which is 1,000 for most accounts unless it was raised. The quota is shared by every function in the Region, so one busy function can starve the others, and the total also limits your design. You can request an increase, and reserved concurrency can protect critical functions from noisy neighbors.

## 40: Which Node.js runtime should a new Lambda project use?

Use the current long-term supported Node.js managed runtime that Lambda offers, which is `nodejs24.x` at the time of writing. Node.js 22 is still supported but moves toward its deprecation date in 2027. Newer runtimes are sometimes offered as public preview before they are generally available, and functions on preview runtimes are not covered by the standard SLA, so keep production functions on a generally available version.

## 41: What is a VPC-attached Lambda function?

A VPC-attached function runs inside your virtual private cloud, which lets it reach private resources such as RDS databases, ElastiCache clusters or internal services. Lambda creates network interfaces in your subnets to do this. Since the network interface setup was redesigned, the cold start penalty is small, but the function loses default internet access, so calls to public APIs need a NAT gateway or VPC endpoints.

## 42: What is least privilege in a Lambda context?

Least privilege means the execution role grants only the actions and resources that the function really needs, such as `dynamodb:GetItem` on one table ARN instead of `dynamodb:*` on all tables. Each function should get its own role rather than sharing a broad role across a stack. CDK's grant methods, such as `table.grantReadData(fn)`, produce narrow policies automatically.

## 43: What is a batch size in an SQS event source mapping?

The batch size is the maximum number of messages Lambda passes to one invocation, up to 10,000 for standard queues when batching window settings allow it. A larger batch reduces invocations and cost, but one failing message can cause the whole batch to be retried unless you use partial batch responses. The batching window controls how long Lambda waits to fill a batch before invoking.

## 44: What does stateless mean for Lambda, and where should state live?

A stateless function keeps nothing it needs between invocations, so any environment can process any event. State belongs in a managed store such as DynamoDB, S3, RDS or ElastiCache, or in the workflow state of Step Functions. Caching in module variables is an optimization that must always be safe to lose, because Lambda can recycle an environment at any time.

## 45: How does Lambda retry asynchronous invocations by default?

When an asynchronous invocation fails, Lambda retries it twice by default, with delays between attempts, unless the error is a throttle or a function that is not allowed to run. You can set the number of retries from 0 to 2 and the maximum event age up to 6 hours. After the last attempt the event goes to the on-failure destination or DLQ if one is configured, otherwise it is dropped.

## 46: Which logs and metrics do you check first when a Lambda function misbehaves?

Start with the CloudWatch metrics for Invocations, Errors, Throttles, Duration and ConcurrentExecutions for the function, since they show whether the problem is failure, throttling or slowness. Then open the logs for the failing request, and use the REPORT line at the end of each invocation to read the billed duration, memory used and whether the init phase took time. Traces in X-Ray show where the time was spent.

## 47: What is a Lambda destination?

A destination is a target that Lambda sends the result of an asynchronous invocation to, either on success or on failure. Targets include SQS, SNS, EventBridge, another Lambda function or Step Functions. Destinations carry the request context and the response or error, which makes them more useful for debugging than a bare DLQ. They apply only to asynchronous invocations.

## 48: What is API Gateway and what types does it offer?

Amazon API Gateway is a managed front door for HTTP and WebSocket APIs. It handles routing, authentication, throttling, request validation, and integration with Lambda or other services. REST APIs are the original type with the most features, HTTP APIs are cheaper and faster with fewer features, and WebSocket APIs keep a two-way connection open so the server can push messages to clients.

## 49: What is the difference between stateless and stateful workflows?

A stateless workflow, such as a single Lambda invocation for an HTTP request, holds no progress between calls, so a failure means the caller retries from the start. A stateful workflow records its progress, such as which step of an order has completed, so it can resume after failure. Step Functions and Lambda durable functions are the AWS options for stateful workflows.

## 50: When should you not use AWS Lambda?

Avoid Lambda for workloads that need long-running processes, very low and steady latency with no cold starts, sustained high throughput where per-request pricing becomes more expensive than a container, GPU work, or tight control over the operating system and network stack. Also avoid it when a single small server would be simpler to run. Serverless is a fit when traffic is spiky, the work is event-driven, and the team benefits from managed scaling.

# Moderate Questions (51-100)

## 51: How does partial batch failure work with SQS and Lambda?

By default, if your function throws for any message in a batch, every message in that batch returns to the queue and is processed again. To avoid this, enable `ReportBatchItemFailures` on the event source mapping and return the IDs of only the failed records. Lambda then deletes the successful messages and retries the rest. This keeps one bad message from holding back the healthy ones in the same batch.

```javascript
export const handler = async (event) => {
  const batchItemFailures = [];
  for (const record of event.Records) {
    try {
      await processOrder(JSON.parse(record.body));
    } catch (err) {
      console.error("order failed", { messageId: record.messageId, err });
      batchItemFailures.push({ itemIdentifier: record.messageId });
    }
  }
  return { batchItemFailures };
};
```

## 52: How should you set the SQS visibility timeout for a Lambda consumer?

The visibility timeout should be at least six times the function timeout, as AWS recommends for SQS event source mapping. Lambda needs room to retry on throttling and to finish the batch before a message becomes visible again. If the visibility timeout is too short, a slow batch is delivered twice while the first copy is still running, which multiplies side effects and load.

## 53: What is a redrive policy and how does it interact with Lambda?

A redrive policy on an SQS queue moves a message to a dead-letter queue after it has been received more than a set number of times, `maxReceiveCount`. When the Lambda function is the consumer, each failed attempt counts as a receive, so the redrive policy is the main way to stop poison messages from retrying forever. Set the DLQ's retention longer than the main queue so you have time to investigate and replay.

## 54: How do you fan out an SNS topic to several SQS queues with filter policies?

Subscribe each SQS queue to the SNS topic and attach a subscription filter policy, a JSON document that matches message attributes. For example, a billing queue might receive only messages where `eventType` is `invoice.paid`. The queue policy must allow the topic to send messages. This gives each consumer its own buffer, retry behavior and DLQ, and keeps the producer unaware of who is listening.

## 55: How do EventBridge rules and event patterns work?

An EventBridge rule watches an event bus and matches each event against an event pattern, a JSON object that lists the fields and values to match, such as `source` and `detail-type`. Matching events go to one or more targets, which can be Lambda, SQS, Step Functions or another bus. Patterns support prefix matching, numeric ranges and anything-but, so you can route events without writing routing code.

## 56: When would you use EventBridge Scheduler instead of a scheduled rule?

EventBridge Scheduler is the newer service for running a target at a time, on a cron or rate schedule, or once. It supports one-time schedules, time zones, flexible time windows, and very large numbers of schedules, which makes it a good fit for per-user reminders. A scheduled rule on the default bus is still valid for a small number of fixed recurring jobs, but Scheduler is the better choice when schedules are created dynamically.

## 57: How do you avoid recursive loops when a Lambda writes to the bucket that triggered it?

Write output under a different prefix than the one in the S3 notification filter, for example trigger on `uploads/` and write to `thumbnails/`. Also filter by suffix or check object metadata before processing. Some teams add a marker in the object metadata that the handler checks before doing work. Without one of these guards, each output object triggers another invocation, which can run up cost very fast.

## 58: How do DynamoDB Stream consumers handle errors?

A stream consumer processes records in order per shard, so a failing record blocks the rest of that shard until it succeeds or expires. The event source mapping can retry with a maximum retry count and maximum record age, send the failed batch details to an on-failure destination, and use bisect on function error, which splits a failing batch in half to isolate the bad record. Use partial batch responses so good records are not retried with the bad one.

## 59: How do Kinesis consumers scale with parallelization factor and shard count?

Lambda reads each shard with one invocation at a time by default. The parallelization factor, up to 10, lets Lambda run more concurrent batches per shard, but it breaks strict ordering within the shard unless you partition by key. Total throughput therefore depends on shard count times the parallelization factor. You can add shards to scale out, but a single shard is still limited in write and read throughput.

## 60: How do you choose between REST APIs and HTTP APIs in API Gateway?

HTTP APIs are cheaper and lower latency and support JWT authorizers, Lambda integrations and automatic deployments. REST APIs offer more features, such as usage plans with API keys, request validation models, response caching, AWS WAF integration and private endpoints. Choose HTTP APIs for most new serverless services, and REST APIs when you need a feature that HTTP APIs lack, such as usage plans with API keys for metered customers.

## 61: What payload limits must you design around?

API Gateway limits request and response payloads to 10 MB for REST and HTTP APIs. Asynchronous Lambda invocations accept event payloads up to 256 KB, while synchronous invocations accept up to 6 MB. Lambda environment variables are limited to 4 KB in total. SQS messages hold up to 256 KB, so large data is stored in S3 and only a pointer is sent in the message, the claim check pattern.

## 62: How do you handle work that takes longer than the API Gateway timeout?

Accept the request, put a job record in DynamoDB with status `queued`, send a message to SQS or EventBridge, and return 202 with a job ID. A worker Lambda processes the job and updates the record. The client polls a status endpoint or receives a notification through a WebSocket or webhook. This keeps the HTTP path short and makes the long work retryable.

## 63: How does reserved concurrency protect a downstream system?

Setting reserved concurrency on a function caps how many copies can run at once, so the function cannot open more connections or send more requests than the downstream can handle. For example, a function calling a third-party API with a limit of 20 requests per second can be capped at a concurrency that matches it. Excess events wait in the queue or get throttled instead of overwhelming the downstream system.

## 64: What is provisioned concurrency and when is it worth paying for?

Provisioned concurrency keeps a set number of execution environments initialized and ready, so requests on those environments skip the cold start. You configure it on an alias or version, and you pay for the provisioned environments whether they receive traffic or not. It is worth paying for when latency matches a user-facing SLO and cold starts break it, and it works well with Application Auto Scaling schedules for predictable peaks.

## 65: What practical steps reduce cold start latency for Node.js functions?

Keep the bundle small by bundling with esbuild and excluding nothing you need, avoid heavy initialization in the module scope, import only the SDK clients you use (AWS SDK v3 is modular), and increase memory because CPU scales with it. Avoid VPC attachment unless you need it, and consider arm64. Measure the init duration in the REPORT log line before and after each change.

## 66: How does bundling with esbuild affect cold starts?

Bundling merges your code and its dependencies into one or a few JavaScript files, and tree-shaking drops the unused code. This reduces the number of files Lambda must read and the size of the package it downloads, which shortens the init phase. The `NodejsFunction` construct in CDK runs esbuild for you, and the Node.js 24 runtime includes the AWS SDK v3, so you can mark it as external to shrink the bundle further.

## 67: What does SnapStart do, and does it apply to Node.js?

SnapStart takes a snapshot of an initialized execution environment and restores it for new invocations, which cuts cold start time. At the time of writing SnapStart supports Java, Python and .NET managed runtimes, not Node.js. For Node.js the practical options are provisioned concurrency, smaller bundles, and keeping initialization light. Check the official runtime support page before proposing SnapStart for a Node.js design.

## 68: How does Powertools idempotency work with DynamoDB?

The Powertools for AWS Lambda idempotency utility stores a record per idempotency key in a DynamoDB table. On the first call it writes an in-progress record, runs the handler, and saves the result. A repeated call with the same key returns the saved result instead of running the handler again, and a call that arrives while the first is still running is rejected. Records expire after a configured time to keep the table small.

```javascript
import {
  makeIdempotent,
  IdempotencyConfig,
} from "@aws-lambda-powertools/idempotency";
import { DynamoDBPersistenceLayer } from "@aws-lambda-powertools/idempotency/dynamodb";

const persistenceStore = new DynamoDBPersistenceLayer({
  tableName: process.env.IDEMPOTENCY_TABLE,
});

const chargeHandler = async (event) => {
  // charge the customer once per orderId
  return { charged: true, orderId: event.orderId };
};

export const handler = makeIdempotent(chargeHandler, {
  persistenceStore,
  config: new IdempotencyConfig({ eventKeyJmesPath: "orderId" }),
});
```

## 69: What is Powertools batch processing and how does it differ from manual handling?

The Powertools batch utility wraps the record loop for SQS, Kinesis and DynamoDB Streams. It calls your per-record function, collects failures and returns the correct partial batch response, so you do not write the try and catch loop yourself. It also reduces the chance of forgetting to report failures. Manual handling gives you full control and fewer dependencies, while the utility gives consistent behavior across many consumers.

## 70: What do the Powertools logger, tracer and metrics give you?

The logger writes structured JSON logs and adds the request ID and cold start flag to each line, which makes CloudWatch Logs Insights queries easy. The tracer adds AWS X-Ray subsegments around your SDK calls and handlers. The metrics utility writes custom metrics in the Embedded Metric Format, so CloudWatch creates metrics from the log lines without extra API calls. Together they give consistent observability across functions.

## 71: What is the difference between Step Functions Standard and Express workflows?

Standard workflows run for up to one year, deliver exactly-once execution semantics for each step, and keep a full execution history you can inspect in the console. They are priced per state transition. Express workflows run for up to five minutes and are billed per execution and duration, which suits high-volume event processing. Express is at least once, so its steps must be idempotent.

## 72: How do the Map and Parallel states support fan-out and fan-in?

The Parallel state runs a fixed set of branches at the same time and waits for all of them, returning an array of results, which is a fan-out and fan-in in one state. The Map state runs the same steps for each item in an array, with a configurable concurrency limit. The distributed Map mode reads items from S3 and starts child workflows, so it can process very large datasets while the parent workflow waits for the results.

## 73: What is the callback pattern in Step Functions with task tokens?

With the callback pattern, a state sends a task token to an external system, such as a human approval service or a third-party job, and pauses until the system calls `SendTaskSuccess` or `SendTaskFailure` with that token. The workflow does not hold a Lambda invocation open while it waits, so you do not pay for idle time. You can set a heartbeat and a timeout so a lost callback does not hang the workflow forever.

## 74: Why do Lambda functions exhaust database connections, and how does RDS Proxy help?

Each execution environment opens its own database connection, so a burst of 500 concurrent invocations can try to open 500 connections, which exceeds what a small database can handle. RDS Proxy keeps a pool of connections to the database and multiplexes many short Lambda connections onto them. The proxy also keeps connections open across cold starts and can fail over faster during a database failover.

## 75: How do you configure Lambda to work with RDS Proxy securely?

Place the proxy in the same VPC and subnets as the function, and give the function's security group access to the proxy on the database port. Store database credentials in Secrets Manager and grant the proxy's role permission to read them. For IAM database authentication, grant `rds-db:connect` to the function role. Set a short connection timeout in the function and create the client outside the handler so warm invocations reuse the connection.

## 76: How do you cache secrets and configuration without calling the API on every request?

Fetch the secret once during init or on the first call, store it in a module variable, and refresh it after a time to live. The Powertools parameters utility and the AWS Lambda extension for Parameters and Secrets provide caching and refresh. Caching cuts the cost and latency of Secrets Manager calls and avoids throttling, while the TTL ensures rotated secrets are picked up without a redeploy.

## 77: What does a VPC-attached Lambda need to reach the public internet?

The function's subnets must route outbound traffic through a NAT gateway in a public subnet, because a VPC-attached function has no public IP address. Without a NAT gateway, calls to public APIs time out. For AWS services such as S3, DynamoDB or SQS you can avoid the NAT gateway with VPC endpoints, which also keep the traffic private and often reduce cost.

## 78: How do you trace a request across API Gateway, Lambda, SQS and DynamoDB?

Enable X-Ray tracing on the API and on each function, then make sure SDK calls are instrumented so their subsegments appear in the trace. For SQS and EventBridge, the trace context may not carry across automatically, so pass a correlation ID in the message attributes or the event detail and log it in every function. Powertools Tracer and a shared correlation ID give a complete view of an asynchronous flow.

## 79: How do you debug a Lambda function that times out?

Check the REPORT line, which shows the duration and the configured timeout, then look at the logs just before the timeout for the last operation that started. Typical causes are a network call without a timeout, a connection that cannot reach a VPC resource, an unresolved promise, or a database waiting for a lock. Set SDK client timeouts and use `context.getRemainingTimeInMillis()` to stop early and return a clear error.

## 80: How do you debug throttling errors in a Lambda system?

Look at the Throttles and ConcurrentExecutions metrics for the function and the account. Check whether reserved concurrency is set too low, whether another function in the account is using most of the regional quota, or whether a burst exceeded the scaling rate. For SQS consumers, check the event source mapping's maximum concurrency setting, since throttled batches are retried and can look like slow processing.

## 81: How do aliases and weighted traffic shifting support safe deployments?

Point the API or event source at an alias, then move the alias to a new version gradually by setting a weight, for example 10 percent to the new version. Combined with CloudWatch alarms on errors and latency, a failed canary can be rolled back by changing the weight. CodeDeploy can automate this with pre- and post-traffic hooks, and the AWS SAM and CDK deployment constructs support the same canary pattern.

## 82: How do you structure a CDK stack for a Node.js Lambda with esbuild bundling?

Create a `NodejsFunction` with the entry file path, the runtime `Runtime.NODEJS_24_X`, the memory and timeout, and environment variables. Add `bundling` options such as `minify`, `sourceMap` and `externalModules` as needed. Grant permissions with methods like `table.grantReadWriteData(fn)` rather than writing raw policies. Keep the construct in the same file as the feature it belongs to, so the stack reads like the architecture.

## 83: How do you manage environment-specific configuration for Lambda?

Use one code artifact and inject configuration per environment through CDK context, stack props, or SSM parameters that the function reads at startup. Avoid building different bundles per environment, because the tested artifact should be the one you deploy. Keep the names of tables, queues and buckets in configuration, and read secrets from Secrets Manager by name rather than by value.

## 84: How do you choose the memory size for a Lambda function?

Measure the function at several memory settings with a benchmark, such as the open-source AWS Lambda Power Tuning tool, and compare duration and cost. The sweet spot is often where duration drops quickly as memory rises. Also check the max memory used in the REPORT line so you do not set memory below what the workload needs. Re-measure after code changes, because the best setting moves.

## 85: What is arm64 (Graviton) and what does it change for Lambda?

Lambda supports functions on arm64 processors built on AWS Graviton. For most Node.js workloads the price per GB-second is lower and performance is similar or better, so it is a cost win when your dependencies have arm64 builds. Native modules compiled for x86 must be rebuilt. Test the function on arm64 before switching a production alias, and deploy the change with a canary.

## 86: How do you implement fan-out and fan-in without Step Functions?

Use a coordinator record in DynamoDB. The producer writes a batch record with a count of expected items, and each worker decrements an atomic counter with `ADD` after it finishes its item and writes its result. The worker that brings the counter to zero triggers the aggregation step, for example by sending a message to SQS. Conditional writes make the counter safe under retries, but Step Functions is simpler when the steps and retries are complex.

## 87: What is the transactional outbox pattern and how does it apply to serverless?

The outbox pattern writes the business data and an event record in the same DynamoDB transaction, so the state change and the event cannot diverge. A stream consumer, such as a Lambda on DynamoDB Streams, reads the event record and publishes it to EventBridge or SNS. This avoids the case where the database write succeeds but the publish fails, or the reverse.

## 88: How do you ingest webhooks safely with Lambda?

Verify the provider's signature on the raw request body before parsing it, since parsing can change the bytes. Respond quickly with a 200 after validating and storing the raw event, for example in S3 or an SQS queue, and process the event asynchronously. Deduplicate on the provider's event ID, because webhook providers retry on timeouts. Keep the endpoint's rate limits and body size limits in API Gateway.

## 89: How do you test Lambda handlers locally and in CI?

Keep the business logic in plain functions that take inputs and return outputs, and test them with a unit test runner such as Vitest or Jest without AWS calls. Use the AWS SDK clients through dependency injection so tests can replace them. For integration tests, use LocalStack or a deployed test stack in a separate account. AWS SAM CLI can invoke a handler locally with a sample event.

## 90: How do you scope IAM permissions for many functions in one stack?

Give each function its own execution role generated by the CDK grant methods, and scope each grant to one resource ARN, not to wildcards. Use resource-level conditions where possible, such as a condition on the table name prefix. Review the generated policies with `cdk diff` or the IAM Access Analyzer policy check, and keep a service-specific boundary policy for the account if the organization requires one.

## 91: How do you encrypt Lambda data at rest and in transit?

Enable TLS for every connection, which AWS SDK clients use by default. Encrypt environment variables with a customer managed KMS key if they hold sensitive values, and encrypt the data stores the function uses, such as DynamoDB, S3 and SQS, with KMS. Function code and layers are encrypted at rest by Lambda. Restrict KMS key policies so only the execution role can decrypt.

## 92: How do you keep event order when processing with Lambda?

Use SQS FIFO queues with a message group ID per entity, such as an order ID, so messages in a group are delivered in order and one group does not block the others. For Kinesis, partition keys keep related events on the same shard, and Lambda processes each shard in order unless you raise the parallelization factor. Standard SQS and SNS give no ordering guarantee, so design the consumer to tolerate out-of-order events.

## 93: How do you handle schema changes in events that many Lambdas consume?

Add fields in a backward-compatible way, and version the event type, for example `OrderPlaced.v2`, when a change breaks consumers. Publish the schema in the EventBridge schema registry or in a shared repository, and have consumers ignore unknown fields. Roll out the new version by having the producer publish both versions for a period, then retire the old one after every consumer has migrated.

## 94: How do you send a Lambda's output to another system without polling?

Use a push-based integration: publish the result to an SNS topic, EventBridge bus or SQS queue, or call an HTTP endpoint through a destination. Lambda destinations for asynchronous invocations and EventBridge Pipes can connect sources to targets without custom code. Polling wastes invocations and cost, so pushing the result as an event is the usual design.

## 95: How do you implement rate limiting in an API built on API Gateway and Lambda?

API Gateway usage plans with API keys set per-client request rates and quotas, and REST APIs also support throttling settings per method. For custom logic, such as limits per user or per tenant, store counters in DynamoDB with an atomic update and a TTL, or use a token bucket in ElastiCache. Return 429 with a Retry-After header when a client is over its limit.

## 96: How do you process large S3 uploads in Lambda?

Do not load a large object into memory. Stream it from S3 with a `GetObject` body stream and process chunks, or use a presigned URL that lets the client upload directly to S3 so the file never passes through your function. For files beyond what Lambda can handle in 15 minutes or 10 GB of memory, run the work in a Fargate task or AWS Batch and let Lambda only start it.

## 97: How do you authenticate API Gateway requests to Lambda?

For HTTP APIs, a JWT authorizer validates tokens from Amazon Cognito or another OpenID Connect provider without invoking Lambda. For custom authorization logic, use a Lambda authorizer that checks an API key or token and returns an IAM policy or a simple response. Pass the user identity from the authorizer context to the function, and never trust a user ID in the request body.

## 98: What is a Lambda authorizer and how does its caching work?

A Lambda authorizer is a function that API Gateway calls to decide whether a request is allowed. It returns an IAM policy or, for HTTP APIs, a simple allow or deny response. API Gateway caches the result per identity source, such as an authorization header, for a configured TTL. Caching reduces calls to the authorizer, but a short TTL is needed when permissions can change quickly.

## 99: How do you run a scheduled batch job with Lambda and Step Functions?

A scheduled rule or EventBridge Scheduler starts a Step Functions workflow. The first step lists the work, such as the pages of records or the S3 prefixes to process, and a Map state runs one Lambda per item with a concurrency limit. A final step writes a summary and sends a notification. The workflow history shows which items failed, and retries are set per state.

## 100: How do you calculate the cost of a Lambda workload?

Multiply the number of invocations by the per-request price, then add the compute cost, which is the memory size in GB times the billed duration in seconds times the price per GB-second. Remember that the architecture (x86 or arm64) changes the price, and that data transfer, API Gateway, SQS, DynamoDB and CloudWatch Logs all add their own charges. Compare the monthly total with a container or a steady server at your expected traffic.

# Advanced Questions (101-150)

## 101: How does a Lambda execution environment work under the hood?

Each execution environment runs in a lightweight Firecracker microVM on AWS infrastructure, with its own kernel boundary, and runs one function's code with its runtime. Lambda freezes the environment between invocations and thaws it for the next event, which is why background threads and open sockets behave unexpectedly after a pause. Environments are recycled after a period of inactivity or when Lambda updates the runtime, so no state in them can be trusted.

## 102: What happens during the init phase, and how is it billed?

The init phase runs the code outside the handler and loads the runtime, and it is the cold start part of the request. Lambda bills the init phase for on-demand functions as well, so a slow module load costs money on every new environment, not only in latency. Keep module-level work small, and check the Init Duration value in the REPORT line when you optimize.

## 103: How does Lambda scale out, and what limits the scale-out rate?

Lambda adds execution environments for a function as demand rises, with a scale-out rate that is limited per function, roughly 1,000 new environments every 10 seconds at the time of writing. The regional concurrency quota is the other limit. A sudden burst above the rate causes throttling on synchronous calls. Designs with bursty traffic should put a queue in front of the function so the queue absorbs the spike.

## 104: How do you estimate the concurrency a workload needs?

Use Little's law: concurrency equals arrival rate multiplied by average duration. A function that receives 300 requests per second and averages 0.5 seconds needs about 150 concurrent executions. Add headroom for p99 duration, retries and peak-to-average ratio, then compare with the regional quota and any reserved concurrency. Re-check the estimate after each change in duration, because a slow downstream dependency raises concurrency for the same traffic.

## 105: How do you design backpressure between SQS, Lambda and a database?

Set the SQS event source mapping's maximum concurrency to a value the database can handle, so Lambda polls only as fast as the database can absorb. Messages wait in the queue, which is the buffer. Monitor the queue's approximate age of the oldest message to detect lag. Keep the batch size small enough that one batch finishes within the visibility timeout, and let the database connection pool, not the function count, set the real limit.

## 106: How do you handle poison messages at scale?

A poison message always fails, so it should not retry forever. Use a redrive policy with a small `maxReceiveCount` to move it to a DLQ, and alert on DLQ depth. Log the message ID and a summary of the failure for each attempt. Build a replay tool that reads from the DLQ after a fix is deployed, and make sure the replay path goes through the same idempotency checks as the normal path.

## 107: Is exactly-once processing possible with Lambda?

Delivery in most AWS event sources is at least once, so exactly-once processing is not guaranteed by the platform. What you can achieve is exactly-once effect: the side effect happens once even if the message is processed several times. This comes from idempotency keys with conditional writes, deduplication in FIFO queues over a short window, and Step Functions Standard, which gives exactly-once execution of each state. Design the business effect, not the delivery, to be unique.

## 108: How do you design an idempotency key and its TTL?

A good key is a stable business identifier, such as a payment ID or the provider's event ID, not a generated UUID per delivery, because a new UUID defeats the purpose. Combine it with the operation name so one event can drive two different side effects. The TTL should be longer than the longest retry window, including DLQ replay, and records should be deleted after it. Store the response in the record so repeated calls return the same result.

## 109: How do you implement saga compensation with Step Functions?

Model each business step as a Lambda task with a matching compensating task, such as ReserveInventory and ReleaseInventory. Use a Catch on each step to route a failure into a compensation chain that undoes the completed steps in reverse order. Keep compensations idempotent, since they can also be retried. Record the saga's state in the execution history or a table so operators can see which steps were compensated.

## 110: What are durable functions in Lambda and when would you use them over Step Functions?

Lambda durable functions let a single function save checkpoints and suspend itself while it waits for a timer or an external event, then resume from the last checkpoint without paying for idle time. They reached general availability in December 2025 on the Node.js 22 and 24 runtimes. Use them when the workflow logic is code-heavy and naturally sequential, and Step Functions when you want a visual state machine, service integrations without code, or a shared orchestration across many teams. Check the supported runtime list before committing, since preview runtimes are not covered by the standard SLA.

## 111: What are the cost trade-offs between Step Functions Standard and Express at high volume?

Standard charges per state transition, which becomes expensive for workflows with many steps running millions of times a day, but it gives a long-running, auditable history. Express charges per execution and the duration and memory used, so it is much cheaper for high-volume short flows, but you give up the exactly-once step semantics and the built-in execution history. A common choice is Express for the high-volume ingestion path and Standard for the single long business process it triggers.

## 112: How do you design a multi-region serverless application?

Deploy the same stack, including API Gateway, Lambda and the data stores, to two or more Regions with infrastructure as code. Route users with latency-based or health-checked DNS in Route 53, or with a global accelerator. Choose the data layer first: DynamoDB global tables give multi-active writes with last writer wins conflict resolution, while a relational database usually has one writer Region. Keep event buses regional and replicate only the events that other Regions need.

## 113: How do you handle conflicting writes in multi-region DynamoDB designs?

DynamoDB global tables resolve concurrent writes to the same item by last writer wins, based on the time of the write. That is safe for independent records, such as user profile fields updated from one Region, but it can lose updates on counters or shared state. Use conditional writes and version numbers within a Region, route writes for a given entity to a home Region, or model the data as append-only events and derive state from them.

## 114: How do you plan failover for API Gateway and Lambda during a regional outage?

Put the API under a custom domain with health-checked DNS records in Route 53 that point to the regional endpoints, so traffic shifts when the primary Region fails its health check. Test the failover path regularly, because cached DNS and client retries affect recovery time. Make sure the data is replicated and that the secondary Region has the secrets, parameters and KMS keys it needs, since those are regional resources.

## 115: How do you design a disaster recovery plan for serverless?

Start with recovery time and recovery point objectives for each workflow. For a warm standby, deploy the stack in a second Region and keep data replicated with DynamoDB global tables or S3 cross-Region replication. For a cold standby, keep the infrastructure code and backups, and rebuild on demand. Also back up the event sources, such as queue contents and EventBridge rules, and run a failover drill with a checklist.

## 116: How would you design an image processing pipeline on Lambda?

A user uploads to an S3 prefix with a presigned URL, which triggers an S3 notification to an SQS queue. A Lambda consumer reads each message, downloads the image, generates thumbnails with a library such as sharp, and writes them to a separate prefix. A DynamoDB table records the status per image, and a DLQ captures repeated failures. Large or slow jobs, such as video, go to Fargate or AWS Batch, and the queue absorbs upload bursts.

```javascript
export const handler = async (event) => {
  for (const record of event.Records) {
    const s3Event = JSON.parse(record.body); // S3 notification delivered through SQS
    for (const s3Record of s3Event.Records ?? []) {
      const bucket = s3Record.s3.bucket.name;
      const key = decodeURIComponent(
        s3Record.s3.object.key.replace(/\+/g, " "),
      );
      if (!key.startsWith("uploads/")) continue; // guard against loops
      await makeThumbnails(bucket, key); // writes to thumbnails/ only
    }
  }
};
```

The trade-offs are memory and time limits for large images, the cost of many small invocations, and the need to make thumbnail writes idempotent by using a deterministic output key.

## 117: How would you design a webhook ingestion system for high volume?

The API Gateway endpoint validates the signature and size, writes the raw payload to S3 and a metadata record to DynamoDB keyed by the provider's event ID, then sends a message to SQS and returns 200 quickly. Workers process the queue with idempotency checks and a DLQ. Keep the raw payloads so you can replay after a bug fix. Add per-source rate limits, alert on signature failures, and make the provider-facing response independent of downstream processing.

## 118: How would you design a real-time notification system with WebSockets on API Gateway?

Store each connection ID with the user ID in a DynamoDB table, updated by the `$connect` and `$disconnect` routes. When an event occurs, a Lambda reads the user's connection IDs and sends data with the API Gateway Management API `PostToConnection` call. Handle `GoneException` by deleting stale connections. Connections last up to two hours, so clients must reconnect and re-sync missed events from a store rather than relying on the socket alone.

## 119: How do you stream and process events with Kinesis and Lambda at scale?

Choose a partition key with high cardinality so writes spread across shards, and size the shard count to the write rate. Lambda reads each shard in order, with a parallelization factor and a batch size that balance throughput with latency. Use bisect on error, a retry limit and an on-failure destination so one bad record cannot stall a shard forever. Watch the iterator age metric to see when consumers fall behind.

## 120: What are the failure modes of a Lambda timeout in the middle of a multi-write operation?

A timeout stops the function without giving it a chance to clean up, so a write that completed before the timeout is kept and the next write never happens. The retry then runs the whole function again, so the first write may be repeated. Protect the sequence with a transaction where the stores allow it, such as DynamoDB TransactWriteItems, or make each write idempotent and record progress so a retry can resume from the last completed step.

## 121: How do you make a Lambda function resilient to throttling from a third-party API?

Use exponential backoff with jitter for retryable errors such as 429 and 503, and honor any Retry-After header. Limit the function's concurrency with reserved concurrency or the SQS maximum concurrency so requests arrive at a sustainable rate. Set SDK and HTTP client timeouts shorter than the function timeout, and use a circuit breaker to stop calls when the provider is failing, putting work back on the queue instead.

## 122: What is a retry storm and how do you prevent it?

A retry storm happens when many clients or consumers retry at the same time after a failure, multiplying the load on the component that is already struggling. In serverless systems it can come from SQS redelivering a large batch, API clients retrying without jitter, or asynchronous retries piling up behind a throttled function. Prevent it with exponential backoff and jitter, a bounded retry count, a DLQ, and concurrency limits that protect the downstream system.

## 123: How do you design least privilege IAM for a function that reads one table and writes one S3 prefix?

Give the function a dedicated role with `dynamodb:GetItem` and `dynamodb:Query` on the table ARN and its indexes, and `s3:PutObject` on the bucket ARN with the prefix as a resource path, for example `arn:aws:s3:::bucket/output/*`. Add a KMS decrypt permission only for the specific key, and a `logs` permission scoped to its own log group. Confirm the result with IAM Access Analyzer and by testing that the function fails on any other resource.

## 124: What are the main security risks of Lambda and how do you mitigate them?

The main risks are over-broad execution roles, secrets in environment variables or code, injection through event fields, vulnerable dependencies, and public function URLs or APIs without authentication. Mitigate with least privilege roles, secrets in Secrets Manager, input validation at the edge with API Gateway models and the handler, dependency scanning in CI, and auth on every entry point. Also enable CloudTrail data events for critical resources and alerts on unusual invocations.

## 125: What is the confused deputy problem for Lambda and how do you prevent it?

A confused deputy happens when a service uses its own permissions on behalf of another party that should not have access. For example, a Lambda resource policy that lets any S3 bucket invoke the function can be abused by another account's bucket. Prevent it by scoping resource policies to the exact source ARN and source account with `aws:SourceArn` and `aws:SourceAccount` conditions, and by avoiding wildcard principals on function permissions.

## 126: How do you protect API Gateway endpoints built on Lambda from abuse?

Combine several layers: AWS WAF rules on REST APIs or the regional endpoint for IP-based and bot rules, usage plans or per-route throttling in API Gateway, and authentication on every route. Validate request size and shape at the gateway, so oversized or malformed requests never invoke Lambda and cost nothing beyond the gateway request. Alert on sudden changes in request count and on the 4xx and 5xx rates.

## 127: How do you rotate secrets for Lambda functions that use RDS?

Enable automatic rotation in Secrets Manager using the managed rotation Lambda for RDS. Rotation changes the password in the database and in the secret. Functions must fetch the secret again after a failed login, not only once at init, so the cache has a TTL or refreshes on authentication errors. With RDS Proxy and IAM authentication, you can avoid long-lived passwords in the function entirely.

## 128: How do you isolate tenants in a multi-tenant serverless SaaS?

Choose between a pooled model, where all tenants share functions and tables with tenant IDs in keys and policies, and a silo model, where each tenant has its own stack or account. In a pooled model, pass the tenant ID from the verified token into every data access, and use IAM policy conditions with leading key values to restrict DynamoDB access to one tenant's items. Use per-tenant concurrency limits so one tenant cannot starve others, and track cost per tenant with tags.

## 129: How do you observe a serverless system at scale without drowning in logs?

Log structured events at the right level, and sample debug logs for a small percentage of requests. Emit business and latency metrics with the Embedded Metric Format or Powertools metrics, so dashboards do not need to query logs. Use distributed tracing with X-Ray or OpenTelemetry and keep the trace sample rate reasonable. Set log retention per log group, because CloudWatch Logs cost grows with volume and old logs rarely matter.

## 130: How do you control cost for a high-volume Lambda workload?

Measure the cost per business unit, such as per order or per thousand events. Reduce billed duration by removing wait time, batching small events, and avoiding repeated SDK work. Move to arm64, right-size memory with measurements, and avoid unnecessary cross-AZ or NAT traffic. Check the downstream costs too, since API Gateway, SQS, DynamoDB and CloudWatch Logs often cost more than the compute at scale. Set budgets and anomaly alerts.

## 131: When would you choose Fargate over Lambda, and how do you justify it?

Choose Fargate when the workload runs for many minutes or hours, needs steady high throughput, holds long-lived connections, depends on a large in-memory cache, or needs a specific runtime and networking setup. Justify it with a cost model that compares the monthly Lambda bill at expected concurrency with the Fargate bill for the average number of tasks, plus the operational effort. A common answer is Lambda for the bursty edge and Fargate for the steady core.

## 132: How do you migrate a monolith to serverless without a big bang rewrite?

Use the strangler fig pattern: put an API Gateway in front of the monolith, then route one path at a time to new Lambda-based services. Start with the parts that have clear boundaries and high change rates, such as webhooks, image processing or notifications. Share data through events and an anti-corruption layer so the new services do not depend on the monolith's schema. Retire the old route only after the new one has run in production with the same behavior.

## 133: How do you evolve event contracts across producers and consumers?

Treat events as public APIs. Use a schema for each event type, add optional fields only, and never change the meaning of an existing field. When a breaking change is needed, publish a new event version and let the producer emit both during the transition. Consumers should ignore unknown fields and fail loudly on unknown versions. A schema registry and contract tests in CI catch breaking changes before they reach production.

## 134: How do you avoid DynamoDB hot partitions caused by Lambda writes?

A hot partition appears when many concurrent Lambdas write to the same partition key, such as a global counter or a status item for a popular entity, and the write rate exceeds the per-partition limit. Spread the writes by adding a random or calculated suffix to the key and aggregate later, or use sharded counters. Use batch writes where they fit, and watch the throttled request metrics and the table's contributor insights for hot keys.

## 135: How do you protect a relational database from a Lambda fleet that scales to thousands of executions?

Set reserved concurrency on the function to match the database's safe connection budget, and use RDS Proxy to pool connections. Keep each execution's connection count to one, close idle connections, and set statement timeouts so slow queries do not hold connections. For heavy reads, use read replicas through the proxy's read-only endpoint. For sustained write bursts, put a queue between the producers and the database and let the consumers drain it at a fixed rate.

## 136: How do you design a scheduled job that must run exactly once per day?

EventBridge Scheduler is at least once for the trigger, so the job itself must be idempotent. Give each run a business key, such as the date and the job name, and claim it with a conditional write in DynamoDB before doing any work. A second trigger for the same date finds the claim and exits. Record the run status and alert when a run is missing or fails, and make the claim expire if a run dies halfway.

## 137: How would you design a notification system for email, SMS and push on serverless?

Producers publish a notification intent event to EventBridge with the user ID, channel preferences and content reference. A router Lambda checks preferences, rate limits and quiet hours in DynamoDB and fans out to per-channel SQS queues. Each channel worker calls the provider, handles its own retries and bounce or opt-out events, and writes delivery status back to a table. Idempotency keys prevent duplicate sends when a provider call times out.

## 138: How would you design a URL shortener on serverless?

API Gateway handles the redirect route. A Lambda reads the short code from a DynamoDB table with a single-key `GetItem` and returns a 301 or 302 redirect, with CloudFront in front to cache popular links. Creation uses a generated code with a conditional write to avoid collisions, and click counts go through an asynchronous path, such as Kinesis, so the redirect path stays fast. Plan the code length for the expected number of links and the cache TTL for link updates.

## 139: How would you design a rate limiter with Lambda and DynamoDB?

Store a counter per client and time window with an atomic `ADD` update, and use a conditional expression to reject requests over the limit. Set a TTL on each window item so old windows are deleted automatically. A token bucket is more accurate for bursts and can be stored as an item with the last refill time and tokens. Accept that DynamoDB adds latency and cost per check, so cache decisions briefly or use API Gateway usage plans for coarse limits.

## 140: How do you route events across accounts with EventBridge?

Create a central event bus in a shared or security account and grant the producing accounts permission to put events on it with a bus resource policy. Consumers create rules on the central bus that forward matching events to their own bus or target in their account. Keep the event schema in the registry, and restrict which accounts may publish to which source names to avoid spoofing.

## 141: How do you prevent duplicate side effects when a Lambda is retried after partial success?

Split the work into steps that each have a stable idempotency key and record each completed step, such as a payment capture ID or an email send ID, before moving on. On retry, the handler checks the recorded steps and skips the ones already done. For calls to external systems that accept idempotency keys, such as Stripe, pass the business key so the provider deduplicates too. Make the record write conditional so two concurrent retries do not both run the step.

## 142: How do you use chaos testing for serverless systems?

Inject faults at the boundaries you depend on: make a downstream API return 500 or add latency, reject DynamoDB requests with throttling, drop SQS messages to a DLQ, or cut a function's concurrency to zero. Tools such as the AWS Fault Injection Service can stop Lambda functions or throttle them in a controlled experiment. Define a steady-state metric, such as the success rate, run the experiment in a non-production account first, and confirm that retries, DLQs and alarms behave as designed.

## 143: How do you request and manage Lambda quotas as a product grows?

Track concurrent executions, API Gateway request rates, DynamoDB capacity and SQS throughput against their quotas in dashboards. Request increases through Service Quotas before launches, with a forecast of peak traffic and the expected growth. Protect the critical functions with reserved concurrency so an increase elsewhere does not starve them, and split workloads across accounts when a single account reaches a limit that cannot be raised.

## 144: How do you design an ETL pipeline on Lambda and Step Functions for large datasets?

Use Step Functions with a Map state that reads a manifest of S3 objects or partitions and processes them with a concurrency limit. Each Lambda reads one object, transforms it in a stream and writes output in a partitioned layout, such as Parquet under a date prefix. A final step updates the catalog and publishes a completion event. Keep each step idempotent, store failures in a DLQ-like list for reprocessing, and move any single-file step that exceeds the Lambda limits to AWS Glue or a container task.

## 145: What are the limits of Lambda for long-running or CPU-heavy tasks, and what are the alternatives?

Lambda stops at 15 minutes and 10 GB of memory, has ephemeral storage limits and cannot use GPUs, so long-running or heavy compute is a poor fit. The alternatives are AWS Batch for queued compute jobs on containers or spot instances, Fargate for long-running container tasks triggered by events, and ECS on EC2 for dense steady workloads. Use Step Functions to start those tasks and wait for their completion, so the orchestration stays serverless even when the compute is not.

## 146: How do you design observability for asynchronous workflows where one request spans many events?

Create a correlation ID at the edge and carry it in every event's metadata and every log line. Store a workflow record per business ID in a table with status and timestamps, so you can answer what happened to one order. Use X-Ray or OpenTelemetry where the trace context propagates, and add links between traces for events, since a single trace cannot cover an event that runs later. Build dashboards on the queue age and end-to-end lead time, not only on per-function errors.

## 147: How do you handle a multi-step order flow that involves payments, inventory and email?

Use a Step Functions Standard workflow with a state for each step: reserve inventory, authorize the payment, confirm the order, then send the email. Each step calls a Lambda with an idempotency key based on the order ID, and each failure routes to compensation steps that release the inventory or void the authorization. Send the confirmation email after the order is committed, through an event, so a failed email does not roll back a paid order.

## 148: How do you choose between SQS, SNS, EventBridge and Kinesis in a design review?

Use SQS for a work queue with one consumer group and per-message retries. Use SNS for fan-out to several subscribers with simple filters and push delivery. Use EventBridge when you need rich content-based routing, scheduled events, many AWS sources, or cross-account buses. Use Kinesis for ordered, replayable, high-volume streams with several independent readers. Many designs combine them, such as EventBridge routing into SQS queues per consumer.

## 149: How do you design an audit log pipeline on serverless?

Capture audit events at the source, such as CloudTrail for AWS API calls and an application event for business actions, and publish them to a Kinesis Data Firehose stream or an EventBridge bus. Firehose writes compressed, partitioned files to an S3 bucket with Object Lock enabled, which prevents deletion for a retention period. Encrypt with a KMS key, restrict who can read the bucket, and query the files with Athena. Add an integrity check, such as a hash chain or periodic digests, when the audit trail must be tamper evident.

## 150: A product team reports random 5-second latency spikes in a Lambda API. How do you investigate and fix it?

First confirm the spikes in the metrics: compare p50 and p99 latency, and check whether the spikes line up with cold starts using the init duration in the logs or X-Ray. If they do, reduce the bundle size, move initialization out of the critical path, and consider provisioned concurrency for the user-facing alias. If they do not, look at downstream calls, VPC connection setup, connection pool exhaustion and throttling retries in the SDK. Fix the cause shown by the traces, then confirm the p99 with a load test that matches production traffic.
