# Serverless DevOps Interview Questions and Answers

_Last updated: December 3, 2026_

This file has 450 interview questions and answers about running serverless apps in production: 150 easy, 150 moderate and 150 advanced. It covers deploying AWS Lambda and Google Cloud Run functions (formerly Cloud Functions) with the Serverless Framework v4 and AWS SAM, cold starts, packaging Node.js functions, IAM and monitoring. Examples use Node.js 22 and 24 Lambda runtimes and JavaScript.

## Table of Contents

- [Easy Questions (1-150)](#easy-questions-1-150)
- [Moderate Questions (151-300)](#moderate-questions-151-300)
- [Advanced Questions (301-450)](#advanced-questions-301-450)

### Easy Questions (1-150)

- [1: What does serverless mean?](#1-what-does-serverless-mean)
- [2: What is Function as a Service (FaaS)?](#2-what-is-function-as-a-service-faas)
- [3: What is AWS Lambda?](#3-what-is-aws-lambda)
- [4: What does a basic Node.js Lambda handler look like?](#4-what-does-a-basic-nodejs-lambda-handler-look-like)
- [5: Can you still use callback-style handlers in Lambda?](#5-can-you-still-use-callback-style-handlers-in-lambda)
- [6: Which Node.js runtimes does Lambda support in late 2026?](#6-which-nodejs-runtimes-does-lambda-support-in-late-2026)
- [7: What are Google Cloud Run functions?](#7-what-are-google-cloud-run-functions)
- [8: What does a basic Node.js function for Cloud Run functions look like?](#8-what-does-a-basic-nodejs-function-for-cloud-run-functions-look-like)
- [9: How do you deploy a Cloud Run function with gcloud?](#9-how-do-you-deploy-a-cloud-run-function-with-gcloud)
- [10: What is the Serverless Framework?](#10-what-is-the-serverless-framework)
- [11: What changed in Serverless Framework v4?](#11-what-changed-in-serverless-framework-v4)
- [12: What is AWS SAM?](#12-what-is-aws-sam)
- [13: What does a minimal SAM template look like?](#13-what-does-a-minimal-sam-template-look-like)
- [14: What does a minimal serverless.yml look like?](#14-what-does-a-minimal-serverlessyml-look-like)
- [15: What are the main SAM CLI commands?](#15-what-are-the-main-sam-cli-commands)
- [16: What are the main Serverless Framework commands?](#16-what-are-the-main-serverless-framework-commands)
- [17: What is AWS CloudFormation's role in serverless deploys?](#17-what-is-aws-cloudformations-role-in-serverless-deploys)
- [18: What is a cold start?](#18-what-is-a-cold-start)
- [19: What is a warm start?](#19-what-is-a-warm-start)
- [20: What makes Node.js cold starts slower?](#20-what-makes-nodejs-cold-starts-slower)
- [21: How can you reduce cold starts for Node.js functions?](#21-how-can-you-reduce-cold-starts-for-nodejs-functions)
- [22: What is provisioned concurrency?](#22-what-is-provisioned-concurrency)
- [23: What is the INIT phase in Lambda?](#23-what-is-the-init-phase-in-lambda)
- [24: Why put SDK clients outside the handler?](#24-why-put-sdk-clients-outside-the-handler)
- [25: What is the AWS SDK for JavaScript v3?](#25-what-is-the-aws-sdk-for-javascript-v3)
- [26: How do you call S3 with the SDK v3?](#26-how-do-you-call-s3-with-the-sdk-v3)
- [27: What is an event source?](#27-what-is-an-event-source)
- [28: What is API Gateway?](#28-what-is-api-gateway)
- [29: What is a Lambda function URL?](#29-what-is-a-lambda-function-url)
- [30: What is the difference between synchronous and asynchronous Lambda invocation?](#30-what-is-the-difference-between-synchronous-and-asynchronous-lambda-invocation)
- [31: What is an event source mapping?](#31-what-is-an-event-source-mapping)
- [32: How does Lambda pricing work?](#32-how-does-lambda-pricing-work)
- [33: How does memory size affect a Lambda function?](#33-how-does-memory-size-affect-a-lambda-function)
- [34: What is the maximum timeout for a Lambda function?](#34-what-is-the-maximum-timeout-for-a-lambda-function)
- [35: What is the Lambda deployment package size limit?](#35-what-is-the-lambda-deployment-package-size-limit)
- [36: What is a Lambda layer?](#36-what-is-a-lambda-layer)
- [37: What is a Lambda container image?](#37-what-is-a-lambda-container-image)
- [38: What is the /tmp directory in Lambda?](#38-what-is-the-tmp-directory-in-lambda)
- [39: What are environment variables in Lambda?](#39-what-are-environment-variables-in-lambda)
- [40: What is a Lambda execution role?](#40-what-is-a-lambda-execution-role)
- [41: What is a resource-based policy on a Lambda function?](#41-what-is-a-resource-based-policy-on-a-lambda-function)
- [42: What is the principle of least privilege in serverless?](#42-what-is-the-principle-of-least-privilege-in-serverless)
- [43: How do you give a SAM function permission to a DynamoDB table?](#43-how-do-you-give-a-sam-function-permission-to-a-dynamodb-table)
- [44: How do you give a Serverless Framework function IAM permissions?](#44-how-do-you-give-a-serverless-framework-function-iam-permissions)
- [45: What is CloudWatch Logs used for with Lambda?](#45-what-is-cloudwatch-logs-used-for-with-lambda)
- [46: What is the REPORT line in Lambda logs?](#46-what-is-the-report-line-in-lambda-logs)
- [47: What built-in metrics does Lambda send to CloudWatch?](#47-what-built-in-metrics-does-lambda-send-to-cloudwatch)
- [48: What is a throttle in Lambda?](#48-what-is-a-throttle-in-lambda)
- [49: What is concurrency in Lambda?](#49-what-is-concurrency-in-lambda)
- [50: What is reserved concurrency?](#50-what-is-reserved-concurrency)
- [51: What is the Lambda execution environment lifecycle?](#51-what-is-the-lambda-execution-environment-lifecycle)
- [52: Why shouldn't you rely on code running after the handler returns?](#52-why-shouldnt-you-rely-on-code-running-after-the-handler-returns)
- [53: What is the context object in a Node.js Lambda?](#53-what-is-the-context-object-in-a-nodejs-lambda)
- [54: What is the event object for an HTTP API (payload v2) request?](#54-what-is-the-event-object-for-an-http-api-payload-v2-request)
- [55: How do you parse a JSON body in a Lambda behind API Gateway?](#55-how-do-you-parse-a-json-body-in-a-lambda-behind-api-gateway)
- [56: What is Amazon SQS and why use it with Lambda?](#56-what-is-amazon-sqs-and-why-use-it-with-lambda)
- [57: What is a dead-letter queue (DLQ)?](#57-what-is-a-dead-letter-queue-dlq)
- [58: What are Lambda destinations?](#58-what-are-lambda-destinations)
- [59: What is Amazon EventBridge?](#59-what-is-amazon-eventbridge)
- [60: How do you run a Lambda on a schedule?](#60-how-do-you-run-a-lambda-on-a-schedule)
- [61: What is AWS Step Functions?](#61-what-is-aws-step-functions)
- [62: What is DynamoDB and why is it common in serverless apps?](#62-what-is-dynamodb-and-why-is-it-common-in-serverless-apps)
- [63: Why are relational databases tricky with Lambda?](#63-why-are-relational-databases-tricky-with-lambda)
- [64: What is RDS Proxy?](#64-what-is-rds-proxy)
- [65: What is a Lambda alias?](#65-what-is-a-lambda-alias)
- [66: What is a Lambda version?](#66-what-is-a-lambda-version)
- [67: What is a stage in serverless deployments?](#67-what-is-a-stage-in-serverless-deployments)
- [68: How do you deploy to different stages with the Serverless Framework?](#68-how-do-you-deploy-to-different-stages-with-the-serverless-framework)
- [69: How do you deploy to different environments with SAM?](#69-how-do-you-deploy-to-different-environments-with-sam)
- [70: What is infrastructure as code in serverless?](#70-what-is-infrastructure-as-code-in-serverless)
- [71: What is AWS CDK and how is it used for serverless?](#71-what-is-aws-cdk-and-how-is-it-used-for-serverless)
- [72: What is SST?](#72-what-is-sst)
- [73: What is Terraform's role in serverless?](#73-what-is-terraforms-role-in-serverless)
- [74: What is bundling for Node.js Lambda functions?](#74-what-is-bundling-for-nodejs-lambda-functions)
- [75: How does SAM bundle Node.js functions with esbuild?](#75-how-does-sam-bundle-nodejs-functions-with-esbuild)
- [76: How does Serverless Framework v4 bundle Node.js functions?](#76-how-does-serverless-framework-v4-bundle-nodejs-functions)
- [77: Should you bundle the AWS SDK or use the one in the runtime?](#77-should-you-bundle-the-aws-sdk-or-use-the-one-in-the-runtime)
- [78: Can Lambda run ES modules?](#78-can-lambda-run-es-modules)
- [79: What is the Node.js handler setting format?](#79-what-is-the-nodejs-handler-setting-format)
- [80: How do you test a Lambda function locally?](#80-how-do-you-test-a-lambda-function-locally)
- [81: How do you unit test a Lambda handler?](#81-how-do-you-unit-test-a-lambda-handler)
- [82: What is sam local invoke?](#82-what-is-sam-local-invoke)
- [83: What is AWS X-Ray and how does it relate to Lambda?](#83-what-is-aws-x-ray-and-how-does-it-relate-to-lambda)
- [84: What is Powertools for AWS Lambda (TypeScript)?](#84-what-is-powertools-for-aws-lambda-typescript)
- [85: How do you use the Powertools Logger?](#85-how-do-you-use-the-powertools-logger)
- [86: What is the Lambda JSON log format setting?](#86-what-is-the-lambda-json-log-format-setting)
- [87: How do you set log level and format in SAM?](#87-how-do-you-set-log-level-and-format-in-sam)
- [88: How long do Lambda logs stay in CloudWatch?](#88-how-long-do-lambda-logs-stay-in-cloudwatch)
- [89: What is a CloudWatch alarm?](#89-what-is-a-cloudwatch-alarm)
- [90: Which basic alarms should a Lambda function have?](#90-which-basic-alarms-should-a-lambda-function-have)
- [91: What is the Lambda Errors metric?](#91-what-is-the-lambda-errors-metric)
- [92: What happens when a Lambda function times out?](#92-what-happens-when-a-lambda-function-times-out)
- [93: What does idempotent mean for serverless functions?](#93-what-does-idempotent-mean-for-serverless-functions)
- [94: What is at-least-once delivery?](#94-what-is-at-least-once-delivery)
- [95: What is a Lambda extension?](#95-what-is-a-lambda-extension)
- [96: What is the AWS Parameters and Secrets Lambda Extension?](#96-what-is-the-aws-parameters-and-secrets-lambda-extension)
- [97: What is AWS Systems Manager Parameter Store?](#97-what-is-aws-systems-manager-parameter-store)
- [98: What is AWS Secrets Manager?](#98-what-is-aws-secrets-manager)
- [99: How do you reference a secret in serverless.yml?](#99-how-do-you-reference-a-secret-in-serverlessyml)
- [100: What is CORS and how do you handle it for serverless APIs?](#100-what-is-cors-and-how-do-you-handle-it-for-serverless-apis)
- [101: What is a cold start's effect on user experience?](#101-what-is-a-cold-starts-effect-on-user-experience)
- [102: Does a VPC still slow down Lambda cold starts?](#102-does-a-vpc-still-slow-down-lambda-cold-starts)
- [103: When should a Lambda function be in a VPC?](#103-when-should-a-lambda-function-be-in-a-vpc)
- [104: What is Arm64 (Graviton) for Lambda?](#104-what-is-arm64-graviton-for-lambda)
- [105: What is a native module problem in Lambda?](#105-what-is-a-native-module-problem-in-lambda)
- [106: How do you install sharp correctly for Lambda?](#106-how-do-you-install-sharp-correctly-for-lambda)
- [107: What is a monolithic Lambda ("Lambdalith")?](#107-what-is-a-monolithic-lambda-lambdalith)
- [108: How do you run an Express app on Lambda?](#108-how-do-you-run-an-express-app-on-lambda)
- [109: What is the AWS Lambda Web Adapter?](#109-what-is-the-aws-lambda-web-adapter)
- [110: What is Hono and why is it popular for serverless?](#110-what-is-hono-and-why-is-it-popular-for-serverless)
- [111: What is an API Gateway authorizer?](#111-what-is-an-api-gateway-authorizer)
- [112: What is Amazon Cognito?](#112-what-is-amazon-cognito)
- [113: What is a Lambda@Edge or CloudFront Function?](#113-what-is-a-lambdaedge-or-cloudfront-function)
- [114: What is Cloudflare Workers?](#114-what-is-cloudflare-workers)
- [115: What is Azure Functions?](#115-what-is-azure-functions)
- [116: What is the difference between Cloud Run functions and Cloud Run services?](#116-what-is-the-difference-between-cloud-run-functions-and-cloud-run-services)
- [117: How does concurrency differ between Lambda and Cloud Run?](#117-how-does-concurrency-differ-between-lambda-and-cloud-run)
- [118: What is minimum instances in Cloud Run?](#118-what-is-minimum-instances-in-cloud-run)
- [119: What is a service account in Google Cloud?](#119-what-is-a-service-account-in-google-cloud)
- [120: How do you set the service account and secrets for a Cloud Run function?](#120-how-do-you-set-the-service-account-and-secrets-for-a-cloud-run-function)
- [121: What is Eventarc?](#121-what-is-eventarc)
- [122: How do you write an event-driven Cloud Run function for Cloud Storage?](#122-how-do-you-write-an-event-driven-cloud-run-function-for-cloud-storage)
- [123: What is Cloud Logging and Cloud Monitoring?](#123-what-is-cloud-logging-and-cloud-monitoring)
- [124: How do you write structured logs that Cloud Logging understands?](#124-how-do-you-write-structured-logs-that-cloud-logging-understands)
- [125: What is a serverless application repository or template?](#125-what-is-a-serverless-application-repository-or-template)
- [126: What is Serverless Land?](#126-what-is-serverless-land)
- [127: How do you remove a deployed serverless app?](#127-how-do-you-remove-a-deployed-serverless-app)
- [128: What is a DeletionPolicy in CloudFormation?](#128-what-is-a-deletionpolicy-in-cloudformation)
- [129: What is drift in serverless stacks?](#129-what-is-drift-in-serverless-stacks)
- [130: What is a CI/CD pipeline for serverless apps?](#130-what-is-a-cicd-pipeline-for-serverless-apps)
- [131: How do you deploy SAM from GitHub Actions?](#131-how-do-you-deploy-sam-from-github-actions)
- [132: How do you deploy the Serverless Framework v4 from CI?](#132-how-do-you-deploy-the-serverless-framework-v4-from-ci)
- [133: What is a changeset in CloudFormation?](#133-what-is-a-changeset-in-cloudformation)
- [134: What is an S3 deployment bucket?](#134-what-is-an-s3-deployment-bucket)
- [135: What are common causes of Lambda errors?](#135-what-are-common-causes-of-lambda-errors)
- [136: What does "Runtime.ImportModuleError" mean?](#136-what-does-runtimeimportmoduleerror-mean)
- [137: What does "Runtime.HandlerNotFound" mean?](#137-what-does-runtimehandlernotfound-mean)
- [138: How do you find out why a Lambda ran out of memory?](#138-how-do-you-find-out-why-a-lambda-ran-out-of-memory)
- [139: Why can global variables cause bugs in Lambda?](#139-why-can-global-variables-cause-bugs-in-lambda)
- [140: What is a Lambda layer used for in DevOps?](#140-what-is-a-lambda-layer-used-for-in-devops)
- [141: What is Lambda's recursive loop detection?](#141-what-is-lambdas-recursive-loop-detection)
- [142: How do you avoid an S3 trigger loop?](#142-how-do-you-avoid-an-s3-trigger-loop)
- [143: What is a serverless monitoring tool?](#143-what-is-a-serverless-monitoring-tool)
- [144: What is CloudWatch Lambda Insights?](#144-what-is-cloudwatch-lambda-insights)
- [145: What is CloudWatch Application Signals for Lambda?](#145-what-is-cloudwatch-application-signals-for-lambda)
- [146: What is a serverless cost trap?](#146-what-is-a-serverless-cost-trap)
- [147: When is serverless not a good fit?](#147-when-is-serverless-not-a-good-fit)
- [148: What is vendor lock-in in serverless?](#148-what-is-vendor-lock-in-in-serverless)
- [149: What is the "serverless-first" mindset?](#149-what-is-the-serverless-first-mindset)
- [150: What skills does a serverless DevOps engineer need?](#150-what-skills-does-a-serverless-devops-engineer-need)

### Moderate Questions (151-300)

- [151: How do you choose between SAM, Serverless Framework v4, CDK and Terraform for Lambda?](#151-how-do-you-choose-between-sam-serverless-framework-v4-cdk-and-terraform-for-lambda)
- [152: How does a SAM deploy work under the hood?](#152-how-does-a-sam-deploy-work-under-the-hood)
- [153: What does AWS::Serverless::Function expand into?](#153-what-does-awsserverlessfunction-expand-into)
- [154: What are SAM Globals?](#154-what-are-sam-globals)
- [155: What is sam sync and when should you use it?](#155-what-is-sam-sync-and-when-should-you-use-it)
- [156: How do you pass parameters into a SAM template?](#156-how-do-you-pass-parameters-into-a-sam-template)
- [157: How do you use conditions in a SAM template?](#157-how-do-you-use-conditions-in-a-sam-template)
- [158: How do you reference values from other stacks?](#158-how-do-you-reference-values-from-other-stacks)
- [159: How does the Serverless Framework handle variables?](#159-how-does-the-serverless-framework-handle-variables)
- [160: How do you add CloudFormation resources in serverless.yml?](#160-how-do-you-add-cloudformation-resources-in-serverlessyml)
- [161: What are Serverless Framework plugins and their risks?](#161-what-are-serverless-framework-plugins-and-their-risks)
- [162: What is serverless-offline?](#162-what-is-serverless-offline)
- [163: What is Serverless Framework v4 dev mode?](#163-what-is-serverless-framework-v4-dev-mode)
- [164: How do you split a large serverless app into multiple services or stacks?](#164-how-do-you-split-a-large-serverless-app-into-multiple-services-or-stacks)
- [165: What is a CloudFormation resource limit and why does it matter?](#165-what-is-a-cloudformation-resource-limit-and-why-does-it-matter)
- [166: How do you package each function separately with the Serverless Framework?](#166-how-do-you-package-each-function-separately-with-the-serverless-framework)
- [167: How do you measure a Lambda's cold start in production?](#167-how-do-you-measure-a-lambdas-cold-start-in-production)
- [168: How do you compute the share of invocations that are cold starts?](#168-how-do-you-compute-the-share-of-invocations-that-are-cold-starts)
- [169: How do you reduce bundle size for a Node.js Lambda?](#169-how-do-you-reduce-bundle-size-for-a-nodejs-lambda)
- [170: How do you analyze what's inside an esbuild bundle?](#170-how-do-you-analyze-whats-inside-an-esbuild-bundle)
- [171: Why do ESM bundles sometimes fail with "require is not defined" in Lambda?](#171-why-do-esm-bundles-sometimes-fail-with-require-is-not-defined-in-lambda)
- [172: Should you minify Lambda code?](#172-should-you-minify-lambda-code)
- [173: How do source maps work in Lambda?](#173-how-do-source-maps-work-in-lambda)
- [174: How do you handle large dependencies like Prisma in Lambda?](#174-how-do-you-handle-large-dependencies-like-prisma-in-lambda)
- [175: When should you use container images instead of zip for Lambda?](#175-when-should-you-use-container-images-instead-of-zip-for-lambda)
- [176: How do you build a Node.js Lambda container image?](#176-how-do-you-build-a-nodejs-lambda-container-image)
- [177: How do you use the Lambda Runtime Interface Emulator?](#177-how-do-you-use-the-lambda-runtime-interface-emulator)
- [178: How do you set memory and timeout well?](#178-how-do-you-set-memory-and-timeout-well)
- [179: What is AWS Lambda Power Tuning?](#179-what-is-aws-lambda-power-tuning)
- [180: Why should the SQS visibility timeout be bigger than the Lambda timeout?](#180-why-should-the-sqs-visibility-timeout-be-bigger-than-the-lambda-timeout)
- [181: How do you handle partial batch failures with SQS and Lambda?](#181-how-do-you-handle-partial-batch-failures-with-sqs-and-lambda)
- [182: How do you configure an SQS trigger in SAM with partial failures?](#182-how-do-you-configure-an-sqs-trigger-in-sam-with-partial-failures)
- [183: What is maximum concurrency for SQS event sources?](#183-what-is-maximum-concurrency-for-sqs-event-sources)
- [184: How do you handle failures in stream sources like Kinesis or DynamoDB Streams?](#184-how-do-you-handle-failures-in-stream-sources-like-kinesis-or-dynamodb-streams)
- [185: What is IteratorAge and why alert on it?](#185-what-is-iteratorage-and-why-alert-on-it)
- [186: How do you make a Lambda function idempotent with Powertools?](#186-how-do-you-make-a-lambda-function-idempotent-with-powertools)
- [187: How do you handle retries for async Lambda invocations?](#187-how-do-you-handle-retries-for-async-lambda-invocations)
- [188: How do you replay messages from a DLQ?](#188-how-do-you-replay-messages-from-a-dlq)
- [189: How do you structure IAM for many Lambda functions?](#189-how-do-you-structure-iam-for-many-lambda-functions)
- [190: What are CDK grant methods?](#190-what-are-cdk-grant-methods)
- [191: How do you scope IAM to specific DynamoDB items or S3 prefixes?](#191-how-do-you-scope-iam-to-specific-dynamodb-items-or-s3-prefixes)
- [192: What is IAM Access Analyzer's role in serverless security?](#192-what-is-iam-access-analyzers-role-in-serverless-security)
- [193: How do you secure function URLs?](#193-how-do-you-secure-function-urls)
- [194: How do you validate webhook signatures in a Lambda?](#194-how-do-you-validate-webhook-signatures-in-a-lambda)
- [195: How do you load secrets efficiently in a Node.js Lambda?](#195-how-do-you-load-secrets-efficiently-in-a-nodejs-lambda)
- [196: How do you encrypt environment variables with a customer managed KMS key?](#196-how-do-you-encrypt-environment-variables-with-a-customer-managed-kms-key)
- [197: What is code signing for Lambda?](#197-what-is-code-signing-for-lambda)
- [198: How do you deploy a Lambda with gradual traffic shifting using SAM?](#198-how-do-you-deploy-a-lambda-with-gradual-traffic-shifting-using-sam)
- [199: What is a CodeDeploy pre-traffic hook?](#199-what-is-a-codedeploy-pre-traffic-hook)
- [200: How do you do canary deploys with the Serverless Framework?](#200-how-do-you-do-canary-deploys-with-the-serverless-framework)
- [201: How do you roll back a Lambda deployment quickly?](#201-how-do-you-roll-back-a-lambda-deployment-quickly)
- [202: Why use aliases for event sources instead of $LATEST?](#202-why-use-aliases-for-event-sources-instead-of-latest)
- [203: How do you clean up old Lambda versions?](#203-how-do-you-clean-up-old-lambda-versions)
- [204: How do you configure provisioned concurrency on a schedule?](#204-how-do-you-configure-provisioned-concurrency-on-a-schedule)
- [205: When is provisioned concurrency worth the cost?](#205-when-is-provisioned-concurrency-worth-the-cost)
- [206: Does SnapStart work for Node.js Lambda functions?](#206-does-snapstart-work-for-nodejs-lambda-functions)
- [207: What is the "warmer" pattern and why is it discouraged?](#207-what-is-the-warmer-pattern-and-why-is-it-discouraged)
- [208: How does Lambda scale under sudden load?](#208-how-does-lambda-scale-under-sudden-load)
- [209: How do you protect a database from Lambda scaling too fast?](#209-how-do-you-protect-a-database-from-lambda-scaling-too-fast)
- [210: How do you use a Postgres connection correctly in Lambda?](#210-how-do-you-use-a-postgres-connection-correctly-in-lambda)
- [211: What is the RDS Data API?](#211-what-is-the-rds-data-api)
- [212: How do you set up IAM database authentication with RDS Proxy?](#212-how-do-you-set-up-iam-database-authentication-with-rds-proxy)
- [213: How do you monitor RDS Proxy and database connections from Lambda?](#213-how-do-you-monitor-rds-proxy-and-database-connections-from-lambda)
- [214: How do you structure logs for Lambda functions?](#214-how-do-you-structure-logs-for-lambda-functions)
- [215: How do you add correlation IDs across Lambda functions?](#215-how-do-you-add-correlation-ids-across-lambda-functions)
- [216: How do you query Lambda logs with CloudWatch Logs Insights?](#216-how-do-you-query-lambda-logs-with-cloudwatch-logs-insights)
- [217: How do you emit custom metrics from Lambda cheaply?](#217-how-do-you-emit-custom-metrics-from-lambda-cheaply)
- [218: Why avoid calling PutMetricData from Lambda for every request?](#218-why-avoid-calling-putmetricdata-from-lambda-for-every-request)
- [219: How do you trace a Lambda with OpenTelemetry?](#219-how-do-you-trace-a-lambda-with-opentelemetry)
- [220: What is the OpenTelemetry Lambda layer?](#220-what-is-the-opentelemetry-lambda-layer)
- [221: How do you keep tracing context across SQS or EventBridge?](#221-how-do-you-keep-tracing-context-across-sqs-or-eventbridge)
- [222: How do you trace a Lambda with Powertools Tracer?](#222-how-do-you-trace-a-lambda-with-powertools-tracer)
- [223: How do you build a CloudWatch dashboard for a serverless app in IaC?](#223-how-do-you-build-a-cloudwatch-dashboard-for-a-serverless-app-in-iac)
- [224: What alarms do you set for an SQS-driven Lambda?](#224-what-alarms-do-you-set-for-an-sqs-driven-lambda)
- [225: How do you alert on Lambda error rate instead of error count?](#225-how-do-you-alert-on-lambda-error-rate-instead-of-error-count)
- [226: How do you test serverless apps against real AWS in CI?](#226-how-do-you-test-serverless-apps-against-real-aws-in-ci)
- [227: How do you avoid name collisions with ephemeral stacks?](#227-how-do-you-avoid-name-collisions-with-ephemeral-stacks)
- [228: Why use separate AWS accounts for environments?](#228-why-use-separate-aws-accounts-for-environments)
- [229: How do you share concurrency safely between many functions in one account?](#229-how-do-you-share-concurrency-safely-between-many-functions-in-one-account)
- [230: How do you handle API Gateway throttling?](#230-how-do-you-handle-api-gateway-throttling)
- [231: How do you add a custom domain to an HTTP API with IaC?](#231-how-do-you-add-a-custom-domain-to-an-http-api-with-iac)
- [232: How do you configure an HTTP API JWT authorizer in SAM?](#232-how-do-you-configure-an-http-api-jwt-authorizer-in-sam)
- [233: When would you use a Lambda authorizer instead of a JWT authorizer?](#233-when-would-you-use-a-lambda-authorizer-instead-of-a-jwt-authorizer)
- [234: How do you handle large payloads in serverless apps?](#234-how-do-you-handle-large-payloads-in-serverless-apps)
- [235: How do you create a presigned S3 upload URL in Node.js?](#235-how-do-you-create-a-presigned-s3-upload-url-in-nodejs)
- [236: What is Lambda response streaming?](#236-what-is-lambda-response-streaming)
- [237: How do you handle long-running tasks that exceed Lambda limits?](#237-how-do-you-handle-long-running-tasks-that-exceed-lambda-limits)
- [238: When should you choose Step Functions Express vs Standard workflows?](#238-when-should-you-choose-step-functions-express-vs-standard-workflows)
- [239: How do you call AWS services directly from Step Functions without Lambda?](#239-how-do-you-call-aws-services-directly-from-step-functions-without-lambda)
- [240: How do you deploy Step Functions with SAM?](#240-how-do-you-deploy-step-functions-with-sam)
- [241: How do you monitor Step Functions?](#241-how-do-you-monitor-step-functions)
- [242: How do you handle EventBridge failures?](#242-how-do-you-handle-eventbridge-failures)
- [243: How do you define EventBridge rules in the Serverless Framework?](#243-how-do-you-define-eventbridge-rules-in-the-serverless-framework)
- [244: How do you publish an event to EventBridge from Node.js?](#244-how-do-you-publish-an-event-to-eventbridge-from-nodejs)
- [245: How do you handle schema changes for events between serverless services?](#245-how-do-you-handle-schema-changes-for-events-between-serverless-services)
- [246: What is the cost of API Gateway vs function URLs vs ALB for Lambda?](#246-what-is-the-cost-of-api-gateway-vs-function-urls-vs-alb-for-lambda)
- [247: How do you put CloudFront in front of a Lambda function URL securely?](#247-how-do-you-put-cloudfront-in-front-of-a-lambda-function-url-securely)
- [248: How do you add WAF protection to a serverless API?](#248-how-do-you-add-waf-protection-to-a-serverless-api)
- [249: How do you run integration tests locally against AWS services?](#249-how-do-you-run-integration-tests-locally-against-aws-services)
- [250: What is LocalStack?](#250-what-is-localstack)
- [251: How do you point the AWS SDK at LocalStack in tests?](#251-how-do-you-point-the-aws-sdk-at-localstack-in-tests)
- [252: How do you keep Lambda functions testable?](#252-how-do-you-keep-lambda-functions-testable)
- [253: How do you handle configuration per environment in Lambda?](#253-how-do-you-handle-configuration-per-environment-in-lambda)
- [254: How do you use AWS AppConfig from Lambda?](#254-how-do-you-use-aws-appconfig-from-lambda)
- [255: How do you deploy Cloud Run functions with Terraform?](#255-how-do-you-deploy-cloud-run-functions-with-terraform)
- [256: How do you control scaling for a Cloud Run function?](#256-how-do-you-control-scaling-for-a-cloud-run-function)
- [257: How do Cloud Run functions handle cold starts?](#257-how-do-cloud-run-functions-handle-cold-starts)
- [258: How do you use Secret Manager with Cloud Run functions?](#258-how-do-you-use-secret-manager-with-cloud-run-functions)
- [259: How do you trigger a Cloud Run function from Pub/Sub?](#259-how-do-you-trigger-a-cloud-run-function-from-pubsub)
- [260: How do you do traffic splitting for Cloud Run functions?](#260-how-do-you-do-traffic-splitting-for-cloud-run-functions)
- [261: How do you monitor Cloud Run functions?](#261-how-do-you-monitor-cloud-run-functions)
- [262: How do you give a Cloud Run function access to Firestore or Cloud SQL?](#262-how-do-you-give-a-cloud-run-function-access-to-firestore-or-cloud-sql)
- [263: What is Workload Identity Federation and why use it for deploys to Google Cloud?](#263-what-is-workload-identity-federation-and-why-use-it-for-deploys-to-google-cloud)
- [264: How do you deploy to Google Cloud from GitHub Actions?](#264-how-do-you-deploy-to-google-cloud-from-github-actions)
- [265: How do you reduce cost for a high-traffic Lambda API?](#265-how-do-you-reduce-cost-for-a-high-traffic-lambda-api)
- [266: How do you estimate Lambda cost?](#266-how-do-you-estimate-lambda-cost)
- [267: Why can CloudWatch Logs cost more than Lambda?](#267-why-can-cloudwatch-logs-cost-more-than-lambda)
- [268: What is the CloudWatch Logs Infrequent Access class?](#268-what-is-the-cloudwatch-logs-infrequent-access-class)
- [269: How do you ship Lambda logs to a third-party tool?](#269-how-do-you-ship-lambda-logs-to-a-third-party-tool)
- [270: What is the Lambda Telemetry API?](#270-what-is-the-lambda-telemetry-api)
- [271: How do you debug a Lambda function that works locally but fails in AWS?](#271-how-do-you-debug-a-lambda-function-that-works-locally-but-fails-in-aws)
- [272: How do you debug "Task timed out" errors?](#272-how-do-you-debug-task-timed-out-errors)
- [273: How do you add timeouts to AWS SDK and fetch calls in Lambda?](#273-how-do-you-add-timeouts-to-aws-sdk-and-fetch-calls-in-lambda)
- [274: How do you stop work before Lambda times out?](#274-how-do-you-stop-work-before-lambda-times-out)
- [275: How do you handle VPC Lambda access to AWS services without NAT costs?](#275-how-do-you-handle-vpc-lambda-access-to-aws-services-without-nat-costs)
- [276: How do you organize a serverless monorepo?](#276-how-do-you-organize-a-serverless-monorepo)
- [277: What is Middy?](#277-what-is-middy)
- [278: How do you validate input events in Lambda?](#278-how-do-you-validate-input-events-in-lambda)
- [279: How do you handle errors consistently in serverless HTTP APIs?](#279-how-do-you-handle-errors-consistently-in-serverless-http-apis)
- [280: How do you version a serverless API?](#280-how-do-you-version-a-serverless-api)
- [281: How do you handle database migrations in a serverless pipeline?](#281-how-do-you-handle-database-migrations-in-a-serverless-pipeline)
- [282: What is a CloudFormation custom resource?](#282-what-is-a-cloudformation-custom-resource)
- [283: How do you avoid stuck CloudFormation stacks with custom resources?](#283-how-do-you-avoid-stuck-cloudformation-stacks-with-custom-resources)
- [284: How do you safely update a DynamoDB table in CloudFormation?](#284-how-do-you-safely-update-a-dynamodb-table-in-cloudformation)
- [285: How do you protect production data in serverless stacks?](#285-how-do-you-protect-production-data-in-serverless-stacks)
- [286: Why separate stateful and stateless resources into different stacks?](#286-why-separate-stateful-and-stateless-resources-into-different-stacks)
- [287: How do you handle CloudFormation stack rollback failures?](#287-how-do-you-handle-cloudformation-stack-rollback-failures)
- [288: How do you speed up serverless deployments?](#288-how-do-you-speed-up-serverless-deployments)
- [289: How do you manage multiple Lambda regions?](#289-how-do-you-manage-multiple-lambda-regions)
- [290: How do you handle time zones and cron in serverless schedules?](#290-how-do-you-handle-time-zones-and-cron-in-serverless-schedules)
- [291: What is EventBridge Scheduler and how is it different from scheduled rules?](#291-what-is-eventbridge-scheduler-and-how-is-it-different-from-scheduled-rules)
- [292: How do you build a fan-out pattern serverlessly?](#292-how-do-you-build-a-fan-out-pattern-serverlessly)
- [293: What is Step Functions Distributed Map?](#293-what-is-step-functions-distributed-map)
- [294: How do you secure the CI/CD role that deploys serverless stacks?](#294-how-do-you-secure-the-cicd-role-that-deploys-serverless-stacks)
- [295: What is a CloudFormation service role?](#295-what-is-a-cloudformation-service-role)
- [296: How do you scan serverless IaC for security issues?](#296-how-do-you-scan-serverless-iac-for-security-issues)
- [297: How do you scan Lambda dependencies for vulnerabilities?](#297-how-do-you-scan-lambda-dependencies-for-vulnerabilities)
- [298: What is Amazon Inspector for Lambda?](#298-what-is-amazon-inspector-for-lambda)
- [299: How do you apply runtime upgrades across many functions?](#299-how-do-you-apply-runtime-upgrades-across-many-functions)
- [300: How do you find which functions still use a deprecated runtime?](#300-how-do-you-find-which-functions-still-use-a-deprecated-runtime)

### Advanced Questions (301-450)

- [301: How does Lambda run your code under the hood?](#301-how-does-lambda-run-your-code-under-the-hood)
- [302: What is the Lambda Runtime API?](#302-what-is-the-lambda-runtime-api)
- [303: How does Lambda decide to reuse or create execution environments?](#303-how-does-lambda-decide-to-reuse-or-create-execution-environments)
- [304: Why do cold starts often cluster after deploys?](#304-why-do-cold-starts-often-cluster-after-deploys)
- [305: How does provisioned concurrency interact with aliases and deployments?](#305-how-does-provisioned-concurrency-interact-with-aliases-and-deployments)
- [306: How do you profile and optimize the INIT phase of a Node.js Lambda?](#306-how-do-you-profile-and-optimize-the-init-phase-of-a-nodejs-lambda)
- [307: How do you lazy-load a heavy module in a Lambda?](#307-how-do-you-lazy-load-a-heavy-module-in-a-lambda)
- [308: What is the trade-off between init-time and handler-time work now that INIT is billed?](#308-what-is-the-trade-off-between-init-time-and-handler-time-work-now-that-init-is-billed)
- [309: How does memory size affect cold start time?](#309-how-does-memory-size-affect-cold-start-time)
- [310: What is Lambda Managed Instances?](#310-what-is-lambda-managed-instances)
- [311: How does multi-concurrency in Lambda Managed Instances change how you write Node.js handlers?](#311-how-does-multi-concurrency-in-lambda-managed-instances-change-how-you-write-nodejs-handlers)
- [312: What are Lambda durable functions?](#312-what-are-lambda-durable-functions)
- [313: When would you pick Step Functions over durable functions or the reverse?](#313-when-would-you-pick-step-functions-over-durable-functions-or-the-reverse)
- [314: How would you design a serverless platform for 100 development teams?](#314-how-would-you-design-a-serverless-platform-for-100-development-teams)
- [315: How do you build reusable CDK constructs for serverless best practices?](#315-how-do-you-build-reusable-cdk-constructs-for-serverless-best-practices)
- [316: What is cdk-nag?](#316-what-is-cdk-nag)
- [317: How do you enforce organization-wide guardrails for serverless?](#317-how-do-you-enforce-organization-wide-guardrails-for-serverless)
- [318: How do you prevent public Lambda function URLs across an organization?](#318-how-do-you-prevent-public-lambda-function-urls-across-an-organization)
- [319: What are permission boundaries and why use them for Lambda roles?](#319-what-are-permission-boundaries-and-why-use-them-for-lambda-roles)
- [320: How do you design IAM for a multi-tenant serverless SaaS?](#320-how-do-you-design-iam-for-a-multi-tenant-serverless-saas)
- [321: How do you implement tenant isolation with session tags in Node.js?](#321-how-do-you-implement-tenant-isolation-with-session-tags-in-nodejs)
- [322: How do you handle noisy neighbors in a multi-tenant serverless system?](#322-how-do-you-handle-noisy-neighbors-in-a-multi-tenant-serverless-system)
- [323: How do you make a serverless app resilient to a regional outage?](#323-how-do-you-make-a-serverless-app-resilient-to-a-regional-outage)
- [324: What are the challenges of active-active serverless with DynamoDB global tables?](#324-what-are-the-challenges-of-active-active-serverless-with-dynamodb-global-tables)
- [325: How do you test regional failover for a serverless application?](#325-how-do-you-test-regional-failover-for-a-serverless-application)
- [326: How do you inject faults into Lambda for chaos testing?](#326-how-do-you-inject-faults-into-lambda-for-chaos-testing)
- [327: How do you design for downstream failures in serverless systems?](#327-how-do-you-design-for-downstream-failures-in-serverless-systems)
- [328: How do you implement a circuit breaker in Lambda, given environments are short-lived?](#328-how-do-you-implement-a-circuit-breaker-in-lambda-given-environments-are-short-lived)
- [329: How do you handle backpressure in event-driven serverless pipelines?](#329-how-do-you-handle-backpressure-in-event-driven-serverless-pipelines)
- [330: Why is "Lambda calling Lambda synchronously" an anti-pattern?](#330-why-is-lambda-calling-lambda-synchronously-an-anti-pattern)
- [331: How do you choose between SQS, SNS, EventBridge and Kinesis for a workload?](#331-how-do-you-choose-between-sqs-sns-eventbridge-and-kinesis-for-a-workload)
- [332: How does Lambda poll SQS, and how does it scale?](#332-how-does-lambda-poll-sqs-and-how-does-it-scale)
- [333: How do FIFO queues affect Lambda concurrency and ordering?](#333-how-do-fifo-queues-affect-lambda-concurrency-and-ordering)
- [334: What is provisioned mode for SQS and Kafka event source mappings?](#334-what-is-provisioned-mode-for-sqs-and-kafka-event-source-mappings)
- [335: How do you process Kafka events with Lambda?](#335-how-do-you-process-kafka-events-with-lambda)
- [336: How do you use event filtering on event source mappings?](#336-how-do-you-use-event-filtering-on-event-source-mappings)
- [337: How do you design an exactly-once effect on top of at-least-once delivery?](#337-how-do-you-design-an-exactly-once-effect-on-top-of-at-least-once-delivery)
- [338: How do you write a conditional put for idempotency in DynamoDB?](#338-how-do-you-write-a-conditional-put-for-idempotency-in-dynamodb)
- [339: What are the pitfalls of idempotency with partial failures?](#339-what-are-the-pitfalls-of-idempotency-with-partial-failures)
- [340: How do you handle poison messages in a high-volume queue?](#340-how-do-you-handle-poison-messages-in-a-high-volume-queue)
- [341: How do you design observability for a large event-driven serverless system?](#341-how-do-you-design-observability-for-a-large-event-driven-serverless-system)
- [342: How do you measure end-to-end latency across async serverless hops?](#342-how-do-you-measure-end-to-end-latency-across-async-serverless-hops)
- [343: How do you keep telemetry from slowing down Lambda functions?](#343-how-do-you-keep-telemetry-from-slowing-down-lambda-functions)
- [344: How does a Lambda extension flush telemetry after the response?](#344-how-does-a-lambda-extension-flush-telemetry-after-the-response)
- [345: What are the costs and risks of Lambda extensions?](#345-what-are-the-costs-and-risks-of-lambda-extensions)
- [346: How do you instrument Lambda with OpenTelemetry without layers?](#346-how-do-you-instrument-lambda-with-opentelemetry-without-layers)
- [347: How do you get trace context from API Gateway into a Lambda with OpenTelemetry?](#347-how-do-you-get-trace-context-from-api-gateway-into-a-lambda-with-opentelemetry)
- [348: How do you build SLOs for a serverless API?](#348-how-do-you-build-slos-for-a-serverless-api)
- [349: How do you trace and debug cold-start latency spikes in production?](#349-how-do-you-trace-and-debug-cold-start-latency-spikes-in-production)
- [350: How do you handle Node.js runtime upgrade risks at scale (for example, 22 to 24)?](#350-how-do-you-handle-nodejs-runtime-upgrade-risks-at-scale-for-example-22-to-24)
- [351: How would you migrate hundreds of callback-style handlers for Node.js 24?](#351-how-would-you-migrate-hundreds-of-callback-style-handlers-for-nodejs-24)
- [352: How do you design a CI/CD pipeline for many serverless services in a monorepo?](#352-how-do-you-design-a-cicd-pipeline-for-many-serverless-services-in-a-monorepo)
- [353: How do you do progressive delivery for event-driven Lambdas that aren't behind HTTP?](#353-how-do-you-do-progressive-delivery-for-event-driven-lambdas-that-arent-behind-http)
- [354: What are the limits of weighted alias canaries for Lambda?](#354-what-are-the-limits-of-weighted-alias-canaries-for-lambda)
- [355: How do you alarm on the canary version specifically during a Lambda traffic shift?](#355-how-do-you-alarm-on-the-canary-version-specifically-during-a-lambda-traffic-shift)
- [356: How do you design zero-downtime deploys for WebSocket APIs on API Gateway?](#356-how-do-you-design-zero-downtime-deploys-for-websocket-apis-on-api-gateway)
- [357: How do you manage database schema changes for serverless apps on DynamoDB?](#357-how-do-you-manage-database-schema-changes-for-serverless-apps-on-dynamodb)
- [358: How do you run a large DynamoDB backfill safely?](#358-how-do-you-run-a-large-dynamodb-backfill-safely)
- [359: How do you protect against a runaway Lambda bill?](#359-how-do-you-protect-against-a-runaway-lambda-bill)
- [360: How do you implement a kill switch for a misbehaving function?](#360-how-do-you-implement-a-kill-switch-for-a-misbehaving-function)
- [361: How do you analyze Lambda costs per feature or tenant?](#361-how-do-you-analyze-lambda-costs-per-feature-or-tenant)
- [362: When is it cheaper to move a Lambda workload to containers?](#362-when-is-it-cheaper-to-move-a-lambda-workload-to-containers)
- [363: How do you handle Node.js memory leaks in Lambda?](#363-how-do-you-handle-nodejs-memory-leaks-in-lambda)
- [364: How do you handle unhandled promise rejections in Lambda?](#364-how-do-you-handle-unhandled-promise-rejections-in-lambda)
- [365: What happens to in-flight requests when Lambda's runtime crashes?](#365-what-happens-to-in-flight-requests-when-lambdas-runtime-crashes)
- [366: How do you design secrets rotation without breaking running Lambdas?](#366-how-do-you-design-secrets-rotation-without-breaking-running-lambdas)
- [367: How do you retry once on credential errors after rotation?](#367-how-do-you-retry-once-on-credential-errors-after-rotation)
- [368: How do you secure the software supply chain for Lambda deployments?](#368-how-do-you-secure-the-software-supply-chain-for-lambda-deployments)
- [369: How do you prevent people from editing Lambda code in the console in production?](#369-how-do-you-prevent-people-from-editing-lambda-code-in-the-console-in-production)
- [370: How do you design least-privilege IAM automatically from real usage?](#370-how-do-you-design-least-privilege-iam-automatically-from-real-usage)
- [371: What are common IAM mistakes in serverless apps?](#371-what-are-common-iam-mistakes-in-serverless-apps)
- [372: How do you secure an S3 bucket used by serverless uploads?](#372-how-do-you-secure-an-s3-bucket-used-by-serverless-uploads)
- [373: How do you limit upload size with presigned POST in Node.js?](#373-how-do-you-limit-upload-size-with-presigned-post-in-nodejs)
- [374: How do you protect serverless APIs from denial-of-wallet attacks?](#374-how-do-you-protect-serverless-apis-from-denial-of-wallet-attacks)
- [375: How do you handle GDPR and data residency in serverless apps?](#375-how-do-you-handle-gdpr-and-data-residency-in-serverless-apps)
- [376: How do you redact sensitive data from Lambda logs?](#376-how-do-you-redact-sensitive-data-from-lambda-logs)
- [377: How do you design a serverless API for very low latency?](#377-how-do-you-design-a-serverless-api-for-very-low-latency)
- [378: How do you reuse HTTP connections in Node.js Lambdas?](#378-how-do-you-reuse-http-connections-in-nodejs-lambdas)
- [379: How do you cache data across invocations in Lambda?](#379-how-do-you-cache-data-across-invocations-in-lambda)
- [380: How do you build a simple TTL cache for Lambda globals?](#380-how-do-you-build-a-simple-ttl-cache-for-lambda-globals)
- [381: How do you design serverless file processing for large files?](#381-how-do-you-design-serverless-file-processing-for-large-files)
- [382: How do you stream a large S3 object through a Lambda without loading it all?](#382-how-do-you-stream-a-large-s3-object-through-a-lambda-without-loading-it-all)
- [383: How do you handle ordering and deduplication for S3 event notifications?](#383-how-do-you-handle-ordering-and-deduplication-for-s3-event-notifications)
- [384: How do you build a serverless CI/CD pipeline with AWS-native tools?](#384-how-do-you-build-a-serverless-cicd-pipeline-with-aws-native-tools)
- [385: How do you handle cross-account deployments for serverless stacks?](#385-how-do-you-handle-cross-account-deployments-for-serverless-stacks)
- [386: What is sam pipeline init?](#386-what-is-sam-pipeline-init)
- [387: How do you manage Serverless Framework v4 licensing in large companies?](#387-how-do-you-manage-serverless-framework-v4-licensing-in-large-companies)
- [388: How would you migrate from Serverless Framework v3 to v4 or to SAM?](#388-how-would-you-migrate-from-serverless-framework-v3-to-v4-or-to-sam)
- [389: How do you move resources between CloudFormation stacks without recreating them?](#389-how-do-you-move-resources-between-cloudformation-stacks-without-recreating-them)
- [390: How do you deal with CloudFormation's slow deploys for large serverless apps?](#390-how-do-you-deal-with-cloudformations-slow-deploys-for-large-serverless-apps)
- [391: How does SST v3 differ from CloudFormation-based tools?](#391-how-does-sst-v3-differ-from-cloudformation-based-tools)
- [392: How do you structure environments and stages with SST?](#392-how-do-you-structure-environments-and-stages-with-sst)
- [393: How do you design serverless apps across clouds (AWS and Google Cloud)?](#393-how-do-you-design-serverless-apps-across-clouds-aws-and-google-cloud)
- [394: How do you write a handler that runs on both Lambda and Cloud Run functions?](#394-how-do-you-write-a-handler-that-runs-on-both-lambda-and-cloud-run-functions)
- [395: How do Cloud Run functions' concurrency settings affect Node.js design?](#395-how-do-cloud-run-functions-concurrency-settings-affect-nodejs-design)
- [396: How do you design IAM for Google Cloud functions at scale?](#396-how-do-you-design-iam-for-google-cloud-functions-at-scale)
- [397: How do you restrict who can invoke a Cloud Run function?](#397-how-do-you-restrict-who-can-invoke-a-cloud-run-function)
- [398: How do you call an authenticated Cloud Run function from another service in Node.js?](#398-how-do-you-call-an-authenticated-cloud-run-function-from-another-service-in-nodejs)
- [399: How do you monitor cold starts on Cloud Run functions?](#399-how-do-you-monitor-cold-starts-on-cloud-run-functions)
- [400: How do you handle retries and DLQs for event-driven Cloud Run functions?](#400-how-do-you-handle-retries-and-dlqs-for-event-driven-cloud-run-functions)
- [401: How do you design a serverless data pipeline with backfill and replay?](#401-how-do-you-design-a-serverless-data-pipeline-with-backfill-and-replay)
- [402: How do you use EventBridge archive and replay safely?](#402-how-do-you-use-eventbridge-archive-and-replay-safely)
- [403: How do you handle long-polling or WebSockets with serverless?](#403-how-do-you-handle-long-polling-or-websockets-with-serverless)
- [404: How do you send messages to WebSocket clients from Node.js on API Gateway?](#404-how-do-you-send-messages-to-websocket-clients-from-nodejs-on-api-gateway)
- [405: How do you design rate-limited calls to a third-party API from Lambda?](#405-how-do-you-design-rate-limited-calls-to-a-third-party-api-from-lambda)
- [406: How do you implement a distributed rate limiter with DynamoDB?](#406-how-do-you-implement-a-distributed-rate-limiter-with-dynamodb)
- [407: How do you deal with hot partitions in DynamoDB-backed serverless systems?](#407-how-do-you-deal-with-hot-partitions-in-dynamodb-backed-serverless-systems)
- [408: How do you test IAM policies before deploying?](#408-how-do-you-test-iam-policies-before-deploying)
- [409: How do you design serverless apps for testability at the integration level?](#409-how-do-you-design-serverless-apps-for-testability-at-the-integration-level)
- [410: How do you test asynchronous flows end to end?](#410-how-do-you-test-asynchronous-flows-end-to-end)
- [411: How do you contract-test event-driven serverless services?](#411-how-do-you-contract-test-event-driven-serverless-services)
- [412: How do you design for Lambda account limits at scale?](#412-how-do-you-design-for-lambda-account-limits-at-scale)
- [413: How do you set up alerting on service quotas?](#413-how-do-you-set-up-alerting-on-service-quotas)
- [414: How do you troubleshoot intermittent throttling in a busy account?](#414-how-do-you-troubleshoot-intermittent-throttling-in-a-busy-account)
- [415: How do you design an API that serves both bursty and steady traffic serverlessly?](#415-how-do-you-design-an-api-that-serves-both-bursty-and-steady-traffic-serverlessly)
- [416: How do you warm a new Lambda version before shifting traffic?](#416-how-do-you-warm-a-new-lambda-version-before-shifting-traffic)
- [417: How do you handle a bad deploy where traffic shifting finished before the problem appeared?](#417-how-do-you-handle-a-bad-deploy-where-traffic-shifting-finished-before-the-problem-appeared)
- [418: How do you design feature flags for serverless functions?](#418-how-do-you-design-feature-flags-for-serverless-functions)
- [419: How do you run scheduled jobs reliably across regions without duplicates?](#419-how-do-you-run-scheduled-jobs-reliably-across-regions-without-duplicates)
- [420: How do you handle time drift and duplicate invocations of scheduled Lambdas?](#420-how-do-you-handle-time-drift-and-duplicate-invocations-of-scheduled-lambdas)
- [421: How do you observe and debug Step Functions-based workflows at scale?](#421-how-do-you-observe-and-debug-step-functions-based-workflows-at-scale)
- [422: What is Step Functions redrive?](#422-what-is-step-functions-redrive)
- [423: How do you version and deploy Step Functions state machines safely?](#423-how-do-you-version-and-deploy-step-functions-state-machines-safely)
- [424: How do you design serverless apps for observability-driven debugging without SSH?](#424-how-do-you-design-serverless-apps-for-observability-driven-debugging-without-ssh)
- [425: How do you change log levels in Lambda without redeploying?](#425-how-do-you-change-log-levels-in-lambda-without-redeploying)
- [426: How do you sample debug logs in production with Powertools?](#426-how-do-you-sample-debug-logs-in-production-with-powertools)
- [427: How do you trace business transactions across Lambda, Step Functions and third parties?](#427-how-do-you-trace-business-transactions-across-lambda-step-functions-and-third-parties)
- [428: How do you handle PII in event payloads that flow through many services?](#428-how-do-you-handle-pii-in-event-payloads-that-flow-through-many-services)
- [429: What is the claim check pattern?](#429-what-is-the-claim-check-pattern)
- [430: How do you design a serverless system to meet a 99.99% availability target?](#430-how-do-you-design-a-serverless-system-to-meet-a-9999-availability-target)
- [431: How do you assess the availability of a chain of managed services?](#431-how-do-you-assess-the-availability-of-a-chain-of-managed-services)
- [432: How do you handle a full outage of a managed service you depend on (like a regional SQS issue)?](#432-how-do-you-handle-a-full-outage-of-a-managed-service-you-depend-on-like-a-regional-sqs-issue)
- [433: How do you plan capacity for serverless systems if "it scales automatically"?](#433-how-do-you-plan-capacity-for-serverless-systems-if-it-scales-automatically)
- [434: How do you load test a serverless API safely?](#434-how-do-you-load-test-a-serverless-api-safely)
- [435: How do you run Artillery from Lambda for load testing?](#435-how-do-you-run-artillery-from-lambda-for-load-testing)
- [436: How do you design a serverless backend for a mobile app with offline sync?](#436-how-do-you-design-a-serverless-backend-for-a-mobile-app-with-offline-sync)
- [437: What are common serverless anti-patterns?](#437-what-are-common-serverless-anti-patterns)
- [438: How do you decide between many small functions and a few larger ones?](#438-how-do-you-decide-between-many-small-functions-and-a-few-larger-ones)
- [439: How do you migrate a monolithic Express app to Lambda step by step?](#439-how-do-you-migrate-a-monolithic-express-app-to-lambda-step-by-step)
- [440: What statefulness problems show up when moving a Node.js server to Lambda?](#440-what-statefulness-problems-show-up-when-moving-a-nodejs-server-to-lambda)
- [441: How do you handle background work that Express apps did with setTimeout or queues in memory?](#441-how-do-you-handle-background-work-that-express-apps-did-with-settimeout-or-queues-in-memory)
- [442: How do you run Next.js on serverless infrastructure?](#442-how-do-you-run-nextjs-on-serverless-infrastructure)
- [443: What is OpenNext?](#443-what-is-opennext)
- [444: How do you handle secrets and config for front-end and back-end in one serverless repo?](#444-how-do-you-handle-secrets-and-config-for-front-end-and-back-end-in-one-serverless-repo)
- [445: How do you evaluate a serverless architecture in a design review?](#445-how-do-you-evaluate-a-serverless-architecture-in-a-design-review)
- [446: How do you keep a serverless system maintainable as it grows to hundreds of functions?](#446-how-do-you-keep-a-serverless-system-maintainable-as-it-grows-to-hundreds-of-functions)
- [447: How do you find and remove unused Lambda functions?](#447-how-do-you-find-and-remove-unused-lambda-functions)
- [448: How do you prepare for a serverless incident on-call?](#448-how-do-you-prepare-for-a-serverless-incident-on-call)
- [449: What are the most important serverless trends to watch in 2026?](#449-what-are-the-most-important-serverless-trends-to-watch-in-2026)
- [450: Describe how you would take a Node.js serverless API from prototype to production.](#450-describe-how-you-would-take-a-nodejs-serverless-api-from-prototype-to-production)

---

# Easy Questions (1-150)

## 1: What does serverless mean?

Serverless means you run code or use services without managing servers yourself. The cloud provider handles provisioning, scaling, patching and availability. You pay for what you use, often per request and per millisecond of compute, and it can scale down to zero when idle. There are still servers, you just don't see or manage them.

## 2: What is Function as a Service (FaaS)?

FaaS is a type of serverless compute where you upload small functions and the platform runs them in response to events, like HTTP requests, queue messages or file uploads. AWS Lambda, Google Cloud Run functions and Azure Functions are FaaS products.

## 3: What is AWS Lambda?

AWS Lambda is Amazon's FaaS service. You upload a function (as a zip file or container image), choose a runtime like Node.js 24, and connect it to event sources. Lambda runs it on demand, scales automatically, and bills per request and per millisecond of duration based on memory size.

## 4: What does a basic Node.js Lambda handler look like?

```js
// index.mjs
export const handler = async (event, context) => {
  return {
    statusCode: 200,
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ message: "hello", requestId: context.awsRequestId }),
  };
};
```

The handler gets the event and a context object and returns a promise. This response shape works with API Gateway and function URLs.

## 5: Can you still use callback-style handlers in Lambda?

Not on the newest runtime. In the Node.js 24 runtime (`nodejs24.x`), AWS removed support for handlers that take a `callback` third argument, and the old `context.succeed`, `context.fail` and `context.done` methods. Use `async` handlers that return a value or throw. Older runtimes like `nodejs22.x` still accept callbacks, but new code should use `async`.

## 6: Which Node.js runtimes does Lambda support in late 2026?

The managed runtimes are `nodejs22.x` and `nodejs24.x`, with Node.js 20 deprecated in 2026. AWS deprecates runtimes when the Node.js version reaches end of life, so plan upgrades every year or two. You can also bring any Node.js version in a container image or custom runtime.

## 7: What are Google Cloud Run functions?

It's Google Cloud's FaaS product, previously called Cloud Functions. In 2024 Google merged it into Cloud Run: functions are now built and run as Cloud Run services, so you get Cloud Run features like concurrency, traffic splitting and longer timeouts. The old "1st gen" Cloud Functions are legacy.

## 8: What does a basic Node.js function for Cloud Run functions look like?

```js
// index.js
import functions from "@google-cloud/functions-framework";

functions.http("hello", (req, res) => {
  res.json({ message: `Hello ${req.query.name ?? "world"}` });
});
```

The Functions Framework turns your function into an HTTP server. You deploy it with `gcloud` and the target name `hello`.

## 9: How do you deploy a Cloud Run function with gcloud?

```bash
gcloud run deploy hello \
  --source . \
  --function hello \
  --base-image nodejs22 \
  --region europe-west1 \
  --allow-unauthenticated
```

`gcloud functions deploy hello --gen2 --runtime=nodejs22 --trigger-http` still works too and creates the same kind of function.

## 10: What is the Serverless Framework?

The Serverless Framework is a CLI tool for building and deploying serverless apps, mainly on AWS. You describe functions, events and resources in `serverless.yml`, and it creates a CloudFormation stack for you. Version 4 is the current major version.

## 11: What changed in Serverless Framework v4?

v4 changed the license: it's free for individuals and organizations under $2 million in yearly revenue, and larger companies need a paid subscription. It requires logging in or a license key. It also added built-in TypeScript and esbuild support, a dev mode for live testing and other features. v3 and earlier stay open source but don't get updates.

## 12: What is AWS SAM?

The AWS Serverless Application Model is an open-source framework from AWS. You write a `template.yaml` with short resource types like `AWS::Serverless::Function`, and SAM turns it into CloudFormation. The SAM CLI builds, tests locally and deploys. It's free and maintained by AWS.

## 13: What does a minimal SAM template look like?

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31

Resources:
  HelloFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: nodejs24.x
      Handler: index.handler
      CodeUri: src/
      MemorySize: 512
      Timeout: 10
      Events:
        Api:
          Type: HttpApi
          Properties:
            Path: /hello
            Method: get
```

## 14: What does a minimal serverless.yml look like?

```yaml
service: hello-api
frameworkVersion: "4"

provider:
  name: aws
  runtime: nodejs24.x
  region: eu-west-1

functions:
  hello:
    handler: src/handler.hello
    events:
      - httpApi:
          path: /hello
          method: get
```

`serverless deploy` creates the Lambda, an HTTP API and IAM role.

## 15: What are the main SAM CLI commands?

- `sam init`: create a project from a template.
- `sam build`: build functions and dependencies.
- `sam local invoke` / `sam local start-api`: run locally in Docker.
- `sam deploy --guided`: first deploy with prompts; saves settings to `samconfig.toml`.
- `sam sync --watch`: fast sync of changes to a dev stack.
- `sam logs`: view CloudWatch logs.
- `sam delete`: remove the stack.

## 16: What are the main Serverless Framework commands?

- `serverless deploy` (or `sls deploy`): deploy the whole service.
- `serverless deploy function -f hello`: update only one function's code.
- `serverless invoke -f hello`: call a deployed function.
- `serverless invoke local -f hello`: run locally.
- `serverless logs -f hello --tail`: stream logs.
- `serverless remove`: delete the stack.
- `serverless dev`: live dev mode in v4.

## 17: What is AWS CloudFormation's role in serverless deploys?

Both SAM and the Serverless Framework generate CloudFormation templates. CloudFormation creates, updates and deletes all resources as one stack, in the right order, and rolls back if something fails. That's why deploys are repeatable and can be torn down cleanly.

## 18: What is a cold start?

A cold start happens when there's no warm execution environment ready, so the platform must create one: start a micro VM, download the code, start the runtime and run your init code (imports, setup) before handling the request. It adds latency to that request, from about 100 ms to over a second for Node.js.

## 19: What is a warm start?

A warm start reuses an existing execution environment from a previous invocation. Init code doesn't run again, so the request starts right away. Lambda keeps environments around for some time after use, but it doesn't promise how long.

## 20: What makes Node.js cold starts slower?

Large deployment packages, many modules to load at startup (big SDKs, ORMs), heavy init work like creating many clients or reading big config, low memory (which also means less CPU), VPC setup in the past (much better now), and connecting to databases during init.

## 21: How can you reduce cold starts for Node.js functions?

- Bundle and minify with esbuild to load fewer files.
- Import only what you need, like single AWS SDK v3 clients.
- Do less work at init; lazy-load rarely used modules.
- Increase memory to get more CPU.
- Use provisioned concurrency for latency-sensitive endpoints.
- Avoid huge dependencies.

## 22: What is provisioned concurrency?

Provisioned concurrency keeps a set number of Lambda environments initialized and ready, so requests up to that number never hit a cold start. You pay for it while it's configured, even without traffic. It's set on a function version or alias.

## 23: What is the INIT phase in Lambda?

INIT is the first phase of an environment's life: Lambda starts extensions, starts the runtime and runs your code outside the handler (top-level imports and setup). It has a 10-second limit for on-demand functions. Since August 2025, AWS bills the INIT phase for all functions, so slow init costs money too.

## 24: Why put SDK clients outside the handler?

Code outside the handler runs once per environment, during INIT. Clients created there are reused across warm invocations, which saves time and keeps connections open.

```js
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
const ddb = new DynamoDBClient({}); // created once

export const handler = async (event) => {
  // reuse ddb here
};
```

## 25: What is the AWS SDK for JavaScript v3?

It's the current, modular AWS SDK. Each service is its own package, like `@aws-sdk/client-s3`, so you only bundle what you use. The Node.js Lambda runtimes include SDK v3; SDK v2 is end of life and not included in newer runtimes.

## 26: How do you call S3 with the SDK v3?

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({});

export const handler = async (event) => {
  await s3.send(
    new PutObjectCommand({
      Bucket: process.env.BUCKET_NAME,
      Key: `uploads/${Date.now()}.json`,
      Body: JSON.stringify(event),
      ContentType: "application/json",
    }),
  );
  return { ok: true };
};
```

## 27: What is an event source?

An event source is something that triggers a function: API Gateway, function URLs, S3, SQS, SNS, EventBridge, DynamoDB Streams, Kinesis, schedules and more. Each passes a different event shape to your handler.

## 28: What is API Gateway?

Amazon API Gateway is a managed service that puts HTTP endpoints in front of Lambda and other backends. It has REST APIs (more features, like usage plans and request validation) and HTTP APIs (simpler, cheaper, faster). It also supports WebSocket APIs.

## 29: What is a Lambda function URL?

A function URL is a built-in HTTPS endpoint for one Lambda function, with no API Gateway needed. It supports IAM auth or no auth, CORS and response streaming. It's good for simple endpoints, webhooks and as a CloudFront origin.

## 30: What is the difference between synchronous and asynchronous Lambda invocation?

Synchronous (RequestResponse): the caller waits for the result, like API Gateway calls. Asynchronous (Event): Lambda queues the event, returns right away, and retries on failure (twice by default), like S3 and EventBridge triggers. Poll-based sources like SQS are handled by event source mappings.

## 31: What is an event source mapping?

It's a Lambda resource that polls a stream or queue (SQS, Kinesis, DynamoDB Streams, Kafka, Amazon MQ) and invokes your function with batches of records. You configure batch size, batching window, filters and error handling on it.

## 32: How does Lambda pricing work?

You pay per request and per GB-second of duration (memory size × time), rounded to the millisecond, plus the INIT phase. Arm64 (Graviton) is cheaper than x86_64 per GB-second. There's a monthly free tier. Provisioned concurrency, ephemeral storage above 512 MB and data transfer cost extra.

## 33: How does memory size affect a Lambda function?

You pick memory from 128 MB to 10,240 MB, and CPU scales with it (one full vCPU at about 1,769 MB, up to 6 vCPUs at max). More memory often makes functions faster, so it can cost the same or less. Tools like AWS Lambda Power Tuning find the best setting.

## 34: What is the maximum timeout for a Lambda function?

15 minutes (900 seconds). API Gateway has its own integration timeout (29 seconds by default for REST and HTTP APIs, which can be raised for REST APIs). For longer work, use Step Functions, ECS tasks or split the work into smaller steps.

## 35: What is the Lambda deployment package size limit?

A zip upload is limited to 50 MB zipped when uploaded directly (bigger zips go through S3), and 250 MB unzipped including layers. Container images can be up to 10 GB. Smaller packages deploy faster and start faster.

## 36: What is a Lambda layer?

A layer is a zip archive with libraries, a custom runtime or other files that you attach to functions. It's extracted to `/opt`. For Node.js, modules in `/opt/nodejs/node_modules` can be imported. A function can use up to 5 layers, within the 250 MB unzipped limit.

## 37: What is a Lambda container image?

Instead of a zip, you package your function as a container image (up to 10 GB) based on AWS base images or your own with the Runtime Interface Client. It's pushed to Amazon ECR. It helps with big dependencies and teams already using Docker workflows.

## 38: What is the /tmp directory in Lambda?

`/tmp` is local disk space in the execution environment, 512 MB by default and configurable up to 10 GB. It persists across warm invocations of the same environment but not across environments, so use it only as a cache or scratch space.

## 39: What are environment variables in Lambda?

Key-value settings available as `process.env` in your function. Total size is limited to 4 KB. They're encrypted at rest with KMS. Don't store secrets in plain env vars if you can avoid it; use Secrets Manager or Parameter Store instead.

## 40: What is a Lambda execution role?

The execution role is the IAM role Lambda assumes when running your function. Its policies decide which AWS services the function can call. It needs at least permission to write logs to CloudWatch. Each function should have only the permissions it needs.

## 41: What is a resource-based policy on a Lambda function?

It controls who can invoke the function, like allowing API Gateway, S3 or another account to call it. SAM and the Serverless Framework add these permissions automatically for configured events.

## 42: What is the principle of least privilege in serverless?

Give each function only the IAM actions and resources it needs, like `dynamodb:PutItem` on one table, not `dynamodb:*` on `*`. Functions are small, so it's easier to give them tight roles than a big shared role.

## 43: How do you give a SAM function permission to a DynamoDB table?

Use a SAM policy template:

```yaml
OrdersFunction:
  Type: AWS::Serverless::Function
  Properties:
    Handler: orders.handler
    Runtime: nodejs24.x
    Policies:
      - DynamoDBCrudPolicy:
          TableName: !Ref OrdersTable
```

Policy templates like `DynamoDBReadPolicy`, `S3ReadPolicy` and `SQSSendMessagePolicy` create scoped policies for you.

## 44: How do you give a Serverless Framework function IAM permissions?

```yaml
provider:
  name: aws
  iam:
    role:
      statements:
        - Effect: Allow
          Action:
            - dynamodb:GetItem
            - dynamodb:PutItem
          Resource: !GetAtt OrdersTable.Arn
```

This adds the statements to the service's shared role. For per-function roles, define separate roles or use a plugin.

## 45: What is CloudWatch Logs used for with Lambda?

Everything a Lambda function writes to stdout or stderr (like `console.log`) goes to CloudWatch Logs, in a log group named `/aws/lambda/<function-name>` by default. Lambda also writes `START`, `END` and `REPORT` lines with duration, billed duration, memory used and init duration.

## 46: What is the REPORT line in Lambda logs?

After each invocation Lambda logs a line like:

```
REPORT RequestId: 1a2b... Duration: 120.45 ms Billed Duration: 121 ms Memory Size: 512 MB Max Memory Used: 98 MB Init Duration: 310.22 ms
```

`Init Duration` appears only on cold starts. It's a quick way to see cold starts and memory use.

## 47: What built-in metrics does Lambda send to CloudWatch?

Invocations, Errors, Throttles, Duration, ConcurrentExecutions, plus metrics like IteratorAge for streams, DeadLetterErrors, AsyncEventAge and others. They're free and a good start for dashboards and alarms.

## 48: What is a throttle in Lambda?

A throttle happens when a function can't start because it hit a concurrency limit (account limit or reserved concurrency). Synchronous callers get a 429 error; async events and queue messages are retried later. The `Throttles` metric shows it.

## 49: What is concurrency in Lambda?

Concurrency is the number of requests being handled at the same time. Each environment handles one request at a time, so 100 concurrent requests need 100 environments. The default account limit per region is 1,000 concurrent executions and can be raised.

## 50: What is reserved concurrency?

Reserved concurrency sets aside part of the account's concurrency for one function and also caps it at that number. It guarantees capacity for important functions and stops one function from using all of it. Setting it to 0 stops the function from running at all, which works as a kill switch.

## 51: What is the Lambda execution environment lifecycle?

It has three phases: INIT (start extensions, runtime and your init code), INVOKE (run the handler for each request, possibly many times while warm) and SHUTDOWN (when Lambda removes the environment, extensions get a short time to clean up). Between invocations, the environment is frozen.

## 52: Why shouldn't you rely on code running after the handler returns?

When the handler's promise resolves, Lambda freezes the environment. Any background work (unawaited promises, timers, buffered logs or telemetry) pauses and may run during a later invocation or never. Always `await` important work before returning.

## 53: What is the context object in a Node.js Lambda?

It gives info about the invocation and environment: `awsRequestId`, `functionName`, `functionVersion`, `invokedFunctionArn`, `memoryLimitInMB`, `logGroupName` and the method `getRemainingTimeInMillis()`. It's useful for logging and for stopping work before a timeout.

## 54: What is the event object for an HTTP API (payload v2) request?

It contains `rawPath`, `rawQueryString`, `headers`, `queryStringParameters`, `pathParameters`, `requestContext` (with HTTP method, source IP, request ID and authorizer info), `body` and `isBase64Encoded`. REST APIs use the older v1 shape with `httpMethod` and `path`.

## 55: How do you parse a JSON body in a Lambda behind API Gateway?

```js
export const handler = async (event) => {
  let body;
  try {
    const raw = event.isBase64Encoded
      ? Buffer.from(event.body ?? "", "base64").toString("utf8")
      : (event.body ?? "{}");
    body = JSON.parse(raw);
  } catch {
    return { statusCode: 400, body: JSON.stringify({ error: "invalid JSON" }) };
  }
  return { statusCode: 200, body: JSON.stringify({ received: body }) };
};
```

## 56: What is Amazon SQS and why use it with Lambda?

SQS is a managed message queue. Lambda polls it through an event source mapping and processes messages in batches. It decouples producers from consumers, smooths out spikes, and gives retries and dead-letter queues for failures.

## 57: What is a dead-letter queue (DLQ)?

A DLQ is a queue where messages go after they fail processing too many times. You can then inspect, fix and replay them. SQS queues have a redrive policy with `maxReceiveCount`, and async Lambda invocations can send failed events to a DLQ or on-failure destination.

## 58: What are Lambda destinations?

Destinations send the result of an asynchronous invocation (or a failed stream or queue batch) to another service: SQS, SNS, EventBridge, another Lambda or S3 (for failures). You can configure on-success and on-failure destinations. They give more detail than a classic DLQ.

## 59: What is Amazon EventBridge?

EventBridge is a serverless event bus. Services publish events, and rules match events by pattern and route them to targets like Lambda, SQS or Step Functions. It also has EventBridge Scheduler for cron and one-time schedules, and Pipes for connecting sources to targets.

## 60: How do you run a Lambda on a schedule?

In SAM:

```yaml
Events:
  Nightly:
    Type: ScheduleV2
    Properties:
      ScheduleExpression: "cron(0 3 * * ? *)"
```

In the Serverless Framework:

```yaml
events:
  - schedule: cron(0 3 * * ? *)
```

Both use EventBridge. Note that AWS cron has six fields and needs `?` in one of the day fields.

## 61: What is AWS Step Functions?

Step Functions is a serverless workflow service. You define steps (Lambda calls, AWS service calls, waits, choices, parallel branches, retries) as a state machine in JSON (Amazon States Language). It's good for long or multi-step processes and handles retries and error handling for you.

## 62: What is DynamoDB and why is it common in serverless apps?

DynamoDB is a serverless NoSQL database from AWS. It scales automatically, has on-demand pricing, and works over HTTP, so there are no connection pool problems with many Lambda instances. That makes it a natural fit for Lambda.

## 63: Why are relational databases tricky with Lambda?

Each Lambda environment opens its own database connections. With high concurrency, you can quickly hit the database's max connection limit. Solutions include RDS Proxy, the RDS Data API, serverless-friendly drivers (like Neon's HTTP driver) or connection limits per function.

## 64: What is RDS Proxy?

RDS Proxy is a managed connection pool between your functions and an RDS or Aurora database. Many Lambda environments connect to the proxy, which reuses a smaller number of database connections. It also helps with failover and can use IAM authentication.

## 65: What is a Lambda alias?

An alias is a named pointer to a function version, like `live` or `prod`. Event sources and callers use the alias, so you can change which version runs by updating the alias. Aliases can also split traffic between two versions for canary deploys.

## 66: What is a Lambda version?

A version is an immutable snapshot of a function's code and configuration, numbered 1, 2, 3 and so on. `$LATEST` is the editable, unpublished version. Publishing versions lets you roll back and use aliases for safe deploys.

## 67: What is a stage in serverless deployments?

A stage is a named deployment of your service, like `dev`, `staging` or `prod`, each with its own stack and resources. The Serverless Framework has `--stage`, and SAM uses separate stack names or config environments in `samconfig.toml`.

## 68: How do you deploy to different stages with the Serverless Framework?

```bash
serverless deploy --stage dev
serverless deploy --stage prod --region eu-west-1
```

Inside `serverless.yml`, use `${sls:stage}` to name resources per stage, like `orders-${sls:stage}`, so stages don't clash.

## 69: How do you deploy to different environments with SAM?

Use `samconfig.toml` with environment sections:

```toml
version = 0.1
[dev.deploy.parameters]
stack_name = "orders-dev"
parameter_overrides = "Stage=dev"

[prod.deploy.parameters]
stack_name = "orders-prod"
parameter_overrides = "Stage=prod"
```

Then `sam deploy --config-env prod`.

## 70: What is infrastructure as code in serverless?

It means defining functions, APIs, queues, tables, IAM roles and alarms in code (SAM, Serverless Framework, CDK, Terraform, Pulumi) instead of clicking in the console. Serverless apps have many small resources, so IaC is close to essential.

## 71: What is AWS CDK and how is it used for serverless?

CDK lets you define AWS resources in TypeScript or other languages. For Node.js Lambdas, the `NodejsFunction` construct bundles code with esbuild automatically.

```ts
import { NodejsFunction } from "aws-cdk-lib/aws-lambda-nodejs";
import { Runtime } from "aws-cdk-lib/aws-lambda";

new NodejsFunction(this, "Orders", {
  entry: "src/orders.ts",
  runtime: Runtime.NODEJS_24_X,
  memorySize: 512,
});
```

## 72: What is SST?

SST is a framework for building full-stack serverless apps, popular with TypeScript developers. Version 3 (Ion) uses Pulumi and Terraform providers under the hood instead of CloudFormation and supports AWS, Cloudflare and others. It has a live dev mode that runs functions locally against real cloud resources.

## 73: What is Terraform's role in serverless?

Terraform can create Lambda functions, API Gateway, IAM and everything else, and it's common in companies that already use it for all infrastructure. It doesn't bundle code itself, so you build the zip in CI and point Terraform at it. The `terraform-aws-modules/lambda` module helps.

## 74: What is bundling for Node.js Lambda functions?

Bundling combines your code and dependencies into one (or a few) files with a tool like esbuild, removing unused code (tree shaking) and optionally minifying. It makes packages smaller and cold starts faster than shipping a full `node_modules` folder.

## 75: How does SAM bundle Node.js functions with esbuild?

```yaml
OrdersFunction:
  Type: AWS::Serverless::Function
  Properties:
    Handler: orders.handler
    Runtime: nodejs24.x
    CodeUri: src/
  Metadata:
    BuildMethod: esbuild
    BuildProperties:
      Minify: true
      Target: es2023
      Format: esm
      OutExtension:
        - .js=.mjs
      EntryPoints:
        - orders.ts
```

`sam build` runs esbuild and creates the bundle.

## 76: How does Serverless Framework v4 bundle Node.js functions?

v4 has built-in esbuild support. TypeScript handlers are bundled automatically, and you can configure it under `build.esbuild`:

```yaml
build:
  esbuild:
    bundle: true
    minify: true
    sourcemap: true
    external:
      - "@aws-sdk/*"
```

In v3, people used the `serverless-esbuild` plugin for this.

## 77: Should you bundle the AWS SDK or use the one in the runtime?

The runtime includes SDK v3, so marking it as external makes packages smaller. But the runtime's SDK version can change without notice, which may cause surprises. AWS recommends bundling the SDK for full control over the version. Many teams bundle it and accept the slightly bigger package.

## 78: Can Lambda run ES modules?

Yes. Use the `.mjs` extension or set `"type": "module"` in `package.json`. ES modules support top-level `await`, which can be used to do async init (like fetching config) before the first request.

```js
// index.mjs
const config = await loadConfig();

export const handler = async (event) => {
  return { statusCode: 200, body: config.greeting };
};
```

## 79: What is the Node.js handler setting format?

The handler setting is `file.exportName`, like `index.handler` for `export const handler` in `index.mjs` or `index.js`. For files in folders: `src/orders.create` means `src/orders.(m)js` with an export called `create`.

## 80: How do you test a Lambda function locally?

Options: unit test the handler as a plain function with fake events, use `sam local invoke` or `sam local start-api` (runs in Docker), `serverless invoke local`, or live dev modes (SST, Serverless Framework dev) that route real cloud events to your local code. Unit tests are fastest and most useful.

## 81: How do you unit test a Lambda handler?

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { handler } from "../src/hello.mjs";

test("returns greeting", async () => {
  const res = await handler({ queryStringParameters: { name: "Ann" } }, {});
  assert.equal(res.statusCode, 200);
  assert.match(res.body, /Ann/);
});
```

Keep business logic in separate modules so you can test it without Lambda events.

## 82: What is sam local invoke?

It runs a function locally inside a Docker container that mimics the Lambda environment, with an event from a file:

```bash
sam build
sam local invoke OrdersFunction --event events/create-order.json
```

`sam local generate-event` creates sample events for many AWS services.

## 83: What is AWS X-Ray and how does it relate to Lambda?

X-Ray is AWS's tracing service. You can turn on active tracing for Lambda to see time spent in init, the handler and downstream calls. AWS now recommends OpenTelemetry (through ADOT or CloudWatch Application Signals) over the X-Ray SDK, which is in maintenance mode.

## 84: What is Powertools for AWS Lambda (TypeScript)?

It's an open-source toolkit from AWS with utilities for Lambda in Node.js: structured `Logger`, `Tracer`, `Metrics` (CloudWatch embedded metric format), `Idempotency`, `Parameters` (secrets and config), `Batch` processing, event parsing and more. It works in JavaScript and TypeScript and helps follow best practices.

## 85: How do you use the Powertools Logger?

```js
import { Logger } from "@aws-lambda-powertools/logger";

const logger = new Logger({ serviceName: "orders" });

export const handler = async (event, context) => {
  logger.addContext(context);
  logger.info("creating order", { orderId: event.orderId });
  return { ok: true };
};
```

It writes JSON logs with the request ID, function name and cold start flag.

## 86: What is the Lambda JSON log format setting?

Lambda's advanced logging controls let you set the log format to JSON. Then `console.log` output and Lambda's own platform logs are written as structured JSON, and you can set application and system log levels so debug logs are dropped without code changes. You can also choose a custom log group.

## 87: How do you set log level and format in SAM?

```yaml
OrdersFunction:
  Type: AWS::Serverless::Function
  Properties:
    LoggingConfig:
      LogFormat: JSON
      ApplicationLogLevel: INFO
      SystemLogLevel: WARN
```

With JSON format, `console.debug` lines are filtered out when the level is `INFO`.

## 88: How long do Lambda logs stay in CloudWatch?

By default, forever, which can cost a lot over time. Set a retention period on each log group, like 14 or 30 days, in your IaC. Both SAM and the Serverless Framework let you set it.

```yaml
provider:
  logRetentionInDays: 14
```

## 89: What is a CloudWatch alarm?

An alarm watches a metric and changes state when it crosses a threshold, like "Lambda Errors > 5 in 5 minutes". It can send notifications through SNS, trigger auto scaling or roll back CodeDeploy deployments.

## 90: Which basic alarms should a Lambda function have?

Errors (or error rate), throttles, duration close to the timeout, and for async or queue-based functions, DLQ messages, iterator age (streams) or oldest message age (SQS). Add API Gateway 5xx and latency alarms for APIs.

## 91: What is the Lambda Errors metric?

It counts invocations that ended with a function error, like a thrown exception, a timeout or a runtime crash. For APIs, a handler that returns a 500 response without throwing does not count as an error, so also watch API Gateway's 5xx metric.

## 92: What happens when a Lambda function times out?

Lambda stops the invocation, logs `Task timed out after X seconds`, and counts it as an error. For async invocations it's retried; for SQS the message returns to the queue after the visibility timeout. Work in progress is lost, so functions should be idempotent.

## 93: What does idempotent mean for serverless functions?

An idempotent function gives the same result if called more than once with the same input. It matters because Lambda can deliver events more than once (retries, at-least-once queues). For example, use a unique order ID so a retried "create order" doesn't create two orders.

## 94: What is at-least-once delivery?

It means each event will be delivered one or more times, never zero, but sometimes twice. SQS standard queues, SNS, EventBridge and async Lambda all work this way. Your code must handle duplicates with idempotency.

## 95: What is a Lambda extension?

An extension is a companion process that runs alongside your function in the same environment, added as a layer. It's used for monitoring, security and config agents, like the ADOT collector, Datadog extension or the AWS Parameters and Secrets extension. Extensions can add to cold start time.

## 96: What is the AWS Parameters and Secrets Lambda Extension?

It's an AWS extension that caches values from SSM Parameter Store and Secrets Manager. Your function calls a local HTTP endpoint instead of the AWS API on every request, which is faster and cheaper. You can also cache values yourself in memory, for example with Powertools Parameters.

## 97: What is AWS Systems Manager Parameter Store?

Parameter Store is a service to store config values and secrets (as `SecureString`, encrypted with KMS) in a hierarchy like `/orders/prod/db-url`. It's cheaper than Secrets Manager but doesn't have automatic rotation. Functions read values at init or with caching.

## 98: What is AWS Secrets Manager?

Secrets Manager stores secrets like database passwords and API keys, encrypted with KMS, with fine-grained IAM access and automatic rotation for supported databases. It costs per secret per month plus API calls, so cache values in your function.

## 99: How do you reference a secret in serverless.yml?

```yaml
provider:
  environment:
    STRIPE_KEY_ARN: arn:aws:secretsmanager:eu-west-1:123456789012:secret:stripe-key
functions:
  pay:
    handler: src/pay.handler
```

Pass the ARN or name, give the function `secretsmanager:GetSecretValue` on it, and fetch the value at runtime with caching. The framework can also resolve SSM values at deploy time with `${ssm:/path}`, but that puts the value into the function config, so avoid it for real secrets.

## 100: What is CORS and how do you handle it for serverless APIs?

CORS controls whether browsers let pages from other origins call your API. With HTTP APIs, you configure allowed origins, methods and headers on the API, and API Gateway answers preflight requests. With function URLs, set CORS on the URL config. With REST APIs or custom setups, your function returns CORS headers.

## 101: What is a cold start's effect on user experience?

Most requests hit warm environments, so cold starts usually affect a small share of requests, often at traffic spikes or after deploys. But for low-traffic or latency-sensitive APIs, that share can be large and noticeable. Measure p99 latency, not just average.

## 102: Does a VPC still slow down Lambda cold starts?

Not much anymore. Since 2019, Lambda uses Hyperplane ENIs created when the function is configured, not at each cold start, so VPC functions start nearly as fast as others. You still need NAT or VPC endpoints for internet and AWS service access from inside a VPC.

## 103: When should a Lambda function be in a VPC?

When it needs to reach private resources like RDS, ElastiCache or internal services in a VPC. If it only calls public AWS APIs (like DynamoDB or S3), keep it out of a VPC to avoid NAT costs and complexity, or use VPC endpoints if it must be inside.

## 104: What is Arm64 (Graviton) for Lambda?

Lambda supports two CPU architectures: x86_64 and arm64 (AWS Graviton). Arm64 is about 20% cheaper per GB-second and often equal or faster for Node.js. Pure JavaScript runs on both; native modules must be built for Arm.

```yaml
Architectures:
  - arm64
```

## 105: What is a native module problem in Lambda?

Some npm packages include compiled code (like `sharp`, `bcrypt` or database drivers). If you install them on macOS or x86 and deploy to Arm64 Lambda (Amazon Linux), they won't load. Build in a matching environment (Docker, `sam build --use-container`) or install with the right platform flags.

## 106: How do you install sharp correctly for Lambda?

Install the binaries for Linux and your target architecture:

```bash
npm install --os=linux --cpu=arm64 sharp
```

Or build inside a Lambda-compatible container. Bundlers should mark `sharp` as external and include it in the package or a layer, because it can't be bundled into one JS file.

## 107: What is a monolithic Lambda ("Lambdalith")?

It's one Lambda function that handles all routes of an API, often running a web framework like Express, Fastify or Hono. It's simpler to deploy and has fewer cold starts overall, but gives less fine-grained IAM and scaling per route. Many teams find it a practical choice.

## 108: How do you run an Express app on Lambda?

Use an adapter like `@codegenie/serverless-express` (the successor of `@vendia/serverless-express`) or the Lambda Web Adapter:

```js
import serverlessExpress from "@codegenie/serverless-express";
import app from "./app.js";

export const handler = serverlessExpress({ app });
```

The adapter converts API Gateway events into Express requests and back.

## 109: What is the AWS Lambda Web Adapter?

It's an open-source extension that lets you run normal web apps (Express, Fastify, Next.js) on Lambda without changing code. Your app listens on a port as usual, and the adapter forwards Lambda events as HTTP requests to it. It works with zip and container packages.

## 110: What is Hono and why is it popular for serverless?

Hono is a small, fast web framework built on web standards (Request and Response). It runs on Lambda, Cloudflare Workers, Deno, Bun and Node.js with the same code. It has a built-in Lambda adapter:

```js
import { Hono } from "hono";
import { handle } from "hono/aws-lambda";

const app = new Hono();
app.get("/hello", (c) => c.json({ message: "hi" }));

export const handler = handle(app);
```

## 111: What is an API Gateway authorizer?

An authorizer checks a request before it reaches your function. Options: JWT authorizers (HTTP APIs, validate tokens from Cognito, Auth0 and others), Lambda authorizers (custom logic), IAM auth and Cognito user pool authorizers (REST APIs). It keeps auth logic out of every function.

## 112: What is Amazon Cognito?

Cognito is AWS's user sign-up and sign-in service. User pools issue JWTs that API Gateway can validate, and identity pools give temporary AWS credentials to users. It's common in serverless apps, though some teams prefer Auth0, Clerk or other providers.

## 113: What is a Lambda@Edge or CloudFront Function?

Both run code at CloudFront edge locations. CloudFront Functions are tiny, very fast JavaScript functions for simple request and response changes (headers, redirects). Lambda@Edge runs Node.js or Python with more power (network calls, bigger code) at regional edge caches. They're used for auth checks, A/B routing and rewrites.

## 114: What is Cloudflare Workers?

Workers is Cloudflare's edge serverless platform. It runs JavaScript in V8 isolates instead of containers, so cold starts are near zero, and it runs in hundreds of locations. It uses web-standard APIs and has a Node.js compatibility mode. It's a serverless option outside the big three clouds.

## 115: What is Azure Functions?

Azure Functions is Microsoft's FaaS service. It supports Node.js with a programming model (v4) based on code registration instead of `function.json` files, and plans like Flex Consumption with fast scaling and always-ready instances. It integrates with Azure services through triggers and bindings.

## 116: What is the difference between Cloud Run functions and Cloud Run services?

Both run on the same platform. With functions, you give source code with a function signature and Google builds it with the Functions Framework and buildpacks. With services, you give a container image or source with a web server. Functions are simpler for small handlers; services give full control.

## 117: How does concurrency differ between Lambda and Cloud Run?

A Lambda environment handles one request at a time. A Cloud Run instance can handle many concurrent requests (up to 1,000, default 80), like a normal Node.js server. This makes Cloud Run more efficient for I/O-heavy apps and changes how you think about memory and connections.

## 118: What is minimum instances in Cloud Run?

Min instances keeps some instances warm all the time to avoid cold starts, like Lambda's provisioned concurrency. You pay for idle time at a lower rate. Cloud Run also has startup CPU boost, which gives extra CPU during container startup.

## 119: What is a service account in Google Cloud?

A service account is an identity for workloads. A Cloud Run function runs as a service account, and IAM roles granted to it decide which Google Cloud APIs it can call. Use a dedicated service account per function with minimal roles instead of the default Compute Engine service account.

## 120: How do you set the service account and secrets for a Cloud Run function?

```bash
gcloud run deploy orders \
  --source . --function createOrder --base-image nodejs22 \
  --service-account orders-fn@my-project.iam.gserviceaccount.com \
  --set-secrets STRIPE_KEY=stripe-key:latest \
  --region europe-west1
```

`--set-secrets` mounts a Secret Manager secret as an env var; the service account needs `roles/secretmanager.secretAccessor` on it.

## 121: What is Eventarc?

Eventarc is Google Cloud's eventing service that routes events from Google services (like Cloud Storage, Pub/Sub, Firestore and audit logs) to Cloud Run and functions. Event-driven Cloud Run functions use Eventarc triggers.

## 122: How do you write an event-driven Cloud Run function for Cloud Storage?

```js
import functions from "@google-cloud/functions-framework";

functions.cloudEvent("onUpload", async (cloudEvent) => {
  const file = cloudEvent.data;
  console.log(`New file: gs://${file.bucket}/${file.name}`);
});
```

Deploy with a trigger on the bucket's `google.cloud.storage.object.v1.finalized` event.

## 123: What is Cloud Logging and Cloud Monitoring?

They're Google Cloud's logging and metrics services (part of Google Cloud Observability). Cloud Run functions send stdout and stderr to Cloud Logging automatically, and built-in metrics like request count, latency, instance count and errors go to Cloud Monitoring.

## 124: How do you write structured logs that Cloud Logging understands?

Write JSON to stdout with fields like `severity` and `message`:

```js
console.log(
  JSON.stringify({
    severity: "ERROR",
    message: "payment failed",
    orderId: "o-123",
    "logging.googleapis.com/trace": `projects/${projectId}/traces/${traceId}`,
  }),
);
```

Cloud Logging parses the JSON, sets the log level from `severity` and links logs to traces.

## 125: What is a serverless application repository or template?

Template repos and registries give ready-to-use serverless apps or starting points: AWS Serverless Application Repository, `sam init` templates, Serverless Framework templates, and Serverless Land patterns from AWS. They speed up new projects.

## 126: What is Serverless Land?

Serverless Land is an AWS site with patterns, workflows, code examples and learning material for serverless apps, including many SAM, CDK, Terraform and Serverless Framework snippets for connecting services.

## 127: How do you remove a deployed serverless app?

`sam delete` or `serverless remove` deletes the CloudFormation stack and its resources. Some resources, like S3 buckets with data or tables with `DeletionPolicy: Retain`, won't be deleted automatically, which protects data.

## 128: What is a DeletionPolicy in CloudFormation?

It tells CloudFormation what to do with a resource when the stack is deleted or the resource is removed: `Delete`, `Retain` or `Snapshot` (for databases). Use `Retain` on production tables and buckets so a bad deploy or stack delete doesn't wipe data.

## 129: What is drift in serverless stacks?

Drift is when someone changes resources manually in the console, so they differ from the template. The next deploy may overwrite the change or fail. CloudFormation drift detection can find it. Avoid manual changes in deployed environments.

## 130: What is a CI/CD pipeline for serverless apps?

A typical pipeline: install, lint, unit test, build or bundle, deploy to a dev or staging stage, run integration tests against real AWS resources, then deploy to production (often with gradual traffic shifting). GitHub Actions, GitLab CI, CodePipeline and others are used.

## 131: How do you deploy SAM from GitHub Actions?

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24 }
      - uses: aws-actions/setup-sam@v2
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gh-deploy
          aws-region: eu-west-1
      - run: sam build
      - run: sam deploy --config-env prod --no-confirm-changeset --no-fail-on-empty-changeset
```

OIDC means no AWS keys are stored in GitHub.

## 132: How do you deploy the Serverless Framework v4 from CI?

Set the `SERVERLESS_ACCESS_KEY` (or a license key) as a CI secret, give the job AWS credentials (ideally OIDC), then run:

```bash
npm ci
npx serverless deploy --stage prod
```

v4 needs the access or license key to run in CI.

## 133: What is a changeset in CloudFormation?

A changeset is a preview of what a stack update will do: add, modify or replace resources. SAM shows it during `sam deploy` and asks for confirmation unless you pass `--no-confirm-changeset`. Reviewing it catches dangerous changes like replacing a database.

## 134: What is an S3 deployment bucket?

SAM and the Serverless Framework upload packaged code and templates to an S3 bucket before CloudFormation deploys. SAM can create a managed bucket with `--resolve-s3`; the Serverless Framework creates one per service or uses a shared one you configure.

## 135: What are common causes of Lambda errors?

Unhandled exceptions, timeouts, out-of-memory errors, missing permissions (AccessDenied), wrong handler names, missing environment variables, bad input events, failing downstream services, and packaging problems like missing modules or native binaries built for the wrong platform.

## 136: What does "Runtime.ImportModuleError" mean?

Lambda couldn't load your handler module, usually because a dependency is missing from the package, the handler path is wrong, the file extension doesn't match the module type (ESM vs CommonJS), or a native module doesn't match the architecture. Check the bundle contents and handler setting.

## 137: What does "Runtime.HandlerNotFound" mean?

Lambda found the file but not the exported function name in the handler setting. For `index.handler`, the module must export `handler`. Check for typos, default vs named exports, and bundler settings that changed export names.

## 138: How do you find out why a Lambda ran out of memory?

The REPORT line shows `Max Memory Used` equal to the memory size, and the log shows `Runtime.OutOfMemory` or the process exits. Check for large payloads loaded into memory, caches that grow across warm invocations, and big buffers. Raise memory or stream data instead of loading it all.

## 139: Why can global variables cause bugs in Lambda?

Globals survive across warm invocations in the same environment. If you store per-request data in a global (like the current user), the next request may see it. Use globals only for things meant to be shared, like clients and caches, never for request state.

## 140: What is a Lambda layer used for in DevOps?

Layers are often used to share common code across functions, to add monitoring agents and extensions (Datadog, ADOT, Powertools), or to ship large dependencies separately. But they complicate versioning and local testing, so many teams prefer bundling for app code.

## 141: What is Lambda's recursive loop detection?

Lambda detects some recursive loops, like a function writing to an SQS queue or S3 bucket that triggers the same function again, and stops them after about 16 iterations to prevent runaway costs. You still need to design triggers carefully, like writing outputs to a different bucket or prefix.

## 142: How do you avoid an S3 trigger loop?

Don't write the output to the same bucket and prefix that triggers the function. Use a separate output bucket, or filter the trigger by prefix or suffix (like only `uploads/` triggers, and outputs go to `processed/`).

```yaml
Events:
  Upload:
    Type: S3
    Properties:
      Bucket: !Ref UploadsBucket
      Events: s3:ObjectCreated:*
      Filter:
        S3Key:
          Rules:
            - Name: prefix
              Value: uploads/
```

## 143: What is a serverless monitoring tool?

Besides CloudWatch, third-party tools give dashboards, tracing and alerts built for serverless: Datadog Serverless, New Relic, Lumigo, Dashbird, Sentry, Grafana Cloud and Honeycomb (via OpenTelemetry). They often use extensions or layers to collect data.

## 144: What is CloudWatch Lambda Insights?

Lambda Insights is a CloudWatch feature that collects extra system metrics from functions (CPU time, memory, network, cold starts) using an extension layer. It costs extra but gives a deeper view than default metrics.

## 145: What is CloudWatch Application Signals for Lambda?

Application Signals is CloudWatch's APM feature. For Lambda, you enable it and add the ADOT layer, and it automatically collects traces and standard metrics (latency, errors, faults) per operation, builds a service map and lets you set SLOs.

## 146: What is a serverless cost trap?

Common ones: logs with no retention, infinite trigger loops, overly high memory on very frequent functions, provisioned concurrency left on, NAT gateway charges for VPC functions, chatty API calls to Secrets Manager or KMS on every request, and unexpected API Gateway costs at very high traffic.

## 147: When is serverless not a good fit?

Long-running or steady high-throughput workloads (containers can be cheaper), very latency-sensitive paths that can't tolerate cold starts, apps needing persistent connections or special hardware, and teams that need full control of the runtime. A mix of serverless and containers is common.

## 148: What is vendor lock-in in serverless?

Serverless apps often use provider-specific services (Lambda events, DynamoDB, Step Functions), which makes moving clouds hard. You can reduce it by keeping business logic separate from handler code, using standard frameworks like Hono or Express, and using OpenTelemetry. Some lock-in is the trade-off for less ops work.

## 149: What is the "serverless-first" mindset?

It means choosing managed services first (queues, databases, auth, workflows) and writing only the glue and business logic yourself. You run containers or VMs only when serverless doesn't fit. It reduces ops work but needs good IaC and observability.

## 150: What skills does a serverless DevOps engineer need?

IaC (SAM, Serverless Framework, CDK or Terraform), IAM, event-driven design, packaging and bundling Node.js, CI/CD with safe deployments, CloudWatch and OpenTelemetry, cost awareness, and debugging distributed systems through logs and traces since there are no servers to log into.

# Moderate Questions (151-300)

## 151: How do you choose between SAM, Serverless Framework v4, CDK and Terraform for Lambda?

- **SAM**: free, AWS-maintained, simple YAML, good local testing; AWS only.
- **Serverless Framework v4**: great developer experience and plugins, but paid for larger companies and needs login.
- **CDK**: real code (TypeScript), great for complex AWS setups and reusable constructs.
- **Terraform/OpenTofu**: best if the company already manages everything else with it, multi-cloud.

Pick what fits your team's existing tools and license constraints.

## 152: How does a SAM deploy work under the hood?

`sam build` builds each function into `.aws-sam/build`. `sam deploy` packages code into zips (or pushes images to ECR), uploads them to S3, rewrites the template with S3 locations, creates a CloudFormation changeset, and executes it. SAM's transform expands `AWS::Serverless::*` resources into plain CloudFormation.

## 153: What does AWS::Serverless::Function expand into?

It becomes an `AWS::Lambda::Function`, an IAM role (unless you pass one), permissions for each event source, event source resources (API routes, event source mappings, schedules), and with `AutoPublishAlias`, an `AWS::Lambda::Version` and `AWS::Lambda::Alias`. You can see the result with `sam validate --lint` or in the CloudFormation console.

## 154: What are SAM Globals?

Globals set shared properties for all functions, APIs or tables in a template, to avoid repeating them:

```yaml
Globals:
  Function:
    Runtime: nodejs24.x
    Architectures: [arm64]
    MemorySize: 512
    Timeout: 10
    Tracing: Active
    Environment:
      Variables:
        STAGE: !Ref Stage
        POWERTOOLS_SERVICE_NAME: orders
```

Each function can still override them.

## 155: What is sam sync and when should you use it?

`sam sync --watch` deploys changes quickly to a development stack: code-only changes are pushed straight to Lambda without a full CloudFormation deploy. It's great for fast feedback in dev, but it causes drift, so never use it for production.

## 156: How do you pass parameters into a SAM template?

```yaml
Parameters:
  Stage:
    Type: String
    AllowedValues: [dev, staging, prod]

Resources:
  OrdersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "orders-${Stage}"
```

Set values with `--parameter-overrides Stage=prod` or in `samconfig.toml`.

## 157: How do you use conditions in a SAM template?

```yaml
Conditions:
  IsProd: !Equals [!Ref Stage, prod]

Resources:
  ApiFunction:
    Type: AWS::Serverless::Function
    Properties:
      ProvisionedConcurrencyConfig: !If
        - IsProd
        - ProvisionedConcurrentExecutions: 5
        - !Ref AWS::NoValue
```

Conditions let one template behave differently per environment without copying it.

## 158: How do you reference values from other stacks?

Export outputs from one stack and import them in another with `!ImportValue`, or store values in SSM Parameter Store and read them with `{{resolve:ssm:/path}}` or parameter types like `AWS::SSM::Parameter::Value<String>`. SSM is more flexible because exports lock the producing stack from changing those values.

## 159: How does the Serverless Framework handle variables?

It has a rich variable system: `${sls:stage}`, `${env:VAR}`, `${self:custom.x}`, `${file(./config.yml):key}`, `${ssm:/path}`, `${aws:accountId}`, `${cf:other-stack.Output}`, and in v4 resolvers for things like Terraform state and Vault. Variables are resolved at deploy time.

```yaml
custom:
  tableName: orders-${sls:stage}
provider:
  environment:
    TABLE_NAME: ${self:custom.tableName}
```

## 160: How do you add CloudFormation resources in serverless.yml?

Use the `resources` section with plain CloudFormation:

```yaml
resources:
  Resources:
    OrdersTable:
      Type: AWS::DynamoDB::Table
      DeletionPolicy: Retain
      Properties:
        TableName: ${self:custom.tableName}
        BillingMode: PAY_PER_REQUEST
        AttributeDefinitions:
          - AttributeName: pk
            AttributeType: S
        KeySchema:
          - AttributeName: pk
            KeyType: HASH
  Outputs:
    OrdersTableArn:
      Value: !GetAtt OrdersTable.Arn
```

## 161: What are Serverless Framework plugins and their risks?

Plugins extend the framework (offline emulation, custom domains, step functions, canary deploys). Risks: many are community-maintained and may lag behind v4, break on upgrades, or be abandoned. v4 built some features in (like esbuild). Pin plugin versions and prefer fewer plugins.

## 162: What is serverless-offline?

`serverless-offline` is a popular plugin that emulates API Gateway and Lambda locally so you can run your HTTP API on localhost. It's fast for local development but doesn't perfectly match real Lambda behavior, IAM or event shapes, so you still need tests against real AWS.

## 163: What is Serverless Framework v4 dev mode?

`serverless dev` deploys a lightweight shim to AWS and forwards real events (from API Gateway, SQS and others) to your function running locally, then sends the response back. You get real events, real IAM and quick code reloads. SST has a similar "live" mode.

## 164: How do you split a large serverless app into multiple services or stacks?

Split by domain (orders, payments, users), each with its own stack, pipeline and resources. Share things through events (EventBridge), APIs or SSM parameters, not by deploying together. The Serverless Framework v4 supports "Compose" for orchestrating multiple services; CDK uses multiple stacks; SAM uses separate templates or nested stacks.

## 165: What is a CloudFormation resource limit and why does it matter?

A CloudFormation stack can have up to 500 resources. Serverless apps create many resources per function (function, role, permissions, log group, alias, version, routes), so large single-stack apps can hit the limit. Split into multiple stacks or services, or use fewer, larger functions.

## 166: How do you package each function separately with the Serverless Framework?

```yaml
package:
  individually: true
```

Each function gets its own bundle with only its code and dependencies, which keeps packages small and cold starts fast. With v4's built-in esbuild, functions are bundled individually by entry point.

## 167: How do you measure a Lambda's cold start in production?

Look at `Init Duration` in REPORT logs, query it with CloudWatch Logs Insights, or use traces (X-Ray or OTel show the init segment). Powertools Logger and Metrics add a `cold_start` field or metric.

```
filter @type = "REPORT" and ispresent(@initDuration)
| stats count() as coldStarts, avg(@initDuration) as avgInit, pct(@initDuration, 99) as p99Init by bin(1h)
```

## 168: How do you compute the share of invocations that are cold starts?

```
filter @type = "REPORT"
| stats count(*) as total, sum(ispresent(@initDuration)) as cold by bin(1h)
| fields cold / total * 100 as coldPercent
```

Run it in CloudWatch Logs Insights on the function's log group. Track it by function and over time.

## 169: How do you reduce bundle size for a Node.js Lambda?

Bundle with esbuild and tree shaking, minify, import specific modules (`@aws-sdk/client-dynamodb` instead of big meta packages), avoid heavy libraries (moment, full lodash), check bundle contents with esbuild's metafile analyzer, mark truly unneeded packages as external, and remove dev dependencies.

## 170: How do you analyze what's inside an esbuild bundle?

Generate a metafile and inspect it:

```js
import { build } from "esbuild";
import { writeFileSync } from "node:fs";

const result = await build({
  entryPoints: ["src/orders.ts"],
  bundle: true,
  platform: "node",
  target: "node24",
  format: "esm",
  outfile: "dist/orders.mjs",
  metafile: true,
});
writeFileSync("meta.json", JSON.stringify(result.metafile));
```

Upload `meta.json` to esbuild's online bundle analyzer to see which packages take the most space.

## 171: Why do ESM bundles sometimes fail with "require is not defined" in Lambda?

Some dependencies use `require` or `__dirname`, which don't exist in ES modules. When bundled into ESM, they break. Add a banner that creates `require`:

```js
banner: {
  js: "import { createRequire } from 'module'; const require = createRequire(import.meta.url);",
}
```

Or bundle as CommonJS instead.

## 172: Should you minify Lambda code?

Minifying makes bundles smaller and can speed up cold starts slightly, but stack traces become hard to read. If you minify, generate source maps and enable them with `NODE_OPTIONS=--enable-source-maps` (which adds some overhead), or keep names with `keepNames`. Many teams don't minify server code.

## 173: How do source maps work in Lambda?

Upload the `.map` file with the bundle (or keep inline source maps) and set `NODE_OPTIONS=--enable-source-maps` so Node.js maps stack traces back to your original files. It costs some startup time and memory, so measure it. Error trackers like Sentry can apply source maps on their side instead.

## 174: How do you handle large dependencies like Prisma in Lambda?

Prisma traditionally ships a query engine binary, which makes packages large and needs the right binary target (`rhel-openssl-3.0.x`, plus `linux-arm64` variants). Newer Prisma versions offer a TypeScript-based engine without the Rust binary, which helps bundle size and cold starts. Alternatives are lighter libraries like Drizzle or plain drivers.

## 175: When should you use container images instead of zip for Lambda?

When dependencies are bigger than 250 MB, when you need system libraries not in the runtime, when your team already builds containers, or when you want the same image for local testing. Container cold starts are well optimized now (lazy loading and caching), but large images can still start slower than small zips.

## 176: How do you build a Node.js Lambda container image?

```dockerfile
FROM public.ecr.aws/lambda/nodejs:24
COPY package*.json ${LAMBDA_TASK_ROOT}/
RUN npm ci --omit=dev
COPY dist/ ${LAMBDA_TASK_ROOT}/
CMD ["index.handler"]
```

Push it to ECR and set `PackageType: Image` in SAM. The AWS base image includes the runtime interface client and emulator for local testing.

## 177: How do you use the Lambda Runtime Interface Emulator?

AWS base images include it. Run the container locally and post events to it:

```bash
docker run -p 9000:8080 my-fn:latest
curl -XPOST "http://localhost:9000/2015-03-31/functions/function/invocations" -d '{"hello":"world"}'
```

It's a quick way to test container-packaged functions.

## 178: How do you set memory and timeout well?

Measure: run AWS Lambda Power Tuning to test several memory sizes and pick the best cost or speed point. Set timeouts a bit above the expected p99 duration, not at the maximum, so stuck invocations fail fast. Align timeouts with callers (API Gateway 29 seconds, SQS visibility timeout at least 6 times the function timeout).

## 179: What is AWS Lambda Power Tuning?

An open-source Step Functions state machine that invokes your function many times with different memory settings and reports cost and speed for each, with a chart. It helps find the memory size where the function is fastest for the least money.

## 180: Why should the SQS visibility timeout be bigger than the Lambda timeout?

If a message becomes visible again while a function is still processing it, another invocation can pick it up, causing duplicate processing. AWS recommends a visibility timeout of at least 6 times the function timeout to also cover retries and batching windows.

## 181: How do you handle partial batch failures with SQS and Lambda?

Enable `ReportBatchItemFailures` on the event source mapping and return the IDs of failed messages, so only those are retried instead of the whole batch:

```js
export const handler = async (event) => {
  const batchItemFailures = [];
  for (const record of event.Records) {
    try {
      await processMessage(JSON.parse(record.body));
    } catch (err) {
      console.error({ err, messageId: record.messageId });
      batchItemFailures.push({ itemIdentifier: record.messageId });
    }
  }
  return { batchItemFailures };
};
```

Powertools' `BatchProcessor` does this for you.

## 182: How do you configure an SQS trigger in SAM with partial failures?

```yaml
Events:
  Queue:
    Type: SQS
    Properties:
      Queue: !GetAtt OrdersQueue.Arn
      BatchSize: 10
      MaximumBatchingWindowInSeconds: 5
      FunctionResponseTypes:
        - ReportBatchItemFailures
      ScalingConfig:
        MaximumConcurrency: 20
```

`MaximumConcurrency` caps how many concurrent invocations the queue can drive, protecting downstream systems.

## 183: What is maximum concurrency for SQS event sources?

It limits how many concurrent Lambda invocations a single SQS event source can create (from 2 to 1,000). It's better than reserved concurrency for this purpose because it doesn't cause throttling that returns messages to the queue. Use it to protect databases or APIs from too much parallel load.

## 184: How do you handle failures in stream sources like Kinesis or DynamoDB Streams?

A failing record blocks its shard because records are processed in order. Configure `BisectBatchOnFunctionError` to split batches and find the bad record, `MaximumRetryAttempts` and `MaximumRecordAgeInSeconds` to stop retrying forever, an on-failure destination to save details of skipped records, and `ReportBatchItemFailures` to checkpoint correctly.

## 185: What is IteratorAge and why alert on it?

IteratorAge is how old the last record read from a stream is when Lambda gets it. A growing IteratorAge means the function is falling behind (too slow, erroring or throttled). It's the key health metric for Kinesis and DynamoDB Streams consumers.

## 186: How do you make a Lambda function idempotent with Powertools?

```js
import { makeIdempotent } from "@aws-lambda-powertools/idempotency";
import { DynamoDBPersistenceLayer } from "@aws-lambda-powertools/idempotency/dynamodb";

const persistenceStore = new DynamoDBPersistenceLayer({
  tableName: process.env.IDEMPOTENCY_TABLE,
});

const processOrder = async (event) => {
  return await createOrder(event.orderId, event.items);
};

export const handler = makeIdempotent(processOrder, { persistenceStore });
```

It stores a hash of the input with the result in DynamoDB and returns the saved result for duplicates within the expiry window.

## 187: How do you handle retries for async Lambda invocations?

Configure `MaximumRetryAttempts` (0-2) and `MaximumEventAgeInSeconds` in the function's event invoke config, and add an on-failure destination. Make the function idempotent since retries can happen. For more control, put an SQS queue in between.

```yaml
EventInvokeConfig:
  MaximumRetryAttempts: 1
  MaximumEventAgeInSeconds: 3600
  DestinationConfig:
    OnFailure:
      Type: SQS
      Destination: !GetAtt FailedEventsQueue.Arn
```

## 188: How do you replay messages from a DLQ?

For SQS, use the DLQ redrive feature (console, `StartMessageMoveTask` API) to move messages back to the source queue after fixing the bug. For Lambda destinations, write a small script that reads failed events and re-invokes or re-publishes them. Make sure the handler is idempotent before replaying.

## 189: How do you structure IAM for many Lambda functions?

Give each function its own role with only its permissions. Use SAM policy templates or CDK grant methods (`table.grantReadData(fn)`) to keep policies tight. Use permission boundaries if developers create roles. Avoid one shared role with wide permissions for all functions.

## 190: What are CDK grant methods?

CDK constructs have methods that create least-privilege IAM policies for you:

```ts
const table = new dynamodb.Table(this, "Orders", {/* ... */});
const fn = new NodejsFunction(this, "CreateOrder", { entry: "src/create.ts" });

table.grantWriteData(fn);
queue.grantSendMessages(fn);
bucket.grantRead(fn, "uploads/*");
```

It's much easier than writing IAM JSON by hand.

## 191: How do you scope IAM to specific DynamoDB items or S3 prefixes?

Use resource ARNs with paths and condition keys. For S3, restrict to `arn:aws:s3:::bucket/uploads/*`. For DynamoDB, use `dynamodb:LeadingKeys` to limit access to items whose partition key matches a value, such as a tenant ID. This is useful for multi-tenant isolation.

## 192: What is IAM Access Analyzer's role in serverless security?

It can generate least-privilege policies from CloudTrail activity (what the function actually used), find resources shared outside your account, and validate policies for errors. It helps tighten wide permissions after a function has been running for a while.

## 193: How do you secure function URLs?

Use `AuthType: AWS_IAM` so only signed requests from allowed principals can call it, or put CloudFront in front with Origin Access Control for Lambda function URLs. With `NONE`, anyone on the internet can call it, so you must do auth inside the function (like checking a webhook signature).

## 194: How do you validate webhook signatures in a Lambda?

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export const handler = async (event) => {
  const signature = event.headers["x-signature"] ?? "";
  const expected = createHmac("sha256", process.env.WEBHOOK_SECRET)
    .update(event.body ?? "")
    .digest("hex");

  const ok =
    signature.length === expected.length &&
    timingSafeEqual(Buffer.from(signature), Buffer.from(expected));

  if (!ok) return { statusCode: 401, body: "bad signature" };
  return { statusCode: 200, body: "ok" };
};
```

Use the raw body, not a re-serialized one, and constant-time comparison.

## 195: How do you load secrets efficiently in a Node.js Lambda?

Load them once and cache in memory with a TTL, so warm invocations don't call Secrets Manager every time:

```js
import { getSecret } from "@aws-lambda-powertools/parameters/secrets";

export const handler = async () => {
  const apiKey = await getSecret("prod/stripe-key", { maxAge: 300 });
  // ...
};
```

Powertools caches for `maxAge` seconds. You can also fetch at init with top-level `await`.

## 196: How do you encrypt environment variables with a customer managed KMS key?

Set `KmsKeyArn` on the function. Lambda encrypts env vars at rest with that key and decrypts them at init. The execution role needs `kms:Decrypt` on the key. For extra protection, encrypt sensitive values client-side and decrypt in code, though using Secrets Manager is simpler.

## 197: What is code signing for Lambda?

Code signing lets you require that deployed packages are signed by trusted publishers using AWS Signer. Lambda checks the signature on deploy and rejects or warns about unsigned or changed code. It protects against tampered artifacts in the pipeline.

## 198: How do you deploy a Lambda with gradual traffic shifting using SAM?

```yaml
ApiFunction:
  Type: AWS::Serverless::Function
  Properties:
    AutoPublishAlias: live
    DeploymentPreference:
      Type: Linear10PercentEvery1Minute
      Alarms:
        - !Ref ApiErrorAlarm
        - !Ref ApiLatencyAlarm
      Hooks:
        PreTraffic: !Ref PreTrafficCheckFunction
```

SAM creates a CodeDeploy app. It shifts the alias weight step by step and rolls back if an alarm fires or the pre-traffic hook fails.

## 199: What is a CodeDeploy pre-traffic hook?

It's a Lambda function CodeDeploy calls before shifting traffic to the new version. It can run smoke tests against the new version directly and must report success or failure to CodeDeploy:

```js
import {
  CodeDeployClient,
  PutLifecycleEventHookExecutionStatusCommand,
} from "@aws-sdk/client-codedeploy";

const cd = new CodeDeployClient({});

export const handler = async (event) => {
  let status = "Succeeded";
  try {
    await runSmokeTests(process.env.NEW_VERSION_ARN);
  } catch {
    status = "Failed";
  }
  await cd.send(
    new PutLifecycleEventHookExecutionStatusCommand({
      deploymentId: event.DeploymentId,
      lifecycleEventHookExecutionId: event.LifecycleEventHookExecutionId,
      status,
    }),
  );
};
```

## 200: How do you do canary deploys with the Serverless Framework?

The community `serverless-plugin-canary-deployments` plugin configures CodeDeploy traffic shifting with aliases, alarms and hooks, similar to SAM's `DeploymentPreference`. Check that the plugin supports v4 before relying on it, or manage aliases and CodeDeploy in raw CloudFormation resources.

## 201: How do you roll back a Lambda deployment quickly?

If you use aliases, point the alias back to the previous version (`aws lambda update-alias --function-version 41`), which is instant. With CodeDeploy, stop the deployment and it rolls back. With a CloudFormation-only setup, redeploy the previous commit. Keep old versions published so you can switch.

## 202: Why use aliases for event sources instead of $LATEST?

If event sources point to `$LATEST`, every deploy affects all traffic immediately with no gradual rollout or easy rollback. Pointing them to an alias (like `live`) lets you shift traffic between versions and roll back by moving the alias.

## 203: How do you clean up old Lambda versions?

Every publish keeps a version, and they count against the code storage limit (75 GB per region by default). Delete old versions that aren't referenced by an alias, with a scheduled cleanup job, a Serverless Framework plugin like `serverless-prune-plugin`, or a script. Keep a few recent ones for rollback.

## 204: How do you configure provisioned concurrency on a schedule?

Use Application Auto Scaling scheduled actions to raise provisioned concurrency before known peaks and lower it after:

```bash
aws application-autoscaling put-scheduled-action \
  --service-namespace lambda \
  --resource-id function:orders-api:live \
  --scalable-dimension lambda:function:ProvisionedConcurrency \
  --scheduled-action-name morning-peak \
  --schedule "cron(0 7 * * ? *)" \
  --scalable-target-action MinCapacity=20,MaxCapacity=20
```

You can also use target tracking on provisioned concurrency utilization.

## 205: When is provisioned concurrency worth the cost?

When the endpoint is latency-sensitive, cold starts are noticeable (heavy init), and traffic is steady enough that provisioned environments are well used. If utilization is high, provisioned concurrency can even be cheaper than on-demand because its duration price is lower. For spiky, rare traffic it usually isn't worth it.

## 206: Does SnapStart work for Node.js Lambda functions?

No. As of late 2026, Lambda SnapStart supports Java, Python and .NET runtimes, not Node.js. For Node.js, you reduce cold starts with smaller bundles, less init work, more memory and provisioned concurrency.

## 207: What is the "warmer" pattern and why is it discouraged?

Warmers invoke a function on a schedule (like every 5 minutes) to keep environments warm. It only keeps a few environments warm, doesn't help at traffic spikes, adds cost and noise, and Lambda doesn't guarantee reuse. Provisioned concurrency is the supported way to avoid cold starts.

## 208: How does Lambda scale under sudden load?

Each function can scale by up to 1,000 concurrent executions every 10 seconds, up to the account's concurrency limit, independently of other functions. Before 2023 there was a regional burst limit; the newer model scales faster per function. Downstream systems often become the bottleneck before Lambda does.

## 209: How do you protect a database from Lambda scaling too fast?

Use reserved concurrency or SQS maximum concurrency to cap parallel invocations, put a queue in front of database writes, use RDS Proxy for connection pooling, and set database connection limits per function. Load test to find safe limits.

## 210: How do you use a Postgres connection correctly in Lambda?

Create one connection (or a pool of size 1) outside the handler and reuse it across warm invocations. Handle broken connections by reconnecting.

```js
import pg from "pg";

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 1,
  idleTimeoutMillis: 60_000,
});

export const handler = async (event) => {
  const { rows } = await pool.query(
    "SELECT id, status FROM orders WHERE id = $1",
    [event.id],
  );
  return rows[0] ?? null;
};
```

With high concurrency, connect through RDS Proxy.

## 211: What is the RDS Data API?

The Data API lets you run SQL against Aurora (PostgreSQL and MySQL) over HTTPS with IAM auth, without managing connections. It's a good fit for Lambda since there are no connection limits to worry about, but it adds per-call latency and has limits on result size.

## 212: How do you set up IAM database authentication with RDS Proxy?

Enable IAM auth on the proxy, give the function's role `rds-db:connect` for the proxy's resource ID and user, and generate an auth token in code with the RDS signer from the SDK, then connect with TLS using the token as the password. No database password is stored in the function.

## 213: How do you monitor RDS Proxy and database connections from Lambda?

Watch `DatabaseConnections`, `ClientConnections`, `DatabaseConnectionsCurrentlySessionPinned` (pinning reduces pooling efficiency) and query latency in CloudWatch. Pinning happens when sessions use features like temporary tables or certain `SET` statements, so avoid those.

## 214: How do you structure logs for Lambda functions?

Use JSON logs with consistent fields: level, message, service, function name, request ID, cold start flag, trace ID and business IDs. Powertools Logger or Lambda's JSON log format do most of this. Avoid logging full events with personal data; log what you need to debug.

## 215: How do you add correlation IDs across Lambda functions?

Pick an ID from the incoming request (like an `x-correlation-id` header or API Gateway request ID), add it to every log line, and pass it to downstream calls and messages (headers, message attributes). Powertools Logger can extract it with `correlationIdSearchFn`. OpenTelemetry trace IDs do the same job automatically.

## 216: How do you query Lambda logs with CloudWatch Logs Insights?

```
fields @timestamp, level, message, orderId
| filter level = "ERROR"
| sort @timestamp desc
| limit 50
```

With JSON logs, fields are discovered automatically. You can query several log groups at once, which helps for multi-function apps.

## 217: How do you emit custom metrics from Lambda cheaply?

Use the CloudWatch Embedded Metric Format (EMF): write a specially structured JSON log line, and CloudWatch extracts metrics from it asynchronously, with no API calls in the request path. Powertools Metrics writes EMF for you:

```js
import { Metrics, MetricUnit } from "@aws-lambda-powertools/metrics";

const metrics = new Metrics({ namespace: "Shop", serviceName: "orders" });

export const handler = async (event) => {
  metrics.addMetric("OrderCreated", MetricUnit.Count, 1);
  metrics.addMetadata("orderId", event.orderId);
  metrics.publishStoredMetrics();
};
```

## 218: Why avoid calling PutMetricData from Lambda for every request?

It adds latency and an API call (with cost and throttling limits) to every invocation. EMF writes metrics through logs instead, which is asynchronous and cheaper. Be careful with dimensions in EMF: each unique dimension combination is a separate custom metric with its own cost.

## 219: How do you trace a Lambda with OpenTelemetry?

Add the ADOT or OpenTelemetry Lambda layer, set `AWS_LAMBDA_EXEC_WRAPPER=/opt/otel-handler` (the layer's wrapper), and configure the exporter endpoint (for example to the collector extension or CloudWatch's OTLP endpoint). Auto-instrumentation creates spans for the invocation and SDK or HTTP calls. Or enable Application Signals, which sets this up for you.

## 220: What is the OpenTelemetry Lambda layer?

It's a set of layers from the OpenTelemetry project (and AWS's ADOT version) that add the OTel SDK and auto-instrumentation for Node.js, plus an optional Collector extension that receives spans locally and exports them after the invocation, so the function doesn't wait on the network. It adds some cold start time.

## 221: How do you keep tracing context across SQS or EventBridge?

OTel and X-Ray propagate context through message attributes for SQS and SNS when instrumentation is on. For EventBridge, you may need to pass trace context in the event detail manually. On the consumer side, the span should link to (or be a child of) the producer span. Batches use span links since one invocation handles many messages.

## 222: How do you trace a Lambda with Powertools Tracer?

```js
import { Tracer } from "@aws-lambda-powertools/tracer";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";

const tracer = new Tracer({ serviceName: "orders" });
const ddb = tracer.captureAWSv3Client(new DynamoDBClient({}));

export const handler = async (event) => {
  tracer.putAnnotation("orderId", event.orderId);
  return ddb.send(/* ... */);
};
```

Powertools Tracer uses X-Ray. For OpenTelemetry, use the OTel layer instead.

## 223: How do you build a CloudWatch dashboard for a serverless app in IaC?

Define an `AWS::CloudWatch::Dashboard` resource with widgets for Lambda invocations, errors, duration, throttles and concurrency, API Gateway 4xx, 5xx and latency, SQS queue depth and message age, and DynamoDB throttles. CDK has higher-level constructs, and libraries like `cdk-monitoring-constructs` create standard dashboards and alarms for you.

## 224: What alarms do you set for an SQS-driven Lambda?

`ApproximateAgeOfOldestMessage` on the source queue (work is delayed), `ApproximateNumberOfMessagesVisible` on the DLQ (failures), Lambda `Errors` and `Throttles`, and `Duration` near the timeout. Oldest message age is the most user-relevant signal.

## 225: How do you alert on Lambda error rate instead of error count?

Use CloudWatch metric math:

```yaml
ErrorRateAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    ComparisonOperator: GreaterThanThreshold
    Threshold: 5
    EvaluationPeriods: 3
    Metrics:
      - Id: errors
        MetricStat:
          Metric:
            Namespace: AWS/Lambda
            MetricName: Errors
            Dimensions: [{ Name: FunctionName, Value: !Ref ApiFunction }]
          Period: 60
          Stat: Sum
        ReturnData: false
      - Id: invocations
        MetricStat:
          Metric:
            Namespace: AWS/Lambda
            MetricName: Invocations
            Dimensions: [{ Name: FunctionName, Value: !Ref ApiFunction }]
          Period: 60
          Stat: Sum
        ReturnData: false
      - Id: rate
        Expression: "IF(invocations > 0, 100 * errors / invocations, 0)"
        ReturnData: true
```

## 226: How do you test serverless apps against real AWS in CI?

Deploy an ephemeral stack per pull request or branch (with a unique stage name), run integration tests that call the real API and check side effects (DynamoDB items, queue messages), then delete the stack. It catches IAM, config and integration bugs that local tests miss.

## 227: How do you avoid name collisions with ephemeral stacks?

Include the stage or branch name in every resource name (`orders-pr-123`), avoid hardcoded physical names where possible (let CloudFormation generate them), keep stack names unique, and use separate AWS accounts for CI if possible. Clean up stacks when pull requests close.

## 228: Why use separate AWS accounts for environments?

Separate accounts for dev, staging and prod give strong isolation: a mistake in dev can't touch prod, IAM is simpler, limits (like concurrency) are separate, and costs are clear. AWS Organizations and IAM Identity Center make managing many accounts practical.

## 229: How do you share concurrency safely between many functions in one account?

All functions in a region share the account concurrency limit. A runaway function can starve others. Use reserved concurrency for critical functions (guaranteed) and for noisy ones (capped), request higher account limits, and split heavy workloads into separate accounts.

## 230: How do you handle API Gateway throttling?

API Gateway has account-level throttling (10,000 requests per second by default with a burst) and per-stage, per-route or per-usage-plan limits. Set route-level limits to protect backends, return 429 to clients, and monitor 429 counts. Request quota increases for big launches.

## 231: How do you add a custom domain to an HTTP API with IaC?

Create an ACM certificate, an `AWS::ApiGatewayV2::DomainName`, an `ApiMapping` to your API and stage, and a Route 53 alias record. SAM supports it in the `Domain` property of `AWS::Serverless::HttpApi`; the Serverless Framework uses the `serverless-domain-manager` plugin or raw resources.

## 232: How do you configure an HTTP API JWT authorizer in SAM?

```yaml
HttpApi:
  Type: AWS::Serverless::HttpApi
  Properties:
    Auth:
      DefaultAuthorizer: Jwt
      Authorizers:
        Jwt:
          IdentitySource: "$request.header.Authorization"
          JwtConfiguration:
            issuer: https://cognito-idp.eu-west-1.amazonaws.com/eu-west-1_abc123
            audience:
              - 3n4b5k6l7m8n9o0p
```

API Gateway validates the token's signature, issuer, audience and expiry before calling your function. Claims are available in `event.requestContext.authorizer.jwt.claims`.

## 233: When would you use a Lambda authorizer instead of a JWT authorizer?

When you need custom logic: API keys from your own database, tokens that aren't standard JWTs, extra checks like tenant status, or adding context for downstream functions. Cache authorizer results (by token) to reduce cost and latency.

## 234: How do you handle large payloads in serverless apps?

Lambda's synchronous payload limit is 6 MB, and async events are limited to 1 MB (raised from 256 KB in 2025). For bigger data, upload directly to S3 with presigned URLs and pass the S3 key in the event, or stream responses with response streaming.

## 235: How do you create a presigned S3 upload URL in Node.js?

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const s3 = new S3Client({});

export const handler = async (event) => {
  const key = `uploads/${crypto.randomUUID()}.pdf`;
  const url = await getSignedUrl(
    s3,
    new PutObjectCommand({
      Bucket: process.env.BUCKET,
      Key: key,
      ContentType: "application/pdf",
    }),
    { expiresIn: 300 },
  );
  return { statusCode: 200, body: JSON.stringify({ url, key }) };
};
```

The client uploads straight to S3, so the file never passes through Lambda.

## 236: What is Lambda response streaming?

Response streaming lets a function send its response in chunks as they're ready, improving time to first byte and allowing bigger responses. It works with function URLs and the Node.js runtime:

```js
export const handler = awslambda.streamifyResponse(
  async (event, responseStream) => {
    responseStream.setContentType("text/plain");
    for (const chunk of ["Hello ", "streaming ", "world"]) {
      responseStream.write(chunk);
    }
    responseStream.end();
  },
);
```

`awslambda` is a global provided by the runtime. API Gateway REST APIs also support streaming responses now.

## 237: How do you handle long-running tasks that exceed Lambda limits?

Break work into smaller steps with Step Functions (with Map for parallel items), use SQS to fan out chunks, or run the task on ECS Fargate or AWS Batch. Lambda durable functions (announced at re:Invent 2025) also let a function checkpoint and resume across long waits. Choose based on how long and how stateful the work is.

## 238: When should you choose Step Functions Express vs Standard workflows?

Standard workflows run up to one year, are exactly-once, have full execution history and are priced per state transition. Express workflows run up to 5 minutes, are at-least-once (async) or at-most-once (sync), are priced by duration and requests, and suit high-volume short workflows like processing events.

## 239: How do you call AWS services directly from Step Functions without Lambda?

Use SDK service integrations (`arn:aws:states:::aws-sdk:dynamodb:putItem`) or optimized integrations (like `arn:aws:states:::sqs:sendMessage`). It removes "glue" Lambdas that only call one API, reducing code, cold starts and cost. JSONata support makes data transformations easier too.

## 240: How do you deploy Step Functions with SAM?

```yaml
OrderWorkflow:
  Type: AWS::Serverless::StateMachine
  Properties:
    DefinitionUri: statemachine/order.asl.json
    DefinitionSubstitutions:
      ChargeFunctionArn: !GetAtt ChargeFunction.Arn
    Policies:
      - LambdaInvokePolicy:
          FunctionName: !Ref ChargeFunction
```

Keep the definition in a separate file, and use substitutions for ARNs.

## 241: How do you monitor Step Functions?

Watch `ExecutionsFailed`, `ExecutionsTimedOut`, `ExecutionThrottled` and execution duration metrics, set alarms on failures, enable logging to CloudWatch Logs (and X-Ray tracing) for debugging, and use the visual execution history in the console to see which step failed and why.

## 242: How do you handle EventBridge failures?

Configure retry policies and a DLQ on each rule target, so events that can't be delivered after retries are saved. Monitor `FailedInvocations` and DLQ depth. EventBridge also has archive and replay for re-sending past events after fixing a bug.

## 243: How do you define EventBridge rules in the Serverless Framework?

```yaml
functions:
  onOrderPaid:
    handler: src/onOrderPaid.handler
    events:
      - eventBridge:
          eventBus: shop-bus
          pattern:
            source:
              - shop.payments
            detail-type:
              - OrderPaid
```

## 244: How do you publish an event to EventBridge from Node.js?

```js
import {
  EventBridgeClient,
  PutEventsCommand,
} from "@aws-sdk/client-eventbridge";

const eb = new EventBridgeClient({});

export async function publishOrderPaid(order) {
  const res = await eb.send(
    new PutEventsCommand({
      Entries: [
        {
          EventBusName: "shop-bus",
          Source: "shop.payments",
          DetailType: "OrderPaid",
          Detail: JSON.stringify({ orderId: order.id, amount: order.total }),
        },
      ],
    }),
  );
  if (res.FailedEntryCount > 0) throw new Error("EventBridge publish failed");
}
```

Always check `FailedEntryCount`, since `PutEvents` can partly fail without throwing.

## 245: How do you handle schema changes for events between serverless services?

Version events (in `detail-type` or a `version` field), only add optional fields, use the EventBridge Schema Registry to document schemas, and make consumers tolerant of unknown fields. For breaking changes, publish a new event type and keep the old one until all consumers move.

## 246: What is the cost of API Gateway vs function URLs vs ALB for Lambda?

HTTP APIs cost about $1 per million requests, REST APIs more (about $3.50 per million plus features). Function URLs are free beyond Lambda costs. ALB has an hourly charge plus capacity units, which can be cheaper at very high steady traffic. Pick based on features needed (auth, throttling, WAF, custom domains) and volume.

## 247: How do you put CloudFront in front of a Lambda function URL securely?

Use CloudFront Origin Access Control (OAC) for Lambda function URLs with `AuthType: AWS_IAM`, so only CloudFront can invoke the URL. You get caching, WAF, custom domains and global edge entry while keeping the function private. For POST and PUT, clients must send a payload hash header for signing.

## 248: How do you add WAF protection to a serverless API?

Attach an AWS WAF web ACL to API Gateway REST APIs, CloudFront distributions or ALBs (HTTP APIs and function URLs don't support WAF directly, so put CloudFront in front). Use AWS managed rule groups, rate-based rules and bot control.

## 249: How do you run integration tests locally against AWS services?

Options: LocalStack (emulates many AWS services locally), DynamoDB Local, testcontainers for databases, or test against a real dev account. Emulators are fast and free but may differ from real behavior, so run some tests against real AWS in CI too.

## 250: What is LocalStack?

LocalStack is a tool that emulates AWS services (S3, SQS, DynamoDB, Lambda and many more) on your machine in Docker. You point the SDK at its endpoint. It's useful for fast local and CI tests, with the caveat that emulation isn't perfect.

## 251: How do you point the AWS SDK at LocalStack in tests?

```js
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";

const ddb = new DynamoDBClient({
  endpoint: process.env.AWS_ENDPOINT_URL ?? undefined,
  region: "us-east-1",
});
```

The SDK also reads `AWS_ENDPOINT_URL` (and service-specific ones like `AWS_ENDPOINT_URL_DYNAMODB`) automatically, so often you only need to set the env var in tests.

## 252: How do you keep Lambda functions testable?

Separate the handler (parsing the event, returning the response) from business logic (plain functions with simple inputs), inject clients or use small adapter modules you can mock, and avoid doing work at module load that needs real AWS access. Test business logic with fast unit tests and handlers with a few integration tests.

## 253: How do you handle configuration per environment in Lambda?

Use environment variables for non-secret settings set by IaC per stage, SSM Parameter Store for shared config, Secrets Manager for secrets, and AWS AppConfig for config that changes at runtime (feature flags, limits) without redeploying.

## 254: How do you use AWS AppConfig from Lambda?

Add the AppConfig Lambda extension layer, which polls and caches configuration, then read it from a local endpoint:

```js
const res = await fetch(
  "http://localhost:2772/applications/shop/environments/prod/configurations/flags",
);
const flags = await res.json();
```

AppConfig deploys config changes gradually with validation and automatic rollback on alarms.

## 255: How do you deploy Cloud Run functions with Terraform?

Use the `google_cloudfunctions2_function` resource (or `google_cloud_run_v2_service` with a function build), pointing to source in a Cloud Storage bucket, with build config (runtime, entry point), service config (memory, timeout, min and max instances, service account, secrets) and event triggers. Terraform handles IAM bindings too.

## 256: How do you control scaling for a Cloud Run function?

Set `--max-instances` to cap cost and protect downstream services, `--min-instances` to avoid cold starts, and `--concurrency` for requests per instance. With concurrency above 1, make sure your Node.js code is safe for concurrent requests (no per-request global state).

## 257: How do Cloud Run functions handle cold starts?

Cold starts happen when a new instance starts. Reduce them with min instances, startup CPU boost, small dependencies, lazy init, and higher concurrency so fewer instances are needed. Since one instance serves many requests, cold starts are usually less frequent than in Lambda.

## 258: How do you use Secret Manager with Cloud Run functions?

Reference secrets as environment variables or mounted files at deploy time (`--set-secrets`), or read them with the Secret Manager client in code. Mounted secrets as files with `latest` version update without redeploying for new instances. Grant the function's service account access only to the secrets it needs.

## 259: How do you trigger a Cloud Run function from Pub/Sub?

Deploy with an Eventarc trigger for Pub/Sub messages, and handle a CloudEvent:

```js
import functions from "@google-cloud/functions-framework";

functions.cloudEvent("onMessage", (cloudEvent) => {
  const data = Buffer.from(cloudEvent.data.message.data, "base64").toString();
  console.log("received", JSON.parse(data));
});
```

Throwing an error causes Pub/Sub to retry if retries are enabled; configure a dead-letter topic.

## 260: How do you do traffic splitting for Cloud Run functions?

Because functions are Cloud Run services, you can deploy a new revision with no traffic, tag it, test its URL, and shift traffic gradually with `gcloud run services update-traffic`. Rollback is moving traffic back to the previous revision.

## 261: How do you monitor Cloud Run functions?

Use Cloud Monitoring metrics (request count, latency, instance count, CPU and memory, container startup latency), Cloud Logging with structured logs, Cloud Trace (or OpenTelemetry to any backend), and Error Reporting, which groups exceptions from logs automatically. Set alerting policies on error rate and latency.

## 262: How do you give a Cloud Run function access to Firestore or Cloud SQL?

Grant its service account the needed roles (`roles/datastore.user`, `roles/cloudsql.client`). For Cloud SQL, use the Cloud SQL connector or built-in Cloud SQL connection support, with IAM database authentication if possible. Keep connection pools small and consider concurrency per instance.

## 263: What is Workload Identity Federation and why use it for deploys to Google Cloud?

It lets external identities (like GitHub Actions OIDC tokens) get short-lived Google Cloud credentials without service account keys. CI can deploy functions safely with no long-lived JSON key stored as a secret.

## 264: How do you deploy to Google Cloud from GitHub Actions?

```yaml
permissions:
  id-token: write
  contents: read
steps:
  - uses: actions/checkout@v4
  - uses: google-github-actions/auth@v2
    with:
      workload_identity_provider: projects/123/locations/global/workloadIdentityPools/gh/providers/github
      service_account: deployer@my-project.iam.gserviceaccount.com
  - uses: google-github-actions/setup-gcloud@v2
  - run: gcloud run deploy orders --source . --function createOrder --base-image nodejs22 --region europe-west1
```

## 265: How do you reduce cost for a high-traffic Lambda API?

Right-size memory, move to arm64, cut duration (faster code, fewer downstream calls, caching), use HTTP API over REST API, cache at CloudFront, batch work where possible, keep logs short with retention, and consider moving very steady, high-volume parts to containers. Compute Savings Plans also cover Lambda.

## 266: How do you estimate Lambda cost?

Cost ≈ requests × price per request + (memory in GB × duration in seconds × invocations) × price per GB-second, plus INIT time, provisioned concurrency, ephemeral storage and related services (API Gateway, CloudWatch Logs, data transfer). The AWS Pricing Calculator helps. Often CloudWatch Logs and API Gateway cost more than Lambda itself.

## 267: Why can CloudWatch Logs cost more than Lambda?

Ingestion is priced per GB (around $0.50/GB for standard logs in many regions), and verbose logging (full events, debug logs) on high-traffic functions adds up fast. Use log levels, JSON logging with level filtering, sampling of debug logs, retention limits and the cheaper Infrequent Access log class where it fits.

## 268: What is the CloudWatch Logs Infrequent Access class?

It's a cheaper log group class with lower ingestion price but fewer features (no metric filters, subscriptions or Live Tail, but Logs Insights works). It suits logs you rarely query, like debug or audit logs from serverless apps.

## 269: How do you ship Lambda logs to a third-party tool?

Options: CloudWatch Logs subscription filters to Kinesis Firehose or a Lambda forwarder, a vendor Lambda extension that sends logs directly (skipping CloudWatch, possibly with `logs:CreateLogGroup` denied to avoid double costs), or the Telemetry API used by extensions. Extensions cut latency but add cold start time.

## 270: What is the Lambda Telemetry API?

It's an API for extensions to subscribe to platform events, function logs and extension logs as a stream, instead of reading from CloudWatch. Monitoring vendors use it to collect logs and platform metrics (like init and invoke durations) and send them to their backends.

## 271: How do you debug a Lambda function that works locally but fails in AWS?

Check the CloudWatch logs for the exact error, verify IAM permissions (AccessDenied), environment variables, handler path, runtime version and architecture, bundle contents (missing modules or native binaries), VPC settings (no internet or endpoint access), timeouts and memory. Reproduce with `sam local invoke` using the real event.

## 272: How do you debug "Task timed out" errors?

Find where time is spent with traces or timing logs. Common causes: waiting on a network call with no timeout (VPC without NAT or endpoints, slow third-party API), database connections hanging, an unresolved promise, or too little CPU at low memory. Add timeouts to all outgoing calls and increase memory to test.

## 273: How do you add timeouts to AWS SDK and fetch calls in Lambda?

```js
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { NodeHttpHandler } from "@smithy/node-http-handler";

const ddb = new DynamoDBClient({
  requestHandler: new NodeHttpHandler({
    connectionTimeout: 1000,
    requestTimeout: 2000,
  }),
  maxAttempts: 3,
});

const res = await fetch(url, { signal: AbortSignal.timeout(2000) });
```

Keep the total of retries and timeouts below the function timeout.

## 274: How do you stop work before Lambda times out?

Check `context.getRemainingTimeInMillis()` in loops and stop gracefully, saving progress (for example, returning unprocessed items or re-queuing them):

```js
export const handler = async (event, context) => {
  for (const item of event.items) {
    if (context.getRemainingTimeInMillis() < 5000) {
      await requeue(event.items.slice(event.items.indexOf(item)));
      break;
    }
    await process(item);
  }
};
```

## 275: How do you handle VPC Lambda access to AWS services without NAT costs?

Create VPC endpoints: gateway endpoints for S3 and DynamoDB (free), interface endpoints for others like Secrets Manager, SQS and STS (hourly plus data cost, but often cheaper than NAT at volume). Make sure security groups allow HTTPS to the endpoints.

## 276: How do you organize a serverless monorepo?

Group by service with each having its own IaC file, handlers and tests, plus shared packages for common utilities (logging, middleware, types) managed with npm workspaces. Use path filters in CI to deploy only changed services. Keep shared code small and versioned to avoid deploying everything on every change.

## 277: What is Middy?

Middy is a middleware engine for Node.js Lambda handlers. You wrap a handler and add middleware for JSON body parsing, validation, error handling, CORS, secrets loading and more. Powertools integrates with Middy.

```js
import middy from "@middy/core";
import httpJsonBodyParser from "@middy/http-json-body-parser";
import httpErrorHandler from "@middy/http-error-handler";

const baseHandler = async (event) => ({
  statusCode: 200,
  body: JSON.stringify(event.body),
});

export const handler = middy(baseHandler)
  .use(httpJsonBodyParser())
  .use(httpErrorHandler());
```

## 278: How do you validate input events in Lambda?

Validate with a schema library (Zod, Valibot, JSON Schema with Ajv) at the start of the handler, and return a 400 for invalid HTTP input or send bad messages to a DLQ. Powertools has a Parser utility with Zod schemas for common AWS events.

```js
import { z } from "zod";

const Order = z.object({
  id: z.string(),
  items: z.array(
    z.object({ sku: z.string(), qty: z.number().int().positive() }),
  ),
});

export const handler = async (event) => {
  const parsed = Order.safeParse(JSON.parse(event.body ?? "{}"));
  if (!parsed.success)
    return { statusCode: 400, body: JSON.stringify(parsed.error.issues) };
  // ...
};
```

## 279: How do you handle errors consistently in serverless HTTP APIs?

Use a shared error handler (middleware) that maps known errors to status codes (400, 404, 409) and unknown errors to 500 with a generic message, logs the full error with request ID, and returns a consistent JSON error shape. Don't leak stack traces to clients.

## 280: How do you version a serverless API?

Use path versioning (`/v1/orders`) or separate stages or APIs per major version, keep old versions running while clients migrate, and use API Gateway stages or route-level integrations to send each version to the right function. Track usage of old versions before removing them.

## 281: How do you handle database migrations in a serverless pipeline?

Run migrations as a separate step before deploying function code: a CI job, a CloudFormation custom resource Lambda, or a one-off task. Make them backward compatible so old and new function versions work during traffic shifting. For DynamoDB, "migrations" are usually code that handles both item shapes plus backfill jobs.

## 282: What is a CloudFormation custom resource?

A custom resource calls a Lambda function during stack create, update and delete, so you can run custom logic like seeding data, running migrations or calling external APIs. The function must send a response to CloudFormation, or the stack will hang until it times out. CDK's `Provider` framework makes them easier to write.

## 283: How do you avoid stuck CloudFormation stacks with custom resources?

Always send a response (success or failure) to the presigned URL, even on errors, using try/finally. Handle Delete events quickly and safely. Set timeouts. Libraries like `cfn-response` or CDK's custom resource provider framework handle much of this.

## 284: How do you safely update a DynamoDB table in CloudFormation?

Some property changes (like key schema or table name) replace the table, which deletes data. Use `DeletionPolicy: Retain` and `UpdateReplacePolicy: Retain`, review changesets for "Replacement: True", and enable point-in-time recovery and deletion protection on production tables.

## 285: How do you protect production data in serverless stacks?

Enable deletion protection and PITR on DynamoDB, versioning and Object Lock where needed on S3, `Retain` policies on stateful resources, separate stateful resources into their own stacks that rarely change, and restrict who can delete stacks in production with IAM or SCPs.

## 286: Why separate stateful and stateless resources into different stacks?

Stateless resources (functions, APIs) change often; stateful ones (tables, buckets) rarely. Keeping them apart means a bad deploy or stack deletion of the app stack can't touch data, and app stacks can be torn down and rebuilt freely. Pass table names and ARNs between stacks through SSM or exports.

## 287: How do you handle CloudFormation stack rollback failures?

If an update fails and the rollback also fails (`UPDATE_ROLLBACK_FAILED`), fix the cause (often a resource changed outside CloudFormation) and use `ContinueUpdateRollback`, optionally skipping stuck resources. Prevent it by avoiding manual changes and using changesets.

## 288: How do you speed up serverless deployments?

Deploy only changed services, split large stacks, use `sam sync` or `serverless deploy function` in dev only, cache dependencies and builds in CI, avoid unnecessary resource replacements, and keep packages small. In production, full CloudFormation deploys are worth the time for safety.

## 289: How do you manage multiple Lambda regions?

Deploy the same stack to each region with region parameters, using CDK stages, StackSets, or a CI matrix over regions. Keep per-region resources (tables with global tables, buckets with replication) consistent, and roll out region by region. Use region-aware config and DNS routing (Route 53 latency or failover records).

## 290: How do you handle time zones and cron in serverless schedules?

EventBridge Scheduler supports time zones (`ScheduleExpressionTimezone`), so you can schedule "9 AM in Berlin" and get correct daylight saving behavior. The older EventBridge rules only support UTC. Make jobs idempotent since schedules can, rarely, run more than once.

## 291: What is EventBridge Scheduler and how is it different from scheduled rules?

Scheduler is a newer service for creating millions of one-time or recurring schedules with time zones, flexible time windows, retries and DLQs, targeting many AWS services. Scheduled rules are older, UTC-only and limited in number. Prefer Scheduler for new work; SAM's `ScheduleV2` event uses it.

## 292: How do you build a fan-out pattern serverlessly?

Publish one event to SNS or EventBridge with several subscribers (SQS queues, Lambdas), or have a Lambda split a big job into many SQS messages processed in parallel, or use Step Functions Distributed Map for large datasets in S3. Aggregate results with a table or a final step.

## 293: What is Step Functions Distributed Map?

Distributed Map runs a sub-workflow for each item in a large dataset (like millions of S3 objects or CSV rows) with high parallelism (up to 10,000 concurrent child workflows), batching and failure tolerance settings. It's a serverless way to do large batch processing.

## 294: How do you secure the CI/CD role that deploys serverless stacks?

Use OIDC federation, scope the role to deploy only specific stacks (CloudFormation actions on certain stack names), use a CloudFormation execution role (passed with `--role-arn`) so the CI role itself has minimal rights, require branch and environment conditions in the trust policy, and log all deploys in CloudTrail.

## 295: What is a CloudFormation service role?

It's an IAM role that CloudFormation assumes to create and update resources, instead of using the caller's permissions. The deploying user or CI only needs permission to call CloudFormation and pass that role. It limits what a compromised CI role can do directly.

## 296: How do you scan serverless IaC for security issues?

Run tools like cfn-lint, cfn-guard, Checkov or Trivy on SAM and CloudFormation templates, and use `sam validate --lint`. They flag wildcard IAM policies, public buckets, missing encryption and similar issues. Run them in CI on every pull request.

## 297: How do you scan Lambda dependencies for vulnerabilities?

Run `npm audit`, Dependabot or Snyk on the repo, scan container images with Trivy or ECR scanning, and enable Amazon Inspector for Lambda, which scans deployed functions' packages and code for known vulnerabilities continuously.

## 298: What is Amazon Inspector for Lambda?

Inspector scans Lambda functions and layers for vulnerable dependencies (standard scanning) and can also scan code for issues like injection or hardcoded secrets (code scanning). Findings show up in Inspector and Security Hub, and it rescans when new CVEs appear.

## 299: How do you apply runtime upgrades across many functions?

Find functions by runtime (`aws lambda list-functions` or AWS Config), update the runtime in IaC templates (Globals or a shared config), run tests on the new runtime, and roll out with traffic shifting. AWS Health notifications warn about deprecations. For Node 24, also check for callback-style handlers that must be rewritten.

## 300: How do you find which functions still use a deprecated runtime?

```bash
aws lambda list-functions --query "Functions[?Runtime=='nodejs20.x'].FunctionName" --output table
```

Run it in each region, or use AWS Config rules, Trusted Advisor or the Lambda console's runtime filter across accounts with AWS Organizations.

# Advanced Questions (301-450)

## 301: How does Lambda run your code under the hood?

Lambda runs each execution environment in a Firecracker micro VM on a worker host. The environment includes a minimal Linux (Amazon Linux 2023 for current runtimes), the runtime (Node.js), your code and layers, and extensions. A runtime client polls the local Runtime API for the next event, calls your handler and posts the result back. Micro VMs give strong isolation between customers with fast startup.

## 302: What is the Lambda Runtime API?

It's a local HTTP API inside the execution environment. The runtime calls `GET /runtime/invocation/next` to get the next event, then `POST /runtime/invocation/{requestId}/response` or `/error`. Custom runtimes and the Runtime Interface Client use it. Extensions use the separate Extensions API and Telemetry API.

## 303: How does Lambda decide to reuse or create execution environments?

When a request arrives, Lambda sends it to an idle warm environment for that function version if one exists; otherwise it creates a new one (cold start). Environments are kept for a while after use but can be removed anytime, for example for host maintenance, and are recycled after some hours even when busy. You can't control this; design for both cases.

## 304: Why do cold starts often cluster after deploys?

A new version has no warm environments, so the first wave of traffic after a deploy (or after traffic shifting to a new version) creates many new environments at once. With gradual traffic shifting, cold starts spread over time. Provisioned concurrency on the new version, set before shifting, avoids them.

## 305: How does provisioned concurrency interact with aliases and deployments?

Provisioned concurrency is attached to a version or alias. When you publish a new version and move the alias, Lambda must initialize provisioned environments for the new version before they're ready, which takes time. SAM and CodeDeploy wait for provisioned concurrency to be ready before shifting traffic. During weighted shifts, provisioned concurrency is split by weight.

## 306: How do you profile and optimize the INIT phase of a Node.js Lambda?

Measure `Init Duration`, then profile module loading: run the bundle locally with `node --cpu-prof` on a script that only imports the handler, or log timestamps around imports. Look for heavy modules loaded eagerly (SDKs, ORMs, validation schemas compiled at startup). Lazy-load modules used only on some paths, bundle with tree shaking, and move rare setup into the handler with caching.

## 307: How do you lazy-load a heavy module in a Lambda?

```js
let pdfLib;

export const handler = async (event) => {
  if (event.type === "pdf") {
    pdfLib ??= await import("pdf-lib");
    return makePdf(pdfLib, event);
  }
  return handleNormal(event);
};
```

The import cost is paid only on invocations that need it, and the module is cached for later warm invocations.

## 308: What is the trade-off between init-time and handler-time work now that INIT is billed?

Before August 2025, on-demand INIT time was mostly free (up to 10 seconds), so teams pushed work into init. Now INIT is billed like duration, so init work still saves time on warm invocations but isn't free. The rule stays: do in init what every invocation needs, lazy-load what only some need, and keep init lean.

## 309: How does memory size affect cold start time?

CPU scales with memory, and INIT runs with the same CPU share. A function at 128 MB gets a small fraction of a vCPU, so loading and parsing a big bundle is slow. Raising memory to 512 MB-1,769 MB often cuts init time a lot. Because of billing per GB-second, this can cost about the same.

## 310: What is Lambda Managed Instances?

Announced in late 2025, Lambda Managed Instances lets you run Lambda functions on EC2 instances in your account that Lambda manages, choosing instance types (including Graviton and specialized hardware) and using EC2 pricing models like Savings Plans. Each environment can handle multiple concurrent requests. It targets steady, high-volume workloads where standard Lambda is expensive, while keeping the Lambda programming model.

## 311: How does multi-concurrency in Lambda Managed Instances change how you write Node.js handlers?

When one environment handles several requests at once, global state is shared between concurrent requests, not just sequential ones. You must avoid per-request globals, make shared clients and caches safe for concurrent use, size connection pools for concurrency, and use request-scoped context (like `AsyncLocalStorage`) for logging. It's closer to writing a normal Node.js server.

## 312: What are Lambda durable functions?

Durable functions, launched at re:Invent 2025, let a Lambda function run multi-step workflows in code with checkpoints. Using an SDK, steps are recorded so that after a failure or a long wait (up to a year) the function resumes from the last checkpoint instead of starting over, and you don't pay for compute while it waits. They support Node.js 22 and 24 and Python, and compete with Step Functions for code-first workflows.

## 313: When would you pick Step Functions over durable functions or the reverse?

Step Functions: visual workflows, many direct AWS service integrations without code, strong audit history, and teams that like declarative definitions. Durable functions: workflows written as normal code in Node.js, easier local reasoning and testing, and complex branching logic. Both handle retries and long waits. Choose based on team preference, integration needs and operations tooling.

## 314: How would you design a serverless platform for 100 development teams?

Give teams a paved road: templates (SAM, CDK constructs or Serverless Framework configs) with logging, tracing, metrics, alarms and least-privilege IAM built in; one AWS account per team per environment through Control Tower; shared CI workflows with OIDC; standard deployment with traffic shifting and automatic rollback; central observability through OpenTelemetry; guardrails with SCPs, cfn-guard and Config rules; and cost reports per team.

## 315: How do you build reusable CDK constructs for serverless best practices?

Create an internal library with constructs like `StandardFunction` that sets runtime, arm64, memory defaults, JSON logging, log retention, tracing, environment conventions, alarms and dashboards, and grants. Publish it as a versioned npm package and let teams upgrade with Renovate. Add `cdk-nag` checks to enforce rules.

```ts
export class StandardFunction extends NodejsFunction {
  constructor(scope: Construct, id: string, props: NodejsFunctionProps) {
    super(scope, id, {
      runtime: Runtime.NODEJS_24_X,
      architecture: Architecture.ARM_64,
      memorySize: 1024,
      loggingFormat: LoggingFormat.JSON,
      tracing: Tracing.ACTIVE,
      ...props,
    });
    this.metricErrors().createAlarm(this, "Errors", {
      threshold: 1,
      evaluationPeriods: 3,
    });
  }
}
```

## 316: What is cdk-nag?

cdk-nag is a library that checks CDK apps against rule packs (AWS Solutions, HIPAA, NIST and others) during synthesis and reports problems like wildcard IAM policies, unencrypted resources or missing logging. You can suppress specific findings with a documented reason. It brings policy checks into the developer's workflow.

## 317: How do you enforce organization-wide guardrails for serverless?

Service control policies (deny disabling CloudTrail, deny public Lambda URLs with `lambda:FunctionUrlAuthType`, restrict regions), AWS Config rules (runtime versions, tracing on, functions in VPC where required), Lambda code signing configs, IAM permission boundaries for developer-created roles, and pre-deploy checks with cfn-guard or Checkov.

## 318: How do you prevent public Lambda function URLs across an organization?

Use an SCP that denies creating or updating function URLs with `AuthType` `NONE`:

```json
{
  "Effect": "Deny",
  "Action": [
    "lambda:CreateFunctionUrlConfig",
    "lambda:UpdateFunctionUrlConfig"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": { "lambda:FunctionUrlAuthType": "NONE" }
  }
}
```

Allow exceptions through a specific role or OU if some public webhooks are needed.

## 319: What are permission boundaries and why use them for Lambda roles?

A permission boundary sets the maximum permissions an IAM role can have. If developers or pipelines can create roles for their functions, you require a boundary on every role they create, so even a mistakenly broad policy can't exceed the boundary. It allows self-service without giving away admin rights.

## 320: How do you design IAM for a multi-tenant serverless SaaS?

Options: account per tenant (strongest isolation), stack per tenant, or shared resources with tenant isolation through dynamic IAM. In the shared model, the function assumes a role with session tags (`tenantId`) and policies use `${aws:PrincipalTag/tenantId}` in conditions, such as `dynamodb:LeadingKeys`, so code can only access that tenant's data even if it has a bug.

## 321: How do you implement tenant isolation with session tags in Node.js?

```js
import { STSClient, AssumeRoleCommand } from "@aws-sdk/client-sts";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";

const sts = new STSClient({});

export async function tenantDynamo(tenantId) {
  const { Credentials } = await sts.send(
    new AssumeRoleCommand({
      RoleArn: process.env.TENANT_ROLE_ARN,
      RoleSessionName: `tenant-${tenantId}`,
      Tags: [{ Key: "tenantId", Value: tenantId }],
      DurationSeconds: 900,
    }),
  );
  return new DynamoDBClient({
    credentials: {
      accessKeyId: Credentials.AccessKeyId,
      secretAccessKey: Credentials.SecretAccessKey,
      sessionToken: Credentials.SessionToken,
    },
  });
}
```

The tenant role's policy limits `dynamodb:LeadingKeys` to `${aws:PrincipalTag/tenantId}`. Cache clients per tenant to avoid calling STS on every request.

## 322: How do you handle noisy neighbors in a multi-tenant serverless system?

Use per-tenant rate limits (API Gateway usage plans or app-level limits), separate queues or SQS fair queues for different tenants, reserved concurrency or separate functions for big tenants, and monitoring per tenant. SQS fair queues (2025) reduce the impact of one tenant flooding a shared queue by using a message group ID per tenant.

## 323: How do you make a serverless app resilient to a regional outage?

Deploy the stack to two or more regions, replicate data (DynamoDB global tables, S3 cross-region replication, Aurora Global Database), use Route 53 health checks with failover or latency routing (or Application Recovery Controller), keep config and secrets in both regions, and test failover regularly. Decide active-active vs active-passive based on data consistency needs.

## 324: What are the challenges of active-active serverless with DynamoDB global tables?

Global tables replicate asynchronously by default (last writer wins), so concurrent writes to the same item in two regions can overwrite each other. Design for it with region-affine writes (route each user to a home region), idempotent and commutative updates, or the multi-region strong consistency mode (MRSC) added in 2025 for applications that need it, with higher write latency.

## 325: How do you test regional failover for a serverless application?

Use Route 53 Application Recovery Controller or health check manipulation to shift traffic to the secondary region in a game day, run synthetic tests against it, check data replication lag and consistency, verify that async pipelines (queues, schedules) work there, and measure actual RTO. AWS Fault Injection Service can simulate failures like Lambda errors or added latency.

## 326: How do you inject faults into Lambda for chaos testing?

AWS Fault Injection Service supports Lambda actions that add invocation delay, return errors or modify responses for a percentage of invocations, using an extension it manages. You can also use feature flags or a library like `failure-lambda` to inject latency and errors. Run experiments with stop conditions tied to alarms.

## 327: How do you design for downstream failures in serverless systems?

Put queues between services so failures don't drop work, use timeouts and retries with backoff and jitter, add circuit breakers for synchronous dependencies (with state in memory or a fast store), implement fallbacks and graceful degradation, use DLQs and replay tools, and make every handler idempotent.

## 328: How do you implement a circuit breaker in Lambda, given environments are short-lived?

In-memory state works per environment but resets on cold starts and isn't shared. For a coordinated breaker, store state (failures, open-until timestamp) in a fast shared store like DynamoDB or ElastiCache, with short TTLs, or rely on SQS-based buffering so the dependency's outage just causes queue growth. A per-environment breaker is still useful to stop each environment from hammering a dead dependency.

## 329: How do you handle backpressure in event-driven serverless pipelines?

Use queues as buffers, cap consumer concurrency (SQS maximum concurrency, reserved concurrency), use batch windows to process efficiently, and monitor queue age to scale or alert. Avoid synchronous chains of Lambdas calling Lambdas, which pass load straight through. Kinesis and Kafka give ordered, replayable backpressure for streams.

## 330: Why is "Lambda calling Lambda synchronously" an anti-pattern?

The caller pays for waiting time, errors and timeouts cascade, retries multiply, and concurrency doubles. It also couples deployments. Use async events (SQS, EventBridge), Step Functions for orchestration, or put shared logic in a library. Synchronous calls are OK in rare cases, but should be deliberate.

## 331: How do you choose between SQS, SNS, EventBridge and Kinesis for a workload?

- **SQS**: work queue for one consumer group, retries, DLQs, buffering.
- **SNS**: simple fan-out to many subscribers, push-based.
- **EventBridge**: content-based routing between services and SaaS, schemas, archive and replay.
- **Kinesis**: ordered streams per shard, multiple consumers reading the same data, replay within retention, high throughput.

Often combined, like EventBridge routing to SQS queues per consumer.

## 332: How does Lambda poll SQS, and how does it scale?

The event source mapping runs pollers that long-poll the queue and invoke your function with batches. When there are many messages, Lambda adds pollers and concurrency (up to 1,250 concurrent invocations per standard queue by default, faster scaling since 2023), limited by maximum concurrency settings and account concurrency. With FIFO queues, concurrency is limited by the number of active message groups.

## 333: How do FIFO queues affect Lambda concurrency and ordering?

Messages in the same message group are processed in order, one batch at a time, so concurrency is limited to the number of active groups. A failing message blocks its group until it succeeds or goes to the DLQ. Choose group IDs (like customer ID) that give enough parallelism while keeping needed order.

## 334: What is provisioned mode for SQS and Kafka event source mappings?

Provisioned mode lets you set a minimum and maximum number of event pollers for an event source mapping, so the function scales up faster for spiky queues or streams and has guaranteed polling capacity. It costs extra (billed per event poller unit) and is meant for latency-sensitive, high-throughput workloads.

## 335: How do you process Kafka events with Lambda?

Use an event source mapping for Amazon MSK or self-managed Kafka. Lambda polls partitions and invokes your function with batches grouped by partition, preserving order per partition. Configure starting position, batch size, consumer group ID, failure destinations and filters. Watch the `OffsetLag` metric for falling behind.

## 336: How do you use event filtering on event source mappings?

Add filter criteria so Lambda only invokes the function for matching records, which saves cost and code:

```yaml
Events:
  Stream:
    Type: DynamoDB
    Properties:
      Stream: !GetAtt OrdersTable.StreamArn
      StartingPosition: LATEST
      FilterCriteria:
        Filters:
          - Pattern: '{"eventName": ["INSERT"], "dynamodb": {"NewImage": {"status": {"S": ["PAID"]}}}}'
```

For SQS, filtered-out messages are deleted, so be careful not to drop messages another consumer needs.

## 337: How do you design an exactly-once effect on top of at-least-once delivery?

You can't get exactly-once delivery, but you can get exactly-once effects: make processing idempotent with an idempotency key stored in DynamoDB using conditional writes (`attribute_not_exists`), or write results and "processed" markers in the same transaction (DynamoDB `TransactWriteItems`). Downstream effects like emails need their own dedup keys.

## 338: How do you write a conditional put for idempotency in DynamoDB?

```js
import {
  DynamoDBClient,
  PutItemCommand,
  ConditionalCheckFailedException,
} from "@aws-sdk/client-dynamodb";

const ddb = new DynamoDBClient({});

export async function claimEvent(eventId) {
  try {
    await ddb.send(
      new PutItemCommand({
        TableName: process.env.PROCESSED_TABLE,
        Item: {
          pk: { S: `event#${eventId}` },
          expiresAt: { N: String(Math.floor(Date.now() / 1000) + 86400) },
        },
        ConditionExpression: "attribute_not_exists(pk)",
      }),
    );
    return true; // first time
  } catch (err) {
    if (err instanceof ConditionalCheckFailedException) return false; // duplicate
    throw err;
  }
}
```

A TTL attribute cleans up old markers.

## 339: What are the pitfalls of idempotency with partial failures?

If you mark an event as processed before the work finishes and the function crashes, the retry is skipped and the work is lost. If you mark it after, a crash between work and mark causes a duplicate. Powertools handles this with an "in progress" state and expiry: the record is created as in progress, updated to completed with the result, and in-progress records expire so retries can proceed.

## 340: How do you handle poison messages in a high-volume queue?

Poison messages fail every time. Set `maxReceiveCount` on the redrive policy so they move to a DLQ after a few attempts, use partial batch responses so they don't block others, log enough context (message ID, error) to debug, alert on DLQ depth, and build a replay tool. For streams, use bisect-on-error and on-failure destinations.

## 341: How do you design observability for a large event-driven serverless system?

Use OpenTelemetry with context propagation through message attributes, span links for batches, structured JSON logs with trace IDs and business IDs, EMF metrics for business events, queue age and DLQ alarms per hop, end-to-end latency metrics (event time to final processing), service maps from traces, and SLOs on key flows. Tag everything with service, version and tenant (in logs and traces, not as metric dimensions).

## 342: How do you measure end-to-end latency across async serverless hops?

Put the original event timestamp in the event payload or attributes, and at the last step record `now - originalTimestamp` as a metric (histogram or percentiles in CloudWatch). Traces with links show per-hop timing. SQS's `ApproximateAgeOfOldestMessage` and EventBridge's `IngestionToInvocationStartLatency` give per-hop delays.

## 343: How do you keep telemetry from slowing down Lambda functions?

Export asynchronously through an extension (the OTel Collector layer or vendor extension) that flushes after the response, use EMF for metrics instead of API calls, sample traces, keep log volume modest, and measure the overhead of each layer on cold start and duration. Avoid synchronous HTTP exports in the handler.

## 344: How does a Lambda extension flush telemetry after the response?

The extension registers for INVOKE events. After the function returns its response, the environment isn't frozen until the extension also signals it's done (by calling `next` again). The extension uses that time to flush buffered telemetry. This time can still count toward duration billing, but the caller already has the response.

## 345: What are the costs and risks of Lambda extensions?

They add to cold start (extensions initialize in INIT), use memory and CPU in your environment, can extend billed duration while flushing, and can crash or hang, affecting your function. They also run with the function's permissions, so a malicious or buggy extension is a security risk. Use trusted extensions, measure overhead and pin versions.

## 346: How do you instrument Lambda with OpenTelemetry without layers?

Bundle the OTel SDK into your code, initialize it in a separate module loaded first (for example via `NODE_OPTIONS=--import ./otel.mjs`), and call `forceFlush()` at the end of each invocation. This avoids layer overhead and version mismatches, but you must handle flushing yourself, which adds latency unless you export to a fast local or regional endpoint.

```js
export const handler = async (event, context) => {
  try {
    return await businessLogic(event);
  } finally {
    await tracerProvider.forceFlush();
  }
};
```

## 347: How do you get trace context from API Gateway into a Lambda with OpenTelemetry?

API Gateway can pass the `traceparent` header from the client, and with X-Ray active tracing it sets `_X_AMZN_TRACE_ID`. The OTel Lambda instrumentation extracts context from headers or the X-Ray environment variable depending on configured propagators. Make sure the propagators match what upstream sends (W3C vs X-Ray) so traces join.

## 348: How do you build SLOs for a serverless API?

Define SLIs from API Gateway or ALB metrics (5xx share, latency percentiles) or from Application Signals, set targets (like 99.9% successful and 99% under 500 ms), and create burn rate alarms with CloudWatch metric math or Application Signals SLOs. Include cold start effects in latency SLOs since users feel them.

## 349: How do you trace and debug cold-start latency spikes in production?

Correlate latency spikes with `Init Duration` from REPORT logs and with deploy times and concurrency jumps. Traces show an init span on cold starts. If spikes follow deploys, warm new versions with provisioned concurrency before shifting. If they follow traffic bursts, look at init time reduction and provisioned concurrency for peak hours.

## 350: How do you handle Node.js runtime upgrade risks at scale (for example, 22 to 24)?

Inventory functions by runtime, run test suites on the new runtime, check breaking changes (Node 24 removed callback handlers in Lambda, and Node itself changes defaults and removes APIs), check native modules, upgrade through IaC per service, deploy with traffic shifting and alarms, and track progress centrally. Start well before the old runtime's deprecation date, after which you can't create or update functions on it.

## 351: How would you migrate hundreds of callback-style handlers for Node.js 24?

Find them with a codemod or grep for handlers with three parameters or `context.succeed`/`done` calls, rewrite them to `async` with return values or thrown errors, wrap callback-based libraries with `util.promisify`, and test. Tools like AWS Transform can help automate runtime upgrades at scale. Migrate before switching the runtime setting.

```js
// before (nodejs22.x and older)
export const handler = (event, context, callback) => {
  doWork(event, (err, result) => callback(err, result));
};

// after
import { promisify } from "node:util";
const doWorkAsync = promisify(doWork);
export const handler = async (event) => doWorkAsync(event);
```

## 352: How do you design a CI/CD pipeline for many serverless services in a monorepo?

Detect changed services (path filters or a build graph with Nx or Turborepo), run their tests, build and package only those, deploy each service's stack in its own job with OIDC credentials per environment, use traffic shifting and alarms in production, and use a merge queue to keep main green. Shared library changes trigger dependent services.

## 353: How do you do progressive delivery for event-driven Lambdas that aren't behind HTTP?

Aliases with weighted routing work for any invocation through the alias, including event source mappings and async events pointing to the alias. CodeDeploy shifts weights, and alarms on errors, DLQ messages or queue age trigger rollback. Make sure event sources point to the alias, not `$LATEST`.

## 354: What are the limits of weighted alias canaries for Lambda?

Routing is random per invocation, so the same user can hit both versions; there's no header-based routing; analysis relies on CloudWatch alarms that may not separate canary and stable metrics unless you use version-dimensioned metrics (`ExecutedVersion`); and low traffic gives weak signals. For HTTP APIs, you can add header-based canaries with API Gateway stage canary settings (REST) or separate routes.

## 355: How do you alarm on the canary version specifically during a Lambda traffic shift?

Use metrics with the `ExecutedVersion` dimension (available with aliases), like `Errors` for `Resource=function:alias` and `ExecutedVersion=42`. Or emit custom EMF metrics with a version dimension. Alarm on the new version's error rate so stable traffic doesn't dilute the signal.

## 356: How do you design zero-downtime deploys for WebSocket APIs on API Gateway?

Connections are held by API Gateway, not Lambda, so code deploys don't drop connections. But message formats and connection state in DynamoDB must stay compatible across versions. Deploy handlers with backward-compatible message handling, and version message types. Connection management functions (connect, disconnect) must handle both old and new state shapes.

## 357: How do you manage database schema changes for serverless apps on DynamoDB?

DynamoDB is schemaless, so "migrations" happen in code: write new attributes while still reading old ones, backfill existing items with a batch job (Step Functions Distributed Map or a scan with segments), then remove old reads. Add new GSIs with backfill (which DynamoDB does automatically, but watch write capacity). Use a `schemaVersion` attribute for clarity.

## 358: How do you run a large DynamoDB backfill safely?

Use a parallel scan with segments (or export to S3 and process with Distributed Map), throttle writes to stay within capacity (on-demand tables also have limits, watch throttling), make updates idempotent and conditional, checkpoint progress, and monitor consumed capacity and throttles. Run it during low traffic for very big tables.

## 359: How do you protect against a runaway Lambda bill?

Set AWS Budgets alerts and anomaly detection, cap concurrency with reserved concurrency on risky functions, enable recursive loop detection (on by default), avoid unbounded retries, set log retention, use alarms on invocation spikes, and in dev accounts use SCPs or automation to stop abuse. Review cost per function regularly.

## 360: How do you implement a kill switch for a misbehaving function?

Set reserved concurrency to 0, which immediately stops all new invocations; queued events stay in their queues (SQS) or retry later (async). You can also disable the event source mapping. Automate it with an alarm-triggered runbook (for example, a Lambda or SSM Automation) for cost or error spikes.

```bash
aws lambda put-function-concurrency --function-name orders-worker --reserved-concurrent-executions 0
aws lambda update-event-source-mapping --uuid <id> --no-enabled
```

## 361: How do you analyze Lambda costs per feature or tenant?

Use cost allocation tags per function or stack for team-level costs. For feature or tenant level, emit EMF metrics with duration and memory per invocation tagged by feature or tenant (in logs, not high-cardinality dimensions), then compute GB-seconds per feature with Logs Insights or Athena on exported logs. CloudWatch Lambda Insights helps with resource use.

## 362: When is it cheaper to move a Lambda workload to containers?

When a function runs at high, steady concurrency most of the day, the per-millisecond price can exceed the cost of a few well-used containers on Fargate or EC2 (especially with Savings Plans), plus API Gateway costs add up. Do the math with real usage. Lambda Managed Instances is another option that keeps the Lambda model with EC2 pricing.

## 363: How do you handle Node.js memory leaks in Lambda?

Leaks show as `Max Memory Used` growing across warm invocations of the same environment until OOM. Causes: caches without limits, listeners added on each invocation, globals holding request data. Use bounded caches (LRU with max size), add listeners once at init, and test with many invocations in a loop locally while watching heap usage.

## 364: How do you handle unhandled promise rejections in Lambda?

An unhandled rejection after the handler returned may surface in a later invocation or crash the runtime (Node's default is to throw on unhandled rejections), causing errors for an unrelated request. Always await promises, catch errors in background work you intentionally fire, and don't leave work running after return.

## 365: What happens to in-flight requests when Lambda's runtime crashes?

If the Node.js process crashes (uncaught exception, OOM), the current invocation fails with an error like `Runtime.ExitError`, and Lambda resets the environment, causing a cold start on the next request. Frequent crashes hurt latency and errors. Find the cause in logs and handle errors properly.

## 366: How do you design secrets rotation without breaking running Lambdas?

Use Secrets Manager rotation with the alternating users strategy (two database users, rotate one at a time) or with staging labels (`AWSCURRENT`, `AWSPENDING`, `AWSPREVIOUS`). Functions cache secrets with a TTL and, on auth failure, refetch the secret and retry once. This avoids failures during the brief overlap.

## 367: How do you retry once on credential errors after rotation?

```js
let cachedSecret;

async function getDbPassword(force = false) {
  if (!cachedSecret || force) {
    cachedSecret = await getSecret("prod/db", { forceFetch: force });
  }
  return cachedSecret;
}

async function queryWithRotation(sql, params) {
  try {
    return await runQuery(await getDbPassword(), sql, params);
  } catch (err) {
    if (err.code === "28P01") {
      // Postgres invalid password
      return runQuery(await getDbPassword(true), sql, params);
    }
    throw err;
  }
}
```

`getSecret` here is from Powertools Parameters, which supports `forceFetch`.

## 368: How do you secure the software supply chain for Lambda deployments?

Lock dependencies, scan them in CI, build in clean ephemeral runners, sign packages with AWS Signer and enforce code signing configs, sign container images and verify them, restrict who can update function code (IAM and SCPs), record provenance, and monitor with Inspector. Prevent console code edits in production.

## 369: How do you prevent people from editing Lambda code in the console in production?

Deny `lambda:UpdateFunctionCode` and `lambda:UpdateFunctionConfiguration` for human roles in production accounts (allow only the CI deploy role or CloudFormation service role), enforce code signing so unsigned code is rejected, and use drift detection to catch changes. Give humans read-only access plus break-glass.

## 370: How do you design least-privilege IAM automatically from real usage?

Run the function in a staging environment with a broader policy and CloudTrail data events, then use IAM Access Analyzer policy generation to create a policy based on actual calls. Review it, add needed actions for rare paths, and replace the broad policy. Repeat when code changes. Combine with IaC grants for clarity.

## 371: What are common IAM mistakes in serverless apps?

Wildcard actions and resources (`dynamodb:*` on `*`), one role shared by all functions, `iam:PassRole` without resource limits, overly broad KMS permissions, giving functions `secretsmanager:GetSecretValue` on all secrets, forgetting resource policies that allow any principal to invoke, and leaving deploy roles with admin rights.

## 372: How do you secure an S3 bucket used by serverless uploads?

Block public access, use presigned URLs with short expiry and content type and size conditions (presigned POST supports `content-length-range`), enable encryption, validate and scan uploaded files asynchronously (a Lambda triggered on upload or GuardDuty Malware Protection for S3), and move files from an "incoming" prefix to "clean" only after checks.

## 373: How do you limit upload size with presigned POST in Node.js?

```js
import { createPresignedPost } from "@aws-sdk/s3-presigned-post";

const { url, fields } = await createPresignedPost(s3, {
  Bucket: process.env.BUCKET,
  Key: `incoming/${crypto.randomUUID()}`,
  Conditions: [
    ["content-length-range", 1, 10 * 1024 * 1024],
    ["starts-with", "$Content-Type", "image/"],
  ],
  Expires: 300,
});
```

S3 rejects uploads that break the conditions, which a presigned PUT can't enforce as well.

## 374: How do you protect serverless APIs from denial-of-wallet attacks?

Attackers can drive up costs by calling expensive endpoints. Use WAF rate limits and bot control, API Gateway throttling and usage plans, auth on all non-public endpoints, caching at CloudFront, reserved concurrency caps on expensive functions, input size limits, and billing alarms. Treat cost as an availability concern.

## 375: How do you handle GDPR and data residency in serverless apps?

Deploy in regions that meet residency rules, restrict cross-region replication for personal data, avoid logging personal data (or redact it), set log retention, encrypt data with KMS keys you control, support deletion across tables, buckets and backups, and document data flows. Watch out for third-party monitoring tools receiving personal data.

## 376: How do you redact sensitive data from Lambda logs?

Don't log full events; log selected fields. Use logger redaction (Powertools Logger supports custom formatters, and Pino has `redact`), and CloudWatch Logs data protection policies, which detect and mask sensitive data like emails or card numbers at ingestion. Restrict who can unmask with IAM (`logs:Unmask`).

## 377: How do you design a serverless API for very low latency?

Use HTTP APIs or function URLs behind CloudFront, keep functions warm with provisioned concurrency, use arm64 with enough memory, small bundles, DynamoDB with single-digit-ms reads or a cache (ElastiCache, DAX), avoid VPC hops where not needed, keep connections reused, and minimize downstream calls. Measure p99 including cold starts.

## 378: How do you reuse HTTP connections in Node.js Lambdas?

Create clients at init so connections stay open across warm invocations. The AWS SDK v3 uses keep-alive by default in Node.js. For `fetch` (undici), connections are pooled globally. For custom agents, set `keepAlive: true`. Watch out for idle connections being closed by servers between invocations; clients usually retry.

## 379: How do you cache data across invocations in Lambda?

Use in-memory caches in global scope (with size limits and TTL) for data that's safe to share, `/tmp` for larger files, and an external cache (ElastiCache, DynamoDB, DAX) for data shared across environments. Remember each environment has its own in-memory cache, so cache hit rates drop with high concurrency.

## 380: How do you build a simple TTL cache for Lambda globals?

```js
const cache = new Map();
const MAX_ENTRIES = 500;

export async function cached(key, ttlMs, load) {
  const hit = cache.get(key);
  if (hit && hit.expires > Date.now()) return hit.value;
  const value = await load();
  if (cache.size >= MAX_ENTRIES) cache.delete(cache.keys().next().value);
  cache.set(key, { value, expires: Date.now() + ttlMs });
  return value;
}
```

It evicts the oldest entry when full, so memory stays bounded across warm invocations.

## 381: How do you design serverless file processing for large files?

Trigger on S3 upload (via EventBridge or S3 notifications), process with streams to avoid loading files into memory, use `/tmp` (up to 10 GB) for temporary files, split very large files into chunks processed in parallel (Distributed Map), and use Fargate or Batch for jobs over 15 minutes or needing more memory. Track progress and failures per file.

## 382: How do you stream a large S3 object through a Lambda without loading it all?

```js
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";
import { createInterface } from "node:readline";

const s3 = new S3Client({});

export const handler = async ({ bucket, key }) => {
  const { Body } = await s3.send(
    new GetObjectCommand({ Bucket: bucket, Key: key }),
  );
  let lines = 0;
  for await (const line of createInterface({
    input: Body,
    crlfDelay: Infinity,
  })) {
    if (line) lines++;
  }
  return { lines };
};
```

The body is a Node.js readable stream, so memory stays flat no matter the file size.

## 383: How do you handle ordering and deduplication for S3 event notifications?

S3 notifications are at-least-once and not strictly ordered. Use the object's `sequencer` field to order events for the same key, store the last processed sequencer per key, and make processing idempotent by key and version ID. For complex flows, route through EventBridge and SQS FIFO with key-based message groups.

## 384: How do you build a serverless CI/CD pipeline with AWS-native tools?

CodePipeline with stages: source (GitHub connection), build (CodeBuild running tests and `sam build`/`sam package`), deploy to staging (CloudFormation actions), integration tests (CodeBuild), approval, and production deploy with CodeDeploy traffic shifting. Many teams use GitHub Actions instead and keep AWS-native tools only for deployment.

## 385: How do you handle cross-account deployments for serverless stacks?

Use a tools or CI account whose role assumes deploy roles in each target account (dev, staging, prod), with CloudFormation execution roles in each account. Artifacts go to an S3 bucket and KMS key shared with target accounts. CDK Pipelines and SAM pipelines (`sam pipeline init`) generate this setup.

## 386: What is sam pipeline init?

It's a SAM CLI command that generates a CI/CD pipeline config (for GitHub Actions, GitLab, Jenkins, CodePipeline and others) with stages, and `sam pipeline bootstrap` creates the needed AWS resources per stage (artifact buckets, pipeline user or OIDC role, CloudFormation execution role). It gives a quick, multi-account-ready starting point.

## 387: How do you manage Serverless Framework v4 licensing in large companies?

Decide whether the company qualifies for the free tier (under $2M revenue) or needs a subscription, manage access keys or license keys centrally as CI secrets, track instance or credit usage on the dashboard, and plan for alternatives (SAM, CDK, the community-maintained v3 fork `osls`) if licensing isn't acceptable. v3 no longer gets official security fixes.

## 388: How would you migrate from Serverless Framework v3 to v4 or to SAM?

To v4: update `frameworkVersion`, set up authentication, replace plugins now built in (esbuild, TypeScript), check remaining plugins for compatibility, and test deploys in a dev stage. To SAM or CDK: map functions, events and resources, and import existing resources into new stacks (CloudFormation resource import) or recreate stateless ones and keep stateful resources retained and imported, so data isn't lost.

## 389: How do you move resources between CloudFormation stacks without recreating them?

Set `DeletionPolicy: Retain` on the resource, remove it from the old stack (it stays in AWS), then import it into the new stack with a `IMPORT` changeset (or CDK's `cdk import`). Since 2025, CloudFormation also has stack refactoring (`CreateStackRefactor`) to move resources between stacks or rename logical IDs in one operation.

## 390: How do you deal with CloudFormation's slow deploys for large serverless apps?

Split stacks by domain and change frequency, avoid unnecessary resource replacement, use nested stacks carefully (they can be slow too), deploy independent stacks in parallel, and use direct code updates only in dev. Some teams move to tools with faster diff-based updates (SST v3 with Pulumi, Terraform) for very large setups.

## 391: How does SST v3 differ from CloudFormation-based tools?

SST v3 uses Pulumi's engine with Terraform providers instead of CloudFormation, so deploys don't go through CloudFormation's stack limits and can be faster. You write config in TypeScript (`sst.config.ts`), it supports multiple providers (AWS, Cloudflare and others), and it has a live dev mode and linking of resources to functions with typed access.

## 392: How do you structure environments and stages with SST?

Each stage is a separate deployment named by `--stage`, often a personal stage per developer for live development plus shared `staging` and `production`. Stages can share some resources (like a database) through config. Set `removal: "retain"` and protection for production stages so resources aren't deleted.

## 393: How do you design serverless apps across clouds (AWS and Google Cloud)?

Keep business logic in plain modules, use thin adapters per platform (Lambda handler, Functions Framework handler), use web-standard frameworks like Hono that run on both, use OpenTelemetry for observability, and use Terraform or Pulumi for IaC across clouds. Accept that event sources, IAM and managed services differ a lot; true portability is costly.

## 394: How do you write a handler that runs on both Lambda and Cloud Run functions?

```js
// app.js
import { Hono } from "hono";
export const app = new Hono();
app.get("/health", (c) => c.json({ ok: true }));

// lambda.js
import { handle } from "hono/aws-lambda";
import { app } from "./app.js";
export const handler = handle(app);

// gcp.js
import functions from "@google-cloud/functions-framework";
import { getRequestListener } from "@hono/node-server";
import { app } from "./app.js";
functions.http("api", getRequestListener(app.fetch));
```

The app code is shared; only the entry points differ.

## 395: How do Cloud Run functions' concurrency settings affect Node.js design?

With concurrency 80, one Node.js process handles 80 requests at once, so CPU-heavy work in one request slows the others, memory must fit all concurrent requests, and connection pools should be sized for concurrency. Set CPU and memory per instance accordingly, and set concurrency to 1 for CPU-bound functions.

## 396: How do you design IAM for Google Cloud functions at scale?

One service account per function or service with minimal predefined or custom roles, IAM conditions for resource-level limits, `roles/run.invoker` only for callers that need it (other services or Eventarc triggers), organization policies to block public functions (`allUsers` invoker) where not wanted, and Workload Identity Federation for CI.

## 397: How do you restrict who can invoke a Cloud Run function?

Deploy with `--no-allow-unauthenticated`, and grant `roles/run.invoker` to specific service accounts (like the Eventarc trigger's account or a calling service). Callers send a Google-signed ID token in the `Authorization` header. For public endpoints, put them behind an API gateway or load balancer with Cloud Armor.

## 398: How do you call an authenticated Cloud Run function from another service in Node.js?

```js
import { GoogleAuth } from "google-auth-library";

const auth = new GoogleAuth();
const url = "https://orders-abc123-ew.a.run.app";

export async function callOrders(body) {
  const client = await auth.getIdTokenClient(url);
  const res = await client.request({
    url: `${url}/orders`,
    method: "POST",
    data: body,
  });
  return res.data;
}
```

The library fetches an ID token for the caller's service account with the function URL as audience.

## 399: How do you monitor cold starts on Cloud Run functions?

Look at the `container/startup_latencies` metric, request latency percentiles around scale-up events, instance count changes, and logs for startup messages. Enable startup CPU boost and min instances for latency-sensitive services, and trace startup with OpenTelemetry or Cloud Trace.

## 400: How do you handle retries and DLQs for event-driven Cloud Run functions?

Enable retries on the Eventarc or Pub/Sub trigger, make handlers idempotent (events can be delivered more than once), and configure a dead-letter topic on the Pub/Sub subscription with a max delivery attempts value. Return errors (non-2xx or throw) only for failures you want retried; acknowledge permanent failures after logging them.

## 401: How do you design a serverless data pipeline with backfill and replay?

Store raw events durably (S3 or Kinesis with retention, EventBridge archives), process them idempotently into derived stores, and build replay tools that re-run processing for a time range into a fresh output. Version processing code and outputs so you can compare. Keep schemas versioned and tolerant.

## 402: How do you use EventBridge archive and replay safely?

Archive events on a bus with a retention period. To replay, start a replay for a time window to the same bus (rules can filter by the `replay-name` field). Consumers must be idempotent, and side-effecting consumers (emails, payments) should ignore replayed events or be excluded with rule patterns.

## 403: How do you handle long-polling or WebSockets with serverless?

Use API Gateway WebSocket APIs (connection state managed by API Gateway, your Lambdas handle connect, disconnect and messages, and you post back with the management API), AWS AppSync Events or GraphQL subscriptions, or IoT Core for MQTT. Avoid holding Lambda invocations open waiting for messages.

## 404: How do you send messages to WebSocket clients from Node.js on API Gateway?

```js
import {
  ApiGatewayManagementApiClient,
  PostToConnectionCommand,
  GoneException,
} from "@aws-sdk/client-apigatewaymanagementapi";

const client = new ApiGatewayManagementApiClient({
  endpoint: process.env.WS_ENDPOINT,
});

export async function send(connectionId, data) {
  try {
    await client.send(
      new PostToConnectionCommand({
        ConnectionId: connectionId,
        Data: Buffer.from(JSON.stringify(data)),
      }),
    );
  } catch (err) {
    if (err instanceof GoneException) await removeConnection(connectionId);
    else throw err;
  }
}
```

Clean up stale connections when you get `GoneException` (410).

## 405: How do you design rate-limited calls to a third-party API from Lambda?

Put requests on an SQS queue and consume with limited maximum concurrency (and batch size) so the call rate stays under the vendor's limit, handle 429 responses with backoff and requeue, and track quota usage. For strict global limits, use a token bucket in DynamoDB or ElastiCache shared across environments.

## 406: How do you implement a distributed rate limiter with DynamoDB?

Use a counter item per key and time window with an atomic conditional update:

```js
import { UpdateItemCommand } from "@aws-sdk/client-dynamodb";

export async function allow(ddb, key, limit, windowSec) {
  const window = Math.floor(Date.now() / 1000 / windowSec);
  try {
    await ddb.send(
      new UpdateItemCommand({
        TableName: process.env.RATE_TABLE,
        Key: { pk: { S: `${key}#${window}` } },
        UpdateExpression: "ADD hits :one SET expiresAt = :exp",
        ConditionExpression: "attribute_not_exists(hits) OR hits < :limit",
        ExpressionAttributeValues: {
          ":one": { N: "1" },
          ":limit": { N: String(limit) },
          ":exp": { N: String((window + 2) * windowSec) },
        },
      }),
    );
    return true;
  } catch (err) {
    if (err.name === "ConditionalCheckFailedException") return false;
    throw err;
  }
}
```

Fixed windows are simple; for smoother limits, use sliding windows or token buckets. Hot keys can hit DynamoDB partition limits.

## 407: How do you deal with hot partitions in DynamoDB-backed serverless systems?

Choose partition keys with high cardinality, add random or calculated suffixes (write sharding) for very hot keys, cache hot reads with DAX or in-memory caches, and use on-demand mode with adaptive capacity. Monitor with CloudWatch Contributor Insights for DynamoDB, which shows the most accessed keys.

## 408: How do you test IAM policies before deploying?

Use the IAM policy simulator or `aws iam simulate-principal-policy` in CI to check that a role can (and can't) do specific actions on specific resources, IAM Access Analyzer's `check-no-new-access` and `check-access-not-granted` APIs for policy changes, and integration tests in a dev account that exercise real permissions.

## 409: How do you design serverless apps for testability at the integration level?

Make resource names configurable via env vars, deploy ephemeral stacks per branch, seed test data with scripts, use test-specific event buses or queues, write tests that trigger real events and poll for outcomes (with timeouts), and clean up. Keep them few and focused on integration points; most logic is covered by unit tests.

## 410: How do you test asynchronous flows end to end?

Send an event (put to EventBridge, upload to S3), then poll the expected output (DynamoDB item, S3 object, message in a test queue subscribed to the output) with a timeout. Use unique IDs per test run to avoid collisions. Tools like `aws-testing-library` or simple polling helpers work.

```js
async function waitFor(fn, { timeoutMs = 30_000, intervalMs = 1000 } = {}) {
  const end = Date.now() + timeoutMs;
  while (Date.now() < end) {
    const result = await fn();
    if (result) return result;
    await new Promise((r) => setTimeout(r, intervalMs));
  }
  throw new Error("timed out waiting for condition");
}
```

## 411: How do you contract-test event-driven serverless services?

Define event schemas (JSON Schema or the EventBridge Schema Registry), validate producers' events against the schema in their tests, and have consumers test against example events generated from the schema. Pact also supports message contracts. Run schema compatibility checks in CI for breaking changes.

## 412: How do you design for Lambda account limits at scale?

Know the limits: concurrency per region, function and layer storage, ENIs for VPC functions, API Gateway request rates, CloudWatch Logs throughput, event source mapping limits. Spread workloads across accounts, request increases early (before launches), and monitor usage against quotas with Service Quotas and CloudWatch alarms.

## 413: How do you set up alerting on service quotas?

Service Quotas integrates with CloudWatch: many quotas have usage metrics (like Lambda `ConcurrentExecutions` vs the account limit). Create alarms at 70-80% of quotas for key ones. Trusted Advisor also flags quotas close to limits.

## 414: How do you troubleshoot intermittent throttling in a busy account?

Check `ConcurrentExecutions` per function and account-wide, `Throttles` per function, reserved concurrency settings (a function may be capped too low), whether one function is starving others, event source maximum concurrency settings, and scaling rate limits during sudden spikes. Fix by reserving or capping concurrency, raising quotas or smoothing traffic with queues.

## 415: How do you design an API that serves both bursty and steady traffic serverlessly?

Use Lambda for burst handling and provisioned concurrency sized for the steady baseline (possibly with auto scaling), CloudFront caching for read-heavy endpoints, queues for write bursts that can be processed async, and rate limits to protect backends. If the steady baseline is high, consider containers or Managed Instances for the baseline.

## 416: How do you warm a new Lambda version before shifting traffic?

Set provisioned concurrency on the new version or alias before shifting (SAM and CodeDeploy handle this when `ProvisionedConcurrencyConfig` is set with `AutoPublishAlias`), or use a pre-traffic hook that invokes the new version a few times. The provisioned approach is reliable; invoking manually only warms a few environments.

## 417: How do you handle a bad deploy where traffic shifting finished before the problem appeared?

Roll back by pointing the alias to the previous version (instant), or redeploy the previous commit through the pipeline. Make sure the previous version still works with current data (backward-compatible changes). Add the missing signal to deployment alarms so similar issues trigger automatic rollback next time.

## 418: How do you design feature flags for serverless functions?

Use AppConfig feature flags with the extension (cached locally), or OpenFeature with a provider that caches rules in memory across warm invocations. Avoid fetching flags on every invocation from a remote API. Initialize the flag client at init, refresh in the background or on a TTL, and use safe defaults.

## 419: How do you run scheduled jobs reliably across regions without duplicates?

If the stack is deployed to multiple regions, schedules run in each. Disable schedules in secondary regions (via parameter or condition) and enable them on failover, or use a distributed lock (DynamoDB conditional write with job name and time) so only one region runs each job.

## 420: How do you handle time drift and duplicate invocations of scheduled Lambdas?

EventBridge schedules can, rarely, fire more than once or a bit late. Make jobs idempotent by job name and scheduled time (use the event's `time` field as the key), use a lock table, and design jobs to process "everything due since last successful run" rather than assuming exact timing.

## 421: How do you observe and debug Step Functions-based workflows at scale?

Enable execution logging with ERROR or ALL levels (cost tradeoff), X-Ray or OTel tracing, alarms on failed and timed-out executions per state machine, redrive failed executions (Standard workflows support redrive from the failed state), and dashboards of execution counts and durations. Tag executions with business IDs in the name for lookup.

## 422: What is Step Functions redrive?

Redrive restarts a failed Standard workflow execution from the step that failed, keeping the results of successful steps. It's useful after fixing a bug or an outage, so you don't rerun everything. Express workflows don't support it the same way; you restart them.

## 423: How do you version and deploy Step Functions state machines safely?

Step Functions supports versions and aliases: publish a version on each update and route an alias with weights between versions for gradual rollout. Running executions continue with the version they started on. Deploy through IaC and test new definitions with the TestState API and in staging.

## 424: How do you design serverless apps for observability-driven debugging without SSH?

Rich structured logs with request IDs and business IDs, traces across all hops, error tracking with stack traces and source maps, metrics per function and per business operation, the ability to replay events in a test environment, and runtime debug log level changes (via env vars or AppConfig) without redeploying code.

## 425: How do you change log levels in Lambda without redeploying?

With JSON log format, `ApplicationLogLevel` is a configuration change (`aws lambda update-function-configuration --logging-config`), which takes effect for new environments quickly but is still a config deploy. For per-request debug logging, use Powertools Logger's sampling (`sampleRateValue`) or a flag in AppConfig that turns on debug logging for specific tenants or requests.

## 426: How do you sample debug logs in production with Powertools?

```js
const logger = new Logger({
  serviceName: "orders",
  logLevel: "INFO",
  sampleRateValue: 0.01,
});
```

About 1% of invocations log at DEBUG level, so you get detailed samples without the cost of full debug logging. It's useful for investigating rare issues.

## 427: How do you trace business transactions across Lambda, Step Functions and third parties?

Use OpenTelemetry with consistent propagation, pass trace context into Step Functions input and back out, add a business transaction ID (order ID) as a span attribute and log field everywhere, and wrap third-party calls with client spans. Searching by order ID in logs and traces then shows the whole story.

## 428: How do you handle PII in event payloads that flow through many services?

Avoid putting PII in events: pass IDs and let consumers fetch details from the owning service with access control (claim check pattern). If PII must travel, encrypt sensitive fields (envelope encryption with KMS), limit event archive retention, and redact in logs. This also makes deletion requests easier.

## 429: What is the claim check pattern?

Instead of sending a large or sensitive payload in a message, you store it (in S3 or a database) and send a reference (the "claim check"). Consumers fetch the data if they're allowed to. It avoids message size limits and keeps sensitive data out of queues and logs.

## 430: How do you design a serverless system to meet a 99.99% availability target?

Multi-AZ is built into Lambda, DynamoDB, SQS and others, but 99.99% needs more: multi-region with automated failover, no single-region dependencies (including auth, config and DNS), retries and idempotency everywhere, graceful degradation, careful deploys with fast rollback, and SLOs with burn rate alerts. Your own code and deploys are usually the biggest risk, not the services.

## 431: How do you assess the availability of a chain of managed services?

Multiply component availabilities for serial dependencies (API Gateway × Lambda × DynamoDB × third-party API), using their SLAs as rough lower bounds, and add your own code's failure rate. Then reduce serial hard dependencies with caching, async processing and fallbacks. The math shows why one weak dependency limits the whole system.

## 432: How do you handle a full outage of a managed service you depend on (like a regional SQS issue)?

Fail over to another region if you have a multi-region setup, degrade features that need the service, buffer requests locally where possible (with care in Lambda since there's no durable local storage), and communicate. Afterward, review whether the dependency should have a fallback or multi-region design.

## 433: How do you plan capacity for serverless systems if "it scales automatically"?

Lambda scales, but your quotas, downstream databases, third-party APIs and budgets don't. Model peak concurrency (requests per second × average duration), compare with quotas and database connection limits, load test with realistic traffic, and set concurrency caps. Plan quota increases before launches.

## 434: How do you load test a serverless API safely?

Use a separate account or stage, warn AWS for very large tests if needed, raise quotas beforehand, ramp gradually, include all dependencies (databases, third parties in sandbox mode), watch throttles, errors and costs, and set a budget alarm. Tools: k6, Artillery (which can run its load generators on Lambda itself), Distributed Load Testing on AWS.

## 435: How do you run Artillery from Lambda for load testing?

Artillery can run distributed tests on AWS Lambda (and Fargate) with `artillery run-lambda` (or `run --platform aws:lambda` in newer versions), launching many workers in parallel without managing servers. It's cost-effective for short, high-load tests. Keep the test account separate from production to avoid sharing concurrency.

## 436: How do you design a serverless backend for a mobile app with offline sync?

Use AppSync with DynamoDB and conflict resolution, or Amplify DataStore-style sync, or a custom sync API with version vectors and change feeds (DynamoDB Streams to push updates). Handle conflicts explicitly, keep APIs backward compatible for old app versions, and use push notifications through SNS or Pinpoint alternatives.

## 437: What are common serverless anti-patterns?

Lambda calling Lambda synchronously, monolithic functions doing unrelated work with shared broad IAM, functions that only move data between AWS services (use direct integrations), no idempotency, no DLQs, logs without retention, recursive triggers, functions in a VPC without need, giant deployment packages, and ignoring cold starts for latency-critical paths.

## 438: How do you decide between many small functions and a few larger ones?

Small, single-purpose functions give least-privilege IAM, independent scaling and clear metrics, but more resources, deployments and cold starts. Larger functions (per service or Lambdalith) are simpler to manage and share warm environments, but have broader permissions and bigger packages. Many teams group by bounded context: one function per API with shared code, separate functions for async workers.

## 439: How do you migrate a monolithic Express app to Lambda step by step?

Wrap the whole app with an adapter (Lambda Web Adapter or serverless-express) and deploy behind API Gateway to get running quickly, fix statefulness issues (sessions, local files, connection pools), then extract hot or async parts into separate functions and queues over time (strangler fig). Measure cold starts and costs at each step.

## 440: What statefulness problems show up when moving a Node.js server to Lambda?

In-memory sessions (use a store), local file uploads (use S3), background timers and cron inside the app (use EventBridge Scheduler), WebSockets (use API Gateway WebSockets), large connection pools (use RDS Proxy and small pools), and assumptions that the process runs continuously (it freezes between invocations).

## 441: How do you handle background work that Express apps did with setTimeout or queues in memory?

Move it to durable infrastructure: send a message to SQS or EventBridge and process it in a separate function, or start a Step Functions execution. In-memory background work in Lambda freezes after the response and may never run, and it's lost if the environment is recycled.

## 442: How do you run Next.js on serverless infrastructure?

Options: Vercel (built for it), OpenNext (an open-source adapter used by SST and others to deploy Next.js to Lambda, CloudFront and S3), AWS Amplify Hosting, or containers on Cloud Run or Lambda Web Adapter. Watch for image optimization, ISR cache storage, middleware at the edge and cold starts of the server function.

## 443: What is OpenNext?

OpenNext is an open-source project that takes the Next.js build output and turns it into a package that runs on AWS (and other platforms): server functions on Lambda, static assets on S3 behind CloudFront, image optimization function, ISR revalidation with SQS and DynamoDB, and middleware handling. SST uses it to deploy Next.js.

## 444: How do you handle secrets and config for front-end and back-end in one serverless repo?

Keep back-end secrets in Secrets Manager or SSM and give them only to functions that need them; never bundle them into front-end builds. Public front-end config (API URLs, public keys) goes into build-time env vars with a clear prefix (like `NEXT_PUBLIC_` or `VITE_`). Review bundles for leaked secrets in CI.

## 445: How do you evaluate a serverless architecture in a design review?

Check: event flows and failure handling (retries, DLQs, idempotency), IAM per function, concurrency and downstream limits, cold start impact on latency SLOs, data model and hot keys, observability (traces through async hops), deployment and rollback strategy, multi-region needs, cost estimates at expected and peak load, and quotas.

## 446: How do you keep a serverless system maintainable as it grows to hundreds of functions?

Group functions into services with clear ownership, standardize templates and libraries, document event contracts in a registry, use a service catalog with links to dashboards and runbooks, automate dependency and runtime upgrades, enforce guardrails with policy as code, and delete unused functions. Track ownership and costs per service.

## 447: How do you find and remove unused Lambda functions?

Query CloudWatch `Invocations` over the last 30-90 days for each function, cross-check with IaC (functions not in any stack were probably created manually), check tags for owners, and remove or archive dead ones after confirming with owners. Unused functions still carry security risk (old runtimes, broad roles).

## 448: How do you prepare for a serverless incident on-call?

Runbooks per alarm with exact Logs Insights queries and dashboards, kill switches (reserved concurrency 0, disable event source mapping, feature flag off), rollback commands (alias update), DLQ replay tools, quota and dependency status links, and access set up in advance (read-only plus break-glass). Practice with game days.

## 449: What are the most important serverless trends to watch in 2026?

Lambda Managed Instances blurring the line between Lambda and EC2, durable functions for code-first workflows, wider OpenTelemetry adoption through Application Signals, Node.js 24 runtime adoption with stricter handler models, Cloud Run as Google's unified serverless platform, AI agent workloads running on serverless (MCP servers, Bedrock AgentCore), and continued pressure on Serverless Framework licensing pushing teams to SAM, CDK and SST.

## 450: Describe how you would take a Node.js serverless API from prototype to production.

Move infrastructure into IaC (SAM or CDK) with separate accounts per environment, set up CI/CD with OIDC, tests and ephemeral stacks, bundle with esbuild on arm64 and Node.js 24, apply least-privilege IAM per function, add JSON logging, tracing, EMF metrics, dashboards and alarms with runbooks, add idempotency, DLQs and timeouts everywhere, protect the API with auth, WAF and throttling, deploy with traffic shifting and automatic rollback, measure cold starts and add provisioned concurrency where needed, set log retention and cost alarms, and load test before launch.
