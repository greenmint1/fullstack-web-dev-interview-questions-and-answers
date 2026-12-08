# GitLab CI Interview Questions and Answers

_Last updated: December 8, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target GitLab 19.x, which ships a new minor release every month, so check the release notes for changes after this date. The YAML examples use the `.gitlab-ci.yml` syntax that current GitLab versions accept, and they use `rules` instead of the legacy `only` and `except` keywords.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is GitLab CI/CD?](#1-what-is-gitlab-cicd)
- [2: Where do you define a pipeline in a GitLab project?](#2-where-do-you-define-a-pipeline-in-a-gitlab-project)
- [3: What are a pipeline, a stage and a job?](#3-what-are-a-pipeline-a-stage-and-a-job)
- [4: What does the stages keyword do?](#4-what-does-the-stages-keyword-do)
- [5: Do jobs in the same stage run in parallel?](#5-do-jobs-in-the-same-stage-run-in-parallel)
- [6: What happens when a job fails in a stage?](#6-what-happens-when-a-job-fails-in-a-stage)
- [7: What is a GitLab Runner?](#7-what-is-a-gitlab-runner)
- [8: What is the difference between a shared runner and a project runner?](#8-what-is-the-difference-between-a-shared-runner-and-a-project-runner)
- [9: What does the tags keyword do?](#9-what-does-the-tags-keyword-do)
- [10: What does the script keyword do?](#10-what-does-the-script-keyword-do)
- [11: What does the image keyword do?](#11-what-does-the-image-keyword-do)
- [12: What do before_script and after_script do?](#12-what-do-before_script-and-after_script-do)
- [13: What is the variables keyword and how do you use it?](#13-what-is-the-variables-keyword-and-how-do-you-use-it)
- [14: What are predefined CI/CD variables? Give examples.](#14-what-are-predefined-cicd-variables-give-examples)
- [15: How do you add a CI/CD variable to a project in the UI, and what does masking do?](#15-how-do-you-add-a-cicd-variable-to-a-project-in-the-ui-and-what-does-masking-do)
- [16: What does allow_failure do?](#16-what-does-allow_failure-do)
- [17: What does when: manual do?](#17-what-does-when-manual-do)
- [18: What values can the when keyword take?](#18-what-values-can-the-when-keyword-take)
- [19: What are artifacts and how do you define them?](#19-what-are-artifacts-and-how-do-you-define-them)
- [20: What does expire_in do for artifacts?](#20-what-does-expire_in-do-for-artifacts)
- [21: What is the cache keyword and how is it different from artifacts?](#21-what-is-the-cache-keyword-and-how-is-it-different-from-artifacts)
- [22: What does the needs keyword do?](#22-what-does-the-needs-keyword-do)
- [23: What does the dependencies keyword do?](#23-what-does-the-dependencies-keyword-do)
- [24: What are hidden jobs (names starting with a dot)?](#24-what-are-hidden-jobs-names-starting-with-a-dot)
- [25: What does the default keyword do?](#25-what-does-the-default-keyword-do)
- [26: What does the retry keyword do?](#26-what-does-the-retry-keyword-do)
- [27: What does the timeout keyword do?](#27-what-does-the-timeout-keyword-do)
- [28: What does the interruptible keyword do?](#28-what-does-the-interruptible-keyword-do)
- [29: What is the difference between a branch pipeline and a tag pipeline?](#29-what-is-the-difference-between-a-branch-pipeline-and-a-tag-pipeline)
- [30: What is a merge request pipeline?](#30-what-is-a-merge-request-pipeline)
- [31: How do you run a pipeline manually?](#31-how-do-you-run-a-pipeline-manually)
- [32: What is a scheduled pipeline?](#32-what-is-a-scheduled-pipeline)
- [33: How do you read a job's log?](#33-how-do-you-read-a-jobs-log)
- [34: How do you retry a failed job?](#34-how-do-you-retry-a-failed-job)
- [35: What is the CI_JOB_TOKEN?](#35-what-is-the-ci_job_token)
- [36: What does the coverage keyword do?](#36-what-does-the-coverage-keyword-do)
- [37: What is GitLab Pages and how is it deployed with CI?](#37-what-is-gitlab-pages-and-how-is-it-deployed-with-ci)
- [38: What does the environment keyword do?](#38-what-does-the-environment-keyword-do)
- [39: What is Auto DevOps?](#39-what-is-auto-devops)
- [40: What does include do?](#40-what-does-include-do)
- [41: What is the CI/CD pipeline editor?](#41-what-is-the-cicd-pipeline-editor)
- [42: How do you check a .gitlab-ci.yml file for syntax errors before pushing?](#42-how-do-you-check-a-gitlab-ciyml-file-for-syntax-errors-before-pushing)
- [43: What is a protected branch or tag and why does it matter for CI?](#43-what-is-a-protected-branch-or-tag-and-why-does-it-matter-for-ci)
- [44: What does when: delayed with start_in do?](#44-what-does-when-delayed-with-start_in-do)
- [45: How do you check which runner ran a job?](#45-how-do-you-check-which-runner-ran-a-job)
- [46: What is the difference between failed and canceled jobs?](#46-what-is-the-difference-between-failed-and-canceled-jobs)
- [47: What is an executor?](#47-what-is-an-executor)
- [48: What does the parallel keyword do?](#48-what-does-the-parallel-keyword-do)
- [49: How do you stop a running pipeline?](#49-how-do-you-stop-a-running-pipeline)
- [50: What is the difference between GitLab.com shared runners and self-managed runners?](#50-what-is-the-difference-between-gitlabcom-shared-runners-and-self-managed-runners)

### Moderate Questions (51-100)

- [51: Why use rules instead of only and except?](#51-why-use-rules-instead-of-only-and-except)
- [52: How does rules:if work?](#52-how-does-rulesif-work)
- [53: How do rules:changes work?](#53-how-do-ruleschanges-work)
- [54: What is rules:exists?](#54-what-is-rulesexists)
- [55: What is the workflow keyword and how do you use workflow:rules?](#55-what-is-the-workflow-keyword-and-how-do-you-use-workflowrules)
- [56: How do you avoid duplicate pipelines when a branch has an open merge request?](#56-how-do-you-avoid-duplicate-pipelines-when-a-branch-has-an-open-merge-request)
- [57: How does needs create a DAG?](#57-how-does-needs-create-a-dag)
- [58: How do you use needs with a job from another project?](#58-how-do-you-use-needs-with-a-job-from-another-project)
- [59: What are needs:artifacts and needs:optional?](#59-what-are-needsartifacts-and-needsoptional)
- [60: What is the parallel keyword and how does it split work?](#60-what-is-the-parallel-keyword-and-how-does-it-split-work)
- [61: What is parallel:matrix?](#61-what-is-parallelmatrix)
- [62: How does !reference work and what is it used for?](#62-how-does-reference-work-and-what-is-it-used-for)
- [63: What does extends do?](#63-what-does-extends-do)
- [64: How do the include types differ?](#64-how-do-the-include-types-differ)
- [65: What are CI/CD components and how are they included?](#65-what-are-cicd-components-and-how-are-they-included)
- [66: What is the CI/CD Catalog?](#66-what-is-the-cicd-catalog)
- [67: What is spec:inputs and how do you pass inputs to a component?](#67-what-is-specinputs-and-how-do-you-pass-inputs-to-a-component)
- [68: What is the $[[ inputs.name ]] syntax and how does it differ from variables?](#68-what-is-the--inputsname--syntax-and-how-does-it-differ-from-variables)
- [69: How do you pin a component version?](#69-how-do-you-pin-a-component-version)
- [70: What is the trigger keyword and what are parent-child pipelines?](#70-what-is-the-trigger-keyword-and-what-are-parent-child-pipelines)
- [71: How does trigger:include work?](#71-how-does-triggerinclude-work)
- [72: What is a multi-project pipeline with trigger:project?](#72-what-is-a-multi-project-pipeline-with-triggerproject)
- [73: What does trigger:strategy: depend do?](#73-what-does-triggerstrategy-depend-do)
- [74: How do you use a service container such as Postgres in a job?](#74-how-do-you-use-a-service-container-such-as-postgres-in-a-job)
- [75: How does a job get artifacts from earlier jobs?](#75-how-does-a-job-get-artifacts-from-earlier-jobs)
- [76: What is the dotenv report?](#76-what-is-the-dotenv-report)
- [77: What is artifacts:reports:junit?](#77-what-is-artifactsreportsjunit)
- [78: What are cache:key and cache:key:files?](#78-what-are-cachekey-and-cachekeyfiles)
- [79: What is cache:policy?](#79-what-is-cachepolicy)
- [80: What is the difference between cache and artifacts for node_modules?](#80-what-is-the-difference-between-cache-and-artifacts-for-node_modules)
- [81: How do you cache npm packages in a Node.js job?](#81-how-do-you-cache-npm-packages-in-a-nodejs-job)
- [82: How do you write a job that builds and tests a Node.js app?](#82-how-do-you-write-a-job-that-builds-and-tests-a-nodejs-app)
- [83: What is the environment keyword and what are deployment tiers?](#83-what-is-the-environment-keyword-and-what-are-deployment-tiers)
- [84: What are review apps and how are they set up?](#84-what-are-review-apps-and-how-are-they-set-up)
- [85: What is the resource_group keyword?](#85-what-is-the-resource_group-keyword)
- [86: What are protected variables?](#86-what-are-protected-variables)
- [87: What are masked and file-type variables?](#87-what-are-masked-and-file-type-variables)
- [88: What is the environment scope of a variable?](#88-what-is-the-environment-scope-of-a-variable)
- [89: What is interruptible and how does it cancel redundant pipelines?](#89-what-is-interruptible-and-how-does-it-cancel-redundant-pipelines)
- [90: How do merge request pipelines differ from merged results pipelines?](#90-how-do-merge-request-pipelines-differ-from-merged-results-pipelines)
- [91: What is a merge train?](#91-what-is-a-merge-train)
- [92: Which variables describe a merge request pipeline?](#92-which-variables-describe-a-merge-request-pipeline)
- [93: How do you pick between shell, Docker and Kubernetes executors?](#93-how-do-you-pick-between-shell-docker-and-kubernetes-executors)
- [94: How do you build a Docker image inside a job with docker:dind?](#94-how-do-you-build-a-docker-image-inside-a-job-with-dockerdind)
- [95: How do you push an image to the GitLab Container Registry?](#95-how-do-you-push-an-image-to-the-gitlab-container-registry)
- [96: How does retry:when limit which failures are retried?](#96-how-does-retrywhen-limit-which-failures-are-retried)
- [97: What are job hooks?](#97-what-are-job-hooks)
- [98: How do you add the GitLab security scanning templates?](#98-how-do-you-add-the-gitlab-security-scanning-templates)
- [99: How do you show a SAST report in the merge request?](#99-how-do-you-show-a-sast-report-in-the-merge-request)
- [100: How do you create a release with the release keyword?](#100-how-do-you-create-a-release-with-the-release-keyword)

### Advanced Questions (101-150)

- [101: How does GitLab decide which jobs can start at the same time?](#101-how-does-gitlab-decide-which-jobs-can-start-at-the-same-time)
- [102: How do runner concurrency settings interact?](#102-how-do-runner-concurrency-settings-interact)
- [103: How do id_tokens let a job log in to a cloud provider without stored keys?](#103-how-do-id_tokens-let-a-job-log-in-to-a-cloud-provider-without-stored-keys)
- [104: How do you use id_tokens with the secrets keyword?](#104-how-do-you-use-id_tokens-with-the-secrets-keyword)
- [105: How do protected variables and environments protect production deploys?](#105-how-do-protected-variables-and-environments-protect-production-deploys)
- [106: How do you secure pipelines that run code from untrusted merge requests?](#106-how-do-you-secure-pipelines-that-run-code-from-untrusted-merge-requests)
- [107: What is the job token scope (allowlist)?](#107-what-is-the-job-token-scope-allowlist)
- [108: How do parent-child, multi-project and needs compare for a monorepo?](#108-how-do-parent-child-multi-project-and-needs-compare-for-a-monorepo)
- [109: How would you build a dynamic child pipeline for a monorepo?](#109-how-would-you-build-a-dynamic-child-pipeline-for-a-monorepo)
- [110: What are the costs of a dynamic pipeline?](#110-what-are-the-costs-of-a-dynamic-pipeline)
- [111: How do include, rules and workflow decide the final pipeline?](#111-how-do-include-rules-and-workflow-decide-the-final-pipeline)
- [112: How do you version and test CI/CD components?](#112-how-do-you-version-and-test-cicd-components)
- [113: How does resource_group interact with deployments and rollbacks?](#113-how-does-resource_group-interact-with-deployments-and-rollbacks)
- [114: How do you design canary or blue-green deploys with environments?](#114-how-do-you-design-canary-or-blue-green-deploys-with-environments)
- [115: How do you speed up a slow pipeline?](#115-how-do-you-speed-up-a-slow-pipeline)
- [116: How do you configure a distributed cache on a runner?](#116-how-do-you-configure-a-distributed-cache-on-a-runner)
- [117: What are the trade-offs of running jobs on Kubernetes?](#117-what-are-the-trade-offs-of-running-jobs-on-kubernetes)
- [118: What are the security risks of privileged Docker builds?](#118-what-are-the-security-risks-of-privileged-docker-builds)
- [119: How does autoscaling with the Docker Autoscaler work?](#119-how-does-autoscaling-with-the-docker-autoscaler-work)
- [120: How do you handle flaky tests in a pipeline?](#120-how-do-you-handle-flaky-tests-in-a-pipeline)
- [121: Why does a pipeline job stay pending?](#121-why-does-a-pipeline-job-stay-pending)
- [122: How do you debug a job with CI_DEBUG_TRACE?](#122-how-do-you-debug-a-job-with-ci_debug_trace)
- [123: How does masking work and what are its limits?](#123-how-does-masking-work-and-what-are-its-limits)
- [124: How do you rotate CI secrets without breaking the pipelines?](#124-how-do-you-rotate-ci-secrets-without-breaking-the-pipelines)
- [125: How do security scanning templates fit into a compliance workflow?](#125-how-do-security-scanning-templates-fit-into-a-compliance-workflow)
- [126: How do compliance pipelines differ from normal pipelines?](#126-how-do-compliance-pipelines-differ-from-normal-pipelines)
- [127: How do you avoid dependency cycles across multi-project pipelines?](#127-how-do-you-avoid-dependency-cycles-across-multi-project-pipelines)
- [128: How do you run a release pipeline from semantic version tags?](#128-how-do-you-run-a-release-pipeline-from-semantic-version-tags)
- [129: What happens during the life of a job on a runner?](#129-what-happens-during-the-life-of-a-job-on-a-runner)
- [130: How do you control artifact storage and cost?](#130-how-do-you-control-artifact-storage-and-cost)
- [131: How do you write an idempotent deploy job?](#131-how-do-you-write-an-idempotent-deploy-job)
- [132: How does the GitLab agent for Kubernetes avoid storing cluster credentials in CI?](#132-how-does-the-gitlab-agent-for-kubernetes-avoid-storing-cluster-credentials-in-ci)
- [133: How do you trigger a downstream pipeline with variables and wait for it?](#133-how-do-you-trigger-a-downstream-pipeline-with-variables-and-wait-for-it)
- [134: How do you test a .gitlab-ci.yml change before it reaches the main branch?](#134-how-do-you-test-a-gitlab-ciyml-change-before-it-reaches-the-main-branch)
- [135: How would you build a full Node.js pipeline with tests, coverage and reports?](#135-how-would-you-build-a-full-nodejs-pipeline-with-tests-coverage-and-reports)
- [136: How do you run tests only for the services that changed in a monorepo?](#136-how-do-you-run-tests-only-for-the-services-that-changed-in-a-monorepo)
- [137: How do you roll back a production deploy in GitLab?](#137-how-do-you-roll-back-a-production-deploy-in-gitlab)
- [138: How do you clean up a review app when a merge request closes?](#138-how-do-you-clean-up-a-review-app-when-a-merge-request-closes)
- [139: How do you split a long test suite across many jobs and merge the reports?](#139-how-do-you-split-a-long-test-suite-across-many-jobs-and-merge-the-reports)
- [140: How do you publish an npm package from CI without a long-lived token?](#140-how-do-you-publish-an-npm-package-from-ci-without-a-long-lived-token)
- [141: How do you publish a Node.js static site with GitLab Pages?](#141-how-do-you-publish-a-nodejs-static-site-with-gitlab-pages)
- [142: How do you choose between an autoscaling runner, a Kubernetes runner and fixed machines?](#142-how-do-you-choose-between-an-autoscaling-runner-a-kubernetes-runner-and-fixed-machines)
- [143: How do you stop secrets from leaking in fork pipelines?](#143-how-do-you-stop-secrets-from-leaking-in-fork-pipelines)
- [144: Why do cache keys per branch cause misses, and how do fallback keys help?](#144-why-do-cache-keys-per-branch-cause-misses-and-how-do-fallback-keys-help)
- [145: How do optional needs and allow_failure affect failure propagation?](#145-how-do-optional-needs-and-allow_failure-affect-failure-propagation)
- [146: How do you measure pipeline health over time?](#146-how-do-you-measure-pipeline-health-over-time)
- [147: How does GitLab CI compare with GitHub Actions?](#147-how-does-gitlab-ci-compare-with-github-actions)
- [148: Why do some pipelines end up with no jobs to run?](#148-why-do-some-pipelines-end-up-with-no-jobs-to-run)
- [149: How do jobs in one project use artifacts from a different ref or an old pipeline?](#149-how-do-jobs-in-one-project-use-artifacts-from-a-different-ref-or-an-old-pipeline)
- [150: How would you design a pipeline for many environments with inputs, a matrix and protected deploys?](#150-how-would-you-design-a-pipeline-for-many-environments-with-inputs-a-matrix-and-protected-deploys)

---

# Easy Questions (1-50)

## 1: What is GitLab CI/CD?

GitLab CI/CD is the built-in automation system in GitLab. You describe build, test and deploy steps in a YAML file in your repository, and GitLab runs them each time a trigger happens, such as a push, a merge request or a schedule. The work runs on GitLab Runner machines, and the results show up in the pipeline view and on the merge request.

## 2: Where do you define a pipeline in a GitLab project?

Pipelines are defined in a file named `.gitlab-ci.yml` at the root of the repository. GitLab reads this file on every push and creates a pipeline when the rules say one should run. You can split the configuration into more files with the `include` keyword.

## 3: What are a pipeline, a stage and a job?

A pipeline is one run of the configuration for a given commit, branch, tag or merge request. A stage is a named group of jobs, such as `build`, `test` or `deploy`. A job is the smallest unit of work, and it has a `script` section with the commands to run.

```yaml
stages:
  - build
  - test
  - deploy

build-app:
  stage: build
  script:
    - npm ci
    - npm run build

unit-tests:
  stage: test
  script:
    - npm ci
    - npm test
```

## 4: What does the stages keyword do?

The `stages` keyword sets the order in which stages run and the names that jobs can use in their `stage` keyword. If you leave it out, GitLab uses a default list of `.pre`, `build`, `test`, `deploy` and `.post`. Stages run one after another, and the next stage starts only when the previous one has finished successfully.

## 5: Do jobs in the same stage run in parallel?

Yes, when the runners and the concurrency limits allow it. Jobs in the same stage do not depend on each other, so GitLab starts them at the same time. If you need a job to wait for a specific job rather than a whole stage, use `needs`.

## 6: What happens when a job fails in a stage?

By default, the pipeline stops moving forward. Later stages are not started, and the pipeline status becomes failed. If a job has `allow_failure: true`, its failure does not block the next stage, and the pipeline can still pass.

## 7: What is a GitLab Runner?

GitLab Runner is the agent that picks up jobs and runs them. It is a separate program you install on a machine, a container host or a Kubernetes cluster. It connects to GitLab, asks for jobs that match its tags, runs the job script with the configured executor and sends the logs and artifacts back to GitLab.

## 8: What is the difference between a shared runner and a project runner?

A shared runner is available to all projects in the GitLab instance, or to all projects in a group when it is a group runner. A project runner is registered to one project only. Project runners are useful for jobs that need a special machine, such as a deploy host with network access to a private server. Shared runners are useful when you do not want to manage machines yourself.

## 9: What does the tags keyword do?

The `tags` keyword tells GitLab which runners can run a job. Each runner has its own tags, and a job runs only on a runner that has every tag the job asks for. Tags are the main way to route jobs to specific machines, such as a GPU runner or a runner inside a private network.

```yaml
deploy-staging:
  stage: deploy
  tags:
    - docker
    - private-network
  script:
    - ./scripts/deploy.sh staging
```

## 10: What does the script keyword do?

The `script` keyword is the list of shell commands that the job runs. Each item runs in order, and if one command exits with a non-zero code, the job fails and the remaining commands do not run. Every job needs a `script` section, unless it uses `trigger` to start a child or downstream pipeline.

## 11: What does the image keyword do?

The `image` keyword sets the Docker image that the job runs in, when the runner uses the Docker or Kubernetes executor. It is useful for picking the language runtime. For example, `image: node:22` gives the job a Node.js 22 environment without any installation step on the runner.

```yaml
test:
  image: node:22
  script:
    - node --version
    - npm ci
    - npm test
```

## 12: What do before_script and after_script do?

The `before_script` commands run before the `script` commands, and the `after_script` commands run after the `script`, even when the script failed. Use `before_script` for setup steps that many jobs share, such as logging in to a registry. Use `after_script` for cleanup or reporting steps. The `after_script` runs in a separate shell, so it does not see variables you set in `script`.

## 13: What is the variables keyword and how do you use it?

The `variables` keyword sets environment variables for the job or for the whole pipeline when placed at the top level. Variables set in a job override the ones set at the top level. Use them to set values like a build mode or a target URL that the commands read.

```yaml
variables:
  NODE_ENV: test

unit-tests:
  variables:
    NODE_ENV: ci
  script:
    - echo "Running in $NODE_ENV"
```

## 14: What are predefined CI/CD variables? Give examples.

Predefined variables are set by GitLab for every job. Examples are `CI_COMMIT_SHA` (the full commit hash), `CI_COMMIT_REF_NAME` (the branch or tag name), `CI_PIPELINE_SOURCE` (what started the pipeline, such as `push` or `merge_request_event`), `CI_PROJECT_DIR` (the folder where the repository is cloned) and `CI_JOB_NAME`. You can check the full list in the CI/CD variables reference in the GitLab docs.

## 15: How do you add a CI/CD variable to a project in the UI, and what does masking do?

Go to Settings, then CI/CD, then Variables, and add a key and a value. Masking hides the value in job logs when it appears in output, so GitLab replaces it with `[MASKED]`. Masking only works for values that match certain rules, such as a minimum length and a limited set of characters, so a value that breaks the rules cannot be masked. Use the "Protect variable" option to make the variable available only to protected branches and tags.

## 16: What does allow_failure do?

`allow_failure` tells GitLab that a job can fail without failing the pipeline. The job still shows as failed in the UI, but the next stage can run. It is common for jobs that report on code quality or run experimental checks. Set it to `false` if you want a job to block the pipeline again.

## 17: What does when: manual do?

`when: manual` stops the job from starting on its own. The job shows a play button in the pipeline, and someone must click it to run the job. Teams use it for production deploys and for jobs that are expensive or should not run automatically.

```yaml
deploy-production:
  stage: deploy
  script:
    - ./scripts/deploy.sh production
  when: manual
```

## 18: What values can the when keyword take?

The common values are `on_success` (the default, run only if earlier stages passed), `on_failure` (run only if an earlier job failed), `always` (run no matter what), `manual` (wait for a click), `delayed` (wait for a time set by `start_in`) and `never` (do not run the job). The `when` keyword is also used inside `rules`, where it controls how a matching rule behaves.

## 19: What are artifacts and how do you define them?

Artifacts are files that a job produces and saves for later use. GitLab stores them after the job ends, and later jobs can download them. You define them with the `artifacts` keyword and list the paths to keep. They are used for build output, test reports and anything a deploy job needs.

```yaml
build:
  stage: build
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/
```

## 20: What does expire_in do for artifacts?

`expire_in` sets how long GitLab keeps the artifacts before it deletes them. The value is a duration such as `1 week` or `30 days`. If you do not set it, GitLab uses the instance default, which is often 30 days on GitLab.com. Short expiry times save storage on jobs whose output is needed only for the current pipeline.

## 21: What is the cache keyword and how is it different from artifacts?

The `cache` keyword stores files that a job can reuse in later pipelines, such as the `node_modules` folder or a package manager cache. Artifacts are meant to pass results from one job to another inside the same pipeline. A cache is an optimization, so a job must still work when the cache is empty. GitLab restores caches by key, and the key is often the branch name or a hash of a lock file.

## 22: What does the needs keyword do?

The `needs` keyword lets a job start as soon as the jobs it names have finished, without waiting for the whole previous stage. This makes the pipeline a directed acyclic graph, or DAG. It also lets a job download artifacts from the jobs it needs, even when those jobs are in an earlier stage.

## 23: What does the dependencies keyword do?

The `dependencies` keyword controls which earlier jobs a job downloads artifacts from. By default, a job downloads the artifacts of every job in earlier stages. You can set `dependencies: []` to skip the download, or list specific job names to get artifacts from only those jobs. It is a simpler tool than `needs`, and it does not change the order in which jobs start.

## 24: What are hidden jobs (names starting with a dot)?

A job whose name starts with a dot is never run by GitLab. It is a template that other jobs can copy with `extends` or `!reference`. This is the usual way to keep shared settings in one place without repeating them in every job.

```yaml
.node-job:
  image: node:22
  before_script:
    - npm ci

lint:
  extends: .node-job
  script:
    - npm run lint
```

## 25: What does the default keyword do?

The `default` keyword sets values that apply to every job in the file, unless a job overrides them. You can use it for `image`, `before_script`, `retry`, `interruptible`, `timeout` and some other job keywords. It saves repetition when most jobs share the same setup.

## 26: What does the retry keyword do?

The `retry` keyword makes GitLab run a failed job again automatically. You set the number of retries with `max`, and you can limit which failures trigger a retry with `when`. For example, a retry on `runner_system_failure` helps when a runner crashed, but a retry on `script_failure` hides real bugs, so use that choice with care.

## 27: What does the timeout keyword do?

The `timeout` keyword sets how long a job can run before GitLab cancels it. Use it for jobs that can hang, such as a test that waits on a network call. The default is one hour for most instances, and a job can set a shorter or longer value up to the project limit.

## 28: What does the interruptible keyword do?

When `interruptible: true` is set on a job, GitLab can cancel that job if a newer pipeline starts on the same branch. This saves runner time when developers push several commits in a row. Only jobs that are safe to stop should use it. Deploy jobs usually should not.

## 29: What is the difference between a branch pipeline and a tag pipeline?

A branch pipeline runs when someone pushes a commit to a branch. A tag pipeline runs when someone pushes a tag. Both use the same `.gitlab-ci.yml` file, but the variables are different. `CI_COMMIT_BRANCH` is set for branch pipelines, and `CI_COMMIT_TAG` is set for tag pipelines. Release jobs often check for `CI_COMMIT_TAG`.

## 30: What is a merge request pipeline?

A merge request pipeline runs for a merge request, using the source branch of the merge request. GitLab sets variables such as `CI_MERGE_REQUEST_IID` and `CI_PIPELINE_SOURCE` with the value `merge_request_event`. The results appear in the merge request widget, and the pipeline can block the merge when a required job fails.

## 31: How do you run a pipeline manually?

Open the project, go to Build, then Pipelines, and select Run pipeline. Choose the branch or tag, fill in any variables the pipeline asks for, and start it. You can also start a pipeline with the API, using the pipelines endpoint of the REST API.

## 32: What is a scheduled pipeline?

A scheduled pipeline runs on a cron-style schedule that you set in Build, then Pipeline schedules. You choose a branch or tag, a time and an interval, and you can set variables for the scheduled runs. Teams use schedules for nightly tests, dependency scans and cleanup jobs.

## 33: How do you read a job's log?

Open the pipeline, then select the job. The job page shows the log of every command in the `script`, with the output of each line. You can use the search box in the log view, download the raw log, or follow the link to the job's artifacts. GitLab collapses sections that use the `section` markers, which keeps long logs readable.

## 34: How do you retry a failed job?

Open the pipeline, find the failed job, and select the retry button. GitLab runs a new copy of the job with the same commit and variables. You can also retry all failed jobs in a pipeline from the pipeline page. Automatic retries use the `retry` keyword, and they happen without a click.

## 35: What is the CI_JOB_TOKEN?

`CI_JOB_TOKEN` is a short-lived token that GitLab creates for each job. A job can use it to call the GitLab API or to clone other projects that allow access. Scripts often use it in a command such as `curl --header "JOB-TOKEN: $CI_JOB_TOKEN"`. The token ends when the job ends, which makes it safer than a personal access token stored as a variable.

## 36: What does the coverage keyword do?

The `coverage` keyword reads a regular expression against the job log and takes the coverage percentage from the first match. GitLab shows the number on the job page and in the merge request. The regex needs a capture group that matches the number, which means it works with any test tool that prints the total coverage.

```yaml
unit-tests:
  image: node:22
  script:
    - npm ci
    - npm test -- --coverage
  coverage: '/All files\s*\|\s*([\d.]+)/'
```

## 37: What is GitLab Pages and how is it deployed with CI?

GitLab Pages hosts static websites from a project. You deploy a site by creating a job named `pages` that writes the site to a folder called `public`, and then you save that folder as an artifact. GitLab publishes the artifact at the project's Pages URL when the job succeeds on the default branch.

```yaml
pages:
  image: node:22
  script:
    - npm ci
    - npm run build
    - mv dist public
  artifacts:
    paths:
      - public
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

## 38: What does the environment keyword do?

The `environment` keyword marks a job as a deployment to a named environment, such as `staging` or `production`. GitLab records each deployment and shows it on the Deployments page, with the commit and the time. The keyword can also set a URL that appears as a link in the UI.

```yaml
deploy-staging:
  stage: deploy
  script:
    - ./scripts/deploy.sh staging
  environment:
    name: staging
    url: https://staging.example.com
```

## 39: What is Auto DevOps?

Auto DevOps is a set of pipeline templates that GitLab can use when a project has no `.gitlab-ci.yml` file. It detects the language, then builds, tests, scans and deploys the app with default jobs. Teams use it as a starting point, and they often replace parts of it with their own jobs once the project grows.

## 40: What does include do?

The `include` keyword adds configuration from other files to the pipeline. You can include a file from the same repository with `include: local`, a file from another project with `include: project`, a plain URL with `include: remote`, or a template that GitLab provides with `include: template`. Included jobs and keywords are merged into the final configuration.

```yaml
include:
  - local: ci/build.yml
  - project: my-group/ci-templates
    ref: main
    file: /templates/test.yml
  - template: Security/SAST.gitlab-ci.yml
```

## 41: What is the CI/CD pipeline editor?

The pipeline editor is a page in the GitLab UI where you edit `.gitlab-ci.yml` with syntax help and a preview. It shows the final configuration after `include` and `extends` are applied, and it can validate the file before you commit. It is a useful place to check the effect of a change before it reaches the pipeline.

## 42: How do you check a .gitlab-ci.yml file for syntax errors before pushing?

You can use the pipeline editor, which validates the file as you type. GitLab also has a CI lint tool that checks the configuration and shows the expanded version with includes and extends applied. The project API has a CI lint endpoint that you can call from a script. Run one of these checks before a push, because a broken file makes GitLab fail the whole pipeline with a configuration error.

## 43: What is a protected branch or tag and why does it matter for CI?

A protected branch or tag limits who can push to it and who can merge into it. Protected variables are available only to pipelines that run on protected refs. For example, a production deploy token marked as protected is hidden from feature branch pipelines. This keeps secrets away from code that has not been reviewed.

## 44: What does when: delayed with start_in do?

`when: delayed` pauses a job for a set time before it runs. The `start_in` keyword sets the wait, such as `5 minutes`. The job shows a countdown in the UI, and someone can start it early or cancel it. Teams use it to wait for a service to finish rolling out before running smoke tests.

## 45: How do you check which runner ran a job?

The job page shows the runner's name and its description, and it also lists the tags the runner has. The job log starts with a header that names the runner and its version. You can use this information to find out why a job ran on the wrong machine, or to check that a new runner picked up the work.

## 46: What is the difference between failed and canceled jobs?

A failed job ran and returned an error, such as a non-zero exit code from a command or a runner problem. A canceled job was stopped before it finished. Someone may have cancelled it by hand, or GitLab may have cancelled it because a newer pipeline on the same branch started and the job was interruptible.

## 47: What is an executor?

An executor is the part of GitLab Runner that decides where a job runs. Common executors are `shell`, which runs commands directly on the host, `docker`, which runs each job in a container, and `kubernetes`, which runs each job in a pod. The executor is set in the runner's configuration, and each runner has one.

## 48: What does the parallel keyword do?

The `parallel` keyword starts several copies of one job at the same time. Each copy gets the `CI_NODE_INDEX` and `CI_NODE_TOTAL` variables, so the job can split the work. This is common for test suites, where each copy runs a slice of the tests. The copies appear as one job group in the pipeline.

## 49: How do you stop a running pipeline?

Open the pipeline and select Cancel. GitLab stops the running jobs and marks the rest as canceled. You need the right permissions, usually developer or higher, to cancel a pipeline that someone else started. Jobs marked as `interruptible` can also be canceled by GitLab when a newer pipeline starts.

## 50: What is the difference between GitLab.com shared runners and self-managed runners?

GitLab.com provides shared runners that GitLab hosts and manages. You use them without installing anything, and the free minutes and paid minutes depend on your plan. Self-managed runners are machines you run yourself, either for a GitLab.com project or for a self-managed GitLab instance. You pick them when you need custom hardware, a private network, or control over cost and security.

# Moderate Questions (51-100)

## 51: Why use rules instead of only and except?

The `only` and `except` keywords are legacy. They are still accepted, but GitLab does not add new features to them. The `rules` keyword is more flexible: it can check variables with expressions, look at changed files, check whether a file exists, and set `when` and `allow_failure` for each case. A job can also use `rules` together with `workflow`, which `only` and `except` cannot do.

## 52: How does rules:if work?

GitLab checks each rule in order, and the first rule that matches decides whether the job is added and how it behaves. A rule with only an `if` clause adds the job when the expression is true. The expression uses variables and the operators `==`, `!=`, `=~`, `&&` and `||`. If no rule matches, the job is not added to the pipeline.

```yaml
deploy-production:
  stage: deploy
  script:
    - ./scripts/deploy.sh production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
    - when: never
```

## 53: How do rules:changes work?

`rules:changes` matches when files in the push or merge request differ from the base. You give it a list of paths or glob patterns. Use it to skip jobs for parts of a monorepo that did not change. For a new branch with no clear base, GitLab compares against the default branch, so check the behavior for your own setup.

```yaml
test-api:
  script:
    - npm ci --prefix api
    - npm test --prefix api
  rules:
    - changes:
        - api/**/*
```

## 54: What is rules:exists?

`rules:exists` matches when one of the listed files exists in the repository. It is useful for jobs that should run only in projects that have a certain file, such as a `Dockerfile` or a `package.json`. You can combine it with `rules:changes` in the same rule to run a job only when a file exists and something related changed.

## 55: What is the workflow keyword and how do you use workflow:rules?

The `workflow` keyword decides whether a pipeline is created at all. With `workflow:rules`, you can stop pipelines for certain events, set a pipeline name, or add variables to every job. If no `workflow:rules` rule matches, the pipeline is not created. This is the main tool for stopping duplicate or unwanted pipelines.

```yaml
workflow:
  name: "Pipeline for $CI_COMMIT_REF_NAME"
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS
      when: never
    - if: $CI_COMMIT_BRANCH
```

## 56: How do you avoid duplicate pipelines when a branch has an open merge request?

When a branch has an open merge request, a push can start two pipelines: one for the branch and one for the merge request. Add a `workflow:rules` entry that returns `when: never` for branch pipelines when `CI_OPEN_MERGE_REQUESTS` is set, as in the previous example. Then only the merge request pipeline runs. This keeps the pipeline list short and avoids paying for the same tests twice.

## 57: How does needs create a DAG?

Each job with `needs` is a node in a graph, and each entry in `needs` is an edge from an earlier job. GitLab starts a job as soon as its needed jobs succeed, so the jobs do not wait for a full stage. A job can run before other jobs in its own stage has finished. This shortens the pipeline when some chains are longer than others.

```yaml
stages: [build, test, deploy]

build-api:
  stage: build
  script: [npm ci --prefix api, npm run build --prefix api]

build-web:
  stage: build
  script: [npm ci --prefix web, npm run build --prefix web]

test-api:
  stage: test
  needs: [build-api]
  script: [npm test --prefix api]

deploy-web:
  stage: deploy
  needs: [build-web]
  script: [./scripts/deploy-web.sh]
```

## 58: How do you use needs with a job from another project?

Use `needs:project` to wait for a job in another project and download its artifacts. You name the project path, the ref, the job name and whether to fetch artifacts. The current user must have access to the other project, and the job must finish successfully. This is the simplest way to use the output of one project in another project's pipeline.

```yaml
consume-library-build:
  stage: test
  needs:
    - project: my-group/shared-lib
      job: build
      ref: main
      artifacts: true
  script:
    - ls shared-lib-dist/
```

## 59: What are needs:artifacts and needs:optional?

`needs:artifacts` controls whether a job downloads the artifacts of a needed job. It is `true` by default. `needs:optional` lets a job run even when the needed job was not added to the pipeline, for example because its rules did not match. Without `optional`, a job that needs a missing job would fail the pipeline with a configuration error.

## 60: What is the parallel keyword and how does it split work?

`parallel: N` creates N copies of the job. Each copy has `CI_NODE_INDEX` set to its number and `CI_NODE_TOTAL` set to N. The job script uses these to pick its share of the work, for example a slice of test files. The copies run on any available runners that match the tags, so they can finish at different times.

```yaml
e2e-tests:
  parallel: 4
  script:
    - npm ci
    - npx playwright test --shard=$CI_NODE_INDEX/$CI_NODE_TOTAL
```

## 61: What is parallel:matrix?

`parallel:matrix` creates one job for each combination of values in the matrix. It is useful for testing several Node.js versions or operating systems. Each job gets the matrix values as variables, and the job name includes them. Matrix jobs follow the same `rules`, `needs` and `tags` rules as normal jobs.

```yaml
test:
  image: node:$NODE_VERSION
  parallel:
    matrix:
      - NODE_VERSION: ["20", "22"]
        DB: [postgres, mysql]
  script:
    - npm ci
    - npm test
```

## 62: How does !reference work and what is it used for?

`!reference` copies a value from another job or a top-level key into the current job. It is more precise than `extends`, because you pick the exact part you want, such as the `before_script` of one job. A common use is to reuse a list of commands, such as a login step, without merging whole jobs. It works only on keys that exist in the file when GitLab reads it.

```yaml
.setup:
  before_script:
    - npm ci --cache .npm --prefer-offline

lint:
  script:
    - !reference [.setup, before_script]
    - npm run lint
```

## 63: What does extends do?

`extends` makes a job inherit the keys from another job or hidden job. The current job's keys are merged with the parent's keys, and the job's own values win when both set the same key. Lists such as `script` are replaced, not merged. Use `extends` for shared job settings, and use `!reference` when you need only a single part.

## 64: How do the include types differ?

`local` reads a file from the same repository and uses the same commit. `project` reads a file from another project at a given `ref`. `remote` fetches a file from a URL, and it is less safe because the content can change without a commit. `template` uses the templates that GitLab ships, such as the security scanning files. Prefer `project` or `component` for shared CI code that you want to version.

## 65: What are CI/CD components and how are they included?

A CI/CD component is a reusable unit of CI configuration with a defined interface. It is stored in a project, and a pipeline includes it with `include: component`. The component's `spec` header declares the inputs it accepts. Components are versioned with tags, so a pipeline can pin an exact version and upgrade on purpose.

```yaml
include:
  - component: $CI_SERVER_FQDN/my-group/ci-components/node-test@1.2.0
    inputs:
      node_version: "22"
```

## 66: What is the CI/CD Catalog?

The CI/CD Catalog is a list of published components and templates that users can find and reuse. A project becomes a catalog resource when you mark it as one and publish a release with a semantic version tag. Other projects can then browse the catalog and include the components. The catalog helps teams share build and security jobs across many repositories.

## 67: What is spec:inputs and how do you pass inputs to a component?

`spec:inputs` is a header at the top of a component file or a configuration file that declares the inputs the file takes. Each input can have a `default`, a list of `options`, a `regex` and a `type`. Inputs with a default are optional. The caller passes values with the `inputs` key in the `include` entry. A `spec` header must be the first document in the file, separated from the rest with `---`.

```yaml
spec:
  inputs:
    node_version:
      default: "22"
      options: ["20", "22"]
    stage:
      default: test
---
test:
  stage: $[[ inputs.stage ]]
  image: node:$[[ inputs.node_version ]]
  script:
    - npm ci
    - npm test
```

## 68: What is the $[[ inputs.name ]] syntax and how does it differ from variables?

`$[[ inputs.name ]]` is interpolated when GitLab reads the configuration, before any job runs. A CI variable such as `$NODE_VERSION` is read at job runtime. Inputs are checked against their declared type and options, so a wrong value fails early with a clear error. Variables can change during a run, but inputs are fixed for each pipeline.

## 69: How do you pin a component version?

In the `include` entry, you put the version after the `@` sign in the component path. You can pin an exact tag, such as `@1.2.0`, or use a partial version such as `@1.2` or the `~latest` form to follow new releases. Exact tags are the safest choice for production pipelines. A version tag is required for a component to appear in the catalog.

## 70: What is the trigger keyword and what are parent-child pipelines?

The `trigger` keyword starts another pipeline from a job, and the job shows the status of that pipeline. A parent-child pipeline is a pipeline that starts a child pipeline in the same project. The parent job is marked with `trigger`, and the child config is a file in the repository or an artifact made by an earlier job. This keeps large configurations split into smaller pieces.

## 71: How does trigger:include work?

`trigger:include` points to a configuration file for the child pipeline. The file can be a local path, which makes it a static child pipeline, or the path to an artifact made by an earlier job, which makes it a dynamic child pipeline. In a dynamic setup, a job writes a YAML file and the trigger uses it. The child runs as its own pipeline with its own jobs.

```yaml
generate-config:
  stage: build
  script:
    - node scripts/generate-ci.js > generated-ci.yml
  artifacts:
    paths:
      - generated-ci.yml

child-pipeline:
  stage: test
  needs: [generate-config]
  trigger:
    include:
      - artifact: generated-ci.yml
        job: generate-config
    strategy: depend
```

## 72: What is a multi-project pipeline with trigger:project?

A multi-project pipeline is a pipeline in one project that starts a pipeline in another project. The trigger job names the project path and the branch, and it can pass variables to the downstream pipeline. This is useful when a library release should start the test pipelines of the projects that use it. The downstream pipeline appears as a separate pipeline with its own status.

```yaml
trigger-app-tests:
  stage: deploy
  trigger:
    project: my-group/web-app
    branch: main
    strategy: depend
```

## 73: What does trigger:strategy: depend do?

With `strategy: depend`, the trigger job waits for the downstream pipeline to finish and takes its result. If the child or downstream pipeline fails, the trigger job fails too, so the parent pipeline shows the real result. Without it, the trigger job succeeds as soon as the downstream pipeline is created.

## 74: How do you use a service container such as Postgres in a job?

The `services` keyword starts one or more extra containers that run next to the job container. The job reaches them by the service name, such as `postgres`, on the host. Services are common for databases and message brokers in integration tests. Set the database settings with variables, and the service image needs to be ready before the job script runs.

```yaml
integration-tests:
  image: node:22
  services:
    - name: postgres:16
      alias: db
  variables:
    POSTGRES_DB: app_test
    POSTGRES_USER: app
    POSTGRES_PASSWORD: secret
    DATABASE_URL: postgres://app:secret@db:5432/app_test
  script:
    - npm ci
    - npm run test:integration
```

## 75: How does a job get artifacts from earlier jobs?

By default, a job downloads the artifacts of every job in the earlier stages. If a job uses `needs`, it downloads the artifacts of the jobs it names, even when they are in the same or a later stage than its own. You can turn off the download with `dependencies: []` or `needs` with `artifacts: false`. Artifacts from a previous pipeline are not downloaded unless you use `needs:project` with the right ref.

## 76: What is the dotenv report?

The dotenv report is an artifact type that passes variables from one job to later jobs in the same pipeline. The job writes a file with `KEY=value` lines and declares it with `artifacts:reports:dotenv`. The variables appear in later jobs as normal variables. It is a simple way to pass a version number or an image tag from a build job to a deploy job.

```yaml
build:
  script:
    - echo "APP_VERSION=1.4.$CI_PIPELINE_IID" > build.env
  artifacts:
    reports:
      dotenv: build.env

deploy:
  needs: [build]
  script:
    - echo "Deploying version $APP_VERSION"
```

## 77: What is artifacts:reports:junit?

The JUnit report artifact tells GitLab to read a JUnit XML file from a test run. GitLab shows the test count, the failures and the timing in the pipeline and in the merge request. Most test runners can write this format, and the file is kept as a report even when the job fails, if you set `when: always` on the artifact.

```yaml
unit-tests:
  script:
    - npm ci
    - npx jest --ci --reporters=default --reporters=jest-junit
  artifacts:
    when: always
    reports:
      junit: junit.xml
```

## 78: What are cache:key and cache:key:files?

`cache:key` names the cache. A fixed key such as `default` shares one cache across all branches. A key based on the branch, such as `$CI_COMMIT_REF_SLUG`, keeps a separate cache for each branch. `cache:key:files` builds the key from the hash of one or more files, such as `package-lock.json`, so the cache changes when dependencies change.

```yaml
test:
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - .npm/
  script:
    - npm ci --cache .npm --prefer-offline
    - npm test
```

## 79: What is cache:policy?

`cache:policy` controls whether a job reads the cache, writes it or both. `pull` only downloads the cache, which is useful for jobs that only need the packages. `push` only uploads it, which suits a job that builds the cache. `pull-push` is the default. Read-only jobs with `pull` avoid overwriting the cache with partial data from a failed run.

## 80: What is the difference between cache and artifacts for node_modules?

Use a cache for `node_modules` or a package store when you want later pipelines to run faster. A cache can be missing, so the job must run `npm ci` when it is empty. Use artifacts when a later job in the same pipeline needs the exact installed files, such as a build job that passes its output along. Mixing them up often leads to slow pipelines or to deploys that use stale dependencies.

## 81: How do you cache npm packages in a Node.js job?

Point npm's cache at a folder inside the project, add that folder to the job's cache paths, and use the lock file as the key. The job installs with `npm ci`, which reads `package-lock.json` exactly, and `--prefer-offline` uses the cached packages when they exist. Keep `node_modules` out of the cache unless the build step is slow to recreate it.

```yaml
default:
  image: node:22

test:
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - .npm/
  script:
    - npm ci --cache .npm --prefer-offline
    - npm test
```

## 82: How do you write a job that builds and tests a Node.js app?

Use an image with the right Node.js version, install dependencies with `npm ci`, and then run the build and the tests in separate steps. Save the build output as an artifact so a deploy job can use it. Keep the commands simple, since each command that fails stops the job and makes the cause easy to find in the log.

```yaml
stages: [build, test]

build:
  stage: build
  image: node:22
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 week

test:
  stage: test
  image: node:22
  script:
    - npm ci
    - npm test
```

## 83: What is the environment keyword and what are deployment tiers?

The `environment` keyword names the target of a deploy job, and GitLab records each deployment against it. Each environment can have a `deployment_tier`, such as `production`, `staging`, `testing` or `development`. The tier helps GitLab group environments in the UI and apply the right policies. The `name` should be simple and stable, such as `staging`, so the history stays in one place.

## 84: What are review apps and how are they set up?

A review app is a temporary environment for a merge request. You create it with an environment whose name includes the branch or the merge request, and you set `on_stop` to a job that tears it down. `auto_stop_in` removes the environment after a set time if nobody closes it. Review apps let reviewers test changes in a live copy of the app.

```yaml
review:
  stage: deploy
  script:
    - ./scripts/deploy-review.sh $CI_COMMIT_REF_SLUG
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_COMMIT_REF_SLUG.review.example.com
    on_stop: stop-review
    auto_stop_in: 2 days
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

stop-review:
  stage: deploy
  script:
    - ./scripts/destroy-review.sh $CI_COMMIT_REF_SLUG
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
  when: manual
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

## 85: What is the resource_group keyword?

`resource_group` makes sure only one job in the group runs at a time, even across pipelines. GitLab queues the others until the running job ends. This is the usual way to stop two deploys from touching the same environment at once. The value is a name you choose, such as `production-deploy`.

```yaml
deploy-production:
  stage: deploy
  resource_group: production
  script:
    - ./scripts/deploy.sh production
  environment:
    name: production
```

## 86: What are protected variables?

A protected variable is available only to pipelines that run on protected branches or protected tags. It is the right place to keep credentials for production deploys, because a feature branch cannot read it. You set the flag in the variable's settings, and the job fails to find the value when the branch is not protected. Combine protected variables with protected branches for a clear boundary.

## 87: What are masked and file-type variables?

Masked variables hide their value in job logs. A file-type variable writes its value to a temporary file and stores the file path in the variable, which is useful for certificates, SSH keys and kubeconfig files. Masking works only for values that match GitLab's rules, so do not rely on it for complex values such as multi-line files. File-type variables avoid putting the whole key in the environment.

## 88: What is the environment scope of a variable?

Each variable has an environment scope, which is `*` by default and means all environments. You can set it to a name such as `production` so the variable is available only to jobs that deploy to that environment. This lets you keep one variable name with different values for staging and production. The scope is set in the variable's settings in the project or group.

## 89: What is interruptible and how does it cancel redundant pipelines?

`interruptible: true` marks a job as safe to cancel. When a new pipeline starts on the same branch, GitLab cancels any running jobs that are interruptible, so the old pipeline stops using runners. This is useful for test and lint jobs. Set it on jobs that are safe to repeat, and leave it off for deploy jobs and jobs that change external state.

## 90: How do merge request pipelines differ from merged results pipelines?

A merge request pipeline tests the source branch alone. A merged results pipeline tests the result of merging the source branch into the target branch, which shows problems that only appear after the merge. GitLab creates the merged result commit on a temporary ref. You enable it through the merge request pipeline rules and the project's merge request settings.

## 91: What is a merge train?

A merge train is a queue for merge requests. When a merge request joins the train, GitLab runs a pipeline on the merged result of that request and the requests ahead of it. If the pipeline passes, GitLab merges the request into the target branch. This prevents a race where two passing merge requests break the branch when they are merged one after another.

## 92: Which variables describe a merge request pipeline?

Useful variables include `CI_MERGE_REQUEST_IID` (the merge request number), `CI_MERGE_REQUEST_SOURCE_BRANCH_NAME`, `CI_MERGE_REQUEST_TARGET_BRANCH_NAME`, `CI_MERGE_REQUEST_EVENT_TYPE` (for example `detached`, `merged_result` or `merge_train`) and `CI_OPEN_MERGE_REQUESTS`. Use them in `rules` to run different jobs for merge requests, merged results and merge trains.

## 93: How do you pick between shell, Docker and Kubernetes executors?

The shell executor is the simplest, but jobs share the host, so state can leak between runs. The Docker executor gives each job a clean container and is a good default for most teams. The Kubernetes executor runs jobs as pods and fits clusters that already have autoscaling. Choose by the trade-off between isolation, setup effort and how much control you need over the machines.

## 94: How do you build a Docker image inside a job with docker:dind?

Docker-in-Docker runs a Docker daemon as a service, and the job talks to it over TCP. The job image is `docker`, and the service is `docker:dind`. This lets the job run `docker build` and `docker push`. The runner must allow privileged containers for this setup, and you should review that choice for security.

```yaml
build-image:
  image: docker:27
  services:
    - docker:27-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
```

## 95: How do you push an image to the GitLab Container Registry?

Log in with the predefined variables `CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD` and `CI_REGISTRY`, and then build and push the image under `CI_REGISTRY_IMAGE`. The job token is enough for the project's own registry, so you do not need a personal token. Tag the image with the commit SHA so each build is easy to trace back to its code.

```yaml
push-image:
  image: docker:27
  services:
    - docker:27-dind
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

## 96: How does retry:when limit which failures are retried?

`retry:when` is a list of failure reasons that can trigger a retry, such as `runner_system_failure`, `stuck_or_timeout_failure`, `api_failure` or `script_failure`. If the failure reason is not in the list, the job is not retried. Use a narrow list for infrastructure problems, and keep `script_failure` out of it unless the tests are known to be flaky.

## 97: What are job hooks?

Job hooks are keys that run commands at fixed points in a job's life, such as before the source is fetched. The `hooks` keyword is the place for these settings. They are useful for steps such as cleaning a shared runner's workspace, but most pipelines never need them. Check the current keyword reference before you use one, because the names of the hook points change between GitLab versions.

## 98: How do you add the GitLab security scanning templates?

Include the template file in the `include` list, for example `Security/SAST.gitlab-ci.yml` or `Security/Secret-Detection.gitlab-ci.yml`. The template adds scanning jobs that run in the pipeline and write reports. Some scanners need a higher GitLab tier, and some need certain languages in the project. Add the templates first in a test project and read the job logs before you rely on them.

```yaml
include:
  - template: Security/SAST.gitlab-ci.yml
  - template: Security/Secret-Detection.gitlab-ci.yml
```

## 99: How do you show a SAST report in the merge request?

The security templates already write their reports. If you write your own scanner, set `artifacts:reports:sast` to the JSON file it produces, in the GitLab security report format. GitLab reads the file and shows new findings in the merge request widget. Without the report artifact, the scanner output shows only in the job log.

```yaml
custom-scan:
  stage: test
  script:
    - ./scripts/scan.sh > gl-sast-report.json
  artifacts:
    reports:
      sast: gl-sast-report.json
```

## 100: How do you create a release with the release keyword?

The `release` keyword creates a release in the GitLab project from a job. You set the tag, the name, the description and the assets. The job usually runs on tag pipelines only, so each release matches a version tag. The release uses the tag name and the release notes that you pass in, so generate the notes in an earlier job or from a file.

```yaml
release:
  stage: deploy
  image: registry.gitlab.com/gitlab-org/release-cli:latest
  rules:
    - if: $CI_COMMIT_TAG
  script:
    - echo "Creating release for $CI_COMMIT_TAG"
  release:
    tag_name: $CI_COMMIT_TAG
    name: "Release $CI_COMMIT_TAG"
    description: "Automated release for $CI_COMMIT_TAG"
```

# Advanced Questions (101-150)

## 101: How does GitLab decide which jobs can start at the same time?

GitLab builds the pipeline graph from stages and `needs`, then it moves each job into a queue for its tags. A job starts only when its dependencies are done, a runner with matching tags is free, and the project and instance limits allow it. Runners have a `concurrent` setting that caps how many jobs one runner process handles. Waiting jobs usually show a pending status until one of those limits clears.

## 102: How do runner concurrency settings interact?

The `concurrent` value in the runner's config file is the global limit for that runner process. Each registered runner entry can also have its own `limit`, which caps the jobs for that entry. Docker or Kubernetes executors add their own limits, such as the number of containers or pods. The lowest limit wins, so a jobs queue can grow even when the runner host looks idle.

## 103: How do id_tokens let a job log in to a cloud provider without stored keys?

A job declares an `id_tokens` block with an audience, and GitLab gives the job a short-lived OIDC JSON Web Token signed for that audience. The job sends the token to the cloud provider, which checks the signature and claims, such as the project path and the ref. The provider then returns temporary credentials. This removes long-lived access keys from CI variables.

```yaml
deploy:
  stage: deploy
  id_tokens:
    AWS_TOKEN:
      aud: https://sts.amazonaws.com
  script:
    - >
      aws sts assume-role-with-web-identity
      --role-arn "$AWS_ROLE_ARN"
      --role-session-name "ci-$CI_JOB_ID"
      --web-identity-token "$AWS_TOKEN"
      --duration-seconds 900
```

## 104: How do you use id_tokens with the secrets keyword?

The `secrets` keyword fetches values from an external secret store, such as HashiCorp Vault, and exposes them as variables in the job. When the job has one ID token, `secrets` uses it by default. When it has more than one, you name the token to use with the `token` key. The provider must trust the GitLab issuer, and its claims must match the project and branch you expect.

```yaml
read-secret:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://vault.example.com
  secrets:
    DATABASE_PASSWORD:
      vault: prod/db/password@ops
      token: $VAULT_ID_TOKEN
  script:
    - echo "Password length is ${#DATABASE_PASSWORD}"
```

## 105: How do protected variables and environments protect production deploys?

Protected variables make the production credential visible only to protected refs. Environments give the deploy a name, and you can restrict who can deploy to an environment with protected environment rules. Together they stop a feature branch from using production keys, and they stop a non-approved user from starting a deploy. Approvals on manual jobs add a human check on top of these settings.

## 106: How do you secure pipelines that run code from untrusted merge requests?

Merge requests from forks can carry code that tries to read secrets or change the pipeline. Keep secrets in protected variables that only protected refs can read, and avoid running privileged jobs on fork pipelines. Limit `CI_JOB_TOKEN` access with the job token scope, use the minimum permissions in any token, and run scans on the merged result before a human approves. Treat every script in the repository as code that could be hostile.

## 107: What is the job token scope (allowlist)?

Each project has a list of other projects that its job tokens can access. By default, a job token can reach projects in the same group or on the allowlist. This limits what a compromised job can read or write. When a pipeline needs a second project, you add that project to the allowlist of the first project and keep the list short.

## 108: How do parent-child, multi-project and needs compare for a monorepo?

Parent-child pipelines keep one repository and one trigger, and they let each part of the repo run its own jobs. Multi-project pipelines link separate repositories and their release cycles, with each team owning its pipeline. `needs` inside one pipeline works best when the jobs are all in the same configuration. Pick the layout based on who owns the code, how often each part changes and how much you want the parts to move together.

## 109: How would you build a dynamic child pipeline for a monorepo?

A parent job runs a script that reads the changed folders and writes a YAML file with jobs only for those folders. The parent passes that file as an artifact to a `trigger:include` in a child pipeline. This way the pipeline contains only the work that the change needs. The generator must be simple and tested, because a wrong YAML file fails the child pipeline in a confusing way.

## 110: What are the costs of a dynamic pipeline?

A dynamic pipeline adds an extra job before the real work starts, and the generated YAML can be hard to read in the UI. Debugging needs the generated file, so keep it as an artifact and link to it in the job log. The generator also becomes code that must be tested and reviewed. Use it when the static config becomes too large or too slow, not as a default.

## 111: How do include, rules and workflow decide the final pipeline?

GitLab first resolves `include` and merges all files into one configuration, then applies `extends` and `!reference`. `workflow:rules` runs next and decides whether the pipeline exists. Job-level `rules` decide which jobs are added. A job with no matching rule does not exist, so `needs` on it can fail the pipeline. Check the pipeline editor's expanded view when a job disappears.

## 112: How do you version and test CI/CD components?

Store each component in its own project and tag each release with a semantic version. Test the component in a separate project that includes it, with a pipeline that runs the component with several input sets. Use the catalog to publish stable versions, and keep a changelog so consumers can plan upgrades. Pin consumers to exact versions, and let them move to the next release on purpose.

## 113: How does resource_group interact with deployments and rollbacks?

`resource_group` queues jobs that share the same name, so two deploys to production cannot overlap. A rollback that uses the same group waits for a running deploy to finish, which is the right behavior. Make sure the rollback job does not skip the group, or it can change the environment while another deploy is running. Pair the group with the environment name to make the intent obvious.

## 114: How do you design canary or blue-green deploys with environments?

Create separate environments for the old and new versions, or use a single environment with a percentage rollout managed by the platform. Each step is a job that uses `needs` to wait for the health check of the previous step. A manual gate before full traffic lets a person decide when to proceed. Store the traffic controls in the deploy script, and keep the rollback job ready, using the last successful artifact or image tag.

## 115: How do you speed up a slow pipeline?

Start by looking at the critical path in the pipeline graph and move the longest chain to the front. Use `needs` to remove waits between stages, and `interruptible` for redundant runs. Cut the image and package download time with a good cache key and fallback keys, and use `parallel` for large test suites. Split jobs by `rules:changes` in monorepos so unchanged parts do not run.

## 116: How do you configure a distributed cache on a runner?

Shared runners often run on several hosts, so a local cache helps only one host. GitLab Runner can store the cache in an S3-compatible bucket through the `[runners.cache]` section of its config file. You set the bucket, the region, the access keys and the adapter type. All runners that point to the same bucket then share the cache, which fixes misses on new hosts.

## 117: What are the trade-offs of running jobs on Kubernetes?

The Kubernetes executor gives you autoscaling, resource limits and a familiar platform for ops teams. You must manage the pod security, the service account and the cluster network, and you should give each job only the access it needs. Cold starts and image pulls can slow short jobs. Node pools, image caches and resource requests are the main levers for cost and speed.

## 118: What are the security risks of privileged Docker builds?

Privileged mode gives a container nearly the same access as the host, so a job that runs `docker:dind` can escape the container. Limit it to runners that build images, keep those runners separate from deploy runners, and never share them with untrusted fork pipelines. Rootless builders such as kaniko or buildah avoid the Docker daemon, which lowers the risk, but they have their own limits and features.

## 119: How does autoscaling with the Docker Autoscaler work?

The Docker Autoscaler runs a runner that creates and removes machines on a cloud provider or a virtualization platform based on the job queue. It keeps a pool of idle machines and scales the pool up and down. You set the minimum and maximum machine counts and the idle time. The approach fits teams that want autoscaling without operating a Kubernetes cluster.

## 120: How do you handle flaky tests in a pipeline?

Start by reporting the test results with a JUnit report, so the flaky tests can be found over time. Use `retry:when` with `script_failure` only for test jobs that are known to be flaky, and cap the retries to one or two. Move the known flaky tests to a separate job with `allow_failure: true` while you fix them. A retry hides the problem but does not solve it, so track the count.

## 121: Why does a pipeline job stay pending?

A pending job has no free runner that matches its tags, or the runner is at its concurrency limit, or the project has reached its minute quota. Check the job's tags against the runner's tags, the runner's online status and its concurrent limit. A `when: manual` job waits by design, and a job waiting on `needs` waits for its dependencies. The job page usually names the reason.

## 122: How do you debug a job with CI_DEBUG_TRACE?

Set the variable `CI_DEBUG_TRACE` to `true` for one pipeline, and GitLab prints every command and the variables that the runner uses. It is useful for finding the exact command that failed, and for seeing how a value was expanded. The trace also prints variable values, including secrets that are not masked, so use it only on private pipelines and remove the variable when you finish.

## 123: How does masking work and what are its limits?

Masking replaces matching values with `[MASKED]` in the job log. It works on the exact text of the value and only for values that match the masking rules. A secret printed in a different encoding, such as base64, or split across lines, is not masked. Masking is a safety net, so do not print secrets in the first place, and do not pass them to commands that echo their arguments.

## 124: How do you rotate CI secrets without breaking the pipelines?

Create the new secret first, add it under a new variable name or a new environment scope, and deploy a change that uses it. After the new value works in every pipeline, remove the old one. For OIDC, the cloud trust policy can accept both the old and new claims during the switch. Keep a record of which pipelines use each secret, which helps with cleanup.

## 125: How do security scanning templates fit into a compliance workflow?

The scanning templates add SAST, secret detection, dependency scanning and container scanning jobs to the pipeline. Their reports show in the merge request, and security policies can require approval when a finding appears. Pipeline execution policies can add required jobs to every project in a group. Use policies for rules that must hold, and keep the project pipeline simple for the developers who use it.

## 126: How do compliance pipelines differ from normal pipelines?

A compliance pipeline is a configuration owned by a group or platform team. It is applied to projects in a compliance framework, and project owners cannot remove the jobs it adds. It is useful when some checks, such as a license scan or a required security job, must run everywhere. This feature needs a higher GitLab tier, so check the current pricing page before you plan on it.

## 127: How do you avoid dependency cycles across multi-project pipelines?

Two projects that trigger each other can start an endless loop, or each can wait on the other. Keep the trigger direction one-way, such as a library project that triggers the app's tests and not the other way round. Use `needs:project` for artifacts only, and avoid circular `needs` across projects. Record the graph of project links in the team docs, so a new trigger is reviewed for loops.

## 128: How do you run a release pipeline from semantic version tags?

Use a tag pipeline with `rules` that match a version pattern, such as `$CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/`. The job builds the artifacts, publishes them to the registry, and creates the release with the `release` keyword. Generate the changelog from commit messages or merge request titles. Protect the tag pattern, so only maintainers can create a release tag.

## 129: What happens during the life of a job on a runner?

The runner prepares the job, fetches the Git source, restores the cache and downloads artifacts from the jobs it depends on. Then it runs `before_script`, `script` and `after_script`, and uploads new artifacts and caches. Each step can fail, and the failure reason is recorded on the job. Knowing the order helps explain why an artifact is missing or why a cache did not apply.

## 130: How do you control artifact storage and cost?

Artifacts count toward storage, and large or old files add up fast. Keep only what later jobs need, set `expire_in` to a short window, and avoid storing `node_modules` as an artifact. Use `artifacts:when: on_failure` for logs that matter only when a job fails. Check the storage usage page for the project and clean up old artifacts with the API or the retention settings.

## 131: How do you write an idempotent deploy job?

An idempotent deploy produces the same result when it runs twice. Use an immutable image tag from the commit SHA, pass the version through a dotenv artifact, and let the platform apply only the changes it needs. Protect the job with `resource_group`, and do not use `retry` for deploys unless the script handles a partial run. Log the version that was deployed, so an operator can confirm the state.

## 132: How does the GitLab agent for Kubernetes avoid storing cluster credentials in CI?

The GitLab agent for Kubernetes runs inside the cluster and connects out to GitLab. The CI job uses the agent through a context name, so the cluster credentials never enter CI variables. You set permissions in the agent configuration, and the job can only do what that configuration allows. This reduces the risk of leaking a cluster admin token from a pipeline log.

## 133: How do you trigger a downstream pipeline with variables and wait for it?

Use `trigger:project` with `strategy: depend` and pass the values with `variables` in the trigger block. The downstream project reads them as normal CI variables. Waiting on the result keeps the parent pipeline honest. Check the downstream project's permissions, because the trigger runs under the user or job that started it.

```yaml
trigger-api-deploy:
  stage: deploy
  variables:
    APP_VERSION: $CI_COMMIT_TAG
    DEPLOY_ENV: staging
  trigger:
    project: my-group/api-deploy
    branch: main
    strategy: depend
```

## 134: How do you test a .gitlab-ci.yml change before it reaches the main branch?

Push the change to a branch in a test project or a feature branch, and use the pipeline editor's preview to read the expanded config. Use the CI lint API with the same content to check syntax. Run a short pipeline with `workflow:rules` set to a debug branch pattern, so the change is safe to try. Keep the change small, so a bad push is easy to spot in the logs.

## 135: How would you build a full Node.js pipeline with tests, coverage and reports?

Build the app, run unit tests with a JUnit report and a coverage regex, and run the integration tests against a Postgres service. Lint and type checks run in parallel with the tests. Upload the build output as an artifact, and publish only from the default branch. Here is a simple pipeline that follows that shape.

```yaml
default:
  image: node:22
  interruptible: true

stages: [install, verify, build]

install:
  stage: install
  script:
    - npm ci --cache .npm --prefer-offline
  cache:
    key:
      files: [package-lock.json]
    paths: [.npm/]

unit-tests:
  stage: verify
  needs: [install]
  script:
    - npm test -- --ci --reporters=default --reporters=jest-junit
  artifacts:
    when: always
    reports:
      junit: junit.xml
  coverage: '/All files\s*\|\s*([\d.]+)/'

integration-tests:
  stage: verify
  needs: [install]
  services:
    - name: postgres:16
      alias: db
  variables:
    POSTGRES_PASSWORD: secret
    DATABASE_URL: postgres://postgres:secret@db:5432/postgres
  script:
    - npm run test:integration

build:
  stage: build
  needs: [unit-tests, integration-tests]
  script:
    - npm run build
  artifacts:
    paths: [dist/]
    expire_in: 1 week
```

## 136: How do you run tests only for the services that changed in a monorepo?

Give each service its own job with a `rules:changes` list that covers its folder and any shared folder it uses. Add a shared job that runs for changes in the root config files. Use `parallel:matrix` only when the services share the same job shape. Test the rules with a change to each folder, because a missing path in the list is an easy mistake that skips real tests.

## 137: How do you roll back a production deploy in GitLab?

Keep the previous version as an immutable image tag or a stored artifact, and create a rollback job that deploys that version. Run it as a manual job on the production environment, and protect it with the same `resource_group` as the deploy. GitLab's environment page can start a rollback to a previous deployment in some setups. Record who rolled back and why in the job log or the release notes.

## 138: How do you clean up a review app when a merge request closes?

Set `on_stop` on the review environment to a stop job. GitLab runs that job when the merge request is merged or closed, and the stop job removes the infrastructure. `auto_stop_in` covers the case where nobody closes the request, since it stops the environment after the set time. Make the stop job idempotent, so a second run does nothing harmful.

## 139: How do you split a long test suite across many jobs and merge the reports?

Use `parallel` to run several copies, and let each copy write its own JUnit file with a unique name. GitLab merges JUnit reports from all jobs in the pipeline into one test view, so you do not need a merge step. Balance the shards by timing, not by file count, using the stored timing data from earlier runs. The shard script must pick the same tests every time for a given node index.

## 140: How do you publish an npm package from CI without a long-lived token?

Store the npm token as a protected and masked variable, so only tag pipelines on protected tags can read it. Write it to `.npmrc` in a `before_script` step, and publish only from a tag pipeline that passed the tests. Check whether your registry supports trusted publishing with OIDC, which removes the stored secret entirely. Keep the publish job in a separate stage with a `rules` entry for version tags.

```yaml
publish:
  stage: deploy
  image: node:22
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
  before_script:
    - echo "//registry.npmjs.org/:_authToken=${NPM_TOKEN}" > .npmrc
  script:
    - npm ci
    - npm publish --access public
```

## 141: How do you publish a Node.js static site with GitLab Pages?

Build the site in a job, move the output to `public`, and save that folder as an artifact. The `pages` job runs on the default branch, and GitLab serves the artifact at the project's Pages URL. For a custom domain, add the domain in the project settings and set up the DNS records and the TLS certificate. Preview builds for merge requests can use a Pages job too, when the platform supports it.

## 142: How do you choose between an autoscaling runner, a Kubernetes runner and fixed machines?

Fixed machines are simple and cheap when the load is steady, but they sit idle at night and queue at peak times. Kubernetes runners fit when the cluster already runs the other workloads, and they scale with the pods. Docker Autoscaler fits when you want machine pools without a cluster. Compare the cost of idle capacity, the queue time for developers and the effort of keeping each setup patched.

## 143: How do you stop secrets from leaking in fork pipelines?

Fork merge requests run in the upstream project with the fork's code, so the pipeline must not expose protected or production secrets to them. Configure the project so fork pipelines do not receive secrets, and make deploy jobs run only on protected refs in the upstream project. Review any script that prints environment variables, and keep pull requests from forks away from runners that have access to internal networks.

## 144: Why do cache keys per branch cause misses, and how do fallback keys help?

A cache key with the branch name is a separate cache for each branch, so a new branch starts with an empty cache. `cache:fallback_keys` lets a job restore a cache from another key when the main key is missing, which means a new branch can start from the default branch cache. The job still installs what is missing, so the fallback is a speed boost, not a correctness guarantee.

```yaml
test:
  cache:
    key: $CI_COMMIT_REF_SLUG
    fallback_keys:
      - main
    paths:
      - .npm/
  script:
    - npm ci --cache .npm --prefer-offline
    - npm test
```

## 145: How do optional needs and allow_failure affect failure propagation?

`allow_failure` stops a job's failure from blocking later stages, but the next stage still sees the failure in the pipeline graph. `needs:optional` lets a job run when a needed job does not exist, which helps with rules that select different jobs. Used together, they can hide real problems, so define the expected state of each job clearly, and alert on a green pipeline that has many failed optional jobs.

## 146: How do you measure pipeline health over time?

GitLab keeps pipeline and job data, and you can read it through the REST and GraphQL APIs. The UI shows pipeline analytics, such as success rate and duration, and it can show deployment frequency and lead time in the DORA views. Export the data to a dashboard if your team needs trends across many projects. Track the queue time, the duration of the slowest job and the flake rate, because these show problems early.

## 147: How does GitLab CI compare with GitHub Actions?

Both run jobs from YAML files on runners, and both support environments, artifacts and caches. GitLab uses stages and `needs` for the graph, `include` and components for reuse, and a built-in registry and environments in the same product. GitHub Actions uses workflows, jobs and steps, with reusable workflows and actions for reuse. The concepts map well, but the keyword names and the reuse model differ, so a migration needs a rewrite of the YAML.

## 148: Why do some pipelines end up with no jobs to run?

If every job's `rules` evaluate to false, GitLab cannot create a useful pipeline, and it reports that there are no jobs to run. Some teams add a `workflow:rules` entry so such pushes create no pipeline at all, instead of an empty one. Check the conditions for the default branch, the merge request events and the tags, and test each path with a sample push. A catch-all rule at the end of the list can hide bugs, so use it carefully.

## 149: How do jobs in one project use artifacts from a different ref or an old pipeline?

Use `needs:project` with the `ref` and the job name, and the job downloads artifacts from the latest successful run of that job on the ref. To use a specific pipeline, you can fetch the artifact through the API with a known job ID. This is a design choice with a cost: the producer and the consumer must agree on the file names and the format. Add a version to the artifact, and fail the consumer job with a clear message when it is missing.

## 150: How would you design a pipeline for many environments with inputs, a matrix and protected deploys?

Put the shared build and test jobs in a component with `spec:inputs` for the Node.js version and the test command. Call the component once per supported version from the project's `include` list, or let a child pipeline generate those jobs, and use `needs` so the deploy waits for every build and test job. Deploys use one job per environment with `environment`, `resource_group` and `rules` that limit production to protected tags, plus a manual gate. Protected variables hold each environment's credentials, and the pipeline is pinned to an exact component version so upgrades are deliberate.
