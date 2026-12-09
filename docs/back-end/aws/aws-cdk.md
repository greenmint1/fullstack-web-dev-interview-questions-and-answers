# AWS CDK Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The questions cover the AWS Cloud Development Kit (CDK) v2, using the `aws-cdk-lib` and `constructs` packages, the `cdk` CLI, and the CDK features that teams use in real projects, such as CDK Pipelines, hotswap deployments and testing. Code examples use TypeScript with CDK v2 APIs, and the CLI commands are the ones in the current AWS CDK Developer Guide.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AWS CDK?](#1-what-is-aws-cdk)
- [2: How is CDK different from writing CloudFormation templates directly?](#2-how-is-cdk-different-from-writing-cloudformation-templates-directly)
- [3: What is a construct?](#3-what-is-a-construct)
- [4: What are L1, L2 and L3 constructs?](#4-what-are-l1-l2-and-l3-constructs)
- [5: What is a stack?](#5-what-is-a-stack)
- [6: What is the App construct?](#6-what-is-the-app-construct)
- [7: What is the cdk.json file for?](#7-what-is-the-cdkjson-file-for)
- [8: What does cdk init do?](#8-what-does-cdk-init-do)
- [9: What does cdk synth do?](#9-what-does-cdk-synth-do)
- [10: What does cdk diff do?](#10-what-does-cdk-diff-do)
- [11: What does cdk deploy do?](#11-what-does-cdk-deploy-do)
- [12: What does cdk destroy do?](#12-what-does-cdk-destroy-do)
- [13: What is cdk bootstrap for?](#13-what-is-cdk-bootstrap-for)
- [14: What is the CDKToolkit stack?](#14-what-is-the-cdktoolkit-stack)
- [15: Which packages do CDK v2 projects install?](#15-which-packages-do-cdk-v2-projects-install)
- [16: Is CDK v1 still supported?](#16-is-cdk-v1-still-supported)
- [17: How do you define an S3 bucket that is encrypted and blocks public access?](#17-how-do-you-define-an-s3-bucket-that-is-encrypted-and-blocks-public-access)
- [18: What is a CfnOutput?](#18-what-is-a-cfnoutput)
- [19: What is the env property of a stack?](#19-what-is-the-env-property-of-a-stack)
- [20: What is an environment-agnostic stack?](#20-what-is-an-environment-agnostic-stack)
- [21: What is the removal policy?](#21-what-is-the-removal-policy)
- [22: How do you add tags to all resources in a stack?](#22-how-do-you-add-tags-to-all-resources-in-a-stack)
- [23: What is a Token in CDK?](#23-what-is-a-token-in-cdk)
- [24: What is the construct tree and what is a construct path?](#24-what-is-the-construct-tree-and-what-is-a-construct-path)
- [25: What is a construct ID?](#25-what-is-a-construct-id)
- [26: What is a logical ID?](#26-what-is-a-logical-id)
- [27: What is the cdk.context.json file?](#27-what-is-the-cdkcontextjson-file)
- [28: What are context values?](#28-what-are-context-values)
- [29: What is the difference between props and attributes of a construct?](#29-what-is-the-difference-between-props-and-attributes-of-a-construct)
- [30: What does grant mean in CDK?](#30-what-does-grant-mean-in-cdk)
- [31: How do you create a Lambda function with CDK?](#31-how-do-you-create-a-lambda-function-with-cdk)
- [32: What is NodejsFunction?](#32-what-is-nodejsfunction)
- [33: How do you create a DynamoDB table with CDK?](#33-how-do-you-create-a-dynamodb-table-with-cdk)
- [34: What is the difference between Stack and Construct?](#34-what-is-the-difference-between-stack-and-construct)
- [35: How do you list the stacks in an app?](#35-how-do-you-list-the-stacks-in-an-app)
- [36: How do you deploy one stack when the app has several?](#36-how-do-you-deploy-one-stack-when-the-app-has-several)
- [37: What is the CDK CLI version and why does it matter?](#37-what-is-the-cdk-cli-version-and-why-does-it-matter)
- [38: Why run the CLI with npx instead of a global install?](#38-why-run-the-cli-with-npx-instead-of-a-global-install)
- [39: What does the constructs package do?](#39-what-does-the-constructs-package-do)
- [40: How do you pass a value from the app into a stack?](#40-how-do-you-pass-a-value-from-the-app-into-a-stack)
- [41: What is Duration in CDK?](#41-what-is-duration-in-cdk)
- [42: How do you set the memory and timeout of a Lambda function?](#42-how-do-you-set-the-memory-and-timeout-of-a-lambda-function)
- [43: What is the entry file of a CDK app?](#43-what-is-the-entry-file-of-a-cdk-app)
- [44: What is a CDK project's typical folder layout?](#44-what-is-a-cdk-projects-typical-folder-layout)
- [45: Why should cdk.out not be committed to source control?](#45-why-should-cdkout-not-be-committed-to-source-control)
- [46: What does the outdir of the App do?](#46-what-does-the-outdir-of-the-app-do)
- [47: How do you pass a value from one stack output to another stack?](#47-how-do-you-pass-a-value-from-one-stack-output-to-another-stack)
- [48: What is an IAM role in CDK?](#48-what-is-an-iam-role-in-cdk)
- [49: How do you add a policy statement to a role manually?](#49-how-do-you-add-a-policy-statement-to-a-role-manually)
- [50: What is the difference between cdk deploy and the CloudFormation console deploy?](#50-what-is-the-difference-between-cdk-deploy-and-the-cloudformation-console-deploy)

### Moderate Questions (51-100)

- [51: How do you put a Lambda function behind an API Gateway REST API?](#51-how-do-you-put-a-lambda-function-behind-an-api-gateway-rest-api)
- [52: What does grantRead and grantReadWrite do under the hood?](#52-what-does-grantread-and-grantreadwrite-do-under-the-hood)
- [53: How do you pass environment variables to a Lambda function?](#53-how-do-you-pass-environment-variables-to-a-lambda-function)
- [54: How do you share a resource between two stacks?](#54-how-do-you-share-a-resource-between-two-stacks)
- [55: What are the problems with Fn.importValue and cross-stack exports?](#55-what-are-the-problems-with-fnimportvalue-and-cross-stack-exports)
- [56: How do you use context lookups such as Vpc.fromLookup?](#56-how-do-you-use-context-lookups-such-as-vpcfromlookup)
- [57: What are Aspects and when would you use them?](#57-what-are-aspects-and-when-would-you-use-them)
- [58: How do you write a unit test for a CDK stack?](#58-how-do-you-write-a-unit-test-for-a-cdk-stack)
- [59: What is a snapshot test in CDK and what is its weakness?](#59-what-is-a-snapshot-test-in-cdk-and-what-is-its-weakness)
- [60: What is CDK Pipelines?](#60-what-is-cdk-pipelines)
- [61: How do you create a basic CDK pipeline?](#61-how-do-you-create-a-basic-cdk-pipeline)
- [62: What is a Stage in CDK?](#62-what-is-a-stage-in-cdk)
- [63: How do you read the output of cdk diff?](#63-how-do-you-read-the-output-of-cdk-diff)
- [64: What is hotswap deployment?](#64-what-is-hotswap-deployment)
- [65: What is the difference between cdk deploy --hotswap and cdk watch?](#65-what-is-the-difference-between-cdk-deploy---hotswap-and-cdk-watch)
- [66: What are the limits of hotswap?](#66-what-are-the-limits-of-hotswap)
- [67: What does the --exclusively flag do?](#67-what-does-the---exclusively-flag-do)
- [68: How do you set a dependency between two stacks?](#68-how-do-you-set-a-dependency-between-two-stacks)
- [69: What is the difference between StringParameter.valueFromLookup and valueForStringParameter?](#69-what-is-the-difference-between-stringparametervaluefromlookup-and-valueforstringparameter)
- [70: What is a custom resource in CDK?](#70-what-is-a-custom-resource-in-cdk)
- [71: How do you use an escape hatch to change a property that L2 does not expose?](#71-how-do-you-use-an-escape-hatch-to-change-a-property-that-l2-does-not-expose)
- [72: What is cdk-nag and how do you use it?](#72-what-is-cdk-nag-and-how-do-you-use-it)
- [73: How do you keep secrets out of CDK code?](#73-how-do-you-keep-secrets-out-of-cdk-code)
- [74: How do you create a VPC with CDK?](#74-how-do-you-create-a-vpc-with-cdk)
- [75: How do you run a load balanced container service with CDK?](#75-how-do-you-run-a-load-balanced-container-service-with-cdk)
- [76: How do you connect an SQS queue to a Lambda function?](#76-how-do-you-connect-an-sqs-queue-to-a-lambda-function)
- [77: How do you run a Step Functions state machine from CDK?](#77-how-do-you-run-a-step-functions-state-machine-from-cdk)
- [78: What is a CfnParameter and when do you use it?](#78-what-is-a-cfnparameter-and-when-do-you-use-it)
- [79: How do you create a CloudWatch alarm with CDK?](#79-how-do-you-create-a-cloudwatch-alarm-with-cdk)
- [80: How do you set a log retention for a Lambda function?](#80-how-do-you-set-a-log-retention-for-a-lambda-function)
- [81: How do you run a Lambda function on a schedule with CDK?](#81-how-do-you-run-a-lambda-function-on-a-schedule-with-cdk)
- [82: How do you write a reusable construct?](#82-how-do-you-write-a-reusable-construct)
- [83: How do you create an S3 bucket that serves content through CloudFront?](#83-how-do-you-create-an-s3-bucket-that-serves-content-through-cloudfront)
- [84: How do you deploy the same app to several accounts?](#84-how-do-you-deploy-the-same-app-to-several-accounts)
- [85: How do you set up a deploy role for GitHub Actions without long-lived keys?](#85-how-do-you-set-up-a-deploy-role-for-github-actions-without-long-lived-keys)
- [86: How do you handle the version mismatch error between the CLI and aws-cdk-lib?](#86-how-do-you-handle-the-version-mismatch-error-between-the-cli-and-aws-cdk-lib)
- [87: How do you add a tag only to certain resources?](#87-how-do-you-add-a-tag-only-to-certain-resources)
- [88: What happens when you rename a construct ID?](#88-what-happens-when-you-rename-a-construct-id)
- [89: How do you protect a database from accidental deletion?](#89-how-do-you-protect-a-database-from-accidental-deletion)
- [90: How do you manage settings for several environments?](#90-how-do-you-manage-settings-for-several-environments)
- [91: How do you use Stack termination protection?](#91-how-do-you-use-stack-termination-protection)
- [92: How do you configure NodejsFunction bundling?](#92-how-do-you-configure-nodejsfunction-bundling)
- [93: What is CfnInclude and when do you use it?](#93-what-is-cfninclude-and-when-do-you-use-it)
- [94: What is cdk import and when do you use it?](#94-what-is-cdk-import-and-when-do-you-use-it)
- [95: What is cdk doctor for?](#95-what-is-cdk-doctor-for)
- [96: How do you run the deploy in parallel for several stacks?](#96-how-do-you-run-the-deploy-in-parallel-for-several-stacks)
- [97: What is a stack name and why set it yourself?](#97-what-is-a-stack-name-and-why-set-it-yourself)
- [98: How do you pick a Lambda runtime in CDK?](#98-how-do-you-pick-a-lambda-runtime-in-cdk)
- [99: How do you handle a Lambda function that needs a container image?](#99-how-do-you-handle-a-lambda-function-that-needs-a-container-image)
- [100: What are the main trade-offs when you use CDK instead of Terraform?](#100-what-are-the-main-trade-offs-when-you-use-cdk-instead-of-terraform)

### Advanced Questions (101-150)

- [101: Walk through what happens when you run cdk synth.](#101-walk-through-what-happens-when-you-run-cdk-synth)
- [102: How do tokens get resolved during synth?](#102-how-do-tokens-get-resolved-during-synth)
- [103: How do Aspects run, and what is the order?](#103-how-do-aspects-run-and-what-is-the-order)
- [104: How are logical IDs generated, and why does that matter for refactors?](#104-how-are-logical-ids-generated-and-why-does-that-matter-for-refactors)
- [105: When would you use an escape hatch, and what are its risks?](#105-when-would-you-use-an-escape-hatch-and-what-are-its-risks)
- [106: What roles does the bootstrap stack create, and why does CDK use several?](#106-what-roles-does-the-bootstrap-stack-create-and-why-does-cdk-use-several)
- [107: What is the bootstrap version check, and what happens when it fails?](#107-what-is-the-bootstrap-version-check-and-what-happens-when-it-fails)
- [108: Why would you use a custom qualifier or a custom bootstrap template?](#108-why-would-you-use-a-custom-qualifier-or-a-custom-bootstrap-template)
- [109: How does hotswap work, and what drift does it create?](#109-how-does-hotswap-work-and-what-drift-does-it-create)
- [110: How do you design a reusable L3 construct for several teams?](#110-how-do-you-design-a-reusable-l3-construct-for-several-teams)
- [111: What is jsii and why does CDK use it?](#111-what-is-jsii-and-why-does-cdk-use-it)
- [112: Why does an unchanged Lambda function sometimes not redeploy?](#112-why-does-an-unchanged-lambda-function-sometimes-not-redeploy)
- [113: What are the CloudFormation limits that matter for CDK apps?](#113-what-are-the-cloudformation-limits-that-matter-for-cdk-apps)
- [114: What are the trade-offs between nested stacks and separate stacks?](#114-what-are-the-trade-offs-between-nested-stacks-and-separate-stacks)
- [115: How does CDK Pipelines self-mutate, and what are the trade-offs?](#115-how-does-cdk-pipelines-self-mutate-and-what-are-the-trade-offs)
- [116: How would you migrate an existing CloudFormation stack to CDK?](#116-how-would-you-migrate-an-existing-cloudformation-stack-to-cdk)
- [117: What is CDK Refactor, and what should you check before you use it?](#117-what-is-cdk-refactor-and-what-should-you-check-before-you-use-it)
- [118: A deploy fails and the stack is in UPDATE_ROLLBACK_FAILED. What do you do?](#118-a-deploy-fails-and-the-stack-is-in-update_rollback_failed-what-do-you-do)
- [119: Someone renamed a construct, and CDK wants to replace the database. How do you handle it?](#119-someone-renamed-a-construct-and-cdk-wants-to-replace-the-database-how-do-you-handle-it)
- [120: How do you reduce Lambda cold start time in a CDK project?](#120-how-do-you-reduce-lambda-cold-start-time-in-a-cdk-project)
- [121: How do you apply least privilege in CDK?](#121-how-do-you-apply-least-privilege-in-cdk)
- [122: How does CDK handle encryption keys?](#122-how-does-cdk-handle-encryption-keys)
- [123: When would you use StackSets instead of CDK for multi-account setup?](#123-when-would-you-use-stacksets-instead-of-cdk-for-multi-account-setup)
- [124: How do you test a CDK app in layers?](#124-how-do-you-test-a-cdk-app-in-layers)
- [125: How do you keep synth time low in a large CDK app?](#125-how-do-you-keep-synth-time-low-in-a-large-cdk-app)
- [126: Why can context lookups make synth non-deterministic?](#126-why-can-context-lookups-make-synth-non-deterministic)
- [127: How do you reference a resource in another region?](#127-how-do-you-reference-a-resource-in-another-region)
- [128: How does a custom resource lifecycle work?](#128-how-does-a-custom-resource-lifecycle-work)
- [129: What is the provider framework for custom resources?](#129-what-is-the-provider-framework-for-custom-resources)
- [130: When do you use Lambda layers, and when do you bundle the code instead?](#130-when-do-you-use-lambda-layers-and-when-do-you-bundle-the-code-instead)
- [131: How do you pass a secret into a CloudFormation resource safely?](#131-how-do-you-pass-a-secret-into-a-cloudformation-resource-safely)
- [132: How do you protect production stacks from accidental changes?](#132-how-do-you-protect-production-stacks-from-accidental-changes)
- [133: How do you detect drift between a CDK stack and the live resources?](#133-how-do-you-detect-drift-between-a-cdk-stack-and-the-live-resources)
- [134: What do you lose when you use an environment-agnostic stack?](#134-what-do-you-lose-when-you-use-an-environment-agnostic-stack)
- [135: How do you scale CDK deployments across many teams?](#135-how-do-you-scale-cdk-deployments-across-many-teams)
- [136: How do you deploy CDK from a CI system that uses a long-lived access key?](#136-how-do-you-deploy-cdk-from-a-ci-system-that-uses-a-long-lived-access-key)
- [137: When does a high-level L2 construct leak its abstraction?](#137-when-does-a-high-level-l2-construct-leak-its-abstraction)
- [138: How do you use a CloudFormation resource that has no L2 construct yet?](#138-how-do-you-use-a-cloudformation-resource-that-has-no-l2-construct-yet)
- [139: How do feature flags change the synthesized output?](#139-how-do-feature-flags-change-the-synthesized-output)
- [140: How do you read the Replacement column in a change set and in cdk diff?](#140-how-do-you-read-the-replacement-column-in-a-change-set-and-in-cdk-diff)
- [141: How do you handle a schema change in a database that CDK manages?](#141-how-do-you-handle-a-schema-change-in-a-database-that-cdk-manages)
- [142: How do you protect a stateful stack from refactoring mistakes?](#142-how-do-you-protect-a-stateful-stack-from-refactoring-mistakes)
- [143: Why do cross-stack changes sometimes need two deploys?](#143-why-do-cross-stack-changes-sometimes-need-two-deploys)
- [144: What is an asset in CDK, and how does publishing work?](#144-what-is-an-asset-in-cdk-and-how-does-publishing-work)
- [145: How would you set up alarms and dashboards for a CDK app?](#145-how-would-you-set-up-alarms-and-dashboards-for-a-cdk-app)
- [146: What is the impact of changing the default removal policy of a stack?](#146-what-is-the-impact-of-changing-the-default-removal-policy-of-a-stack)
- [147: What do you check after you upgrade the CDK version?](#147-what-do-you-check-after-you-upgrade-the-cdk-version)
- [148: How do you handle a construct that behaves differently across regions?](#148-how-do-you-handle-a-construct-that-behaves-differently-across-regions)
- [149: How would you structure a CDK repository for a large team?](#149-how-would-you-structure-a-cdk-repository-for-a-large-team)
- [150: How would you explain the trade-offs of CDK to a team choosing between CDK and CloudFormation directly?](#150-how-would-you-explain-the-trade-offs-of-cdk-to-a-team-choosing-between-cdk-and-cloudformation-directly)

---

# Easy Questions (1-50)

## 1: What is AWS CDK?

AWS CDK is an open source framework that lets you define AWS infrastructure in a programming language such as TypeScript, Python or Java. You write normal code with classes, loops and functions, and CDK turns that code into an AWS CloudFormation template. You then deploy the template with the CDK CLI, so you get the power of CloudFormation without writing the JSON or YAML by hand.

## 2: How is CDK different from writing CloudFormation templates directly?

CloudFormation templates are declarative files that list every resource. CDK is a code layer on top of CloudFormation. You can use variables, loops, conditions and shared classes, and you can package common patterns into reusable constructs. CDK does not replace CloudFormation. Each deployment still runs as a CloudFormation stack, so you get the same rollback and change set behavior.

## 3: What is a construct?

A construct is the basic building block in CDK. It is a class that represents one or more AWS resources, such as a bucket, a queue or a whole web service. Constructs can contain other constructs, which makes it possible to build a tree. The top of the tree is the app, then the stacks, then the constructs inside each stack.

## 4: What are L1, L2 and L3 constructs?

L1 constructs are direct wrappers around CloudFormation resources. Their names start with `Cfn`, for example `CfnBucket`, and they have exactly the same properties as the CloudFormation resource. L2 constructs add sensible defaults, helper methods and type checks, for example `s3.Bucket`. L3 constructs, also called patterns, combine several resources into one higher level component, for example `ecs_patterns` for a load balanced Fargate service. In most application code you should use L2 constructs.

```javascript
import * as s3 from "aws-cdk-lib/aws-s3";

// L2: sensible defaults and helper methods
const bucket = new s3.Bucket(this, "UploadsBucket", {
  versioned: true,
});
```

## 5: What is a stack?

A stack is a unit of deployment. Each stack becomes one CloudFormation stack when you deploy it, and it has its own name, its own resources and its own outputs. You create a class that extends `Stack` and put the resources for one part of your system inside it. Splitting an app into stacks helps you deploy and roll back parts of the system separately.

```javascript
import { Stack, StackProps } from 'aws-cdk-lib';
import { Construct } from 'constructs';

export class StorageStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);
    // add resources here
  }
}
```

## 6: What is the App construct?

`App` is the root of the construct tree. You create one in the entry file of the project, and every stack is added to it. When you run `cdk synth` or `cdk deploy`, the CLI runs this entry file, and the app writes the output to a cloud assembly folder, which is `cdk.out` by default.

## 7: What is the cdk.json file for?

`cdk.json` tells the CDK CLI how to run the app and stores settings. The `app` key holds the command that starts the app, for example `npx ts-node --prefer-ts-exts bin/app.ts`. It also holds context values and feature flags. The file is usually committed to source control, so the whole team uses the same settings.

## 8: What does cdk init do?

`cdk init` creates a new CDK project from a template. You pass a template name and a language, for example `cdk init app --language typescript`. It creates the entry file, the stack class, the `cdk.json` file and the package files. It also sets feature flags that match the CDK version you used to create the project, so new projects get the latest safe defaults.

## 9: What does cdk synth do?

`cdk synth` runs your app and produces the CloudFormation templates, without deploying anything. The output goes to the `cdk.out` folder. It is a useful check that your code compiles and that the resources look right. Your CI pipeline often runs `cdk synth` before it runs a deploy.

## 10: What does cdk diff do?

`cdk diff` compares the stack you have in code with the version that is currently deployed. It prints the changes that a deploy would make, such as added, removed or modified resources. Look for the "Replacement" column in the output, because a replacement means that CloudFormation will create a new resource and delete the old one, which can lose data.

## 11: What does cdk deploy do?

`cdk deploy` synthesizes the app, uploads any file or container image assets to the bootstrap bucket or repository, and then creates or updates the CloudFormation stack. It waits for the stack to finish and prints the stack outputs. If you do not pass a stack name and the app has more than one stack, the CLI asks you to choose one or to use `--all`.

## 12: What does cdk destroy do?

`cdk destroy` deletes the CloudFormation stack that matches the app. Resources with a removal policy of `DESTROY` are removed, but resources with `RETAIN` stay in the account. Be careful with this command in production, because it can delete data if the stack holds stateful resources with the wrong policy.

## 13: What is cdk bootstrap for?

Bootstrapping prepares an AWS account and region for CDK deployments. It creates the roles, the S3 bucket for file assets, the ECR repository for container image assets and an SSM parameter that stores the bootstrap version. You run it once per account and region, for example `cdk bootstrap aws://123456789012/eu-west-1`. Before a deploy can work, the target environment must be bootstrapped.

## 14: What is the CDKToolkit stack?

`CDKToolkit` is the name of the CloudFormation stack that `cdk bootstrap` creates by default. It holds the bootstrap resources, such as the staging bucket, the ECR repository and the IAM roles that CDK uses during deployment. You can see it in the CloudFormation console for each bootstrapped region. You should not delete it while you still have stacks that depend on it.

## 15: Which packages do CDK v2 projects install?

CDK v2 ships the stable constructs in one package, `aws-cdk-lib`, so you do not install a separate package for each service. You also install `constructs`, which holds the base `Construct` class, and you install the `aws-cdk` package for the CLI, either globally or as a dev dependency. Some newer or experimental modules are published as separate alpha packages with names ending in `-alpha`.

```bash
npm install aws-cdk-lib constructs
npm install --save-dev aws-cdk
```

## 16: Is CDK v1 still supported?

No. CDK v1 reached end of support on June 1, 2023. The v1 packages were separate per service, such as `@aws-cdk/aws-s3`, and they are no longer updated. New projects should use CDK v2. If you find an old v1 project, plan a migration to v2, which mostly means changing the imports to `aws-cdk-lib` and fixing the APIs that changed.

## 17: How do you define an S3 bucket that is encrypted and blocks public access?

You create an `s3.Bucket` and set the encryption and public access properties. The L2 construct has safe defaults for public access in newer versions, but setting the properties in code makes the intent clear to reviewers.

```javascript
import * as s3 from "aws-cdk-lib/aws-s3";

const bucket = new s3.Bucket(this, "ReportsBucket", {
  encryption: s3.BucketEncryption.S3_MANAGED,
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
  enforceSSL: true,
});
```

## 18: What is a CfnOutput?

`CfnOutput` creates an output value on the CloudFormation stack. After a deploy, the CLI prints the outputs, and other stacks or tools can read them. Use it to show values such as a URL, a bucket name or an API ID that people need after the deploy.

```javascript
import { CfnOutput } from "aws-cdk-lib";

new CfnOutput(this, "ApiUrl", {
  value: api.url,
  description: "Base URL of the API",
});
```

## 19: What is the env property of a stack?

The `env` property sets the AWS account and region that a stack targets. You pass it through `StackProps`. When you set both `account` and `region`, the stack is environment-specific, so CDK can look up existing resources, such as a VPC, at synth time. If you set neither, the stack is environment-agnostic.

```javascript
new StorageStack(app, "StorageDev", {
  env: { account: "123456789012", region: "eu-west-1" },
});
```

## 20: What is an environment-agnostic stack?

An environment-agnostic stack has no account or region set in `env`. The CLI can deploy it to whatever account and region your credentials point to. It cannot use lookups, such as `Vpc.fromLookup`, because CDK does not know which account to query at synth time. Use it for simple stacks, and use explicit environments when you need lookups or several accounts.

## 21: What is the removal policy?

`removalPolicy` tells CloudFormation what to do with a resource when the stack is deleted or when the resource is removed from the template. The values are `DESTROY`, `RETAIN` and `SNAPSHOT`. Many stateful L2 constructs, such as buckets and tables, default to `RETAIN`, so their data stays after a stack is deleted.

```javascript
import { RemovalPolicy } from "aws-cdk-lib";

const table = new dynamodb.Table(this, "Orders", {
  partitionKey: { name: "id", type: dynamodb.AttributeType.STRING },
  removalPolicy: RemovalPolicy.RETAIN,
});
```

## 22: How do you add tags to all resources in a stack?

Use the `Tags` class. `Tags.of(scope).add(key, value)` applies a tag to every taggable resource under that scope. You can call it on the app to tag every stack, or on one stack to tag only its resources. Tags are also useful for cost allocation reports.

```javascript
import { Tags } from "aws-cdk-lib";

Tags.of(app).add("Team", "payments");
Tags.of(app).add("Environment", "dev");
```

## 23: What is a Token in CDK?

A token is a placeholder for a value that is not known until deployment, for example the name of a bucket that CloudFormation generates. Tokens look like strings or numbers in your code, but the CDK engine replaces them with CloudFormation references, such as `Fn::GetAtt` or `Ref`, when it synthesizes the template. This is why you can pass `bucket.bucketName` to another resource before the bucket exists.

## 24: What is the construct tree and what is a construct path?

Every construct has a parent, and the chain of parents forms the construct tree. The path of a construct is the list of IDs from the root down to the construct, joined by slashes, for example `Storage/ReportsBucket/Resource`. The path is used to generate logical IDs in the template, so changing a path can cause resources to be replaced.

## 25: What is a construct ID?

The construct ID is the string you pass as the second argument when you create a construct, for example `'ReportsBucket'` in `new s3.Bucket(this, 'ReportsBucket', ...)`. It must be unique among the siblings in the same scope. CDK uses it to build the path and the logical ID, so pick names that will not change as the code evolves.

## 26: What is a logical ID?

The logical ID is the name of a resource inside a CloudFormation template. CDK generates it from the construct path and adds a hash, for example `ReportsBucketAB12CD34`. You usually do not need to set it. If you rename a construct or move it to another scope, the logical ID changes, and CloudFormation treats the resource as a new one.

## 27: What is the cdk.context.json file?

`cdk.context.json` stores values that CDK looked up during synth, such as the VPC IDs or availability zones returned by `Vpc.fromLookup`. This file makes the synth output stable, because the same values are reused on every run. Commit it to source control. If you need fresh values, delete the matching key or run `cdk context --reset` with the key name.

## 28: What are context values?

Context values are key-value settings that you pass to the app. You can set them in `cdk.json` under the `context` key, on the command line with `-c key=value`, or in `cdk.context.json` for lookups. Read them in code with `app.node.tryGetContext('key')`. Context is a good way to switch between environments or feature options without changing code.

```javascript
const stage = app.node.tryGetContext("stage") ?? "dev";
```

## 29: What is the difference between props and attributes of a construct?

Props are the input values you pass when you create a construct, such as `bucketName` or `versioned`. Attributes are values that the construct exposes after it is created, such as `bucket.bucketArn` or `queue.queueUrl`. You use attributes to connect resources together, for example passing a queue URL into a Lambda environment variable.

## 30: What does grant mean in CDK?

A `grant` method adds an IAM policy to a principal, such as a Lambda role, so that the principal can use the resource. For example, `bucket.grantRead(fn)` allows the function to read objects from the bucket. Grants are the preferred way to give access because they produce narrow policies and they update automatically when the resource changes.

```javascript
const handler = new lambda.Function(this, "Handler", {
  runtime: lambda.Runtime.NODEJS_22_X,
  handler: "index.handler",
  code: lambda.Code.fromAsset("lambda"),
});

bucket.grantRead(handler);
```

## 31: How do you create a Lambda function with CDK?

You create a `lambda.Function` construct with a runtime, a handler and code. The handler is the file and function name, for example `index.handler`, and the code is usually loaded from a local folder with `Code.fromAsset`. CDK zips the folder during deploy and uploads it to the bootstrap bucket.

## 32: What is NodejsFunction?

`NodejsFunction` is a Lambda construct from `aws-cdk-lib/aws-lambda-nodejs`. You point it at a TypeScript or JavaScript entry file, and it bundles the code and its dependencies with esbuild before deployment. It is simpler than `lambda.Function` for Node.js projects because you do not need to build the code first. Bundling runs on your machine or in a Docker image when esbuild is not available.

```javascript
import { NodejsFunction } from "aws-cdk-lib/aws-lambda-nodejs";

const fn = new NodejsFunction(this, "OrderHandler", {
  entry: "lambda/orders.ts",
  runtime: lambda.Runtime.NODEJS_22_X,
});
```

## 33: How do you create a DynamoDB table with CDK?

You create a `dynamodb.Table` with a partition key and, optionally, a sort key. You also set the billing mode. For new code, use the `billing` property with `Billing.onDemand()` or `Billing.provisioned()`, because the older `billingMode` property has been replaced in recent CDK versions.

```javascript
import * as dynamodb from "aws-cdk-lib/aws-dynamodb";

const orders = new dynamodb.Table(this, "Orders", {
  partitionKey: { name: "customerId", type: dynamodb.AttributeType.STRING },
  sortKey: { name: "orderId", type: dynamodb.AttributeType.STRING },
  billing: dynamodb.Billing.onDemand(),
});
```

## 34: What is the difference between Stack and Construct?

`Stack` is a special kind of construct that maps to one CloudFormation stack. It has its own region, account and template. A plain `Construct` is a building block inside a stack, and it has no template of its own. You use `Stack` to split the app into deployable units and `Construct` to group resources inside a unit.

## 35: How do you list the stacks in an app?

Run `cdk list` or the short form `cdk ls`. The CLI synthesizes the app and prints the stack IDs, one per line. Use it to check the names before you run `cdk deploy` with a stack name, or to script a deploy over every stack.

## 36: How do you deploy one stack when the app has several?

Pass the stack ID to the deploy command, for example `cdk deploy StorageDev`. If you use a stack that depends on another stack, the CLI also deploys the dependency. You can pass several IDs or use a wildcard. Use `--all` to deploy every stack in the app.

## 37: What is the CDK CLI version and why does it matter?

The CLI version should match the version of `aws-cdk-lib` in the project. The CLI and the library work together, so an old CLI can fail with a new library, and a new CLI can produce output that an old library does not expect. Check the versions with `npx cdk --version` and `npm ls aws-cdk-lib`, and update them together.

## 38: Why run the CLI with npx instead of a global install?

Running `npx cdk` uses the `aws-cdk` package from the project's `node_modules`, so every developer and CI job uses the same version. A global install can drift between machines. Many teams keep only the local dev dependency and avoid installing the CLI globally.

## 39: What does the constructs package do?

The `constructs` package provides the base `Construct` class and the construct tree. `aws-cdk-lib` depends on it, and your own constructs import `Construct` from it. Keeping it as a separate package lets libraries share the same tree types, which prevents errors when two libraries are used in one app.

## 40: How do you pass a value from the app into a stack?

Create a props interface that extends `StackProps`, add your own fields, and pass them to the stack constructor. This keeps the stack reusable and easy to test, because the caller decides the values. It is better than reading environment variables inside the stack, because the inputs are visible in the code.

```javascript
interface StorageStackProps extends StackProps {
  stage: string;
}

export class StorageStack extends Stack {
  constructor(scope: Construct, id: string, props: StorageStackProps) {
    super(scope, id, props);
    // use props.stage here
  }
}
```

## 41: What is Duration in CDK?

`Duration` is a helper class from `aws-cdk-lib` that represents a length of time. You create it with methods such as `Duration.seconds(30)`, `Duration.minutes(5)` or `Duration.hours(1)`. Many properties use it, for example the timeout of a Lambda function or the expiry of a queue message, so you do not have to convert units by hand.

```javascript
import { Duration } from "aws-cdk-lib";

const fn = new NodejsFunction(this, "Worker", {
  entry: "lambda/worker.ts",
  timeout: Duration.seconds(30),
});
```

## 42: How do you set the memory and timeout of a Lambda function?

Set `memorySize` as a number of megabytes and `timeout` with `Duration`. Memory also controls the CPU share, so a higher memory size often makes a CPU heavy function finish faster. Set the timeout above the longest expected run, but below the time that the caller will wait, for example the API Gateway limit.

## 43: What is the entry file of a CDK app?

The entry file is the script that creates the `App`, instantiates the stacks and calls `app.synth()` at the end. In a new TypeScript project it is usually `bin/app.ts`. The CLI runs this file each time it synthesizes, so keep it small and put the resource definitions in stack classes.

## 44: What is a CDK project's typical folder layout?

A typical project has a `bin` folder for the entry file, a `lib` folder for the stack and construct classes, a `test` folder for tests, and a `cdk.json` file at the root. Lambda source code usually goes in a separate `lambda` folder. Generated files, such as `cdk.out`, should be in `.gitignore`.

## 45: Why should cdk.out not be committed to source control?

`cdk.out` is generated by synth and it changes every time you run the app. It contains the CloudFormation templates and staged assets. You can always create it again with `cdk synth`, so committing it adds noise and can lead to confusion about which version is deployed. Add it to `.gitignore`.

## 46: What does the outdir of the App do?

The `outdir` property of `App` sets the folder where the cloud assembly is written. If you do not set it, the CLI uses `cdk.out`. The cloud assembly includes one template file for each stack, a `manifest.json` file that lists the stacks and assets, and copies of the staged assets. The CLI reads this folder when it deploys.

## 47: How do you pass a value from one stack output to another stack?

You can read the value of an attribute from the first stack and pass it into a construct in the second stack. CDK creates a CloudFormation export and an import for you. The two stacks must be in the same account and region, and the first stack must be deployed before the second one. Use this for simple links, and read the moderate section for the details.

## 48: What is an IAM role in CDK?

An IAM role is an identity that AWS services, such as Lambda, use to call other AWS services. CDK creates a role for you when you create a Lambda function or an ECS task. You can also create your own role with `iam.Role` and attach policies to it. Grants and policy statements add permissions to the role.

## 49: How do you add a policy statement to a role manually?

Use `addToRolePolicy` on the role, or `addToPrincipalPolicy` on a construct that has a principal, and pass an `iam.PolicyStatement`. The statement names the actions, the resources and the effect. Prefer grant methods first, because they are shorter and less likely to be too broad.

```javascript
import * as iam from "aws-cdk-lib/aws-iam";

fn.addToRolePolicy(
  new iam.PolicyStatement({
    actions: ["ssm:GetParameter"],
    resources: [`arn:aws:ssm:${this.region}:${this.account}:parameter/app/*`],
  }),
);
```

## 50: What is the difference between cdk deploy and the CloudFormation console deploy?

`cdk deploy` builds the template from your code, uploads assets, and then runs a CloudFormation update with the result. The CloudFormation console deploys a template you upload yourself. With CDK, the code is the source of truth, so you should avoid editing the stack by hand in the console, because the next deploy can overwrite or conflict with those changes.

# Moderate Questions (51-100)

## 51: How do you put a Lambda function behind an API Gateway REST API?

Use `LambdaRestApi` from `aws-cdk-lib/aws-apigateway`. It creates a REST API and sends every request to the Lambda function. CDK adds the permission that lets API Gateway invoke the function. If you need separate routes, create a `RestApi` and add resources and methods yourself.

```javascript
import * as apigw from "aws-cdk-lib/aws-apigateway";

const api = new apigw.LambdaRestApi(this, "OrdersApi", {
  handler: ordersFn,
  proxy: true,
});
```

## 52: What does grantRead and grantReadWrite do under the hood?

These methods add an IAM policy statement to the principal's role or resource policy. The statement lists only the actions that match the read or write pattern for that resource, for example `s3:GetObject` and `s3:ListBucket` for `grantRead` on a bucket. They also add the KMS decrypt permission when the resource uses a customer managed key. Check the generated policy with `cdk synth` if you are not sure what it allows.

## 53: How do you pass environment variables to a Lambda function?

Use the `environment` property of the function. Put values that are known at deploy time, such as a table name, in the object. Use attributes from other constructs for the values, so CloudFormation sets them in the right order. Do not put secrets in plain environment variables. Read them from Secrets Manager or SSM at runtime.

```javascript
const fn = new NodejsFunction(this, "Writer", {
  entry: "lambda/writer.ts",
  environment: {
    TABLE_NAME: orders.tableName,
    STAGE: stage,
  },
});
```

## 54: How do you share a resource between two stacks?

Create the resource in one stack and expose it as a public property or pass it through the props of the second stack. CDK then creates a CloudFormation export in the first stack and an import in the second. This works in the same account and region. Make sure the first stack is deployed before the second one, because CloudFormation needs the export to exist.

```javascript
// storage-stack.ts
export class StorageStack extends Stack {
  public readonly table: dynamodb.Table;
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);
    this.table = new dynamodb.Table(this, 'Orders', { /* ... */ });
  }
}

// app.ts
const storage = new StorageStack(app, 'Storage');
new ApiStack(app, 'Api', { table: storage.table });
```

## 55: What are the problems with Fn.importValue and cross-stack exports?

A CloudFormation export cannot be deleted while another stack imports it, so you cannot remove the output or change the value in a simple way. This makes the first stack hard to change. Also, the two stacks become tied together in the deploy order. For resources that change often, pass values through SSM parameters or a shared stack instead, so each stack can be updated on its own.

## 56: How do you use context lookups such as Vpc.fromLookup?

`Vpc.fromLookup` asks the AWS account for an existing VPC that matches your filter at synth time. The stack must have an explicit `env` with an account and a region, because CDK needs them to make the call. The result is saved in `cdk.context.json`, so later synths use the same value. Commit that file, or the output can change on each machine.

```javascript
import * as ec2 from "aws-cdk-lib/aws-ec2";

const vpc = ec2.Vpc.fromLookup(this, "SharedVpc", {
  vpcName: "shared-network",
});
```

## 57: What are Aspects and when would you use them?

An Aspect is an object that visits every construct under a scope and can change or check it. You use it to apply rules across a whole app, such as enforcing encryption on every bucket or adding a tag. Aspects run during synth, after the constructs are created and before the template is written. They are a good way to add a policy that every team must follow.

```javascript
import { Aspects, IAspect } from 'aws-cdk-lib';
import { IConstruct } from 'constructs';
import * as s3 from 'aws-cdk-lib/aws-s3';

class RequireVersioning implements IAspect {
  visit(node: IConstruct) {
    if (node instanceof s3.CfnBucket) {
      node.versioningConfiguration = { status: 'Enabled' };
    }
  }
}

Aspects.of(app).add(new RequireVersioning());
```

## 58: How do you write a unit test for a CDK stack?

Use the `assertions` module from `aws-cdk-lib`. Create the stack in a test, create a `Template` with `Template.fromStack`, and then check the result with methods such as `hasResourceProperties` and `resourceCountIs`. Tests are fast because they only synthesize the template and do not deploy anything. Use a Jest or Vitest runner, since the module works with any test framework.

```javascript
import { App } from "aws-cdk-lib";
import { Template } from "aws-cdk-lib/assertions";
import { StorageStack } from "../lib/storage-stack";

test("bucket is versioned", () => {
  const app = new App();
  const stack = new StorageStack(app, "Test");
  const template = Template.fromStack(stack);

  template.hasResourceProperties("AWS::S3::Bucket", {
    VersioningConfiguration: { Status: "Enabled" },
  });
});
```

## 59: What is a snapshot test in CDK and what is its weakness?

A snapshot test saves the synthesized template to a file and fails when the template changes. It catches accidental changes, such as a property that disappears after a refactor. Its weakness is noise: any change, including an intended one, makes the test fail, so people update the snapshot without reading it. Combine snapshots with a few precise assertions for the rules that matter.

## 60: What is CDK Pipelines?

CDK Pipelines is a construct library, in `aws-cdk-lib/pipelines`, that builds a CI/CD pipeline from CDK code. It creates an AWS CodePipeline with a source step, a synth step and deploy stages for each environment. The pipeline updates itself when you change its definition, which is called self-mutation. You define the pipeline once, and each change to the code is deployed through the stages.

## 61: How do you create a basic CDK pipeline?

Create a `CodePipeline` with a `ShellStep` that runs your install, build and synth commands. Then add one or more stages with `pipeline.addStage`. The source is usually a GitHub or CodeConnections connection. The synth output must be the cloud assembly in `cdk.out`, so the pipeline has a place to read the templates.

```javascript
import {
  CodePipeline,
  CodePipelineSource,
  ShellStep,
} from "aws-cdk-lib/pipelines";

const pipeline = new CodePipeline(this, "Pipeline", {
  synth: new ShellStep("Synth", {
    input: CodePipelineSource.connection("my-org/my-repo", "main", {
      connectionArn: connectionArn,
    }),
    commands: ["npm ci", "npm run build", "npx cdk synth"],
  }),
});
```

## 62: What is a Stage in CDK?

A `Stage` is a container for a set of stacks that deploy together, usually one per environment, such as dev, test and prod. You create a class that extends `Stage` and add the stacks inside it. CDK Pipelines then deploys each stage in order. Stages also let you give each environment its own account and region.

```javascript
import { Stage, StageProps } from 'aws-cdk-lib';

export class AppStage extends Stage {
  constructor(scope: Construct, id: string, props: StageProps) {
    super(scope, id, props);
    new StorageStack(this, 'Storage');
    new ApiStack(this, 'Api');
  }
}
```

## 63: How do you read the output of cdk diff?

The output shows each resource with the change type, such as `[+]` for added, `[-]` for removed and `[~]` for changed. For a changed resource, it lists the properties and whether each change needs replacement. Look for "Replacement: Yes" or "replace" in the output, because a replaced database or bucket can lose data. Also check IAM changes, since they can widen access.

## 64: What is hotswap deployment?

Hotswap is a way to update some resources, such as Lambda code, ECS task definitions and Step Functions definitions, without a full CloudFormation update. The CLI calls the service APIs directly, so the change takes seconds instead of minutes. It is meant for development only. It leaves the CloudFormation template out of date, so you should run a normal deploy before a release.

```bash
npx cdk deploy --hotswap
```

## 65: What is the difference between cdk deploy --hotswap and cdk watch?

`cdk deploy --hotswap` runs one hotswap deployment. `cdk watch` watches the project files and runs a hotswap deployment each time a file changes, so you can keep editing code while the stack updates. Both use the same limits. Use `cdk watch` for an active development loop, and use a normal `cdk deploy` before you merge or release.

## 66: What are the limits of hotswap?

Hotswap only works for a fixed list of resource types and property changes. A change to a resource that is not on the list, such as a new IAM policy or a new bucket, needs a normal CloudFormation deploy. The CLI falls back to a full deploy only when you use the fallback option. Read the current list in the CDK Developer Guide, because it grows over time.

## 67: What does the --exclusively flag do?

`--exclusively` deploys only the stack you name, and skips the stacks it depends on. Without the flag, the CLI deploys the dependencies first. Use it when you know the dependencies have not changed, to save time. Be careful, because the dependency may be out of date and the deploy can fail.

## 68: How do you set a dependency between two stacks?

Call `addDependency` on the stack that must deploy last. CDK also adds dependencies automatically when one stack uses a value from another stack. The CLI uses the dependency graph to choose the deploy order, and it fails with an error when two stacks depend on each other.

```javascript
const api = new ApiStack(app, "Api");
const storage = new StorageStack(app, "Storage");
api.addDependency(storage);
```

## 69: What is the difference between StringParameter.valueFromLookup and valueForStringParameter?

`valueForStringParameter` returns a token, so CloudFormation reads the SSM parameter at deploy time. `valueFromLookup` reads the value at synth time through the CLI and saves it in `cdk.context.json`. Use the token version for values that can change between deploys, and use the lookup version only when you need the actual value in your code, for example to pick a count or a name.

## 70: What is a custom resource in CDK?

A custom resource lets CloudFormation call your own code during a deploy, for example to create a resource that CloudFormation does not support. CDK provides `Provider` and `AwsCustomResource` in `aws-cdk-lib/custom-resources`. `AwsCustomResource` calls an AWS SDK API on create, update and delete, so you do not write a Lambda function for simple cases.

```javascript
import {
  AwsCustomResource,
  AwsCustomResourcePolicy,
  PhysicalResourceId,
} from "aws-cdk-lib/custom-resources";

new AwsCustomResource(this, "EnableFeature", {
  onCreate: {
    service: "SSM",
    action: "putParameter",
    parameters: { Name: "/app/flag", Value: "on", Overwrite: true },
    physicalResourceId: PhysicalResourceId.of("app-flag"),
  },
  policy: AwsCustomResourcePolicy.fromSdkCalls({
    resources: AwsCustomResourcePolicy.ANY_RESOURCE,
  }),
});
```

## 71: How do you use an escape hatch to change a property that L2 does not expose?

Get the L1 construct with `node.defaultChild` and set the property on it, for example `(bucket.node.defaultChild as s3.CfnBucket).accelerateConfiguration`. Escape hatches let you use a CloudFormation property that the L2 construct does not expose yet. Use them sparingly, because the L2 defaults and the grant methods no longer know about the change.

```javascript
const cfnBucket = bucket.node.defaultChild as s3.CfnBucket;
cfnBucket.accelerateConfiguration = { accelerationStatus: 'Enabled' };
```

## 72: What is cdk-nag and how do you use it?

`cdk-nag` is a separate open source package that adds Aspects to check your app against rule packs, such as the AWS Solutions and HIPAA rules. It reports the resources that break a rule, for example a bucket without encryption. You add it with `Aspects.of(app).add(new AwsSolutionsChecks())`. It is not part of `aws-cdk-lib`, so install it as a dev dependency.

## 73: How do you keep secrets out of CDK code?

Create the secret in Secrets Manager, either with a `secretsmanager.Secret` construct that generates the value or by reading an existing secret with `Secret.fromSecretNameV2`. Pass the secret to the function, and grant the function permission to read it. The function reads the value at runtime. Never write the plain text value in the code or in `environment`, because it ends up in the template and the stack history.

## 74: How do you create a VPC with CDK?

Create an `ec2.Vpc` with a maximum number of availability zones and the subnet configuration you need. CDK creates public and private subnets, route tables, NAT gateways and an internet gateway. NAT gateways cost money, so set `natGateways` to a lower number for dev environments.

```javascript
import * as ec2 from "aws-cdk-lib/aws-ec2";

const vpc = new ec2.Vpc(this, "AppVpc", {
  maxAzs: 2,
  natGateways: 1,
});
```

## 75: How do you run a load balanced container service with CDK?

Use the L3 pattern `ApplicationLoadBalancedFargateService` from `aws-cdk-lib/aws-ecs-patterns`. It creates the cluster, the task definition, the service, the load balancer and the security groups. You pass the container image and the desired count. For more control, build the parts with the ECS L2 constructs instead of the pattern.

```javascript
import { ApplicationLoadBalancedFargateService } from "aws-cdk-lib/aws-ecs-patterns";
import * as ecs from "aws-cdk-lib/aws-ecs";

new ApplicationLoadBalancedFargateService(this, "WebService", {
  cluster,
  cpu: 256,
  memoryLimitMiB: 512,
  desiredCount: 2,
  taskImageOptions: {
    image: ecs.ContainerImage.fromRegistry("public.ecr.aws/nginx/nginx:latest"),
  },
});
```

## 76: How do you connect an SQS queue to a Lambda function?

Create the queue and the function, then call `fn.addEventSource` with a `SqsEventSource`. CDK adds the permissions for the function to read from the queue and for the event source mapping. Set `batchSize` to control how many messages each invocation gets. Also set up a dead letter queue, so failed messages are kept for review.

```javascript
import { SqsEventSource } from "aws-cdk-lib/aws-lambda-event-sources";

const dlq = new sqs.Queue(this, "OrdersDlq");
const queue = new sqs.Queue(this, "Orders", {
  deadLetterQueue: { queue: dlq, maxReceiveCount: 5 },
});

fn.addEventSource(new SqsEventSource(queue, { batchSize: 10 }));
```

## 77: How do you run a Step Functions state machine from CDK?

Create a `stepfunctions.StateMachine` and pass a definition built from tasks, such as a Lambda invoke task. The state machine's role gets the permissions it needs, and you can grant other constructs permission to start it. Use `DefinitionBody.fromChainable` to pass the chain of steps.

```javascript
import * as sfn from "aws-cdk-lib/aws-stepfunctions";
import * as tasks from "aws-cdk-lib/aws-stepfunctions-tasks";

const invoke = new tasks.LambdaInvoke(this, "Process", {
  lambdaFunction: fn,
  outputPath: "$.Payload",
});

const machine = new sfn.StateMachine(this, "Workflow", {
  definitionBody: sfn.DefinitionBody.fromChainable(invoke),
});
```

## 78: What is a CfnParameter and when do you use it?

`CfnParameter` declares a parameter in the CloudFormation template. The value is supplied at deploy time, through the CloudFormation console or CLI, not by CDK code. Use it for values that an operator must choose at deploy time, such as a licence key, but prefer context values or props for most settings, because parameters are harder to test and to keep in source control.

## 79: How do you create a CloudWatch alarm with CDK?

Create a `cloudwatch.Alarm` from a metric, such as the errors metric of a Lambda function, and set a threshold, an evaluation period and a comparison operator. Connect the alarm to an SNS topic with `addAlarmAction` so that someone gets notified. Alarms in CDK are plain resources, so you can test them with assertions.

```javascript
import * as cloudwatch from "aws-cdk-lib/aws-cloudwatch";
import * as actions from "aws-cdk-lib/aws-cloudwatch-actions";

const alarm = new cloudwatch.Alarm(this, "OrderErrors", {
  metric: fn.metricErrors(),
  threshold: 1,
  evaluationPeriods: 1,
});
alarm.addAlarmAction(new actions.SnsAction(topic));
```

## 80: How do you set a log retention for a Lambda function?

Lambda creates a log group automatically, but the logs never expire by default. The `logRetention` property on the function still works, but it is deprecated. Create a `logs.LogGroup` with a `retention` value and set its removal policy yourself. Then the log group is a normal resource you can see and test in the stack.

```javascript
import * as logs from "aws-cdk-lib/aws-logs";

const logGroup = new logs.LogGroup(this, "WorkerLogs", {
  retention: logs.RetentionDays.ONE_MONTH,
  removalPolicy: RemovalPolicy.DESTROY,
});
```

## 81: How do you run a Lambda function on a schedule with CDK?

Create an `events.Rule` with a `Schedule` and add the function as a target. You can use a rate, such as every five minutes, or a cron expression. EventBridge calls the function on each tick. The rule creates the permission that lets EventBridge invoke the function.

```javascript
import * as events from "aws-cdk-lib/aws-events";
import * as targets from "aws-cdk-lib/aws-events-targets";
import { Duration } from "aws-cdk-lib";

new events.Rule(this, "EveryFiveMinutes", {
  schedule: events.Schedule.rate(Duration.minutes(5)),
  targets: [new targets.LambdaFunction(fn)],
});
```

## 82: How do you write a reusable construct?

Create a class that extends `Construct` and takes a scope, an ID and a props interface. Create the child resources inside it, and expose the useful ones as public readonly properties. Keep the props small and give defaults for the optional values. Publish the construct as a package or keep it in a shared folder, and test it with the assertions module.

```javascript
import { Construct } from 'constructs';
import * as s3 from 'aws-cdk-lib/aws-s3';

export interface SecureBucketProps {
  retainData?: boolean;
}

export class SecureBucket extends Construct {
  public readonly bucket: s3.Bucket;

  constructor(scope: Construct, id: string, props: SecureBucketProps = {}) {
    super(scope, id);
    this.bucket = new s3.Bucket(this, 'Bucket', {
      encryption: s3.BucketEncryption.S3_MANAGED,
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      enforceSSL: true,
      removalPolicy: props.retainData === false ? RemovalPolicy.DESTROY : RemovalPolicy.RETAIN,
    });
  }
}
```

## 83: How do you create an S3 bucket that serves content through CloudFront?

Create the bucket and the distribution, and use an origin from `aws-cdk-lib/aws-cloudfront-origins`. The S3 origin sets up the origin access control, which lets CloudFront read the private bucket while the public cannot. Check the current origin class in the CDK docs, because the S3 origin API has changed across v2 releases.

## 84: How do you deploy the same app to several accounts?

Create one stage or stack set per account and region, and pass the account and region through `env`. Bootstrap every target account and region with `cdk bootstrap`, and give the pipeline account permission to deploy into them with `--trust`. Use a config object keyed by stage name, so each stage gets its own settings.

```bash
npx cdk bootstrap aws://111111111111/eu-west-1 \
  --trust 222222222222 \
  --cloudformation-execution-policies arn:aws:iam::aws:policy/AdministratorAccess
```

## 85: How do you set up a deploy role for GitHub Actions without long-lived keys?

Create an IAM role that trusts the GitHub OIDC provider and limit it to your repository and branch in the trust policy. Then use `aws-actions/configure-aws-credentials` in the workflow with `role-to-assume`. The workflow gets short-lived credentials, so you do not store access keys in GitHub. Run `cdk deploy` after the credentials step.

## 86: How do you handle the version mismatch error between the CLI and aws-cdk-lib?

The error usually says that the cloud assembly was produced by a newer or older version. Update `aws-cdk` and `aws-cdk-lib` to the same version in `package.json`, then run `npm install`. Check the lock file is committed, so CI gets the same versions. Do not mix a global CLI with a local library.

## 87: How do you add a tag only to certain resources?

Use `Tags.of(construct).add` on the scope that holds those resources, or use `Tags.of(resource).add` on a single construct. You can also exclude a resource type with `includeResourceTypes` or `excludeResourceTypes` in the options of `Tags.of(...).add`, which keeps the tag away from resources that do not support it.

## 88: What happens when you rename a construct ID?

The construct path changes, so the logical ID in the template changes. CloudFormation sees a new resource and an old resource. It creates the new one and deletes the old one, which can delete data for stateful resources. Check `cdk diff` before you rename. Use `overrideLogicalId` on the L1 construct if you must keep the old name.

```javascript
const cfnBucket = bucket.node.defaultChild as s3.CfnBucket;
cfnBucket.overrideLogicalId('ReportsBucketOld');
```

## 89: How do you protect a database from accidental deletion?

Set `removalPolicy` to `RETAIN` or `SNAPSHOT`, which keeps the data when the stack is deleted. For Aurora, RDS and DynamoDB, also turn on deletion protection, which is a separate setting that blocks the delete call. Put the database in its own stack, so a change to the app stack cannot touch it.

## 90: How do you manage settings for several environments?

Keep one object for each environment, for example in a `config` folder, and choose one by the `stage` context value. The app reads the object and passes the values to the stacks through props. This keeps the code the same across environments, and the only difference is the input. Avoid `if (stage === 'prod')` checks scattered through the constructs.

```javascript
const stage = app.node.tryGetContext("stage") ?? "dev";
const config = configs[stage];
new ApiStack(app, `Api-${stage}`, { config });
```

## 91: How do you use Stack termination protection?

Set `terminationProtection: true` in the stack props. CloudFormation then blocks a delete of the stack, so `cdk destroy` and console deletes fail until you turn the setting off. Use it for production stacks that hold important resources. It does not stop updates, only deletes.

## 92: How do you configure NodejsFunction bundling?

Pass a `bundling` object with options such as `minify`, `sourceMap`, `externalModules` and `target`. Mark modules that the runtime already provides, such as the AWS SDK v3 in Node.js runtimes, as external so the bundle stays small. Set the `target` to match the runtime version, and turn on `sourceMap` if you want readable stack traces.

```javascript
const fn = new NodejsFunction(this, "Api", {
  entry: "lambda/api.ts",
  runtime: lambda.Runtime.NODEJS_22_X,
  bundling: {
    minify: true,
    sourceMap: true,
    externalModules: [],
  },
});
```

## 93: What is CfnInclude and when do you use it?

`CfnInclude` from `aws-cdk-lib/cloudformation-include` loads an existing CloudFormation template and turns its resources into CDK L1 constructs. You can then change the template in code, and CDK keeps the same logical IDs. Use it as a first step when you move an existing CloudFormation stack to CDK, because it avoids rewriting every resource at once.

## 94: What is cdk import and when do you use it?

`cdk import` brings existing AWS resources under CDK management without recreating them. The CLI asks you for the resource identifiers and then writes a template that matches the resources in the account. Use it when a resource was created by hand and you want CDK to own it from now on. Check the resource type is supported by the import command first.

## 95: What is cdk doctor for?

`cdk doctor` prints information about the local setup, such as the CLI version, the Node.js version, the environment variables, and the credentials. Run it when a command fails with a setup error, and include its output in a bug report. It does not change anything.

## 96: How do you run the deploy in parallel for several stacks?

Use `--concurrency` with `cdk deploy`, for example `cdk deploy --all --concurrency 4`. The CLI deploys stacks that do not depend on each other at the same time, up to the number you set. Stacks that depend on each other still deploy in order. Check the deploy order first with `cdk diff --all`, because parallel deploys make failures harder to trace.

## 97: What is a stack name and why set it yourself?

Each stack has an ID in the app, and the CLI uses it as the CloudFormation stack name, but the name can differ when the stack has `stackName` in its props. A custom name makes it clear which account and stage a stack belongs to. CloudFormation stack names must be unique per account and region, so two stages in one account need different names.

## 98: How do you pick a Lambda runtime in CDK?

Use a value from `lambda.Runtime`, such as `NODEJS_22_X`. The enum lists the runtimes that the CDK version supports, so a newer runtime may need a newer `aws-cdk-lib`. Pick a runtime that AWS still supports, because deprecated runtimes can no longer be created. Check the Lambda runtime support page before a major upgrade.

## 99: How do you handle a Lambda function that needs a container image?

Use `lambda.DockerImageFunction` with a `DockerImageCode.fromImageAsset` pointing at the folder that contains the Dockerfile. CDK builds the image during synth or deploy and pushes it to the bootstrap ECR repository. Use this when the code is larger than the zip limit, or when the function needs system packages.

## 100: What are the main trade-offs when you use CDK instead of Terraform?

CDK uses general purpose programming languages and the AWS constructs, so you can share code, write tests and use the full type system. It only targets AWS, and it deploys through CloudFormation, so you get CloudFormation limits and rollback behavior. Terraform works across many providers and has its own state file, while CDK keeps the state in CloudFormation. Pick the one that matches the team's skills and the cloud footprint.

# Advanced Questions (101-150)

## 101: Walk through what happens when you run cdk synth.

The CLI runs the entry file, which creates the `App` and its stacks. Each construct runs its code and adds children to the tree. Then CDK runs the Aspects, resolves the tokens, and generates a CloudFormation template for each stack. The output goes to the cloud assembly folder with a `manifest.json` file that lists the stacks, their templates, their assets and their dependencies. The deploy step then reads the manifest to find the templates and assets it needs to upload.

## 102: How do tokens get resolved during synth?

A token is an encoded placeholder. During resolution, CDK walks the whole tree and replaces each token with the value it stands for. A reference to another resource becomes `Ref` or `Fn::GetAtt`, a cross-stack reference becomes an export or import, and a lazy value is computed at that point. Tokens let you pass values before they exist, but they also mean you cannot use a token as a normal string inside code that runs at synth time, such as a regular expression or a string comparison.

## 103: How do Aspects run, and what is the order?

Aspects visit every construct under the scope they are added to. The CDK engine walks the tree and calls `visit` on each node, parents before children. Aspects added on the same scope run in the order you added them. If a visit creates new constructs, CDK visits those in a later pass, so a later Aspect can see what an earlier one created. Keep Aspects idempotent, because the same construct can be visited more than once.

## 104: How are logical IDs generated, and why does that matter for refactors?

CDK builds the logical ID from the construct path and then adds a short hash. The path is the list of IDs from the stack down to the resource, excluding the stack ID and the Resource child. If you change the path, by renaming a parent construct or moving the construct to another scope, the logical ID changes and CloudFormation replaces the resource. Keep the paths stable when you refactor, or use `overrideLogicalId` to keep the old name.

## 105: When would you use an escape hatch, and what are its risks?

An escape hatch is code that reaches into the L1 construct to set a property or change the template. It is useful for a new CloudFormation property that the L2 construct does not expose. The risk is that L2 grant methods, defaults and validation do not know about the change, so the template can become invalid or insecure. Keep escape hatches small, wrap them in a documented helper, and add a test that checks the result.

## 106: What roles does the bootstrap stack create, and why does CDK use several?

The bootstrap stack creates a deploy role, a file publishing role, an image publishing role, a lookup role and a CloudFormation execution role. CDK uses the deploy role to call CloudFormation, the publishing roles to upload assets to S3 and ECR, and the lookup role to read values for context lookups. The execution role is what CloudFormation assumes when it creates resources. Splitting the roles lets you limit each one, for example, so a pipeline can publish assets without being able to create IAM roles.

## 107: What is the bootstrap version check, and what happens when it fails?

The bootstrap stack writes its version to an SSM parameter named `/cdk-bootstrap/<qualifier>/version`. The CLI reads this value before it deploys, and it refuses to deploy when the version is lower than the minimum that the app needs. The error tells you to run bootstrap again. Upgrade the bootstrap stack in each account and region when you upgrade the CDK version, and check that the CI role has the permissions to update it.

## 108: Why would you use a custom qualifier or a custom bootstrap template?

The default qualifier is `hnb659fds`, and it gives the bootstrap resources default names. Use a custom qualifier when you need two bootstrap stacks in one account and region, or when another tool already uses the default names. A custom bootstrap template lets you change the roles, the policies or the bucket settings, for example to add a KMS key or to restrict the execution role. Keep the qualifier in the CDK app config, so every stack uses the same one.

## 109: How does hotswap work, and what drift does it create?

Hotswap calls the service APIs directly to update a resource, skipping the CloudFormation update. The stack's template still shows the old state, so CloudFormation thinks the resource is unchanged. The result is drift between the live resource and the template. The next full deploy brings the template back in line, which is why hotswap is only for development. Check drift with CloudFormation drift detection if you use hotswap on a shared account.

## 110: How do you design a reusable L3 construct for several teams?

Start with the use case, not the resources. Accept a small props interface with clear names and validation, and give sensible defaults for everything else. Expose the resources that callers need as readonly properties, and avoid exposing the internal L1 constructs unless callers need them. Version the package with semantic versioning, document the breaking changes, and test it with snapshots and assertions. Teams that use several languages should publish it with jsii.

## 111: What is jsii and why does CDK use it?

jsii is a tool that compiles a TypeScript library and generates bindings for Python, Java, C# and Go. CDK itself is written in TypeScript and uses jsii, so people can write apps in any of these languages with the same construct APIs. If you publish a construct library for several languages, you must write it so that it passes the jsii rules, for example no overloaded methods and no union types in some places.

## 112: Why does an unchanged Lambda function sometimes not redeploy?

CDK hashes the asset folder to name the zip file, so the asset hash changes only when the files change. If you change a file outside the asset folder, such as a shared module that the bundler did not include, the hash stays the same and the function is not updated. Check the bundling settings and `dependsOn` for the file, and use the hash in `cdk.out` to confirm what CDK sees.

## 113: What are the CloudFormation limits that matter for CDK apps?

A stack can hold up to 500 resources, and a template passed inline can be up to 51,200 bytes. A template uploaded to S3 can be up to 1 MB. CDK uploads large templates to the bootstrap bucket by default, but very large stacks still hit the resource limit. Split the app into stacks by lifecycle or by team, and use nested stacks only when a set of resources must be created together.

## 114: What are the trade-offs between nested stacks and separate stacks?

A nested stack is a child stack created by a parent stack, so it deploys with the parent and stays in the same deployment. It is useful for splitting a large template, but it hides the child from the console and makes the stack trace harder to read. Separate stacks have their own lifecycle, their own rollback and their own permissions. Use separate stacks for most cases, and nested stacks when you must keep the resources together in one deploy.

## 115: How does CDK Pipelines self-mutate, and what are the trade-offs?

The pipeline has a first step that synthesizes the app and then runs the `UpdatePipeline` step, which changes the pipeline itself when the pipeline definition in the code has changed. The deploy then continues with the new pipeline. This means you do not have to run a deploy by hand when you change the pipeline. The trade-off is that the pipeline can fail in odd ways when the pipeline code is broken, and it uses extra build minutes for each run.

## 116: How would you migrate an existing CloudFormation stack to CDK?

Start by writing the CDK code that matches the template, then use `CfnInclude` to load the template into the app. Confirm `cdk diff` shows no changes, then move the stack to CDK gradually, one resource type at a time. For resources that were created outside CloudFormation, use `cdk import`. Test the migration in a non-production account first, and back up stateful data before you change any logical ID.

## 117: What is CDK Refactor, and what should you check before you use it?

CDK Refactor is a feature that moves resources between stacks or changes their logical IDs without replacing them. It uses the CloudFormation refactor capability and computes the mapping for you, so a resource can move to another stack without being deleted. It was announced in preview in September 2025, and it may still be marked unstable with a flag, so check the current release notes. Back up stateful data, run the command in a test account, and read the output before you run it on production.

## 118: A deploy fails and the stack is in UPDATE_ROLLBACK_FAILED. What do you do?

The rollback could not restore one or more resources, usually because a resource was changed outside CDK or the role lacks permission. Find the failed resource in the CloudFormation events, and fix the cause, for example by restoring the permission or the resource. Then run `ContinueUpdateRollback` with the resources to skip if you cannot fix them, and deploy again. Keep the CDK code and the live state in sync afterwards, so the next deploy does not fail the same way.

## 119: Someone renamed a construct, and CDK wants to replace the database. How do you handle it?

Stop the deploy and read the `cdk diff` output. The replacement happens because the logical ID changed, which means the construct path changed. Either rename the construct back, or set `overrideLogicalId` on the L1 construct to the old ID. Then the diff shows no replacement. If the rename is wanted, plan a data migration and use the CDK Refactor feature or a manual copy, because the database cannot be renamed in place.

## 120: How do you reduce Lambda cold start time in a CDK project?

Reduce the bundle size with esbuild minification, mark the AWS SDK as external when the runtime includes it, and avoid large libraries that you only use in one path. Pick the right memory size, because more memory means more CPU. Keep SDK clients outside the handler, so they are reused across invocations. Check whether SnapStart supports your runtime before you turn it on, because support differs by language.

## 121: How do you apply least privilege in CDK?

Use grant methods, which create narrow statements for each resource. Avoid wildcard actions and resources in `addToRolePolicy`, and use condition keys when a resource can be shared across stages. Run cdk-nag to find the statements that are too broad, and read the generated policy in `cdk synth` output during review. Keep the roles per function, not shared across functions, so one leaked role does not give access to everything.

## 122: How does CDK handle encryption keys?

Many L2 constructs use AWS managed keys by default. You can pass a customer managed KMS key with the `encryptionKey` property, and CDK adds the key policy and grants that the service needs. Use one key per data classification, not one key for everything, and set the key's removal policy to `RETAIN`. Note that a customer managed key adds cost and needs permissions for every role that reads the data.

## 123: When would you use StackSets instead of CDK for multi-account setup?

StackSets deploys one CloudFormation template to many accounts and regions from a management account. It suits baseline controls that every account needs, such as an audit role or a logging bucket. CDK suits application stacks that have their own code and lifecycle. You can use CDK to produce the template that StackSets deploys, but do not mix the two for the same resource, because the owner of the resource becomes unclear.

## 124: How do you test a CDK app in layers?

Use unit tests with the assertions module for the rules in each construct, and snapshot tests for accidental changes. Add a few integration tests that deploy to a test account and call the outputs. Run the unit tests on every commit, and run the integration tests in a pipeline stage before production. Keep the integration tests cheap, for example by deploying only the stack under test.

## 125: How do you keep synth time low in a large CDK app?

Split the app into several apps or stages, so each `cdk synth` only handles the stacks it needs. Avoid context lookups that run on every synth, and cache the results in `cdk.context.json`. Avoid large loops that create thousands of constructs, and use L3 patterns carefully because they can create many hidden resources. Measure synth time in CI, so the slowdown shows up early.

## 126: Why can context lookups make synth non-deterministic?

A lookup reads the current state of the account, so the result can change between two runs. If the value is not saved in `cdk.context.json`, each developer or CI run can get a different template. CDK saves the first result in the context file, so the next run is stable. Commit the file, and review changes to it, because a change there can change the deployed resources.

## 127: How do you reference a resource in another region?

Set `crossRegionReferences: true` on both stacks in their props. CDK then creates a custom resource that reads the value from the other region's stack output. This is slower and adds a small amount of cost. Prefer keeping the reference inside one region when possible.

## 128: How does a custom resource lifecycle work?

CloudFormation sends a Create, Update or Delete request to the custom resource's Lambda function. The function must send a response to a pre-signed S3 URL, with the status and a physical resource ID. The physical resource ID must stay the same for an update unless the resource is replaced, and the Delete request must not fail when the resource is already gone. If the handler does not respond in time, the stack hangs until the timeout.

## 129: What is the provider framework for custom resources?

The provider framework is a set of CDK components that wrap your handler. It runs the handler with a framework Lambda that handles the response and retries the call. It also supports `isComplete` handlers for long running work, so the framework calls your code again until the operation finishes. Use it when you write a custom resource with long waits, such as waiting for a resource to become active.

## 130: When do you use Lambda layers, and when do you bundle the code instead?

Layers share a set of libraries across functions, and each function gets the same copy. They help when many functions use a large library and you want smaller deploy packages. Bundling with esbuild includes only the code each function uses, which is simpler to version and test. Most teams bundle with `NodejsFunction`, and use layers only for large native dependencies or shared runtimes.

## 131: How do you pass a secret into a CloudFormation resource safely?

Use a dynamic reference, such as `{{resolve:secretsmanager:...}}`, in a CloudFormation property that supports it. CloudFormation reads the value at deploy time, and the template holds only the reference. Some properties do not allow dynamic references, so pass the secret ARN and read the value in the code that runs. Never pass the plain value through the props of a construct, because it appears in the template and the stack events.

## 132: How do you protect production stacks from accidental changes?

Turn on termination protection, set the removal policy of stateful resources to `RETAIN`, and use stack policies to block updates to critical resources. Use separate AWS accounts for production, and limit the deploy role to the pipeline. Require a manual approval step in the pipeline before the production stage. Check the `cdk diff` output in the review, so the team sees every replacement.

## 133: How do you detect drift between a CDK stack and the live resources?

Use CloudFormation drift detection on the stack. It compares the template with the live resource properties and reports the differences. Run it on a schedule in a pipeline, or after an incident. Drift often comes from console edits or hotswap deploys, so the fix is either a full deploy to restore the template or a code change that matches the live state.

## 134: What do you lose when you use an environment-agnostic stack?

You lose the ability to look up existing resources, such as VPCs, because CDK does not know which account to query. You also lose the account specific values, such as the list of availability zones, so the template uses placeholders that must be resolved at deploy time. For production stacks, set an explicit environment so the synth output is predictable.

## 135: How do you scale CDK deployments across many teams?

Give each team its own app and repository, and publish shared constructs as a versioned package. Set up a central pipeline template in CDK Pipelines or a shared CI workflow, and enforce rules with Aspects and cdk-nag. Use separate accounts for each team's workloads, and put shared resources, such as the VPC, in a platform stack that others read through SSM parameters.

## 136: How do you deploy CDK from a CI system that uses a long-lived access key?

You should not. Replace the access key with an IAM role that the CI system assumes through OIDC or another federation method. Limit the trust policy to the repository and the branch, and limit the role to the permissions the deploy needs. Because the credentials expire after a short time, a leaked value is less useful. Remove the old keys from the CI settings once the role works.

## 137: When does a high-level L2 construct leak its abstraction?

A high-level construct hides details, such as the security group rules or the default policy. The abstraction leaks when you need a behavior that the construct does not support, when its defaults conflict with your security needs, or when an update changes the generated resources in a way you did not expect. Read the generated template when you adopt a new construct, and use escape hatches or lower level constructs when the default does not fit.

## 138: How do you use a CloudFormation resource that has no L2 construct yet?

Use `CfnResource` with the type name and properties, or use the L1 construct for that resource type if it exists. L1 constructs are generated from the CloudFormation resource specification, so a new resource type appears in the next CDK release. Until then, `CfnResource` lets you use it with the same deploy flow. Check the CloudFormation resource type list for the exact property names.

```javascript
import * as cdk from "aws-cdk-lib";

new cdk.CfnResource(this, "NewThing", {
  type: "AWS::Example::Thing",
  properties: {
    Name: "demo",
  },
});
```

## 139: How do feature flags change the synthesized output?

Feature flags turn on behavior that may change the template, such as a new IAM policy shape or a different default. They are stored in `cdk.json` and in the context. A new CDK version does not change a project's behavior until you update the flags, which keeps upgrades safe. Run `cdk flags` to see the current values, and review the `cdk diff` after you change a flag.

## 140: How do you read the Replacement column in a change set and in cdk diff?

Each changed property has a replacement value, such as `Never`, `Conditionally` or `Always`. `Always` means the resource is replaced whenever the property changes. `Conditionally` means the change may cause a replacement depending on the other values. Treat any replacement of a stateful resource as a risk, and check the resource type's documentation for the property, because the rule is set by CloudFormation, not CDK.

## 141: How do you handle a schema change in a database that CDK manages?

CDK can create and delete tables, but it does not manage the data inside them. Use a migration tool or a Lambda function that runs in a custom resource or in the deploy pipeline, and keep the migrations in order. Test the migration on a copy of the data first. Do not rely on CloudFormation to change a database schema, because it has no understanding of the data.

## 142: How do you protect a stateful stack from refactoring mistakes?

Put the stateful resources in their own stack, separate from the app stack, so changes to the app do not touch them. Set the removal policy to `RETAIN`, enable deletion protection, and block the stack from being changed with stack policies if needed. Make sure the team reviews the `cdk diff` before every deploy, and avoid moving resources between stacks without a plan.

## 143: Why do cross-stack changes sometimes need two deploys?

When a value moves from one stack to another, CloudFormation must remove the export from the first stack, but it cannot do that while the second stack still imports it. CDK avoids this in many cases by changing the references in the right order, but a rename or a move can still fail with an export error. The fix is to remove the reference in the first deploy, deploy the second stack, and then remove the export in a later deploy. Plan for this when you split a stack.

## 144: What is an asset in CDK, and how does publishing work?

An asset is a file or a folder that CDK uploads during deploy, such as Lambda code, a template or a Docker image. During synth, CDK copies the asset into the cloud assembly folder and computes a hash. During deploy, the CLI uploads the file to the bootstrap bucket or pushes the image to the bootstrap ECR repository, then passes the location to CloudFormation. Assets with the same hash are not uploaded again.

## 145: How would you set up alarms and dashboards for a CDK app?

Create the alarms with the CloudWatch construct library in the same stack as the resources they watch. Put the alarm actions in a shared topic, and pass the topic to each stack through props. Create a dashboard with the metrics that matter, such as errors, duration and throttles. Keep the alarms in code, so every new function gets the same checks.

## 146: What is the impact of changing the default removal policy of a stack?

The removal policy is a template attribute, so changing it is an update that you can see in `cdk diff`. It takes effect when the stack or resource is deleted later. If you change it from `RETAIN` to `DESTROY`, a future delete removes the data. Review that change as carefully as a change to the data itself.

## 147: What do you check after you upgrade the CDK version?

Read the release notes for breaking changes and deprecations, and upgrade the CLI and the library together. Run `cdk diff` on every stack, and confirm that the only changes are the expected ones. Check the feature flags, run the unit tests and snapshot tests, and deploy to a dev account first. Pin the version in the lock file, so the team uses the same version.

## 148: How do you handle a construct that behaves differently across regions?

Some services and resource properties are not available in every region, so a construct can fail in one region and work in another. Check the service availability for the region before you deploy. Use `Stack.of(this).region` in the code to choose a different value per region, and keep the region in the config, so the choice is explicit. Test the stack in each target region, not only in your main region.

## 149: How would you structure a CDK repository for a large team?

Use a monorepo with one folder for shared constructs, one for the apps, and one for the pipelines. Each app has its own stacks, config and tests. Shared constructs are versioned and tested on their own, and apps depend on a specific version. Use CODEOWNERS to give each team ownership of its folder, and require a review of `cdk diff` output for stateful stacks before merge.

## 150: How would you explain the trade-offs of CDK to a team choosing between CDK and CloudFormation directly?

CDK gives reuse, tests, type checks and a shared vocabulary of constructs. It adds a build step, a CLI version to manage and a layer of abstraction that can hide what gets created. Plain CloudFormation is simpler to read and has fewer moving parts, but it is harder to reuse and test at scale. Choose CDK when the team writes TypeScript or Python, needs shared patterns across many stacks and wants tests in the pipeline. Choose plain templates for small setups or when the team wants to avoid a code dependency.
