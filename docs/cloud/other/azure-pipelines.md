# Azure Pipelines Interview Questions and Answers

_Last updated: December 9, 2026_

150 Azure Pipelines interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target Azure Pipelines YAML syntax as documented for Azure DevOps Services, and they mention classic release pipelines only where a candidate is likely to meet them. Examples use YAML and shell, and the sample app is a Node.js API called `orders-api`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Azure Pipelines?](#1-what-is-azure-pipelines)
- [2: How does Azure Pipelines relate to Azure DevOps?](#2-how-does-azure-pipelines-relate-to-azure-devops)
- [3: What is a YAML pipeline?](#3-what-is-a-yaml-pipeline)
- [4: What is the default file name for a YAML pipeline?](#4-what-is-the-default-file-name-for-a-yaml-pipeline)
- [5: What are the building blocks of a pipeline?](#5-what-are-the-building-blocks-of-a-pipeline)
- [6: What is a step?](#6-what-is-a-step)
- [7: What is a job?](#7-what-is-a-job)
- [8: What is a stage?](#8-what-is-a-stage)
- [9: What is an agent and what is an agent pool?](#9-what-is-an-agent-and-what-is-an-agent-pool)
- [10: What is a Microsoft-hosted agent?](#10-what-is-a-microsoft-hosted-agent)
- [11: What is a self-hosted agent?](#11-what-is-a-self-hosted-agent)
- [12: How do you choose the agent for a pipeline?](#12-how-do-you-choose-the-agent-for-a-pipeline)
- [13: What does the trigger keyword do?](#13-what-does-the-trigger-keyword-do)
- [14: How do you turn off automatic runs?](#14-how-do-you-turn-off-automatic-runs)
- [15: What is the pr keyword?](#15-what-is-the-pr-keyword)
- [16: How do you run a pipeline on a schedule?](#16-how-do-you-run-a-pipeline-on-a-schedule)
- [17: What is the difference between script, bash and pwsh steps?](#17-what-is-the-difference-between-script-bash-and-pwsh-steps)
- [18: How do you run a task in a step?](#18-how-do-you-run-a-task-in-a-step)
- [19: What does the checkout step do?](#19-what-does-the-checkout-step-do)
- [20: How do you install and test a Node.js API in a pipeline?](#20-how-do-you-install-and-test-a-nodejs-api-in-a-pipeline)
- [21: Why use npm ci instead of npm install in a pipeline?](#21-why-use-npm-ci-instead-of-npm-install-in-a-pipeline)
- [22: How do you define a variable?](#22-how-do-you-define-a-variable)
- [23: What is macro syntax?](#23-what-is-macro-syntax)
- [24: What are predefined variables?](#24-what-are-predefined-variables)
- [25: What is Build.ArtifactStagingDirectory?](#25-what-is-buildartifactstagingdirectory)
- [26: What is the difference between variables and parameters?](#26-what-is-the-difference-between-variables-and-parameters)
- [27: How do you declare a runtime parameter?](#27-how-do-you-declare-a-runtime-parameter)
- [28: What is a variable group?](#28-what-is-a-variable-group)
- [29: What is a secret variable?](#29-what-is-a-secret-variable)
- [30: What does dependsOn do?](#30-what-does-dependson-do)
- [31: What is a condition?](#31-what-is-a-condition)
- [32: What is displayName for?](#32-what-is-displayname-for)
- [33: What is a pipeline run?](#33-what-is-a-pipeline-run)
- [34: How do you publish build output?](#34-how-do-you-publish-build-output)
- [35: How do you use an artifact in a later job?](#35-how-do-you-use-an-artifact-in-a-later-job)
- [36: What is the default condition for a step?](#36-what-is-the-default-condition-for-a-step)
- [37: How do you run one job for several Node.js versions?](#37-how-do-you-run-one-job-for-several-nodejs-versions)
- [38: What is an environment in Azure Pipelines?](#38-what-is-an-environment-in-azure-pipelines)
- [39: What is a deployment job?](#39-what-is-a-deployment-job)
- [40: How is a deployment job different from a regular job?](#40-how-is-a-deployment-job-different-from-a-regular-job)
- [41: What is a service connection?](#41-what-is-a-service-connection)
- [42: How does a script pass a value to a later step?](#42-how-does-a-script-pass-a-value-to-a-later-step)
- [43: How do you find out why a run failed?](#43-how-do-you-find-out-why-a-run-failed)
- [44: How do you run a pipeline by hand with variables?](#44-how-do-you-run-a-pipeline-by-hand-with-variables)
- [45: What is timeoutInMinutes?](#45-what-is-timeoutinminutes)
- [46: How do you publish test results?](#46-how-do-you-publish-test-results)
- [47: How do you cache npm packages?](#47-how-do-you-cache-npm-packages)
- [48: What is Pipeline.Workspace?](#48-what-is-pipelineworkspace)
- [49: How do you check a YAML pipeline before running it?](#49-how-do-you-check-a-yaml-pipeline-before-running-it)
- [50: What does the name property on a pipeline do?](#50-what-does-the-name-property-on-a-pipeline-do)

### Moderate Questions (51-100)

- [51: How do branch filters work in CI triggers?](#51-how-do-branch-filters-work-in-ci-triggers)
- [52: How do path filters work?](#52-how-do-path-filters-work)
- [53: What does batch do in a CI trigger?](#53-what-does-batch-do-in-a-ci-trigger)
- [54: How do pull request triggers handle drafts and target branches?](#54-how-do-pull-request-triggers-handle-drafts-and-target-branches)
- [55: How do you combine a schedule with a branch and a change check?](#55-how-do-you-combine-a-schedule-with-a-branch-and-a-change-check)
- [56: How do template expressions differ from runtime expressions?](#56-how-do-template-expressions-differ-from-runtime-expressions)
- [57: When do you use macro syntax instead of other variable syntax?](#57-when-do-you-use-macro-syntax-instead-of-other-variable-syntax)
- [58: How do you run a step only on the main branch?](#58-how-do-you-run-a-step-only-on-the-main-branch)
- [59: How do you use a variable group in YAML?](#59-how-do-you-use-a-variable-group-in-yaml)
- [60: How do you use Azure Key Vault secrets in a pipeline?](#60-how-do-you-use-azure-key-vault-secrets-in-a-pipeline)
- [61: How do you pass a secret to a script safely?](#61-how-do-you-pass-a-secret-to-a-script-safely)
- [62: How do you pass an output variable between steps in the same job?](#62-how-do-you-pass-an-output-variable-between-steps-in-the-same-job)
- [63: How do you pass a value from one job to another?](#63-how-do-you-pass-a-value-from-one-job-to-another)
- [64: How do you pass a value from one stage to another?](#64-how-do-you-pass-a-value-from-one-stage-to-another)
- [65: Which variable wins when the same name is set in several places?](#65-which-variable-wins-when-the-same-name-is-set-in-several-places)
- [66: How do you reuse a set of steps across pipelines?](#66-how-do-you-reuse-a-set-of-steps-across-pipelines)
- [67: How do you pass parameters into a template?](#67-how-do-you-pass-parameters-into-a-template)
- [68: What is an extends template?](#68-what-is-an-extends-template)
- [69: How do you use a template from another repository?](#69-how-do-you-use-a-template-from-another-repository)
- [70: How do you pin a template to a version?](#70-how-do-you-pin-a-template-to-a-version)
- [71: How do you use a matrix in a real Node.js pipeline?](#71-how-do-you-use-a-matrix-in-a-real-nodejs-pipeline)
- [72: How do you split a test suite across parallel jobs?](#72-how-do-you-split-a-test-suite-across-parallel-jobs)
- [73: How does the Cache task choose what to restore?](#73-how-does-the-cache-task-choose-what-to-restore)
- [74: How do you write a cache key that changes when the lock file changes?](#74-how-do-you-write-a-cache-key-that-changes-when-the-lock-file-changes)
- [75: How do you build and push a Docker image for orders-api?](#75-how-do-you-build-and-push-a-docker-image-for-orders-api)
- [76: How do you deploy orders-api to Azure App Service?](#76-how-do-you-deploy-orders-api-to-azure-app-service)
- [77: When do you use the AzureCLI task?](#77-when-do-you-use-the-azurecli-task)
- [78: How do approvals and checks work on an environment?](#78-how-do-approvals-and-checks-work-on-an-environment)
- [79: How do you write a deployment with lifecycle hooks?](#79-how-do-you-write-a-deployment-with-lifecycle-hooks)
- [80: What are the rolling and canary strategies?](#80-what-are-the-rolling-and-canary-strategies)
- [81: How do you trace a production problem back to a deployment?](#81-how-do-you-trace-a-production-problem-back-to-a-deployment)
- [82: How do you run a job inside a container?](#82-how-do-you-run-a-job-inside-a-container)
- [83: How do you run a database for integration tests?](#83-how-do-you-run-a-database-for-integration-tests)
- [84: How do you send a job to a specific self-hosted agent?](#84-how-do-you-send-a-job-to-a-specific-self-hosted-agent)
- [85: How do you start a pipeline after another pipeline finishes?](#85-how-do-you-start-a-pipeline-after-another-pipeline-finishes)
- [86: How do you filter pipeline completion triggers?](#86-how-do-you-filter-pipeline-completion-triggers)
- [87: How do you check out more than one repository?](#87-how-do-you-check-out-more-than-one-repository)
- [88: Which checkout options matter for speed and safety?](#88-which-checkout-options-matter-for-speed-and-safety)
- [89: How do you keep a step from failing the whole job?](#89-how-do-you-keep-a-step-from-failing-the-whole-job)
- [90: How do you retry a flaky command?](#90-how-do-you-retry-a-flaky-command)
- [91: How do you set timeouts for jobs and steps?](#91-how-do-you-set-timeouts-for-jobs-and-steps)
- [92: How do you publish code coverage?](#92-how-do-you-publish-code-coverage)
- [93: How do you use lint and tests as gates before a deploy?](#93-how-do-you-use-lint-and-tests-as-gates-before-a-deploy)
- [94: Why can't a step read a variable it just set?](#94-why-cant-a-step-read-a-variable-it-just-set)
- [95: How do you turn on debug logging for a pipeline?](#95-how-do-you-turn-on-debug-logging-for-a-pipeline)
- [96: How do you list and manage variable groups from the command line?](#96-how-do-you-list-and-manage-variable-groups-from-the-command-line)
- [97: How do you run a step only for pull request builds?](#97-how-do-you-run-a-step-only-for-pull-request-builds)
- [98: What does workspace clean do on a self-hosted agent?](#98-what-does-workspace-clean-do-on-a-self-hosted-agent)
- [99: How do you target a virtual machine in a deployment job?](#99-how-do-you-target-a-virtual-machine-in-a-deployment-job)
- [100: How do you keep one pipeline file for many Node.js services?](#100-how-do-you-keep-one-pipeline-file-for-many-nodejs-services)

### Advanced Questions (101-150)

- [101: How does Azure Pipelines turn a YAML file into a run?](#101-how-does-azure-pipelines-turn-a-yaml-file-into-a-run)
- [102: What limits apply to templates?](#102-what-limits-apply-to-templates)
- [103: How do parallel jobs affect run concurrency?](#103-how-do-parallel-jobs-affect-run-concurrency)
- [104: How do you protect secrets when a pull request comes from a fork?](#104-how-do-you-protect-secrets-when-a-pull-request-comes-from-a-fork)
- [105: How good is secret masking in logs?](#105-how-good-is-secret-masking-in-logs)
- [106: What is System.AccessToken and what can it do?](#106-what-is-systemaccesstoken-and-what-can-it-do)
- [107: How do you protect a production environment?](#107-how-do-you-protect-a-production-environment)
- [108: How does a branch control check work?](#108-how-does-a-branch-control-check-work)
- [109: What does a required template check do?](#109-what-does-a-required-template-check-do)
- [110: What are pipeline decorators?](#110-what-are-pipeline-decorators)
- [111: How do you write a custom task?](#111-how-do-you-write-a-custom-task)
- [112: What is a workload identity federation service connection?](#112-what-is-a-workload-identity-federation-service-connection)
- [113: What is a server job?](#113-what-is-a-server-job)
- [114: How do you keep builds reproducible on Node.js?](#114-how-do-you-keep-builds-reproducible-on-nodejs)
- [115: How do you deal with flaky tests in a pipeline?](#115-how-do-you-deal-with-flaky-tests-in-a-pipeline)
- [116: How do you design a monorepo pipeline?](#116-how-do-you-design-a-monorepo-pipeline)
- [117: How do you make a slow pipeline faster?](#117-how-do-you-make-a-slow-pipeline-faster)
- [118: How do you choose between hosted and self-hosted agents?](#118-how-do-you-choose-between-hosted-and-self-hosted-agents)
- [119: What security risks do self-hosted agents carry?](#119-what-security-risks-do-self-hosted-agents-carry)
- [120: How do Azure Virtual Machine Scale Set agent pools help?](#120-how-do-azure-virtual-machine-scale-set-agent-pools-help)
- [121: Why should you pin container images in a container job?](#121-why-should-you-pin-container-images-in-a-container-job)
- [122: What does build once, deploy many mean in a pipeline?](#122-what-does-build-once-deploy-many-mean-in-a-pipeline)
- [123: How do you roll back a failed deployment?](#123-how-do-you-roll-back-a-failed-deployment)
- [124: How do you run a canary release on Kubernetes?](#124-how-do-you-run-a-canary-release-on-kubernetes)
- [125: How do you run database migrations during a deployment?](#125-how-do-you-run-database-migrations-during-a-deployment)
- [126: How do you choose between runOnce and canary for orders-api?](#126-how-do-you-choose-between-runonce-and-canary-for-orders-api)
- [127: How do you rotate a secret that a pipeline uses without downtime?](#127-how-do-you-rotate-a-secret-that-a-pipeline-uses-without-downtime)
- [128: How do you publish a Node.js package to an Azure Artifacts feed from a pipeline?](#128-how-do-you-publish-a-nodejs-package-to-an-azure-artifacts-feed-from-a-pipeline)
- [129: How do you set a version for a package built in CI?](#129-how-do-you-set-a-version-for-a-package-built-in-ci)
- [130: How do you roll out a change to shared templates across many repos?](#130-how-do-you-roll-out-a-change-to-shared-templates-across-many-repos)
- [131: How do you block a deploy until an external system reports healthy?](#131-how-do-you-block-a-deploy-until-an-external-system-reports-healthy)
- [132: Why does a job wait forever with the message waiting for an agent?](#132-why-does-a-job-wait-forever-with-the-message-waiting-for-an-agent)
- [133: How do you query pipeline runs in bulk?](#133-how-do-you-query-pipeline-runs-in-bulk)
- [134: How do you audit changes to a pipeline?](#134-how-do-you-audit-changes-to-a-pipeline)
- [135: How do you handle Node.js dependency updates safely in a pipeline?](#135-how-do-you-handle-nodejs-dependency-updates-safely-in-a-pipeline)
- [136: How do you give a pipeline least-privilege access to Azure?](#136-how-do-you-give-a-pipeline-least-privilege-access-to-azure)
- [137: What does rerun failed jobs do, and when should you use it?](#137-what-does-rerun-failed-jobs-do-and-when-should-you-use-it)
- [138: How do you handle approvals that wait for days?](#138-how-do-you-handle-approvals-that-wait-for-days)
- [139: What is the difference between a repository resource and a pipeline resource?](#139-what-is-the-difference-between-a-repository-resource-and-a-pipeline-resource)
- [140: What commit does a pull request build check out?](#140-what-commit-does-a-pull-request-build-check-out)
- [141: Which commit runs when one pipeline triggers another in the same repo?](#141-which-commit-runs-when-one-pipeline-triggers-another-in-the-same-repo)
- [142: How do you stop a hosted image update from breaking your build?](#142-how-do-you-stop-a-hosted-image-update-from-breaking-your-build)
- [143: How do you give orders-api its secrets in each environment?](#143-how-do-you-give-orders-api-its-secrets-in-each-environment)
- [144: When should you avoid a deployment job?](#144-when-should-you-avoid-a-deployment-job)
- [145: How do you stop two deployments from running at the same time to one environment?](#145-how-do-you-stop-two-deployments-from-running-at-the-same-time-to-one-environment)
- [146: How do you share one extends template across many teams?](#146-how-do-you-share-one-extends-template-across-many-teams)
- [147: How do you move classic release pipelines to YAML?](#147-how-do-you-move-classic-release-pipelines-to-yaml)
- [148: How do you catch YAML schema mistakes before a commit?](#148-how-do-you-catch-yaml-schema-mistakes-before-a-commit)
- [149: How do you decide when a release is bad after traffic has moved?](#149-how-do-you-decide-when-a-release-is-bad-after-traffic-has-moved)
- [150: How would you design a pipeline that takes orders-api from commit to production?](#150-how-would-you-design-a-pipeline-that-takes-orders-api-from-commit-to-production)

---

# Easy Questions (1-50)

## 1: What is Azure Pipelines?

Azure Pipelines is the build and deployment service in Azure DevOps. It runs a series of jobs that build code, run tests and deploy applications. The source code can live in Azure Repos, GitHub, GitHub Enterprise, Bitbucket Cloud or another Git host.

## 2: How does Azure Pipelines relate to Azure DevOps?

Azure DevOps is a suite of services: Boards for work tracking, Repos for Git, Pipelines for CI/CD, Test Plans for manual testing and Artifacts for package feeds. Azure DevOps Services is the cloud version, and Azure DevOps Server is the version you install yourself. Pipelines is one part of that suite, and it can use the other parts, such as work items and feeds.

## 3: What is a YAML pipeline?

A YAML pipeline is a pipeline defined in a text file that sits in the same repository as the code. Because the file is versioned with the code, changes to the pipeline go through the same pull requests and reviews as the app. The older classic pipelines are built in the web editor and are not stored in the repo.

## 4: What is the default file name for a YAML pipeline?

The default name is `azure-pipelines.yml` at the root of the repository. When you create a pipeline, you can choose a different file name or folder path.

## 5: What are the building blocks of a pipeline?

A pipeline contains stages, a stage contains jobs, and a job contains steps. A stage groups related jobs, such as a build stage and a test stage. A small pipeline can skip stages and put jobs or steps at the root of the file, and Azure Pipelines treats that as one implicit stage and job.

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Hello from orders-api"
    displayName: Say hello
```

## 6: What is a step?

A step is the smallest unit of work in a job. A step either runs a script (`script`, `bash`, `pwsh` or `powershell`) or runs a task (`task`). Steps in the same job run in order on the same agent and share one workspace folder.

## 7: What is a job?

A job is a group of steps that runs on one agent. Each job starts with a clean workspace, so files from one job are not visible in another job unless you publish them as artifacts and download them again. Jobs in the same stage run in parallel unless you set `dependsOn`.

## 8: What is a stage?

A stage is a named group of jobs, often used for a phase such as Build, Test or Deploy to Staging. Stages run one after another by default. You can change the order with `dependsOn` or run stages side by side by removing the dependency.

## 9: What is an agent and what is an agent pool?

An agent is the machine or container that runs a job. Agents are grouped into pools. Azure Pipelines includes a hosted pool that Microsoft manages, and you can create your own pools for self-hosted agents.

## 10: What is a Microsoft-hosted agent?

A Microsoft-hosted agent is a fresh virtual machine that Microsoft provides for each job. The job runs on an image such as `ubuntu-latest`, `windows-latest` or `macos-latest`, and the VM is discarded after the job ends. Because each job starts clean, you should install the tools you need in the pipeline itself, for example with the `NodeTool@0` task.

## 11: What is a self-hosted agent?

A self-hosted agent is a machine you register with Azure Pipelines. You use one when a job needs private network access, special hardware, a large cache or software that the hosted images do not have. You are responsible for patching the machine and keeping the agent software up to date.

## 12: How do you choose the agent for a pipeline?

Use the `pool` keyword. For a hosted image, set `vmImage`. For a self-hosted pool, set `name` to the pool name.

```yaml
pool:
  vmImage: ubuntu-latest
```

```yaml
pool:
  name: orders-private-pool
```

## 13: What does the trigger keyword do?

The `trigger` keyword sets which pushes start a pipeline run. A list of branch names, such as `- main`, limits runs to those branches. If you leave out `trigger`, Azure Pipelines runs the pipeline for pushes to every branch, so most teams set it explicitly.

## 14: How do you turn off automatic runs?

Use `trigger: none` to stop CI runs on pushes and `pr: none` to stop pull request runs. Manual runs and scheduled runs still work. Set both keywords when a pipeline should only run by hand.

## 15: What is the pr keyword?

The `pr` keyword sets which pull requests start a run, based on the target branch. It works for GitHub repositories. For Azure Repos Git, pull request validation is set up with a branch policy that builds the pipeline, because the YAML `pr` keyword does not apply there.

## 16: How do you run a pipeline on a schedule?

Add a `schedules` block with a cron expression. Cron times are in UTC. The `always` flag makes the scheduled run start even when nothing changed since the last run.

```yaml
schedules:
  - cron: "0 3 * * *"
    displayName: Nightly build
    branches:
      include:
        - main
    always: true
```

## 17: What is the difference between script, bash and pwsh steps?

A `script` step runs `cmd.exe` on Windows and Bash on Linux and macOS. A `bash` step always runs Bash, and a `pwsh` step runs PowerShell Core on any platform. The `powershell` step runs Windows PowerShell and is mostly used for older Windows scripts.

## 18: How do you run a task in a step?

Use the `task` keyword with the task name and version, followed by an `inputs` block. Tasks are reusable building blocks such as `NodeTool@0` or `Npm@1`.

```yaml
steps:
  - task: NodeTool@0
    displayName: Install Node.js
    inputs:
      versionSpec: "22.x"
```

## 19: What does the checkout step do?

The `checkout` step downloads the repository onto the agent. In a regular job, `checkout: self` is added by default. Deployment jobs do not check out the code by default, so you must add `checkout: self` to them when a deploy step needs the repo files.

## 20: How do you install and test a Node.js API in a pipeline?

Install the Node.js version with `NodeTool@0`, install dependencies with `npm ci`, and then run the test script. Each step has a clear display name, which makes the run log easier to read.

```yaml
steps:
  - task: NodeTool@0
    displayName: Install Node.js
    inputs:
      versionSpec: "22.x"

  - script: npm ci
    displayName: Install dependencies

  - script: npm test
    displayName: Run tests
```

## 21: Why use npm ci instead of npm install in a pipeline?

`npm ci` installs the exact versions from `package-lock.json`. It deletes an existing `node_modules` folder first, and it fails if the lock file does not match `package.json`. That makes builds repeatable, which is what a pipeline needs.

## 22: How do you define a variable?

Add a `variables` block at the root of the pipeline, in a stage or in a job. Each entry is a `name` and a `value`. A variable set in a narrower scope overrides one with the same name in a wider scope.

```yaml
variables:
  nodeEnv: production
  imageTag: $(Build.BuildId)
```

## 23: What is macro syntax?

Macro syntax is `$(variableName)`. Azure Pipelines replaces it with the variable value just before each task runs. If no variable has that name, the text is left as written, so `$(missing)` stays as the literal text in the log.

## 24: What are predefined variables?

Predefined variables are values that Azure Pipelines sets for you. Examples are `Build.BuildId`, `Build.SourcesDirectory`, `Build.SourceBranch`, `Build.SourceBranchName`, `Build.Reason` and `Agent.OS`. Scripts can also read them as environment variables with uppercase names and underscores, so `Build.BuildId` becomes `BUILD_BUILDID`.

## 25: What is Build.ArtifactStagingDirectory?

It is a folder on the agent where you collect the files to publish. A typical job copies its output there, then publishes that folder as an artifact. Other jobs and pipelines can download the artifact later.

## 26: What is the difference between variables and parameters?

Variables are strings that can change during a run. Parameters are typed values that you pass in when you queue a run or pass into a template, and Azure Pipelines reads them before the run starts. Use a parameter when you need a list, a boolean or a choice from a fixed set.

## 27: How do you declare a runtime parameter?

Add a `parameters` block at the top of the file. Each parameter has a `name`, a `type` and a `default`. Pipeline users can change the values when they queue a run.

```yaml
parameters:
  - name: deployToProd
    type: boolean
    default: false

  - name: nodeVersion
    type: string
    default: "22.x"
```

## 28: What is a variable group?

A variable group is a set of variables stored in the Pipelines Library in Azure DevOps. It is shared by several pipelines, and you can give it its own permissions. A pipeline uses it with `- group: groupName` in the `variables` block.

## 29: What is a secret variable?

A secret variable is a value whose contents are hidden in the logs and encrypted at rest. You create it in the pipeline settings or in a variable group, and you mark the value as secret. Secret values are not added to the environment automatically, so scripts have to map them explicitly.

## 30: What does dependsOn do?

`dependsOn` lists the stages or jobs that must finish before the current one starts. Without it, stages run in order and jobs in a stage run in parallel. Set `dependsOn: []` on a job to make it start right away.

## 31: What is a condition?

A `condition` decides whether a stage, job or step runs. The default is `succeeded()`, which means the item runs only when everything before it succeeded. Other functions include `failed()`, `always()`, `canceled()` and `succeededOrFailed()`.

```yaml
- script: echo "Cleaning up"
  condition: always()
  displayName: Clean up
```

## 32: What is displayName for?

`displayName` is the label that shows in the run log and the pipeline UI. Without it, the log shows the raw script text or the task name. Clear display names make failed runs much easier to read.

## 33: What is a pipeline run?

A run is one execution of a pipeline. It starts from a trigger, a schedule, a manual queue or another pipeline. Each run has its own logs, artifacts and build ID, and the run is the unit you retry, cancel or inspect.

## 34: How do you publish build output?

Use the `publish` keyword, or the `PublishPipelineArtifact@1` task. Both upload a folder as a named artifact that later jobs or pipelines can use.

```yaml
- publish: $(Build.ArtifactStagingDirectory)
  artifact: orders-api
```

## 35: How do you use an artifact in a later job?

Use the `download` keyword in the later job. It downloads the artifact into `$(Pipeline.Workspace)`, in a folder named after the artifact.

```yaml
- download: current
  artifact: orders-api
```

## 36: What is the default condition for a step?

The default condition is `succeeded()`. A step after a failed step is skipped, unless you add a condition such as `always()` or `failed()`. This is why cleanup and notification steps often need an explicit condition.

## 37: How do you run one job for several Node.js versions?

Use a `strategy` with a `matrix`. Azure Pipelines creates one job for each entry, and each job reads its matrix values as variables.

```yaml
jobs:
  - job: test
    strategy:
      matrix:
        node20:
          nodeVersion: "20.x"
        node22:
          nodeVersion: "22.x"
    steps:
      - task: NodeTool@0
        inputs:
          versionSpec: $(nodeVersion)
      - script: npm ci && npm test
```

## 38: What is an environment in Azure Pipelines?

An environment is a named deployment target, such as `orders-dev`, `orders-staging` or `orders-prod`. It records deployment history and can hold approvals and checks. You reference it from a deployment job.

## 39: What is a deployment job?

A deployment job is a special job type that deploys to an environment. It runs its steps in lifecycle hooks, and it records each deployment against the environment. Use it for any step that changes a live system, rather than a regular job.

## 40: How is a deployment job different from a regular job?

A deployment job is linked to an environment, so the deployment history is tracked. It supports deployment strategies such as `runOnce`, `rolling` and `canary`. It also does not check out the repo by default, and it automatically downloads pipeline artifacts in its deploy hook.

## 41: What is a service connection?

A service connection is a saved credential that a pipeline uses to reach an external system, such as an Azure subscription, a container registry or a Kubernetes cluster. Tasks refer to it by name, so the secret is never written into the YAML. Create it in Project settings under Service connections.

## 42: How does a script pass a value to a later step?

The script prints a logging command, `##vso[task.setvariable variable=name]value`. Later steps in the same job can then read the value as `$(name)`. The current step cannot read it, because the variable is set after the step starts.

```yaml
- bash: echo "##vso[task.setvariable variable=buildLabel]orders-$(Build.BuildId)"
  displayName: Set build label

- bash: echo "Label is $(buildLabel)"
  displayName: Read build label
```

## 43: How do you find out why a run failed?

Open the run from the Pipelines page, then select the failed job and its failed step. The log shows the step output and any error lines. If the failure is in a task, the log also shows the task inputs that were used.

## 44: How do you run a pipeline by hand with variables?

Select Run pipeline in the UI and fill in the parameters and variables. From the command line, use the Azure CLI with the Azure DevOps extension, for example `az pipelines run --name orders-api-ci --branch main --variables nodeEnv=staging`.

## 45: What is timeoutInMinutes?

`timeoutInMinutes` sets how long a job may run before Azure Pipelines cancels it. It stops a hung test or a stuck install from holding an agent for hours. Set it on each job that can hang, with a value that fits its normal run time.

```yaml
jobs:
  - job: test
    timeoutInMinutes: 15
    steps:
      - script: npm test
```

## 46: How do you publish test results?

Write the results as a JUnit or NUnit file, then use `PublishTestResults@2`. The test results appear in the run summary, with failed tests listed by name. Use `condition: succeededOrFailed()` so the results are published even when tests fail.

```yaml
- task: PublishTestResults@2
  condition: succeededOrFailed()
  inputs:
    testResultsFormat: JUnit
    testResultsFiles: "reports/junit.xml"
```

## 47: How do you cache npm packages?

Use the `Cache@2` task with a key based on the lock file. A cache hit restores the folder, so `npm ci` runs faster on the next run.

```yaml
variables:
  npm_config_cache: $(Pipeline.Workspace)/.npm

steps:
  - task: Cache@2
    inputs:
      key: 'npm | "$(Agent.OS)" | package-lock.json'
      path: $(npm_config_cache)
      restoreKeys: |
        npm | "$(Agent.OS)"
    displayName: Cache npm packages
```

## 48: What is Pipeline.Workspace?

`Pipeline.Workspace` is the root folder for the current run on the agent. Artifacts downloaded with `download` land under it, and the cache task stores its data there. Each run uses a separate folder, and self-hosted agents may reuse the folder between runs unless you clean it.

## 49: How do you check a YAML pipeline before running it?

The pipeline editor in the Azure DevOps web UI validates the file when you save it, and it shows schema errors with line numbers. The Azure Pipelines extension for Visual Studio Code adds completion and validation while you type. Both catch syntax mistakes before a run starts, but they do not check whether a task input value is correct.

## 50: What does the name property on a pipeline do?

The root `name` property sets the run number format. A common format adds the date and a revision counter, which makes each build number unique and readable.

```yaml
name: $(Date:yyyyMMdd)$(Rev:.r)
```

# Moderate Questions (51-100)

## 51: How do branch filters work in CI triggers?

Under `trigger`, `branches` takes an `include` list and an `exclude` list. Patterns can use wildcards, so `releases/*` matches every release branch. The `exclude` list wins over `include`, which lets you run on `main` and `releases/*` but skip `releases/old*`.

```yaml
trigger:
  branches:
    include:
      - main
      - releases/*
    exclude:
      - releases/old*
```

## 52: How do path filters work?

Path filters limit a run to pushes that change files under certain folders. They sit next to the branch filters, and a run starts only when a changed file matches an `include` path. Use `exclude` to ignore changes to docs or other folders that do not affect the build.

```yaml
trigger:
  branches:
    include:
      - main
  paths:
    include:
      - services/orders-api/*
    exclude:
      - services/orders-api/docs/*
```

## 53: What does batch do in a CI trigger?

Setting `batch: true` tells Azure Pipelines to wait for the current run to finish before it starts another one. Pushes that arrive during that time are grouped into the next run. This saves capacity on busy branches, but each run then covers several commits.

```yaml
trigger:
  batch: true
  branches:
    include:
      - main
```

## 54: How do pull request triggers handle drafts and target branches?

For GitHub, the `pr` keyword lists the target branches that should start a run, and `pr: none` turns the feature off. For Azure Repos, you set build validation in the branch policy instead, and you can require the build to pass before a merge.

## 55: How do you combine a schedule with a branch and a change check?

Scheduled runs use `always: true` to run even with no new commits. Leave it out so the run skips when nothing changed since the last successful scheduled run. Add `branches` to the schedule so the nightly job only runs on the branch you choose.

## 56: How do template expressions differ from runtime expressions?

Template expressions use `${{ }}` and are resolved while the pipeline is being compiled, before any job starts. Runtime expressions use `$[ ]` and are resolved when the run reaches that point. Template expressions can build YAML structure, such as adding a step, while runtime expressions set variable values and work with conditions.

```yaml
steps:
  - ${{ if eq(parameters.runSmoke, true) }}:
      - script: npm run smoke
```

## 57: When do you use macro syntax instead of other variable syntax?

Use macro syntax, `$(var)`, for task inputs and script text, because Azure Pipelines fills it in just before each task runs. Use a runtime expression, `$[ variables.var ]`, when the value feeds a condition or a variable assignment. Template expressions are for compile-time decisions, such as which steps to include.

## 58: How do you run a step only on the main branch?

Compare the predefined `Build.SourceBranch` variable inside a runtime expression, or use the `condition` key with an `eq` check. The branch name is the full ref, so the value is `refs/heads/main`.

```yaml
- script: echo "Deploying from main"
  condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')
```

## 59: How do you use a variable group in YAML?

List the group under `variables` with `- group:`. The group name must match the name in the Pipelines Library, and the pipeline needs permission to use it. Variables from the group can be used with macro syntax like any other variable.

```yaml
variables:
  - group: orders-api-dev
  - name: nodeEnv
    value: development
```

## 60: How do you use Azure Key Vault secrets in a pipeline?

Create a variable group and turn on the option to link it to an Azure Key Vault. Pick the vault and the secrets you want, then reference the group like any other. The pipeline reads the secret values at run time, so the values never live in the YAML or the repo.

## 61: How do you pass a secret to a script safely?

Map the secret to an environment variable with the `env` key on the step. Secret variables are not exported to the environment by default, so the script cannot read them by name. Never echo the value or pass it on the command line.

```yaml
- script: node scripts/publish.js
  displayName: Publish package
  env:
    NPM_TOKEN: $(npmToken)
```

## 62: How do you pass an output variable between steps in the same job?

Set the variable with `isOutput=true` and give the step a `name`. Later steps in the same job read it with the step name in front, such as `$(setVersion.appVersion)`. Without `isOutput`, later steps read the plain name, such as `$(appVersion)`.

```yaml
steps:
  - bash: echo "##vso[task.setvariable variable=appVersion;isOutput=true]1.4.2"
    name: setVersion

  - bash: echo "Version is $(setVersion.appVersion)"
```

## 63: How do you pass a value from one job to another?

Set the output variable in the first job with `isOutput=true`. In the second job, add `dependsOn` for the first job and map the value with `dependencies`. The mapping is a runtime expression that uses the job name, the step name and the variable name.

```yaml
jobs:
  - job: build
    steps:
      - bash: echo "##vso[task.setvariable variable=imageTag;isOutput=true]orders-api:$(Build.BuildId)"
        name: tagImage

  - job: deploy
    dependsOn: build
    variables:
      imageTag: $[ dependencies.build.outputs['tagImage.imageTag'] ]
    steps:
      - script: echo "Deploying $(imageTag)"
```

## 64: How do you pass a value from one stage to another?

Set the output variable in a job of the earlier stage. In the later stage, map it with `stageDependencies`, which takes the stage name, the job name and the output name. The later stage must depend on the earlier stage to read the value.

```yaml
stages:
  - stage: Build
    jobs:
      - job: build
        steps:
          - bash: echo "##vso[task.setvariable variable=imageTag;isOutput=true]orders-api:$(Build.BuildId)"
            name: tagImage

  - stage: Deploy
    dependsOn: Build
    variables:
      imageTag: $[ stageDependencies.Build.build.outputs['tagImage.imageTag'] ]
    jobs:
      - job: deploy
        steps:
          - script: echo "Deploying $(imageTag)"
```

## 65: Which variable wins when the same name is set in several places?

The most local scope wins. A job-level variable overrides a stage-level value, which overrides a root-level value. A root-level value in the YAML overrides a value with the same name set in the pipeline settings UI.

## 66: How do you reuse a set of steps across pipelines?

Put the steps in a file, then call that file with `- template:` from the steps list. The template file starts with a `steps:` key and contains only steps. Callers can insert it as many times as they need.

```yaml
# templates/node-test.yml
steps:
  - script: npm ci
  - script: npm test
```

```yaml
steps:
  - template: templates/node-test.yml
```

## 67: How do you pass parameters into a template?

Declare the parameters at the top of the template with a `name`, a `type` and a `default`. The caller supplies values under `parameters:` on the template reference. Use typed parameters, because string values can be misread in conditions.

```yaml
# templates/node-test.yml
parameters:
  - name: nodeVersion
    type: string
    default: "22.x"
  - name: runE2E
    type: boolean
    default: false

steps:
  - task: NodeTool@0
    inputs:
      versionSpec: ${{ parameters.nodeVersion }}
  - script: npm ci && npm test
  - ${{ if eq(parameters.runE2E, true) }}:
      - script: npm run test:e2e
```

```yaml
steps:
  - template: templates/node-test.yml
    parameters:
      nodeVersion: "20.x"
      runE2E: true
```

## 68: What is an extends template?

An extends template defines the full shape of a pipeline, and the calling file fills in the parts the template allows. Use `extends:` when a platform team needs every service to follow the same stages and checks. The calling pipeline cannot skip the steps the template defines.

## 69: How do you use a template from another repository?

Declare the other repo under `resources.repositories` with an alias, then reference the template with the `@alias` suffix. The repo can live in Azure Repos, GitHub or another Azure DevOps project, and it needs a service connection when it is outside the current project.

```yaml
resources:
  repositories:
    - repository: templates
      type: github
      name: contoso/pipeline-templates
      ref: refs/tags/v2.1.0

steps:
  - template: node-test.yml@templates
```

## 70: How do you pin a template to a version?

Set `ref` on the repository resource to a tag such as `refs/tags/v2.1.0`, or to a commit SHA. Without `ref`, the pipeline uses `refs/heads/main`. Pinning means a change to the shared template repo does not change every service's pipeline without notice.

## 71: How do you use a matrix in a real Node.js pipeline?

Define the matrix in the job strategy, and pass each matrix value into `NodeTool@0` through `$(nodeVersion)`. Pair it with `npm ci` and the test script. Keep the matrix short, because each entry is a separate job that uses an agent.

```yaml
jobs:
  - job: test
    strategy:
      matrix:
        node20:
          nodeVersion: "20.x"
        node22:
          nodeVersion: "22.x"
    steps:
      - task: NodeTool@0
        inputs:
          versionSpec: $(nodeVersion)
      - script: npm ci
      - script: npm test
```

## 72: How do you split a test suite across parallel jobs?

Set `parallel` in the job strategy. Azure Pipelines starts that many copies of the job and sets `System.JobPositionInPhase` and `System.TotalJobsInPhase` in each one. The test script reads those values to pick its share of the test files.

```yaml
jobs:
  - job: test
    strategy:
      parallel: 4
    steps:
      - script: |
          npx jest --shard=$(System.JobPositionInPhase)/$(System.TotalJobsInPhase)
```

## 73: How does the Cache task choose what to restore?

Cache@2 builds a key from the values in `key`. If a cache with that exact key exists, it is restored. Otherwise the task checks each entry in `restoreKeys` in order, and it saves a new cache at the end of the job when there was no exact hit.

## 74: How do you write a cache key that changes when the lock file changes?

Include the path to the lock file in the key. Cache@2 hashes the contents of a file path listed in the key, so a changed lock file gives a new key and a fresh install. Keep the OS in the key too, because native modules differ between operating systems.

```yaml
- task: Cache@2
  inputs:
    key: 'npm | "$(Agent.OS)" | $(Build.SourcesDirectory)/package-lock.json'
    path: $(npm_config_cache)
```

## 75: How do you build and push a Docker image for orders-api?

Use the `Docker@2` task with `command: buildAndPush`. Point it at a container registry service connection, the Dockerfile and a tag. Tag with `$(Build.BuildId)` so every image is unique and traceable to a run.

```yaml
- task: Docker@2
  inputs:
    command: buildAndPush
    containerRegistry: orders-acr
    repository: orders-api
    dockerfile: Dockerfile
    tags: |
      $(Build.BuildId)
      latest
```

## 76: How do you deploy orders-api to Azure App Service?

Use `AzureWebApp@1` with an Azure service connection and the app name. Build the app in an earlier job, publish the package as an artifact, and download it in the deploy job. The `package` input points at the zip or folder to deploy.

```yaml
- task: AzureWebApp@1
  inputs:
    azureSubscription: orders-azure-connection
    appType: webAppLinux
    appName: orders-api-prod
    package: $(Pipeline.Workspace)/orders-api/orders-api.zip
```

## 77: When do you use the AzureCLI task?

Use `AzureCLI@2` when a deployment needs an Azure CLI command that no dedicated task covers. The task signs in with the service connection before your script runs. Pick `bash` or `pwsh` as `scriptType`, then put the commands in `inlineScript`.

```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: orders-azure-connection
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az webapp config appsettings set \
        --name orders-api-prod \
        --resource-group orders-rg \
        --settings NODE_ENV=production
```

## 78: How do approvals and checks work on an environment?

Open the environment in the Pipelines section, then add approvals or checks under its settings. An approval makes a named user or group confirm the deployment before it runs. Checks can also require business hours, a branch rule, or a passing Azure Monitor alert. The deploy job waits until every check passes.

## 79: How do you write a deployment with lifecycle hooks?

Use a deployment job with the `runOnce` strategy. Its `preDeploy`, `deploy`, `routeTraffic` and `postRouteTraffic` hooks run once each, and the `on` block runs `success` or `failure` steps at the end. The deploy hook gets the artifacts automatically.

```yaml
- deployment: deployOrdersApi
  displayName: Deploy orders-api
  environment: orders-prod
  pool:
    vmImage: ubuntu-latest
  strategy:
    runOnce:
      preDeploy:
        steps:
          - script: echo "Warm up configuration"
      deploy:
        steps:
          - script: echo "Deploy build $(Build.BuildId)"
      on:
        failure:
          steps:
            - script: echo "Roll back to the previous release"
```

## 80: What are the rolling and canary strategies?

Rolling updates a fixed set of virtual machines in batches, controlled by `maxParallel`. Azure Pipelines supports rolling for VM resources only. Canary sends a small share of traffic to the new version first, using `increments` such as `[10, 20]`, then moves to full rollout if the health checks pass. Canary is used with Kubernetes resources.

## 81: How do you trace a production problem back to a deployment?

Open the environment and read its Deployments tab. Each entry shows the run, the commits and the work items that reached that environment. You can then compare two deployments to see which change caused the problem, which is faster than reading the full commit history.

## 82: How do you run a job inside a container?

Add a `container` key to the job and give it an image. Every step then runs inside that container, so the toolchain matches the image rather than the agent. This is useful when you need an exact Node.js version or a system package that the agent image does not include.

```yaml
jobs:
  - job: test
    pool:
      vmImage: ubuntu-latest
    container: node:22-bookworm
    steps:
      - script: npm ci
      - script: npm test
```

## 83: How do you run a database for integration tests?

Add a `services` block to the job. Each service runs as a container next to the job, and its ports are mapped to the agent so your tests can reach them on `localhost`. Start the service before the test step, and wait until it is ready.

```yaml
jobs:
  - job: integration
    pool:
      vmImage: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        ports:
          - 5432:5432
        env:
          POSTGRES_PASSWORD: test
    steps:
      - script: npm ci
      - script: npm run test:integration
        env:
          DATABASE_URL: postgres://postgres:test@localhost:5432/postgres
```

## 84: How do you send a job to a specific self-hosted agent?

Set `demands` on the pool. A demand is a capability the agent must report, such as a tool name or an operating system value. A job waits until an agent that meets every demand is free.

```yaml
pool:
  name: orders-private-pool
  demands:
    - npm
    - Agent.OS -equals Linux
```

## 85: How do you start a pipeline after another pipeline finishes?

Add a `resources.pipelines` entry that names the source pipeline, then set `trigger: true`. The downstream pipeline runs each time the source pipeline completes successfully. This is useful when a library pipeline must finish before the app pipeline tests against it.

```yaml
resources:
  pipelines:
    - pipeline: sharedLib
      source: shared-lib-ci
      trigger: true
```

## 86: How do you filter pipeline completion triggers?

Use `branches` to choose which source branches count, `tags` to require tags on the source run, and `stages` to wait for named stages only. When more than one filter is set, the source run must match all of them. Azure Pipelines evaluates the filters in the version of the downstream pipeline on its default branch, so a new branch filter must reach that branch before it takes effect.

## 87: How do you check out more than one repository?

Declare each extra repo under `resources.repositories`, then add a `checkout` step for it. The `self` checkout always gets the current repo, and the other checkouts land in folders under `$(Build.SourcesDirectory)`.

```yaml
resources:
  repositories:
    - repository: shared
      type: git
      name: Orders/shared-config

steps:
  - checkout: self
  - checkout: shared
    path: s/shared-config
```

## 88: Which checkout options matter for speed and safety?

`fetchDepth: 1` clones only the latest commit, which is faster for large repos. `clean: true` removes local changes on a self-hosted agent. `lfs` and `submodules` fetch large files and submodules when needed. `persistCredentials: false` stops the Git token from staying in the repo's config after the checkout.

```yaml
steps:
  - checkout: self
    fetchDepth: 1
    clean: true
    persistCredentials: false
```

## 89: How do you keep a step from failing the whole job?

Set `continueOnError: true` on the step. Its failure is recorded as a warning, and later steps still run. Use it for checks that inform but should not block, such as a lint report. Avoid it for steps that gate a deploy.

## 90: How do you retry a flaky command?

Azure Pipelines has no general retry key for script steps, so write a small loop in the script. Retry only the steps that depend on the network, such as package installs. Retrying a failing test hides real bugs, so keep test runs out of the loop.

```yaml
- bash: |
    for attempt in 1 2 3; do
      npm ci && exit 0
      echo "Attempt $attempt failed, retrying"
      sleep 10
    done
    exit 1
  displayName: Install with retries
```

## 91: How do you set timeouts for jobs and steps?

Set `timeoutInMinutes` on the job to limit the whole job. Set `cancelTimeoutInMinutes` to give the agent time to stop cleanly after a timeout. Pick values from the job's normal run time, with some room, so a hang ends early without cutting off a slow but healthy run.

## 92: How do you publish code coverage?

Write the coverage report in Cobertura format, then publish it with `PublishCodeCoverageResults@2`. The report appears in the run summary and can be checked against a threshold. Set the summary file path to the report your test runner writes.

```yaml
- task: PublishCodeCoverageResults@2
  condition: succeededOrFailed()
  inputs:
    summaryFileLocation: $(Build.SourcesDirectory)/coverage/cobertura-coverage.xml
```

## 93: How do you use lint and tests as gates before a deploy?

Put lint and tests in the build stage, and make the deploy stage depend on it. A failure in either job stops the stage before the deploy starts. Keep the gates in the same pipeline, so the deploy only uses the artifact that passed them.

```yaml
stages:
  - stage: Build
    jobs:
      - job: quality
        steps:
          - script: npm ci
          - script: npm run lint
          - script: npm test

  - stage: Deploy
    dependsOn: Build
    condition: succeeded()
    jobs:
      - job: deploy
        steps:
          - script: echo "Deploy after gates pass"
```

## 94: Why can't a step read a variable it just set?

A `task.setvariable` call only takes effect for the steps that come after it. The current step has already started with the old value of the variable. If a later step in the same task needs the new value, move the work into a separate step.

## 95: How do you turn on debug logging for a pipeline?

Set the `system.debug` variable to `true`. Azure Pipelines then prints extra logs for each task and step. Turn it on only while you investigate a problem, because the logs get long and can include more data than you want to share.

```yaml
variables:
  system.debug: true
```

## 96: How do you list and manage variable groups from the command line?

Use the Azure CLI with the Azure DevOps extension. The `az pipelines variable-group` commands list, show and update groups, which helps when you keep many environments in sync. Always check the group name against the pipeline's `group` entry, since a missing name only fails at run time.

## 97: How do you run a step only for pull request builds?

Compare the `Build.Reason` variable with the value `PullRequest` in a condition. This lets you run a slow security scan only for pull requests, and skip it for pushes to main, or the reverse.

```yaml
- script: npm audit --audit-level=high
  condition: eq(variables['Build.Reason'], 'PullRequest')
```

## 98: What does workspace clean do on a self-hosted agent?

The `workspace` setting on a job controls which folders the agent deletes before the job starts. Use `clean: all` to start from an empty folder, or `clean: outputs` to remove only the previous build output. A clean workspace avoids stale files, but it makes every run slower.

```yaml
jobs:
  - job: build
    pool:
      name: orders-private-pool
    workspace:
      clean: all
    steps:
      - script: npm ci
```

## 99: How do you target a virtual machine in a deployment job?

Set `resourceName` and `resourceType` on the environment. The deploy steps then run on that VM, and the deployment history is recorded against that resource. This is how a rolling deployment reaches each machine in a set.

```yaml
- deployment: deployVm
  environment:
    name: orders-prod
    resourceName: orders-vm-01
    resourceType: VirtualMachine
  strategy:
    runOnce:
      deploy:
        steps:
          - script: echo "Deploy to orders-vm-01"
```

## 100: How do you keep one pipeline file for many Node.js services?

Accept a list of services as a parameter, then loop over it with `${{ each }}` in the template. Each service gets its own job with its own install, test and build steps. The pipeline stays a single file, and adding a service means adding one entry to the list.

```yaml
parameters:
  - name: services
    type: object
    default:
      - name: orders-api
        path: services/orders-api
      - name: billing-api
        path: services/billing-api

jobs:
  - ${{ each svc in parameters.services }}:
      - job: ${{ replace(svc.name, '-', '_') }}
        steps:
          - script: npm ci
            workingDirectory: $(Build.SourcesDirectory)/${{ svc.path }}
          - script: npm test
            workingDirectory: $(Build.SourcesDirectory)/${{ svc.path }}
```

# Advanced Questions (101-150)

## 101: How does Azure Pipelines turn a YAML file into a run?

The service first parses the file and expands the templates, which resolves template expressions and template parameters. This compile step produces the full pipeline, with every stage, job and step written out. The run then starts, and macro and runtime expressions are evaluated just before each task. This order explains why `${{ }}` values cannot read variables that only exist at run time.

## 102: What limits apply to templates?

Azure Pipelines allows up to 100 YAML files in one pipeline, counting every file that is included directly or indirectly. Template nesting is capped at 100 levels. Parsing is capped at about 20 MB of memory, which in practice is roughly 600 KB to 2 MB of YAML depending on the features used. These limits stop a template from growing without bound.

## 103: How do parallel jobs affect run concurrency?

Parallel jobs are a licensing unit that sets how many jobs can run at the same time across an organization. When no free or paid parallel job is available, a run waits in the queue, which looks like a stuck pipeline. For self-hosted agents, the agent count also limits concurrency, and a job waits until a free agent in the pool matches its demands.

## 104: How do you protect secrets when a pull request comes from a fork?

Code from a fork can change the pipeline file, so it must not get your secrets by default. Keep fork builds separate from builds that deploy, and do not give fork builds access to secret variables or service connections. Require approval before a fork build can use protected resources, and build fork code in a job that has no deployment rights.

## 105: How good is secret masking in logs?

Azure Pipelines masks the full value of a secret that it knows about, but it does not mask substrings. A secret such as `abc123` is hidden, while `abc` in the same log line is not. Secrets should be single values rather than JSON objects, because a field inside the object might not be masked. Never echo a secret, and never place one on a command line, since the process list can show it.

## 106: What is System.AccessToken and what can it do?

`System.AccessToken` is a short-lived token for the job's build identity. A script can pass it to the Azure DevOps REST API, and the token has the rights of that identity. The job authorization scope setting limits which projects the identity can reach, so turn on the project-scoped setting to keep a job from reading other projects.

## 107: How do you protect a production environment?

Combine approvals, branch control and checks on the environment. An approval adds a human gate, a branch control check allows only the `main` branch to deploy, and a business hours check stops deploys outside the window you choose. Restrict the environment's pipeline permissions so only the pipelines that should deploy can use it.

## 108: How does a branch control check work?

The check reads the source branch of the run and fails the deployment if the branch is not on the allowed list. It also can require the commit to be protected by a branch policy. Use it so a feature branch can never reach production, even if someone edits the pipeline to point at it.

## 109: What does a required template check do?

It forces the pipelines that deploy to an environment to extend a specific template. The check fails any run that does not extend the approved template, so teams cannot bypass the required stages or security scans. Pair it with an extends template that owns the stage structure.

## 110: What are pipeline decorators?

Decorators are extension hooks that inject steps into every job or lifecycle hook across an organization, or into a set of pipelines. A security team can use one to add a scanner to every deploy hook without editing each pipeline. Decorators run outside the pipeline file, so they are useful for enforcing policy but harder for a developer to see at a glance.

## 111: How do you write a custom task?

A custom task has a `task.json` manifest that declares the name, version, inputs and the execution handler. Most custom tasks are Node.js scripts that use the `azure-pipelines-task-lib` package to read inputs and set results. You package the task as an extension, share it through the marketplace or a private feed, and then reference it by name in a pipeline.

## 112: What is a workload identity federation service connection?

It is a service connection that signs in to Azure with a federated token from Azure Pipelines, so no client secret is stored. The Microsoft Entra app trusts the pipeline's identity through a federated credential. There is no long-lived secret to store or rotate, which is why Microsoft recommends it over secret-based connections.

## 113: What is a server job?

A server job runs on the Azure DevOps service, not on an agent. Approvals, environment checks and some lifecycle hooks use server jobs, so they do not occupy an agent while they wait. Hooks can set `pool: server` when they call an external service directly.

## 114: How do you keep builds reproducible on Node.js?

Commit `package-lock.json`, install with `npm ci`, and pin the Node.js version with `NodeTool@0`. Pin the image or the container image by digest for jobs that must not change. Native modules compile against the agent's operating system and Node.js version, so the cache key should include both.

## 115: How do you deal with flaky tests in a pipeline?

Find the flaky test first by tracking which tests fail and pass on rerun, using the test results in the run summary. Quarantine a test that fails often, so it runs in a separate job that does not block merges, and fix the cause. Do not add blanket retries to the test command, because a retry can hide a real race condition.

## 116: How do you design a monorepo pipeline?

Use path filters so each service only builds when its folder changes. Put each service's build in its own job or template call, and share common steps through a template. Add a shared job that runs when a shared package changes, so every service that depends on it is tested.

## 117: How do you make a slow pipeline faster?

Start with the biggest step in the run log. Cache dependencies, use `fetchDepth: 1` for checkouts, and run independent jobs in parallel with `dependsOn` left out. Split large test suites with `parallel`, and move slow optional checks to a separate, non-blocking job.

## 118: How do you choose between hosted and self-hosted agents?

Hosted agents are clean, need no upkeep and scale on demand, so they fit most builds. Self-hosted agents suit private network access, large caches, special hardware or license-bound tools. The cost is that you own patching, the workspace and the security of the machine, and a shared self-hosted agent can leak data between jobs unless you clean it.

## 119: What security risks do self-hosted agents carry?

A self-hosted agent runs whatever code the pipeline gives it, so a malicious pull request could reach your network. Use a separate pool for untrusted code, run agents as a non-admin user, and clean the workspace between jobs. Do not run deploy jobs on an agent that also builds fork pull requests.

## 120: How do Azure Virtual Machine Scale Set agent pools help?

A scale set pool keeps a set of agent VMs that Azure Pipelines can grow or shrink. It creates agents on demand and removes them after idle periods, which gives you a self-hosted image with elastic capacity. Each agent is started from an image you control, so the tools and security patches stay consistent.

## 121: Why should you pin container images in a container job?

A tag such as `node:22` can change when the upstream image is updated, which changes your build without a code change. Pinning to a specific version or digest makes builds repeatable and makes a rollback predictable. Update the pin on purpose, through a pull request that runs the full test suite.

## 122: What does build once, deploy many mean in a pipeline?

Build the artifact one time in a build stage, publish it, and deploy the same artifact to dev, staging and production. Rebuilding for each environment can ship code that was never tested. Environment-specific values come from variable groups or environment settings, not from a second build.

## 123: How do you roll back a failed deployment?

Use the `on: failure` hook to run rollback steps in the same deploy job. Better, redeploy the previous artifact by its build ID, which the environment deployment history lists. Keep old artifacts for the rollback window, because a rollback needs the exact package that worked before.

```yaml
- deployment: deployOrdersApi
  environment: orders-prod
  pool:
    vmImage: ubuntu-latest
  strategy:
    runOnce:
      deploy:
        steps:
          - script: ./deploy.sh $(Build.BuildId)
      on:
        failure:
          steps:
            - script: ./deploy.sh $(previousBuildId)
              displayName: Redeploy previous release
```

## 124: How do you run a canary release on Kubernetes?

Use the `canary` strategy with `increments`, such as `[10, 20]`, so each step sends a bigger share of traffic to the new version. Inside the hooks, the `strategy.action` and `strategy.increment` variables are available, and a `KubernetesManifest@1` step can pass them as its `action` and `percentage` inputs. A `postRouteTraffic` hook checks health before the next increment. A failed check moves the run to the `on: failure` hook.

## 125: How do you run database migrations during a deployment?

Run the migration in the `preDeploy` hook, before the new code receives traffic. Keep migrations backward compatible, so the old version still works during a rolling or canary deploy. Use an expand and contract pattern: add columns first, move the code, then drop the old columns in a later release.

## 126: How do you choose between runOnce and canary for orders-api?

`runOnce` is the simplest choice, and it fits a service that runs on one target with a quick restart. Canary suits a Kubernetes service where traffic can shift in steps, so a bad release touches only a small share of users. Pick canary when the cost of a bad release is high and the platform can split traffic, and accept the extra pipeline time and complexity.

## 127: How do you rotate a secret that a pipeline uses without downtime?

Add the new secret value next to the old one, so both work for a while. Update the variable group or Key Vault secret, then run the pipeline so the new value reaches the app. Remove the old secret after every environment uses the new one. Do this one environment at a time, starting with dev.

## 128: How do you publish a Node.js package to an Azure Artifacts feed from a pipeline?

Use the `Npm@1` task with the `publish` command, and point `publishRegistry` at the feed. The pipeline's identity needs the Contributor role on the feed. Build and test the package first, then publish only from the main branch so the feed holds releases, not every branch build.

```yaml
- task: Npm@1
  condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')
  inputs:
    command: publish
    publishRegistry: useFeed
    publishFeed: orders-feed
```

## 129: How do you set a version for a package built in CI?

Use the version from the Git tag, or set it from the build number, and write it into `package.json` before the publish step. Tags such as `v1.4.2` give a clear release history. A build-number version such as `1.4.<BuildId>` suits internal packages that publish on every merge to main.

## 130: How do you roll out a change to shared templates across many repos?

Make the change in the template repo through a pull request, then tag a new version. Consumers pin to the tag they use, so they move to the new version only when they change their own `ref`. Announce deprecations in the template and keep the old tag working until teams have moved.

## 131: How do you block a deploy until an external system reports healthy?

Add an Invoke REST API check or an Azure Monitor alert check to the environment. The check calls the external endpoint or queries the alert state, and the deploy waits until the check passes or times out. This keeps the gate outside the pipeline file, so a developer cannot skip it by editing YAML.

## 132: Why does a job wait forever with the message waiting for an agent?

The most common cause is a demand that no agent meets, such as a tool name that the agent does not report. Other causes include an empty pool, a pipeline that is not authorized to use the pool, or no free parallel job. Open the job's queue details to see which demand or permission is missing, and fix that first.

## 133: How do you query pipeline runs in bulk?

Use `az pipelines runs list` with filters for the pipeline, branch or status. The REST API offers the same data for scripts that need more control. Use the results for reports, such as failure rate per week, and cache them, because listing runs often is slow.

## 134: How do you audit changes to a pipeline?

The YAML lives in Git, so `git log` and the pull request history show who changed the file and why. For settings that live outside the file, such as approvals and variable groups, use the organization audit log. Review both when a deploy behaves differently from last week.

## 135: How do you handle Node.js dependency updates safely in a pipeline?

Let a bot open update pull requests, and run the full test suite on each one. Run `npm audit` as a gate that fails on high-severity issues, and read the lock file diff for unexpected transitive changes. Merge updates in small batches, so a regression is easy to trace.

## 136: How do you give a pipeline least-privilege access to Azure?

Scope the service connection to one resource group, not the whole subscription. Use workload identity federation, and give the identity only the roles its deploy needs. Use separate connections for dev and prod, and limit prod connections to the pipelines that deploy to prod.

## 137: What does rerun failed jobs do, and when should you use it?

Rerun failed jobs runs only the jobs that failed in the last attempt, and it reuses the successful jobs' outputs. Use it when a failure came from an outside cause, such as a network timeout. For a code problem, start a fresh run, so the logs and artifacts match the new commit.

## 138: How do you handle approvals that wait for days?

Approvals run as server jobs, so they do not occupy an agent while they wait. Set a timeout on the approval so a stale request fails instead of sitting forever. Notify the approver through the approval itself or through a chat integration, since a missed approval delays the release.

## 139: What is the difference between a repository resource and a pipeline resource?

A repository resource points to a Git repo, so the pipeline can check out its code or use its templates. A pipeline resource points to another pipeline, so the current pipeline can download that pipeline's artifacts or start when it completes. One reads source, the other reads build output.

## 140: What commit does a pull request build check out?

For a pull request, `Build.SourceBranch` is a merge ref such as `refs/pull/42/merge`. That ref is the result of merging the source branch into the target branch, so the build tests what the code would look like after the merge. Use `Build.SourceVersion` when you need the exact commit SHA.

## 141: Which commit runs when one pipeline triggers another in the same repo?

When both pipelines live in the same repo, the triggered run uses the same commit as the source run. That keeps the test stage on the same code that the build stage produced. If the pipelines use different repos, the triggered run uses the branch set by the default branch setting instead.

## 142: How do you stop a hosted image update from breaking your build?

Pin the image instead of using `ubuntu-latest`, for example `ubuntu-24.04`. Latest images move forward on their own schedule, and a new OS or compiler version can break native Node.js modules. Upgrade the image on purpose, in its own pull request, with the test suite run on the new image.

```yaml
pool:
  vmImage: ubuntu-24.04
```

## 143: How do you give orders-api its secrets in each environment?

Use one variable group per environment, such as `orders-dev` and `orders-prod`, and link each to a Key Vault for the secret values. The YAML refers to the group by name for each stage, so the same template works everywhere. The app reads `DATABASE_URL` from the environment variable that the deploy step maps from the group.

## 144: When should you avoid a deployment job?

Use a regular job for work that does not change a live system, such as linting, unit tests or building an image. A deployment job adds environment history and deploy hooks, which only pay off when a step changes a target. Forcing every step into a deploy job makes the pipeline harder to read.

## 145: How do you stop two deployments from running at the same time to one environment?

Add an exclusive lock check to the environment. While one run holds the lock, other deployments to that environment wait for it to finish, so two releases never race each other.

## 146: How do you share one extends template across many teams?

Put the stages, the required steps and the checks in the extends template, and expose only a few parameters, such as the service name and the Node.js version. Each team's pipeline calls the template with its own values. Use a required template check on the production environment, so teams cannot deploy without the template.

## 147: How do you move classic release pipelines to YAML?

Rebuild each release stage as a stage in the YAML file, and map each release environment to an environment resource. Move the variables into variable groups and the shared steps into templates. Keep the classic release running until the YAML version has deployed to every environment at least once.

## 148: How do you catch YAML schema mistakes before a commit?

The Azure Pipelines VS Code extension checks the file against the schema while you type. The web editor validates on save. A pre-commit check that runs the same validation keeps bad files out of the repo, and it catches mistakes that a reviewer might miss in a long diff.

## 149: How do you decide when a release is bad after traffic has moved?

Watch the metrics the team agreed on, such as error rate, latency and the health endpoint of orders-api, for a fixed window after traffic moves. Put that check in the `postRouteTraffic` hook so the run fails when the numbers cross the limit. The `on: failure` hook then runs the rollback without waiting for a person to notice.

## 150: How would you design a pipeline that takes orders-api from commit to production?

Build and test once in the build stage, then publish the artifact. Deploy that same artifact to dev with no approval, then to production behind an approval and a health check. Each deploy uses a deployment job with its environment, and a rollback redeploys the previous build ID. Add a branch control check on the production environment so only main can reach it.

```yaml
trigger:
  branches:
    include:
      - main

stages:
  - stage: Build
    jobs:
      - job: build
        steps:
          - script: npm ci && npm test
          - script: npm run build
          - publish: $(Build.SourcesDirectory)/dist
            artifact: orders-api

  - stage: Dev
    dependsOn: Build
    jobs:
      - deployment: deployDev
        environment: orders-dev
        pool:
          vmImage: ubuntu-latest
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: orders-api
                - script: echo "Deploy to dev"

  - stage: Prod
    dependsOn: Dev
    condition: succeeded()
    jobs:
      - deployment: deployProd
        environment: orders-prod
        pool:
          vmImage: ubuntu-latest
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: orders-api
                - script: echo "Deploy to prod"
```
