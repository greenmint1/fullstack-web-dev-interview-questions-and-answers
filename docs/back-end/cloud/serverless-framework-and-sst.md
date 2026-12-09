# Serverless Framework and SST Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Serverless Framework v4, which uses a `serverless.yml` file and deploys to AWS, and SST v3 (Ion), which uses a `sst.config.ts` file and builds on Pulumi. Code examples are in JavaScript, TypeScript or YAML, and they follow the current APIs of both tools.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Serverless Framework?](#1-what-is-the-serverless-framework)
- [2: What is serverless computing?](#2-what-is-serverless-computing)
- [3: What is AWS Lambda?](#3-what-is-aws-lambda)
- [4: What is the difference between the Serverless Framework and SST?](#4-what-is-the-difference-between-the-serverless-framework-and-sst)
- [5: What is SST?](#5-what-is-sst)
- [6: What is a service in serverless.yml?](#6-what-is-a-service-in-serverlessyml)
- [7: What does the provider block do in serverless.yml?](#7-what-does-the-provider-block-do-in-serverlessyml)
- [8: What is a function in serverless.yml?](#8-what-is-a-function-in-serverlessyml)
- [9: What does the handler setting mean?](#9-what-does-the-handler-setting-mean)
- [10: What is an event in the Serverless Framework?](#10-what-is-an-event-in-the-serverless-framework)
- [11: How do you install the Serverless Framework CLI?](#11-how-do-you-install-the-serverless-framework-cli)
- [12: What is the sls command?](#12-what-is-the-sls-command)
- [13: How do you deploy a service with the Serverless Framework?](#13-how-do-you-deploy-a-service-with-the-serverless-framework)
- [14: How do you remove a service?](#14-how-do-you-remove-a-service)
- [15: How do you run a function from the command line?](#15-how-do-you-run-a-function-from-the-command-line)
- [16: How do you read the logs of one function?](#16-how-do-you-read-the-logs-of-one-function)
- [17: What is the stage option and why is it used?](#17-what-is-the-stage-option-and-why-is-it-used)
- [18: What is the default stage and region?](#18-what-is-the-default-stage-and-region)
- [19: What is a Lambda runtime?](#19-what-is-a-lambda-runtime)
- [20: What is the handler file naming pattern in Node.js?](#20-what-is-the-handler-file-naming-pattern-in-nodejs)
- [21: What is an HTTP API event?](#21-what-is-an-http-api-event)
- [22: What is a schedule event?](#22-what-is-a-schedule-event)
- [23: What is a cold start?](#23-what-is-a-cold-start)
- [24: What does the timeout setting do?](#24-what-does-the-timeout-setting-do)
- [25: How does memorySize affect a Lambda function?](#25-how-does-memorysize-affect-a-lambda-function)
- [26: How do you set environment variables in serverless.yml?](#26-how-do-you-set-environment-variables-in-serverlessyml)
- [27: How do you read a value from AWS Systems Manager Parameter Store in serverless.yml?](#27-how-do-you-read-a-value-from-aws-systems-manager-parameter-store-in-serverlessyml)
- [28: What are variables in serverless.yml?](#28-what-are-variables-in-serverlessyml)
- [29: What is the custom block in serverless.yml?](#29-what-is-the-custom-block-in-serverlessyml)
- [30: What is a plugin in the Serverless Framework?](#30-what-is-a-plugin-in-the-serverless-framework)
- [31: What does serverless-offline do?](#31-what-does-serverless-offline-do)
- [32: What is the license requirement for Serverless Framework v4?](#32-what-is-the-license-requirement-for-serverless-framework-v4)
- [33: How do you give the Serverless Framework v4 CLI a license key?](#33-how-do-you-give-the-serverless-framework-v4-cli-a-license-key)
- [34: What is the Serverless Dashboard?](#34-what-is-the-serverless-dashboard)
- [35: What is the org key in serverless.yml?](#35-what-is-the-org-key-in-serverlessyml)
- [36: What is sst.config.ts?](#36-what-is-sstconfigts)
- [37: What does the app function do in sst.config.ts?](#37-what-does-the-app-function-do-in-sstconfigts)
- [38: What does the run function do in sst.config.ts?](#38-what-does-the-run-function-do-in-sstconfigts)
- [39: What is a component in SST?](#39-what-is-a-component-in-sst)
- [40: How do you create a Lambda function in SST?](#40-how-do-you-create-a-lambda-function-in-sst)
- [41: What is Linking in SST?](#41-what-is-linking-in-sst)
- [42: How do you read a linked resource in Node.js code?](#42-how-do-you-read-a-linked-resource-in-nodejs-code)
- [43: What is an SST stage?](#43-what-is-an-sst-stage)
- [44: What does the removal option control?](#44-what-does-the-removal-option-control)
- [45: What does sst dev do?](#45-what-does-sst-dev-do)
- [46: What is the difference between sst dev and sst deploy?](#46-what-is-the-difference-between-sst-dev-and-sst-deploy)
- [47: How do you remove an SST app?](#47-how-do-you-remove-an-sst-app)
- [48: How do you set a secret in SST?](#48-how-do-you-set-a-secret-in-sst)
- [49: What is the state in SST?](#49-what-is-the-state-in-sst)
- [50: What is one main trade-off of serverless architecture?](#50-what-is-one-main-trade-off-of-serverless-architecture)

### Moderate Questions (51-100)

- [51: How do you change settings for each stage in serverless.yml?](#51-how-do-you-change-settings-for-each-stage-in-serverlessyml)
- [52: How do you deploy one function without deploying the whole service?](#52-how-do-you-deploy-one-function-without-deploying-the-whole-service)
- [53: How do you bundle code with esbuild in the Serverless Framework?](#53-how-do-you-bundle-code-with-esbuild-in-the-serverless-framework)
- [54: How do you give a function extra IAM permissions in the Serverless Framework?](#54-how-do-you-give-a-function-extra-iam-permissions-in-the-serverless-framework)
- [55: How do you run a function when a message arrives in an SQS queue?](#55-how-do-you-run-a-function-when-a-message-arrives-in-an-sqs-queue)
- [56: How do you run a function when a file is uploaded to S3?](#56-how-do-you-run-a-function-when-a-file-is-uploaded-to-s3)
- [57: How do you react to DynamoDB table changes?](#57-how-do-you-react-to-dynamodb-table-changes)
- [58: How do you define a DynamoDB table in the resources block?](#58-how-do-you-define-a-dynamodb-table-in-the-resources-block)
- [59: What is the resources block in serverless.yml?](#59-what-is-the-resources-block-in-serverlessyml)
- [60: What is the difference between the httpApi event and the http event?](#60-what-is-the-difference-between-the-httpapi-event-and-the-http-event)
- [61: How do you protect an HTTP API route with a JWT authorizer?](#61-how-do-you-protect-an-http-api-route-with-a-jwt-authorizer)
- [62: How do you connect a Lambda function to a VPC?](#62-how-do-you-connect-a-lambda-function-to-a-vpc)
- [63: What is reserved concurrency and how is it set?](#63-what-is-reserved-concurrency-and-how-is-it-set)
- [64: What is provisioned concurrency?](#64-what-is-provisioned-concurrency)
- [65: How does Lambda retry a failed asynchronous invocation?](#65-how-does-lambda-retry-a-failed-asynchronous-invocation)
- [66: What is a dead letter queue in Lambda?](#66-what-is-a-dead-letter-queue-in-lambda)
- [67: How do you return an HTTP response from a Lambda function behind API Gateway?](#67-how-do-you-return-an-http-response-from-a-lambda-function-behind-api-gateway)
- [68: How do you read the body of an API Gateway request in Node.js?](#68-how-do-you-read-the-body-of-an-api-gateway-request-in-nodejs)
- [69: Why should you create database clients outside the handler?](#69-why-should-you-create-database-clients-outside-the-handler)
- [70: How do you organize shared code in a Serverless Framework project?](#70-how-do-you-organize-shared-code-in-a-serverless-framework-project)
- [71: How do you define a DynamoDB table in SST?](#71-how-do-you-define-a-dynamodb-table-in-sst)
- [72: How do you add HTTP routes in SST?](#72-how-do-you-add-http-routes-in-sst)
- [73: How do you deploy a Next.js app with SST?](#73-how-do-you-deploy-a-nextjs-app-with-sst)
- [74: How do you run a job on a schedule in SST?](#74-how-do-you-run-a-job-on-a-schedule-in-sst)
- [75: How does $transform help when a component does not expose a setting?](#75-how-does-transform-help-when-a-component-does-not-expose-a-setting)
- [76: How do you test a function against a deployed stage?](#76-how-do-you-test-a-function-against-a-deployed-stage)
- [77: What does serverless print do?](#77-what-does-serverless-print-do)
- [78: What does serverless info do?](#78-what-does-serverless-info-do)
- [79: How do you get more detail when a deploy fails?](#79-how-do-you-get-more-detail-when-a-deploy-fails)
- [80: What is the deployment bucket in the Serverless Framework?](#80-what-is-the-deployment-bucket-in-the-serverless-framework)
- [81: How do you leave files out of the package?](#81-how-do-you-leave-files-out-of-the-package)
- [82: How do you turn off live mode for one function in SST?](#82-how-do-you-turn-off-live-mode-for-one-function-in-sst)
- [83: How do you run a one off script with linked resources in SST?](#83-how-do-you-run-a-one-off-script-with-linked-resources-in-sst)
- [84: How do you add a custom domain to an SST component?](#84-how-do-you-add-a-custom-domain-to-an-sst-component)
- [85: How do you print the URL of a component after deploy in SST?](#85-how-do-you-print-the-url-of-a-component-after-deploy-in-sst)
- [86: How do you turn on a Lambda function URL in SST?](#86-how-do-you-turn-on-a-lambda-function-url-in-sst)
- [87: How do you run code when a file is uploaded to an SST bucket?](#87-how-do-you-run-code-when-a-file-is-uploaded-to-an-sst-bucket)
- [88: How do you connect a queue to a consumer in SST?](#88-how-do-you-connect-a-queue-to-a-consumer-in-sst)
- [89: How do you pass one component's value to another in SST?](#89-how-do-you-pass-one-components-value-to-another-in-sst)
- [90: How do you change the AWS account for an SST app?](#90-how-do-you-change-the-aws-account-for-an-sst-app)
- [91: How do you use a different AWS profile with the Serverless Framework?](#91-how-do-you-use-a-different-aws-profile-with-the-serverless-framework)
- [92: How do you set CORS for an HTTP API in the Serverless Framework?](#92-how-do-you-set-cors-for-an-http-api-in-the-serverless-framework)
- [93: How do you attach a Lambda layer to a function in the Serverless Framework?](#93-how-do-you-attach-a-lambda-layer-to-a-function-in-the-serverless-framework)
- [94: How do you watch a Lambda function's health in AWS?](#94-how-do-you-watch-a-lambda-functions-health-in-aws)
- [95: What is the Lambda throttling error, and how do you handle it?](#95-what-is-the-lambda-throttling-error-and-how-do-you-handle-it)
- [96: How do you do a gradual rollout of a new Lambda version?](#96-how-do-you-do-a-gradual-rollout-of-a-new-lambda-version)
- [97: What is the best way to handle secrets in a serverless app?](#97-what-is-the-best-way-to-handle-secrets-in-a-serverless-app)
- [98: How do you keep a large Node.js function under the package size limit?](#98-how-do-you-keep-a-large-nodejs-function-under-the-package-size-limit)
- [99: What is the difference between running an app with sst dev and with serverless-offline?](#99-what-is-the-difference-between-running-an-app-with-sst-dev-and-with-serverless-offline)
- [100: How do you choose between the Serverless Framework and SST for a new project?](#100-how-do-you-choose-between-the-serverless-framework-and-sst-for-a-new-project)

### Advanced Questions (101-150)

- [101: How does the Serverless Framework turn serverless.yml into AWS resources?](#101-how-does-the-serverless-framework-turn-serverlessyml-into-aws-resources)
- [102: What limits does a single CloudFormation stack have, and why does it matter?](#102-what-limits-does-a-single-cloudformation-stack-have-and-why-does-it-matter)
- [103: How does Lambda scale when many events arrive at once?](#103-how-does-lambda-scale-when-many-events-arrive-at-once)
- [104: How does an SQS trigger handle concurrency and failures?](#104-how-does-an-sqs-trigger-handle-concurrency-and-failures)
- [105: What is a poison message, and how do you stop it from blocking a queue?](#105-what-is-a-poison-message-and-how-do-you-stop-it-from-blocking-a-queue)
- [106: How do you make a Lambda handler idempotent?](#106-how-do-you-make-a-lambda-handler-idempotent)
- [107: How do you model many access patterns in one DynamoDB table?](#107-how-do-you-model-many-access-patterns-in-one-dynamodb-table)
- [108: What causes a hot partition in DynamoDB?](#108-what-causes-a-hot-partition-in-dynamodb)
- [109: How do you give a Lambda function least privilege access?](#109-how-do-you-give-a-lambda-function-least-privilege-access)
- [110: How do Lambda functions connect to RDS without running out of connections?](#110-how-do-lambda-functions-connect-to-rds-without-running-out-of-connections)
- [111: What is SnapStart in Lambda?](#111-what-is-snapstart-in-lambda)
- [112: How do you limit the blast radius of a bad deploy or a bad event?](#112-how-do-you-limit-the-blast-radius-of-a-bad-deploy-or-a-bad-event)
- [113: How does distributed tracing work across Lambda, API Gateway and queues?](#113-how-does-distributed-tracing-work-across-lambda-api-gateway-and-queues)
- [114: What is the risk of a deploy that runs at the same time as another deploy?](#114-what-is-the-risk-of-a-deploy-that-runs-at-the-same-time-as-another-deploy)
- [115: What do you do when a CloudFormation stack is stuck in UPDATE_ROLLBACK_FAILED?](#115-what-do-you-do-when-a-cloudformation-stack-is-stuck-in-update_rollback_failed)
- [116: How do Pulumi and Terraform providers fit into SST?](#116-how-do-pulumi-and-terraform-providers-fit-into-sst)
- [117: What is $transform in SST and when should you use it?](#117-what-is-transform-in-sst-and-when-should-you-use-it)
- [118: How does Linking produce the Resource object?](#118-how-does-linking-produce-the-resource-object)
- [119: How do you limit the cost of a Lambda function that gets into a loop?](#119-how-do-you-limit-the-cost-of-a-lambda-function-that-gets-into-a-loop)
- [120: How do you protect an HTTP API from abuse?](#120-how-do-you-protect-an-http-api-from-abuse)
- [121: How do you run a Lambda function that needs more than 15 minutes?](#121-how-do-you-run-a-lambda-function-that-needs-more-than-15-minutes)
- [122: How do you handle a multi-region deployment with SST?](#122-how-do-you-handle-a-multi-region-deployment-with-sst)
- [123: Why were VPC cold starts slow for Lambda, and what changed?](#123-why-were-vpc-cold-starts-slow-for-lambda-and-what-changed)
- [124: How do you test infrastructure code in a serverless app?](#124-how-do-you-test-infrastructure-code-in-a-serverless-app)
- [125: What is a good way to review a serverless.yml or sst.config.ts change?](#125-what-is-a-good-way-to-review-a-serverlessyml-or-sstconfigts-change)
- [126: How do you protect stateful resources from accidental deletion in SST?](#126-how-do-you-protect-stateful-resources-from-accidental-deletion-in-sst)
- [127: How do you design an event driven order flow with EventBridge?](#127-how-do-you-design-an-event-driven-order-flow-with-eventbridge)
- [128: What is the difference between Standard and Express workflows in AWS Step Functions?](#128-what-is-the-difference-between-standard-and-express-workflows-in-aws-step-functions)
- [129: How do you handle errors in a Step Functions state machine?](#129-how-do-you-handle-errors-in-a-step-functions-state-machine)
- [130: What is Lambda Powertools for Node.js?](#130-what-is-lambda-powertools-for-nodejs)
- [131: How do you rotate database credentials for a Lambda function?](#131-how-do-you-rotate-database-credentials-for-a-lambda-function)
- [132: What are the phases of a Lambda execution environment?](#132-what-are-the-phases-of-a-lambda-execution-environment)
- [133: Why should you not run background work after the Node.js handler returns?](#133-why-should-you-not-run-background-work-after-the-nodejs-handler-returns)
- [134: What does callbackWaitsForEmptyEventLoop do?](#134-what-does-callbackwaitsforemptyeventloop-do)
- [135: How does FIFO ordering work in SQS with Lambda?](#135-how-does-fifo-ordering-work-in-sqs-with-lambda)
- [136: How do you stream a large response from a Node.js Lambda function?](#136-how-do-you-stream-a-large-response-from-a-nodejs-lambda-function)
- [137: How would you find the cause of a p99 latency jump after a deploy?](#137-how-would-you-find-the-cause-of-a-p99-latency-jump-after-a-deploy)
- [138: How would you organize a monorepo with many serverless services?](#138-how-would-you-organize-a-monorepo-with-many-serverless-services)
- [139: How do you keep a search index in sync with DynamoDB without dual writes?](#139-how-do-you-keep-a-search-index-in-sync-with-dynamodb-without-dual-writes)
- [140: How do you cut the cost of Lambda functions?](#140-how-do-you-cut-the-cost-of-lambda-functions)
- [141: How do you encrypt Lambda environment variables?](#141-how-do-you-encrypt-lambda-environment-variables)
- [142: What is server-side request forgery in a Lambda function, and how do you guard against it?](#142-what-is-server-side-request-forgery-in-a-lambda-function-and-how-do-you-guard-against-it)
- [143: How do you version an HTTP API?](#143-how-do-you-version-an-http-api)
- [144: Why can a native Node.js package break a Lambda function?](#144-why-can-a-native-nodejs-package-break-a-lambda-function)
- [145: What changed when moving from Serverless Framework v3 to v4?](#145-what-changed-when-moving-from-serverless-framework-v3-to-v4)
- [146: How do you call an IAM protected HTTP API from another service?](#146-how-do-you-call-an-iam-protected-http-api-from-another-service)
- [147: What makes a good structured log line for a serverless service?](#147-what-makes-a-good-structured-log-line-for-a-serverless-service)
- [148: How do you plan disaster recovery for a serverless data store?](#148-how-do-you-plan-disaster-recovery-for-a-serverless-data-store)
- [149: How do you rate limit per user in a serverless app?](#149-how-do-you-rate-limit-per-user-in-a-serverless-app)
- [150: How do you decide if a workload should run on serverless at all?](#150-how-do-you-decide-if-a-workload-should-run-on-serverless-at-all)

---

# Easy Questions (1-50)

## 1: What is the Serverless Framework?

The Serverless Framework is a command line tool and deployment system for building apps on serverless platforms. Most people use it with AWS, where you describe your functions, events and cloud resources in a `serverless.yml` file and the CLI creates them for you. It handles packaging, uploading and creating the infrastructure with AWS CloudFormation behind the scenes.

## 2: What is serverless computing?

Serverless computing means you run code without managing servers. The cloud provider starts the machines, scales them up and down with demand, and bills you for the time your code runs. You still have servers in the background, but you do not patch, size or monitor them yourself.

## 3: What is AWS Lambda?

AWS Lambda is the function service that runs your code in response to events. You upload a function, set its memory and timeout, and Lambda runs it each time a trigger fires, such as an HTTP request, a queue message or a schedule. Lambda supports Node.js, Python, Java, Go and other runtimes.

## 4: What is the difference between the Serverless Framework and SST?

The Serverless Framework uses a `serverless.yml` file and CloudFormation to define an app on AWS. SST is a newer framework that uses a TypeScript file called `sst.config.ts` and builds its infrastructure with Pulumi and Terraform providers. Both help you deploy Lambda functions, but they differ in config style, tooling and how they manage resources.

## 5: What is SST?

SST is an open source framework for building full stack apps on AWS and other clouds. You write your infrastructure and app code in TypeScript, and SST offers a local development mode that connects your code to the real cloud resources. The current major version is v3, which is also called Ion.

## 6: What is a service in serverless.yml?

A service is the name of your project, set with the `service` key at the top of `serverless.yml`. The name is used to name the CloudFormation stack and many of the resources it creates. Pick a short, stable name, because changing it later makes the CLI create a new stack instead of updating the old one.

```yaml
service: orders-api

provider:
  name: aws
  runtime: nodejs22.x
```

## 7: What does the provider block do in serverless.yml?

The `provider` block sets the defaults for the whole service. It holds the cloud name (`aws`), the runtime such as `nodejs22.x`, the region, the stage, the memory size, the timeout and environment variables that all functions share. A function can override most of these values in its own block.

## 8: What is a function in serverless.yml?

A function is a Lambda function defined under the `functions` key. Each function has a name, a `handler` that points to the code to run, and optional settings and events. The CLI turns each entry into a Lambda function in your AWS account.

```yaml
functions:
  hello:
    handler: src/hello.main
    events:
      - httpApi:
          path: /hello
          method: get
```

## 9: What does the handler setting mean?

The handler is the file and exported function that Lambda calls. The format is `file.export`, so `src/hello.main` means the function named `main` exported from `src/hello.js`. Lambda passes the event and the context to this function each time it runs.

## 10: What is an event in the Serverless Framework?

An event is the trigger that starts a function. Examples are an HTTP request through `httpApi`, a timer through `schedule`, a message from a queue through `sqs`, and a file upload through `s3`. You list events under a function, and the CLI creates the wiring between the trigger and Lambda.

## 11: How do you install the Serverless Framework CLI?

You install it with npm, using `npm install -g serverless` for a global install. Many teams add it as a dev dependency instead and run it with `npx serverless`. After that, the commands `serverless` and `sls` both work.

## 12: What is the sls command?

`sls` is a short alias for the `serverless` command. Both run the same CLI, so `sls deploy` and `serverless deploy` do the same thing. Most examples in the docs use `sls` because it is shorter to type.

## 13: How do you deploy a service with the Serverless Framework?

Run `serverless deploy` in the folder that holds `serverless.yml`. The CLI packages your code, uploads it to an S3 deployment bucket, and then creates or updates the CloudFormation stack. Use `serverless deploy --stage prod` to deploy to a different stage.

## 14: How do you remove a service?

Run `serverless remove` in the project folder. The CLI deletes the CloudFormation stack and the resources in it. Be careful with this command on production, because data stores and other resources in the stack can be deleted with it.

## 15: How do you run a function from the command line?

Use `serverless invoke --function hello --data '{"name":"Sam"}'`. The CLI calls the deployed function in AWS and prints the response. To run the code on your own machine without deploying, use `serverless invoke local --function hello`.

## 16: How do you read the logs of one function?

Run `serverless logs --function hello --tail`. The CLI reads the CloudWatch log group for that function and prints the log lines. Without `--tail` it shows the recent logs once and exits.

## 17: What is the stage option and why is it used?

A stage is a named copy of your app, such as `dev`, `staging` or `prod`. You set it with `--stage` on the command line, and the CLI adds the stage name to the resource names so each copy stays separate. This lets one service run in several environments in the same AWS account.

## 18: What is the default stage and region?

If you do not pass a stage, the Serverless Framework uses `dev`. If you do not set a region, it uses `us-east-1`. You can change either value in the `provider` block or with the `--region` option on the command line.

## 19: What is a Lambda runtime?

The runtime is the language version that runs your function, such as `nodejs22.x` or `python3.13`. AWS retires old runtimes on a published schedule, so you need to update the runtime value over time. Set it once in the `provider` block so all functions use the same version.

## 20: What is the handler file naming pattern in Node.js?

For a CommonJS file, the handler name is the file path without the extension, followed by the export name. For an ES module file (`.mjs` or a `package.json` with `"type": "module"`), the same pattern works as long as the export exists. The export must be a function that accepts `event` and `context`.

```js
// src/hello.js
export const main = async (event) => {
  return {
    statusCode: 200,
    body: JSON.stringify({ message: "Hello" }),
  };
};
```

## 21: What is an HTTP API event?

An `httpApi` event connects a Lambda function to an Amazon API Gateway HTTP API route. You set the method and path, and the CLI creates the route and the integration. The function receives the request as the event object, and its return value becomes the HTTP response.

## 22: What is a schedule event?

A schedule event runs a function on a timer. You write it as `schedule: rate(1 hour)` or as a cron expression such as `cron(0 12 * * ? *)`. Amazon EventBridge runs the timer and calls the function each time it fires.

## 23: What is a cold start?

A cold start happens when Lambda needs to create a new execution environment for your function before it can run. This adds some delay to the first request, and the delay depends on runtime, package size and VPC setup. Once an environment is warm, later calls reuse it and start faster.

## 24: What does the timeout setting do?

The `timeout` value sets the longest time, in seconds, that one invocation may run. If the function is still running when the timeout is reached, Lambda stops it and returns an error. Lambda allows up to 900 seconds (15 minutes), and the default in the Serverless Framework is 6 seconds.

## 25: How does memorySize affect a Lambda function?

Lambda gives CPU power in proportion to the memory you set, so more memory means more CPU and often faster runs. The memory range is from 128 MB to 10,240 MB. Higher memory also costs more per millisecond, so the cheapest setting is not always the one with the lowest memory.

## 26: How do you set environment variables in serverless.yml?

Add an `environment` block under `provider` for values that all functions share, or under one function for values that only it needs. Each entry becomes an environment variable that your code reads with `process.env`. Do not put secrets in plain text here, because the values are visible in the Lambda console.

```yaml
provider:
  name: aws
  environment:
    APP_NAME: orders-api
```

## 27: How do you read a value from AWS Systems Manager Parameter Store in serverless.yml?

Use the variable syntax `${ssm:/path/to/name}`. The CLI reads the value during deploy and puts it in the configuration. Use this for settings that change between environments, such as a database host, instead of typing them into the file.

## 28: What are variables in serverless.yml?

Variables are placeholders written as `${...}` that the CLI fills in when it reads the file. You can read them from environment variables (`${env:NAME}`), from command line options (`${opt:stage}`), from other keys in the same file (`${self:custom.name}`) and from a separate file (`${file(./config.json):key}`). They let one file serve many stages.

## 29: What is the custom block in serverless.yml?

The `custom` block holds your own values and settings, such as table names or plugin options. It is not read by the framework itself, so you can use it for anything. Other parts of the file reference these values with `${self:custom.something}`.

## 30: What is a plugin in the Serverless Framework?

A plugin is an npm package that adds new commands or behavior to the CLI. You list plugins under the `plugins` key in `serverless.yml`, and the CLI loads them on each run. Common examples are `serverless-offline` for local testing and `serverless-esbuild` for bundling code.

## 31: What does serverless-offline do?

The `serverless-offline` plugin runs your API Gateway routes and Lambda functions on your own machine. It is useful for quick local testing, but it does not copy every AWS behavior, such as IAM rules or some event sources. Test against a real stage before a release.

## 32: What is the license requirement for Serverless Framework v4?

Version 4 of the Serverless Framework needs a license. Individuals and organizations that earn less than $2 million a year can use the CLI for free, but they still need to sign in or provide a license key. Larger organizations need a paid Serverless subscription.

## 33: How do you give the Serverless Framework v4 CLI a license key?

You can set the `SERVERLESS_LICENSE_KEY` environment variable, add a `licenseKey` property in `serverless.yml`, or store the key in AWS Systems Manager Parameter Store at `/serverless-framework/license-key`. For local work, most developers sign in with `serverless login` instead. Keep the key out of source control.

## 34: What is the Serverless Dashboard?

The Serverless Dashboard is a web console from Serverless Inc. that shows your apps, services, stages, deployments and logs in one place. You connect it to your project with the `org` and `app` keys in `serverless.yml`. It has a free tier, and some features need a paid plan.

## 35: What is the org key in serverless.yml?

The `org` key names the Serverless Framework organization that owns the service. It is used with the Dashboard and with the license setup. When you sign in, the CLI shows the organizations you can pick from, and the chosen name goes into this key.

## 36: What is sst.config.ts?

`sst.config.ts` is the main configuration file of an SST project. It sits at the root of the project and tells SST which app to build and which resources to create. It has two functions, `app` and `run`, and SST reads it on every `dev` and `deploy` command.

## 37: What does the app function do in sst.config.ts?

The `app` function returns the app name, the cloud provider and the removal policy. SST uses the name to name resources and the state, and it uses the provider settings to pick the cloud account and region. It runs before any resource is created, so it cannot create resources itself.

```ts
/// <reference path="./.sst/platform/config.d.ts" />

export default $config({
  app(input) {
    return {
      name: "orders-app",
      removal: input?.stage === "production" ? "retain" : "remove",
      home: "aws",
    };
  },
  async run() {
    // resources go here
  },
});
```

## 38: What does the run function do in sst.config.ts?

The `run` function creates the resources of your app, such as functions, buckets, queues and databases. SST calls it after `app` and it can return values that other code needs. Write resources here as normal TypeScript, so you can use loops, variables and imports.

## 39: What is a component in SST?

A component is a high level resource built by SST, such as `sst.aws.Function`, `sst.aws.Bucket`, `sst.aws.Queue` or `sst.aws.Nextjs`. A component creates the lower level cloud resources that it needs and sets sensible defaults. You can still change the underlying resources when you need to.

## 40: How do you create a Lambda function in SST?

Create an `sst.aws.Function` in the `run` function and give it a name and a handler. The handler is a path to a file and export, the same idea as in the Serverless Framework. SST packages the code with esbuild and deploys it to Lambda.

```ts
async run() {
  const hello = new sst.aws.Function("Hello", {
    handler: "src/hello.main",
  });
  return { hello: hello.url };
}
```

## 41: What is Linking in SST?

Linking gives one resource access to another resource without you writing its name or ARN by hand. You list the resources in a `link` option, and SST adds the needed IAM permissions and makes the values available at runtime. It also keeps the values in sync when a resource is recreated.

## 42: How do you read a linked resource in Node.js code?

Import `Resource` from the `sst` package and read the name you gave the resource. The object is typed from your `sst.config.ts`, so your editor can autocomplete it. The import only works in code that runs in the SST environment, such as a Lambda handler or a script started by `sst shell`.

```ts
import { Resource } from "sst";

export const main = async () => {
  return {
    statusCode: 200,
    body: `Bucket is ${Resource.Uploads.name}`,
  };
};
```

## 43: What is an SST stage?

A stage is a separate copy of an SST app, the same idea as a stage in the Serverless Framework. You choose it with `--stage` on the command line, such as `npx sst deploy --stage production`. Each stage has its own resources and state.

## 44: What does the removal option control?

The `removal` option in `app` decides what happens to resources when you run `sst remove` or when a resource is taken out of the code. The value `remove` deletes everything, and `retain` keeps the data resources, such as buckets and databases. Set `retain` for production so a mistake does not delete data.

## 45: What does sst dev do?

`npx sst dev` starts a local mode that connects your code to the real AWS resources of your stage. Functions run on your machine when you call them, and changes take effect without a full deploy. It is useful for fast feedback while you build.

## 46: What is the difference between sst dev and sst deploy?

`sst dev` is for development. It runs your code locally and keeps the cloud resources in sync. `sst deploy` builds and deploys the whole app to a stage, and it is the command you use for test, staging and production environments.

## 47: How do you remove an SST app?

Run `npx sst remove` in the project folder, with the right `--stage` option. SST deletes the resources of that stage, and resources with the `retain` removal policy stay in place. Check the stage name twice before you run it.

## 48: How do you set a secret in SST?

Run `npx sst secret set StripeKey sk_test_123` for the current stage. In `sst.config.ts`, create a `new sst.Secret("StripeKey")` and link it to the function that needs it. The value is stored encrypted and is not written into the code.

## 49: What is the state in SST?

The state is the record SST keeps of the resources that exist for each app and stage. It lets SST know what to create, update or delete on the next run. SST stores it in your AWS account, so you should not edit or delete it by hand.

## 50: What is one main trade-off of serverless architecture?

Serverless removes server management and scales on its own, so small teams can ship faster. The trade-offs are less control over the machine, cold starts, limits on how long a function can run, and a bill that can grow with traffic. Many teams accept these trade-offs and use containers or servers for the work that does not fit.

# Moderate Questions (51-100)

## 51: How do you change settings for each stage in serverless.yml?

Read the stage with `${opt:stage, 'dev'}` and use it in a lookup under `custom`. For example, you can keep a map of memory sizes or table names per stage and pick the right one with `${self:custom.settings.${opt:stage, 'dev'}}`. This keeps one file for all environments and makes the differences easy to see.

```yaml
custom:
  settings:
    dev:
      logLevel: debug
    prod:
      logLevel: info
```

## 52: How do you deploy one function without deploying the whole service?

Use `serverless deploy function --function hello`. The CLI updates only that Lambda function's code and configuration, which is faster than a full stack update. Use it for quick fixes, but do a full deploy when you change resources or shared settings.

## 53: How do you bundle code with esbuild in the Serverless Framework?

Install `serverless-esbuild` and esbuild as dev dependencies, add the plugin under `plugins`, and set the `custom.esbuild` options. The plugin bundles each handler into one file, which makes packages smaller and cold starts shorter. You can mark packages such as `@aws-sdk/*` as external because the Node.js runtime already includes them.

```yaml
plugins:
  - serverless-esbuild

custom:
  esbuild:
    bundle: true
    minify: true
    target: node22
    platform: node
    external:
      - "@aws-sdk/*"
```

## 54: How do you give a function extra IAM permissions in the Serverless Framework?

Add statements under `provider.iam.role.statements`, which is applied to the shared Lambda role. Each statement has an `Effect`, `Action` and `Resource`. Give only the actions the code needs, and prefer a specific resource ARN over `*`.

```yaml
provider:
  iam:
    role:
      statements:
        - Effect: Allow
          Action:
            - dynamodb:GetItem
            - dynamodb:PutItem
          Resource: !GetAtt OrdersTable.Arn
```

## 55: How do you run a function when a message arrives in an SQS queue?

Add an `sqs` event under the function with the queue ARN. Lambda polls the queue, reads a batch of messages and calls the function with them in `event.Records`. Your function must handle each record and report failures so only the failed messages come back to the queue.

```yaml
functions:
  worker:
    handler: src/worker.main
    events:
      - sqs:
          arn: !GetAtt JobsQueue.Arn
          batchSize: 10
          functionResponseType: ReportBatchItemFailures
```

## 56: How do you run a function when a file is uploaded to S3?

Add an `s3` event with the bucket name and the event type, such as `s3:ObjectCreated:*`. Lambda calls the function with an event that lists each object key. Be careful with buckets that the same function writes to, because that can start a loop.

## 57: How do you react to DynamoDB table changes?

Turn on a stream on the table and add a `stream` event to the function. The event gives the function the changed items, with the old and new images if you asked for them. Streams keep the order of changes for each item, so the function sees changes in the right sequence.

## 58: How do you define a DynamoDB table in the resources block?

Write a CloudFormation resource of type `AWS::DynamoDB::Table` under `resources.Resources`. Set the key schema, the attribute definitions and `BillingMode: PAY_PER_REQUEST` for on demand pricing. Then the functions can reference the table name with `!Ref`.

```yaml
resources:
  Resources:
    OrdersTable:
      Type: AWS::DynamoDB::Table
      Properties:
        BillingMode: PAY_PER_REQUEST
        AttributeDefinitions:
          - AttributeName: pk
            AttributeType: S
        KeySchema:
          - AttributeName: pk
            KeyType: HASH
```

## 59: What is the resources block in serverless.yml?

The `resources` block holds raw AWS CloudFormation resources that the Serverless Framework adds to the stack. Use it for things the framework does not create for you, such as tables, queues, buckets and IAM policies. Its contents follow the CloudFormation syntax, so the AWS resource reference is the best guide.

## 60: What is the difference between the httpApi event and the http event?

The `httpApi` event uses Amazon API Gateway HTTP APIs, which are cheaper and faster but have fewer features. The `http` event uses REST APIs, which support more features such as usage plans and request validation. Use `httpApi` for most new services and `http` only when you need a REST-only feature.

## 61: How do you protect an HTTP API route with a JWT authorizer?

Add an `authorizer` block under the `httpApi` event. Point it at a JWT issuer and an audience, and API Gateway checks the token before it calls your function. The function then receives the verified claims, so it does not need to check the signature itself.

## 62: How do you connect a Lambda function to a VPC?

Add a `vpc` block under the function, with the `securityGroupIds` and the `subnetIds`. The function can then reach private resources, such as an RDS database. Keep in mind that the function needs a NAT gateway or VPC endpoints to reach the internet and other AWS services.

```yaml
functions:
  report:
    handler: src/report.main
    vpc:
      securityGroupIds:
        - sg-0123456789abcdef0
      subnetIds:
        - subnet-0123456789abcdef0
```

## 63: What is reserved concurrency and how is it set?

Reserved concurrency sets the maximum number of copies of one function that can run at the same time. It protects other functions in the account from using all the capacity and limits the load on a downstream system. Set it with `reservedConcurrency` on the function.

## 64: What is provisioned concurrency?

Provisioned concurrency keeps a number of execution environments warm all the time, so those requests do not wait for a cold start. You set it with `provisionedConcurrency` on the function, and it costs money even when the function is idle. Use it for latency sensitive endpoints, not for every function.

## 65: How does Lambda retry a failed asynchronous invocation?

When an event source such as S3 or EventBridge calls a function asynchronously, Lambda retries the call twice after a failure. You can set `maxRetryAttempts` and `maximumEventAgeInSeconds` to control this. After the last retry, Lambda sends the event to a destination or a dead letter queue if you set one.

## 66: What is a dead letter queue in Lambda?

A dead letter queue is an SQS queue or SNS topic where Lambda sends events that failed all of their retries. It keeps the failed events so you can look at them and replay them later. Without one, the failed events are lost after the retries run out.

## 67: How do you return an HTTP response from a Lambda function behind API Gateway?

Return an object with a `statusCode`, optional `headers` and a string `body`. The body must be a string, so use `JSON.stringify` for objects. API Gateway turns this object into the HTTP response, and a missing `statusCode` makes the request fail with a 502 error.

```js
export const main = async (event) => {
  return {
    statusCode: 201,
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ created: true }),
  };
};
```

## 68: How do you read the body of an API Gateway request in Node.js?

The body arrives as a string in `event.body`, and it may be `null` when the request has no body. Check for `null`, parse the JSON, and handle the case where the parse fails. If the body is base64 encoded, `event.isBase64Encoded` is `true`, and you must decode it first.

```js
export const main = async (event) => {
  if (!event.body) {
    return { statusCode: 400, body: "Missing body" };
  }
  const data = JSON.parse(event.body);
  return { statusCode: 200, body: JSON.stringify({ name: data.name }) };
};
```

## 69: Why should you create database clients outside the handler?

Lambda keeps an execution environment alive between invocations, so code outside the handler runs once per environment. If you create the client there, later calls reuse the same connection instead of opening a new one each time. This saves time and avoids running out of database connections.

## 70: How do you organize shared code in a Serverless Framework project?

Put shared code in a folder such as `src/lib`, and import it from each handler. Keep each handler small and focused on one event. Use a bundler such as esbuild, so each function ships only the code it imports and not the whole project.

## 71: How do you define a DynamoDB table in SST?

Create an `sst.aws.Dynamo` component with its fields and the primary key. Link it to the functions that need it, and read the table name from `Resource` at runtime. You do not need to write a CloudFormation resource.

```ts
const orders = new sst.aws.Dynamo("Orders", {
  fields: {
    pk: "string",
  },
  primaryIndex: { hashKey: "pk" },
});

const listOrders = new sst.aws.Function("ListOrders", {
  handler: "src/orders.list",
  link: [orders],
});
```

## 72: How do you add HTTP routes in SST?

Create an `sst.aws.ApiGatewayV2` component and call `route` for each method and path. Each route points to a handler file and export. Link the tables and secrets that the handlers use, so they can read them through `Resource`.

```ts
const api = new sst.aws.ApiGatewayV2("Api");

api.route("GET /orders", {
  handler: "src/orders.list",
  link: [orders],
});

api.route("POST /orders", "src/orders.create");
```

## 73: How do you deploy a Next.js app with SST?

Use the `sst.aws.Nextjs` component in `sst.config.ts` and point it at the folder that holds the Next.js app. SST builds the app and creates the Lambda functions, CloudFront distribution and S3 bucket for static files. Pass the linked resources in the `link` option so the server code can use them.

## 74: How do you run a job on a schedule in SST?

Create an `sst.aws.Cron` component with a `schedule` and a `job` handler. The schedule uses the rate or cron syntax, and SST wires it to a Lambda function. This is simpler than writing an EventBridge rule by hand.

```ts
new sst.aws.Cron("NightlyCleanup", {
  schedule: "rate(1 day)",
  job: "src/cleanup.main",
});
```

## 75: How does $transform help when a component does not expose a setting?

`$transform` lets you change the arguments of the underlying resource that a component creates. You pass it the component's resource name and a function that edits its options before the resource is created. Use it for rare settings that the component does not offer, and check the change in the deploy preview first.

## 76: How do you test a function against a deployed stage?

Invoke it with `serverless invoke --function hello --stage staging --data '...'` or call its HTTP endpoint with a tool such as `curl`. Integration tests can run in CI after a deploy to a test stage. Keep the test data separate from production data, and clean it up after the run.

## 77: What does serverless print do?

`serverless print` shows the full configuration after the CLI has resolved all variables and merged the stage values. It is the quickest way to check what a deploy will really use. The output includes values that came from `${ssm:...}` and `${env:...}`, so be careful when you share it.

## 78: What does serverless info do?

`serverless info` prints the outputs of the last deployed stack, such as the HTTP API endpoint URL and the names of created resources. It reads the data from the deployed stack, not from your local file. Use it to find the URL of a stage after a deploy.

## 79: How do you get more detail when a deploy fails?

Run the command with `--verbose`, which prints the CloudFormation events as they happen. For framework level debugging, set the environment variable `SLS_DEBUG=*` before the command. The CloudFormation console in AWS also shows the event that caused the failure, and that is often the quickest route to the real error.

## 80: What is the deployment bucket in the Serverless Framework?

The deployment bucket is an S3 bucket where the CLI uploads the packaged code and the CloudFormation templates before each deploy. The CLI creates one automatically, or you can name your own with `deploymentBucket` in the provider block. Keep the bucket's lifecycle rules in mind, because old packages pile up over time.

## 81: How do you leave files out of the package?

Use `package.patterns` in `serverless.yml`. Each entry is a glob, and a line that starts with `!` excludes the matching files. This keeps tests, docs and local files out of the zip that goes to Lambda.

```yaml
package:
  patterns:
    - "!tests/**"
    - "!**/*.test.js"
    - "!.env"
```

## 82: How do you turn off live mode for one function in SST?

Set `live: false` on the function. By default, `sst dev` runs linked functions on your machine when you call them, so this option tells SST to deploy the function as a normal Lambda even during development. Use it when a function depends on a runtime behavior that the local mode does not copy.

## 83: How do you run a one off script with linked resources in SST?

Run `npx sst shell` followed by a command, such as `npx sst shell node scripts/seed.js`. SST loads the resource values for the current stage, so the script can read the same bucket or table names as the functions. The script runs on your machine and uses the same AWS permissions as your account.

## 84: How do you add a custom domain to an SST component?

Pass a `domain` option to a component that serves traffic, such as `sst.aws.ApiGatewayV2` or `sst.aws.Nextjs`. Set the name and the DNS provider, and SST creates the certificate and the DNS records. The domain must be a zone that your DNS provider manages.

```ts
const api = new sst.aws.ApiGatewayV2("Api", {
  domain: {
    name: "api.example.com",
    dns: sst.aws.dns(),
  },
});
```

## 85: How do you print the URL of a component after deploy in SST?

Return the value from the `run` function, such as `return { api: api.url };`. SST prints the outputs at the end of `sst deploy`, and you can read them again later. Other components can also use the value directly, for example `api.url` inside a function's environment.

## 86: How do you turn on a Lambda function URL in SST?

Set `url: true` on the `sst.aws.Function` component. SST creates a function URL with no API Gateway in front, and the URL is available as the `url` output. Function URLs are a good fit for simple webhooks, but they need care with auth and CORS.

## 87: How do you run code when a file is uploaded to an SST bucket?

Call `bucket.subscribe` with the path to the handler and the S3 event names you want. SST creates the notification and the permissions for you. The handler receives the S3 event with the object keys.

```ts
const uploads = new sst.aws.Bucket("Uploads");

uploads.subscribe("src/process-upload.main", {
  events: ["s3:ObjectCreated:*"],
});
```

## 88: How do you connect a queue to a consumer in SST?

Create an `sst.aws.Queue` and call `queue.subscribe` with the handler that processes messages. SST creates the event source mapping and gives the consumer the permissions it needs. Each message reaches the handler in a batch, the same as in the Serverless Framework.

## 89: How do you pass one component's value to another in SST?

Use the component object directly, such as `bucket.name` or `queue.url`, inside the options of another component. SST understands the dependency and creates the resources in the right order. This is safer than copying names by hand, because the values stay correct when the resource changes.

## 90: How do you change the AWS account for an SST app?

Set the `profile` in the `providers` object that `app` returns, for example `providers: { aws: { profile: "work" } }`, or set the `AWS_PROFILE` environment variable before the command. Each stage can also use a different account. Check the account ID before deploying, because a mistake here puts resources in the wrong place.

## 91: How do you use a different AWS profile with the Serverless Framework?

Pass `--aws-profile` on the command line, or set `provider.profile` in `serverless.yml`. The CLI reads the credentials from your local AWS config file. Keep the profile name out of shared files if teammates use different profiles.

## 92: How do you set CORS for an HTTP API in the Serverless Framework?

Add a `cors` block under `provider.httpApi`, with the allowed origins, methods and headers. API Gateway then answers the preflight requests itself. Do not use `*` for origins in production when the API uses cookies or credentials.

```yaml
provider:
  httpApi:
    cors:
      allowedOrigins:
        - https://app.example.com
      allowedMethods:
        - GET
        - POST
      allowedHeaders:
        - Content-Type
        - Authorization
```

## 93: How do you attach a Lambda layer to a function in the Serverless Framework?

List the layer ARNs under the `layers` key of the function. A layer is a zip file with shared libraries or runtime files, and it is unpacked in the function's environment. Layers help when several functions need the same large dependency, but bundling is often simpler.

## 94: How do you watch a Lambda function's health in AWS?

Use the CloudWatch metrics for the function, including `Invocations`, `Errors`, `Throttles` and `Duration`. Set alarms on the error count and on the p99 duration, and send the alarm to an email or chat channel. Logs in CloudWatch show the detail behind the numbers.

## 95: What is the Lambda throttling error, and how do you handle it?

Throttling happens when the number of concurrent executions reaches the account limit or the function's reserved concurrency. Synchronous callers get a 429 error and should retry with backoff. Asynchronous events are retried by Lambda, and you can raise the limit with AWS support if your load is normal.

## 96: How do you do a gradual rollout of a new Lambda version?

Publish a version, point an alias at it, and split traffic between two versions with weights. AWS CodeDeploy can automate the shift and roll back on alarms. The Serverless Framework and SST both support aliases, but the traffic shifting logic must be set up in the configuration.

## 97: What is the best way to handle secrets in a serverless app?

Store secrets in AWS Systems Manager Parameter Store or AWS Secrets Manager, or in the SST secret store. Read them at deploy time or at runtime, and grant the function only the access it needs. Never commit a secret to the repository or put it in plain text in `serverless.yml`.

## 98: How do you keep a large Node.js function under the package size limit?

Bundle the code with esbuild so only the imported modules are included, and mark the SDK packages as external. Remove dev dependencies from the package, and split very different work into separate functions. The unzipped size limit for a Lambda deployment package is 250 MB, and the zipped upload limit is 50 MB.

## 99: What is the difference between running an app with sst dev and with serverless-offline?

`sst dev` runs your code against the real AWS resources of a stage and keeps them in sync with your changes. `serverless-offline` mocks the API Gateway and the Lambda runtime on your machine and does not use the real cloud services. Use `sst dev` for end to end checks and offline mode for quick loops without a network.

## 100: How do you choose between the Serverless Framework and SST for a new project?

Pick the Serverless Framework if your team already knows CloudFormation, uses `serverless.yml` across many projects, or needs the Serverless Dashboard. Pick SST if your team prefers TypeScript, wants fast local development with live Lambda, or wants a higher level set of components. Both support AWS well, so the team's skills and the existing tooling should decide.

# Advanced Questions (101-150)

## 101: How does the Serverless Framework turn serverless.yml into AWS resources?

The CLI reads and resolves the file, then compiles the functions, events and `resources` into one CloudFormation template. It uploads the code packages to the deployment bucket and sends the template to CloudFormation, which creates or updates the stack. Each deploy is a stack update, so CloudFormation decides the order of changes and handles rollback when something fails.

## 102: What limits does a single CloudFormation stack have, and why does it matter?

A CloudFormation template can hold up to 500 resources, and a stack can have a limited template size. A large service with many functions and events can hit these limits. The usual fix is to split the app into several services or stacks, and to share values through SSM parameters or stack outputs.

## 103: How does Lambda scale when many events arrive at once?

Lambda starts new execution environments quickly up to a burst limit, and then adds more at a steady rate per function. The burst limit and the scaling rate depend on the region and the event source. Plan for the scale up time, and use reserved concurrency or queue buffering when a downstream system cannot take a sudden spike.

## 104: How does an SQS trigger handle concurrency and failures?

Lambda polls the queue with several pollers and scales the number of concurrent batches based on the queue depth. If a batch fails and you do not report partial failures, the whole batch returns to the queue after the visibility timeout. The AWS guidance is to set the queue's visibility timeout to at least six times the function timeout, so retries do not overlap with a running batch.

## 105: What is a poison message, and how do you stop it from blocking a queue?

A poison message is an event that fails every time it is processed, so it keeps coming back. With SQS, use a redrive policy that moves the message to a dead letter queue after a set number of receives. Return partial batch failures so good messages in the same batch are not retried.

## 106: How do you make a Lambda handler idempotent?

Give each event a unique key, such as the message ID or a business key, and record that you processed it. In DynamoDB, a conditional write with `attribute_not_exists` on the key fails if the key already exists, and the handler can treat that as a duplicate. Make the record and the side effect succeed or fail together, or accept that a retry may repeat the side effect.

```js
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, PutCommand } from "@aws-sdk/lib-dynamodb";
import { Resource } from "sst";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handle = async (messageId, payload) => {
  try {
    await client.send(
      new PutCommand({
        TableName: Resource.Processed.name,
        Item: { pk: messageId, payload },
        ConditionExpression: "attribute_not_exists(pk)",
      }),
    );
  } catch (err) {
    if (err.name === "ConditionalCheckFailedException") {
      return "duplicate";
    }
    throw err;
  }
  return "processed";
};
```

## 107: How do you model many access patterns in one DynamoDB table?

Start from the list of queries, then design the partition key and sort key so each query reads one partition or uses one index. Put different entity types in the same table with prefixed keys, such as `ORDER#123` and `USER#42`. Add global secondary indexes only for the patterns that the main key cannot serve.

## 108: What causes a hot partition in DynamoDB?

A hot partition happens when most reads or writes go to one partition key value, such as a date or a popular user ID. DynamoDB limits throughput per partition, so requests to that key get throttled even if the table has spare capacity. Spread the writes with a suffix or a write sharding key, and avoid keys with very low cardinality.

## 109: How do you give a Lambda function least privilege access?

Create one role per function, list only the actions the function calls, and name the exact resources it needs. You can narrow access further with IAM condition keys, such as the table's partition key values with `dynamodb:LeadingKeys`. Check the policies with IAM Access Analyzer and review the policy each time the code changes.

## 110: How do Lambda functions connect to RDS without running out of connections?

Each Lambda environment can open its own database connections, so many concurrent invocations can exhaust the database limit. Amazon RDS Proxy keeps a pool of connections and shares them across environments. Create the pool or client outside the handler, close it on shutdown, and keep the per invocation concurrency low.

## 111: What is SnapStart in Lambda?

SnapStart takes a snapshot of an initialized execution environment and restores it when the function starts, which lowers cold start time. It has been offered for Java and some other runtimes, and its support list changes over time. Check the current runtime list before you plan to use it for a Node.js function.

## 112: How do you limit the blast radius of a bad deploy or a bad event?

Use separate functions for separate jobs, reserved concurrency to cap each one, and separate queues for different producers. Deploy to a canary stage or use a gradual alias shift, and set alarms on errors that trigger a rollback. Small, isolated units are easier to roll back than one large service.

## 113: How does distributed tracing work across Lambda, API Gateway and queues?

Turn on AWS X-Ray tracing for the functions and the API, and the service map shows the calls between them. Pass a trace ID through the event payload or message attributes when the trace would break at a queue. OpenTelemetry can also send traces to a vendor, but it adds a small amount of work on each cold start.

## 114: What is the risk of a deploy that runs at the same time as another deploy?

Two deploys to the same stack can corrupt the state or fail in the middle, because CloudFormation allows only one update at a time. SST locks the app state for a stage, so the second run waits or fails. For the Serverless Framework, use a CI job per stage with a concurrency lock so two pipelines never deploy the same service.

## 115: What do you do when a CloudFormation stack is stuck in UPDATE_ROLLBACK_FAILED?

Find the resource that failed to roll back in the stack events, and fix the cause, such as a deleted bucket or a changed IAM role. Then run a continue update rollback, and you can skip the resources that cannot be restored. Avoid deleting the stack by hand, because it can remove data resources.

## 116: How do Pulumi and Terraform providers fit into SST?

SST components are built on top of Pulumi resources. Many of the Pulumi providers are bridged from Terraform providers, so the AWS resources are created through the same kind of provider code. Each component creates several lower level resources, and the Pulumi engine tracks them in the state. You can use any Pulumi or Terraform provider in `run`, which lets you manage non Lambda resources with the same code.

## 117: What is $transform in SST and when should you use it?

`$transform` changes the arguments of a resource before it is created, and it can apply to one resource or to all resources of a type. Use it to set options the component does not expose, such as a specific tag or a retention period. Keep transforms small and documented, because they can hide surprising changes from the component author.

## 118: How does Linking produce the Resource object?

At build time, SST reads the linked resources and writes a typed module that holds their names and values. At runtime, the function gets these values through environment variables or a bundled file, so the code does not need a hard coded ARN. Linking also adds the IAM permissions that the function needs for each linked resource.

## 119: How do you limit the cost of a Lambda function that gets into a loop?

Set a reserved concurrency value to cap the number of copies, and add an alarm on invocation count and cost. Check whether the event source can trigger the function again, such as a bucket that writes to itself. Recursive loops between SQS, SNS and Lambda are stopped by Lambda's recursion detection for some sources, but do not rely on that alone.

## 120: How do you protect an HTTP API from abuse?

Set throttling limits on the API stage or the route, and use AWS WAF in front of CloudFront or API Gateway for IP rules and managed rule sets. Require authentication with a JWT authorizer or a Lambda authorizer, and validate input with a schema in the handler. Monitor 4xx and 5xx rates, since a spike often shows an attack.

## 121: How do you run a Lambda function that needs more than 15 minutes?

Lambda has a 15 minute limit, so split the work into smaller steps and run them with Step Functions or a queue. For a long single task, use AWS Fargate, AWS Batch or an EC2 worker instead. Store progress in a table so a retry can start from the last step.

## 122: How do you handle a multi-region deployment with SST?

Create one stage per region, for example `prod-us` and `prod-eu`, and set the region in the `providers` option for each stage. Route traffic with DNS failover or latency based routing, and replicate the data with a service such as DynamoDB global tables. Plan for data residency rules, because the code might not be allowed to store data in some regions.

## 123: Why were VPC cold starts slow for Lambda, and what changed?

Before 2019, Lambda created an elastic network interface for each new environment, which could take many seconds. AWS moved to a shared network model, so functions in a VPC now start about as fast as functions outside one. The VPC setup still adds some latency to the first connection, so keep that in mind for tight timeouts.

## 124: How do you test infrastructure code in a serverless app?

Write unit tests for the handlers with mocked clients, and integration tests against a real test stage deployed with `sst deploy --stage test` or `serverless deploy --stage test`. For the infrastructure, snapshot the generated template or the component arguments in a test runner such as Vitest. Run these tests in CI so each change is checked before the deploy.

## 125: What is a good way to review a serverless.yml or sst.config.ts change?

Check the permissions for each function, the removal policy for stateful resources, and the stage conditions. Look at the planned changes before the deploy, and watch for resources that will be replaced, since replacement can lose data. Ask whether a change affects the stack name or the logical IDs, because those choices decide if the resources are recreated.

## 126: How do you protect stateful resources from accidental deletion in SST?

Set `removal: "retain"` for the production stage in the `app` function, so SST keeps the data resources when an app is removed. Some components also offer a `protect` option that blocks deletes in the deploy. Combine both, and add backups, because a retained resource can still be changed or emptied by a bad deploy.

## 127: How do you design an event driven order flow with EventBridge?

The order service publishes an `OrderPlaced` event to a custom event bus, and each consumer subscribes with a rule that matches the event pattern. Consumers such as billing, email and inventory each have their own queue and their own failure handling. This keeps services loosely coupled, but you must version the event schema and watch for consumers that depend on fields that might change.

```js
import {
  EventBridgeClient,
  PutEventsCommand,
} from "@aws-sdk/client-eventbridge";

const eb = new EventBridgeClient({});

export const publishOrder = async (order) => {
  await eb.send(
    new PutEventsCommand({
      Entries: [
        {
          EventBusName: "orders",
          Source: "orders.api",
          DetailType: "OrderPlaced",
          Detail: JSON.stringify({ version: 1, orderId: order.id }),
        },
      ],
    }),
  );
};
```

## 128: What is the difference between Standard and Express workflows in AWS Step Functions?

Standard workflows run for up to one year, give exactly once execution and keep a full history. Express workflows run for up to five minutes, can run at a much higher rate, and are billed by duration and count. Choose Standard for long business processes with payments or approvals, and Express for high volume, short tasks.

## 129: How do you handle errors in a Step Functions state machine?

Each Task state can have a `Retry` block with an error list, a backoff rate and a maximum number of attempts. A `Catch` block sends the failure to a different state, such as a compensation step or a notification. Keep the retry rules close to the service errors, because a retry on a non idempotent step can cause a double charge.

## 130: What is Lambda Powertools for Node.js?

Powertools is a set of libraries from AWS for Lambda code, with modules for structured logging, tracing, metrics and idempotency. It saves you from writing the same logging and tracing code in every function. The idempotency module stores results in DynamoDB, so repeated events return the saved result instead of running the work again.

## 131: How do you rotate database credentials for a Lambda function?

Store the credentials in AWS Secrets Manager and turn on rotation, which AWS can run with a built in rotation function for RDS. The function reads the secret at startup and refreshes it when a connection fails with an authentication error. Do not cache the password forever, because rotation changes it.

## 132: What are the phases of a Lambda execution environment?

The environment goes through the INIT phase, which loads the code and runs the code outside the handler. Next comes the INVOKE phase, which runs the handler for each event. The SHUTDOWN phase runs when Lambda stops the environment, and any work left in the background is frozen between invocations.

## 133: Why should you not run background work after the Node.js handler returns?

Lambda freezes the environment as soon as the handler returns, so timers and unfinished promises stop until the next call. The work might run late in the next invocation, or never, if the environment is removed. Await every promise before you return, or send the work to a queue.

## 134: What does callbackWaitsForEmptyEventLoop do?

It is a property of the context object for handlers that use the callback style. When it is `true`, Lambda waits for the Node.js event loop to be empty before it sends the response. Set it to `false` when you want the response to return as soon as the callback runs, but note that open sockets can then be frozen. Async handlers, which are the common style now, do not need it.

## 135: How does FIFO ordering work in SQS with Lambda?

A FIFO queue keeps the order of messages that share the same `MessageGroupId`, and Lambda processes each group in order. If one message in a group fails, the rest of that group waits, so a poison message can block the group. Use one group per entity, such as an order ID, and use a dead letter queue to stop the block.

## 136: How do you stream a large response from a Node.js Lambda function?

Wrap the handler with `awslambda.streamifyResponse` and write chunks to the `responseStream`. This works with Lambda function URLs and some other entry points, and the client receives the data as it is produced. It helps with large files and long text generation, but the response still has size and time limits.

```js
export const main = awslambda.streamifyResponse(
  async (event, responseStream) => {
    responseStream.setContentType("text/plain");
    responseStream.write("Hello ");
    responseStream.write("world");
    responseStream.end();
  },
);
```

## 137: How would you find the cause of a p99 latency jump after a deploy?

Compare the duration metrics and the cold start count before and after the deploy, and check whether the change is in one function or many. Look at traces to see which call got slower, such as a database query or an external API. Roll back the alias or the stack if the cause is not clear, and then reproduce the slow path in a test stage.

## 138: How would you organize a monorepo with many serverless services?

Keep each service in its own folder with its own `serverless.yml` or `sst.config.ts`, and share libraries through a workspace package. Use `serverless-compose` or a CI pipeline to deploy services in order when one depends on another. Make sure each service has its own stack name and stage, so one deploy cannot change another service's resources.

## 139: How do you keep a search index in sync with DynamoDB without dual writes?

Turn on DynamoDB Streams and let a Lambda function read the change events and update the search index. The stream guarantees that every change is delivered, so the index catches up even if a write fails in the middle. Handle duplicates and out of order updates by comparing a version number on each item before writing to the index.

## 140: How do you cut the cost of Lambda functions?

Set memory with a tool such as AWS Lambda Power Tuning, so each function gets the smallest size that still runs fast. Use the `arm64` architecture when the code and its packages support it, since Graviton processors are cheaper per millisecond. Reduce the number of cold starts with bundling, and cut logging volume in hot paths.

```yaml
functions:
  resize:
    handler: src/resize.main
    architecture: arm64
    memorySize: 1024
```

## 141: How do you encrypt Lambda environment variables?

Lambda encrypts environment variables at rest with an AWS managed key by default. You can set a customer managed KMS key for the function, which gives you control over who can decrypt the values. Still, environment variables are visible to anyone who can read the function configuration, so keep real secrets in a secret store.

## 142: What is server-side request forgery in a Lambda function, and how do you guard against it?

Server-side request forgery happens when user input makes the function call a URL the attacker chooses, such as the instance metadata service or an internal host. Validate the URLs against an allow list, block private IP ranges, and resolve the host name before the request. Limit the function's IAM role, so a successful attack gets as little access as possible.

## 143: How do you version an HTTP API?

Use a path prefix such as `/v1/orders` and `/v2/orders`, with each version routed to its own function or handler. Keep the old version running until its clients have moved, and set a date for its removal. Avoid breaking changes inside one version, and add new fields instead of renaming old ones.

## 144: Why can a native Node.js package break a Lambda function?

A package with native code, such as `sharp`, is built for one operating system and CPU architecture. If you build it on a Mac or on the wrong architecture, the function fails at runtime with a module load error. Build the package for Linux and the same architecture as the function, or use a bundler setting that installs the right binary.

## 145: What changed when moving from Serverless Framework v3 to v4?

Version 4 needs a license key or a sign in, and it expects the `org` and `app` settings for the Dashboard features. It is built around the AWS provider, so non AWS providers are not part of the core. Check the upgrade guide for changed defaults and removed features before you move a production service.

## 146: How do you call an IAM protected HTTP API from another service?

Sign each request with AWS Signature Version 4, using the calling role's credentials. The API Gateway route checks the signature and the IAM policy, so the caller needs the `execute-api:Invoke` permission on that route. Use the AWS SDK signer or a library that handles the signing, and never pass long term keys between services.

## 147: What makes a good structured log line for a serverless service?

Write one JSON object per line with a level, a message, a timestamp and a request or correlation ID. Include the business keys, such as an order ID, but never include passwords, tokens or personal data. Structured logs are easy to query in CloudWatch Logs Insights, and the correlation ID links logs from many functions.

```js
export const main = async (event, context) => {
  console.log(
    JSON.stringify({
      level: "info",
      message: "order created",
      requestId: context.awsRequestId,
      orderId: "ord_123",
    }),
  );
  return { statusCode: 201, body: "{}" };
};
```

## 148: How do you plan disaster recovery for a serverless data store?

Turn on DynamoDB point in time recovery and set up AWS Backup plans with a retention period that matches your needs. Keep infrastructure as code in version control, so you can rebuild the stack in another region. Test the restore process on a schedule, because a backup that has never been restored is not a proven recovery plan.

## 149: How do you rate limit per user in a serverless app?

API Gateway usage plans limit traffic per API key, which suits partner access but not per user limits on a public app. For per user limits, store a counter or token bucket in DynamoDB with a conditional update, or use a managed store such as ElastiCache. Keep the check fast, since every request pays for it.

## 150: How do you decide if a workload should run on serverless at all?

Serverless fits workloads with spiky or unknown traffic, short tasks, event driven work and small teams that want to avoid server operations. It is a poor fit for long running jobs, steady high load where reserved servers cost less, and code that needs fine control over the machine or the network. Measure the cost and latency with a prototype before you commit, because the answer depends on the traffic and the team.
