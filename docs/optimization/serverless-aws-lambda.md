# Serverless and AWS Lambda Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions and answers about making AWS Lambda functions faster and cheaper: 50 easy, 50 moderate and 50 advanced. The answers target the current Lambda managed runtimes, including Node.js 22 and Node.js 24, and the AWS SDK for JavaScript v3.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a cold start in AWS Lambda?](#1-what-is-a-cold-start-in-aws-lambda)
- [2: What is a warm start?](#2-what-is-a-warm-start)
- [3: What are the init phase and the invoke phase?](#3-what-are-the-init-phase-and-the-invoke-phase)
- [4: How does the memory setting affect performance?](#4-how-does-the-memory-setting-affect-performance)
- [5: How much memory does a function get by default?](#5-how-much-memory-does-a-function-get-by-default)
- [6: How is Lambda billed?](#6-how-is-lambda-billed)
- [7: Why can a faster function cost less?](#7-why-can-a-faster-function-cost-less)
- [8: What is AWS Lambda Power Tuning?](#8-what-is-aws-lambda-power-tuning)
- [9: Where do you see the duration and memory of a call?](#9-where-do-you-see-the-duration-and-memory-of-a-call)
- [10: What does the Init Duration value tell you?](#10-what-does-the-init-duration-value-tell-you)
- [11: What is the difference between the Duration and Billed Duration fields?](#11-what-is-the-difference-between-the-duration-and-billed-duration-fields)
- [12: What is the max memory used field?](#12-what-is-the-max-memory-used-field)
- [13: Why does bundling matter for cold starts?](#13-why-does-bundling-matter-for-cold-starts)
- [14: Which tool is common for bundling Node.js Lambda functions?](#14-which-tool-is-common-for-bundling-nodejs-lambda-functions)
- [15: Why should you use the modular AWS SDK v3 clients?](#15-why-should-you-use-the-modular-aws-sdk-v3-clients)
- [16: Is the AWS SDK already available in the Node.js runtime?](#16-is-the-aws-sdk-already-available-in-the-nodejs-runtime)
- [17: Where should you create SDK clients?](#17-where-should-you-create-sdk-clients)
- [18: What is the /tmp folder good for?](#18-what-is-the-tmp-folder-good-for)
- [19: What does ephemeral storage mean?](#19-what-does-ephemeral-storage-mean)
- [20: Why does the timeout setting matter for cost?](#20-why-does-the-timeout-setting-matter-for-cost)
- [21: What is the maximum timeout?](#21-what-is-the-maximum-timeout)
- [22: What is concurrency in Lambda?](#22-what-is-concurrency-in-lambda)
- [23: What is reserved concurrency?](#23-what-is-reserved-concurrency)
- [24: What is provisioned concurrency?](#24-what-is-provisioned-concurrency)
- [25: What is the main cost of provisioned concurrency?](#25-what-is-the-main-cost-of-provisioned-concurrency)
- [26: What is SnapStart?](#26-what-is-snapstart)
- [27: Can Node.js functions use SnapStart?](#27-can-nodejs-functions-use-snapstart)
- [28: Does Lambda run on Graviton processors?](#28-does-lambda-run-on-graviton-processors)
- [29: Why choose arm64 for Lambda?](#29-why-choose-arm64-for-lambda)
- [30: What happens if a native npm package is built for x86_64 and the function runs on arm64?](#30-what-happens-if-a-native-npm-package-is-built-for-x86_64-and-the-function-runs-on-arm64)
- [31: Does the Node.js version matter for performance?](#31-does-the-nodejs-version-matter-for-performance)
- [32: Why do callback handlers matter for speed?](#32-why-do-callback-handlers-matter-for-speed)
- [33: What does context.callbackWaitsForEmptyEventLoop do?](#33-what-does-contextcallbackwaitsforemptyeventloop-do)
- [34: Why should you avoid large dependencies in a Lambda function?](#34-why-should-you-avoid-large-dependencies-in-a-lambda-function)
- [35: What is a good target for a Lambda package size?](#35-what-is-a-good-target-for-a-lambda-package-size)
- [36: Why should you turn off source maps in production bundles?](#36-why-should-you-turn-off-source-maps-in-production-bundles)
- [37: How do logs affect cost and speed?](#37-how-do-logs-affect-cost-and-speed)
- [38: How do you cut the cost of CloudWatch log storage?](#38-how-do-you-cut-the-cost-of-cloudwatch-log-storage)
- [39: Does VPC networking make cold starts slow?](#39-does-vpc-networking-make-cold-starts-slow)
- [40: Why do you need a VPC for some Lambda functions?](#40-why-do-you-need-a-vpc-for-some-lambda-functions)
- [41: What is a gateway VPC endpoint?](#41-what-is-a-gateway-vpc-endpoint)
- [42: Why does a NAT gateway matter for Lambda cost?](#42-why-does-a-nat-gateway-matter-for-lambda-cost)
- [43: What is the Lambda function URL?](#43-what-is-the-lambda-function-url)
- [44: Is API Gateway slower than a function URL?](#44-is-api-gateway-slower-than-a-function-url)
- [45: Why does a batch size matter for queue-triggered functions?](#45-why-does-a-batch-size-matter-for-queue-triggered-functions)
- [46: What is the batching window?](#46-what-is-the-batching-window)
- [47: Why cache results inside the function?](#47-why-cache-results-inside-the-function)
- [48: Why avoid unnecessary AWS calls in the handler?](#48-why-avoid-unnecessary-aws-calls-in-the-handler)
- [49: Should you fetch secrets on every invocation?](#49-should-you-fetch-secrets-on-every-invocation)
- [50: How can you see the cold start rate of a function?](#50-how-can-you-see-the-cold-start-rate-of-a-function)

### Moderate Questions (51-100)

- [51: How do you find the right memory size for a function?](#51-how-do-you-find-the-right-memory-size-for-a-function)
- [52: Why can more memory lower cost even though the price per GB-second is the same?](#52-why-can-more-memory-lower-cost-even-though-the-price-per-gb-second-is-the-same)
- [53: Why might more memory not help an I/O bound function?](#53-why-might-more-memory-not-help-an-io-bound-function)
- [54: How does esbuild tree shaking help a Node.js function?](#54-how-does-esbuild-tree-shaking-help-a-nodejs-function)
- [55: Why do you mark the AWS SDK as external in a bundle?](#55-why-do-you-mark-the-aws-sdk-as-external-in-a-bundle)
- [56: How do you choose between CommonJS and ES modules for Lambda?](#56-how-do-you-choose-between-commonjs-and-es-modules-for-lambda)
- [57: What is top level await and how does it affect init time?](#57-what-is-top-level-await-and-how-does-it-affect-init-time)
- [58: What happens if you load a secret in the init phase and the call fails?](#58-what-happens-if-you-load-a-secret-in-the-init-phase-and-the-call-fails)
- [59: How does the default Node.js HTTP keep-alive behavior help?](#59-how-does-the-default-nodejs-http-keep-alive-behavior-help)
- [60: Why do database connections need special care in Lambda?](#60-why-do-database-connections-need-special-care-in-lambda)
- [61: How do you protect a relational database from Lambda connection spikes?](#61-how-do-you-protect-a-relational-database-from-lambda-connection-spikes)
- [62: Does DynamoDB need connection pooling in Lambda?](#62-does-dynamodb-need-connection-pooling-in-lambda)
- [63: How do you choose between DynamoDB on-demand and provisioned capacity for a Lambda backend?](#63-how-do-you-choose-between-dynamodb-on-demand-and-provisioned-capacity-for-a-lambda-backend)
- [64: How does a batch write help with DynamoDB cost?](#64-how-does-a-batch-write-help-with-dynamodb-cost)
- [65: Why does Lambda concurrency limit scaling?](#65-why-does-lambda-concurrency-limit-scaling)
- [66: How fast can Lambda scale out?](#66-how-fast-can-lambda-scale-out)
- [67: What is the throttling error for an SQS-triggered function?](#67-what-is-the-throttling-error-for-an-sqs-triggered-function)
- [68: Why does the SQS visibility timeout matter for performance?](#68-why-does-the-sqs-visibility-timeout-matter-for-performance)
- [69: How does partial batch response help?](#69-how-does-partial-batch-response-help)
- [70: What is provisioned concurrency auto scaling?](#70-what-is-provisioned-concurrency-auto-scaling)
- [71: How do you set provisioned concurrency on an alias?](#71-how-do-you-set-provisioned-concurrency-on-an-alias)
- [72: What does a cold start look like with provisioned concurrency?](#72-what-does-a-cold-start-look-like-with-provisioned-concurrency)
- [73: How does a deployment cause cold starts?](#73-how-does-a-deployment-cause-cold-starts)
- [74: How do you warm a function without paying for provisioned concurrency?](#74-how-do-you-warm-a-function-without-paying-for-provisioned-concurrency)
- [75: What is the benefit of a smaller number of large functions compared to many small functions?](#75-what-is-the-benefit-of-a-smaller-number-of-large-functions-compared-to-many-small-functions)
- [76: How does a Lambda Layer affect cold starts?](#76-how-does-a-lambda-layer-affect-cold-starts)
- [77: What is the cost trade-off of using Step Functions for workflows?](#77-what-is-the-cost-trade-off-of-using-step-functions-for-workflows)
- [78: How do you cut the cost of a function that calls another function synchronously?](#78-how-do-you-cut-the-cost-of-a-function-that-calls-another-function-synchronously)
- [79: How do Lambda retries affect cost?](#79-how-do-lambda-retries-affect-cost)
- [80: Why should you make functions idempotent?](#80-why-should-you-make-functions-idempotent)
- [81: How does response streaming help performance?](#81-how-does-response-streaming-help-performance)
- [82: What is the payload limit for synchronous invokes?](#82-what-is-the-payload-limit-for-synchronous-invokes)
- [83: Why should you store large files in S3 and pass the key?](#83-why-should-you-store-large-files-in-s3-and-pass-the-key)
- [84: How can you read a large S3 object faster?](#84-how-can-you-read-a-large-s3-object-faster)
- [85: What is the cost effect of logging JSON versus plain text?](#85-what-is-the-cost-effect-of-logging-json-versus-plain-text)
- [86: How does Lambda Powertools help performance?](#86-how-does-lambda-powertools-help-performance)
- [87: What is the effect of X-Ray tracing on latency?](#87-what-is-the-effect-of-x-ray-tracing-on-latency)
- [88: How do you measure p99 latency for a Lambda function?](#88-how-do-you-measure-p99-latency-for-a-lambda-function)
- [89: What is the Lambda Insights extension?](#89-what-is-the-lambda-insights-extension)
- [90: How do Lambda runtime updates affect performance?](#90-how-do-lambda-runtime-updates-affect-performance)
- [91: What is the effect of a large environment variable set?](#91-what-is-the-effect-of-a-large-environment-variable-set)
- [92: How do you handle a slow third party API in a Lambda function?](#92-how-do-you-handle-a-slow-third-party-api-in-a-lambda-function)
- [93: Why do timeouts on outbound HTTP calls matter for cost?](#93-why-do-timeouts-on-outbound-http-calls-matter-for-cost)
- [94: How does DNS resolution affect Lambda speed?](#94-how-does-dns-resolution-affect-lambda-speed)
- [95: What is the cost of a Lambda function that runs on a schedule every minute?](#95-what-is-the-cost-of-a-lambda-function-that-runs-on-a-schedule-every-minute)
- [96: How do you find the most expensive Lambda functions in an account?](#96-how-do-you-find-the-most-expensive-lambda-functions-in-an-account)
- [97: How do you tag Lambda functions for cost tracking?](#97-how-do-you-tag-lambda-functions-for-cost-tracking)
- [98: What is the effect of recursion on Lambda cost?](#98-what-is-the-effect-of-recursion-on-lambda-cost)
- [99: Why set a concurrency limit on a queue consumer?](#99-why-set-a-concurrency-limit-on-a-queue-consumer)
- [100: How do you choose between SQS and Kinesis for a Lambda pipeline?](#100-how-do-you-choose-between-sqs-and-kinesis-for-a-lambda-pipeline)

### Advanced Questions (101-150)

- [101: How does the Lambda execution environment lifecycle affect performance design?](#101-how-does-the-lambda-execution-environment-lifecycle-affect-performance-design)
- [102: Why does Lambda freeze an environment between invocations?](#102-why-does-lambda-freeze-an-environment-between-invocations)
- [103: What is the risk of starting background work after the handler returns?](#103-what-is-the-risk-of-starting-background-work-after-the-handler-returns)
- [104: How do you measure the true cost of the init phase?](#104-how-do-you-measure-the-true-cost-of-the-init-phase)
- [105: How does the init phase billing change affect the cost of cold starts?](#105-how-does-the-init-phase-billing-change-affect-the-cost-of-cold-starts)
- [106: How do you decide between provisioned concurrency and SnapStart for a slow init?](#106-how-do-you-decide-between-provisioned-concurrency-and-snapstart-for-a-slow-init)
- [107: What should you check before you enable SnapStart?](#107-what-should-you-check-before-you-enable-snapstart)
- [108: Why can a snapshot break unique values?](#108-why-can-a-snapshot-break-unique-values)
- [109: How does the environment model change the way you handle connections?](#109-how-does-the-environment-model-change-the-way-you-handle-connections)
- [110: How do you design for a burst of 10,000 requests per second into a Lambda function?](#110-how-do-you-design-for-a-burst-of-10000-requests-per-second-into-a-lambda-function)
- [111: What is the formula for Lambda concurrency?](#111-what-is-the-formula-for-lambda-concurrency)
- [112: When does a Lambda function not fit a high traffic path?](#112-when-does-a-lambda-function-not-fit-a-high-traffic-path)
- [113: How does the cost curve of Lambda compare to a container at steady load?](#113-how-does-the-cost-curve-of-lambda-compare-to-a-container-at-steady-load)
- [114: What is the effect of the Hyperplane networking change on VPC functions?](#114-what-is-the-effect-of-the-hyperplane-networking-change-on-vpc-functions)
- [115: How do you cut data transfer costs for a Lambda function in a region?](#115-how-do-you-cut-data-transfer-costs-for-a-lambda-function-in-a-region)
- [116: Why can a NAT gateway be the main Lambda cost?](#116-why-can-a-nat-gateway-be-the-main-lambda-cost)
- [117: How does the choice of JSON parser affect performance?](#117-how-does-the-choice-of-json-parser-affect-performance)
- [118: Why is serialization a common hidden cost?](#118-why-is-serialization-a-common-hidden-cost)
- [119: How does the Node.js event loop affect Lambda latency?](#119-how-does-the-nodejs-event-loop-affect-lambda-latency)
- [120: When should you use worker threads in a Lambda function?](#120-when-should-you-use-worker-threads-in-a-lambda-function)
- [121: What is the effect of the memory setting on the number of vCPUs?](#121-what-is-the-effect-of-the-memory-setting-on-the-number-of-vcpus)
- [122: How do you choose the memory size for a function that runs both fast and slow paths?](#122-how-do-you-choose-the-memory-size-for-a-function-that-runs-both-fast-and-slow-paths)
- [123: How do you tune a function where cost and latency pull in different directions?](#123-how-do-you-tune-a-function-where-cost-and-latency-pull-in-different-directions)
- [124: How does a faster runtime init help on a cold start?](#124-how-does-a-faster-runtime-init-help-on-a-cold-start)
- [125: Why does bundle format matter for the init time of ESM and CJS?](#125-why-does-bundle-format-matter-for-the-init-time-of-esm-and-cjs)
- [126: How do you find which module is slow at init?](#126-how-do-you-find-which-module-is-slow-at-init)
- [127: What is the cost of a module that runs work on import?](#127-what-is-the-cost-of-a-module-that-runs-work-on-import)
- [128: How do you lazy load a module in Node.js on Lambda?](#128-how-do-you-lazy-load-a-module-in-nodejs-on-lambda)
- [129: How do you size a Lambda function for a database with a hard connection limit?](#129-how-do-you-size-a-lambda-function-for-a-database-with-a-hard-connection-limit)
- [130: What is the role of reserved concurrency in protecting a database?](#130-what-is-the-role-of-reserved-concurrency-in-protecting-a-database)
- [131: How do you handle a fan-out pattern that can overload a downstream API?](#131-how-do-you-handle-a-fan-out-pattern-that-can-overload-a-downstream-api)
- [132: What is the cost risk of retry storms?](#132-what-is-the-cost-risk-of-retry-storms)
- [133: What are the trade-offs of SQS batching with a large batch size?](#133-what-are-the-trade-offs-of-sqs-batching-with-a-large-batch-size)
- [134: How do you tune EventBridge Pipes or Kinesis batching for cost?](#134-how-do-you-tune-eventbridge-pipes-or-kinesis-batching-for-cost)
- [135: How do you compare the cost of Lambda with an ECS or EC2 setup?](#135-how-do-you-compare-the-cost-of-lambda-with-an-ecs-or-ec2-setup)
- [136: What is the effect of a high concurrency account quota on the design?](#136-what-is-the-effect-of-a-high-concurrency-account-quota-on-the-design)
- [137: How do you design Lambda for multi region traffic?](#137-how-do-you-design-lambda-for-multi-region-traffic)
- [138: How do you measure cold start impact in production?](#138-how-do-you-measure-cold-start-impact-in-production)
- [139: Why is an Init Duration average misleading?](#139-why-is-an-init-duration-average-misleading)
- [140: How do you control the variance of Lambda latency?](#140-how-do-you-control-the-variance-of-lambda-latency)
- [141: What role does garbage collection play in Lambda performance?](#141-what-role-does-garbage-collection-play-in-lambda-performance)
- [142: How does the Node.js heap size relate to the Lambda memory setting?](#142-how-does-the-nodejs-heap-size-relate-to-the-lambda-memory-setting)
- [143: How do you cut the cost of big object handling inside a function?](#143-how-do-you-cut-the-cost-of-big-object-handling-inside-a-function)
- [144: What is a good way to handle a large response that is built in memory?](#144-what-is-a-good-way-to-handle-a-large-response-that-is-built-in-memory)
- [145: How does the choice of region affect Lambda cost and latency?](#145-how-does-the-choice-of-region-affect-lambda-cost-and-latency)
- [146: What is the trade-off of using an ARM build of a function with a large native dependency?](#146-what-is-the-trade-off-of-using-an-arm-build-of-a-function-with-a-large-native-dependency)
- [147: How do you keep a Lambda fleet cheap as it grows?](#147-how-do-you-keep-a-lambda-fleet-cheap-as-it-grows)
- [148: Design question: a Lambda API has a p95 of 900 ms, mostly from cold starts. What do you do first?](#148-design-question-a-lambda-api-has-a-p95-of-900-ms-mostly-from-cold-starts-what-do-you-do-first)
- [149: Design question: a nightly job runs 2 million small Lambda calls and costs too much. How do you cut the bill?](#149-design-question-a-nightly-job-runs-2-million-small-lambda-calls-and-costs-too-much-how-do-you-cut-the-bill)
- [150: Design question: a team wants to move a high traffic, steady API from Lambda to containers. What do you check first?](#150-design-question-a-team-wants-to-move-a-high-traffic-steady-api-from-lambda-to-containers-what-do-you-check-first)

---

# Easy Questions (1-50)

## 1: What is a cold start in AWS Lambda?

A cold start happens when Lambda has no ready execution environment for a request, so it must create one. Lambda downloads the code, starts the runtime, and runs your code outside the handler (the init phase) before it calls the handler. The delay from the first two steps is the extra latency that users notice.

## 2: What is a warm start?

A warm start reuses an execution environment that already ran an earlier invocation. Lambda skips the init phase, so only the handler runs. Module-level variables, open connections and files in `/tmp` survive between warm invocations. Warm starts are usually much faster than cold starts.

## 3: What are the init phase and the invoke phase?

The init phase runs once per execution environment. It loads the runtime and runs the code at the top level of your module. The invoke phase runs the handler for each request. Work you put in the init phase is paid for once per environment, so move reusable setup there.

## 4: How does the memory setting affect performance?

Memory is the only size setting you control directly. Lambda gives CPU power in proportion to memory, so a function with more memory gets more CPU and often runs faster. A function that is slow because of CPU work can cost the same or less at a higher memory setting, because it finishes sooner.

## 5: How much memory does a function get by default?

The default is 128 MB and you can set anything from 128 MB to 10,240 MB in 1 MB steps. A function gets one full vCPU at 1,769 MB, and more vCPUs above that point for multi-threaded work.

## 6: How is Lambda billed?

Lambda bills for the number of requests and for duration. Duration is the time your code runs, multiplied by the memory size, measured in GB-seconds. Duration is rounded up to the nearest 1 ms. A faster function uses fewer GB-seconds, which lowers the bill.

## 7: Why can a faster function cost less?

The cost is memory multiplied by time. If you double the memory and the function runs in half the time, the GB-seconds stay the same. If the function runs faster than half the time, the bill drops. Power tuning tests help you find the best point on this curve.

## 8: What is AWS Lambda Power Tuning?

It is an open source tool that runs your function at several memory sizes and reports the time and cost for each one. It runs as an AWS Step Functions state machine that you deploy into your account. Use it to pick a memory size from real data instead of guessing.

## 9: Where do you see the duration and memory of a call?

Each invocation writes a `REPORT` line to CloudWatch Logs. It shows the request ID, the duration, the billed duration, the memory size, the max memory used and, on a cold start, the init duration. The same values are also available as CloudWatch metrics.

## 10: What does the Init Duration value tell you?

Init Duration shows how long the init phase took. It appears only on cold starts. If Init Duration is large, look at your imports and any setup code that runs at the top level of the module.

## 11: What is the difference between the Duration and Billed Duration fields?

Duration is the time your handler and related work took. Billed Duration is the value you pay for, rounded up to the nearest 1 ms. Since August 2025, AWS also bills the init phase for on-demand functions, so the init time can now count toward Billed Duration.

## 12: What is the max memory used field?

It is the most memory the environment used during the invocation. If it stays far below the memory setting, you may pay for memory you do not need. If it gets close to the setting, the function can run out of memory and fail.

## 13: Why does bundling matter for cold starts?

A cold start must download and load your code. A smaller deployment package downloads faster and loads faster. Bundling with a tool such as esbuild joins your modules into one file and removes unused code, which cuts both download and load time.

## 14: Which tool is common for bundling Node.js Lambda functions?

esbuild is the most common choice. It is fast and it supports tree shaking. A typical build command looks like this:

```bash
npx esbuild src/handler.js --bundle --minify --platform=node --target=node22 --outfile=dist/handler.js
```

## 15: Why should you use the modular AWS SDK v3 clients?

The SDK v3 is split into one package per service, such as `@aws-sdk/client-s3`. Importing only the clients you need keeps the bundle small. The older single SDK package loads far more code, which slows cold starts.

```javascript
// Small import: only the DynamoDB client code is loaded
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
```

## 16: Is the AWS SDK already available in the Node.js runtime?

Yes, each managed Node.js runtime includes an AWS SDK for JavaScript v3. You can use it without a package in your bundle. Most teams still bundle their own copy, so the code version is fixed and does not change when AWS updates the runtime.

## 17: Where should you create SDK clients?

Create them outside the handler, at the top level of the module. This way the client is created once per environment and reused on warm starts. Creating a client inside the handler adds setup work to every request.

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient } from "@aws-sdk/lib-dynamodb";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async (event) => {
  // reuse the client created above
};
```

## 18: What is the /tmp folder good for?

Each environment has a writable `/tmp` folder. Files written there stay on warm starts, so you can cache downloaded data in it. The folder is per environment, not shared between environments, and it is cleared when the environment is removed.

## 19: What does ephemeral storage mean?

It is the size of `/tmp`. The default is 512 MB and you can raise it up to 10,240 MB. Raise it only when you need more local space, because more storage costs more.

## 20: Why does the timeout setting matter for cost?

You pay for the time a function runs, including time spent waiting. A function that waits on a slow service keeps billing until it times out. A short timeout stops runaway calls early and keeps the bill down. Set the timeout to a value that is a bit above the normal run time.

## 21: What is the maximum timeout?

The maximum timeout is 15 minutes. Long jobs that exceed this need a different service, such as AWS Step Functions, ECS or Batch.

## 22: What is concurrency in Lambda?

Concurrency is the number of requests a function handles at the same moment. Each request uses one execution environment. A function that gets ten requests at once needs ten environments.

## 23: What is reserved concurrency?

Reserved concurrency sets a maximum for one function and also takes that many slots from the account pool. It protects other functions from being starved. It also limits how hard one function can hit a downstream service. Setting it to 0 turns the function off.

## 24: What is provisioned concurrency?

Provisioned concurrency keeps a set number of environments initialized and ready. Requests to those environments do not have cold starts. You pay for the provisioned environments whether they run requests or not.

## 25: What is the main cost of provisioned concurrency?

You pay a fixed price for each provisioned environment for every hour it is active, plus the normal request and duration charges. This only pays off when cold starts hurt users or when traffic is steady.

## 26: What is SnapStart?

SnapStart takes a snapshot of an initialized environment and restores it for new environments. This removes most of the init time for cold starts. It is available only for some runtimes, such as Java, Python and .NET, and it is not available for Node.js at the time of writing.

## 27: Can Node.js functions use SnapStart?

No. The official runtime list for SnapStart does not include Node.js, so Node.js teams rely on small bundles, fast init code, and provisioned concurrency when cold starts matter. Check the current AWS documentation, because support changes over time.

## 28: Does Lambda run on Graviton processors?

Yes. Lambda supports functions on the arm64 architecture, which runs on AWS Graviton processors. You select the architecture in the function settings or in your infrastructure code.

## 29: Why choose arm64 for Lambda?

Arm64 functions cost less per GB-second than x86_64 functions, which is about 20 percent lower at list price. Many Node.js workloads run as fast or faster on arm64. Test your code on arm64 before switching, because native npm packages must be built for arm64.

## 30: What happens if a native npm package is built for x86_64 and the function runs on arm64?

The function fails at startup or when it loads the package, because the compiled code does not match the processor. Build native dependencies for arm64, or build the bundle on an arm64 machine or in an arm64 build image.

## 31: Does the Node.js version matter for performance?

Yes. Newer Node.js versions usually start faster and run JavaScript faster. Use a current supported runtime such as nodejs22.x or nodejs24.x. Older runtimes are slower and will be deprecated.

## 32: Why do callback handlers matter for speed?

They do not make the code faster, but they add risk. The Node.js 24 runtime removed callback style handlers, so you must use `async` handlers. Async handlers also end when the function returns, so you do not wait for the event loop to empty.

## 33: What does context.callbackWaitsForEmptyEventLoop do?

It controls whether Lambda waits for the event loop to become empty before it returns a callback response. It applies only to callback handlers. In async handlers, the returned promise decides when the response is sent, so you do not need this setting.

## 34: Why should you avoid large dependencies in a Lambda function?

Large dependencies increase the package size, the download time and the init time. Many small utilities can be replaced with native JavaScript or the built-in `node:` modules. Remove packages you do not use, and check the bundle size after each change.

## 35: What is a good target for a Lambda package size?

Keep the zipped package small. A few megabytes is good, and anything near the 50 MB zipped limit (or the 250 MB unzipped limit) should trigger a review. Smaller packages cold start faster and deploy faster.

## 36: Why should you turn off source maps in production bundles?

Source maps are large files that are not used when the code runs. Including them in the package increases the size without helping performance. Build source maps for your error tools if you need them, but do not ship them in the function package.

## 37: How do logs affect cost and speed?

Each log line takes time to write, and CloudWatch Logs charges for ingestion and storage. Log only what you need. Avoid logging full request bodies or large objects on every call.

## 38: How do you cut the cost of CloudWatch log storage?

Set a retention period on each log group, such as 7, 14 or 30 days. Without a retention setting, logs are kept forever and the storage cost keeps growing.

## 39: Does VPC networking make cold starts slow?

Not as much as it used to. Before 2019, each cold start in a VPC could wait many seconds for a network interface. AWS now shares network interfaces across environments, so the penalty is much smaller. Still, a VPC adds some latency, so only attach a function to a VPC when it needs private resources.

## 40: Why do you need a VPC for some Lambda functions?

A function needs a VPC to reach private resources such as an RDS database or an ElastiCache cluster. If the function only calls public AWS APIs, such as DynamoDB or S3, it does not need a VPC and avoids the extra networking setup.

## 41: What is a gateway VPC endpoint?

A gateway endpoint lets resources in a VPC reach S3 or DynamoDB without a NAT gateway. A function in a private subnet can use it to avoid the NAT cost and the NAT hop. Gateway endpoints for these two services have no hourly charge.

## 42: Why does a NAT gateway matter for Lambda cost?

A NAT gateway charges per hour and for each gigabyte of data it processes. A function in a VPC that calls public APIs through a NAT gateway can run up a large bill. Use VPC endpoints for AWS services where you can.

## 43: What is the Lambda function URL?

A function URL is a built-in HTTPS endpoint for one function. It skips API Gateway and avoids its per-request charge. It fits simple APIs and webhooks, but it lacks some API Gateway features such as usage plans and request validation.

## 44: Is API Gateway slower than a function URL?

API Gateway adds some latency and a per-request charge. The REST API type costs more than the HTTP API type. For simple proxy traffic, an HTTP API or a function URL is cheaper and faster.

## 45: Why does a batch size matter for queue-triggered functions?

Lambda reads messages from SQS, Kinesis or DynamoDB Streams in batches. A bigger batch means fewer invocations and fewer requests to pay for. Tune the batch size and the batching window to balance cost against latency.

## 46: What is the batching window?

The batching window is the longest time Lambda waits to fill a batch before it invokes the function. A longer window fills more batches and lowers the cost. A shorter window lowers latency for each message.

## 47: Why cache results inside the function?

Data that changes rarely can be kept in memory between warm invocations. A cache saves calls to a database or an API, which lowers both latency and cost. Set a time to live so the cache does not serve stale data for too long.

```javascript
const cache = new Map();
const TTL_MS = 60_000;

export const handler = async (event) => {
  const hit = cache.get(event.key);
  if (hit && Date.now() - hit.at < TTL_MS) {
    return hit.value;
  }
  const value = await loadValue(event.key); // your data call
  cache.set(event.key, { value, at: Date.now() });
  return value;
};
```

## 48: Why avoid unnecessary AWS calls in the handler?

Each call adds latency and may add cost. A common mistake is to read the same secret or parameter on every request. Read it once at init time or cache it for a set period.

## 49: Should you fetch secrets on every invocation?

No. Fetching a secret on every call adds latency and adds charges to services such as Secrets Manager. Load the secret once, keep it in memory and refresh it on a schedule.

## 50: How can you see the cold start rate of a function?

Count the REPORT lines that contain an Init Duration value and divide by the total invocations. You can run a CloudWatch Logs Insights query for this. A high rate means the function is often without a warm environment, which happens after bursts or deployments.

# Moderate Questions (51-100)

## 51: How do you find the right memory size for a function?

Start with the max memory used value from the REPORT lines. Then run a load test or Power Tuning at several sizes, such as 512, 1024, 1769 and 2048 MB. Choose the size with the lowest cost for an acceptable latency, not the lowest memory.

## 52: Why can more memory lower cost even though the price per GB-second is the same?

Extra CPU shortens the run time. If a CPU-heavy function drops from 2 seconds to 0.8 seconds when memory doubles, the GB-seconds fall even though the memory is larger. This pattern is common for JSON parsing, image work and cryptography.

## 53: Why might more memory not help an I/O bound function?

A function that mostly waits for a database or an HTTP call spends its time on the network, not on CPU. More memory gives little benefit in that case. Lower the memory to the point where the max memory used stays safely under the limit.

## 54: How does esbuild tree shaking help a Node.js function?

Tree shaking removes exports that your code never imports. This works best with ES modules and with packages that mark themselves as side effect free. Use `import` statements and avoid barrel files that re-export whole libraries, because they can stop unused code from being removed.

## 55: Why do you mark the AWS SDK as external in a bundle?

If you mark `@aws-sdk/*` as external, esbuild does not include the SDK in the bundle. The function then uses the SDK in the runtime. This makes the package smaller and faster to deploy, but the SDK version becomes the runtime version. Use it only if you accept that change.

```bash
npx esbuild src/handler.js --bundle --platform=node --target=node22 --external:@aws-sdk/* --outfile=dist/handler.js
```

## 56: How do you choose between CommonJS and ES modules for Lambda?

ES modules allow top level await and they work well with tree shaking. CommonJS avoids some module resolution work. For new code, ES modules with a bundler are the common choice. Measure init time for both forms before you change an existing function.

## 57: What is top level await and how does it affect init time?

Top level await lets the init phase wait for async setup, such as reading a parameter. The init phase does not end until that promise resolves. This is good for one time setup, but slow setup makes every cold start slower.

## 58: What happens if you load a secret in the init phase and the call fails?

The init phase fails and Lambda retries it on the next invocation. Handle expected failures explicitly, and keep init work small so the failure costs little time.

## 59: How does the default Node.js HTTP keep-alive behavior help?

Recent AWS SDK v3 versions reuse HTTP connections in the Node.js runtime. A warm environment sends later requests over an open socket, which skips the TCP and TLS handshake. Create clients once so that this reuse can happen.

## 60: Why do database connections need special care in Lambda?

Each environment opens its own connection. Under load, Lambda can open hundreds of environments at once, which can exhaust the database connection limit. A pool in one environment does not help other environments. Plan for this before you scale.

## 61: How do you protect a relational database from Lambda connection spikes?

Use RDS Proxy or another connection pooler in front of the database. The proxy keeps a small set of connections open and shares them across environments. Also set a low max connection count inside each function, such as one or two.

```javascript
import pg from "pg";

// one small pool per environment, created at init time
const pool = new pg.Pool({ max: 2, connectionString: process.env.DB_URL });

export const handler = async () => {
  const { rows } = await pool.query("select now()");
  return rows[0];
};
```

## 62: Does DynamoDB need connection pooling in Lambda?

No. DynamoDB uses HTTPS requests, so there is no long lived database connection to pool. The SDK client reuses HTTP connections, and the main concern is throughput and request cost instead.

## 63: How do you choose between DynamoDB on-demand and provisioned capacity for a Lambda backend?

On-demand suits traffic that is spiky or hard to predict. Provisioned capacity with auto scaling is cheaper for steady traffic. Check the per-request price at your traffic level before you choose.

## 64: How does a batch write help with DynamoDB cost?

BatchWriteItem sends up to 25 put or delete requests in one call. It cuts round trips from the function, which lowers duration. Handle the unprocessed items that the call returns, and retry them with backoff.

## 65: Why does Lambda concurrency limit scaling?

Each function scales up to its reserved limit, and the whole account has a regional concurrency quota. Scaling also has a rate limit, so a sudden burst can see throttling even when the quota is high. Watch the Throttles metric during bursts.

## 66: How fast can Lambda scale out?

Lambda adds up to 1,000 environments every 10 seconds for each function, subject to the account quota. Traffic that rises faster than this gets throttled. Provisioned concurrency or a queue in front of the function can smooth such bursts.

## 67: What is the throttling error for an SQS-triggered function?

For SQS, throttled messages go back to the queue and are retried after the visibility timeout. The messages are not lost. Use the event source mapping's maximum concurrency setting to control how fast messages are read.

## 68: Why does the SQS visibility timeout matter for performance?

The visibility timeout should be at least six times the function timeout, as AWS recommends for SQS triggers. If it is too short, messages become visible again while the function still runs, which causes duplicate work and wasted duration.

## 69: How does partial batch response help?

With SQS, Kinesis or DynamoDB Streams, you can return the IDs of only the failed records. Lambda then retries just those records instead of the whole batch. This avoids repeating work that already succeeded.

## 70: What is provisioned concurrency auto scaling?

Application Auto Scaling can change the number of provisioned environments on a schedule or based on utilization. This keeps capacity near the real demand, so you pay for less idle capacity than a fixed setting.

## 71: How do you set provisioned concurrency on an alias?

Provisioned concurrency applies to a published version or an alias, not to `$LATEST`. You publish a version, point an alias at it, and set the provisioned concurrency on that alias. This also lets you shift traffic between versions.

## 72: What does a cold start look like with provisioned concurrency?

Requests that hit a provisioned environment do not run the init phase, so they start fast. If traffic goes above the provisioned count, the extra requests use on-demand environments and can cold start. Monitor the spillover to see if you need more.

## 73: How does a deployment cause cold starts?

A new version creates new environments. The old environments are retired over time, so the first requests after a deploy usually hit cold environments. Use provisioned concurrency with a rolling alias, or warm the new version with test traffic before you move users.

## 74: How do you warm a function without paying for provisioned concurrency?

A scheduled event can call the function every few minutes to keep one environment warm. This works for light traffic and helps with the first request after an idle period. It does not cover bursts, so it is a partial fix.

## 75: What is the benefit of a smaller number of large functions compared to many small functions?

Each function has its own cold starts and scaling limits. A single larger function may hit warm environments more often. The trade-off is that a large function can carry more code and a bigger package. Measure both shapes for your workload.

## 76: How does a Lambda Layer affect cold starts?

A layer is extra code that Lambda mounts with your function. The layer download and mount add to the cold start. Layers that hold large packages can slow init. Bundling into the function package often gives faster and simpler cold starts for Node.js.

## 77: What is the cost trade-off of using Step Functions for workflows?

Step Functions charges for state transitions, which can add up for chatty workflows. Lambda charges for each short step as well. Combine small steps into one function when they always run together, and keep Step Functions for real orchestration.

## 78: How do you cut the cost of a function that calls another function synchronously?

The caller pays for the wait time. Use an asynchronous invoke or a queue when the caller does not need the result right away. This keeps the caller's duration short and lowers its bill.

## 79: How do Lambda retries affect cost?

Asynchronous invocations retry twice by default after an error. Each retry is billed as a new invocation. Set a maximum age and a retry count that fit the work, and send failures to a dead letter queue or an on-failure destination.

## 80: Why should you make functions idempotent?

Retries and duplicates are normal in event driven systems. An idempotent function gives the same result when it runs twice. This prevents double charges and duplicate writes, and it lets you raise retries safely without extra cost from bad data.

## 81: How does response streaming help performance?

Response streaming sends bytes to the client as they are produced, instead of after the whole body is ready. The client sees the first bytes sooner, which lowers the time to first byte. It is useful for large responses and for AI text output.

```javascript
export const handler = awslambda.streamifyResponse(
  async (event, responseStream, context) => {
    responseStream.setContentType("text/plain");
    for (const chunk of ["first part ", "second part"]) {
      responseStream.write(chunk);
    }
    responseStream.end();
  },
);
```

## 82: What is the payload limit for synchronous invokes?

The synchronous request and response payloads are limited to 6 MB. Large data should go to S3 with a pointer in the event. Passing large payloads through the function adds memory use and duration.

## 83: Why should you store large files in S3 and pass the key?

S3 holds big objects cheaply and the function reads only what it needs. Passing the object through the event adds size limits, memory use and time. A pointer keeps the event small and fast to move.

## 84: How can you read a large S3 object faster?

Read it in ranges with parallel GetObject calls, using the `Range` option. Stream the body instead of loading it all into memory. This lowers memory needs and can shorten the run time.

## 85: What is the cost effect of logging JSON versus plain text?

Structured JSON logs are easier to query, but they can be larger. Pick the fields you need and avoid dumping whole objects. Smaller logs cost less to ingest and store.

## 86: How does Lambda Powertools help performance?

Powertools for AWS Lambda provides logging, tracing, metrics and idempotency helpers for Node.js. The idempotency helper stores results in DynamoDB, so duplicate calls skip work. It adds a small cost for the table, but it prevents repeated work and double writes.

## 87: What is the effect of X-Ray tracing on latency?

Active tracing adds a small overhead to each invocation and a charge for traces. Turn it on for the functions you need to debug or tune, and use sampling to keep the trace cost down.

## 88: How do you measure p99 latency for a Lambda function?

Use the Duration metric in CloudWatch with the p99 statistic. Also check the cold start rate, since cold starts raise the tail. Compare the p99 with and without cold starts to see which part causes the slow requests.

## 89: What is the Lambda Insights extension?

Lambda Insights is a CloudWatch feature that adds a layer and reports CPU, memory, network and init metrics per function. It adds a small cost per function and per metric. Use it for tuning, and turn it off for functions that do not need it.

## 90: How do Lambda runtime updates affect performance?

AWS patches and updates the managed runtime. Most updates are safe, and some improve speed. Pin your code to a current runtime, test it on new versions, and watch for regressions after a change.

## 91: What is the effect of a large environment variable set?

Environment variables are loaded with the function config. Very large values slow the config load and count toward the total size limit of 4 KB. Store big values in Parameter Store or Secrets Manager and read them once at init.

## 92: How do you handle a slow third party API in a Lambda function?

Set a short timeout on the HTTP call, so the function does not wait until it times out. Retry only safe calls, with backoff. Use a circuit breaker or a cached value when the upstream is slow, so one slow service does not hold up every request.

## 93: Why do timeouts on outbound HTTP calls matter for cost?

If the call has no timeout, the function waits the whole time and you pay for the wait. Set the socket and request timeouts in the SDK or HTTP client. Check that the function timeout is longer than the outbound timeout.

## 94: How does DNS resolution affect Lambda speed?

Each new connection needs a DNS lookup. Keeping connections open removes most lookups. For calls to a fixed host, keeping the HTTP agent alive helps the most.

## 95: What is the cost of a Lambda function that runs on a schedule every minute?

A minute schedule makes 43,200 invocations a month for one function. Each run pays for requests and duration. Use a longer interval, or a queue that batches the work, when the job does not need to run every minute.

## 96: How do you find the most expensive Lambda functions in an account?

Use Cost Explorer with a filter on Lambda, or the Cost and Usage Report, grouped by function tags. Tag functions with an owner and a service name, so you can see the cost per team or per feature.

## 97: How do you tag Lambda functions for cost tracking?

Add tags to each function in your IaC. Activate the tags as cost allocation tags in the billing console. Tags show up in cost reports after a delay, so set them early.

## 98: What is the effect of recursion on Lambda cost?

A function that calls itself, directly or through a queue, can run in a loop and create huge costs. Lambda has a recursion detection feature for some event sources, but you should still add a counter in the event payload and stop the chain after a set depth.

## 99: Why set a concurrency limit on a queue consumer?

Without a limit, a large queue can start hundreds of environments at once and overload a database or API. A maximum concurrency on the event source mapping keeps the rate steady, which can cut both errors and retry costs.

## 100: How do you choose between SQS and Kinesis for a Lambda pipeline?

SQS suits independent messages where each message is handled once and order is not critical. Kinesis suits ordered streams with many consumers and high throughput. Kinesis charges per shard, so pick the one that matches the traffic and the ordering needs.

# Advanced Questions (101-150)

## 101: How does the Lambda execution environment lifecycle affect performance design?

An environment goes through init, many invokes and then shutdown. Lambda can freeze it between calls and can recycle it at any time. Design for many short lives: put setup in init, keep request work in the handler, and never rely on an environment staying up.

## 102: Why does Lambda freeze an environment between invocations?

Lambda freezes the environment when no request is running, so background timers and work after the response may not run. Work that must finish should complete before the handler returns. Otherwise it runs late, or only partly, on the next invoke.

## 103: What is the risk of starting background work after the handler returns?

The work may stall while the environment is frozen, then run during a later request and inflate its duration. It can also finish in the wrong request context. Await all work in the handler, or send it to a queue.

## 104: How do you measure the true cost of the init phase?

Compare the Init Duration of cold starts with the average Duration of warm starts. Multiply the init time by the memory size to get GB-seconds. Multiply that by the cold start rate and the price per GB-second to get the monthly cost of init.

## 105: How does the init phase billing change affect the cost of cold starts?

Since August 2025, the init phase counts in Billed Duration for on-demand functions. A slow init now costs money in addition to hurting latency. Cutting init time is therefore both a speed and a cost goal, and it helps most for functions with frequent cold starts.

## 106: How do you decide between provisioned concurrency and SnapStart for a slow init?

SnapStart fits runtimes it supports and cuts init time. It adds charges for the snapshot cache and for each restore, but it has no fixed hourly price per environment like provisioned concurrency. Provisioned concurrency works on Node.js and removes cold starts entirely, but you pay for idle capacity. For Node.js, the usual path is a smaller bundle plus provisioned concurrency only where latency needs it.

## 107: What should you check before you enable SnapStart?

Check that the runtime is supported. Check that the code is safe to snapshot. Random values, network connections, and unique IDs created at init can repeat across restored copies. Use runtime hooks to refresh such state after restore.

## 108: Why can a snapshot break unique values?

A snapshot copies memory. If a random seed, a connection or a generated ID is created in init, every restored copy has the same value. This can cause duplicate IDs or reused connections. Recreate those values in the handler or in a restore hook.

## 109: How does the environment model change the way you handle connections?

Each environment has its own pool, so total connections grow with the number of environments. A pool of 10 in each of 500 environments means 5,000 connections. Limit the pool per environment and use a proxy or a serverless database that accepts many clients.

## 110: How do you design for a burst of 10,000 requests per second into a Lambda function?

Estimate the duration and the concurrency, which is requests per second times duration in seconds. A 100 ms function at 10,000 requests per second needs about 1,000 environments. Check the account quota, raise it if needed, set reserved concurrency to protect other functions, and use provisioned concurrency or a queue to handle the ramp.

## 111: What is the formula for Lambda concurrency?

Concurrency equals requests per second multiplied by the average duration in seconds. For example, 500 requests per second at 0.2 seconds each needs about 100 concurrent environments. Use it to size reserved and provisioned concurrency.

## 112: When does a Lambda function not fit a high traffic path?

A function is a poor fit for constant high traffic with very low latency needs. At steady high load, a container or a server with connection pooling can cost less per request and respond with lower variance. Compare the monthly cost at your real traffic before you commit.

## 113: How does the cost curve of Lambda compare to a container at steady load?

Lambda costs grow with every request and every millisecond. A container has a fixed monthly cost that is spread over its capacity. At low or spiky traffic Lambda wins. At high, steady traffic a container often wins, and the break-even point depends on the memory size and the duration.

## 114: What is the effect of the Hyperplane networking change on VPC functions?

Lambda now creates one network interface per subnet and security group combination, not per environment. This removed most of the VPC cold start delay. The change means you should still avoid many distinct security group combinations, because each one adds its own interface.

## 115: How do you cut data transfer costs for a Lambda function in a region?

Keep the function in the same region and the same availability zone as its data when you can. Cross region calls add transfer charges and latency. Use VPC endpoints to keep S3 and DynamoDB traffic inside AWS.

## 116: Why can a NAT gateway be the main Lambda cost?

Each gigabyte that passes through the NAT gateway is charged. A function that downloads large files through the NAT gateway pays for both the NAT and the Lambda time. Use S3 gateway endpoints and move large downloads to the path that needs them.

## 117: How does the choice of JSON parser affect performance?

JSON parsing takes CPU time, and large payloads make it a hot spot. Parse only once, and avoid parsing the same body in several middleware steps. For very large payloads, stream the parse or use a faster parser after you measure.

## 118: Why is serialization a common hidden cost?

Turning objects into JSON or into SDK input takes time, and large objects make it slow. Build only the fields you need, and avoid sending whole records when a key or a summary is enough.

## 119: How does the Node.js event loop affect Lambda latency?

Lambda runs one request per environment at a time, so the event loop is free between requests. A long synchronous loop blocks the response and adds to the duration. Break heavy CPU work into smaller pieces, or move it to a worker thread or a different service.

## 120: When should you use worker threads in a Lambda function?

Use worker threads when a function must do heavy CPU work and the work can split into parallel parts. Worker threads use extra cores, which need more memory, so the memory setting must rise. Measure whether the faster run costs less overall.

## 121: What is the effect of the memory setting on the number of vCPUs?

Lambda allocates vCPUs in proportion to memory. A function at 3,538 MB has about two vCPUs. Single threaded Node.js code gains little from a second vCPU, so extra memory helps only for parallel work or for the CPU time that one thread can use.

## 122: How do you choose the memory size for a function that runs both fast and slow paths?

Set the memory for the slow path, because it sets the peak need. Then check the cost of the fast path. If most calls are fast, a lower memory size may cut the bill. Power Tuning with a realistic input mix gives the best answer.

## 123: How do you tune a function where cost and latency pull in different directions?

Set a clear target, such as p95 under 300 ms, and find the lowest cost that meets it. Use Power Tuning to map cost against latency for each memory size. Re-run the test after code changes, because the curve moves.

## 124: How does a faster runtime init help on a cold start?

Faster init reduces the time from the first request to the handler. It reduces Billed Duration on cold starts and the latency that users see. Each saved millisecond counts when cold starts are frequent.

## 125: Why does bundle format matter for the init time of ESM and CJS?

ESM loading uses an async module graph, and CJS loads synchronously. In practice a single bundled file in either format loads quickly. Test both with your real dependencies before you pick one, because some packages are slower in ESM.

## 126: How do you find which module is slow at init?

Log the time at the top of each import and at the end of init. Use the Node.js `--cpu-prof` profile in a local test with the same dependencies. Look for large packages that run work on import, such as ones that build caches or read config.

## 127: What is the cost of a module that runs work on import?

It runs for every cold start. A module that parses a large file or builds a big index at import time adds init time to every new environment. Move the work to a lazy function and call it once when it is needed.

## 128: How do you lazy load a module in Node.js on Lambda?

Use a dynamic `import()` inside the code path that needs the module, and cache the result. This keeps the init phase small for requests that do not use the module. The first request that uses it pays the load cost.

```javascript
let pdfLib;

export const handler = async (event) => {
  pdfLib ??= await import("pdf-lib"); // loaded once, on first use
  // use pdfLib here
};
```

## 129: How do you size a Lambda function for a database with a hard connection limit?

Count the peak environments and multiply by the pool size per environment. Keep the total under the database limit with room for admin connections. Add reserved concurrency so the peak stays under the limit.

## 130: What is the role of reserved concurrency in protecting a database?

Reserved concurrency caps the number of environments for a function, so it caps the number of database connections it can open. It is the simplest guard against overloading a database from one function. Pair it with a proxy for smoother pooling.

## 131: How do you handle a fan-out pattern that can overload a downstream API?

Put a queue between the fan-out and the downstream call. Set maximum concurrency on the consumer to match the downstream rate limit. This smooths the traffic and avoids retry storms that raise cost.

## 132: What is the cost risk of retry storms?

When a downstream service fails, each failed call retries and the retries stack up. Each retry runs the function again and pays for its duration. Use exponential backoff with jitter, a circuit breaker, and a dead letter queue to stop the storm.

## 133: What are the trade-offs of SQS batching with a large batch size?

A large batch cuts the number of invocations and the cost per message. A failure can force a retry of the whole batch, so the work is repeated. Partial batch responses reduce that waste, and a moderate batch size keeps the risk small.

## 134: How do you tune EventBridge Pipes or Kinesis batching for cost?

Use a batch size and a batching window that match the throughput. Larger batches cut invocations and the per-request cost, but they add latency. Set the window to the longest delay that the use case can accept.

## 135: How do you compare the cost of Lambda with an ECS or EC2 setup?

Model the monthly requests, the average duration, the memory size and the data transfer. Add the fixed costs for the container platform, such as the load balancer and the idle capacity. Compare at your real traffic, and include the cost of cold starts or provisioned concurrency.

## 136: What is the effect of a high concurrency account quota on the design?

A high quota lets a burst scale, but it can also let one bad function consume all the capacity. Set reserved concurrency for critical functions, and keep a buffer in the account quota for the rest.

## 137: How do you design Lambda for multi region traffic?

Deploy the function in each region close to its users, and replicate the data they need. Use latency based routing or a global endpoint to send users to the closest copy. Remember that each region has its own quota, its own provisioned concurrency and its own cold starts.

## 138: How do you measure cold start impact in production?

Tag the cold start metrics, such as Init Duration, and compare the p99 latency with and without cold starts. Run synthetic checks after each deploy, and alert when the cold start rate passes a threshold you set from the baseline.

## 139: Why is an Init Duration average misleading?

Cold starts are rare for most functions, so the average hides the spike. Look at the distribution, such as p50, p95 and p99, of the init time for the cold start requests only. A small number of very slow inits can drive the user complaints.

## 140: How do you control the variance of Lambda latency?

Most variance comes from cold starts, GC pauses, slow downstream calls and noisy neighbors on the host. Keep the bundle small, reuse connections, use timeouts, and set provisioned concurrency where variance matters most.

## 141: What role does garbage collection play in Lambda performance?

The V8 garbage collector runs during a request and can add pauses, especially when the heap is big. Keep the heap small by streaming data and avoiding large temporary arrays. Set the memory size so the heap has room, because a small limit forces more collections.

## 142: How does the Node.js heap size relate to the Lambda memory setting?

Lambda memory covers the whole process, not only the V8 heap. If you give too little memory, the heap is small and garbage collection runs often. If the process uses more memory than set, the function fails with an out of memory error.

## 143: How do you cut the cost of big object handling inside a function?

Avoid copying big objects. Use streams for large data, parse only the fields you need, and free references when you are done. Lower peak memory means a smaller memory setting can work, which cuts GB-seconds.

## 144: What is a good way to handle a large response that is built in memory?

Stream it when the client supports it, or write it to S3 and return a pre-signed URL. Both options keep the function memory low and avoid the 6 MB payload limit of synchronous responses.

## 145: How does the choice of region affect Lambda cost and latency?

Prices differ by region, and the latency to users and to data depends on the location. Pick a region near the data and the users, and check the regional price before you launch. Moving a function is a real migration, so decide early.

## 146: What is the trade-off of using an ARM build of a function with a large native dependency?

The native dependency must support arm64, and older packages may not. A native build can also run slower on some workloads. Test the arm64 build with real traffic, and compare the cost per request before you switch the whole fleet.

## 147: How do you keep a Lambda fleet cheap as it grows?

Review the top functions by cost each month, remove unused functions and versions, set log retention, and tag each function with an owner. Tune memory after each major code change, because the best size moves when the code changes.

## 148: Design question: a Lambda API has a p95 of 900 ms, mostly from cold starts. What do you do first?

Measure the init time and the cold start rate for each function. Cut the bundle size and the init work first, since these help every cold start for free. Then add provisioned concurrency to the routes that need it most, and tune the memory size for the handler work.

## 149: Design question: a nightly job runs 2 million small Lambda calls and costs too much. How do you cut the bill?

Batch the work. Group items into larger messages or use a single function that handles a batch of items per call. Cut per-call overhead by reusing clients and connections, and tune memory with Power Tuning. Compare the new cost per item with the old one.

## 150: Design question: a team wants to move a high traffic, steady API from Lambda to containers. What do you check first?

Check the monthly cost at the real request rate and duration, including API Gateway or load balancer fees, data transfer and provisioned concurrency. Check the latency target and the connection needs, such as database pooling. Only move if the container setup is cheaper or meets the target better with less risk.
