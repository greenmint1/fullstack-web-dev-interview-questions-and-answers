# AWS CloudFormation Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about AWS CloudFormation: 50 easy, 50 moderate and 50 advanced. The answers cover how CloudFormation works today, including stack refactoring, drift-aware change sets, the IaC generator, Hooks, StackSets and Git sync. Templates are written in YAML, and the code samples that call AWS use JavaScript with AWS SDK v3.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AWS CloudFormation?](#1-what-is-aws-cloudformation)
- [2: What is a CloudFormation template?](#2-what-is-a-cloudformation-template)
- [3: What is a stack?](#3-what-is-a-stack)
- [4: What does this small template do?](#4-what-does-this-small-template-do)
- [5: What is a logical ID and what is a physical ID?](#5-what-is-a-logical-id-and-what-is-a-physical-id)
- [6: What are the main sections of a template?](#6-what-are-the-main-sections-of-a-template)
- [7: What is a parameter?](#7-what-is-a-parameter)
- [8: How do you use a parameter in a template?](#8-how-do-you-use-a-parameter-in-a-template)
- [9: What is a pseudo parameter?](#9-what-is-a-pseudo-parameter)
- [10: What is the Outputs section for?](#10-what-is-the-outputs-section-for)
- [11: What does Fn::GetAtt do?](#11-what-does-fngetatt-do)
- [12: What is Fn::Sub?](#12-what-is-fnsub)
- [13: What is Fn::Join?](#13-what-is-fnjoin)
- [14: What is a condition in CloudFormation?](#14-what-is-a-condition-in-cloudformation)
- [15: What is a mapping?](#15-what-is-a-mapping)
- [16: What is the difference between Parameters and Mappings?](#16-what-is-the-difference-between-parameters-and-mappings)
- [17: What is DependsOn?](#17-what-is-dependson)
- [18: How does CloudFormation decide the order of resources?](#18-how-does-cloudformation-decide-the-order-of-resources)
- [19: What is a stack update?](#19-what-is-a-stack-update)
- [20: What does the deletion policy do?](#20-what-does-the-deletion-policy-do)
- [21: What is UpdateReplacePolicy?](#21-what-is-updatereplacepolicy)
- [22: What is a change set?](#22-what-is-a-change-set)
- [23: What tools can you use to deploy a template?](#23-what-tools-can-you-use-to-deploy-a-template)
- [24: What is the CloudFormation Registry?](#24-what-is-the-cloudformation-registry)
- [25: What is a custom resource?](#25-what-is-a-custom-resource)
- [26: How do you deploy a stack with the AWS CLI?](#26-how-do-you-deploy-a-stack-with-the-aws-cli)
- [27: What does CAPABILITY_IAM mean?](#27-what-does-capability_iam-mean)
- [28: What is a stack status?](#28-what-is-a-stack-status)
- [29: What are stack events?](#29-what-are-stack-events)
- [30: What is a rollback?](#30-what-is-a-rollback)
- [31: What is DISABLE_ROLLBACK?](#31-what-is-disable_rollback)
- [32: How do you see the outputs of a stack?](#32-how-do-you-see-the-outputs-of-a-stack)
- [33: What is a stack policy?](#33-what-is-a-stack-policy)
- [34: What is termination protection?](#34-what-is-termination-protection)
- [35: What does the Export and Fn::ImportValue pair do?](#35-what-does-the-export-and-fnimportvalue-pair-do)
- [36: What is nested stack?](#36-what-is-nested-stack)
- [37: What is the difference between nested stacks and separate stacks?](#37-what-is-the-difference-between-nested-stacks-and-separate-stacks)
- [38: What are the limits you should know about?](#38-what-are-the-limits-you-should-know-about)
- [39: What is a template transform?](#39-what-is-a-template-transform)
- [40: What is AWS SAM?](#40-what-is-aws-sam)
- [41: What is a stack set?](#41-what-is-a-stack-set)
- [42: How do you tag a stack?](#42-how-do-you-tag-a-stack)
- [43: What is the difference between Ref and Fn::GetAtt?](#43-what-is-the-difference-between-ref-and-fngetatt)
- [44: What is Fn::Select and Fn::Split?](#44-what-is-fnselect-and-fnsplit)
- [45: What is Fn::GetAZs?](#45-what-is-fngetazs)
- [46: What is Fn::If?](#46-what-is-fnif)
- [47: What is Fn::Equals and Fn::Not?](#47-what-is-fnequals-and-fnnot)
- [48: What does Fn::Base64 do?](#48-what-does-fnbase64-do)
- [49: What is a resource import?](#49-what-is-a-resource-import)
- [50: What is the difference between a stack and a resource?](#50-what-is-the-difference-between-a-stack-and-a-resource)

### Moderate Questions (51-100)

- [51: What is drift and how do you detect it?](#51-what-is-drift-and-how-do-you-detect-it)
- [52: Why is drift a problem?](#52-why-is-drift-a-problem)
- [53: What are drift-aware change sets?](#53-what-are-drift-aware-change-sets)
- [54: How do you create a drift-aware change set?](#54-how-do-you-create-a-drift-aware-change-set)
- [55: What kinds of drift can drift-aware change sets not fix?](#55-what-kinds-of-drift-can-drift-aware-change-sets-not-fix)
- [56: What is stack refactoring?](#56-what-is-stack-refactoring)
- [57: How does a stack refactoring operation work?](#57-how-does-a-stack-refactoring-operation-work)
- [58: What are the limits of stack refactoring?](#58-what-are-the-limits-of-stack-refactoring)
- [59: What is the IaC generator?](#59-what-is-the-iac-generator)
- [60: What are the limits of the IaC generator?](#60-what-are-the-limits-of-the-iac-generator)
- [61: What is the difference between Cloud Control API and CloudFormation?](#61-what-is-the-difference-between-cloud-control-api-and-cloudformation)
- [62: What are CloudFormation Hooks?](#62-what-are-cloudformation-hooks)
- [63: What types of Hooks exist?](#63-what-types-of-hooks-exist)
- [64: How do you turn on a managed proactive control Hook?](#64-how-do-you-turn-on-a-managed-proactive-control-hook)
- [65: What is a Guard rule?](#65-what-is-a-guard-rule)
- [66: What does a Hook do when it fails?](#66-what-does-a-hook-do-when-it-fails)
- [67: What is Git sync in CloudFormation?](#67-what-is-git-sync-in-cloudformation)
- [68: How is Git sync different from a normal deploy?](#68-how-is-git-sync-different-from-a-normal-deploy)
- [69: What is a StackSet and how is it different from a stack?](#69-what-is-a-stackset-and-how-is-it-different-from-a-stack)
- [70: What permission models do StackSets use?](#70-what-permission-models-do-stacksets-use)
- [71: What are StackSet operation preferences?](#71-what-are-stackset-operation-preferences)
- [72: What is the purpose of a change set review?](#72-what-is-the-purpose-of-a-change-set-review)
- [73: How do you prevent a stack from replacing a database?](#73-how-do-you-prevent-a-stack-from-replacing-a-database)
- [74: What does CreationPolicy do?](#74-what-does-creationpolicy-do)
- [75: What does UpdatePolicy do?](#75-what-does-updatepolicy-do)
- [76: How do you pass secrets to a template safely?](#76-how-do-you-pass-secrets-to-a-template-safely)
- [77: What is the difference between the resolve SSM types?](#77-what-is-the-difference-between-the-resolve-ssm-types)
- [78: What are SSM parameter types in a template?](#78-what-are-ssm-parameter-types-in-a-template)
- [79: What is a condition function that CloudFormation evaluates early?](#79-what-is-a-condition-function-that-cloudformation-evaluates-early)
- [80: How do you deploy a Lambda function with code from S3?](#80-how-do-you-deploy-a-lambda-function-with-code-from-s3)
- [81: What is the role of a CloudFormation service role?](#81-what-is-the-role-of-a-cloudformation-service-role)
- [82: How do you control who can update a stack?](#82-how-do-you-control-who-can-update-a-stack)
- [83: What is a rollback configuration with alarms?](#83-what-is-a-rollback-configuration-with-alarms)
- [84: How do you validate a template before deploying?](#84-how-do-you-validate-a-template-before-deploying)
- [85: What is cfn-lint?](#85-what-is-cfn-lint)
- [86: How do you handle the cross-stack dependency that a deletion breaks?](#86-how-do-you-handle-the-cross-stack-dependency-that-a-deletion-breaks)
- [87: What is the difference between Fn::ImportValue and nested stack outputs?](#87-what-is-the-difference-between-fnimportvalue-and-nested-stack-outputs)
- [88: What is an AWS::CloudFormation::WaitCondition?](#88-what-is-an-awscloudformationwaitcondition)
- [89: How do you reference a resource that is not in the same stack?](#89-how-do-you-reference-a-resource-that-is-not-in-the-same-stack)
- [90: What happens when you change a property that requires replacement?](#90-what-happens-when-you-change-a-property-that-requires-replacement)
- [91: How do you test CloudFormation templates?](#91-how-do-you-test-cloudformation-templates)
- [92: What is the CloudFormation CLI used for?](#92-what-is-the-cloudformation-cli-used-for)
- [93: What is a resource schema?](#93-what-is-a-resource-schema)
- [94: How do you update a template for multiple environments?](#94-how-do-you-update-a-template-for-multiple-environments)
- [95: What is a stack name prefix pattern?](#95-what-is-a-stack-name-prefix-pattern)
- [96: How do you deal with a stack stuck in UPDATE_ROLLBACK_FAILED?](#96-how-do-you-deal-with-a-stack-stuck-in-update_rollback_failed)
- [97: What is the difference between deploy and create-stack?](#97-what-is-the-difference-between-deploy-and-create-stack)
- [98: How do you keep credentials out of CI logs for CloudFormation?](#98-how-do-you-keep-credentials-out-of-ci-logs-for-cloudformation)
- [99: What does a change set description field help with?](#99-what-does-a-change-set-description-field-help-with)
- [100: How do you reuse template code across many teams?](#100-how-do-you-reuse-template-code-across-many-teams)

### Advanced Questions (101-150)

- [101: How does a custom resource handler report back to CloudFormation?](#101-how-does-a-custom-resource-handler-report-back-to-cloudformation)
- [102: Why must a custom resource keep the same PhysicalResourceId on update?](#102-why-must-a-custom-resource-keep-the-same-physicalresourceid-on-update)
- [103: How should a custom resource handle the Delete request?](#103-how-should-a-custom-resource-handle-the-delete-request)
- [104: What is the CloudFormation provisioning lifecycle for a resource type?](#104-what-is-the-cloudformation-provisioning-lifecycle-for-a-resource-type)
- [105: How does CloudFormation decide whether an update needs a replacement?](#105-how-does-cloudformation-decide-whether-an-update-needs-a-replacement)
- [106: How does stack refactoring keep resources in place?](#106-how-does-stack-refactoring-keep-resources-in-place)
- [107: What is the risk of moving resources between stacks with stack refactoring?](#107-what-is-the-risk-of-moving-resources-between-stacks-with-stack-refactoring)
- [108: How would you split a large monolithic stack safely?](#108-how-would-you-split-a-large-monolithic-stack-safely)
- [109: What causes an update to fail with a "stack is in UPDATE_IN_PROGRESS" error?](#109-what-causes-an-update-to-fail-with-a-stack-is-in-update_in_progress-error)
- [110: How does the Fn::ImportValue lock affect deletes?](#110-how-does-the-fnimportvalue-lock-affect-deletes)
- [111: How do you migrate a resource from one template to another without downtime?](#111-how-do-you-migrate-a-resource-from-one-template-to-another-without-downtime)
- [112: How do you design least privilege IAM for deployments?](#112-how-do-you-design-least-privilege-iam-for-deployments)
- [113: What is a permissions boundary for a CloudFormation service role?](#113-what-is-a-permissions-boundary-for-a-cloudformation-service-role)
- [114: How do stack policies differ from IAM policies?](#114-how-do-stack-policies-differ-from-iam-policies)
- [115: What are the limits of Hooks for security?](#115-what-are-the-limits-of-hooks-for-security)
- [116: How do Hooks behave across nested stacks and StackSets?](#116-how-do-hooks-behave-across-nested-stacks-and-stacksets)
- [117: What is the role of Git sync for multi-environment delivery?](#117-what-is-the-role-of-git-sync-for-multi-environment-delivery)
- [118: How do you design a pipeline that uses drift-aware change sets?](#118-how-do-you-design-a-pipeline-that-uses-drift-aware-change-sets)
- [119: What are the risks of drift-aware change sets?](#119-what-are-the-risks-of-drift-aware-change-sets)
- [120: How do you handle drift on an immutable property?](#120-how-do-you-handle-drift-on-an-immutable-property)
- [121: How do StackSet deployments scale across many accounts?](#121-how-do-stackset-deployments-scale-across-many-accounts)
- [122: How do you recover from a StackSet operation that fails on some accounts?](#122-how-do-you-recover-from-a-stackset-operation-that-fails-on-some-accounts)
- [123: How do StackSets relate to AWS Control Tower and Organizations?](#123-how-do-stacksets-relate-to-aws-control-tower-and-organizations)
- [124: How do you keep templates compatible when resource schemas change?](#124-how-do-you-keep-templates-compatible-when-resource-schemas-change)
- [125: How does CloudFormation handle concurrent edits to the same stack by two pipelines?](#125-how-does-cloudformation-handle-concurrent-edits-to-the-same-stack-by-two-pipelines)
- [126: How would you design a multi-region deployment with CloudFormation?](#126-how-would-you-design-a-multi-region-deployment-with-cloudformation)
- [127: How do you handle a cross-region reference in CloudFormation?](#127-how-do-you-handle-a-cross-region-reference-in-cloudformation)
- [128: What is the cost of nested stacks compared with one big stack?](#128-what-is-the-cost-of-nested-stacks-compared-with-one-big-stack)
- [129: How do you avoid hitting template and stack limits at scale?](#129-how-do-you-avoid-hitting-template-and-stack-limits-at-scale)
- [130: What is the rolling update pattern for a fleet of instances?](#130-what-is-the-rolling-update-pattern-for-a-fleet-of-instances)
- [131: How do you implement blue green deploys with CloudFormation?](#131-how-do-you-implement-blue-green-deploys-with-cloudformation)
- [132: What does the Fn::ForEach transform do?](#132-what-does-the-fnforeach-transform-do)
- [133: How is CDK related to CloudFormation?](#133-how-is-cdk-related-to-cloudformation)
- [134: What are the trade-offs between CDK and raw YAML templates?](#134-what-are-the-trade-offs-between-cdk-and-raw-yaml-templates)
- [135: How does CloudFormation know about the state of a resource?](#135-how-does-cloudformation-know-about-the-state-of-a-resource)
- [136: What happens when a stack update changes a property CloudFormation cannot read back?](#136-what-happens-when-a-stack-update-changes-a-property-cloudformation-cannot-read-back)
- [137: How do you audit who changed a stack?](#137-how-do-you-audit-who-changed-a-stack)
- [138: What is the blast radius of a bad template change?](#138-what-is-the-blast-radius-of-a-bad-template-change)
- [139: How do you recover when a stack has been deleted by mistake?](#139-how-do-you-recover-when-a-stack-has-been-deleted-by-mistake)
- [140: How do you handle a resource that CloudFormation cannot delete?](#140-how-do-you-handle-a-resource-that-cloudformation-cannot-delete)
- [141: Why would a stack update be slow, and how do you speed it up?](#141-why-would-a-stack-update-be-slow-and-how-do-you-speed-it-up)
- [142: How do you design a template so that rollbacks are safe?](#142-how-do-you-design-a-template-so-that-rollbacks-are-safe)
- [143: What is the difference between a stack rollback and a manual revert?](#143-what-is-the-difference-between-a-stack-rollback-and-a-manual-revert)
- [144: How would you structure a multi account landing zone with CloudFormation?](#144-how-would-you-structure-a-multi-account-landing-zone-with-cloudformation)
- [145: How does CloudFormation's deletion of a stack interact with retained resources?](#145-how-does-cloudformations-deletion-of-a-stack-interact-with-retained-resources)
- [146: How do you test a template change against production-like data?](#146-how-do-you-test-a-template-change-against-production-like-data)
- [147: What is an orphaned resource and how do you prevent it?](#147-what-is-an-orphaned-resource-and-how-do-you-prevent-it)
- [148: Walk through how you would investigate a failed production update.](#148-walk-through-how-you-would-investigate-a-failed-production-update)
- [149: How would you handle a change that CloudFormation cannot express?](#149-how-would-you-handle-a-change-that-cloudformation-cannot-express)
- [150: How would you design a CloudFormation delivery process for a large company?](#150-how-would-you-design-a-cloudformation-delivery-process-for-a-large-company)

---

# Easy Questions (1-50)

## 1: What is AWS CloudFormation?

AWS CloudFormation is an infrastructure as code service. You describe AWS resources such as buckets, databases and load balancers in a template file, and CloudFormation creates, updates and deletes them for you. You do not call each service's API by hand.

## 2: What is a CloudFormation template?

A template is a JSON or YAML file that describes the resources you want and how they connect. Most people write YAML because it is shorter and easier to read. Templates can also take inputs, look up values, and output values after deployment.

## 3: What is a stack?

A stack is a group of AWS resources that CloudFormation manages as one unit. You create a stack from a template, and you update or delete the whole stack at once. Deleting the stack deletes the resources it created.

## 4: What does this small template do?

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: A single S3 bucket

Resources:
  AssetsBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-app-assets-123456
```

It declares one resource, an S3 bucket, with the logical ID AssetsBucket. CloudFormation creates the bucket when you deploy the stack.

## 5: What is a logical ID and what is a physical ID?

The logical ID is the name you give a resource in the template, such as AssetsBucket. It must be unique within the template. The physical ID is the name AWS gives the real resource after it is created, such as the actual bucket name. CloudFormation tracks the mapping between the two.

## 6: What are the main sections of a template?

The main sections are AWSTemplateFormatVersion, Description, Metadata, Parameters, Mappings, Conditions, Transform, Resources and Outputs. Only Resources is required. Parameters take input values, Mappings hold lookup tables, Conditions turn resources on or off, and Outputs return values such as URLs or IDs.

## 7: What is a parameter?

A parameter is an input value you pass when you create or update the stack. It lets one template serve many environments, for example dev and prod. You can give a parameter a type, a default value, allowed values and a pattern.

```yaml
Parameters:
  Environment:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - staging
      - prod
```

## 8: How do you use a parameter in a template?

You use the Ref function with the parameter name. For example, Ref Environment returns the value you passed in. You can also use !Ref in YAML short form.

```yaml
Resources:
  LogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/app/${Environment}"
```

## 9: What is a pseudo parameter?

A pseudo parameter is a value AWS fills in for you. Examples are AWS::Region, AWS::AccountId, AWS::StackName and AWS::StackId. You use them with Ref or !Sub, for example !Ref AWS::Region.

## 10: What is the Outputs section for?

Outputs return values from the stack after it is created. You read them in the console, with the CLI, or from another stack with Fn::ImportValue. Typical outputs are a load balancer DNS name, a queue URL or a role ARN.

```yaml
Outputs:
  BucketName:
    Value: !Ref AssetsBucket
    Export:
      Name: app-assets-bucket
```

## 11: What does Fn::GetAtt do?

Fn::GetAtt returns an attribute of a resource, such as the ARN of a role or the DNS name of a load balancer. Ref usually returns the physical ID, while GetAtt returns named attributes. Each resource type documents which attributes it supports.

```yaml
Resources:
  AppRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument: {}
Outputs:
  RoleArn:
    Value: !GetAtt AppRole.Arn
```

## 12: What is Fn::Sub?

Fn::Sub replaces ${Name} placeholders in a string with the value of a parameter, resource or pseudo parameter. It saves you from writing many Join calls. Use ${!Literal} when you want a literal ${...} string that CloudFormation should not replace.

## 13: What is Fn::Join?

Fn::Join combines a list of values into one string with a delimiter. It is useful for building names or ARNs from parts. Fn::Sub is often easier to read for the same job.

```yaml
BucketName: !Join ["-", [my-app, !Ref Environment, assets]]
```

## 14: What is a condition in CloudFormation?

A condition is a named true or false value you define in the Conditions section. You attach it to a resource with the Condition key, and the resource is created only when the condition is true. Use Fn::If to choose between two values.

```yaml
Conditions:
  IsProd: !Equals [!Ref Environment, prod]

Resources:
  BackupBucket:
    Type: AWS::S3::Bucket
    Condition: IsProd
```

## 15: What is a mapping?

A mapping is a fixed lookup table in the Mappings section. You look up a value with Fn::FindInMap, using two or three keys. Mappings are a good place for values that depend on the region, such as an AMI ID per region.

```yaml
Mappings:
  InstanceSizes:
    dev:
      Type: t3.micro
    prod:
      Type: m6i.large

Resources:
  AppServer:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !FindInMap [InstanceSizes, !Ref Environment, Type]
      ImageId: ami-0123456789abcdef0
```

## 16: What is the difference between Parameters and Mappings?

Parameters are values you supply when you deploy, so they can differ for each stack. Mappings are values written inside the template and do not change at deploy time. Use a parameter for a value the user picks, and a mapping for a value that is fixed for each case.

## 17: What is DependsOn?

DependsOn tells CloudFormation to create one resource after another when there is no direct reference between them. CloudFormation already orders resources that use Ref or GetAtt on each other. Use DependsOn only when the order matters and there is no reference to express it.

```yaml
AppServer:
  Type: AWS::EC2::Instance
  DependsOn: InternetGatewayAttachment
```

## 18: How does CloudFormation decide the order of resources?

CloudFormation builds a dependency graph from Ref, GetAtt, and DependsOn. It creates resources with no dependencies in parallel, and it waits for each resource's dependencies before it starts that resource. Deletion runs in the reverse order.

## 19: What is a stack update?

A stack update changes a running stack to match a new template or new parameter values. CloudFormation compares the new template with the current one and changes only the resources that differ. Some changes replace a resource, which means it is deleted and created again.

## 20: What does the deletion policy do?

DeletionPolicy controls what happens to a resource when the stack is deleted or the resource is removed from the template. The values are Delete, Retain, and Snapshot. Use Retain for data you do not want to lose, such as a database or a bucket with important files.

```yaml
UserTable:
  Type: AWS::DynamoDB::Table
  DeletionPolicy: Retain
  UpdateReplacePolicy: Retain
```

## 21: What is UpdateReplacePolicy?

UpdateReplacePolicy controls what happens to the old resource when an update forces CloudFormation to replace it with a new one. It uses the same values as DeletionPolicy. Without it, the old resource is deleted after the new one is created.

## 22: What is a change set?

A change set is a preview of the changes CloudFormation will make to a stack. You create one from a new template or new parameters, read the list of adds, modifies and removes, and then choose to run it. It is a safe way to check a change before it touches live resources.

```bash
aws cloudformation create-change-set \
  --stack-name my-app \
  --change-set-name review-1 \
  --template-body file://template.yaml \
  --parameters ParameterKey=Environment,ParameterValue=prod
```

## 23: What tools can you use to deploy a template?

You can use the console, the AWS CLI (aws cloudformation deploy), the AWS SDKs, AWS CDK, the SAM CLI, and infrastructure as code tools that call CloudFormation under the hood. The CLI command aws cloudformation deploy creates a change set and runs it in one step.

## 24: What is the CloudFormation Registry?

The CloudFormation Registry holds resource types, modules and hooks that you can use in your templates. AWS publishes many resource types there, and you can publish your own private ones. Registering a type lets templates use it like any built-in resource.

## 25: What is a custom resource?

A custom resource lets a template run logic that CloudFormation does not support natively. You declare it with the type Custom::SomeName or AWS::CloudFormation::CustomResource and point it to a Lambda function or an SNS topic. CloudFormation sends a request to that function on create, update and delete, and the function must send a response back.

## 26: How do you deploy a stack with the AWS CLI?

Use aws cloudformation deploy. It creates a change set, runs it and waits until the stack is ready. It is the simplest way to deploy from a script.

```bash
aws cloudformation deploy \
  --stack-name my-app-dev \
  --template-file template.yaml \
  --parameter-overrides Environment=dev \
  --capabilities CAPABILITY_IAM
```

## 27: What does CAPABILITY_IAM mean?

CAPABILITY_IAM tells CloudFormation that the template creates IAM roles, users or policies, and you accept that it will do so. Without this flag, the deploy fails when the template contains IAM resources. CAPABILITY_NAMED_IAM is needed when those IAM resources have custom names.

## 28: What is a stack status?

A stack status shows where the stack is in its life cycle, such as CREATE_IN_PROGRESS, CREATE_COMPLETE, UPDATE_ROLLBACK_COMPLETE or DELETE_FAILED. Statuses that end in _FAILED or ROLLBACK usually need you to read the stack events to find the cause.

## 29: What are stack events?

Stack events are a time-ordered log of every action CloudFormation took on each resource in a stack. Each event shows the logical ID, the status and a reason when something fails. Read them from the bottom up to find the first error.

## 30: What is a rollback?

When a create or update fails, CloudFormation tries to return the stack to its last working state. This is called a rollback. A stack that fails to create is usually deleted during rollback, while a failed update goes back to the previous version.

## 31: What is DISABLE_ROLLBACK?

DISABLE_ROLLBACK is an option that stops CloudFormation from rolling back a failed create. The resources that were created stay in place so you can look at them and fix the problem. It is useful while debugging, but you have to clean up those resources yourself.

## 32: How do you see the outputs of a stack?

You read the Outputs section from the console, or run the describe-stacks command and filter the result with a JMESPath query.

```bash
aws cloudformation describe-stacks \
  --stack-name my-app-dev \
  --query "Stacks[0].Outputs"
```

## 33: What is a stack policy?

A stack policy is a JSON document that protects resources in a stack from being changed by accident during an update. You can block updates to all resources or to specific ones. A stack policy does not stop someone who has permission to change the stack policy itself.

## 34: What is termination protection?

Termination protection stops a stack from being deleted by mistake. When it is on, a delete request fails until someone turns it off. You can enable it when you create the stack or later.

```bash
aws cloudformation update-termination-protection \
  --stack-name my-app-prod \
  --enable-termination-protection
```

## 35: What does the Export and Fn::ImportValue pair do?

A stack exports a value with the Export key in Outputs. Another stack in the same region and account reads it with Fn::ImportValue. This lets stacks share values such as a VPC ID without hard-coding them. The exporting stack cannot be deleted while another stack imports its value.

## 36: What is nested stack?

A nested stack is a stack that is created from inside another stack, using an AWS::CloudFormation::Stack resource. It lets you split a large template into smaller files stored in S3. The parent stack passes parameters down and reads outputs back up.

```yaml
NetworkStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/my-templates/network.yaml
    Parameters:
      Environment: !Ref Environment
```

## 37: What is the difference between nested stacks and separate stacks?

Nested stacks belong to a parent stack, so the parent creates, updates and deletes them as one. Separate stacks are independent, and they share values through exports or through a lookup in the Parameters section. Use nested stacks for parts that always change together.

## 38: What are the limits you should know about?

CloudFormation has limits such as the maximum template size, the number of resources per template and the number of stacks per account. Templates stored in S3 can be larger than templates passed inline. Check the current quotas page in the AWS documentation, since these numbers change over time.

## 39: What is a template transform?

A transform is a macro that rewrites a template before CloudFormation deploys it. The AWS::Serverless-2016-10-31 transform is the best known one, and it turns short SAM syntax into full CloudFormation resources. You declare it in the Transform section.

```yaml
Transform: AWS::Serverless-2016-10-31
```

## 40: What is AWS SAM?

AWS SAM (Serverless Application Model) is an extension of CloudFormation for serverless apps. It adds shorter resource types such as AWS::Serverless::Function and AWS::Serverless::Api. The SAM CLI builds, tests and deploys these templates with CloudFormation.

## 41: What is a stack set?

A stack set deploys the same template to many accounts and regions in one operation. It is useful for baseline setup such as logging roles or security settings. You manage the stack set from an administrator account, and the target accounts run the stack instances.

## 42: How do you tag a stack?

You add tags when you create or update the stack, and CloudFormation applies them to the stack and to supported resources. Tags help with cost reports and access control. Tags you set on the stack are passed down to resources that support tags.

```bash
aws cloudformation deploy \
  --stack-name my-app-dev \
  --template-file template.yaml \
  --tags team=web env=dev
```

## 43: What is the difference between Ref and Fn::GetAtt?

Ref returns a default value for the resource, usually its physical ID or name. Fn::GetAtt returns a named attribute, such as the ARN or endpoint. Use Ref for the ID that another resource needs, and GetAtt when you need a specific detail.

## 44: What is Fn::Select and Fn::Split?

Fn::Split turns a string into a list using a delimiter. Fn::Select picks one item from a list by index. Together they let you pull one part out of a string, such as the first subnet ID from a comma-separated parameter.

```yaml
SubnetId: !Select [0, !Split [",", !Ref SubnetIds]]
```

## 45: What is Fn::GetAZs?

Fn::GetAZs returns the list of Availability Zones in a region. It is useful for spreading subnets or instances across zones without hard-coding zone names. Pass an empty string to use the current region, or pass a region name.

```yaml
AvailabilityZone: !Select [0, !GetAZs ""]
```

## 46: What is Fn::If?

Fn::If returns one of two values based on a condition. It can be used inside properties to pick a value per environment. The first value is used when the condition is true, and the second when it is false.

```yaml
InstanceType: !If [IsProd, m6i.large, t3.micro]
```

## 47: What is Fn::Equals and Fn::Not?

Fn::Equals compares two values and returns true or false. Fn::Not reverses a condition. These functions are used inside the Conditions section to build the rules that decide whether a resource is created.

## 48: What does Fn::Base64 do?

Fn::Base64 encodes a string in Base64. It is used mostly for EC2 user data, which must be Base64 encoded. Combine it with Fn::Sub when the script needs values from the stack.

```yaml
UserData: !Base64 |
  #!/bin/bash
  echo "Environment is ${Environment}"
```

## 49: What is a resource import?

A resource import brings an existing AWS resource under CloudFormation management without recreating it. You write the resource into the template, then create a change set of type IMPORT and pass the resource identifiers. Not every resource type supports import, so check the resource's documentation first.

## 50: What is the difference between a stack and a resource?

A resource is one AWS object defined in a template, such as a Lambda function or a queue. A stack is the set of all resources created from one template in one deployment. You can have many resources in one stack, and each stack belongs to one account and region.

# Moderate Questions (51-100)

## 51: What is drift and how do you detect it?

Drift happens when a resource's real settings no longer match the template, usually because someone changed it in the console or with the CLI. You detect it by running drift detection on the stack or on single resources. The result shows each property as IN_SYNC, MODIFIED, or DELETED, with the expected and actual values.

```bash
aws cloudformation detect-stack-drift --stack-name my-app-prod
aws cloudformation describe-stack-drift-detection-status --stack-drift-detection-id <id>
```

## 52: Why is drift a problem?

The next stack update is built from the template, not from the live resource. If a setting was changed by hand, an update can overwrite that change or fail in a surprising way. Drift also makes it hard to know what is really running, which matters for audits and incident response.

## 53: What are drift-aware change sets?

Drift-aware change sets are a newer kind of change set, launched in November 2025. A normal change set compares the new template only with the last deployed template and ignores drift. A drift-aware change set also compares the new template with the actual state of the resources, so it can show drift and can revert it as part of the update. You create one by passing the deployment mode REVERT_DRIFT to the create-change-set call.

## 54: How do you create a drift-aware change set?

Pass the deployment mode in the CreateChangeSet request. The change set then shows the drift it will revert along with your template changes. Review the change set before you run it, the same as with a normal change set.

```bash
aws cloudformation create-change-set \
  --stack-name my-app-prod \
  --change-set-name fix-drift-1 \
  --template-body file://template.yaml \
  --deployment-mode REVERT_DRIFT
```

## 55: What kinds of drift can drift-aware change sets not fix?

Drift-aware change sets do not reconcile drift on immutable properties. An immutable property is one that cannot change after the resource is created, so a change to it means the resource must be replaced. In that case you must replace the resource yourself or accept the drift.

## 56: What is stack refactoring?

Stack refactoring is a feature that moves resources from one stack to another, or moves them between nested stacks, without deleting and recreating them. It keeps the physical resource and its data in place. It was launched in February 2025, and it helps when a stack has grown too big or when you want to split an ownership boundary.

## 57: How does a stack refactoring operation work?

You choose the source stack and the target stack, then list the resources to move. CloudFormation checks both stacks, shows the changes, and then updates the templates so the resource is owned by the new stack. You must update the templates to match the new layout before you run the refactor, so the two stacks agree on the result.

## 58: What are the limits of stack refactoring?

Stack refactoring does not work for every resource type, and some resources cannot be moved. Both stacks need to be in a state that allows updates, and you should not change the templates during the operation. Test the move in a non-production account first, and check the list of supported resource types in the current documentation.

## 59: What is the IaC generator?

The IaC generator creates a CloudFormation template from resources that already exist in your account. It finds resources through the AWS Cloud Control API, so it works for resources made by the console, the CLI or other tools. You can then review the template, adjust it and import the resources into a stack.

## 60: What are the limits of the IaC generator?

The generator does not cover every resource type that CloudFormation supports, so some resources must be written by hand. The output is a starting point, not a finished template. You often need to remove generated values such as random names, add parameters and check that the template deploys cleanly.

## 61: What is the difference between Cloud Control API and CloudFormation?

Cloud Control API gives one consistent set of create, read, update, delete and list calls across many AWS resource types, using the same resource schemas as CloudFormation. CloudFormation manages a group of resources as a stack, with rollback, change sets and drift detection. The IaC generator uses Cloud Control API to find resources.

## 62: What are CloudFormation Hooks?

Hooks are checks that run before CloudFormation creates, updates or deletes a resource. They can warn about a non-compliant resource or stop the operation. Hooks help enforce rules such as encryption on storage or approved instance types before a bad resource is created.

## 63: What types of Hooks exist?

The main types are managed proactive controls, Guard Hooks, Lambda Hooks and custom Hooks. Managed controls come from the AWS Control Tower control catalog and need no code. Guard Hooks run rules written in the CloudFormation Guard language, Lambda Hooks call your own function, and custom Hooks are written with the CloudFormation CLI.

## 64: How do you turn on a managed proactive control Hook?

You activate the Hook type with the activate-type command, and then set its configuration to choose which controls to apply. In September 2025, AWS added managed controls and a hook activity summary, so these steps need no custom code. Check the current CLI reference for the exact parameters before you use them in a script.

## 65: What is a Guard rule?

A Guard rule is a check written in the CloudFormation Guard policy language. It reads the proposed resource properties and returns a pass or fail. Guard rules are plain text files, so teams can keep them in Git and review them like code.

```text
rule s3_encrypted when resourceType == "AWS::S3::Bucket" {
  Properties.BucketEncryption exists
}
```

## 66: What does a Hook do when it fails?

A Hook can run in warn mode or fail mode. In warn mode the operation goes ahead and the warning is recorded. In fail mode the operation stops and the stack update fails. Choose warn mode when you are rolling out a new rule, and fail mode when the rule must be enforced.

## 67: What is Git sync in CloudFormation?

Git sync lets a stack or resource configuration be linked to a template stored in a Git repository, so the template in the repo is the source of truth. CloudFormation can pick up changes from the repository and apply them. Check the current CloudFormation documentation for the exact setup steps, since this feature has changed recently.

## 68: How is Git sync different from a normal deploy?

A normal deploy is a command you run from a laptop or a pipeline. Git sync connects the repository to the stack, so changes in the repository flow into the stack through CloudFormation. This keeps a clear record of what was deployed and from which commit.

## 69: What is a StackSet and how is it different from a stack?

A stack lives in one account and region. A StackSet is a template definition that CloudFormation deploys as stack instances across many accounts and regions. You manage the StackSet centrally and each instance is a normal stack in its target account.

## 70: What permission models do StackSets use?

StackSets use self-managed permissions or service-managed permissions. With self-managed permissions, you create the IAM roles in the administrator and target accounts yourself. With service-managed permissions, AWS Organizations creates the roles and deploys to accounts in your organization or organizational units.

## 71: What are StackSet operation preferences?

Operation preferences control how a StackSet rollout runs. You set the number of accounts or regions to update at once, the failure tolerance, and the maximum concurrency. These settings let you roll out a change gradually and stop when too many instances fail.

## 72: What is the purpose of a change set review?

A review is the step where a person reads the proposed adds, modifies, removes and replacements before running the change set. A change marked Replacement means the resource will be deleted and created again, which can cause downtime or data loss. Reviewing this list is the main safety check in a CloudFormation workflow.

## 73: How do you prevent a stack from replacing a database?

Set the UpdateReplacePolicy and DeletionPolicy to Retain or Snapshot on the database. Also check the change set for a Replacement flag before you run it. Some properties on a database force replacement, so a small template edit can cause a large outage without this check.

## 74: What does CreationPolicy do?

CreationPolicy makes CloudFormation wait until a resource signals success before it marks the resource as created. It is used with EC2 instances and Auto Scaling groups. The instance runs cfn-signal from its user data to send the signal, and CloudFormation rolls back if the signal does not arrive in time.

```yaml
AppServer:
  Type: AWS::EC2::Instance
  CreationPolicy:
    ResourceSignal:
      Count: 1
      Timeout: PT10M
```

## 75: What does UpdatePolicy do?

UpdatePolicy controls how CloudFormation updates an Auto Scaling group or a Lambda alias. For an Auto Scaling group, you can use a rolling update to replace instances in batches, or a replacing update to build a new group and remove the old one. Setting it protects the service from being replaced all at once.

## 76: How do you pass secrets to a template safely?

Do not put passwords in plain parameters, because parameter values are visible in the stack details. Use a dynamic reference instead. It reads a value from Systems Manager Parameter Store or Secrets Manager at deploy time, and the value is not stored in the template.

```yaml
Resources:
  AppDb:
    Type: AWS::RDS::DBInstance
    Properties:
      MasterUsername: admin
      MasterUserPassword: "{{resolve:secretsmanager:prod/app/db:SecretString:password}}"
```

## 77: What is the difference between the resolve SSM types?

A dynamic reference to a plain String or StringList parameter in SSM Parameter Store uses the form resolve:ssm:name. For a SecureString, the resolve:ssm-secure form works only with some resource properties, so check the resource's documentation first. Secrets Manager is the usual choice for passwords, because its dynamic reference works with more properties.

## 78: What are SSM parameter types in a template?

A parameter with type AWS::SSM::Parameter::Value<String> tells CloudFormation to read the current value of an SSM parameter when you deploy, and use it as the parameter value. A dynamic reference is different: it is resolved inside a resource property. Use the parameter type for values that other stacks publish to Parameter Store, such as a VPC ID.

## 79: What is a condition function that CloudFormation evaluates early?

Conditions are evaluated when the template is processed, before resources are created. Fn::If and Conditions can change which resources and properties exist. A condition can only use parameters, mappings, pseudo parameters and other conditions, so it cannot read an attribute of a resource in the same stack.

## 80: How do you deploy a Lambda function with code from S3?

Upload the zip file to S3 and point the function's Code property to the bucket and key. Pass the object version or a hash in a parameter so a new code upload triggers an update. Without a changing value, CloudFormation sees no change and does not redeploy the function.

```yaml
ApiFunction:
  Type: AWS::Lambda::Function
  Properties:
    Runtime: nodejs22.x
    Handler: index.handler
    Role: !GetAtt FunctionRole.Arn
    Code:
      S3Bucket: !Ref ArtifactBucket
      S3Key: !Sub "api/${CodeVersion}.zip"
```

## 81: What is the role of a CloudFormation service role?

A service role is an IAM role that CloudFormation assumes to create and change resources on your behalf. It lets a person or pipeline deploy resources they may not have permission to create directly. Pass it with the --role-arn option. Give it only the permissions the template needs.

## 82: How do you control who can update a stack?

Use IAM policies that allow cloudformation:UpdateStack for the stack. Combine that with a service role so the caller only needs permission to run CloudFormation, not to create each resource. Stack policies add another layer that protects individual resources from changes.

## 83: What is a rollback configuration with alarms?

A rollback configuration lets you name CloudWatch alarms. CloudFormation watches those alarms during an update and rolls the stack back if one goes into the ALARM state. It gives you an automatic safety net for a bad release, even when every resource reports success.

```bash
aws cloudformation deploy \
  --stack-name my-app-prod \
  --template-file template.yaml \
  --rollback-configuration "RollbackTriggers=[{Arn=arn:aws:cloudwatch:us-east-1:123456789012:alarm:high-5xx,Type=AWS::CloudWatch::Alarm}]"
```

## 84: How do you validate a template before deploying?

Run aws cloudformation validate-template to check the syntax and parameter rules. Use cfn-lint to catch resource property errors and common mistakes. Use Guard rules or Hooks to enforce company policies that the linter does not know about.

## 85: What is cfn-lint?

cfn-lint is an open source linter for CloudFormation templates. It checks property names, types, allowed values and common mistakes against the resource specification. It runs locally and in CI, so errors are found before a deploy starts.

## 86: How do you handle the cross-stack dependency that a deletion breaks?

If stack B imports a value from stack A, CloudFormation will not let you delete stack A while B uses it. You must remove the import from B first, update B, and then delete A. Plan this order for shared stacks such as a VPC or a network stack.

## 87: What is the difference between Fn::ImportValue and nested stack outputs?

Fn::ImportValue reads an export from another independent stack. Nested stack outputs pass values from a child stack to its parent through the GetAtt function on the nested stack resource. Nested outputs keep the relationship inside one deployment, while exports work across separate stacks.

## 88: What is an AWS::CloudFormation::WaitCondition?

A WaitCondition makes CloudFormation wait for an external signal before it continues. The signal is sent to a presigned URL, often from an EC2 instance during boot. It is an older pattern, and CreationPolicy is usually the better choice for instances.

## 89: How do you reference a resource that is not in the same stack?

Use a parameter with the resource's ID or ARN, pass it from the pipeline, or read it from SSM Parameter Store with a dynamic reference or a parameter type. Exports and ImportValue also work when both stacks are in the same account and region. Pick the option that keeps the stacks loosely coupled.

## 90: What happens when you change a property that requires replacement?

CloudFormation creates a new resource with the new property, updates the references that point to it, and then deletes the old one. The change set marks the resource as Replacement. Plan the change carefully, because the physical ID changes and anything that used the old ID must follow.

## 91: How do you test CloudFormation templates?

You can validate syntax with validate-template, lint the template, and run Guard rules or Hooks. For deeper tests, deploy to a short-lived test stack in a sandbox account and run integration tests against it. Clean up the test stack afterward, and check for leftover resources.

## 92: What is the CloudFormation CLI used for?

The CloudFormation CLI (cfn) helps you build custom resource types and custom Hooks. It generates the project scaffolding, validates the schema, runs local tests and registers the type in the Registry. The CLI is not needed for templates that use only built-in resources.

## 93: What is a resource schema?

A resource schema is a JSON document that describes a resource type's properties, required fields, read-only attributes and handlers. CloudFormation and the Registry use it to check templates. When you build a custom resource type, you write the schema first, and the CLI generates code from it.

## 94: How do you update a template for multiple environments?

Use one template with parameters and conditions, and deploy it once per environment with its own stack name and parameter file. Alternatively, keep a separate parameter file per environment and pass it at deploy time. Avoid copying the whole template for each environment, because the copies drift apart.

## 95: What is a stack name prefix pattern?

Many teams name stacks with a pattern such as app-env-component, so a stack name tells you the owner, environment and purpose. Consistent names make it easier to filter stacks in the console and to write policies that match only certain stacks.

## 96: How do you deal with a stack stuck in UPDATE_ROLLBACK_FAILED?

The rollback could not restore some resource to its old state. Read the events to find the failing resource, fix the cause such as a missing permission or a deleted dependency, and then run continue-update-rollback. You can skip resources that cannot be fixed, but that leaves them out of the stack.

```bash
aws cloudformation continue-update-rollback \
  --stack-name my-app-prod \
  --resources-to-skip BrokenResourceLogicalId
```

## 97: What is the difference between deploy and create-stack?

create-stack creates a new stack directly from a template and fails if the stack exists. deploy is a higher-level command that creates a change set, runs it, and creates the stack if it does not exist or updates it if it does. Most scripts use deploy, because the same command works for first and later deployments.

## 98: How do you keep credentials out of CI logs for CloudFormation?

Use IAM roles with short-lived credentials, such as OIDC federation from your CI provider, instead of long-lived access keys. Mask parameter values that are sensitive, and avoid echoing the full stack output. Dynamic references keep secrets out of the template and out of the parameter list.

## 99: What does a change set description field help with?

The description is a short text you set when creating a change set. It gives reviewers context, such as the ticket ID or the reason for the change. It is shown in the change set list, so it is useful when several change sets are waiting for review.

## 100: How do you reuse template code across many teams?

Package common patterns as modules in the CloudFormation Registry, or as nested stack templates in S3 that teams call with their own parameters. Modules give a consistent setup, and they can enforce required properties such as tags and encryption. Publish a version for each change so teams can pin the one they use.

# Advanced Questions (101-150)

## 101: How does a custom resource handler report back to CloudFormation?

CloudFormation sends a request with RequestType, ResponseURL, StackId, RequestId, LogicalResourceId and ResourceProperties. The handler does its work, then PUTs a JSON body to the presigned ResponseURL with Status set to SUCCESS or FAILED. If no response arrives before the timeout, CloudFormation waits about an hour and then fails the resource, which makes a bad handler slow to fail.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({});

export const handler = async (event) => {
  const body = {
    Status: "SUCCESS",
    Reason: `See CloudWatch Logs for ${event.RequestId}`,
    PhysicalResourceId:
      event.PhysicalResourceId ?? `seed-${event.LogicalResourceId}`,
    StackId: event.StackId,
    RequestId: event.RequestId,
    LogicalResourceId: event.LogicalResourceId,
    Data: {},
  };

  try {
    if (event.RequestType !== "Delete") {
      await s3.send(
        new PutObjectCommand({
          Bucket: event.ResourceProperties.Bucket,
          Key: event.ResourceProperties.Key,
          Body: "seeded",
        }),
      );
    }
  } catch (err) {
    body.Status = "FAILED";
    body.Reason = err.message;
  }

  await fetch(event.ResponseURL, {
    method: "PUT",
    headers: { "Content-Type": "" },
    body: JSON.stringify(body),
  });
};
```

The handler must always send a response, including on errors. The Reason field is shown in the stack events.

## 102: Why must a custom resource keep the same PhysicalResourceId on update?

If the physical ID changes on an update, CloudFormation treats the result as a replacement. It creates the new resource, then sends a Delete request to the old physical ID. If the handler returns a new ID for an update that should only modify the resource, you get an unexpected delete of the old one, which can remove data.

## 103: How should a custom resource handle the Delete request?

Delete must be safe to run even when the resource was never fully created, and it must not fail just because the target is already gone. Return SUCCESS for a missing target. Think about the DeletionPolicy of the data, because a Delete request can run during a replacement as well as a stack deletion.

## 104: What is the CloudFormation provisioning lifecycle for a resource type?

For a registered resource type, CloudFormation calls handlers named create, read, update, delete and list. Each handler returns a progress event, and CloudFormation polls until the status is SUCCESS or FAILED. Handlers must be idempotent, so a retry after a timeout does not create a second resource.

## 105: How does CloudFormation decide whether an update needs a replacement?

Each resource type's schema marks some properties as createOnly. If a template change touches a createOnly property, the update requires replacement. Other properties are updated in place. This is why the change set's Replacement column matters.

## 106: How does stack refactoring keep resources in place?

Stack refactoring changes which stack owns a resource, not the resource itself. CloudFormation updates the ownership metadata of the source and target stacks, so the physical resource keeps its ID and data. The operation is only valid when the templates of both stacks reflect the new layout, so the change is a metadata move rather than a create and delete.

## 107: What is the risk of moving resources between stacks with stack refactoring?

If the templates are not updated to match, the next update to either stack may try to delete the resource or create a duplicate. Another risk is a resource with a dependency left in the old stack, such as a security group used by an instance. Map every dependency before the move and verify the resulting templates with a change set in each stack.

## 108: How would you split a large monolithic stack safely?

Start by grouping resources by ownership and change frequency. Create the new stacks with empty or minimal templates, then use stack refactoring to move resources in small batches. After each batch, run a drift check and a change set with no changes in both stacks. Keep the original stack protected with a stack policy until the split is verified.

## 109: What causes an update to fail with a "stack is in UPDATE_IN_PROGRESS" error?

CloudFormation allows only one operation at a time on a stack. Another deploy, a stack refactor, or a previous update that has not finished will block a new update. Check the stack status and wait, or cancel the running operation if you own it.

## 110: How does the Fn::ImportValue lock affect deletes?

An exported value is in use while any stack imports it. CloudFormation blocks changes to the export that would break the importing stack, and it blocks deleting the exporting stack. To change the export, you must first update the importing stack so that it no longer uses the value.

## 111: How do you migrate a resource from one template to another without downtime?

Use a resource import or stack refactoring rather than deleting and recreating it. Set DeletionPolicy to Retain on the old stack so deleting the old stack keeps the resource. Then import it into the new stack, which owns the resource from then on. Test the sequence in a staging account first.

## 112: How do you design least privilege IAM for deployments?

Give the deployment role only the actions for the resource types in the template, and scope each action to the resource ARNs or name prefixes it needs. Use a separate role per stack or per team, and add a permissions boundary. Review the role with IAM Access Analyzer after a few deployments to remove unused actions.

## 113: What is a permissions boundary for a CloudFormation service role?

A permissions boundary is a managed policy that sets the maximum permissions a role can grant. When a template creates an IAM role, the boundary is attached so the new role cannot exceed it. It stops a template from creating a role with more power than your organization allows, even if the template author asks for it.

## 114: How do stack policies differ from IAM policies?

An IAM policy controls who can call CloudFormation APIs and which stacks they can touch. A stack policy controls which resources inside a stack an update can change, and it applies to everyone who updates the stack. You need both: IAM for who can deploy, and the stack policy to protect resources from accidental updates.

## 115: What are the limits of Hooks for security?

Hooks check the configuration that is about to be applied, so they catch bad settings before deploy. They do not stop a person who changes a resource later in the console, and they do not check runtime behavior. Pair them with drift detection and AWS Config rules so problems that appear after deployment are also found.

## 116: How do Hooks behave across nested stacks and StackSets?

Hooks run for each resource that CloudFormation creates, updates or deletes, including resources inside nested stacks. For StackSets, each stack instance runs the same Hooks in its own account and region. Check that the Hook is activated in every target account, because a Hook that is not active there is skipped.

## 117: What is the role of Git sync for multi-environment delivery?

Git sync can link a branch to a stack, so merging to a branch updates the matching environment. A typical setup uses one branch per environment, with code review on the way to production. This gives an audit trail based on commits, but you still need change set review and rollback alarms for safe rollouts.

## 118: How do you design a pipeline that uses drift-aware change sets?

Run drift detection first, and fail the job if the stack has drift you did not expect. Create a drift-aware change set in REVERT_DRIFT mode, store its JSON description as a build artifact, and wait for an approval. Execute the change set only after the approval, and run a post-deploy drift check to confirm the stack matches the template.

## 119: What are the risks of drift-aware change sets?

REVERT_DRIFT changes settings back to the template, so any manual fix in the console is undone. If someone made the change on purpose, such as a quick patch during an incident, the revert can cause an outage. Check the drift report with its expected and actual values before you approve the change.

## 120: How do you handle drift on an immutable property?

Drift-aware change sets do not reconcile immutable properties, so the drift stays after the update. You have two options. Either replace the resource with a planned change that creates a new one and retires the old one, or change the template to match the live value and accept it. Document the decision, because the next drift check will show the same drift otherwise.

## 121: How do StackSet deployments scale across many accounts?

StackSets roll out to accounts and regions in batches controlled by operation preferences. The maximum concurrent accounts and the failure tolerance limit how many instances change at once. For large organizations, use service-managed permissions with automatic deployment to new accounts in an organizational unit.

## 122: How do you recover from a StackSet operation that fails on some accounts?

Look at the stack instance status for each account and region, and read the stack events in the failing accounts. Fix the cause, then retry the operation for only the failed instances. Avoid deleting and recreating the StackSet, because that can remove resources in accounts that were already working.

## 123: How do StackSets relate to AWS Control Tower and Organizations?

Control Tower uses StackSets under the hood for some baseline setup in accounts it manages. You can use your own StackSets with service-managed permissions for organizational units. Control Tower controls and proactive Hooks overlap in purpose, so pick one place to define each rule to avoid conflicting checks.

## 124: How do you keep templates compatible when resource schemas change?

New properties are added to resource types over time, and some properties are deprecated. Pin the resource type version when you use custom types, and test templates against a new version in a non-production account. Watch the CloudFormation release notes, since a schema change can make a formerly valid property a replacement.

## 125: How does CloudFormation handle concurrent edits to the same stack by two pipelines?

It does not merge them. The second update fails while the first is in progress. This protects the stack, but it can cause flaky pipelines. Serialize deployments per stack with a lock in your CI system, so one pipeline waits for the other.

## 126: How would you design a multi-region deployment with CloudFormation?

Use one template and one stack per region, with the region-specific values in parameters or mappings. Keep the global pieces, such as a Route 53 hosted zone or an IAM role used everywhere, in a stack in one primary region. Use StackSets when the same baseline must reach many regions, and plan a deploy order that updates a standby region before the primary.

## 127: How do you handle a cross-region reference in CloudFormation?

Exports and ImportValue work only inside one region of one account. For cross-region values, publish the value to SSM Parameter Store in the source region and read it in the target region, or pass it as a parameter from the pipeline. Keep the dependency explicit, because it cannot be caught by a change set in the other region.

## 128: What is the cost of nested stacks compared with one big stack?

Nested stacks add a deploy step for each child, so a deep tree takes longer. Each nested stack has its own stack events, which makes debugging more steps. Use nested stacks to keep templates small and reusable, and avoid nesting many levels deep when a flat design is simpler.

## 129: How do you avoid hitting template and stack limits at scale?

Split stacks by lifecycle and ownership, so each stack has a manageable number of resources. Move large templates to S3, since passing them inline has a lower size limit. Check the service quotas for your account and request increases before a launch, not during it.

## 130: What is the rolling update pattern for a fleet of instances?

Use an Auto Scaling group with an UpdatePolicy that sets rolling update parameters, such as the minimum instances in service, the batch size and the pause time. CloudFormation replaces instances in batches and waits for the CreationPolicy signals. If a batch fails, the update stops and rolls back.

```yaml
AppGroup:
  Type: AWS::AutoScaling::AutoScalingGroup
  UpdatePolicy:
    AutoScalingRollingUpdate:
      MinInstancesInService: 2
      MaxBatchSize: 1
      PauseTime: PT5M
      WaitOnResourceSignals: true
```

## 131: How do you implement blue green deploys with CloudFormation?

Create a second stack or a second target group for the new version, run smoke tests against it, then shift traffic with a weighted record or a listener rule. Keep the old stack until the new one is healthy. CodeDeploy works with the Lambda alias UpdatePolicy to shift traffic for Lambda in steps.

## 132: What does the Fn::ForEach transform do?

Fn::ForEach is a language extension that repeats a block of resources for each item in a list. It reduces copy and paste when many resources share the same shape. It is processed by CloudFormation before deployment, so the change set shows the expanded resources.

## 133: How is CDK related to CloudFormation?

CDK is a set of code libraries that you write in a language such as TypeScript or JavaScript. When you run cdk synth, it produces a CloudFormation template, and cdk deploy sends that template to CloudFormation. The stack still behaves the same way, with change sets, drift and rollback, so CDK does not replace CloudFormation.

## 134: What are the trade-offs between CDK and raw YAML templates?

CDK gives you loops, functions and shared constructs, which suit large or repeated designs. Raw templates are simpler to review, and they match what CloudFormation shows in change sets. Many teams use CDK for building blocks and keep the generated template in the review process so reviewers see the final output.

## 135: How does CloudFormation know about the state of a resource?

CloudFormation keeps its own record of each resource's logical ID, physical ID and last known properties in the stack. It does not poll every resource all the time, which is why drift exists. Drift detection re-reads the live resource and compares it with that record and the template.

## 136: What happens when a stack update changes a property CloudFormation cannot read back?

Some resources have write-only properties, such as a password, that CloudFormation can set but cannot read. The stack cannot detect drift on those properties. Changing them needs a careful update, because the old value is not visible in the stack.

## 137: How do you audit who changed a stack?

Use AWS CloudTrail to record the CloudFormation API calls, including who called UpdateStack, CreateChangeSet and ExecuteChangeSet. Pair this with the stack event log and the Git history of the template. Together these show what changed, when, and from which commit.

## 138: What is the blast radius of a bad template change?

The blast radius is every resource that a single change can touch. A large stack with shared resources has a big blast radius, because one bad update can replace a database and a load balancer together. Reduce it by splitting stacks, using DeletionPolicy and stack policies, and rolling out changes in small steps.

## 139: How do you recover when a stack has been deleted by mistake?

If the resources had DeletionPolicy Retain, they still exist and you can import them into a new stack. Resources without Retain are gone, so restore data from backups or snapshots where they exist. Termination protection and stack policies reduce this risk in production.

## 140: How do you handle a resource that CloudFormation cannot delete?

Read the stack events to find the cause, such as a non-empty S3 bucket or a security group still in use. Empty the bucket or detach the dependency, then retry the delete. If it still fails, you can skip the resource with the retain-resources option of delete-stack, then clean it up by hand.

```bash
aws cloudformation delete-stack \
  --stack-name my-app-prod \
  --retain-resources StuckBucket
```

## 141: Why would a stack update be slow, and how do you speed it up?

Each resource update waits for the AWS service to finish, and some services take minutes. Dependencies force the order, so a long chain of resources takes longer. Shorten the chain by removing unnecessary DependsOn entries, and split independent parts into separate stacks so they update in parallel.

## 142: How do you design a template so that rollbacks are safe?

Avoid changes that replace stateful resources in the same update as other changes. Use Retain or Snapshot on data stores, test rollbacks in staging, and check that the previous template still deploys. Remember that rollback reverts the stack's resources, but it cannot undo data written by application code during the failed update.

## 143: What is the difference between a stack rollback and a manual revert?

A rollback is automatic and returns the stack to its last known state after a failure. A manual revert is a new update with the older template, which goes through a new change set and can make its own changes. Rollback is only available during an operation that failed, so an old, good release needs a manual revert.

## 144: How would you structure a multi account landing zone with CloudFormation?

Use Control Tower or a similar setup for baseline accounts, then use StackSets with service-managed permissions for shared roles, logging and security services. Keep application stacks in each workload account, and deploy them through a pipeline with a cross account role. Keep shared network resources in a network account and export values through SSM or a sharing service.

## 145: How does CloudFormation's deletion of a stack interact with retained resources?

Retained resources are kept in the account, but CloudFormation no longer manages them. Their names and tags may still conflict with new stacks, and their IAM roles may still have permissions. Clean up retained resources deliberately, and note their ownership so they are not left behind.

## 146: How do you test a template change against production-like data?

Create a copy of the stack in a staging account with the same template and a sanitized copy of the data. Run a change set there first and confirm the Replacement flags match production. Keep the parameter files aligned across environments, because a parameter difference can make a change behave differently in production.

## 147: What is an orphaned resource and how do you prevent it?

An orphaned resource is one that still exists after its stack was deleted, usually because it was retained or created outside CloudFormation. It keeps costing money and can block new stacks with the same name. Prevent it with tags that record the owning stack, regular inventory checks, and a clean-up step in the pipeline.

## 148: Walk through how you would investigate a failed production update.

First, read the stack events from the bottom up to find the first failure and its reason. Check whether the stack is in a rollback state, and whether the failed resource is a replacement that left old resources behind. Verify the cause in CloudTrail and the resource's own logs, then decide whether to fix forward with a new change set or to continue the rollback with skipped resources.

## 149: How would you handle a change that CloudFormation cannot express?

Use a custom resource for a one-off action, such as seeding data, and keep the logic idempotent with a clear PhysicalResourceId. For ongoing behavior, consider an external process that the template calls through an SSM document or a Lambda function. Keep such workarounds small and documented, since they sit outside the normal change set review.

## 150: How would you design a CloudFormation delivery process for a large company?

Keep templates in Git with code review and automated checks, including cfn-lint, Guard rules and Hooks. Use drift-aware change sets with approval for production, and rollback alarms for automatic recovery. Organize stacks by ownership, protect stateful resources with Retain and stack policies, and roll out changes across accounts with StackSets in batches. Review drift and orphaned resources on a schedule so the real state stays close to the templates.
