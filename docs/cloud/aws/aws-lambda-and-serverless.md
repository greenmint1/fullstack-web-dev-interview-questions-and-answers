# AWS Lambda and Serverless Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target AWS Lambda as it works today, including the current managed Node.js and Python runtimes. Code examples use JavaScript and Node.js with the AWS SDK for JavaScript v3.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AWS Lambda?](#1-what-is-aws-lambda)
- [2: What does serverless mean?](#2-what-does-serverless-mean)
- [3: What is a Function-as-a-Service (FaaS)?](#3-what-is-a-function-as-a-service-faas)
- [4: What is a Lambda function handler?](#4-what-is-a-lambda-function-handler)
- [5: What are the event and context arguments in a Lambda handler?](#5-what-are-the-event-and-context-arguments-in-a-lambda-handler)
- [6: Which languages does Lambda support?](#6-which-languages-does-lambda-support)
- [7: What is a Lambda runtime?](#7-what-is-a-lambda-runtime)
- [8: Which Node.js runtimes are available in Lambda?](#8-which-nodejs-runtimes-are-available-in-lambda)
- [9: What is a cold start?](#9-what-is-a-cold-start)
- [10: What is the difference between a cold start and a warm start?](#10-what-is-the-difference-between-a-cold-start-and-a-warm-start)
- [11: How is Lambda billed?](#11-how-is-lambda-billed)
- [12: How much memory can a Lambda function use?](#12-how-much-memory-can-a-lambda-function-use)
- [13: What is the maximum timeout for a Lambda function?](#13-what-is-the-maximum-timeout-for-a-lambda-function)
- [14: Where can Lambda code write temporary files?](#14-where-can-lambda-code-write-temporary-files)
- [15: What are environment variables in Lambda?](#15-what-are-environment-variables-in-lambda)
- [16: How do you read an environment variable in a Node.js Lambda?](#16-how-do-you-read-an-environment-variable-in-a-nodejs-lambda)
- [17: What is the execution role of a Lambda function?](#17-what-is-the-execution-role-of-a-lambda-function)
- [18: What is a resource-based policy on a Lambda function?](#18-what-is-a-resource-based-policy-on-a-lambda-function)
- [19: Where do Lambda logs go?](#19-where-do-lambda-logs-go)
- [20: How do you write a log line in a Lambda function?](#20-how-do-you-write-a-log-line-in-a-lambda-function)
- [21: How do you invoke a Lambda function?](#21-how-do-you-invoke-a-lambda-function)
- [22: What is the difference between synchronous and asynchronous invocation?](#22-what-is-the-difference-between-synchronous-and-asynchronous-invocation)
- [23: What is an event source mapping?](#23-what-is-an-event-source-mapping)
- [24: What is a common trigger for a Lambda function?](#24-what-is-a-common-trigger-for-a-lambda-function)
- [25: How do you run a Lambda function on a schedule?](#25-how-do-you-run-a-lambda-function-on-a-schedule)
- [26: What is an API Gateway proxy integration response?](#26-what-is-an-api-gateway-proxy-integration-response)
- [27: What is a Lambda function URL?](#27-what-is-a-lambda-function-url)
- [28: What is a Lambda layer?](#28-what-is-a-lambda-layer)
- [29: What is a deployment package?](#29-what-is-a-deployment-package)
- [30: Does the Node.js Lambda runtime include the AWS SDK?](#30-does-the-nodejs-lambda-runtime-include-the-aws-sdk)
- [31: How do you call another AWS service from a Node.js Lambda?](#31-how-do-you-call-another-aws-service-from-a-nodejs-lambda)
- [32: What is the difference between a container image and a ZIP package for Lambda?](#32-what-is-the-difference-between-a-container-image-and-a-zip-package-for-lambda)
- [33: What is a Lambda version?](#33-what-is-a-lambda-version)
- [34: What is a Lambda alias?](#34-what-is-a-lambda-alias)
- [35: What is the purpose of the context object's remaining time method?](#35-what-is-the-purpose-of-the-context-objects-remaining-time-method)
- [36: What happens when a Lambda function throws an error?](#36-what-happens-when-a-lambda-function-throws-an-error)
- [37: How do you return a value from an asynchronous Node.js handler?](#37-how-do-you-return-a-value-from-an-asynchronous-nodejs-handler)
- [38: What is the difference between a CommonJS and an ES module handler in Node.js?](#38-what-is-the-difference-between-a-commonjs-and-an-es-module-handler-in-nodejs)
- [39: How do you test a Lambda function locally?](#39-how-do-you-test-a-lambda-function-locally)
- [40: What is AWS SAM?](#40-what-is-aws-sam)
- [41: What is the AWS CDK and how does it relate to Lambda?](#41-what-is-the-aws-cdk-and-how-does-it-relate-to-lambda)
- [42: What is the Serverless Framework?](#42-what-is-the-serverless-framework)
- [43: What is a Lambda concurrency limit?](#43-what-is-a-lambda-concurrency-limit)
- [44: What is a reserved concurrency setting?](#44-what-is-a-reserved-concurrency-setting)
- [45: What is provisioned concurrency?](#45-what-is-provisioned-concurrency)
- [46: How do you pass data from one Lambda function to another?](#46-how-do-you-pass-data-from-one-lambda-function-to-another)
- [47: What is the AWS Lambda console test event?](#47-what-is-the-aws-lambda-console-test-event)
- [48: What is the Lambda pricing free tier?](#48-what-is-the-lambda-pricing-free-tier)
- [49: Can a Lambda function run inside a VPC?](#49-can-a-lambda-function-run-inside-a-vpc)
- [50: What is the basic structure of a Lambda Node.js project?](#50-what-is-the-basic-structure-of-a-lambda-nodejs-project)

### Moderate Questions (51-100)

- [51: How do you apply least privilege to a Lambda execution role?](#51-how-do-you-apply-least-privilege-to-a-lambda-execution-role)
- [52: How do you read a DynamoDB item from a Lambda function in Node.js?](#52-how-do-you-read-a-dynamodb-item-from-a-lambda-function-in-nodejs)
- [53: What is partial batch response for SQS?](#53-what-is-partial-batch-response-for-sqs)
- [54: Why should the SQS visibility timeout be longer than the Lambda timeout?](#54-why-should-the-sqs-visibility-timeout-be-longer-than-the-lambda-timeout)
- [55: What is a dead-letter queue for Lambda?](#55-what-is-a-dead-letter-queue-for-lambda)
- [56: What are Lambda destinations?](#56-what-are-lambda-destinations)
- [57: What is idempotency and why does it matter for Lambda?](#57-what-is-idempotency-and-why-does-it-matter-for-lambda)
- [58: How do you make a DynamoDB write idempotent?](#58-how-do-you-make-a-dynamodb-write-idempotent)
- [59: What is AWS Lambda Powertools for TypeScript?](#59-what-is-aws-lambda-powertools-for-typescript)
- [60: How do you reuse an SDK client across invocations?](#60-how-do-you-reuse-an-sdk-client-across-invocations)
- [61: How do you manage database connections from many Lambda invocations?](#61-how-do-you-manage-database-connections-from-many-lambda-invocations)
- [62: How should a Lambda function read secrets?](#62-how-should-a-lambda-function-read-secrets)
- [63: How do you read a secret in Node.js using Secrets Manager?](#63-how-do-you-read-a-secret-in-nodejs-using-secrets-manager)
- [64: Why is a Lambda in a VPC slower to start than one outside a VPC?](#64-why-is-a-lambda-in-a-vpc-slower-to-start-than-one-outside-a-vpc)
- [65: What are VPC endpoints used for with Lambda?](#65-what-are-vpc-endpoints-used-for-with-lambda)
- [66: How do you reduce Lambda cold starts?](#66-how-do-you-reduce-lambda-cold-starts)
- [67: What is Lambda SnapStart?](#67-what-is-lambda-snapstart)
- [68: How do you bundle a Node.js Lambda function?](#68-how-do-you-bundle-a-nodejs-lambda-function)
- [69: What is the difference between x86_64 and arm64 for Lambda?](#69-what-is-the-difference-between-x86_64-and-arm64-for-lambda)
- [70: How do you add tracing to a Lambda function?](#70-how-do-you-add-tracing-to-a-lambda-function)
- [71: Which CloudWatch metrics should you watch for Lambda?](#71-which-cloudwatch-metrics-should-you-watch-for-lambda)
- [72: What is a Lambda throttle?](#72-what-is-a-lambda-throttle)
- [73: How does Lambda scale with SQS?](#73-how-does-lambda-scale-with-sqs)
- [74: What is the batch size setting for an event source mapping?](#74-what-is-the-batch-size-setting-for-an-event-source-mapping)
- [75: How do you handle a Kinesis or DynamoDB stream that keeps failing on one record?](#75-how-do-you-handle-a-kinesis-or-dynamodb-stream-that-keeps-failing-on-one-record)
- [76: Can a Lambda function be triggered by API Gateway with a timeout longer than 29 seconds?](#76-can-a-lambda-function-be-triggered-by-api-gateway-with-a-timeout-longer-than-29-seconds)
- [77: When do you choose API Gateway over a Lambda function URL?](#77-when-do-you-choose-api-gateway-over-a-lambda-function-url)
- [78: How do you handle CORS with a Lambda proxy integration?](#78-how-do-you-handle-cors-with-a-lambda-proxy-integration)
- [79: What is a Lambda authorizer?](#79-what-is-a-lambda-authorizer)
- [80: How do you handle an S3 event in Lambda?](#80-how-do-you-handle-an-s3-event-in-lambda)
- [81: Can an S3 event trigger a loop of Lambda calls?](#81-can-an-s3-event-trigger-a-loop-of-lambda-calls)
- [82: How do you send an EventBridge event to a Lambda function?](#82-how-do-you-send-an-eventbridge-event-to-a-lambda-function)
- [83: How do you call one Lambda function from another in Node.js?](#83-how-do-you-call-one-lambda-function-from-another-in-nodejs)
- [84: What is AWS Step Functions and how does it work with Lambda?](#84-what-is-aws-step-functions-and-how-does-it-work-with-lambda)
- [85: What is the difference between Standard and Express workflows in Step Functions?](#85-what-is-the-difference-between-standard-and-express-workflows-in-step-functions)
- [86: How do you retry a failed step in Step Functions?](#86-how-do-you-retry-a-failed-step-in-step-functions)
- [87: How do you write a Lambda function that can report partial errors in a batch?](#87-how-do-you-write-a-lambda-function-that-can-report-partial-errors-in-a-batch)
- [88: What is the role of the Lambda extension API?](#88-what-is-the-role-of-the-lambda-extension-api)
- [89: How do you handle graceful shutdown in Lambda?](#89-how-do-you-handle-graceful-shutdown-in-lambda)
- [90: How do you test a Lambda function that uses the AWS SDK?](#90-how-do-you-test-a-lambda-function-that-uses-the-aws-sdk)
- [91: What is the difference between unit tests and integration tests for Lambda?](#91-what-is-the-difference-between-unit-tests-and-integration-tests-for-lambda)
- [92: How do you deploy a new Lambda version safely?](#92-how-do-you-deploy-a-new-lambda-version-safely)
- [93: How do you configure different settings for dev and prod Lambda functions?](#93-how-do-you-configure-different-settings-for-dev-and-prod-lambda-functions)
- [94: What is the AWS Lambda limit on environment variables size?](#94-what-is-the-aws-lambda-limit-on-environment-variables-size)
- [95: What happens if a Lambda function writes to the same DynamoDB item from two invocations at once?](#95-what-happens-if-a-lambda-function-writes-to-the-same-dynamodb-item-from-two-invocations-at-once)
- [96: How do you keep a Lambda function from exceeding a time limit on a long external API call?](#96-how-do-you-keep-a-lambda-function-from-exceeding-a-time-limit-on-a-long-external-api-call)
- [97: Why should you not use setTimeout or background tasks after a Lambda handler returns?](#97-why-should-you-not-use-settimeout-or-background-tasks-after-a-lambda-handler-returns)
- [98: How do you upload a large file from Lambda to S3?](#98-how-do-you-upload-a-large-file-from-lambda-to-s3)
- [99: How can a Lambda function return a large streamed response?](#99-how-can-a-lambda-function-return-a-large-streamed-response)
- [100: What is the main trade-off of using Lambda for a web backend?](#100-what-is-the-main-trade-off-of-using-lambda-for-a-web-backend)

### Advanced Questions (101-150)

- [101: What are the phases of a Lambda execution environment?](#101-what-are-the-phases-of-a-lambda-execution-environment)
- [102: How does Lambda decide to reuse an execution environment?](#102-how-does-lambda-decide-to-reuse-an-execution-environment)
- [103: Is the Init phase billed?](#103-is-the-init-phase-billed)
- [104: How fast does Lambda scale out for a single function?](#104-how-fast-does-lambda-scale-out-for-a-single-function)
- [105: How does a Lambda function isolate one request from another?](#105-how-does-a-lambda-function-isolate-one-request-from-another)
- [106: What can go wrong with mutable module-level state in Lambda?](#106-what-can-go-wrong-with-mutable-module-level-state-in-lambda)
- [107: How do you model the cost of a Lambda workload?](#107-how-do-you-model-the-cost-of-a-lambda-workload)
- [108: Why can more memory give a lower total cost?](#108-why-can-more-memory-give-a-lower-total-cost)
- [109: How would you design a fan-out pattern with Lambda?](#109-how-would-you-design-a-fan-out-pattern-with-lambda)
- [110: What is the transactional outbox pattern and when is it used with Lambda?](#110-what-is-the-transactional-outbox-pattern-and-when-is-it-used-with-lambda)
- [111: What is the saga pattern and how do you build one with Step Functions?](#111-what-is-the-saga-pattern-and-how-do-you-build-one-with-step-functions)
- [112: What is the difference between choreography and orchestration in serverless systems?](#112-what-is-the-difference-between-choreography-and-orchestration-in-serverless-systems)
- [113: How do you guarantee ordering of messages processed by Lambda?](#113-how-do-you-guarantee-ordering-of-messages-processed-by-lambda)
- [114: How does Lambda process a DynamoDB stream?](#114-how-does-lambda-process-a-dynamodb-stream)
- [115: What does IteratorAge tell you about a stream consumer?](#115-what-does-iteratorage-tell-you-about-a-stream-consumer)
- [116: How do you prevent a poison message from blocking an SQS queue?](#116-how-do-you-prevent-a-poison-message-from-blocking-an-sqs-queue)
- [117: What are the trade-offs of Lambda compared with containers on ECS or Fargate?](#117-what-are-the-trade-offs-of-lambda-compared-with-containers-on-ecs-or-fargate)
- [118: How do you handle a long-running job that exceeds 15 minutes in Lambda?](#118-how-do-you-handle-a-long-running-job-that-exceeds-15-minutes-in-lambda)
- [119: How do you control concurrency across several functions that share a database?](#119-how-do-you-control-concurrency-across-several-functions-that-share-a-database)
- [120: What is the difference between Lambda@Edge and CloudFront Functions?](#120-what-is-the-difference-between-lambdaedge-and-cloudfront-functions)
- [121: How do you secure a Lambda function URL?](#121-how-do-you-secure-a-lambda-function-url)
- [122: How do you prevent the confused deputy problem with Lambda permissions?](#122-how-do-you-prevent-the-confused-deputy-problem-with-lambda-permissions)
- [123: How do you limit a Lambda execution role with a permissions boundary?](#123-how-do-you-limit-a-lambda-execution-role-with-a-permissions-boundary)
- [124: How do you encrypt Lambda environment variables?](#124-how-do-you-encrypt-lambda-environment-variables)
- [125: How do you sign code for Lambda?](#125-how-do-you-sign-code-for-lambda)
- [126: How do you protect a Lambda function from injection attacks?](#126-how-do-you-protect-a-lambda-function-from-injection-attacks)
- [127: How do you rotate database credentials used by Lambda?](#127-how-do-you-rotate-database-credentials-used-by-lambda)
- [128: How do you read CloudWatch Logs with Logs Insights for Lambda?](#128-how-do-you-read-cloudwatch-logs-with-logs-insights-for-lambda)
- [129: How do you reduce CloudWatch Logs cost for a busy Lambda function?](#129-how-do-you-reduce-cloudwatch-logs-cost-for-a-busy-lambda-function)
- [130: How do you trace a request across several Lambda functions?](#130-how-do-you-trace-a-request-across-several-lambda-functions)
- [131: How do you handle time zones and clocks in Lambda?](#131-how-do-you-handle-time-zones-and-clocks-in-lambda)
- [132: How do you run a Lambda function in more than one AWS region?](#132-how-do-you-run-a-lambda-function-in-more-than-one-aws-region)
- [133: How do you plan disaster recovery for a Lambda-based service?](#133-how-do-you-plan-disaster-recovery-for-a-lambda-based-service)
- [134: What is the difference between an EventBridge bus and an SNS topic for Lambda?](#134-what-is-the-difference-between-an-eventbridge-bus-and-an-sns-topic-for-lambda)
- [135: How do you version event schemas between producers and Lambda consumers?](#135-how-do-you-version-event-schemas-between-producers-and-lambda-consumers)
- [136: What is a poison-pill problem with Kinesis and how is it handled with Lambda?](#136-what-is-a-poison-pill-problem-with-kinesis-and-how-is-it-handled-with-lambda)
- [137: How do you do safe retries of an external API call inside Lambda?](#137-how-do-you-do-safe-retries-of-an-external-api-call-inside-lambda)
- [138: What is a Lambda layer's effect on cold start and package size?](#138-what-is-a-lambda-layers-effect-on-cold-start-and-package-size)
- [139: How do you control the size of a Lambda response from an API?](#139-how-do-you-control-the-size-of-a-lambda-response-from-an-api)
- [140: How do you handle partial failures in a multi-step Lambda workflow without Step Functions?](#140-how-do-you-handle-partial-failures-in-a-multi-step-lambda-workflow-without-step-functions)
- [141: What is the Lambda cold start impact on p99 latency, and how do you measure it?](#141-what-is-the-lambda-cold-start-impact-on-p99-latency-and-how-do-you-measure-it)
- [142: How do you handle a sudden traffic spike that exceeds the scaling rate of Lambda?](#142-how-do-you-handle-a-sudden-traffic-spike-that-exceeds-the-scaling-rate-of-lambda)
- [143: How does Lambda behave when the function's downstream service is slow?](#143-how-does-lambda-behave-when-the-functions-downstream-service-is-slow)
- [144: How would you migrate a monolith endpoint to Lambda without downtime?](#144-how-would-you-migrate-a-monolith-endpoint-to-lambda-without-downtime)
- [145: How do you keep Lambda functions maintainable in a large project?](#145-how-do-you-keep-lambda-functions-maintainable-in-a-large-project)
- [146: What is the difference between at-least-once and exactly-once processing in Lambda?](#146-what-is-the-difference-between-at-least-once-and-exactly-once-processing-in-lambda)
- [147: How do you test for race conditions in Lambda?](#147-how-do-you-test-for-race-conditions-in-lambda)
- [148: How do you decide between a Lambda function URL, an ALB and API Gateway for a high-traffic endpoint?](#148-how-do-you-decide-between-a-lambda-function-url-an-alb-and-api-gateway-for-a-high-traffic-endpoint)
- [149: How do you handle a Lambda function that must call a service in a different AWS account?](#149-how-do-you-handle-a-lambda-function-that-must-call-a-service-in-a-different-aws-account)
- [150: How would you explain the main design rules for a production Lambda system?](#150-how-would-you-explain-the-main-design-rules-for-a-production-lambda-system)

---

# Easy Questions (1-50)

## 1: What is AWS Lambda?

AWS Lambda is a compute service that runs your code in response to events, without you managing servers. You upload a function, tell Lambda what triggers it, and AWS runs it on demand. You pay for the number of requests and the time the code runs, not for servers that sit idle.

## 2: What does serverless mean?

Serverless does not mean there are no servers. It means you do not provision, patch or scale the servers yourself. The cloud provider handles capacity, and your code is billed and scaled per request. Lambda is the best-known serverless compute service on AWS.

## 3: What is a Function-as-a-Service (FaaS)?

FaaS is a model where you deploy small functions that run on events, such as an HTTP request, a file upload or a queue message. Lambda is an AWS example of FaaS. Each function does one job, and the platform starts it when it is needed and stops it when it finishes.

## 4: What is a Lambda function handler?

The handler is the exported function that Lambda calls when the function runs. In Node.js it is usually named `handler`:

```javascript
export const handler = async (event, context) => {
  return { statusCode: 200, body: "ok" };
};
```

The handler setting in the function configuration must match the file and export name, for example `index.handler`.

## 5: What are the event and context arguments in a Lambda handler?

`event` holds the input data for the invocation. Its shape depends on the trigger. For example, an API Gateway event has request headers and body, and an S3 event has the bucket name and object key. `context` holds information about the invocation, such as `context.awsRequestId`, `context.functionName` and `context.getRemainingTimeInMillis()`.

## 6: Which languages does Lambda support?

Lambda has managed runtimes for Node.js, Python, Java, .NET and Ruby. Go and Rust use the `provided` runtime, where you ship your own compiled binary. You can also run any language with a container image. Node.js and Python are the most common choices for web backends.

## 7: What is a Lambda runtime?

A runtime is the language environment that runs your code, such as `nodejs24.x` or `python3.14`. Lambda uses the runtime to load your handler and pass it the event. Each runtime is built on a Linux base image. AWS publishes a support and deprecation schedule for every runtime, so you have to update functions when a runtime is deprecated.

## 8: Which Node.js runtimes are available in Lambda?

At the time of writing, the current managed Node.js runtimes are `nodejs22.x` and `nodejs24.x`. New projects should use the newest supported version. Older runtimes such as Node.js 20 reach deprecation on a fixed date, after which AWS blocks creating and updating functions that use them. Check the Lambda runtimes page for the current table, because the dates change.

## 9: What is a cold start?

A cold start happens when Lambda has to create a new execution environment for an invocation. It downloads the code, starts the runtime and runs the code outside the handler, which adds latency. A warm start happens when Lambda reuses an environment that already ran a recent invocation, so only the handler code runs.

## 10: What is the difference between a cold start and a warm start?

A cold start creates a new environment, so it takes longer. A warm start reuses an environment from a previous call. Code that runs outside the handler, such as creating SDK clients, runs once per environment and is reused on warm starts. Lambda decides when to keep or discard environments, so your code should not depend on them staying alive.

## 11: How is Lambda billed?

Lambda bills for two things: the number of requests (invocations) and the duration of each invocation, measured in GB-seconds. Duration is rounded up to the nearest millisecond and multiplied by the memory you configured. There is a monthly free tier that includes a set number of requests and GB-seconds.

## 12: How much memory can a Lambda function use?

You set the memory of a function from 128 MB to 10,240 MB, in 1 MB steps. CPU power is allocated in proportion to the memory, so more memory also gives more CPU. Raising memory can make a function finish faster, which sometimes lowers the total cost even though the price per second is higher.

## 13: What is the maximum timeout for a Lambda function?

The maximum timeout is 15 minutes (900 seconds). The default is 3 seconds. If the function runs longer than the timeout, Lambda stops it and returns a timeout error. Work that takes longer should be split into steps, for example with Step Functions, or moved to a service built for long jobs.

## 14: Where can Lambda code write temporary files?

Each execution environment has a `/tmp` directory. You can configure its size from 512 MB to 10,240 MB. Files in `/tmp` can survive between warm invocations of the same environment, but they are not shared between environments, and they are lost when the environment is removed. Do not store data there that must persist.

## 15: What are environment variables in Lambda?

Environment variables are key-value settings that you attach to a function, for example a table name or an API base URL. Your code reads them with `process.env` in Node.js. You can encrypt them with a KMS key. Do not store secrets in plain environment variables. Use AWS Secrets Manager or SSM Parameter Store instead.

## 16: How do you read an environment variable in a Node.js Lambda?

Use `process.env`:

```javascript
const tableName = process.env.TABLE_NAME;

export const handler = async () => {
  console.log("Using table", tableName);
  return { statusCode: 200 };
};
```

Read values outside the handler when they do not change, so the lookup runs once per environment.

## 17: What is the execution role of a Lambda function?

The execution role is an IAM role that Lambda assumes when it runs your function. The role's policies decide which AWS services and resources your code can access. Give the role the smallest set of permissions it needs. Every function needs permission to write logs to CloudWatch Logs, which is granted by the `AWSLambdaBasicExecutionRole` managed policy or an equivalent inline policy.

## 18: What is a resource-based policy on a Lambda function?

A resource-based policy says which other principals can invoke the function. For example, an S3 bucket or an API Gateway API needs permission to call your function. You add this with the `AddPermission` API or through your infrastructure tool. It is different from the execution role, which says what your function can do.

## 19: Where do Lambda logs go?

Anything your function writes to standard output, such as `console.log` and `console.error` in Node.js, is sent to CloudWatch Logs. Each function gets a log group named `/aws/lambda/<function-name>`, and each execution environment writes to its own log stream. You can search the logs in the CloudWatch console or with the AWS CLI.

## 20: How do you write a log line in a Lambda function?

Use `console.log` for normal messages and `console.error` for errors. For structured logs, write a JSON string:

```javascript
export const handler = async (event) => {
  console.log(
    JSON.stringify({
      level: "info",
      message: "order received",
      orderId: event.orderId,
    }),
  );
  return { statusCode: 200 };
};
```

JSON logs are easier to search and filter in CloudWatch Logs Insights.

## 21: How do you invoke a Lambda function?

You can invoke it with the AWS CLI, the SDK, a console test event, an HTTP endpoint such as a function URL or API Gateway, or by letting another AWS service trigger it. The invoke API has two modes: `RequestResponse` (synchronous, wait for the result) and `Event` (asynchronous, return right away).

## 22: What is the difference between synchronous and asynchronous invocation?

In a synchronous invocation the caller waits for the function to finish and gets its response or error. In an asynchronous invocation Lambda queues the event, returns a 202 status to the caller, and runs the function later. Lambda retries failed asynchronous invocations, and you can send failures to a destination or a dead-letter queue.

## 23: What is an event source mapping?

An event source mapping is a resource that reads records from a stream or queue and invokes your function with batches of them. Common sources are Amazon SQS, Kinesis, DynamoDB Streams and Amazon MSK. Lambda does the polling for you, so your function does not need to run a loop that reads from the queue.

## 24: What is a common trigger for a Lambda function?

Common triggers include API Gateway and function URLs for HTTP requests, S3 for file events, SQS for queue messages, DynamoDB Streams for table changes, EventBridge for schedules and events, and SNS for notifications. Each trigger sends its own event shape to your handler.

## 25: How do you run a Lambda function on a schedule?

Create an EventBridge rule with a schedule expression, such as a cron or rate expression, and set the Lambda function as the target. EventBridge invokes the function at each scheduled time. You also need to give EventBridge permission to call the function, which EventBridge usually sets up for you when you create the rule in the console.

## 26: What is an API Gateway proxy integration response?

With a Lambda proxy integration, API Gateway passes the whole request to your function as the event. Your function must return an object with `statusCode`, `headers` and `body` fields. The body must be a string, so use `JSON.stringify` for JSON data:

```javascript
export const handler = async (event) => {
  return {
    statusCode: 200,
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ hello: "world" }),
  };
};
```

## 27: What is a Lambda function URL?

A function URL is a built-in HTTPS endpoint for a Lambda function. You turn it on in the function configuration, choose whether it needs IAM auth or is public, and call it like any HTTP endpoint. It is a simple option when you do not need the features of API Gateway, such as usage plans or request validation.

## 28: What is a Lambda layer?

A layer is a ZIP archive with extra libraries or files that you attach to one or more functions. Layers let several functions share the same dependencies and keep each deployment package small. A function can use up to five layers. Layer contents are placed under `/opt`.

## 29: What is a deployment package?

A deployment package is the code that you upload to Lambda. For Node.js it is usually a ZIP file that contains your handler and its `node_modules`. You can also deploy a container image instead. The size limits are 50 MB for a direct ZIP upload and 250 MB unzipped, but for most projects you upload the package through S3 or an infrastructure tool.

## 30: Does the Node.js Lambda runtime include the AWS SDK?

Yes. The managed Node.js runtimes include a version of the AWS SDK for JavaScript v3, so you can import `@aws-sdk/client-*` packages without bundling them. Many teams still bundle the SDK with their code, because that pins the exact version and keeps deployments the same across runtime updates.

## 31: How do you call another AWS service from a Node.js Lambda?

Create a client from the SDK v3 package for that service and send a command. The client should be created outside the handler, so warm invocations reuse it:

```javascript
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({});

export const handler = async (event) => {
  const result = await s3.send(
    new GetObjectCommand({ Bucket: process.env.BUCKET, Key: event.key }),
  );
  const text = await result.Body.transformToString();
  return { length: text.length };
};
```

## 32: What is the difference between a container image and a ZIP package for Lambda?

A ZIP package is a set of files that Lambda runs on a managed runtime. A container image is a Docker-compatible image up to 10 GB that you build and store in Amazon ECR. Use images when you need a larger dependency set, a custom system library or a specific base image. Use ZIP packages for smaller, simpler functions.

## 33: What is a Lambda version?

A version is an immutable snapshot of a function's code and configuration. Lambda gives each published version a number starting at 1. `$LATEST` is the mutable version that you edit when you update the function. Versions are useful for rollbacks and for pinning traffic to a known release.

## 34: What is a Lambda alias?

An alias is a named pointer to a version, such as `prod` or `dev`. Callers use the alias name, and you can move the alias to a new version when you release. An alias can also split traffic between two versions for gradual rollouts.

## 35: What is the purpose of the context object's remaining time method?

`context.getRemainingTimeInMillis()` returns the milliseconds left before the timeout. Use it to stop long work early, or to save partial results before the function runs out of time. This is useful for batch jobs that process many items.

## 36: What happens when a Lambda function throws an error?

The invocation fails, and Lambda reports the error to the caller. For a synchronous call, the caller gets a function error. For an asynchronous call, Lambda retries the event (by default, up to two more times) before it drops the event or sends it to a destination. For a stream or queue source, the batch can be retried until it succeeds or expires.

## 37: How do you return a value from an asynchronous Node.js handler?

Return a value from the handler or resolve a promise. An `async` handler that returns a value sends that value as the response. You can also throw an error to report failure. Do not mix callbacks and async return values, because the callback style is legacy and easy to get wrong.

## 38: What is the difference between a CommonJS and an ES module handler in Node.js?

Both work in Lambda. CommonJS uses `exports.handler = async (event) => {}` and `require`. ES modules use `export const handler = async (event) => {}` and `import`. For ES modules, the file must end in `.mjs`, or the package must set `"type": "module"` in `package.json`.

## 39: How do you test a Lambda function locally?

Call the handler directly from a test file with a sample event. For a closer match to the real service, use the AWS SAM CLI with `sam local invoke` or `sam local start-api`, which runs your function in a Docker container. You can also use a test event in the Lambda console to invoke the deployed function.

## 40: What is AWS SAM?

AWS SAM (Serverless Application Model) is a framework that extends AWS CloudFormation with shorter syntax for serverless resources, such as functions, APIs and tables. You describe the application in a `template.yaml` file, then run `sam build` and `sam deploy`. SAM also gives you local testing commands.

## 41: What is the AWS CDK and how does it relate to Lambda?

The AWS Cloud Development Kit (CDK) lets you define cloud resources in code, such as TypeScript or JavaScript, and generates CloudFormation templates from that code. You can create Lambda functions, API Gateway routes and IAM roles with the `aws-cdk-lib` library. CDK is one of the common tools for deploying Lambda apps.

## 42: What is the Serverless Framework?

The Serverless Framework is a third-party deployment tool for serverless apps on AWS and other clouds. You describe functions and events in a `serverless.yml` file, and the tool creates the CloudFormation resources and uploads the code. It is popular for Node.js projects.

## 43: What is a Lambda concurrency limit?

Concurrency is the number of requests a function handles at the same time. Each in-flight request uses one execution environment. By default, each AWS account has a regional concurrency quota, which is 1,000 for many accounts. You can reserve concurrency for one function so it cannot use up the whole quota, and you can request a higher quota from AWS.

## 44: What is a reserved concurrency setting?

Reserved concurrency sets the maximum number of concurrent executions for one function. It also reserves that part of the account quota, so other functions cannot use it. Setting it to 0 stops the function from running at all. Use it to protect a database from too many simultaneous connections.

## 45: What is provisioned concurrency?

Provisioned concurrency keeps a set number of execution environments initialized and ready to respond, which reduces cold starts. You pay for the provisioned environments whether or not they are used. It must be set on a published version or an alias, not on `$LATEST`.

## 46: How do you pass data from one Lambda function to another?

You usually do not call one function directly from another. Send the data through a service in between, such as an SQS queue, an SNS topic or EventBridge, so the functions are loosely coupled. For short synchronous calls you can use the invoke API, but this makes both functions wait and makes the flow harder to retry.

## 47: What is the AWS Lambda console test event?

A test event is a saved JSON input that you send to a function from the console. It lets you run the function with a known event, such as an S3 or API Gateway sample, and see the response and logs. It does not send real traffic to the function.

## 48: What is the Lambda pricing free tier?

The free tier includes a monthly allowance of requests and compute time (GB-seconds) that is free every month, even after the first year. Most small projects stay inside it. Other costs, such as data transfer, CloudWatch Logs storage and the services that trigger the function, are billed separately.

## 49: Can a Lambda function run inside a VPC?

Yes. You attach the function to subnets and security groups, so it can reach resources such as RDS databases or ElastiCache clusters that are private. The function then needs a route to the internet, such as a NAT gateway, to call public AWS APIs or third-party services. Lambda creates the network interfaces for you.

## 50: What is the basic structure of a Lambda Node.js project?

A typical project has an `index.mjs` (or `index.js`) file with the exported handler, a `package.json` for dependencies, and an infrastructure file such as `template.yaml` or a CDK app. Keep the handler small and move business logic into other files, so you can test that logic without Lambda.

# Moderate Questions (51-100)

## 51: How do you apply least privilege to a Lambda execution role?

Grant only the actions the function needs, on the exact resources it uses. For example, a function that reads one DynamoDB table needs `dynamodb:GetItem` and `dynamodb:Query` on that table's ARN, not `dynamodb:*` on `*`. Start with a narrow policy, check the access errors in CloudWatch, and add actions one at a time. Tools such as IAM Access Analyzer can help find unused permissions.

## 52: How do you read a DynamoDB item from a Lambda function in Node.js?

Use the document client from `@aws-sdk/lib-dynamodb`, which converts JavaScript objects to DynamoDB types for you:

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";

const ddb = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async (event) => {
  const { Item } = await ddb.send(
    new GetCommand({
      TableName: process.env.TABLE_NAME,
      Key: { pk: event.userId },
    }),
  );
  return Item ?? { statusCode: 404 };
};
```

## 53: What is partial batch response for SQS?

When a Lambda function reads an SQS batch, one bad message normally makes the whole batch fail and be retried. With partial batch responses enabled (`ReportBatchItemFailures`), your function returns the IDs of only the failed messages, and Lambda retries just those. The rest are deleted from the queue. Your function must return `{ batchItemFailures: [{ itemIdentifier: messageId }] }`.

## 54: Why should the SQS visibility timeout be longer than the Lambda timeout?

A message that is being processed stays hidden from other consumers for the length of its visibility timeout. If the function runs longer than that, the message becomes visible again and another invocation picks it up, which causes duplicate processing. AWS suggests setting the queue's visibility timeout to at least six times the function timeout.

## 55: What is a dead-letter queue for Lambda?

A dead-letter queue (DLQ) is an SQS queue or SNS topic that receives events Lambda could not process after its retries. For SQS sources, you set a redrive policy on the source queue that moves messages to a DLQ after a number of receives. For asynchronous invocations, you configure a DLQ or an on-failure destination on the function. The DLQ lets you inspect and replay failed events.

## 56: What are Lambda destinations?

Destinations send the result of an asynchronous invocation to another service. You can set an on-success destination and an on-failure destination, such as an SQS queue, an SNS topic, EventBridge or another Lambda function. The result includes the request and the response or error, which is more detail than a DLQ gives.

## 57: What is idempotency and why does it matter for Lambda?

An operation is idempotent when running it twice gives the same result as running it once. Lambda and most event sources can deliver an event more than once, so a function that charges a card or sends an email must avoid repeating the work. A common approach is to store a unique request ID in DynamoDB with a conditional write, and skip the work if the ID already exists.

## 58: How do you make a DynamoDB write idempotent?

Use a conditional write that fails if the item already exists:

```javascript
import { PutCommand } from "@aws-sdk/lib-dynamodb";

await ddb.send(
  new PutCommand({
    TableName: process.env.IDEMPOTENCY_TABLE,
    Item: { pk: event.requestId, createdAt: Date.now() },
    ConditionExpression: "attribute_not_exists(pk)",
  }),
);
```

If the condition fails with `ConditionalCheckFailedException`, the request was already handled, so return the earlier result instead of repeating the work.

## 59: What is AWS Lambda Powertools for TypeScript?

Powertools for AWS Lambda is an open-source library with utilities for logging, tracing, metrics, idempotency, batch processing and parameter retrieval. It supports Node.js and TypeScript. It saves you from writing the same logging and tracing code in every function. Use it as a dependency in your project, not as a replacement for the runtime.

## 60: How do you reuse an SDK client across invocations?

Create the client once at module scope, outside the handler. Warm invocations then reuse the same client and its open connections. Creating a new client inside the handler adds time to every call and can exhaust connections under load.

## 61: How do you manage database connections from many Lambda invocations?

Each execution environment can open its own connection, so a busy function can open hundreds of connections to a relational database. Use Amazon RDS Proxy, which pools connections between Lambda and the database. For PostgreSQL or MySQL clients, also keep the pool small, and close it cleanly if the environment is stopped.

## 62: How should a Lambda function read secrets?

Do not put secrets in code or in plain environment variables. Store them in AWS Secrets Manager or SSM Parameter Store, grant the execution role read access to the secret, and fetch the value at startup. Cache the value in module scope so it is not fetched on every call. The AWS Parameters and Secrets Lambda extension can also cache values for you.

## 63: How do you read a secret in Node.js using Secrets Manager?

```javascript
import {
  SecretsManagerClient,
  GetSecretValueCommand,
} from "@aws-sdk/client-secrets-manager";

const sm = new SecretsManagerClient({});
let cached;

export const handler = async () => {
  if (!cached) {
    const { SecretString } = await sm.send(
      new GetSecretValueCommand({ SecretId: process.env.SECRET_ID }),
    );
    cached = JSON.parse(SecretString);
  }
  return { user: cached.username };
};
```

## 64: Why is a Lambda in a VPC slower to start than one outside a VPC?

Older Lambda versions created a network interface for each execution environment, which made cold starts slow. Since AWS changed the networking model in 2019, Lambda creates shared network interfaces per subnet and security group combination, so the extra delay is much smaller. A VPC function still needs a NAT gateway or VPC endpoints to reach public AWS APIs, which affects cost and latency.

## 65: What are VPC endpoints used for with Lambda?

A VPC endpoint lets a function in a private subnet reach an AWS service, such as S3, DynamoDB or Secrets Manager, without going through a NAT gateway or the public internet. This lowers data transfer cost and keeps traffic inside the AWS network. Gateway endpoints are free for S3 and DynamoDB.

## 66: How do you reduce Lambda cold starts?

Keep the bundle small, so there is less to load. Move SDK clients and heavy setup out of the handler so they run once. Use provisioned concurrency for latency-sensitive paths. Choose a fast runtime, and avoid heavy VPC setup where you can. Lambda SnapStart is another option, and it works for Java, .NET and Python functions.

## 67: What is Lambda SnapStart?

SnapStart takes a snapshot of an initialized execution environment and restores it when a new environment is needed, which reduces cold start time. It is available for Java, .NET and Python managed runtimes, and you enable it on a published version. It is not used for Node.js functions at the time of writing, so check the current list of supported runtimes before you rely on it.

## 68: How do you bundle a Node.js Lambda function?

Bundling combines your code and its dependencies into one or a few JavaScript files. This makes the package smaller and cold starts faster. A common tool is esbuild, which can bundle for `node24` with `--bundle --platform=node --target=node24 --outfile=dist/index.mjs`. The CDK `NodejsFunction` construct and SAM's `BuildMethod: esbuild` do this for you.

## 69: What is the difference between x86_64 and arm64 for Lambda?

Lambda runs on x86_64 or arm64 (AWS Graviton) processors. arm64 is usually cheaper per millisecond and often performs as well or better for Node.js and Python workloads. You can choose the architecture per function. The architecture must match any native dependencies in your package, so rebuild them for arm64 when you switch.

## 70: How do you add tracing to a Lambda function?

Turn on AWS X-Ray active tracing in the function configuration. Lambda then records a trace for each invocation and the downstream calls made with the SDK. For more detail, add the X-Ray SDK or Powertools Tracer, which creates subsegments for each call. Traces show where time is spent and which calls fail.

## 71: Which CloudWatch metrics should you watch for Lambda?

The most useful metrics are `Invocations`, `Errors`, `Throttles`, `Duration`, `ConcurrentExecutions` and `IteratorAge` for stream sources. Watch `Errors` and `Throttles` for failures, `Duration` for latency and timeouts, and `IteratorAge` to see if a stream consumer is falling behind. Create CloudWatch alarms on these metrics.

## 72: What is a Lambda throttle?

A throttle happens when a function cannot start a new invocation because it has hit its concurrency limit. For synchronous calls, Lambda returns a 429 error. For asynchronous calls, Lambda retries the event for a period of time. For stream and queue sources, Lambda slows polling and retries the batch. Throttles are a sign to raise a limit, reserve concurrency or slow the caller.

## 73: How does Lambda scale with SQS?

For standard SQS queues, Lambda starts with a few pollers and adds more as messages arrive, up to the queue's concurrency limit or the number of messages in flight. You can set `maximumConcurrency` on the event source mapping to limit how many functions run at once. This protects a downstream database from too many simultaneous writes.

## 74: What is the batch size setting for an event source mapping?

The batch size is the maximum number of records that Lambda passes to one invocation. For SQS it can be up to 10,000 messages (when you use a batching window), and for stream sources it can be up to 10,000 records. A larger batch means fewer invocations, which lowers cost, but one failure can cost more retries. The batching window sets how long Lambda waits to fill a batch before it invokes the function.

## 75: How do you handle a Kinesis or DynamoDB stream that keeps failing on one record?

Set `BisectBatchOnFunctionError` to split the batch in half on failure, so the bad record is isolated. Set `MaximumRetryAttempts` to limit retries, and `MaximumRecordAgeInSeconds` to drop old records. Send the discarded records to an on-failure destination so you can recover them later. Without these settings, one bad record blocks the shard.

## 76: Can a Lambda function be triggered by API Gateway with a timeout longer than 29 seconds?

No. A REST API in API Gateway has a hard integration timeout of 29 seconds, even if the Lambda timeout is 15 minutes. For longer work, accept the request, put a message on a queue or start a Step Functions execution, and return a 202 response. The client then polls for the result or gets a callback.

## 77: When do you choose API Gateway over a Lambda function URL?

Choose API Gateway when you need features such as usage plans and API keys, request validation, a custom domain with many routes, authorizers like Cognito or a Lambda authorizer, or caching. Choose a function URL for a single function that needs a simple HTTPS endpoint with low overhead and no extra features.

## 78: How do you handle CORS with a Lambda proxy integration?

With a Lambda proxy integration, API Gateway does not add CORS headers for you. Your function must return the `Access-Control-Allow-Origin` header on every response, including errors. For `OPTIONS` preflight requests, either handle them in the function or enable CORS in the API Gateway console, which adds the headers for the mock integration.

## 79: What is a Lambda authorizer?

A Lambda authorizer is a function that API Gateway calls before a request reaches the backend. It checks a token or request headers and returns an IAM policy that allows or denies the call. The result can be cached for a set time. Use it for custom auth logic that a built-in authorizer does not cover.

## 80: How do you handle an S3 event in Lambda?

The S3 event contains a list of records, each with a bucket name and an object key. Object keys in the event are URL-encoded, so decode them before you use them:

```javascript
export const handler = async (event) => {
  for (const record of event.Records) {
    const bucket = record.s3.bucket.name;
    const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, " "));
    console.log("new object", bucket, key);
  }
};
```

Skipping the decode step breaks for file names with spaces or special characters.

## 81: Can an S3 event trigger a loop of Lambda calls?

Yes. If the function writes to the same bucket and prefix that triggers it, each write creates a new event and the function runs again, which can run up costs quickly. Write output to a different bucket or prefix, and add a filter on the event notification so only the input prefix triggers the function.

## 82: How do you send an EventBridge event to a Lambda function?

Create an EventBridge rule with an event pattern that matches the events you want, then set the Lambda function as a target. The pattern can match on source, detail type and fields in the detail. EventBridge passes the matched event to your function, so the handler reads `event.detail`.

## 83: How do you call one Lambda function from another in Node.js?

Use the Lambda client from the SDK and the `InvokeCommand`. Pass the payload as bytes and read the response. Synchronous invokes make the caller wait and count against its duration, so prefer a queue or Step Functions for long flows:

```javascript
import { LambdaClient, InvokeCommand } from "@aws-sdk/client-lambda";

const lambda = new LambdaClient({});

const res = await lambda.send(
  new InvokeCommand({
    FunctionName: process.env.WORKER_FN,
    InvocationType: "RequestResponse",
    Payload: Buffer.from(JSON.stringify({ id: 42 })),
  }),
);
const result = JSON.parse(Buffer.from(res.Payload).toString());
```

## 84: What is AWS Step Functions and how does it work with Lambda?

Step Functions is a service that runs a workflow as a state machine, where each step can be a Lambda function or another AWS service. It handles retries, catches errors, waits and branches. Use it when a process has several steps that must run in order or in parallel, and when you need a clear record of each step.

## 85: What is the difference between Standard and Express workflows in Step Functions?

Standard workflows run for up to one year, give exactly-once execution and keep a full history of each step. Express workflows run for up to five minutes and use at-least-once execution, which makes them cheaper for high-volume, short jobs. Express workflows are a good fit for event processing with idempotent steps.

## 86: How do you retry a failed step in Step Functions?

Add a `Retry` block to a Task state with an error type, an interval, a maximum number of attempts and a backoff rate. Add a `Catch` block to send the error to a fallback state. Both are configured in the state machine definition, so the retry logic is not coded inside the Lambda function.

## 87: How do you write a Lambda function that can report partial errors in a batch?

Return the failed item identifiers in the response for the batch source that supports it, such as SQS with `ReportBatchItemFailures` or Kinesis with `batchItemFailures`. Process every record, collect the failures in an array, and return it at the end. If you throw instead, the entire batch is retried.

## 88: What is the role of the Lambda extension API?

An extension is a companion process that runs next to your function in the same environment. Extensions can send logs or metrics to other tools, load secrets or handle shutdown events. You add them as layers. The Lambda Extensions API lets them subscribe to init and shutdown events.

## 89: How do you handle graceful shutdown in Lambda?

Lambda sends a `SIGTERM` to the runtime before it stops an environment, and an extension can receive the shutdown event. Use this to flush logs, close database connections or finish a metrics batch. Do not rely on it for business logic, because shutdown timing is up to Lambda.

## 90: How do you test a Lambda function that uses the AWS SDK?

Mock the SDK client so the test does not call the real service. The `aws-sdk-client-mock` package replaces the client's `send` method and lets you check which commands were sent. Use the in-memory mock for unit tests, and use a local stack, such as LocalStack, or real test resources for integration tests.

## 91: What is the difference between unit tests and integration tests for Lambda?

Unit tests call the handler with a fake event and mock the AWS SDK, so they run fast and need no AWS account. Integration tests run the function against real or emulated services, such as a test DynamoDB table or a local emulator. Keep most tests as unit tests, and use integration tests for the parts where the AWS behavior matters, such as permissions and event formats.

## 92: How do you deploy a new Lambda version safely?

Publish a new version, then point an alias at it with weighted traffic. Tools such as AWS CodeDeploy with the `Canary` or `Linear` configuration shift traffic in steps and roll back automatically if a CloudWatch alarm fires. This is safer than updating `$LATEST` in place for production traffic.

## 93: How do you configure different settings for dev and prod Lambda functions?

Use different environment variables, aliases or stack parameters per stage. Infrastructure tools such as SAM and CDK let you pass a stage name, which sets table names, log levels and memory size. Keep the code the same across stages, and change only the configuration.

## 94: What is the AWS Lambda limit on environment variables size?

The total size of all environment variables on a function is 4 KB. If you need more configuration, store it in SSM Parameter Store or Secrets Manager and load it at startup. This limit is one reason large configurations are better kept outside the function settings.

## 95: What happens if a Lambda function writes to the same DynamoDB item from two invocations at once?

Both writes succeed unless you guard them. A conditional expression, such as a version attribute that must match, stops the second write from silently overwriting the first. Use optimistic locking with `ConditionExpression` and a version number, and retry the read-modify-write if the condition fails.

## 96: How do you keep a Lambda function from exceeding a time limit on a long external API call?

Set an explicit timeout on the HTTP client, such as the `AbortSignal.timeout()` option in `fetch`. Keep the Lambda timeout larger than the sum of the call timeouts and retries. Use `context.getRemainingTimeInMillis()` to stop early when the time is nearly up, so the function can return a clear error instead of being killed.

## 97: Why should you not use setTimeout or background tasks after a Lambda handler returns?

Lambda freezes the execution environment as soon as the handler returns, so background work stops until the next invocation, when it may run at an unexpected time. Anything started after the response is not guaranteed to finish. Await all work before the handler returns, or send it to a queue.

## 98: How do you upload a large file from Lambda to S3?

Use a streaming upload with the `Upload` helper from `@aws-sdk/lib-storage`, which splits the data into multipart chunks. Do not load the whole file into memory when the file can be large. The function's memory and `/tmp` size limit the file size if you buffer it first.

## 99: How can a Lambda function return a large streamed response?

Use response streaming, which you turn on for a function URL or for a function that is invoked with `InvokeWithResponseStream`. Wrap the handler with `awslambda.streamifyResponse`, write to the response stream, and end it. Check the API Gateway docs before you rely on streaming behind an API, because support there is more limited. Streaming can return up to 200 MB, and the first 6 MB of a streamed response is sent at full speed.

## 100: What is the main trade-off of using Lambda for a web backend?

Lambda removes server management and scales to zero, which suits spiky or low traffic. The costs are cold starts, a 15-minute limit, limits on connections to databases, harder local development and more moving parts for each function. Long-running, steady workloads can cost less on containers or servers, so compare the cost at your real traffic before choosing.

# Advanced Questions (101-150)

## 101: What are the phases of a Lambda execution environment?

An environment goes through three phases: Init, Invoke and Shutdown. In Init, Lambda starts the runtime, loads extensions and runs the code outside the handler. In Invoke, Lambda calls the handler for each request. In Shutdown, Lambda stops the runtime and extensions. Init happens once per environment, so it is the phase that causes cold starts. The REPORT line in the logs shows `Init Duration` when Init ran for that request.

## 102: How does Lambda decide to reuse an execution environment?

Lambda reuses an idle environment when it has the same function version and configuration and is free to take the next request. It does not guarantee reuse. Environments are removed after a period of inactivity, when a deployment changes the code, or when the platform needs capacity. Your code should work both with and without reuse.

## 103: Is the Init phase billed?

AWS started billing for the Init phase for on-demand functions packaged as ZIP archives and for container images in 2025. Init time now adds to the billed duration, so slow startup code costs money as well as latency. Check the current Lambda pricing page, because billing rules for Init changed recently and may change again.

## 104: How fast does Lambda scale out for a single function?

Lambda adds new execution environments quickly when requests arrive faster than existing environments can handle them. AWS documents a scaling rate of up to 1,000 new environments every 10 seconds per function, up to the concurrency limit. A sudden burst above that rate causes throttles or queued events, so spikes that go far beyond this rate need a queue in front of the function.

## 105: How does a Lambda function isolate one request from another?

Each execution environment runs one request at a time, and each one runs in its own Firecracker microVM. Two requests never share an environment at the same moment, so there is no shared memory between concurrent invocations. State kept in module scope is shared across invocations in the same environment only, so it must be safe for sequential reuse.

## 106: What can go wrong with mutable module-level state in Lambda?

A value set in module scope stays set for the next invocation on the same environment. If a request writes a user ID into a global variable and the next request forgets to reset it, the second request sees the old value. Keep per-request data inside the handler, and treat module scope as a cache for clients and config only.

## 107: How do you model the cost of a Lambda workload?

Cost is requests times the per-request price, plus GB-seconds, which is memory in GB times the billed duration in seconds, times the per-GB-second price. Add costs for CloudWatch Logs, data transfer, the trigger service and any extra services like RDS Proxy. Test with real durations at your memory setting, because cost and duration interact. A tool like AWS Lambda Power Tuning helps find the cheapest memory setting.

## 108: Why can more memory give a lower total cost?

Memory also sets the CPU share. A function that runs in 2 seconds at 512 MB may run in 0.8 seconds at 1,536 MB. The price per second is higher, but the total billed GB-seconds may be lower. Test several memory values with real inputs before you choose one.

## 109: How would you design a fan-out pattern with Lambda?

Publish one event to an SNS topic or an EventBridge bus, and subscribe several SQS queues or Lambda functions to it. Each consumer gets its own queue, so one slow or failing consumer does not block the others. Add a DLQ to each queue. This keeps the producer simple and lets you add consumers later without changing it.

## 110: What is the transactional outbox pattern and when is it used with Lambda?

The outbox pattern writes a business change and an event record in one database transaction. A separate process, such as a DynamoDB stream or a relay function, reads the outbox table and publishes the events. This avoids the case where the database write succeeds but the event publish fails, or the reverse. It gives at-least-once delivery, so consumers must be idempotent.

## 111: What is the saga pattern and how do you build one with Step Functions?

A saga is a sequence of local transactions where each step has a compensating action that undoes it if a later step fails. In Step Functions, each step is a Task state with a `Catch` that jumps to the compensation states. For example, a booking flow might reserve a seat, charge a card and then send a confirmation, and if the charge fails, it releases the seat. The workflow state is stored by Step Functions, so the saga can resume after a failure.

## 112: What is the difference between choreography and orchestration in serverless systems?

In choreography, each service reacts to events published by the others, and no single component knows the whole flow. In orchestration, one workflow, such as a Step Functions state machine, calls each step and decides what comes next. Choreography is loosely coupled but harder to follow. Orchestration is easier to observe and change, but it adds a central component.

## 113: How do you guarantee ordering of messages processed by Lambda?

A standard SQS queue does not guarantee order. An SQS FIFO queue keeps order within a message group, and Lambda processes one message group at a time for FIFO sources, so messages with the same `MessageGroupId` are handled in order. Use a group ID that matches the entity that must stay ordered, such as an account ID. Messages in different groups still run in parallel.

## 114: How does Lambda process a DynamoDB stream?

Each shard in a DynamoDB stream holds the change records for one range of partition keys, in the order they were written. Lambda reads each shard with an event source mapping and invokes your function with batches. One shard is processed by one invocation at a time, so a slow batch delays the rest of that shard. The `ParallelizationFactor` setting lets Lambda process more batches from one shard at once, but then ordering is only kept per partition key.

## 115: What does IteratorAge tell you about a stream consumer?

`IteratorAge` is the time between when a record was written to the stream and when Lambda reads it. A growing value means the consumer is falling behind, either because the function is too slow, throttled or failing. Set an alarm on it, and consider more parallelization or a faster function.

## 116: How do you prevent a poison message from blocking an SQS queue?

Set a redrive policy with `maxReceiveCount` on the source queue, so a message that fails too many times moves to a DLQ. Combine that with partial batch responses, so only the bad message is retried. Alert on DLQ depth, and write a runbook for replaying messages after the bug is fixed.

## 117: What are the trade-offs of Lambda compared with containers on ECS or Fargate?

Lambda scales to zero, bills per request and needs no server or cluster management. Containers give longer run times, more control over the runtime, steady performance without cold starts, and easier local parity. Lambda is better for spiky or event-driven work, and containers are often cheaper for steady, high-throughput services. Compare the total cost, including engineering time, at your real load.

## 118: How do you handle a long-running job that exceeds 15 minutes in Lambda?

Break it into smaller steps and run them through Step Functions or a queue, with each step saving its progress in a database or S3. For a job that must run as one unit, move it to ECS, Fargate or AWS Batch. Lambda cannot run longer than 15 minutes, so the design must accept that limit.

## 119: How do you control concurrency across several functions that share a database?

Set reserved concurrency on the function that writes to the database, so that its maximum is fixed and cannot be used up by other functions. Combine this with a queue, so the extra work waits instead of being rejected. Also check the database's connection limit and set the function's max connections to fit under it.

## 120: What is the difference between Lambda@Edge and CloudFront Functions?

CloudFront Functions run very small JavaScript code at CloudFront edge locations, with a very short maximum run time and a low price. They suit header rewrites and simple redirects. Lambda@Edge runs Node.js or Python code at regional edge caches with a longer run time and access to more of the request and response. Pick the smallest option that does the job, because the cost and limits are different.

## 121: How do you secure a Lambda function URL?

Set the auth type to `AWS_IAM` if only signed callers should reach the URL, and grant `lambda:InvokeFunctionUrl` to those principals. If the URL is public, add input validation, rate limiting and a WAF in front, because the function URL has no built-in throttling beyond the function's concurrency. For CloudFront in front of a function URL, use Origin Access Control so only CloudFront can sign requests.

## 122: How do you prevent the confused deputy problem with Lambda permissions?

When a service such as S3 or SNS invokes your function, the resource policy should limit the caller to the specific source. Add `SourceArn` or `SourceAccount` conditions to the `AddPermission` call, so that another account's bucket cannot invoke your function by name. This is the main fix for a cross-account invoke that was not meant to happen.

## 123: How do you limit a Lambda execution role with a permissions boundary?

A permissions boundary is a managed policy that sets the maximum permissions a role can have, even if its own policies allow more. Teams can create roles only if they attach the boundary, so a developer cannot grant a Lambda role more access than the boundary allows. This is a common control in larger AWS organizations.

## 124: How do you encrypt Lambda environment variables?

Environment variables are encrypted at rest by default with an AWS-managed key. For more control, use a customer managed KMS key. The key policy must allow the execution role to decrypt. Note that the Lambda console and API can still show the plain values to anyone with permission to read the function configuration, so restrict those permissions too.

## 125: How do you sign code for Lambda?

Use AWS Signer to sign deployment packages, then attach a code signing configuration to the function. Lambda checks the signature when you deploy, and it can block unsigned packages. The policy can be set to warn or enforce. This reduces the risk of a tampered package reaching production.

## 126: How do you protect a Lambda function from injection attacks?

Treat `event` input as untrusted. Validate the shape with a schema, such as Zod or Ajv, and use parameterized queries for databases. Do not pass input to `eval`, shell commands or `child_process` without strict checks. If the function fetches a URL from input, check it against an allowlist to avoid server-side request forgery (SSRF) against internal services and the metadata endpoint.

## 127: How do you rotate database credentials used by Lambda?

Store the credentials in Secrets Manager with automatic rotation. Lambda should fetch the secret on startup and refresh it when a connection fails with an authentication error. If the function caches the secret in module scope forever, it will break after a rotation, so add a short cache lifetime or a retry that reloads the secret.

## 128: How do you read CloudWatch Logs with Logs Insights for Lambda?

Use Logs Insights to query the log group, for example to find slow invocations:

```text
filter @type = "REPORT"
| stats avg(@duration), max(@duration), pct(@duration, 95) by bin(5m)
```

For JSON logs, you can filter on fields such as `level` or `orderId`. Logs Insights is good for ad hoc analysis, and metric filters or alarms are better for ongoing alerts.

## 129: How do you reduce CloudWatch Logs cost for a busy Lambda function?

Log less data per request, use a log level setting so debug lines are off in production, and drop large payloads from logs. Set a retention period on each log group, because the default is to keep logs forever. Sampling can help for high-volume debug data, but keep logs for errors complete.

## 130: How do you trace a request across several Lambda functions?

Use AWS X-Ray active tracing on each function, so Lambda sends trace segments. Pass the trace header along when you call other services, which the SDK does with X-Ray instrumentation. For a vendor-neutral setup, use OpenTelemetry with the ADOT Lambda layer, which exports traces and metrics to your chosen backend.

## 131: How do you handle time zones and clocks in Lambda?

Lambda environments use UTC by default. Store timestamps in UTC, such as ISO 8601 strings with a `Z` suffix or epoch milliseconds, and convert for display only. Be careful with `Date` arithmetic in tests, because test machines may use a different local time zone.

## 132: How do you run a Lambda function in more than one AWS region?

Deploy the same stack to each region, and route users to the closest one with Route 53 latency-based routing or CloudFront with multiple origins. Replicate the data with DynamoDB global tables or S3 replication. Decide how writes are handled, because a multi-region write path needs conflict rules.

## 133: How do you plan disaster recovery for a Lambda-based service?

Lambda is regional, so a regional outage affects the functions in that region. Keep the code and infrastructure in source control, deploy it to a second region with infrastructure as code, and copy the data with replication. Test the failover on a schedule. Recovery time depends on how fast you can deploy and redirect traffic, so measure it.

## 134: What is the difference between an EventBridge bus and an SNS topic for Lambda?

SNS is a simple publish and subscribe service where subscribers receive the whole message, with optional filter policies. EventBridge routes events by pattern to many targets, supports schema discovery and has built-in archive and replay. Use SNS for simple fan-out and EventBridge when you need rich filtering, cross-account routing or event archives.

## 135: How do you version event schemas between producers and Lambda consumers?

Add a version field to each event, and avoid breaking changes to existing fields. Add new fields as optional, and have the consumer ignore fields it does not know. For a breaking change, publish a new event type or version, and keep the old one for consumers that have not moved. EventBridge schema registries can store and generate code for schemas.

## 136: What is a poison-pill problem with Kinesis and how is it handled with Lambda?

A poison pill is a record that always fails. Because Kinesis keeps order within a shard, retries block all later records on that shard. Use `BisectBatchOnFunctionError`, `MaximumRetryAttempts` and `MaximumRecordAgeInSeconds` on the event source mapping, and send the failed records to an on-failure destination. Then the shard keeps moving.

## 137: How do you do safe retries of an external API call inside Lambda?

Use exponential backoff with jitter, a retry limit and a timeout on each attempt. Only retry errors that can succeed later, such as 429 and 5xx responses, and use the same idempotency key on each attempt so the other side does not repeat the work. Stop retrying when the Lambda time budget is almost used up.

## 138: What is a Lambda layer's effect on cold start and package size?

Layers are downloaded and unpacked during Init, so a large layer adds to cold start time. A layer that is shared by many functions saves upload size, but it does not reduce the time to load the code. Keep layers small, and remove unused libraries from them.

## 139: How do you control the size of a Lambda response from an API?

API Gateway and Lambda both have payload limits. Synchronous invocations return up to 6 MB, and API Gateway REST APIs have a 10 MB payload limit. For larger results, store the output in S3 and return a presigned URL, or use response streaming where it is supported.

## 140: How do you handle partial failures in a multi-step Lambda workflow without Step Functions?

Write each step's status to a database table, keyed by the workflow ID. Each step checks the status before it runs and writes its result after. A cleanup job scans for stuck workflows and retries or compensates them. This is more work than Step Functions, but it keeps the flow inside your own code and data.

## 141: What is the Lambda cold start impact on p99 latency, and how do you measure it?

Cold starts show up in the tail of the latency distribution, so averages hide them. Measure p95 and p99 with CloudWatch metrics or Logs Insights, and split the results by `Init Duration`. Compare warm and cold invocations separately. If the tail matters, use provisioned concurrency for the critical path and keep the rest on on-demand scaling.

## 142: How do you handle a sudden traffic spike that exceeds the scaling rate of Lambda?

Put a queue in front of the function, so requests wait instead of being rejected. Set reserved or maximum concurrency to match the capacity of the downstream system. Use API Gateway throttling or usage plans for client-side limits. Add a retry with backoff on the client side so temporary throttles do not become failed requests.

## 143: How does Lambda behave when the function's downstream service is slow?

Lambda waits for the downstream call, so each invocation takes longer and uses its concurrency slot for longer. Under load, that can exhaust the account or function concurrency and cause throttles. Set timeouts on downstream calls, use a circuit breaker pattern where it fits, and limit the function's concurrency so a slow dependency does not affect other functions.

## 144: How would you migrate a monolith endpoint to Lambda without downtime?

Put API Gateway or a load balancer in front, and route a small share of traffic to the Lambda version with a weighted rule or a canary alias. Compare errors and latency, then increase the share. Keep the old path until the new one is stable, and use feature flags to switch back fast. Share the same database carefully, so both versions read and write the same data format.

## 145: How do you keep Lambda functions maintainable in a large project?

Use one function per use case instead of one large router, or use a small router inside one function when many routes are closely related. Share code through internal packages, and keep handlers thin. Use infrastructure as code for every function, and enforce the same logging, error format and tracing across all of them.

## 146: What is the difference between at-least-once and exactly-once processing in Lambda?

Lambda event sources are at-least-once in most cases, so the same event can be processed more than once, for example after a retry or a timeout. Exactly-once effects come from the design: idempotent handlers, conditional writes and dedupe keys. Step Functions Standard workflows give exactly-once execution of each state, but the side effects in your own code still need idempotency.

## 147: How do you test for race conditions in Lambda?

Run tests with many concurrent invocations against a test environment, and check the data for duplicates and lost updates. Use conditional writes and check that the test catches a missing guard. Tools such as Artillery or k6 can drive load against an API. Race bugs are hard to reproduce, so design the guards first and test them directly.

## 148: How do you decide between a Lambda function URL, an ALB and API Gateway for a high-traffic endpoint?

An Application Load Balancer is cheaper per request at high volume, has no per-request API fee, and supports Lambda as a target. API Gateway adds features such as usage plans, request validation and caching, but its per-request fee adds up at scale. Function URLs are simplest for one function. Compare the per-million-request cost of each at your expected traffic before choosing.

## 149: How do you handle a Lambda function that must call a service in a different AWS account?

Use cross-account IAM roles. The function assumes a role in the other account with `sts:AssumeRole`, and that role's trust policy names the function's execution role. Keep the session short, cache the temporary credentials until they near expiry, and add an `ExternalId` if a third party is involved.

## 150: How would you explain the main design rules for a production Lambda system?

Keep each function small and single-purpose, and give it only the permissions it needs. Make handlers idempotent, and set timeouts on every call. Put queues and DLQs between services, and watch errors, throttles and latency with alarms. Keep state out of the function, and use Step Functions for multi-step flows. Test the code and the infrastructure the same way, and deploy with versions and aliases so a bad release can be rolled back.
