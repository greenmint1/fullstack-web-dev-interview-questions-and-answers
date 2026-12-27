# Pulumi Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Pulumi: 50 easy, 50 moderate and 50 advanced. The answers cover the current Pulumi CLI and the TypeScript SDK (`@pulumi/pulumi`, `@pulumi/aws` and similar packages), and they mention Pulumi Cloud features such as ESC, Deployments and Pulumi Agents where they matter.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Pulumi?](#1-what-is-pulumi)
- [2: What is infrastructure as code, and where does Pulumi fit?](#2-what-is-infrastructure-as-code-and-where-does-pulumi-fit)
- [3: Which languages can you write Pulumi programs in?](#3-which-languages-can-you-write-pulumi-programs-in)
- [4: What is a Pulumi project?](#4-what-is-a-pulumi-project)
- [5: What is a Pulumi stack?](#5-what-is-a-pulumi-stack)
- [6: What does Pulumi.yaml contain?](#6-what-does-pulumiyaml-contain)
- [7: What does Pulumi.<stack>.yaml hold?](#7-what-does-pulumistackyaml-hold)
- [8: How do you create a new project from a template?](#8-how-do-you-create-a-new-project-from-a-template)
- [9: What does pulumi preview do?](#9-what-does-pulumi-preview-do)
- [10: What does pulumi up do?](#10-what-does-pulumi-up-do)
- [11: What does pulumi destroy do?](#11-what-does-pulumi-destroy-do)
- [12: What does pulumi refresh do?](#12-what-does-pulumi-refresh-do)
- [13: How do you create and select a stack?](#13-how-do-you-create-and-select-a-stack)
- [14: What is a resource in Pulumi?](#14-what-is-a-resource-in-pulumi)
- [15: What is a resource's logical name and why does it matter?](#15-what-is-a-resources-logical-name-and-why-does-it-matter)
- [16: What is a physical name, and how is it different from the logical name?](#16-what-is-a-physical-name-and-how-is-it-different-from-the-logical-name)
- [17: What is an URN in Pulumi?](#17-what-is-an-urn-in-pulumi)
- [18: What is a provider in Pulumi?](#18-what-is-a-provider-in-pulumi)
- [19: How do you install and configure the AWS provider for a TypeScript program?](#19-how-do-you-install-and-configure-the-aws-provider-for-a-typescript-program)
- [20: What is pulumi config and how do you set a value?](#20-what-is-pulumi-config-and-how-do-you-set-a-value)
- [21: How do you store a secret in config?](#21-how-do-you-store-a-secret-in-config)
- [22: How are secrets encrypted in the state file?](#22-how-are-secrets-encrypted-in-the-state-file)
- [23: How do you read config values in TypeScript?](#23-how-do-you-read-config-values-in-typescript)
- [24: What are Outputs and how are they different from plain values?](#24-what-are-outputs-and-how-are-they-different-from-plain-values)
- [25: How do you read an Output's value inside your code?](#25-how-do-you-read-an-outputs-value-inside-your-code)
- [26: What does .apply do?](#26-what-does-apply-do)
- [27: How do you export a value from a stack?](#27-how-do-you-export-a-value-from-a-stack)
- [28: How do you read stack outputs from the CLI?](#28-how-do-you-read-stack-outputs-from-the-cli)
- [29: What is the state file and where is it stored by default?](#29-what-is-the-state-file-and-where-is-it-stored-by-default)
- [30: What is Pulumi Cloud?](#30-what-is-pulumi-cloud)
- [31: How do you log into a backend?](#31-how-do-you-log-into-a-backend)
- [32: What is a self-managed backend and how do you set one?](#32-what-is-a-self-managed-backend-and-how-do-you-set-one)
- [33: What is pulumi stack ls used for?](#33-what-is-pulumi-stack-ls-used-for)
- [34: What is the difference between pulumi stack init and pulumi stack select?](#34-what-is-the-difference-between-pulumi-stack-init-and-pulumi-stack-select)
- [35: How do you see what will change before applying?](#35-how-do-you-see-what-will-change-before-applying)
- [36: What do the symbols in the plan mean?](#36-what-do-the-symbols-in-the-plan-mean)
- [37: What are the main operations Pulumi can do to a resource?](#37-what-are-the-main-operations-pulumi-can-do-to-a-resource)
- [38: When does Pulumi replace a resource instead of updating it?](#38-when-does-pulumi-replace-a-resource-instead-of-updating-it)
- [39: How does Pulumi decide the order of creation?](#39-how-does-pulumi-decide-the-order-of-creation)
- [40: What is pulumi.interpolate for?](#40-what-is-pulumiinterpolate-for)
- [41: What is the difference between pulumi destroy and pulumi stack rm?](#41-what-is-the-difference-between-pulumi-destroy-and-pulumi-stack-rm)
- [42: What does pulumi whoami do?](#42-what-does-pulumi-whoami-do)
- [43: How do you add tags to resources?](#43-how-do-you-add-tags-to-resources)
- [44: How do you check the versions of the Pulumi CLI and the SDK?](#44-how-do-you-check-the-versions-of-the-pulumi-cli-and-the-sdk)
- [45: How do you use the stack name in a program?](#45-how-do-you-use-the-stack-name-in-a-program)
- [46: What is an invoke in Pulumi?](#46-what-is-an-invoke-in-pulumi)
- [47: What is the Pulumi Registry?](#47-what-is-the-pulumi-registry)
- [48: What does the runtime key in Pulumi.yaml do?](#48-what-does-the-runtime-key-in-pulumiyaml-do)
- [49: Should you commit Pulumi state to git?](#49-should-you-commit-pulumi-state-to-git)
- [50: What does pulumi cancel do?](#50-what-does-pulumi-cancel-do)

### Moderate Questions (51-100)

- [51: How do you pass one resource's Output to another resource's input?](#51-how-do-you-pass-one-resources-output-to-another-resources-input)
- [52: What do pulumi.all and pulumi.concat do?](#52-what-do-pulumiall-and-pulumiconcat-do)
- [53: What does dependsOn do, and when do you need it?](#53-what-does-dependson-do-and-when-do-you-need-it)
- [54: What does the protect option do?](#54-what-does-the-protect-option-do)
- [55: What does ignoreChanges do?](#55-what-does-ignorechanges-do)
- [56: What are aliases and why are they used when renaming?](#56-what-are-aliases-and-why-are-they-used-when-renaming)
- [57: What is the parent option?](#57-what-is-the-parent-option)
- [58: How do you build a ComponentResource?](#58-how-do-you-build-a-componentresource)
- [59: Why do you call registerOutputs in a component?](#59-why-do-you-call-registeroutputs-in-a-component)
- [60: What is the provider option, and how do explicit providers work?](#60-what-is-the-provider-option-and-how-do-explicit-providers-work)
- [61: How do you deploy to two AWS regions in one stack?](#61-how-do-you-deploy-to-two-aws-regions-in-one-stack)
- [62: What is a StackReference and how do you use it?](#62-what-is-a-stackreference-and-how-do-you-use-it)
- [63: How do you keep per-stack values out of the code?](#63-how-do-you-keep-per-stack-values-out-of-the-code)
- [64: How do you copy config from one stack to another?](#64-how-do-you-copy-config-from-one-stack-to-another)
- [65: When do you run pulumi refresh?](#65-when-do-you-run-pulumi-refresh)
- [66: How does pulumi import work?](#66-how-does-pulumi-import-work)
- [67: What does pulumi state delete do, and why is it risky?](#67-what-does-pulumi-state-delete-do-and-why-is-it-risky)
- [68: What are pulumi stack export and pulumi stack import for?](#68-what-are-pulumi-stack-export-and-pulumi-stack-import-for)
- [69: What does the --target flag do?](#69-what-does-the---target-flag-do)
- [70: What does --target-dependents do?](#70-what-does---target-dependents-do)
- [71: What does preview --diff show that the normal preview does not?](#71-what-does-preview---diff-show-that-the-normal-preview-does-not)
- [72: What is a transform in Pulumi?](#72-what-is-a-transform-in-pulumi)
- [73: What does deleteBeforeReplace do?](#73-what-does-deletebeforereplace-do)
- [74: What does replaceOnChanges do?](#74-what-does-replaceonchanges-do)
- [75: What does retainOnDelete do?](#75-what-does-retainondelete-do)
- [76: How do you unit test a Pulumi program?](#76-how-do-you-unit-test-a-pulumi-program)
- [77: What is the Automation API?](#77-what-is-the-automation-api)
- [78: How do you run Pulumi in GitHub Actions?](#78-how-do-you-run-pulumi-in-github-actions)
- [79: What is Pulumi ESC?](#79-what-is-pulumi-esc)
- [80: How do you attach an ESC environment to a stack?](#80-how-do-you-attach-an-esc-environment-to-a-stack)
- [81: How do you mark a value as a secret in an ESC environment?](#81-how-do-you-mark-a-value-as-a-secret-in-an-esc-environment)
- [82: What are Pulumi policy packs?](#82-what-are-pulumi-policy-packs)
- [83: What is the difference between mandatory and advisory policies?](#83-what-is-the-difference-between-mandatory-and-advisory-policies)
- [84: How do you run a policy pack during an update?](#84-how-do-you-run-a-policy-pack-during-an-update)
- [85: How do policy packs check a resource?](#85-how-do-policy-packs-check-a-resource)
- [86: How do secret outputs appear in logs?](#86-how-do-secret-outputs-appear-in-logs)
- [87: How do you read a JSON or object config value?](#87-how-do-you-read-a-json-or-object-config-value)
- [88: How does the config namespace work for providers?](#88-how-does-the-config-namespace-work-for-providers)
- [89: How do you recover from a stuck lock after a crashed update?](#89-how-do-you-recover-from-a-stuck-lock-after-a-crashed-update)
- [90: What is the difference between Pulumi and Terraform state?](#90-what-is-the-difference-between-pulumi-and-terraform-state)
- [91: How does Pulumi compare with the AWS CDK?](#91-how-does-pulumi-compare-with-the-aws-cdk)
- [92: What is a dynamic provider?](#92-what-is-a-dynamic-provider)
- [93: What are unknown values during preview?](#93-what-are-unknown-values-during-preview)
- [94: How do you use stack names to avoid naming clashes?](#94-how-do-you-use-stack-names-to-avoid-naming-clashes)
- [95: What is Pulumi Deployments and how is it different from running pulumi up in CI?](#95-what-is-pulumi-deployments-and-how-is-it-different-from-running-pulumi-up-in-ci)
- [96: What is drift and how do you detect it in Pulumi?](#96-what-is-drift-and-how-do-you-detect-it-in-pulumi)
- [97: What is pulumi convert?](#97-what-is-pulumi-convert)
- [98: What is a multi-language component?](#98-what-is-a-multi-language-component)
- [99: How do you start an AI agent session with Pulumi Neo from the terminal?](#99-how-do-you-start-an-ai-agent-session-with-pulumi-neo-from-the-terminal)
- [100: How do you store an OpenAI API key for a stack that calls the model?](#100-how-do-you-store-an-openai-api-key-for-a-stack-that-calls-the-model)

### Advanced Questions (101-150)

- [101: How does the Pulumi engine plan and apply an update?](#101-how-does-the-pulumi-engine-plan-and-apply-an-update)
- [102: How does Pulumi decide that a property change needs a replacement?](#102-how-does-pulumi-decide-that-a-property-change-needs-a-replacement)
- [103: What does the --parallel flag control?](#103-what-does-the---parallel-flag-control)
- [104: How does Pulumi keep the state consistent when an update fails halfway?](#104-how-does-pulumi-keep-the-state-consistent-when-an-update-fails-halfway)
- [105: How does secret encryption work for secrets provider choices?](#105-how-does-secret-encryption-work-for-secrets-provider-choices)
- [106: Why is a self-managed S3 backend risky for concurrent updates?](#106-why-is-a-self-managed-s3-backend-risky-for-concurrent-updates)
- [107: What do you gain from Pulumi Cloud over a self-managed backend?](#107-what-do-you-gain-from-pulumi-cloud-over-a-self-managed-backend)
- [108: How do you migrate a stack from Pulumi Cloud to an S3 backend?](#108-how-do-you-migrate-a-stack-from-pulumi-cloud-to-an-s3-backend)
- [109: How do you design a multi-stack architecture for a large system?](#109-how-do-you-design-a-multi-stack-architecture-for-a-large-system)
- [110: What are the risks of StackReference in a large organization?](#110-what-are-the-risks-of-stackreference-in-a-large-organization)
- [111: How do aliases behave when you move a resource into a component?](#111-how-do-aliases-behave-when-you-move-a-resource-into-a-component)
- [112: How do you refactor a large program without replacing resources?](#112-how-do-you-refactor-a-large-program-without-replacing-resources)
- [113: How do the transforms option and the policy checks interact?](#113-how-do-the-transforms-option-and-the-policy-checks-interact)
- [114: How do you write a resource validation policy with CrossGuard?](#114-how-do-you-write-a-resource-validation-policy-with-crossguard)
- [115: How do you test a policy pack before you enable it for a team?](#115-how-do-you-test-a-policy-pack-before-you-enable-it-for-a-team)
- [116: How does the Automation API help build a self-service platform?](#116-how-does-the-automation-api-help-build-a-self-service-platform)
- [117: What is a LocalWorkspace in the Automation API?](#117-what-is-a-localworkspace-in-the-automation-api)
- [118: How do you protect an agent-driven deployment with the Automation API?](#118-how-do-you-protect-an-agent-driven-deployment-with-the-automation-api)
- [119: How do you write an integration test that deploys real resources?](#119-how-do-you-write-an-integration-test-that-deploys-real-resources)
- [120: How do you test a dynamic provider?](#120-how-do-you-test-a-dynamic-provider)
- [121: What does the diff method of a dynamic provider return?](#121-what-does-the-diff-method-of-a-dynamic-provider-return)
- [122: How do multi-language packages get their SDKs?](#122-how-do-multi-language-packages-get-their-sdks)
- [123: What is the Terraform bridge?](#123-what-is-the-terraform-bridge)
- [124: How does Pulumi ESC provide short-lived cloud credentials?](#124-how-does-pulumi-esc-provide-short-lived-cloud-credentials)
- [125: How do you compose ESC environments?](#125-how-do-you-compose-esc-environments)
- [126: How do you keep an OpenAI or other LLM key out of the state of a stack?](#126-how-do-you-keep-an-openai-or-other-llm-key-out-of-the-state-of-a-stack)
- [127: How would you provision GPU nodes for LLM inference with Pulumi?](#127-how-would-you-provision-gpu-nodes-for-llm-inference-with-pulumi)
- [128: How do you provision access to AWS Bedrock models with Pulumi?](#128-how-do-you-provision-access-to-aws-bedrock-models-with-pulumi)
- [129: How do you handle a vector database in a Pulumi stack?](#129-how-do-you-handle-a-vector-database-in-a-pulumi-stack)
- [130: What are the risks of replacing a vector index or a database that holds embeddings?](#130-what-are-the-risks-of-replacing-a-vector-index-or-a-database-that-holds-embeddings)
- [131: How does Pulumi Neo fit into a team's infrastructure workflow?](#131-how-does-pulumi-neo-fit-into-a-teams-infrastructure-workflow)
- [132: What does a coding agent need to use Pulumi through MCP?](#132-what-does-a-coding-agent-need-to-use-pulumi-through-mcp)
- [133: How do you limit what an AI agent can change in a Pulumi account?](#133-how-do-you-limit-what-an-ai-agent-can-change-in-a-pulumi-account)
- [134: What is the risk of letting an LLM write Pulumi code without review?](#134-what-is-the-risk-of-letting-an-llm-write-pulumi-code-without-review)
- [135: How would you design an agent that provisions a sandbox per user?](#135-how-would-you-design-an-agent-that-provisions-a-sandbox-per-user)
- [136: How do you handle resources that must survive a stack destroy?](#136-how-do-you-handle-resources-that-must-survive-a-stack-destroy)
- [137: How do you use Pulumi Deployments drift remediation safely?](#137-how-do-you-use-pulumi-deployments-drift-remediation-safely)
- [138: How do review stacks work with Pulumi Deployments?](#138-how-do-review-stacks-work-with-pulumi-deployments)
- [139: How do you handle a stack that takes too long to preview or update?](#139-how-do-you-handle-a-stack-that-takes-too-long-to-preview-or-update)
- [140: How do you find a resource that the program no longer declares?](#140-how-do-you-find-a-resource-that-the-program-no-longer-declares)
- [141: How do you migrate a Terraform stack to Pulumi with no downtime?](#141-how-do-you-migrate-a-terraform-stack-to-pulumi-with-no-downtime)
- [142: What is a Pulumi package and how do you publish one?](#142-what-is-a-pulumi-package-and-how-do-you-publish-one)
- [143: What are the trade-offs of component resources in a big program?](#143-what-are-the-trade-offs-of-component-resources-in-a-big-program)
- [144: How do you run a Pulumi program in an air-gapped or restricted network?](#144-how-do-you-run-a-pulumi-program-in-an-air-gapped-or-restricted-network)
- [145: What does a good secrets strategy look like for a Pulumi organization?](#145-what-does-a-good-secrets-strategy-look-like-for-a-pulumi-organization)
- [146: How do you handle a provider upgrade that changes resource defaults?](#146-how-do-you-handle-a-provider-upgrade-that-changes-resource-defaults)
- [147: How do you measure the cost of a Pulumi-managed AI platform?](#147-how-do-you-measure-the-cost-of-a-pulumi-managed-ai-platform)
- [148: What is the role of a policy pack in an AI infrastructure team?](#148-what-is-the-role-of-a-policy-pack-in-an-ai-infrastructure-team)
- [149: How do you design a rollback plan for an infrastructure change made by an agent?](#149-how-do-you-design-a-rollback-plan-for-an-infrastructure-change-made-by-an-agent)
- [150: When would you choose Pulumi over Terraform or the AWS CDK for a new team?](#150-when-would-you-choose-pulumi-over-terraform-or-the-aws-cdk-for-a-new-team)

---

# Easy Questions (1-50)

## 1: What is Pulumi?

Pulumi is an infrastructure as code tool. You describe cloud resources such as buckets, databases, Kubernetes clusters and DNS records in a general purpose language, then Pulumi creates, updates and deletes them to match that description. You can use TypeScript, JavaScript, Python, Go, C#, Java and YAML.

## 2: What is infrastructure as code, and where does Pulumi fit?

Infrastructure as code means you keep the description of your infrastructure in files, so you can review it, version it and run it again. Pulumi is one of several tools in this area, next to Terraform, OpenTofu, AWS CloudFormation and the AWS CDK. Its main difference is that the program is ordinary code, so you can use loops, functions, classes and normal package managers.

## 3: Which languages can you write Pulumi programs in?

Pulumi supports TypeScript and JavaScript on Node.js, Python, Go, C# (.NET), Java and YAML. The language is set in the `runtime` field of `Pulumi.yaml`. This file uses TypeScript and JavaScript examples because the repo is about Node.js.

## 4: What is a Pulumi project?

A project is a folder that holds one Pulumi program. It has a `Pulumi.yaml` file at its root, the source code, and a `package.json` if you use Node.js. One project can have many stacks, for example `dev`, `staging` and `prod`.

## 5: What is a Pulumi stack?

A stack is one isolated instance of a project. Each stack has its own state, its own config values and its own resources. You might deploy the same project as a `dev` stack and a `prod` stack, with different sizes and domains in each.

## 6: What does Pulumi.yaml contain?

`Pulumi.yaml` holds the project metadata. The most important keys are `name`, which is the project name, and `runtime`, which is the language, such as `nodejs`. It can also hold `description` and a `backend` section that sets where state is stored.

```yaml
name: my-app
runtime: nodejs
description: Web app infrastructure
```

## 7: What does Pulumi.<stack>.yaml hold?

A file named after a stack, such as `Pulumi.dev.yaml`, holds the config values for that stack. Pulumi creates it when you run `pulumi config set` or select a stack for the first time. Secret config values are stored in it encrypted, so the file can be committed to git.

## 8: How do you create a new project from a template?

Run `pulumi new <template>` in an empty folder, for example `pulumi new aws-typescript`. Pulumi asks for a project name, a stack name and any config values the template needs, then it writes `Pulumi.yaml`, the source files and the stack file. You then run `npm install` if the template did not already do it.

## 9: What does pulumi preview do?

`pulumi preview` builds the program, compares it with the state of the selected stack, and prints the changes it would make. It does not change any real resources. Use it in code review and in CI before every deployment.

## 10: What does pulumi up do?

`pulumi up` runs the same plan as `pulumi preview`, asks you to confirm, then makes the changes and updates the state. Add `--yes` to skip the prompt in CI. Each run that changes anything is recorded in the stack's update history.

## 11: What does pulumi destroy do?

`pulumi destroy` deletes every resource that belongs to the selected stack, then updates the state so the stack has no resources. The stack itself still exists, so you can run `pulumi up` again later. Use it for temporary environments such as preview stacks.

## 12: What does pulumi refresh do?

`pulumi refresh` reads the current state of each resource from the cloud provider and updates the Pulumi state to match. It does not change any real resources. Use it when someone changed a resource outside Pulumi and you want Pulumi to know about it before the next `pulumi up`.

## 13: How do you create and select a stack?

Run `pulumi stack init dev` to create a stack named `dev`. Pulumi selects it at once. Later, `pulumi stack select prod` switches the active stack. Run `pulumi stack` to see which stack is selected.

## 14: What is a resource in Pulumi?

A resource is a cloud object that your program declares, such as an S3 bucket or an EC2 instance. You create it with the `new` keyword from a provider package. Pulumi tracks each resource in the state and manages its lifecycle.

```ts
import * as aws from "@pulumi/aws";

const bucket = new aws.s3.BucketV2("assets");
```

## 15: What is a resource's logical name and why does it matter?

The logical name is the first argument you pass to a resource constructor, here `"assets"`. Pulumi uses it to identify the resource in the state and in the diff. If you change it, Pulumi plans to delete the old resource and create a new one, unless you add an alias.

## 16: What is a physical name, and how is it different from the logical name?

The physical name is the name the cloud provider gives the resource, such as the bucket name in AWS. By default Pulumi adds a random suffix to the physical name, so two stacks do not clash. You can set the physical name yourself with the `name` argument, but then a replacement may fail because the old and new names clash.

## 17: What is an URN in Pulumi?

A URN is the unique resource name Pulumi builds from the stack, the project, the parent resources and the logical name. It looks like `urn:pulumi:dev::my-app::aws:s3/bucketV2:BucketV2::assets`. The state uses URNs to match resources between runs.

## 18: What is a provider in Pulumi?

A provider is a plugin that talks to one cloud or service API, such as AWS, Azure, Google Cloud, Kubernetes or Cloudflare. Each provider is an npm package such as `@pulumi/aws`. Its resources are the classes you create in your program.

## 19: How do you install and configure the AWS provider for a TypeScript program?

Install the package with `npm install @pulumi/aws`. Give Pulumi AWS credentials through the usual AWS environment variables, an AWS profile, or SSO. You can set the region in config with `pulumi config set aws:region us-east-1`.

## 20: What is pulumi config and how do you set a value?

`pulumi config` stores key and value pairs for the selected stack. Run `pulumi config set instanceSize t3.small` to store a value. The key is in the project's namespace by default, so the program reads it with `new pulumi.Config().get("instanceSize")`.

## 21: How do you store a secret in config?

Add the `--secret` flag, for example `pulumi config set --secret dbPassword hunter2`. Pulumi encrypts the value in the stack file and in the state. Read it in code with `config.requireSecret("dbPassword")`, which returns an Output marked as secret.

## 22: How are secrets encrypted in the state file?

Pulumi encrypts secret values with the stack's secrets provider before it writes them to the state. The default provider for Pulumi Cloud uses a managed key, and self-managed backends default to a passphrase provider unless you choose a cloud KMS key. Secret outputs stay masked in the CLI output.

## 23: How do you read config values in TypeScript?

Create a config object with `const config = new pulumi.Config();`. Use `config.get("key")` for an optional value that may return `undefined`, and `config.require("key")` when the value must exist. The matching `requireSecret` and `getSecret` methods work for secrets, and `requireObject` works for JSON-shaped values.

## 24: What are Outputs and how are they different from plain values?

An Output wraps a value that Pulumi may not know until a resource is created, such as the ID of a new server. Outputs carry dependency information, so Pulumi knows which resource must be created first. A plain string or number is known right away and does not carry that information.

## 25: How do you read an Output's value inside your code?

You cannot read it directly, because the value may not exist yet during preview. Use `.apply(value => ...)` to run code when the value is known, or pass the Output to another resource's input. The only place to read the raw value is the stack's outputs after `pulumi up`.

## 26: What does .apply do?

`.apply` takes a function and returns a new Output. The function runs with the real value once Pulumi has it, which can be during the update, not during the preview. Use it for small transformations, such as building a string from an Output.

```ts
const url = bucket.bucketRegionalDomainName.apply((d) => `https://${d}`);
```

## 27: How do you export a value from a stack?

Call `export` from the `pulumi` package at the top level of the program, for example `export const url = site.url;`. Pulumi saves the value as a stack output. Other stacks can read it with a stack reference.

## 28: How do you read stack outputs from the CLI?

Run `pulumi stack output url` to print one value. Add `--json` to get all outputs as JSON, which is useful in scripts. Secret outputs print as `[secret]` unless you add `--show-secrets`.

## 29: What is the state file and where is it stored by default?

The state is a checkpoint that lists every resource Pulumi manages for a stack, with its inputs, outputs and dependencies. By default it is stored in Pulumi Cloud. You can store it in a self-managed backend such as an S3 bucket instead.

## 30: What is Pulumi Cloud?

Pulumi Cloud is the hosted service from Pulumi. It stores state by default, shows the update history, handles access control and secrets, and adds features such as ESC, Deployments and Pulumi Agents. It has a free tier for individuals and paid plans for teams.

## 31: How do you log into a backend?

Run `pulumi login` to log into Pulumi Cloud. To use a self-managed backend, pass its URL, such as `pulumi login s3://my-state-bucket`. Run `pulumi logout` to remove the saved login.

## 32: What is a self-managed backend and how do you set one?

A self-managed backend stores the state in your own storage, such as an AWS S3 bucket, Azure Blob Storage, Google Cloud Storage, a PostgreSQL database or the local filesystem. You log into it with `pulumi login <url>`. You can also set it in `Pulumi.yaml` with the `backend` key, or with the `PULUMI_BACKEND_URL` environment variable.

## 33: What is pulumi stack ls used for?

`pulumi stack ls` lists the stacks in the current backend, along with their last update time and resource count. Add `--all` to list stacks across projects. It helps you see what is deployed before you clean up.

## 34: What is the difference between pulumi stack init and pulumi stack select?

`pulumi stack init` creates a new stack and selects it. `pulumi stack select` changes the active stack to one that already exists. Running `init` on an existing name fails, so you use `select` to switch.

## 35: How do you see what will change before applying?

Run `pulumi preview` and read the plan. Add `--diff` to show the detailed property changes, not only the summary. Use `--expect-no-changes` in CI to fail the job if the plan has any changes.

## 36: What do the symbols in the plan mean?

A plus sign means create, a minus sign means delete, a tilde means update in place, and a plus sign with a minus sign means replace. The summary at the end counts each kind of change. Pay attention to replace operations because they recreate the resource.

## 37: What are the main operations Pulumi can do to a resource?

Pulumi can create, update, delete, replace, or leave a resource alone. Create runs when the resource is new. Update changes properties in place. Replace creates a new resource and deletes the old one, and delete removes a resource that is no longer in the program.

## 38: When does Pulumi replace a resource instead of updating it?

Pulumi replaces a resource when a property that the provider marks as force-new changes, such as the availability zone of an EC2 instance or the name of an S3 bucket. The provider decides which properties force a replacement. The preview shows a replace operation before you apply the change.

## 39: How does Pulumi decide the order of creation?

Pulumi builds a dependency graph from the Outputs you pass between resources. If resource B uses an Output from resource A, A is created first. Resources with no dependency between them can be created in parallel.

## 40: What is pulumi.interpolate for?

`pulumi.interpolate` builds a string from a template that contains Outputs. It keeps the dependency information, so the string is only built once the values are known. It is the same idea as a template literal, but for Outputs.

```ts
const conn = pulumi.interpolate`postgres://${db.address}:5432/app`;
```

## 41: What is the difference between pulumi destroy and pulumi stack rm?

`pulumi destroy` deletes the cloud resources of the stack but keeps the stack and its history. `pulumi stack rm` deletes the stack record from the backend and its history. You usually run `destroy` first, then `stack rm`, because `stack rm` does not delete cloud resources and will refuse if resources are left.

## 42: What does pulumi whoami do?

`pulumi whoami` prints the user name and the backend you are logged into. Add `--verbose` to print the organization and the URL. Use it to check which account a script is using.

## 43: How do you add tags to resources?

Most AWS resources take a `tags` argument with a map of key and value pairs. You can also set default tags on the provider so every resource gets them. Tags are a good place for the team name, the cost centre and the stack name.

```ts
const bucket = new aws.s3.BucketV2("assets", {
  tags: { team: "web", stack: pulumi.getStack() },
});
```

## 44: How do you check the versions of the Pulumi CLI and the SDK?

Run `pulumi version` to print the CLI version. The SDK version is in `package.json` under `@pulumi/pulumi`, and provider versions are in the same file. Keep the CLI and the language packages reasonably up to date, because old CLIs can miss newer provider features.

## 45: How do you use the stack name in a program?

Call `pulumi.getStack()` to get the current stack name, and `pulumi.getProject()` to get the project name. Use them in names and tags so resources from different stacks do not clash. This is a common pattern for `dev` and `prod` stacks.

## 46: What is an invoke in Pulumi?

An invoke is a read-only call to the provider that returns data about an existing resource, similar to a data source in Terraform. You call functions such as `aws.getAmi` with `await` or `.then`. Invokes do not create anything, and they run during preview too.

```ts
const ami = await aws.ec2.getAmi({ mostRecent: true, owners: ["amazon"] });
```

## 47: What is the Pulumi Registry?

The Pulumi Registry is the public catalogue of provider packages, components and their docs at pulumi.com/registry. Each entry shows the resources, the argument list and examples in several languages. You use it to find the right resource name and arguments.

## 48: What does the runtime key in Pulumi.yaml do?

The `runtime` key tells the CLI which language host to start. For TypeScript and JavaScript the value is `nodejs`, and the CLI runs the program through Node.js. A `options` section under `runtime` can set whether TypeScript is compiled or run directly, and a wrong runtime value stops the program from starting.

## 49: Should you commit Pulumi state to git?

No. The state contains resource IDs and sometimes sensitive values, and git is not built for concurrent updates. Store it in Pulumi Cloud or another backend. Commit the program and the `Pulumi.<stack>.yaml` config files instead.

## 50: What does pulumi cancel do?

`pulumi cancel` removes the lock that an update left on the stack, usually after a crash or a killed process. Only run it when you are sure no other update is still running, because two updates at once can corrupt the state. Pulumi Cloud also shows the lock and lets you cancel it from the console.

# Moderate Questions (51-100)

## 51: How do you pass one resource's Output to another resource's input?

Pass the Output object itself as the input value. Pulumi waits for the source resource, then fills the input in. You do not need `.apply` for this, because the input type accepts an Output.

```ts
const sg = new aws.ec2.SecurityGroup("web", { vpcId: vpc.id });
const server = new aws.ec2.Instance("app", { vpcSecurityGroupIds: [sg.id] });
```

## 52: What do pulumi.all and pulumi.concat do?

`pulumi.all` takes an array or object of Outputs and returns one Output that holds the combined values. Use it when a function needs several Outputs at once. `pulumi.concat` joins strings and Outputs, and it is a lighter alternative to `pulumi.interpolate`.

```ts
const endpoint = pulumi
  .all([db.address, db.port])
  .apply(([host, port]) => `${host}:${port}`);
```

## 53: What does dependsOn do, and when do you need it?

`dependsOn` tells Pulumi that a resource must wait for other resources, even when there is no Output link between them. You need it when a dependency exists outside the values, for example an IAM policy attachment that must finish before a function starts. Use it sparingly, because it hides the real graph.

```ts
new aws.lambda.Function(
  "worker",
  {/* ... */},
  { dependsOn: [policyAttachment] },
);
```

## 54: What does the protect option do?

`protect: true` tells Pulumi to refuse to delete or replace the resource. A `pulumi destroy` or a plan that would remove it fails until you set `protect` back to false. Use it for databases and other stateful resources.

## 55: What does ignoreChanges do?

`ignoreChanges` lists properties that Pulumi should not diff or update, even when the cloud value or the code value changes. It is useful for values that another system owns, such as the desired capacity of an autoscaling group that a scaling policy changes. Use it only for the properties you name, never for the whole resource.

```ts
new aws.autoscaling.Group(
  "web",
  {/* ... */},
  { ignoreChanges: ["desiredCapacity"] },
);
```

## 56: What are aliases and why are they used when renaming?

Aliases tell Pulumi that a resource with a new name is the same as a resource with an old name. Without an alias, renaming a logical name or moving a resource into a component makes Pulumi delete the old resource and create a new one. Add the old URN or name to the `aliases` option, run `pulumi preview`, and check that the plan shows no changes.

## 57: What is the parent option?

`parent` sets the resource's parent in the resource tree, usually a component resource. Children inherit the parent's providers and options, and the parent appears above them in the update output. Set it when you create a resource inside a component's constructor.

```ts
new aws.s3.BucketV2("assets", {}, { parent: this });
```

## 58: How do you build a ComponentResource?

Make a class that extends `pulumi.ComponentResource`. Pass a type name in the form `package:module:Name` to `super`, and create the child resources with `{ parent: this }`. Expose the values callers need as public Output fields.

```ts
class StaticSite extends pulumi.ComponentResource {
  public readonly url: pulumi.Output<string>;
  constructor(
    name: string,
    args: { indexHtml: string },
    opts?: pulumi.ComponentResourceOptions,
  ) {
    super("acme:web:StaticSite", name, {}, opts);
    const bucket = new aws.s3.BucketV2(`${name}-bucket`, {}, { parent: this });
    this.url = bucket.bucketRegionalDomainName.apply((d) => `https://${d}`);
    this.registerOutputs({ url: this.url });
  }
}
```

## 59: Why do you call registerOutputs in a component?

`registerOutputs` sets the outputs of the component in the state and in the update output, so callers and the Pulumi console can read them. Without it the component shows no outputs. Call it at the end of the constructor with an object of Outputs.

## 60: What is the provider option, and how do explicit providers work?

The `provider` option picks the provider instance a resource uses. By default each resource uses the default provider for its package and the stack config. An explicit provider is an object you create with `new aws.Provider(...)`, which lets you set a region, a role or other settings per resource.

## 61: How do you deploy to two AWS regions in one stack?

Create two `aws.Provider` objects with different `region` values, then pass the right one in each resource's `provider` option. Both providers can use the same credentials. Keep the provider objects near the top of the program so the regions are easy to change.

```ts
const usEast = new aws.Provider("us-east", { region: "us-east-1" });
const euWest = new aws.Provider("eu-west", { region: "eu-west-1" });
new aws.s3.BucketV2("eu-assets", {}, { provider: euWest });
```

## 62: What is a StackReference and how do you use it?

A StackReference lets one stack read the outputs of another stack in the same organization. You create it with the name of the other stack, then read the output with `getOutput`. Teams use it to share a network stack, so app stacks do not repeat the VPC setup.

```ts
const network = new pulumi.StackReference("my-org/network/prod");
const vpcId = network.getOutput("vpcId");
```

## 63: How do you keep per-stack values out of the code?

Store them in `Pulumi.<stack>.yaml` with `pulumi config set`, then read them with `new pulumi.Config()`. The code stays the same for every stack, and only the config differs. Use defaults in code for values that are the same everywhere.

## 64: How do you copy config from one stack to another?

Run `pulumi config cp --dest prod` while the source stack is selected. It copies the config values, and it copies secrets as encrypted values for the new stack. Check the copied values afterwards, because some keys should differ between stacks.

## 65: When do you run pulumi refresh?

Run it when resources might have changed outside Pulumi, such as a console edit or a change from another tool, and you want the state to match reality before the next update. It shows the differences as a plan, and you accept them with `--yes`. It is also the first step in some drift checks.

## 66: How does pulumi import work?

`pulumi import` adds an existing cloud resource to the state, so Pulumi manages it from then on. You give the type, the logical name and the cloud ID, for example `pulumi import aws:s3/bucketV2:BucketV2 assets my-bucket`. Pulumi also prints the code for the resource, which you add to the program so the next preview shows no changes.

## 67: What does pulumi state delete do, and why is it risky?

`pulumi state delete <urn>` removes a resource from the state without touching the cloud resource. Pulumi then forgets the resource, so it may create a duplicate on the next update. Use it only to recover from a broken state, and back up the stack first with `pulumi stack export`.

## 68: What are pulumi stack export and pulumi stack import for?

`pulumi stack export` writes the whole state of a stack to a JSON file. `pulumi stack import` replaces the state of the selected stack with that file. Use them for backups and for moving a stack between backends, and be careful with imports because they overwrite the state.

## 69: What does the --target flag do?

`--target` limits a `preview` or `up` to one or more URNs, and Pulumi ignores the rest of the program's changes. It is useful for a quick fix, but it can leave the stack out of sync with the program. Run a full `pulumi up` soon afterwards to clear the drift.

## 70: What does --target-dependents do?

It works with `--target` and also includes the resources that depend on the targeted resources. Without it, Pulumi may skip a dependent resource that the target affects. Use it when you target a resource whose outputs other resources use.

## 71: What does preview --diff show that the normal preview does not?

The normal preview prints a summary of the changed properties. `--diff` prints the full before and after values for each changed property. The output can be long, but it helps when you need to see exactly what the provider will change.

## 72: What is a transform in Pulumi?

A transform is a function that changes a resource's arguments or options before it is created. You attach it with the `transforms` option on a resource or a component, and it runs for every child resource. Teams use transforms to add tags or a default protect setting across a whole component.

```ts
const tagAll: pulumi.ResourceTransform = (args) => {
  if (args.type.startsWith("aws:")) {
    args.props.tags = { ...args.props.tags, managedBy: "pulumi" };
  }
  return { props: args.props, opts: args.opts };
};
```

## 73: What does deleteBeforeReplace do?

Normally Pulumi creates the new resource before it deletes the old one during a replacement. `deleteBeforeReplace: true` reverses the order. Use it for resources with unique names or single-slot limits, where the new one cannot exist next to the old one.

## 74: What does replaceOnChanges do?

`replaceOnChanges` lists properties that force a replacement when they change, even if the provider would update them in place. It is useful when the provider has a bug or when a change in that property should start from a clean resource. The list is checked during preview.

## 75: What does retainOnDelete do?

`retainOnDelete: true` tells Pulumi to remove the resource from the state but keep the real resource in the cloud when the program drops it or the stack is destroyed. It is a safer alternative to `protect` when you want to stop managing a resource without deleting it.

## 76: How do you unit test a Pulumi program?

Call `pulumi.runtime.setMocks` before you import the program. The mock object answers the `newResource` and `call` requests without calling a cloud API, so you can assert on the inputs and outputs. Run the tests with a normal test runner such as Jest or Mocha.

```ts
pulumi.runtime.setMocks({
  newResource: (args) => ({ id: `${args.name}-id`, state: args.inputs }),
  call: (args) => args.inputs,
});
```

## 77: What is the Automation API?

The Automation API lets your own code run Pulumi operations, such as preview, up, refresh and destroy, without using the CLI directly. You can call it from a Node.js service, a test suite or a script. It is used to build self-service platforms and to drive Pulumi from other tools.

## 78: How do you run Pulumi in GitHub Actions?

Use the official `pulumi/actions` action, which installs the CLI and runs `preview` on a pull request and `up` on the main branch. Set `PULUMI_ACCESS_TOKEN` as a secret, and pass the cloud credentials for the provider through OIDC where you can. Keep the `up` job behind an approval step for production stacks.

## 79: What is Pulumi ESC?

ESC stands for Environments, Secrets and Configuration. It is a Pulumi Cloud service where you store values, secrets and dynamic credentials in named environments. Stacks and other tools can read those environments, so you do not repeat the same secret in every project.

## 80: How do you attach an ESC environment to a stack?

Create the environment in Pulumi Cloud or with the CLI, then run `pulumi config env add <org>/<project>/<environment>` in the stack's folder. The values from the environment appear as config for the program. Values in `Pulumi.<stack>.yaml` still override them.

## 81: How do you mark a value as a secret in an ESC environment?

Wrap it in `fn::secret`. Pulumi encrypts the value in the environment and masks it in the output of commands such as `pulumi env open`.

```yaml
values:
  openaiApiKey:
    fn::secret: sk-placeholder-value
```

## 82: What are Pulumi policy packs?

A policy pack is a set of rules that check the resources in a preview before Pulumi changes anything. The rules are written with the CrossGuard SDK in TypeScript, Python or other supported languages. They are the policy as code part of Pulumi.

## 83: What is the difference between mandatory and advisory policies?

A mandatory policy stops the update when it fails, so the resource is never created. An advisory policy prints a warning and lets the update continue. Start new rules as advisory, then make them mandatory once the team has fixed the existing resources.

## 84: How do you run a policy pack during an update?

Pass the pack to the command with `--policy-pack`, for example `pulumi preview --policy-pack ./policy`. You can also enable the pack for a whole organization in Pulumi Cloud, so every stack in it is checked. Use `--policy-pack-config` to pass settings to the pack.

## 85: How do policy packs check a resource?

A resource validation policy receives each resource in the plan with its type and its properties. It returns a violation when a rule fails, for example when an S3 bucket is not encrypted. The check runs on the planned values, so it catches problems before the resource exists.

## 86: How do secret outputs appear in logs?

Pulumi masks secret values in the CLI output and in the update history. The value is still visible if your code writes it to the console with `console.log` after `apply`, so do not log secrets. Use `pulumi.secret` to mark a value you create in code.

## 87: How do you read a JSON or object config value?

Store it as a JSON string with `pulumi config set`, then read it with `config.requireObject<T>("key")`. The method parses the JSON and returns a typed object. Use it for lists of rules, subnet maps and similar data.

## 88: How does the config namespace work for providers?

Each provider has its own config namespace, such as `aws:region` or `azure-native:location`. The program's own config uses the project name as the default namespace. Use `pulumi config set aws:region us-west-2` for provider settings, and use `new pulumi.Config("app")` to read config from another namespace.

## 89: How do you recover from a stuck lock after a crashed update?

First make sure no update is still running on another machine. Then run `pulumi cancel` for the stack, which removes the lock. If the state is also damaged, use `pulumi stack export` for a backup and then fix the state with care.

## 90: What is the difference between Pulumi and Terraform state?

Both store a record of what they manage. Terraform uses a state file with a serial and locks it in the backend, and it is usually managed with `terraform state` commands. Pulumi stores the state as a JSON checkpoint with the inputs, outputs and dependencies of each resource, and it uses the same checkpoint for Pulumi Cloud and self-managed backends.

## 91: How does Pulumi compare with the AWS CDK?

The AWS CDK generates CloudFormation templates and deploys them through CloudFormation. Pulumi runs the program directly and calls the provider APIs, so it supports many clouds and does not need CloudFormation. The CDK is AWS only, while Pulumi has providers for many clouds and services.

## 92: What is a dynamic provider?

A dynamic provider is a resource you write in the program itself. You create a class that extends `pulumi.dynamic.ResourceProvider` with `create`, `read`, `update` and `delete` methods, and Pulumi runs them when the resource changes. Use it for a small API that has no provider package yet.

## 93: What are unknown values during preview?

During preview, some Outputs have no value yet because the resource that creates them has not run. Pulumi marks them as unknown and passes the placeholder through the plan. Code that needs the real value must use `apply`, which runs only after the value exists.

## 94: How do you use stack names to avoid naming clashes?

Include `pulumi.getStack()` in the names of resources that must be unique in an account, such as a bucket name or a role name. Keep the names short, because AWS limits some names to 63 characters. Use the default random suffix for most resources, and add the stack name only when the cloud needs a fixed value.

## 95: What is Pulumi Deployments and how is it different from running pulumi up in CI?

Pulumi Deployments is a hosted service in Pulumi Cloud that runs preview and update for you, and it can watch a git branch, create review stacks for pull requests and detect drift on a schedule. Running `pulumi up` in CI is a job you write and host yourself. Deployments removes the runner setup, but CI gives you more control over the steps.

## 96: What is drift and how do you detect it in Pulumi?

Drift is a difference between the state and the real resources, usually from a console change or another tool. You detect it with `pulumi refresh --preview-only` or `pulumi preview`, which compares the cloud values with the state. Pulumi Deployments can run drift checks on a schedule and report the result.

## 97: What is pulumi convert?

`pulumi convert` translates a Terraform configuration or another supported source into a Pulumi program in your chosen language. It helps with migrations, but the output still needs review, because resource names and some defaults may change. Run a preview afterwards to confirm that the converted program plans no changes against the old state.

## 98: What is a multi-language component?

A component written in one language can be used from another. You publish the component as a package with its schema, and Pulumi generates the SDK for each language. A TypeScript team can use a component written in Python, and the other way around.

## 99: How do you start an AI agent session with Pulumi Neo from the terminal?

Neo is the infrastructure agent in Pulumi Cloud. You can start an interactive session from the terminal with `pulumi neo`, then describe the change you want in plain words. Neo works with your own Pulumi Cloud access, and you can set it to Plan Mode so it shows a plan before it acts.

## 100: How do you store an OpenAI API key for a stack that calls the model?

Store the key in an ESC environment with `fn::secret`, and attach that environment to the stack with `pulumi config env add`. The program reads the value through the stack config as a secret, so the key never appears in the code or the state in plain text. Give the key only to the stacks that need it, and rotate it in the environment when needed.

# Advanced Questions (101-150)

## 101: How does the Pulumi engine plan and apply an update?

The CLI runs your program in the language host, which registers resources and their Outputs with the engine over gRPC. The engine compares the new registrations with the stack's last checkpoint, builds a graph of steps such as create, update, replace and delete, and runs the steps in dependency order. After each step it writes a checkpoint, so a failed run can be resumed without losing track of finished work.

## 102: How does Pulumi decide that a property change needs a replacement?

The provider's `Diff` function returns whether each changed property is an update or a force-new change. Pulumi uses that answer together with `replaceOnChanges` from the program. The engine does not know the cloud API itself, so an incorrect provider diff shows up as an unexpected replace in the preview.

## 103: What does the --parallel flag control?

`--parallel` sets how many resource operations the engine runs at once. The default is a fixed number, and higher values speed up large stacks but increase API calls and the risk of rate limits. Use `--parallel 1` when you need a predictable order to debug a failure.

## 104: How does Pulumi keep the state consistent when an update fails halfway?

Each completed step is saved to the checkpoint, so the state reflects what was actually created before the failure. Resources that were being created when the process stopped may be marked as pending, and the next update checks them. This is why `pulumi cancel` and state repair are rare tasks in a healthy setup.

## 105: How does secret encryption work for secrets provider choices?

Pulumi keeps a data key for each stack and stores the secret values encrypted with it. The secrets provider controls where the data key comes from, such as a passphrase, an AWS KMS key, Azure Key Vault, Google Cloud KMS or HashiCorp Vault. Changing the provider after the first deploy needs a migration with `pulumi stack change-secrets-provider`.

## 106: Why is a self-managed S3 backend risky for concurrent updates?

S3 gives you strong read after write consistency, but it has no built-in lock that Pulumi can rely on in the same way a managed backend does. Two engineers or two pipelines can run an update at the same time and write conflicting checkpoints. Keep one pipeline per stack, use versioning on the bucket for recovery, and restrict write access.

## 107: What do you gain from Pulumi Cloud over a self-managed backend?

Pulumi Cloud adds stack locking, a full update history with logs, RBAC through teams, audit logs, ESC, Deployments and policy management in one place. A self-managed backend gives you data residency and full control over the storage, but you run the backup, the access control and the locking yourself.

## 108: How do you migrate a stack from Pulumi Cloud to an S3 backend?

Export the state with `pulumi stack export --file state.json` while logged into Pulumi Cloud, log into the S3 backend with `pulumi login s3://bucket`, and create the stack there. Import the state with `pulumi stack import --file state.json`, then run `pulumi preview` and check for zero changes. Also move the secrets provider settings, because they must match the state.

## 109: How do you design a multi-stack architecture for a large system?

Split the system by ownership and by change rate. A shared network or identity stack changes rarely and exports its IDs. Application stacks read those IDs with StackReference and change often. Keeping the boundaries stable means each stack has a small blast radius and its own preview.

## 110: What are the risks of StackReference in a large organization?

A StackReference reads the outputs of another stack without owning them, so the producer can change or remove an output and break the consumers. The outputs are also part of a public contract for the team, so treat them like an API. Use clear names, document the outputs and check the consumers before a breaking change.

## 111: How do aliases behave when you move a resource into a component?

The URN includes the parent chain, so moving a resource under a new component changes its URN. Add an alias that lists the old parent, or the old URN, to keep the resource in place. Test the change against a copy of the stack first, because a missed alias plans a delete and create of a database.

## 112: How do you refactor a large program without replacing resources?

Make one change at a time and preview after each. Use aliases for renamed and moved resources, use `pulumi state` commands only for the cases aliases cannot cover, and use the `import` path for resources that were created outside the program. The goal is a preview with zero replacements before you merge.

## 113: How do the transforms option and the policy checks interact?

Transforms change the arguments before the resource is registered, so a policy pack sees the transformed values in the preview. If a transform adds a tag, the policy sees the tag. Keep transforms small and easy to test, because a hidden change in a transform can surprise the team reading the code.

## 114: How do you write a resource validation policy with CrossGuard?

Create a policy pack with the `@pulumi/policy` package and call `validateResource` for each resource type you check. Inside the callback, read `args.props`, and call `reportViolation` when a rule fails. Set the `enforcementLevel` to `mandatory` or `advisory`, and test the pack with a sample stack in CI.

```ts
import { PolicyPack, validateResourceOfType } from "@pulumi/policy";
import * as aws from "@pulumi/aws";

new PolicyPack("secure-buckets", {
  policies: [
    {
      name: "bucket-tags",
      description: "Buckets must have an owner tag.",
      enforcementLevel: "mandatory",
      validateResource: validateResourceOfType(
        aws.s3.BucketV2,
        (bucket, args, reportViolation) => {
          if (!bucket.tags?.owner) {
            reportViolation("Buckets must have an owner tag.");
          }
        },
      ),
    },
  ],
});
```

## 115: How do you test a policy pack before you enable it for a team?

Run the pack against sample stacks that should pass and against stacks that should fail. Use the `pulumi preview --policy-pack` command in a test job for each case. Keep the test stacks in the repo, and bump the pack version when rules change so teams can pin an older version.

## 116: How does the Automation API help build a self-service platform?

The Automation API runs Pulumi operations from your own code, so a service can take a request from a user, create a stack with a given config, run `up` and return the outputs. It supports local programs and programs in a directory, and it streams events from the update. The platform team keeps control of the program, and users only set the inputs.

## 117: What is a LocalWorkspace in the Automation API?

A `LocalWorkspace` is the object that holds the project settings, the stack selection and the environment for one set of operations. You create it with an inline program or with a path to a project folder. Then you create a stack from it with `Stack.createOrSelect`, and call `up`, `preview` or `destroy` on that stack.

```ts
import { LocalWorkspace } from "@pulumi/pulumi/automation";

const stack = await LocalWorkspace.createOrSelectStack({
  stackName: "dev",
  projectName: "web",
  program: async () => ({ url: "https://example.com" }),
});
const result = await stack.up({ onOutput: console.log });
console.log(result.outputs);
```

## 118: How do you protect an agent-driven deployment with the Automation API?

Always run `preview` first, save or inspect the summary, and only call `up` when a rule or a person approves the plan. Set `expectNoChanges` for checks that should fail on drift. Give the agent a role with the minimum rights, and keep the program on a fixed commit, so the agent cannot change what gets deployed.

## 119: How do you write an integration test that deploys real resources?

Use a dedicated test stack in a sandbox account, create it with the Automation API, run `up`, check the outputs or the cloud API, and then run `destroy` and `stack rm` in a `finally` block. Run the test in CI with its own backend, and use a unique stack name for each run so parallel jobs do not clash.

## 120: How do you test a dynamic provider?

Test its `create`, `diff`, `update` and `delete` methods as plain functions with a fake API client. Then run an integration test with a real stack. Check that `diff` returns `replaces` only for the properties that really need a new resource, because a wrong `diff` is the most common source of bad plans.

## 121: What does the diff method of a dynamic provider return?

`diff` takes the old and new inputs and returns an object with `changes`, `replaces` and `deleteBeforeReplace`. If `changes` is true, Pulumi calls `update`, and if a property is in `replaces`, Pulumi replaces the resource. Returning the wrong answer causes either a silent drift or an unnecessary replacement.

## 122: How do multi-language packages get their SDKs?

A provider or component publishes a schema that describes its resources and types. The Pulumi tooling generates a language SDK from that schema, and each language gets its own package. Pulumi keeps the generated code in sync, so the TypeScript and Python versions of a component have the same arguments.

## 123: What is the Terraform bridge?

The Pulumi Terraform bridge lets you build a Pulumi provider from an existing Terraform provider. Most official Pulumi providers, such as the AWS provider, were built this way. The bridge maps the Terraform schema to Pulumi types and reuses the Terraform plugin code, so Pulumi gets the provider's coverage without rewriting it.

## 124: How does Pulumi ESC provide short-lived cloud credentials?

An ESC environment can use the `fn::open::aws-login` function with an OIDC configuration. When a stack opens the environment, Pulumi exchanges an OIDC token from Pulumi Cloud for temporary AWS credentials with the role you named. No long-lived access key is stored, so the credentials expire on their own.

## 125: How do you compose ESC environments?

An environment can import other environments and override their values, which lets you have a base environment and a `prod` environment that adds to it. The order of imports matters, because later imports override earlier ones. Keep the base environment small and owned by one team, so changes reach every consumer on purpose.

## 126: How do you keep an OpenAI or other LLM key out of the state of a stack?

Read the key from ESC or from the config store as a secret, and pass it only to the resource that needs it, such as a Lambda environment variable or a Kubernetes secret. Pulumi keeps resource inputs in the state, but it encrypts values marked as secret, so mark the key with `pulumi.secret` or `requireSecret` before it reaches the resource. Check the encrypted state with `pulumi stack export`, and rotate the key in ESC when needed.

## 127: How would you provision GPU nodes for LLM inference with Pulumi?

Create the instance or node group with a GPU instance type, such as an AWS G or P family instance, with an AMI that has the GPU drivers. Put it in a private subnet, give it an instance profile with the least rights, and add a load balancer in front of the inference server. Use the Pulumi AWS provider, set the instance type and the desired capacity from config, and use `ignoreChanges` on the capacity if an autoscaler changes it.

## 128: How do you provision access to AWS Bedrock models with Pulumi?

Create an IAM role for the application with a policy that allows `bedrock:InvokeModel` on the model ARNs you need, and attach it to the compute that calls the model. Store the region and the model IDs in config, so you can change models per stack. Do not put model access keys in the code, because the role gives temporary credentials.

## 129: How do you handle a vector database in a Pulumi stack?

Use the provider package for the vector store, such as a managed service from a cloud provider or a vendor provider, and set its size, index settings and access rules in config. Keep the API key in ESC or in the secret config. Because index settings often force a replacement, read the preview carefully before you change the embedding dimension.

## 130: What are the risks of replacing a vector index or a database that holds embeddings?

Replacing the store deletes the data, so the embeddings must be rebuilt, which can cost money and time. Use `protect` on the stateful resource, and move the data migration into a separate job. Set a `deleteBeforeReplace` only when you are sure the data is copied elsewhere.

## 131: How does Pulumi Neo fit into a team's infrastructure workflow?

Neo is an agent inside Pulumi Cloud that works with the stacks, the update history and the policies your team already has. It runs with your own access, so it cannot do more than you can, and it can be set to Plan Mode or read-only. Teams use it to explain a stack, draft a change and review a plan, while humans still approve the updates.

## 132: What does a coding agent need to use Pulumi through MCP?

The Pulumi MCP server exposes tools and prompts that let an agent read stacks, previews, docs and related data through the Model Context Protocol. You can connect to the hosted endpoint at `https://mcp.ai.pulumi.com/mcp` over HTTP, or run the local `@pulumi/mcp-server` package over stdio with the Pulumi CLI installed. The agent still needs Pulumi credentials, and you should limit them to the stacks it may touch.

## 133: How do you limit what an AI agent can change in a Pulumi account?

Use a scoped access token with a team role that covers only the projects and stacks the agent may use. Require Plan Mode or a preview before any update, and keep policy packs mandatory on production stacks. Log the agent's actions in the audit trail, and review that trail along with the update history.

## 134: What is the risk of letting an LLM write Pulumi code without review?

The model may invent a resource argument that the provider does not have, use a deprecated resource, or pick an open network rule. The preview catches some of these, but not wrong intent, such as a public bucket that the preview calls a normal update. Run the code through the test suite, the policy packs and a human review before the update.

## 135: How would you design an agent that provisions a sandbox per user?

The agent calls a fixed Automation API program with a stack name from the user ID, a template and a time to live. The program creates the resources, returns the endpoint, and a scheduled job runs `destroy` and `stack rm` after the time to live ends. Keep the program fixed so the agent only chooses values, and enforce quotas in policy packs.

## 136: How do you handle resources that must survive a stack destroy?

Use `retainOnDelete` for resources that should stay in the cloud when the stack is destroyed, and `protect` for resources that must not be deleted by an update. Store important data in a resource outside the stack, such as a backup bucket owned by another stack. Document the retained resources, because they can keep costing money after the stack is gone.

## 137: How do you use Pulumi Deployments drift remediation safely?

Turn on drift detection on a schedule for production stacks and send the result to a chat channel. Remediation runs an update, so only enable it for resources where the code is the source of truth, and use `ignoreChanges` for values that another system owns. Protect stateful resources first, so an automatic update cannot delete them.

## 138: How do review stacks work with Pulumi Deployments?

A review stack is a temporary stack that Deployments creates for a pull request. It deploys the changed program, runs the preview and the update, and removes the stack after the pull request closes or the time to live ends. It gives reviewers a real environment without a shared staging stack.

## 139: How do you handle a stack that takes too long to preview or update?

Split the stack into smaller stacks by team or by layer, reduce the number of resources with components and loops, and use `--parallel` when the cloud API allows it. Check whether the provider calls are slow or whether a large `apply` runs too often. Read the update logs, because a slow provider read often costs more than the update itself.

## 140: How do you find a resource that the program no longer declares?

Run `pulumi preview` and look for delete operations, which show resources in the state that the program no longer declares. Check the update history, because the resource may have been removed by an earlier change. Use `pulumi stack --show-urns` or the console to inspect the URN before you decide to delete it or to add it back.

## 141: How do you migrate a Terraform stack to Pulumi with no downtime?

Convert the code with `pulumi convert` or write the resources by hand, then import the existing cloud resources with `pulumi import` or with the import option on each resource. Run `pulumi preview` until it shows zero changes, then retire the Terraform state. Move one module at a time, and keep the Terraform code read-only during the switch.

## 142: What is a Pulumi package and how do you publish one?

A Pulumi package is a versioned bundle with a schema, an SDK for each language and the provider or component code. You build it with the Pulumi package tooling, then publish it to a registry, such as the npm registry for the TypeScript SDK and the public Pulumi Registry for discovery. Teams use it to share components across many stacks and projects.

## 143: What are the trade-offs of component resources in a big program?

Components group related resources and give them a clean API, so callers do not repeat the details. The cost is that each component adds a level to the URN, so renaming a component needs aliases, and a deep tree makes the update output harder to read. Keep components focused and avoid nesting more than two or three levels.

## 144: How do you run a Pulumi program in an air-gapped or restricted network?

Mirror the Pulumi CLI binary and the provider plugins into an internal artifact store, and point the CLI at a self-managed backend that lives inside the network. Pin the provider versions in `package.json` and in the lock file, so the build always uses the copies you tested. Pulumi Cloud features such as ESC and Deployments need outbound access, so they may not be available in that network.

## 145: What does a good secrets strategy look like for a Pulumi organization?

Use ESC for shared secrets and dynamic credentials, OIDC for cloud access from CI, and a cloud KMS key for each stack's secrets provider when the state is self-managed. Keep the config files free of plain secrets, rotate keys on a schedule and scope them by stack. Review access to the environments the same way you review access to the cloud accounts.

## 146: How do you handle a provider upgrade that changes resource defaults?

Read the provider release notes, then run `pulumi preview` on a copy of the production stack and check for updates or replacements. Pin the provider version in `package.json`, upgrade it on a branch, and fix the plan before merge. For resources that would change unexpectedly, use `ignoreChanges` or pin the old default in the program until the change is planned.

## 147: How do you measure the cost of a Pulumi-managed AI platform?

Tag every resource with the stack, the team and the workload, and use a transform or default tags so none are missed. Read the cloud cost report by tag, and set budgets and alerts for each GPU pool and each model endpoint. Scale the inference pools with autoscaling, and use policy packs to stop instance types that are too expensive for the stack.

## 148: What is the role of a policy pack in an AI infrastructure team?

Policy packs can require encryption on model storage, block public endpoints for inference services, cap GPU instance sizes and enforce tags for cost reporting. They run on every preview, so a team cannot skip them by running `up` directly. Mandatory rules protect production, and advisory rules help new teams adopt the standard.

## 149: How do you design a rollback plan for an infrastructure change made by an agent?

Keep the previous version of the program in git and run the old commit through `pulumi preview` to see the reverse plan. Use stack exports as a backup before a risky update, and make sure stateful resources are protected. Roll back the code and the config together, because an update that changed only one of them leaves the state and the program out of step.

## 150: When would you choose Pulumi over Terraform or the AWS CDK for a new team?

Choose Pulumi when the team wants application languages, shared libraries and unit tests for infrastructure, and it needs several clouds or Kubernetes in one program. Terraform fits teams that want a declarative language with a large module ecosystem and an existing HCL skill set. The AWS CDK fits teams that are AWS only and want the CloudFormation path. The choice also depends on the team's CI, the policy tooling and the state model they can run safely.
