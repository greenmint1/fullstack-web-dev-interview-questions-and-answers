# Serverless Cold Starts Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about serverless cold starts across platforms: 50 easy, 50 moderate and 50 advanced. The answers cover AWS Lambda (Node.js 22 and Node.js 24 managed runtimes, AWS SDK for JavaScript v3), Google Cloud Run, Azure Functions Flex Consumption, Vercel Fluid compute, Cloudflare Workers and edge functions. Platform limits and billing rules change often, so check the provider's docs before you rely on a specific number.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a cold start?](#1-what-is-a-cold-start)
- [2: What is a warm start?](#2-what-is-a-warm-start)
- [3: What are the init phase and the invoke phase in AWS Lambda?](#3-what-are-the-init-phase-and-the-invoke-phase-in-aws-lambda)
- [4: How do you see the cold start time for a Lambda function?](#4-how-do-you-see-the-cold-start-time-for-a-lambda-function)
- [5: What does the Init Duration value tell you?](#5-what-does-the-init-duration-value-tell-you)
- [6: Why does memory size affect cold start time in AWS Lambda?](#6-why-does-memory-size-affect-cold-start-time-in-aws-lambda)
- [7: How does Lambda bill for memory and time?](#7-how-does-lambda-bill-for-memory-and-time)
- [8: Did Lambda used to bill for the init phase?](#8-did-lambda-used-to-bill-for-the-init-phase)
- [9: What changed in the Lambda INIT billing?](#9-what-changed-in-the-lambda-init-billing)
- [10: What is provisioned concurrency?](#10-what-is-provisioned-concurrency)
- [11: Is provisioned concurrency free of cold starts?](#11-is-provisioned-concurrency-free-of-cold-starts)
- [12: What is SnapStart?](#12-what-is-snapstart)
- [13: Which Lambda runtimes support SnapStart?](#13-which-lambda-runtimes-support-snapstart)
- [14: Why does package size affect cold starts?](#14-why-does-package-size-affect-cold-starts)
- [15: What is bundling?](#15-what-is-bundling)
- [16: Which bundler do people often use for Node.js Lambda functions?](#16-which-bundler-do-people-often-use-for-nodejs-lambda-functions)
- [17: Why should you use the AWS SDK for JavaScript v3 for Lambda?](#17-why-should-you-use-the-aws-sdk-for-javascript-v3-for-lambda)
- [18: Where should you create SDK clients in a Lambda function?](#18-where-should-you-create-sdk-clients-in-a-lambda-function)
- [19: Is the AWS SDK already available in the Node.js Lambda runtime?](#19-is-the-aws-sdk-already-available-in-the-nodejs-lambda-runtime)
- [20: What is the /tmp folder used for in Lambda?](#20-what-is-the-tmp-folder-used-for-in-lambda)
- [21: What does Lambda ephemeral storage mean?](#21-what-does-lambda-ephemeral-storage-mean)
- [22: What is reserved concurrency and how does it relate to cold starts?](#22-what-is-reserved-concurrency-and-how-does-it-relate-to-cold-starts)
- [23: What is the timeout setting and does it affect cold starts?](#23-what-is-the-timeout-setting-and-does-it-affect-cold-starts)
- [24: What is a Cloud Run instance?](#24-what-is-a-cloud-run-instance)
- [25: What is the min instances setting in Cloud Run?](#25-what-is-the-min-instances-setting-in-cloud-run)
- [26: What is startup CPU boost in Cloud Run?](#26-what-is-startup-cpu-boost-in-cloud-run)
- [27: How do you turn on startup CPU boost in Cloud Run?](#27-how-do-you-turn-on-startup-cpu-boost-in-cloud-run)
- [28: What is a Cloud Run cold start?](#28-what-is-a-cloud-run-cold-start)
- [29: What is Azure Functions Flex Consumption?](#29-what-is-azure-functions-flex-consumption)
- [30: What are always-ready instances in Flex Consumption?](#30-what-are-always-ready-instances-in-flex-consumption)
- [31: What is the Vercel Fluid compute model?](#31-what-is-the-vercel-fluid-compute-model)
- [32: What are Cloudflare Workers?](#32-what-are-cloudflare-workers)
- [33: What is an isolate?](#33-what-is-an-isolate)
- [34: What are Lambda@Edge and CloudFront Functions?](#34-what-are-lambdaedge-and-cloudfront-functions)
- [35: Does the memory size affect the Lambda CPU?](#35-does-the-memory-size-affect-the-lambda-cpu)
- [36: What is Lambda Power Tuning?](#36-what-is-lambda-power-tuning)
- [37: What is Graviton and how does it help Lambda?](#37-what-is-graviton-and-how-does-it-help-lambda)
- [38: What is a VPC and why do people think it slows Lambda?](#38-what-is-a-vpc-and-why-do-people-think-it-slows-lambda)
- [39: What is a connection pool and why does it matter for cold starts?](#39-what-is-a-connection-pool-and-why-does-it-matter-for-cold-starts)
- [40: What is a cold start in a Node.js function that loads many modules?](#40-what-is-a-cold-start-in-a-nodejs-function-that-loads-many-modules)
- [41: What is lazy loading in Node.js?](#41-what-is-lazy-loading-in-nodejs)
- [42: Why are top-level await and module-level work a concern?](#42-why-are-top-level-await-and-module-level-work-a-concern)
- [43: What is a deployment package?](#43-what-is-a-deployment-package)
- [44: What is the Lambda Node.js handler export?](#44-what-is-the-lambda-nodejs-handler-export)
- [45: What is a warm pool?](#45-what-is-a-warm-pool)
- [46: Do cold starts happen on every request?](#46-do-cold-starts-happen-on-every-request)
- [47: How can you tell that a deployment caused a cold start spike?](#47-how-can-you-tell-that-a-deployment-caused-a-cold-start-spike)
- [48: What does a request-based billing model mean for cold starts?](#48-what-does-a-request-based-billing-model-mean-for-cold-starts)
- [49: What is an execution environment in Lambda?](#49-what-is-an-execution-environment-in-lambda)
- [50: What is the first thing you should measure to reduce cold starts?](#50-what-is-the-first-thing-you-should-measure-to-reduce-cold-starts)

### Moderate Questions (51-100)

- [51: How do you set provisioned concurrency for a Lambda alias?](#51-how-do-you-set-provisioned-concurrency-for-a-lambda-alias)
- [52: How do you scale provisioned concurrency with a schedule?](#52-how-do-you-scale-provisioned-concurrency-with-a-schedule)
- [53: How does Lambda handle requests above the provisioned concurrency?](#53-how-does-lambda-handle-requests-above-the-provisioned-concurrency)
- [54: How do you turn on SnapStart for a Java function?](#54-how-do-you-turn-on-snapstart-for-a-java-function)
- [55: What do you need to handle with SnapStart?](#55-what-do-you-need-to-handle-with-snapstart)
- [56: Why is esbuild faster than many older bundlers?](#56-why-is-esbuild-faster-than-many-older-bundlers)
- [57: How do you check the size of a bundle?](#57-how-do-you-check-the-size-of-a-bundle)
- [58: What does tree shaking do?](#58-what-does-tree-shaking-do)
- [59: How do you keep the AWS SDK out of a Lambda bundle?](#59-how-do-you-keep-the-aws-sdk-out-of-a-lambda-bundle)
- [60: What is ESM versus CommonJS for cold starts?](#60-what-is-esm-versus-commonjs-for-cold-starts)
- [61: How do you set the Lambda architecture to arm64?](#61-how-do-you-set-the-lambda-architecture-to-arm64)
- [62: What is the risk of switching a Lambda to arm64?](#62-what-is-the-risk-of-switching-a-lambda-to-arm64)
- [63: How do you measure cold starts in Lambda over time?](#63-how-do-you-measure-cold-starts-in-lambda-over-time)
- [64: What is the Lambda Init Duration metric?](#64-what-is-the-lambda-init-duration-metric)
- [65: Why does the Node.js runtime matter for cold starts?](#65-why-does-the-nodejs-runtime-matter-for-cold-starts)
- [66: What is a Lambda layer and does it help cold starts?](#66-what-is-a-lambda-layer-and-does-it-help-cold-starts)
- [67: What are Lambda extensions and what do they add to a cold start?](#67-what-are-lambda-extensions-and-what-do-they-add-to-a-cold-start)
- [68: What is a Lambda function URL?](#68-what-is-a-lambda-function-url)
- [69: What is the difference between API Gateway REST and HTTP APIs for cold starts?](#69-what-is-the-difference-between-api-gateway-rest-and-http-apis-for-cold-starts)
- [70: How do you use Promise.all in init code to speed up a cold start?](#70-how-do-you-use-promiseall-in-init-code-to-speed-up-a-cold-start)
- [71: Should you fetch secrets during init or per request?](#71-should-you-fetch-secrets-during-init-or-per-request)
- [72: How do you cache data across warm Lambda requests?](#72-how-do-you-cache-data-across-warm-lambda-requests)
- [73: What is the risk of putting a database connection at module scope?](#73-what-is-the-risk-of-putting-a-database-connection-at-module-scope)
- [74: What is Amazon RDS Proxy and how does it help?](#74-what-is-amazon-rds-proxy-and-how-does-it-help)
- [75: How does the VPC setting affect Lambda cold starts today?](#75-how-does-the-vpc-setting-affect-lambda-cold-starts-today)
- [76: What is a NAT gateway and why does it matter for Lambda in a VPC?](#76-what-is-a-nat-gateway-and-why-does-it-matter-for-lambda-in-a-vpc)
- [77: How does Cloud Run concurrency affect cold starts?](#77-how-does-cloud-run-concurrency-affect-cold-starts)
- [78: How do you set min instances in Cloud Run with gcloud?](#78-how-do-you-set-min-instances-in-cloud-run-with-gcloud)
- [79: Does Cloud Run's CPU setting affect startup?](#79-does-cloud-runs-cpu-setting-affect-startup)
- [80: Why should a Cloud Run container start fast?](#80-why-should-a-cloud-run-container-start-fast)
- [81: How do you make a Node.js Cloud Run image smaller?](#81-how-do-you-make-a-nodejs-cloud-run-image-smaller)
- [82: What is the Cloud Run request-based billing versus instance-based billing?](#82-what-is-the-cloud-run-request-based-billing-versus-instance-based-billing)
- [83: How do you warm up Cloud Run instances before traffic arrives?](#83-how-do-you-warm-up-cloud-run-instances-before-traffic-arrives)
- [84: What is Azure Functions cold start in the Consumption plan?](#84-what-is-azure-functions-cold-start-in-the-consumption-plan)
- [85: How do you set always-ready instances in Azure Functions?](#85-how-do-you-set-always-ready-instances-in-azure-functions)
- [86: What is the Azure Functions run from package option?](#86-what-is-the-azure-functions-run-from-package-option)
- [87: What is Vercel's bytecode caching for functions?](#87-what-is-vercels-bytecode-caching-for-functions)
- [88: How do you keep a Vercel function warm?](#88-how-do-you-keep-a-vercel-function-warm)
- [89: What is the Vercel function duration limit and how does it matter?](#89-what-is-the-vercel-function-duration-limit-and-how-does-it-matter)
- [90: How do you make a Cloudflare Worker start faster?](#90-how-do-you-make-a-cloudflare-worker-start-faster)
- [91: What is a Cloudflare Worker's startup time limit?](#91-what-is-a-cloudflare-workers-startup-time-limit)
- [92: How do you use a Durable Object or KV cache with a Worker?](#92-how-do-you-use-a-durable-object-or-kv-cache-with-a-worker)
- [93: How do you measure a cold start in Cloudflare Workers?](#93-how-do-you-measure-a-cold-start-in-cloudflare-workers)
- [94: What is a minimal Node.js HTTP server for a Cloud Run container?](#94-what-is-a-minimal-nodejs-http-server-for-a-cloud-run-container)
- [95: What is a common cause of slow cold starts in Node.js containers?](#95-what-is-a-common-cause-of-slow-cold-starts-in-nodejs-containers)
- [96: How do you find out which modules slow down startup?](#96-how-do-you-find-out-which-modules-slow-down-startup)
- [97: What is Node's snapshot feature and does it apply to serverless?](#97-what-is-nodes-snapshot-feature-and-does-it-apply-to-serverless)
- [98: How do you write a cold start test for Lambda?](#98-how-do-you-write-a-cold-start-test-for-lambda)
- [99: What is the effect of a slow DNS lookup on cold starts?](#99-what-is-the-effect-of-a-slow-dns-lookup-on-cold-starts)
- [100: What would you check first if cold starts went up after a release?](#100-what-would-you-check-first-if-cold-starts-went-up-after-a-release)

### Advanced Questions (101-150)

- [101: How does the Lambda execution environment lifecycle work?](#101-how-does-the-lambda-execution-environment-lifecycle-work)
- [102: Why can Lambda run init code more than once for the same function?](#102-why-can-lambda-run-init-code-more-than-once-for-the-same-function)
- [103: How does Lambda decide when to recycle an environment?](#103-how-does-lambda-decide-when-to-recycle-an-environment)
- [104: What happens to the init phase during a Lambda deployment?](#104-what-happens-to-the-init-phase-during-a-lambda-deployment)
- [105: How do you use a Lambda alias with weighted routing to reduce deploy cold starts?](#105-how-do-you-use-a-lambda-alias-with-weighted-routing-to-reduce-deploy-cold-starts)
- [106: What is the cost break-even point for provisioned concurrency?](#106-what-is-the-cost-break-even-point-for-provisioned-concurrency)
- [107: How does the Init Duration relate to the Billed Duration for an on-demand cold start?](#107-how-does-the-init-duration-relate-to-the-billed-duration-for-an-on-demand-cold-start)
- [108: What is the difference between the init phase billing for SnapStart and on-demand?](#108-what-is-the-difference-between-the-init-phase-billing-for-snapstart-and-on-demand)
- [109: How does a snapshot affect randomness and uniqueness?](#109-how-does-a-snapshot-affect-randomness-and-uniqueness)
- [110: How does Lambda handle code that opens a socket during init?](#110-how-does-lambda-handle-code-that-opens-a-socket-during-init)
- [111: Why does a Lambda CPU-bound init step behave differently from an I/O-bound one?](#111-why-does-a-lambda-cpu-bound-init-step-behave-differently-from-an-io-bound-one)
- [112: How does Lambda Power Tuning handle cold starts?](#112-how-does-lambda-power-tuning-handle-cold-starts)
- [113: How does the Lambda runtime handle concurrency across environments?](#113-how-does-the-lambda-runtime-handle-concurrency-across-environments)
- [114: What is the Lambda scaling rate limit?](#114-what-is-the-lambda-scaling-rate-limit)
- [115: Why does the SDK client config affect cold starts?](#115-why-does-the-sdk-client-config-affect-cold-starts)
- [116: How does an HTTP keep-alive agent help serverless functions?](#116-how-does-an-http-keep-alive-agent-help-serverless-functions)
- [117: What is a connection storm and how do you prevent one?](#117-what-is-a-connection-storm-and-how-do-you-prevent-one)
- [118: How does DynamoDB reduce the impact of connections on cold starts?](#118-how-does-dynamodb-reduce-the-impact-of-connections-on-cold-starts)
- [119: What is the cost of loading a large dependency at init?](#119-what-is-the-cost-of-loading-a-large-dependency-at-init)
- [120: How does V8 compile code during a cold start?](#120-how-does-v8-compile-code-during-a-cold-start)
- [121: How does a V8 code cache work in Node.js?](#121-how-does-a-v8-code-cache-work-in-nodejs)
- [122: Why is the Lambda Node.js runtime package size important for cold starts?](#122-why-is-the-lambda-nodejs-runtime-package-size-important-for-cold-starts)
- [123: How do container images affect Lambda cold starts?](#123-how-do-container-images-affect-lambda-cold-starts)
- [124: How does Lambda SnapStart handle a container image function?](#124-how-does-lambda-snapstart-handle-a-container-image-function)
- [125: How do you handle a database migration step during cold start?](#125-how-do-you-handle-a-database-migration-step-during-cold-start)
- [126: How do you reduce cold starts for a Lambda that calls many APIs?](#126-how-do-you-reduce-cold-starts-for-a-lambda-that-calls-many-apis)
- [127: How does concurrency and burst capacity affect cold starts during a traffic spike?](#127-how-does-concurrency-and-burst-capacity-affect-cold-starts-during-a-traffic-spike)
- [128: How does Cloud Run handle a cold start for a container with a large dependency?](#128-how-does-cloud-run-handle-a-cold-start-for-a-container-with-a-large-dependency)
- [129: What is the Cloud Run startup probe?](#129-what-is-the-cloud-run-startup-probe)
- [130: How do Cloud Run and gRPC interact with cold starts?](#130-how-do-cloud-run-and-grpc-interact-with-cold-starts)
- [131: What is Azure Functions Flex Consumption's instance memory and why does it matter?](#131-what-is-azure-functions-flex-consumptions-instance-memory-and-why-does-it-matter)
- [132: How does Azure Functions handle concurrency per instance?](#132-how-does-azure-functions-handle-concurrency-per-instance)
- [133: How do always-ready instances in Azure Functions interact with scaling?](#133-how-do-always-ready-instances-in-azure-functions-interact-with-scaling)
- [134: How does Vercel decide when to scale a function?](#134-how-does-vercel-decide-when-to-scale-a-function)
- [135: What is the Vercel cold start measurement that matters most?](#135-what-is-the-vercel-cold-start-measurement-that-matters-most)
- [136: How do you reduce cold starts for a Vercel function with a large bundle?](#136-how-do-you-reduce-cold-starts-for-a-vercel-function-with-a-large-bundle)
- [137: How does the Vercel region setting affect cold starts?](#137-how-does-the-vercel-region-setting-affect-cold-starts)
- [138: How do Cloudflare Workers differ from Lambda for cold starts?](#138-how-do-cloudflare-workers-differ-from-lambda-for-cold-starts)
- [139: How does Cloudflare handle the first request to a Worker in a new location?](#139-how-does-cloudflare-handle-the-first-request-to-a-worker-in-a-new-location)
- [140: What is an edge runtime limitation that matters for cold starts?](#140-what-is-an-edge-runtime-limitation-that-matters-for-cold-starts)
- [141: How do you choose between Lambda, Cloud Run and Workers for a latency-sensitive API?](#141-how-do-you-choose-between-lambda-cloud-run-and-workers-for-a-latency-sensitive-api)
- [142: How would you design an API with a 100 ms p99 target on Lambda?](#142-how-would-you-design-an-api-with-a-100-ms-p99-target-on-lambda)
- [143: How would you handle a steady, low-traffic internal tool on Cloud Run?](#143-how-would-you-handle-a-steady-low-traffic-internal-tool-on-cloud-run)
- [144: How would you set up cold start alerts for a Lambda fleet?](#144-how-would-you-set-up-cold-start-alerts-for-a-lambda-fleet)
- [145: How do you test cold start behavior in CI?](#145-how-do-you-test-cold-start-behavior-in-ci)
- [146: How do you handle a cold start that depends on a remote config service?](#146-how-do-you-handle-a-cold-start-that-depends-on-a-remote-config-service)
- [147: What tradeoff does a fat init phase bring?](#147-what-tradeoff-does-a-fat-init-phase-bring)
- [148: How do you decide whether SnapStart is worth it for a Java function?](#148-how-do-you-decide-whether-snapstart-is-worth-it-for-a-java-function)
- [149: What would you check if Lambda cold starts got slower after a runtime upgrade?](#149-what-would-you-check-if-lambda-cold-starts-got-slower-after-a-runtime-upgrade)
- [150: How do you explain cold starts to a product manager?](#150-how-do-you-explain-cold-starts-to-a-product-manager)

---

# Easy Questions (1-50)

## 1: What is a cold start?

A cold start is the extra delay that happens when a platform has to create a new execution environment before it can run your code. The platform downloads your code, starts a runtime, and runs your initialization code. Only after that does it handle the request. Requests that hit an environment that already exists skip this work, and those are called warm starts.

## 2: What is a warm start?

A warm start happens when the platform sends a request to an execution environment that already ran your code before. Your module-level code does not run again, so the response time is close to the time your handler takes alone. Platforms keep warm environments for a while, but they can recycle them at any time, so you should never depend on that.

## 3: What are the init phase and the invoke phase in AWS Lambda?

The init phase runs once for each new execution environment. Lambda loads the runtime, runs your code outside the handler, and runs any extension startup code. The invoke phase runs your handler for each request. Cold starts add the init phase time to the first request, and warm requests only pay for the invoke phase.

## 4: How do you see the cold start time for a Lambda function?

Look at the REPORT line in CloudWatch Logs. When a request had a cold start, the line includes an `Init Duration` value in milliseconds. You can also look at the `Init Duration` metric in CloudWatch and in the Lambda console monitoring tab. Requests without this field reused a warm environment.

## 5: What does the Init Duration value tell you?

Init Duration is the time Lambda spent starting the environment before your handler ran for that request. It covers runtime startup, loading your code, and code that runs outside the handler. A high value means your module-level work is slow or your package is large. It does not include the time your handler takes.

## 6: Why does memory size affect cold start time in AWS Lambda?

Lambda allocates CPU in proportion to the memory you configure, so a function with more memory gets more CPU during init. Init code that parses large files, builds caches, or loads many modules runs faster with more CPU. Raising memory can shorten cold starts, but it also raises the price per millisecond, so you need to test both.

## 7: How does Lambda bill for memory and time?

Lambda bills for the requests you make and for the duration of each invocation, rounded to the nearest millisecond. The price is based on the memory you configure and the time the function runs. Architecture also changes the price: arm64 functions cost less per millisecond than x86_64 functions with the same memory.

## 8: Did Lambda used to bill for the init phase?

Yes for some function types and no for others. Before August 2025, Lambda did not bill for the init phase of on-demand functions that used ZIP packages on managed runtimes. Functions with provisioned concurrency, custom runtimes, and container images already paid for init time. The next question covers the change.

## 9: What changed in the Lambda INIT billing?

Starting August 1, 2025, AWS includes the init phase in the Billed Duration of on-demand invocations for ZIP packaged functions on managed runtimes. The init phase is now billed at the same rate as the invoke phase. Some cold-start-heavy functions will cost more, so check the Billed Duration of your cold starts before and after the change.

## 10: What is provisioned concurrency?

Provisioned concurrency keeps a set number of Lambda execution environments initialized and ready for requests. Requests that reach these environments do not have a cold start. You pay for the time the environments are kept ready, even when they sit idle. You set it per function version or per alias.

## 11: Is provisioned concurrency free of cold starts?

For the requests that fit in the provisioned environments, yes. If traffic goes above the provisioned count, Lambda uses on-demand environments for the extra requests, and those can still cold start. Application Auto Scaling can change the provisioned count on a schedule or based on utilization, which helps match capacity to traffic.

## 12: What is SnapStart?

Lambda SnapStart creates a snapshot of an initialized execution environment and restores it for new environments. The restore is faster than running the full init phase again. SnapStart is available for some runtimes, such as Java, Python and .NET, but it is not available for Node.js in the managed runtimes as of late 2026.

## 13: Which Lambda runtimes support SnapStart?

According to the AWS SnapStart documentation, the supported managed runtimes are Java 11 and later, Python 3.12 and later, and .NET 8 and later. Node.js is not in that list. Check the SnapStart page for the current list, because AWS adds runtimes over time.

## 14: Why does package size affect cold starts?

A bigger package takes longer to download and extract when the platform creates a new environment. Your code also has to load more files and modules during init. Smaller packages speed up both steps. Bundling and tree shaking are the usual ways to cut the package size of a Node.js function.

## 15: What is bundling?

Bundling joins your source files and their dependencies into one or a few output files. A bundler can also remove unused code during the build. For Node.js serverless functions, bundling reduces the number of files the runtime reads during init. This usually shortens cold starts and cuts the size of the deployment package.

## 16: Which bundler do people often use for Node.js Lambda functions?

esbuild is a common choice. It is a fast bundler that can target `node22` or `node24`, output CommonJS or ESM, and mark packages as external. The AWS SDK for JavaScript v3 is already in the Lambda Node.js runtime, so many teams exclude it from the bundle.

```js
// build.mjs
import { build } from "esbuild";

await build({
  entryPoints: ["src/handler.mjs"],
  bundle: true,
  platform: "node",
  target: "node22",
  format: "esm",
  minify: true,
  sourcemap: true,
  outfile: "dist/handler.mjs",
  external: ["@aws-sdk/*"],
});
```

## 17: Why should you use the AWS SDK for JavaScript v3 for Lambda?

The v3 SDK is modular, so you import only the client you need, such as `@aws-sdk/client-s3`. The v2 SDK loaded much more code, which made init slower. Modular imports keep the bundle small and reduce the work done when the environment starts.

```js
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({});

export const handler = async (event) => {
  const result = await s3.send(
    new GetObjectCommand({ Bucket: event.bucket, Key: event.key }),
  );
  return { length: result.ContentLength };
};
```

## 18: Where should you create SDK clients in a Lambda function?

Create them outside the handler, at module scope. Lambda keeps that code in the environment, so warm requests reuse the same client and its open connections. Creating a client inside the handler makes every request pay the setup cost again.

## 19: Is the AWS SDK already available in the Node.js Lambda runtime?

Yes. Lambda Node.js managed runtimes include the AWS SDK for JavaScript v3. You can leave it out of your bundle to make the package smaller. The runtime version of the SDK can differ from the version you install, so bundle the SDK only when you need a specific version.

## 20: What is the /tmp folder used for in Lambda?

/tmp is writable scratch space for each execution environment. You can use it for temporary files, downloaded assets, or cached data that can be rebuilt. Files in /tmp survive across warm requests but not across a fresh environment. The default size is 512 MB, and you can configure up to 10,240 MB of ephemeral storage.

## 21: What does Lambda ephemeral storage mean?

Ephemeral storage is the disk space in /tmp that belongs to one execution environment. Lambda deletes it when the environment is retired. You set it in the function configuration. Using more storage costs more, so set it to the size you need.

## 22: What is reserved concurrency and how does it relate to cold starts?

Reserved concurrency sets the maximum number of concurrent executions for one function, and it also reserves that capacity from your account pool. It does not keep environments warm. Lambda still creates new environments up to that limit, so cold starts still happen. Use provisioned concurrency to avoid them.

## 23: What is the timeout setting and does it affect cold starts?

The timeout is the maximum time one invocation can run, up to 900 seconds. It does not directly change the init time, but a long timeout hides slow init code. If your init code can hang, a short timeout makes the failure visible sooner. Billing follows the time your handler actually runs.

## 24: What is a Cloud Run instance?

Cloud Run runs your container in instances, and each instance handles several requests at once up to the concurrency setting. Cloud Run creates new instances when traffic grows and removes them when traffic drops. A new instance needs to start the container before it can serve a request, which is a cold start.

## 25: What is the min instances setting in Cloud Run?

Min instances tells Cloud Run to keep a number of instances running even when there is no traffic. Those instances are ready to serve requests immediately, so they avoid cold starts for the first requests. Idle min instances are billed at a lower rate than busy ones, but you still pay for them while no traffic arrives.

## 26: What is startup CPU boost in Cloud Run?

Startup CPU boost gives an instance extra CPU while the container starts and for 10 seconds after startup. More CPU shortens the time to start your app, especially for runtimes that do heavy work at boot. You turn it on with the `--cpu-boost` flag in gcloud or in the console. It shortens the cold start but does not remove it.

## 27: How do you turn on startup CPU boost in Cloud Run?

Pass the flag to the deploy command or update an existing service. The gcloud commands below show both ways.

```bash
gcloud run deploy my-service \
  --image us-docker.pkg.dev/my-project/app/api:latest \
  --cpu-boost

gcloud run services update my-service --cpu-boost
```

## 28: What is a Cloud Run cold start?

A Cloud Run cold start happens when a request arrives and no instance is ready to serve it. Cloud Run has to schedule a new instance, start the container, and wait for the app to listen on its port. Min instances and startup CPU boost reduce this delay, and a fast-starting image reduces it more.

## 29: What is Azure Functions Flex Consumption?

Flex Consumption is a serverless hosting plan for Azure Functions. It scales to zero, supports always-ready instances, and lets you choose the memory size per instance. It is the newer plan that Microsoft recommends for new serverless apps that need better cold start behavior than the classic Consumption plan.

## 30: What are always-ready instances in Flex Consumption?

Always-ready instances are instances that stay running for a function or a group of functions. They reduce cold starts for those triggers. The default number is zero. You pay for the memory of always-ready instances, even when they are idle.

## 31: What is the Vercel Fluid compute model?

Fluid compute is Vercel's execution model for functions. A function instance can handle many requests at once and can stay alive longer than a single request. This reduces the number of new instances Vercel must create. Fluid compute also adds performance work such as bytecode caching in production.

## 32: What are Cloudflare Workers?

Cloudflare Workers run your JavaScript code on Cloudflare's network. They run in V8 isolates, which are lighter than containers or VMs. Cloudflare says Workers usually start very quickly, so cold starts are small compared with container-based platforms. Workers are still subject to CPU and startup limits, so large bundles can still slow the first request.

## 33: What is an isolate?

An isolate is a separate JavaScript heap inside a V8 process. Several isolates can run in one process, each with its own global scope and memory. Creating an isolate is much cheaper than starting a container or a virtual machine. Cloudflare Workers, and other edge runtimes based on V8, use this model.

## 34: What are Lambda@Edge and CloudFront Functions?

Both run code at CloudFront edge locations. CloudFront Functions run a small JavaScript runtime for very short tasks, such as header rewrites. Lambda@Edge runs Node.js or Python functions in regional edge caches and supports longer tasks. Lambda@Edge usually has a higher cold start cost than CloudFront Functions.

## 35: Does the memory size affect the Lambda CPU?

Yes. Lambda gives each function CPU in proportion to the memory setting. At 1,769 MB, the function gets the equivalent of one vCPU. Above that, the function can use more vCPUs. Raising memory gives more CPU for both init and the handler.

## 36: What is Lambda Power Tuning?

AWS Lambda Power Tuning is an open source tool, built as a Step Functions state machine. It runs your function at many memory sizes and reports the best cost and speed trade-off. It helps you pick a memory setting based on measurements rather than guesses. It can also be run against arm64 and x86_64 architectures.

## 37: What is Graviton and how does it help Lambda?

Graviton is AWS's arm64 processor family. Lambda functions can run on arm64, and the price per millisecond is lower than on x86_64 with the same memory. Many Node.js functions work on arm64 without code changes. Test native modules before you switch, since they must be built for arm64.

## 38: What is a VPC and why do people think it slows Lambda?

A VPC is a private network in AWS. Earlier Lambda versions created a new elastic network interface for each environment in a VPC, which caused slow cold starts. Lambda now uses shared network interfaces through Hyperplane, so the VPC penalty on cold starts is much smaller than before.

## 39: What is a connection pool and why does it matter for cold starts?

A connection pool keeps open connections to a database or an API so the next request can reuse them. Serverless platforms reuse environments, so a pool created at module scope survives across warm requests. Creating new connections on every request adds latency and can exhaust the database connection limit.

## 40: What is a cold start in a Node.js function that loads many modules?

Each `require` or `import` runs the module code during init. A function that imports a large library at the top of the file pays that cost on every cold start, even if the request never uses the library. Lazy loading or smaller imports reduce the cost.

## 41: What is lazy loading in Node.js?

Lazy loading means importing a module only when the code path needs it. You can use a dynamic `import()` inside the handler. The first request that needs the module pays the load cost, and other requests do not. This works well for rarely used features.

```js
let pdfLib;

export const handler = async (event) => {
  if (event.type === "pdf") {
    pdfLib ??= await import("pdf-lib");
    return pdfLib.PDFDocument.name;
  }
  return "ok";
};
```

## 42: Why are top-level await and module-level work a concern?

Top-level await in an ES module blocks the init phase until the promise resolves. Heavy work such as a database connection or a config fetch at the top level increases the cold start. Keep top-level work small, and create lazy clients when you can.

## 43: What is a deployment package?

A deployment package is the archive, or the container image, that you upload to the platform. For Lambda, it is a ZIP file or a container image up to the size limits. A smaller package has fewer bytes to fetch and extract. You can check the size after each build to catch regressions.

## 44: What is the Lambda Node.js handler export?

Lambda calls an exported function named by the handler setting. For ESM, export `handler` as a named export and set the handler to `index.handler`. The handler receives the event and context, and it returns a value or a promise. Code outside the handler runs during init.

## 45: What is a warm pool?

A warm pool is a set of ready environments the platform keeps so new requests can start fast. Lambda's provisioned concurrency is one example. Cloud Run min instances and Azure always-ready instances work in a similar way. Warm pools trade a steady cost for lower latency.

## 46: Do cold starts happen on every request?

No. Cold starts happen when the platform needs a new environment. A steady stream of requests usually reuses a few environments. Cold starts are more common after a traffic spike, after a deployment, or after an idle period.

## 47: How can you tell that a deployment caused a cold start spike?

Compare the cold start metrics before and after the deploy. Lambda creates new environments after a new version, so the first requests show a spike in Init Duration. Cloud Run creates new revisions and instances, and Vercel and Azure can show similar effects. Use a canary or a traffic split to measure the change safely.

## 48: What does a request-based billing model mean for cold starts?

Request-based billing charges only while a request is active. Cold starts add time to the request, so they add cost too, as the platform bills for the start time. The impact depends on the platform, so check whether the init phase counts toward the billed time.

## 49: What is an execution environment in Lambda?

An execution environment is an isolated micro VM that runs your function's code. Lambda creates one for each concurrent request it handles. It reuses the environment for later requests while it is warm. Each environment runs the init phase once.

## 50: What is the first thing you should measure to reduce cold starts?

Measure the cold start time and its share of total requests. For Lambda, check Init Duration in the REPORT logs and the number of cold starts. For Cloud Run, look at container startup latency in the metrics. Without a baseline, you can't tell whether a change helped.

# Moderate Questions (51-100)

## 51: How do you set provisioned concurrency for a Lambda alias?

Publish a version, point an alias at it, and set provisioned concurrency on that alias. Provisioned concurrency is tied to a version or alias, so `$LATEST` cannot use it. Requests that go to the alias use the warm environments. The AWS CLI command below sets 5 environments on an alias named `live`.

```bash
aws lambda put-provisioned-concurrency-config \
  --function-name orders-api \
  --qualifier live \
  --provisioned-concurrent-executions 5
```

## 52: How do you scale provisioned concurrency with a schedule?

Register the alias as a scalable target with Application Auto Scaling, then add a scheduled action. Use the scheduled action to raise the count before peak hours and lower it after. You can also use target tracking on the `LambdaProvisionedConcurrencyUtilization` metric. This keeps the cost close to the real traffic.

## 53: How does Lambda handle requests above the provisioned concurrency?

Lambda sends the extra requests to on-demand environments. Those requests can cold start, and the function still runs them normally. Watch the `ProvisionedConcurrencySpilloverInvocations` metric to see how often this happens. A high value means you need more provisioned environments.

## 54: How do you turn on SnapStart for a Java function?

Set `SnapStart` to `PublishedVersions` in the function configuration, and publish a version. Lambda takes the snapshot when you publish the version, so the function uses the snapshot for new environments. You must use a published version or an alias that points to one. Your code should handle values that change between snapshot and restore, such as random seeds and open connections.

## 55: What do you need to handle with SnapStart?

Code that runs during init may hold state that changes after the restore. Random number generators, timestamps, network connections, and unique IDs need care. Lambda provides runtime hooks, such as the `beforeCheckpoint` and `afterRestore` hooks in the Java runtime, so you can reset state. Check the hook list in your runtime's docs.

## 56: Why is esbuild faster than many older bundlers?

esbuild is written in Go and runs in parallel, so it bundles large projects in a short time. It supports tree shaking and minification out of the box. Build speed helps you test bundle changes often. For a Node.js Lambda, the output size matters more than the build speed, so compare sizes before and after each change.

## 57: How do you check the size of a bundle?

Use esbuild's metafile option, which lists the inputs and outputs of each file. You can pass it to the esbuild analyzer to see which packages take the most space. Set a size limit in CI so a large dependency does not slip into the bundle without notice.

```js
import { build } from "esbuild";
import { writeFileSync } from "node:fs";

const result = await build({
  entryPoints: ["src/handler.mjs"],
  bundle: true,
  platform: "node",
  target: "node22",
  format: "esm",
  outfile: "dist/handler.mjs",
  metafile: true,
  external: ["@aws-sdk/*"],
});

writeFileSync("dist/meta.json", JSON.stringify(result.metafile));
```

## 58: What does tree shaking do?

Tree shaking removes exports and code that the program never uses. It works best with ES modules and packages that declare `sideEffects: false` in their `package.json`. A package that runs code on import limits how much tree shaking can remove. Check the output after a build to see what remained.

## 59: How do you keep the AWS SDK out of a Lambda bundle?

Mark the SDK packages as external in the bundler. The Node.js 22 and Node.js 24 managed runtimes include the AWS SDK for JavaScript v3, so the function uses the runtime copy. Keep the SDK version in `package.json` as a dev dependency if you need it for local tests. Bundle a specific SDK version only when your code needs one.

## 60: What is ESM versus CommonJS for cold starts?

ESM and CommonJS both work on Lambda Node.js runtimes. ESM is the standard module format, and bundlers handle it well. Node.js resolves ESM imports asynchronously, so top-level imports still run during init. The main effect on cold starts comes from the size and number of modules you load, not from the module format.

## 61: How do you set the Lambda architecture to arm64?

Set the architecture on the function, and build the dependencies for arm64. Native modules must match the target architecture. The CLI command below changes the architecture of an existing function.

```bash
aws lambda update-function-configuration \
  --function-name orders-api \
  --architectures arm64
```

## 62: What is the risk of switching a Lambda to arm64?

Native add-ons and binary dependencies may not run on arm64 if they were built for x86_64. A build that uses esbuild with the right platform settings helps, but native modules still need a rebuild. Run your tests on arm64 before you switch production traffic.

## 63: How do you measure cold starts in Lambda over time?

Use CloudWatch Logs Insights to query the REPORT lines. Filter on `@type = "REPORT"` and count the rows that include `@initDuration`. Compare the average and the 95th percentile before and after a change. Use a dashboard to track the trend.

```text
filter @type = "REPORT"
| stats count() as invocations,
        count(@initDuration) as coldStarts,
        avg(@initDuration) as avgInit,
        pct(@initDuration, 95) as p95Init
  by bin(1h)
```

## 64: What is the Lambda Init Duration metric?

Lambda publishes the `InitDuration` metric in CloudWatch for functions that had a cold start. It is measured in milliseconds. Use the metric to graph cold starts over time, and set an alarm when the p95 goes above your target.

## 65: Why does the Node.js runtime matter for cold starts?

Newer Node.js versions often include faster startup code and better module loading. Lambda supports Node.js 22 and Node.js 24 managed runtimes. Upgrading the runtime is a cheap change that can reduce init time, so test it along with your code.

## 66: What is a Lambda layer and does it help cold starts?

A layer is a ZIP archive that Lambda mounts into the function's environment. Layers can share libraries between functions and keep the function package small. They do not remove the work of loading the code. Layers can add a little extra init work, so measure the effect before you rely on them.

## 67: What are Lambda extensions and what do they add to a cold start?

Extensions are processes that run next to your function code. They can send logs, traces or secrets to other tools. Extensions run during init, so a slow extension adds to Init Duration. Keep the number of extensions small and pick ones that start quickly.

## 68: What is a Lambda function URL?

A function URL gives a Lambda function an HTTPS endpoint without API Gateway. Requests go straight to the function, so you skip the extra hop. The cold start still applies, since the function still needs an environment for the request.

## 69: What is the difference between API Gateway REST and HTTP APIs for cold starts?

API Gateway does not create cold starts for the Lambda function itself, but it adds latency of its own for each request. HTTP APIs add less latency than REST APIs. The function cold start still happens on the Lambda side, so the gateway choice only changes the baseline.

## 70: How do you use Promise.all in init code to speed up a cold start?

Start independent async work together with `Promise.all` at module scope. You can fetch config and open a database pool at the same time. Keep the work small, since top-level await still blocks the init phase.

```js
import { SSMClient, GetParameterCommand } from "@aws-sdk/client-ssm";

const ssm = new SSMClient({});

const [dbUrl, apiKey] = await Promise.all([
  ssm.send(
    new GetParameterCommand({ Name: "/app/db-url", WithDecryption: true }),
  ),
  ssm.send(
    new GetParameterCommand({ Name: "/app/api-key", WithDecryption: true }),
  ),
]);

export const handler = async () => {
  return {
    hasDb: Boolean(dbUrl.Parameter.Value),
    hasKey: Boolean(apiKey.Parameter.Value),
  };
};
```

## 71: Should you fetch secrets during init or per request?

Fetch secrets during init when they do not change often, and cache them in a variable. Refresh them on a timer or when a request fails with an auth error. Fetching on every request adds latency and costs money. Fetching only at init makes the first request slow, so pick the balance your app needs.

## 72: How do you cache data across warm Lambda requests?

Store the data in a module-level variable. It stays in the environment until Lambda recycles it. Add a timestamp and check the age before you use it. Do not treat this cache as shared across environments, because each environment has its own copy.

```js
let config;
let loadedAt = 0;
const TTL_MS = 5 * 60 * 1000;

async function getConfig() {
  if (!config || Date.now() - loadedAt > TTL_MS) {
    config = await fetchConfigFromSomewhere();
    loadedAt = Date.now();
  }
  return config;
}

async function fetchConfigFromSomewhere() {
  return { featureX: true };
}

export const handler = async () => {
  const cfg = await getConfig();
  return { featureX: cfg.featureX };
};
```

## 73: What is the risk of putting a database connection at module scope?

Each environment opens its own connection, so many environments can use up the database's connection limit. This can cause errors during traffic spikes. Use a proxy such as Amazon RDS Proxy, or limit the pool size per environment. Close idle connections when the environment is about to end.

## 74: What is Amazon RDS Proxy and how does it help?

RDS Proxy keeps a pool of database connections and shares it across Lambda environments. Functions connect to the proxy, and the proxy reuses the database connections. This reduces the cost of new database connections on cold starts and protects the database from connection storms.

## 75: How does the VPC setting affect Lambda cold starts today?

Lambda functions in a VPC still need network access set up, but Lambda uses shared Hyperplane network interfaces. The extra cold start time is much smaller than before the change. Use a VPC only when the function needs private resources, because a VPC also adds routing and NAT costs.

## 76: What is a NAT gateway and why does it matter for Lambda in a VPC?

A NAT gateway lets private subnets reach the internet. A Lambda in a private subnet needs a NAT gateway to call public APIs. NAT gateways cost money per hour and per gigabyte. Use VPC endpoints for AWS services such as S3 and DynamoDB to avoid the NAT path.

## 77: How does Cloud Run concurrency affect cold starts?

Cloud Run sends several requests to one instance, up to the concurrency value. A higher concurrency setting means fewer instances, so fewer cold starts during bursts. Very high values can overload the instance, so test the value with your app's load pattern.

## 78: How do you set min instances in Cloud Run with gcloud?

Use the `--min-instances` flag at deploy time or with `gcloud run services update`. The flag sets how many instances stay ready. Set a max as well so the service does not scale without a limit.

```bash
gcloud run services update my-service \
  --min-instances=2 \
  --max-instances=20 \
  --region=us-central1
```

## 79: Does Cloud Run's CPU setting affect startup?

Yes. Cloud Run allocates CPU to an instance based on the CPU limit. During startup, the CPU boost adds more CPU to the instance. Services with CPU allocated only during requests get less CPU when idle, so background work can be slow. Check the CPU settings before you use startup boost.

## 80: Why should a Cloud Run container start fast?

Cloud Run waits for the container to start listening on its port before it sends requests. A slow start blocks the first request. Keep the image small, use a slim base image, and avoid heavy work before the server listens. Start the HTTP server first and load secondary data in the background.

## 81: How do you make a Node.js Cloud Run image smaller?

Use a multi-stage build, install only production dependencies, and copy only the built output. A slim base image also reduces the pull time. Smaller images start faster because the instance spends less time pulling the image.

```dockerfile
FROM node:24-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:24-slim
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
CMD ["node", "dist/server.js"]
```

## 82: What is the Cloud Run request-based billing versus instance-based billing?

Request-based billing charges CPU only while a request runs. Instance-based billing charges for the whole life of the instance. Min instances are cheaper under request-based billing, because idle instances are charged at a lower rate. Choose the mode based on whether your app does background work between requests.

## 83: How do you warm up Cloud Run instances before traffic arrives?

You can use min instances, or send a planned request to the service before a traffic peak. A warm-up request only helps the instance it reaches. Min instances keep a set number ready, so they work better for predictable load.

## 84: What is Azure Functions cold start in the Consumption plan?

On the classic Consumption plan, an idle app can scale to zero. The next request waits while the host starts and loads your code. The wait depends on the runtime, the app size and the number of dependencies. Flex Consumption and always-ready instances reduce this wait.

## 85: How do you set always-ready instances in Azure Functions?

Set the always-ready count per function or per instance group in the app's scale settings. You can set it in the Azure portal, in an infrastructure template such as Bicep, or with the Azure CLI. Each group needs its own count, and the count is multiplied by the memory size of each instance for billing. Check the Flex Consumption docs for the exact CLI syntax, since the command has changed across CLI versions.

## 86: What is the Azure Functions run from package option?

Run from package mounts a ZIP package as read-only storage instead of copying files into the app. It can shorten deploy and startup time for large apps. Set the `WEBSITE_RUN_FROM_PACKAGE` app setting to `1` for a package in the app, or to a URL for a package in storage.

## 87: What is Vercel's bytecode caching for functions?

Bytecode caching stores the compiled bytecode of your JavaScript after the first execution. Later cold starts skip the compile step for those files. Vercel applies the feature in production deployments, not in preview or development. Vercel's launch post reports up to 27 percent faster cold starts for the experimental release, and the figure can change.

## 88: How do you keep a Vercel function warm?

Vercel Fluid compute reuses instances, so keep-alive pings are often not needed. Scheduled pings add cost and do not guarantee that a specific instance stays alive. Use Fluid compute settings and measure the cold start rate first.

## 89: What is the Vercel function duration limit and how does it matter?

Each Vercel function has a maximum duration that depends on the plan and the runtime. A longer maximum lets an instance serve more time, but it does not remove the first-request cost. Use the duration setting to match your real work, and avoid very long durations for simple endpoints.

## 90: How do you make a Cloudflare Worker start faster?

Keep the bundle small and avoid large dependencies. Workers run on V8 isolates, so the main cost of a large bundle is parse time at startup. Bundle with esbuild or Wrangler, and remove unused code. Use `wrangler deploy --dry-run --outdir` to check the bundle size before you deploy.

## 91: What is a Cloudflare Worker's startup time limit?

Workers have a limit on the startup time of a Worker script, and a limit on the size of the script. Check the current limits in the Workers docs, since they change with the platform. Large scripts can fail to deploy when they go past the size limit.

## 92: How do you use a Durable Object or KV cache with a Worker?

Use the Cache API, KV, or a Durable Object to store data across requests. The Cache API stores responses at the edge data center. KV has eventual consistency, so it works well for read-heavy data. Durable Objects give strong consistency for a single object.

## 93: How do you measure a cold start in Cloudflare Workers?

Workers do not give an Init Duration value like Lambda. Measure the time from the request in your logs, or use a timing header in your response. Cloudflare's dashboard and Workers analytics show request duration and CPU time. Compare the p95 of the request duration before and after a change.

## 94: What is a minimal Node.js HTTP server for a Cloud Run container?

Cloud Run sends requests to the port in the `PORT` environment variable, and the server must listen on all interfaces. Keep the start code small so the server listens fast. The example below uses Node's built-in HTTP module.

```js
import { createServer } from "node:http";

const port = Number(process.env.PORT) || 8080;

const server = createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end("ok");
});

server.listen(port, "0.0.0.0", () => {
  console.log(`listening on ${port}`);
});
```

## 95: What is a common cause of slow cold starts in Node.js containers?

Loading a large number of modules, parsing big JSON files, or running migrations at boot all slow the start. Heavy work in the module scope blocks the server from listening. Move it to a lazy step or a separate job. Watch the startup time in the Cloud Run logs.

## 96: How do you find out which modules slow down startup?

Use `node --cpu-prof` to record a CPU profile of the startup. Open the profile in Chrome DevTools to see the slow module loads. You can also time each import with `performance.now()` while you test. Fix the biggest items first.

```bash
node --cpu-prof --cpu-prof-dir=./prof ./dist/server.js
```

## 97: What is Node's snapshot feature and does it apply to serverless?

Node.js can build a startup snapshot that stores the heap state of an initialized app. The feature helps startup time for some apps, but it is still less common in serverless code. Check the Node.js docs for the version you run, and test it before you use it in production.

## 98: How do you write a cold start test for Lambda?

Deploy to a test stage, force cold starts by changing an environment variable or publishing a new version, then send a burst of requests. Record the Init Duration and the total time from the logs. Compare the results with a baseline run.

## 99: What is the effect of a slow DNS lookup on cold starts?

DNS lookups happen when the function first calls an external host. A slow resolver adds latency to the first call. Reuse HTTP agents and keep-alive connections at module scope, so warm requests skip the lookup. Use a closer region for the APIs that the function calls.

## 100: What would you check first if cold starts went up after a release?

Check whether the new version added dependencies, moved more work to module scope, or changed the bundle size. Compare the package size and Init Duration before and after the release. Check the memory and architecture settings too. A rollback is the fastest way to confirm the cause.

# Advanced Questions (101-150)

## 101: How does the Lambda execution environment lifecycle work?

Lambda creates an environment, runs the init phase, then runs one or more invocations. When it decides to retire the environment, it sends a shutdown event to extensions and then stops the environment. Lambda can reuse an environment for many invocations, but it never reuses one for two concurrent requests. A new cold start means a new environment, and the cycle begins again.

## 102: Why can Lambda run init code more than once for the same function?

Lambda runs init once per environment, not once per function. A function with many concurrent requests has many environments, and each runs init. Scaling up, recycling environments, and deploying a new version all create new environments. Init code must be safe to run many times in parallel.

## 103: How does Lambda decide when to recycle an environment?

Lambda does not publish an exact rule. Environments can be recycled after a period of inactivity, after a deploy, or when the platform needs capacity. A function can see cold starts even with steady traffic. Design for cold starts to happen at any time.

## 104: What happens to the init phase during a Lambda deployment?

A new version creates new environments, so every new request after the deploy runs init in a new environment. Old environments keep serving traffic until they are retired, if they are still in use. Alias routing shifts traffic gradually, which spreads the cold starts across a longer time.

## 105: How do you use a Lambda alias with weighted routing to reduce deploy cold starts?

Publish the new version, then set an alias to split traffic between the old and new version. The new version gets a small share at first. Provisioned concurrency on the new version can warm its environments before the traffic moves. Move the weight in steps while you watch the Init Duration metric.

```bash
aws lambda update-alias \
  --function-name orders-api \
  --name live \
  --function-version 12 \
  --routing-config '{"AdditionalVersionWeights":{"13":0.1}}'
```

## 106: What is the cost break-even point for provisioned concurrency?

Provisioned concurrency charges for the time each environment is ready, plus a discounted rate for requests. It pays off when the cost of cold starts (latency, retries, or lost users) is high and traffic is steady. For low or spiky traffic, on-demand with fast init is usually cheaper. Model the costs with real request counts, since the rates vary by region and architecture.

## 107: How does the Init Duration relate to the Billed Duration for an on-demand cold start?

After August 2025, the Billed Duration of an on-demand ZIP function on a managed runtime includes the init time when the request had a cold start. The total billed time is roughly the Init Duration plus the Duration. A reported Duration may be lower than the billed value for a cold request. Check the REPORT line for both fields.

## 108: What is the difference between the init phase billing for SnapStart and on-demand?

SnapStart adds its own charges on top of the normal invoke charges, for the restores and for the snapshot cache. The init phase is not billed the same way as an on-demand cold start. The cost depends on the snapshot size and the number of restores. For Java functions with heavy init, SnapStart often reduces both latency and cost. Check the current SnapStart pricing page before you decide.

## 109: How does a snapshot affect randomness and uniqueness?

If the snapshot captures a random seed, every restored environment can produce the same random values. Unique IDs created during init can also repeat. Generate random values and IDs after the restore, or use the `crypto.randomUUID()` call at request time. This is a reason to avoid cached randomness in init code.

```js
import { randomUUID } from "node:crypto";

const instanceSeed = randomUUID();

export const handler = async () => {
  const requestId = randomUUID();
  return { instanceSeed, requestId };
};
```

## 110: How does Lambda handle code that opens a socket during init?

A socket opened during init lives in the environment, and the platform can freeze the environment between requests. When the environment resumes, the socket may be closed by the other side. Handle the close and reconnect at request time. Keep-alive settings on the client should be shorter than the idle timeout of the server.

## 111: Why does a Lambda CPU-bound init step behave differently from an I/O-bound one?

CPU-bound init, such as parsing a large file, gets faster with more memory because the CPU share grows. I/O-bound init, such as waiting for a network call, does not get much faster with more memory. Profile the init phase to see which kind you have, and then choose the fix. Moving I/O-bound work to a parallel step helps more than adding memory.

## 112: How does Lambda Power Tuning handle cold starts?

Power Tuning measures the duration at each memory size, and it can run many invocations per size. Init time is not the main target of the tool, so you need to check cold starts separately. You can force cold starts by using a new version or changing an environment variable during the test. Compare the results with the cold start metrics from real traffic.

## 113: How does the Lambda runtime handle concurrency across environments?

Each environment handles one request at a time. Lambda scales the number of environments based on the request rate and the burst limit. The scaling rate limits how fast new environments can start. If your traffic spikes faster than the scaling rate, requests queue or get throttled.

## 114: What is the Lambda scaling rate limit?

Lambda adds environments at a limited rate for each function, which is a function of the account and the Region. Above that rate, requests can be throttled or delayed. Reserved concurrency and provisioned concurrency change this picture, since they reserve or pre-create environments. Check the current quotas in the Lambda docs for your account.

## 115: Why does the SDK client config affect cold starts?

Some SDK clients read the instance profile, the region, or the credentials at first use. The credential lookup can be slow the first time. Set the region explicitly and reuse the client. Keep the retry and timeout settings short for calls that run during init.

## 116: How does an HTTP keep-alive agent help serverless functions?

A keep-alive agent reuses TCP and TLS connections between calls. A TLS handshake costs several round trips, so reuse saves time. The agent should live at module scope so warm requests use it. Node.js 19 and later enables keep-alive by default in the global agent, but the SDKs may use their own settings.

## 117: What is a connection storm and how do you prevent one?

A connection storm happens when many new environments open database connections at the same time, usually after a traffic spike or a deploy. The database can run out of connections or slow down. Use a connection proxy, cap the pool size per environment, and add jitter to retry delays.

## 118: How does DynamoDB reduce the impact of connections on cold starts?

DynamoDB is an HTTP API, so the SDK calls it over HTTPS with no persistent database connection. Cold starts only pay for the SDK client setup and the TLS handshake. This is one reason DynamoDB fits serverless apps well. Reuse the client across warm requests to keep the cost low.

## 119: What is the cost of loading a large dependency at init?

A large dependency adds parse and compile time at every cold start. It also adds memory, which can slow the function if it hits limits. Use lazy imports for rarely used code, and pick dependencies that are small and tree-shakeable. Review the bundle report in each release.

## 120: How does V8 compile code during a cold start?

V8 parses JavaScript and compiles functions lazily, which reduces the work at startup. Functions are compiled to bytecode when they first run, and hot functions can be optimized later. Code that runs during init is compiled early, so keep init code small. Code caches can store compiled output for reuse, which Vercel uses for bytecode caching.

## 121: How does a V8 code cache work in Node.js?

Node.js exposes the `vm` module to compile code with a cache. A cache generated on one run can speed up the next compile of the same source. Serverless platforms need the cache to be stored between environments, which is a platform feature, not a default. Test the cache hit rate before you rely on it.

## 122: Why is the Lambda Node.js runtime package size important for cold starts?

The platform downloads and unpacks your package for each new environment. A bigger ZIP takes longer to fetch from S3 and extract to disk. Lambda caches packages internally, so the effect is not always linear, but smaller packages still help. Container images add another layer of pulls, which can cost more at first start.

## 123: How do container images affect Lambda cold starts?

Lambda loads container images lazily and caches the layers it fetches. Large images can still add cold start time on the first load. Keep the base image small and the layers stable. Container images are supported for functions up to 10 GB, but size still affects the first pull.

## 124: How does Lambda SnapStart handle a container image function?

Announcements and the SnapStart docs have not always agreed on container image support, and the answer depends on the runtime. Check the current SnapStart docs and the supported runtime list before you design around it. Do not assume Node.js support from a general announcement.

## 125: How do you handle a database migration step during cold start?

Do not run migrations in the init phase. Migrations can take a long time, and many environments could run them at once. Run migrations in a separate deploy step, a CI job, or a one-off function. Init code should only prepare clients and cached data.

## 126: How do you reduce cold starts for a Lambda that calls many APIs?

Make the calls in parallel, cache the results, and skip calls that the request does not need. Use the API's batch endpoints when possible. Move the work to the first request that needs it, so cold starts stay small. Measure the external latency to find the real bottleneck.

## 127: How does concurrency and burst capacity affect cold starts during a traffic spike?

When a spike arrives, Lambda creates environments as fast as the scaling rate allows. Each new environment runs init, so the spike causes many cold starts at once. Provisioned concurrency or a warm pool absorbs the first wave. Load test the spike pattern to see the real effect.

## 128: How does Cloud Run handle a cold start for a container with a large dependency?

Cloud Run pulls the image, starts the container, and waits for the port to open. A large image takes longer to pull, and a big app takes longer to start. Both steps count toward the cold start, so a smaller image and a faster app start each help. Check the current Cloud Run docs for any image-loading features before you rely on them.

## 129: What is the Cloud Run startup probe?

A startup probe checks whether the container is ready before Cloud Run sends traffic to it. Without one, Cloud Run uses a default check on the container port. Use a startup probe when the app takes a while to load its data, so Cloud Run does not send requests too early. Set the probe timeout to match the real startup time.

## 130: How do Cloud Run and gRPC interact with cold starts?

Cloud Run supports HTTP/2 and gRPC on the service. A gRPC client keeps long-lived connections, which benefit from warm instances. A cold instance adds the connection setup time to the first call. Use min instances for gRPC services that need steady latency.

## 131: What is Azure Functions Flex Consumption's instance memory and why does it matter?

Flex Consumption lets you choose the memory size for each instance, and that memory is billed per GB-second. The memory size affects how much work an instance can do. Pick a larger size when the init code is heavy. Test the size with the real function before you choose it.

## 132: How does Azure Functions handle concurrency per instance?

Flex Consumption supports per-instance concurrency for HTTP triggers. A higher concurrency lets one instance handle more requests before the platform adds another. This reduces the number of cold starts during a burst, but a busy instance can slow down. Pick the value with a load test.

## 133: How do always-ready instances in Azure Functions interact with scaling?

Always-ready instances are the baseline, and the platform adds on-demand instances beyond that baseline as traffic grows. The on-demand instances can still cold start. Set the always-ready count to match the normal load, and keep the rest for on-demand scaling. Check the scale logs for the spill-over pattern.

## 134: How does Vercel decide when to scale a function?

Vercel scales function instances based on incoming requests and the concurrency of each instance. Fluid compute can keep an instance alive and serve more requests before it creates another one. Predictive scaling and instance reuse also lower the rate of cold starts. Check the function metrics to see the cold start share.

## 135: What is the Vercel cold start measurement that matters most?

Vercel's dashboard shows the duration of each function invocation and whether it had a cold start. The best measure is the share of requests that cold start, along with the p95 duration. Track these after each change to the function size or the region.

## 136: How do you reduce cold starts for a Vercel function with a large bundle?

Split the app into smaller functions, so each route loads only its own code. Use tree shaking and avoid importing server code into client code. Check the file trace output of the build to see what each function includes. Smaller functions have fewer bytes to load.

## 137: How does the Vercel region setting affect cold starts?

A function runs in one or more regions, and the request goes to the nearest one. A region close to your database reduces the latency of every call, including calls on cold starts. A region far from the users adds network time to each request. Match the region to the data source.

## 138: How do Cloudflare Workers differ from Lambda for cold starts?

Workers run in V8 isolates on every edge location, so there is no separate environment to boot. Lambda creates a micro VM per environment, which costs more to start. Workers have very low cold starts, but they have limits on CPU time, memory and script size. Lambda gives you more runtime flexibility and longer execution limits.

## 139: How does Cloudflare handle the first request to a Worker in a new location?

Workers deploy to every location, so the code is already in each data center. The first request in a location still needs the isolate to start and the script to compile. The compile step is short for small scripts. Keep the script small so the startup stays fast.

## 140: What is an edge runtime limitation that matters for cold starts?

Edge runtimes limit the Node.js APIs they support, the size of the bundle, and the CPU time per request. A large dependency that uses unsupported APIs can fail at startup. Check the runtime's compatibility list before you move code to the edge.

## 141: How do you choose between Lambda, Cloud Run and Workers for a latency-sensitive API?

Start with the latency target, the runtime needs, and the cost of a warm pool. Workers fit short edge requests with low cold starts. Cloud Run fits containers with predictable traffic and min instances. Lambda fits event-driven work and AWS integrations, with provisioned concurrency for steady latency.

## 142: How would you design an API with a 100 ms p99 target on Lambda?

Use provisioned concurrency sized to the steady traffic plus some headroom. Keep the bundle small, use arm64, and move heavy work out of init. Cache config and database clients at module scope. Add an alarm on the cold start rate and the p99 latency.

## 143: How would you handle a steady, low-traffic internal tool on Cloud Run?

Use request-based billing with min instances set to zero or one. Keep the container small and start the server first. Accept a cold start for rare requests, and set a clear expectation with the users. Measure the first request time to decide whether min instances are worth the cost.

## 144: How would you set up cold start alerts for a Lambda fleet?

Create a CloudWatch alarm on the `InitDuration` p95 or on the count of cold starts for each function. Use Logs Insights queries for the detail. Tag the functions by team so the alarm goes to the owner. Review the alarms after each deploy to tune the thresholds.

## 145: How do you test cold start behavior in CI?

Deploy a test stack, publish a new version to force cold starts, and send a burst of requests. Read the REPORT logs or the platform metrics, then check the p95 against a budget. Fail the build when the budget is exceeded. Keep the test small so it finishes quickly.

## 146: How do you handle a cold start that depends on a remote config service?

Load the config during init in parallel with other work, and give the call a short timeout. If the call fails, use a cached value or safe defaults. Refresh the config in the background on a timer, so the request path stays fast. Log the fallback so you can see how often it happens.

## 147: What tradeoff does a fat init phase bring?

A fat init phase loads everything up front, which makes the first request slow but later requests fast. A thin init phase defers work to the request path, which spreads the cost over more requests. The right choice depends on how often cold starts happen and how much latency each request can tolerate. Measure both options with real traffic.

## 148: How do you decide whether SnapStart is worth it for a Java function?

Measure the init time and the restore time for your function. SnapStart works best for Java functions with heavy framework init, such as Spring. Check the snapshot restore time and the pricing, and check that your code handles unique values after restore. Compare the p99 latency before and after.

## 149: What would you check if Lambda cold starts got slower after a runtime upgrade?

Compare the Init Duration and the package size before and after the upgrade. Check native modules, which might need a rebuild for the new runtime. Check whether a dependency changed its module loading. Roll back the runtime version to confirm the cause.

## 150: How do you explain cold starts to a product manager?

A cold start is the extra wait when the platform needs to create a new copy of the service for a request. It happens after traffic spikes, deploys, or idle periods. You can reduce it with a smaller package, less startup work, or a warm pool, and each option has a cost. The team picks the balance based on how much latency the product can accept.
