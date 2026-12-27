# CircleCI Interview Questions and Answers

_Last updated: December 9, 2026_

150 CircleCI interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target CircleCI cloud and configuration version 2.1, including orbs, dynamic configuration, executors and workflows. The sample app is a Node.js API called `orders-api`, and config examples use YAML.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is CircleCI?](#1-what-is-circleci)
- [2: Where does the CircleCI configuration file live?](#2-where-does-the-circleci-configuration-file-live)
- [3: What is a pipeline in CircleCI?](#3-what-is-a-pipeline-in-circleci)
- [4: What is a job?](#4-what-is-a-job)
- [5: What is a step?](#5-what-is-a-step)
- [6: What is a workflow?](#6-what-is-a-workflow)
- [7: What does the checkout step do?](#7-what-does-the-checkout-step-do)
- [8: What does version: 2.1 mean at the top of a config file?](#8-what-does-version-21-mean-at-the-top-of-a-config-file)
- [9: What is a run step?](#9-what-is-a-run-step)
- [10: Show a minimal CircleCI config for a Node.js API.](#10-show-a-minimal-circleci-config-for-a-nodejs-api)
- [11: What is a Docker image used for in CircleCI?](#11-what-is-a-docker-image-used-for-in-circleci)
- [12: What is the cimg namespace?](#12-what-is-the-cimg-namespace)
- [13: What is the docker executor?](#13-what-is-the-docker-executor)
- [14: What is the machine executor?](#14-what-is-the-machine-executor)
- [15: What is the macos executor?](#15-what-is-the-macos-executor)
- [16: What does resource_class do?](#16-what-does-resource_class-do)
- [17: What is the parallelism key?](#17-what-is-the-parallelism-key)
- [18: What is a context in CircleCI?](#18-what-is-a-context-in-circleci)
- [19: How do you add a context to a job?](#19-how-do-you-add-a-context-to-a-job)
- [20: What is the difference between a project environment variable and a context variable?](#20-what-is-the-difference-between-a-project-environment-variable-and-a-context-variable)
- [21: What is the requires key used for?](#21-what-is-the-requires-key-used-for)
- [22: What is the filters key in a workflow?](#22-what-is-the-filters-key-in-a-workflow)
- [23: Does CircleCI run workflows for tags by default?](#23-does-circleci-run-workflows-for-tags-by-default)
- [24: What is an approval job?](#24-what-is-an-approval-job)
- [25: What does the store_test_results step do?](#25-what-does-the-store_test_results-step-do)
- [26: What does the store_artifacts step do?](#26-what-does-the-store_artifacts-step-do)
- [27: What is a cache in CircleCI?](#27-what-is-a-cache-in-circleci)
- [28: What are the save_cache and restore_cache steps?](#28-what-are-the-save_cache-and-restore_cache-steps)
- [29: How do you build a cache key from a lock file?](#29-how-do-you-build-a-cache-key-from-a-lock-file)
- [30: What is a workspace?](#30-what-is-a-workspace)
- [31: What does persist_to_workspace need?](#31-what-does-persist_to_workspace-need)
- [32: What does attach_workspace do?](#32-what-does-attach_workspace-do)
- [33: What is the difference between a cache and a workspace?](#33-what-is-the-difference-between-a-cache-and-a-workspace)
- [34: What is an environment variable set with the environment key?](#34-what-is-an-environment-variable-set-with-the-environment-key)
- [35: Which built-in environment variables does CircleCI provide?](#35-which-built-in-environment-variables-does-circleci-provide)
- [36: How does a script check whether it runs on the main branch?](#36-how-does-a-script-check-whether-it-runs-on-the-main-branch)
- [37: What is the working_directory key?](#37-what-is-the-working_directory-key)
- [38: What is a CircleCI orb?](#38-what-is-a-circleci-orb)
- [39: How do you import an orb?](#39-how-do-you-import-an-orb)
- [40: How do you call a command from an orb?](#40-how-do-you-call-a-command-from-an-orb)
- [41: What does the commands key do?](#41-what-does-the-commands-key-do)
- [42: What does the jobs key do at the top level of a config?](#42-what-does-the-jobs-key-do-at-the-top-level-of-a-config)
- [43: What does the executors key do?](#43-what-does-the-executors-key-do)
- [44: What is a Docker Hub rate limit problem in CircleCI and how is it handled?](#44-what-is-a-docker-hub-rate-limit-problem-in-circleci-and-how-is-it-handled)
- [45: How do you set a Docker registry login for a private image?](#45-how-do-you-set-a-docker-registry-login-for-a-private-image)
- [46: What is the when key in a step?](#46-what-is-the-when-key-in-a-step)
- [47: What are the values of the when key on steps?](#47-what-are-the-values-of-the-when-key-on-steps)
- [48: How do you run a command in the background so a later step can use it?](#48-how-do-you-run-a-command-in-the-background-so-a-later-step-can-use-it)
- [49: What is the difference between npm install and npm ci in a CI job?](#49-what-is-the-difference-between-npm-install-and-npm-ci-in-a-ci-job)
- [50: What does a failing job mean in a workflow?](#50-what-does-a-failing-job-mean-in-a-workflow)

### Moderate Questions (51-100)

- [51: How do parameters work in a reusable job?](#51-how-do-parameters-work-in-a-reusable-job)
- [52: What parameter types does CircleCI support?](#52-what-parameter-types-does-circleci-support)
- [53: What is the difference between a job parameter and a pipeline parameter?](#53-what-is-the-difference-between-a-job-parameter-and-a-pipeline-parameter)
- [54: How do you trigger a pipeline with a parameter through the API?](#54-how-do-you-trigger-a-pipeline-with-a-parameter-through-the-api)
- [55: What does when do in a workflow?](#55-what-does-when-do-in-a-workflow)
- [56: What are commands in the CircleCI config?](#56-what-are-commands-in-the-circleci-config)
- [57: What is an executor parameter?](#57-what-is-an-executor-parameter)
- [58: What is the purpose of the matrix key?](#58-what-is-the-purpose-of-the-matrix-key)
- [59: How do you pass a value from one job to another job in a different workflow?](#59-how-do-you-pass-a-value-from-one-job-to-another-job-in-a-different-workflow)
- [60: What are pipeline values?](#60-what-are-pipeline-values)
- [61: How do you run a workflow only on a schedule?](#61-how-do-you-run-a-workflow-only-on-a-schedule)
- [62: What is the type: approval key on a job?](#62-what-is-the-type-approval-key-on-a-job)
- [63: How can you limit who can approve a deployment?](#63-how-can-you-limit-who-can-approve-a-deployment)
- [64: What does the filters key support in a workflow job?](#64-what-does-the-filters-key-support-in-a-workflow-job)
- [65: What are the flexible requires options?](#65-what-are-the-flexible-requires-options)
- [66: What is circleci config validate used for?](#66-what-is-circleci-config-validate-used-for)
- [67: What is circleci local execute used for?](#67-what-is-circleci-local-execute-used-for)
- [68: How do you run a single job locally with the CLI?](#68-how-do-you-run-a-single-job-locally-with-the-cli)
- [69: What does store_test_results need to show results correctly?](#69-what-does-store_test_results-need-to-show-results-correctly)
- [70: How does test splitting work in CircleCI?](#70-how-does-test-splitting-work-in-circleci)
- [71: What is the --split-by=timings option?](#71-what-is-the---split-bytimings-option)
- [72: What is a dependency installed through an orb command used for?](#72-what-is-a-dependency-installed-through-an-orb-command-used-for)
- [73: How do you pin an orb version safely?](#73-how-do-you-pin-an-orb-version-safely)
- [74: What is the difference between a certified orb and a community orb?](#74-what-is-the-difference-between-a-certified-orb-and-a-community-orb)
- [75: What is a private orb?](#75-what-is-a-private-orb)
- [76: What is an inline orb?](#76-what-is-an-inline-orb)
- [77: What is a dev version of an orb?](#77-what-is-a-dev-version-of-an-orb)
- [78: How do you test changes to an orb before publishing it?](#78-how-do-you-test-changes-to-an-orb-before-publishing-it)
- [79: What does circleci orb pack do?](#79-what-does-circleci-orb-pack-do)
- [80: What does the setup: true key do?](#80-what-does-the-setup-true-key-do)
- [81: How does dynamic configuration work step by step?](#81-how-does-dynamic-configuration-work-step-by-step)
- [82: Why would a team use dynamic configuration?](#82-why-would-a-team-use-dynamic-configuration)
- [83: What is the continuation orb?](#83-what-is-the-continuation-orb)
- [84: What must you do in the project settings for dynamic configuration?](#84-what-must-you-do-in-the-project-settings-for-dynamic-configuration)
- [85: What is a common mistake with continuation/continue?](#85-what-is-a-common-mistake-with-continuationcontinue)
- [86: How do you use the job steps key with the when condition?](#86-how-do-you-use-the-job-steps-key-with-the-when-condition)
- [87: How do you upload logs only when a job fails?](#87-how-do-you-upload-logs-only-when-a-job-fails)
- [88: What is a Docker layer cache in CircleCI?](#88-what-is-a-docker-layer-cache-in-circleci)
- [89: What does setup_remote_docker do?](#89-what-does-setup_remote_docker-do)
- [90: What is the difference between a remote Docker engine and running Docker in the job's container?](#90-what-is-the-difference-between-a-remote-docker-engine-and-running-docker-in-the-jobs-container)
- [91: Why must a Node.js API test bind to all interfaces in some CircleCI setups?](#91-why-must-a-nodejs-api-test-bind-to-all-interfaces-in-some-circleci-setups)
- [92: How do you run a database for integration tests in CircleCI?](#92-how-do-you-run-a-database-for-integration-tests-in-circleci)
- [93: Why might an integration test fail with connection refused right after the database starts?](#93-why-might-an-integration-test-fail-with-connection-refused-right-after-the-database-starts)
- [94: How do you prevent a stuck job from running for hours?](#94-how-do-you-prevent-a-stuck-job-from-running-for-hours)
- [95: What is the environment key on the docker image useful for?](#95-what-is-the-environment-key-on-the-docker-image-useful-for)
- [96: How do you run jobs on self-hosted runners?](#96-how-do-you-run-jobs-on-self-hosted-runners)
- [97: What is the circleci_ip_ranges key?](#97-what-is-the-circleci_ip_ranges-key)
- [98: How do you store deploy keys or SSH keys for a job?](#98-how-do-you-store-deploy-keys-or-ssh-keys-for-a-job)
- [99: What is the retention key used for?](#99-what-is-the-retention-key-used-for)
- [100: Why does a cache not update when a dependency changes?](#100-why-does-a-cache-not-update-when-a-dependency-changes)

### Advanced Questions (101-150)

- [101: How does CircleCI decide which executor and machine runs a job?](#101-how-does-circleci-decide-which-executor-and-machine-runs-a-job)
- [102: How does concurrency affect pipeline throughput?](#102-how-does-concurrency-affect-pipeline-throughput)
- [103: How do you reduce build time for a large monorepo?](#103-how-do-you-reduce-build-time-for-a-large-monorepo)
- [104: How would you design a deploy pipeline with staging and production?](#104-how-would-you-design-a-deploy-pipeline-with-staging-and-production)
- [105: Why should you build the artifact once and promote it, instead of rebuilding for each environment?](#105-why-should-you-build-the-artifact-once-and-promote-it-instead-of-rebuilding-for-each-environment)
- [106: How do you make a workflow idempotent when a job is rerun?](#106-how-do-you-make-a-workflow-idempotent-when-a-job-is-rerun)
- [107: What does "rerun from failed" do, and what is the risk?](#107-what-does-rerun-from-failed-do-and-what-is-the-risk)
- [108: How does max_auto_reruns help, and what should it be used for?](#108-how-does-max_auto_reruns-help-and-what-should-it-be-used-for)
- [109: What is the risk of putting secrets in environment in the config file?](#109-what-is-the-risk-of-putting-secrets-in-environment-in-the-config-file)
- [110: How do contexts restrict access?](#110-how-do-contexts-restrict-access)
- [111: How do you protect production credentials from pull request builds?](#111-how-do-you-protect-production-credentials-from-pull-request-builds)
- [112: What is OIDC in CircleCI and why use it?](#112-what-is-oidc-in-circleci-and-why-use-it)
- [113: How does the job's OIDC token get used with AWS?](#113-how-does-the-jobs-oidc-token-get-used-with-aws)
- [114: What is a pipeline's trigger source and why does it matter?](#114-what-is-a-pipelines-trigger-source-and-why-does-it-matter)
- [115: How do you handle a forked pull request safely?](#115-how-do-you-handle-a-forked-pull-request-safely)
- [116: What is the difference between a pipeline and a workflow in terms of limits and state?](#116-what-is-the-difference-between-a-pipeline-and-a-workflow-in-terms-of-limits-and-state)
- [117: How does the circleci_ip_ranges option interact with self-hosted runners?](#117-how-does-the-circleci_ip_ranges-option-interact-with-self-hosted-runners)
- [118: How do you debug a job that fails only on CircleCI and not locally?](#118-how-do-you-debug-a-job-that-fails-only-on-circleci-and-not-locally)
- [119: What does SSH rerun do?](#119-what-does-ssh-rerun-do)
- [120: How does the run step's shell key matter in a Node.js job?](#120-how-does-the-run-steps-shell-key-matter-in-a-nodejs-job)
- [121: What happens when a job exceeds its timeout?](#121-what-happens-when-a-job-exceeds-its-timeout)
- [122: How do you design config reuse across many repositories?](#122-how-do-you-design-config-reuse-across-many-repositories)
- [123: What is the cost of a large matrix build, and how do you control it?](#123-what-is-the-cost-of-a-large-matrix-build-and-how-do-you-control-it)
- [124: How does the cache key design affect hit rate and storage?](#124-how-does-the-cache-key-design-affect-hit-rate-and-storage)
- [125: What is a trade-off between workspaces and artifacts for passing build output?](#125-what-is-a-trade-off-between-workspaces-and-artifacts-for-passing-build-output)
- [126: How do you write a reusable orb job that accepts a Node.js version parameter?](#126-how-do-you-write-a-reusable-orb-job-that-accepts-a-nodejs-version-parameter)
- [127: What is a good way to test an orb's jobs before a release?](#127-what-is-a-good-way-to-test-an-orbs-jobs-before-a-release)
- [128: How do orb versions interact with breaking changes?](#128-how-do-orb-versions-interact-with-breaking-changes)
- [129: Why is volatile a risky orb version choice?](#129-why-is-volatile-a-risky-orb-version-choice)
- [130: How do dynamic config and pipeline parameters combine for a monorepo?](#130-how-do-dynamic-config-and-pipeline-parameters-combine-for-a-monorepo)
- [131: What are the limits of dynamic configuration?](#131-what-are-the-limits-of-dynamic-configuration)
- [132: How would you debug a generated continuation config?](#132-how-would-you-debug-a-generated-continuation-config)
- [133: What does the circleci tests CLI do besides splitting?](#133-what-does-the-circleci-tests-cli-do-besides-splitting)
- [134: How do you make parallel test runs consistent when test files depend on each other?](#134-how-do-you-make-parallel-test-runs-consistent-when-test-files-depend-on-each-other)
- [135: What is an alternative to parallelism for speeding up a single job?](#135-what-is-an-alternative-to-parallelism-for-speeding-up-a-single-job)
- [136: How do you compare build cost between a small and large resource class?](#136-how-do-you-compare-build-cost-between-a-small-and-large-resource-class)
- [137: What is a blue-green or canary deployment, and how would CircleCI support it?](#137-what-is-a-blue-green-or-canary-deployment-and-how-would-circleci-support-it)
- [138: How would you roll back a bad deploy from CircleCI?](#138-how-would-you-roll-back-a-bad-deploy-from-circleci)
- [139: How do you trigger a deploy through the CircleCI API with a specific version?](#139-how-do-you-trigger-a-deploy-through-the-circleci-api-with-a-specific-version)
- [140: What is the risk of using checkout in every job?](#140-what-is-the-risk-of-using-checkout-in-every-job)
- [141: How do you keep a Node.js API's build reproducible across runners?](#141-how-do-you-keep-a-nodejs-apis-build-reproducible-across-runners)
- [142: How do you handle a CircleCI outage or a stuck queue during a release?](#142-how-do-you-handle-a-circleci-outage-or-a-stuck-queue-during-a-release)
- [143: What is the difference between secrets in a context and secrets in a secret manager like AWS Secrets Manager?](#143-what-is-the-difference-between-secrets-in-a-context-and-secrets-in-a-secret-manager-like-aws-secrets-manager)
- [144: How do you make sure a deploy job can only run after tests on the same commit?](#144-how-do-you-make-sure-a-deploy-job-can-only-run-after-tests-on-the-same-commit)
- [145: What are the security risks of the setup_remote_docker option?](#145-what-are-the-security-risks-of-the-setup_remote_docker-option)
- [146: How do you audit who changed the CircleCI config or contexts?](#146-how-do-you-audit-who-changed-the-circleci-config-or-contexts)
- [147: How do you migrate from an older CircleCI config (version 2.0) to version 2.1?](#147-how-do-you-migrate-from-an-older-circleci-config-version-20-to-version-21)
- [148: What is a good scenario question about CircleCI pipeline design?](#148-what-is-a-good-scenario-question-about-circleci-pipeline-design)
- [149: How would you troubleshoot a pipeline that never starts after a push?](#149-how-would-you-troubleshoot-a-pipeline-that-never-starts-after-a-push)
- [150: What tradeoffs do you weigh when choosing CircleCI over a self-hosted CI server?](#150-what-tradeoffs-do-you-weigh-when-choosing-circleci-over-a-self-hosted-ci-server)

---

# Easy Questions (1-50)

## 1: What is CircleCI?

CircleCI is a hosted continuous integration and continuous delivery (CI/CD) service. It builds, tests and deploys code each time a change is pushed to a repository. Pipelines are defined in a YAML file in the repository, so the build setup is versioned with the code.

## 2: Where does the CircleCI configuration file live?

The configuration lives in `.circleci/config.yml` at the root of the repository. CircleCI reads this file on every push and builds a pipeline from it. A repository can also use dynamic configuration, where a second file is generated and run later.

## 3: What is a pipeline in CircleCI?

A pipeline is one run of the configuration for a given commit, tag or trigger. It contains one or more workflows, and each workflow contains one or more jobs. A pipeline starts automatically when a push, tag or API call triggers it.

## 4: What is a job?

A job is a named unit of work made of steps, such as checking out code, installing packages and running tests. Each job runs in one executor on its own machine or container. Jobs in a workflow run in parallel unless a `requires` key makes them wait for other jobs.

## 5: What is a step?

A step is a single action inside a job. Common steps include `checkout`, `run` (runs a shell command), `save_cache`, `restore_cache`, `store_test_results` and `store_artifacts`. Steps run in the order they are listed.

## 6: What is a workflow?

A workflow groups jobs and sets the order they run in. It is declared under the `workflows` key. Each job in a workflow can use `requires`, `filters`, `context` and other keys to control when and where it runs.

## 7: What does the checkout step do?

The `checkout` step clones the repository into the job's working directory at the commit being built. Most jobs start with it. Without it, the job has no project files to work with.

## 8: What does version: 2.1 mean at the top of a config file?

It tells CircleCI to use the 2.1 configuration language. Version 2.1 adds reusable `commands`, `executors`, `parameters`, orbs and pipeline features that version 2.0 does not have. Most new configs start with `version: 2.1`.

## 9: What is a run step?

The `run` step executes a shell command inside the job. It can be a single line or a multi-line block, and you can give it a `name` so the step is easy to find in the web app. It can also set `environment` variables and a `working_directory` for that step.

## 10: Show a minimal CircleCI config for a Node.js API.

```yaml
version: 2.1

jobs:
  test:
    docker:
      - image: cimg/node:22.0
    steps:
      - checkout
      - run:
          name: Install dependencies
          command: npm ci
      - run:
          name: Run tests
          command: npm test

workflows:
  build-and-test:
    jobs:
      - test
```

## 11: What is a Docker image used for in CircleCI?

The image is the container the job runs in. CircleCI pulls it, starts the container and runs each step inside it. Images from the `cimg` namespace, such as `cimg/node`, are maintained by CircleCI and include common tools and browsers.

## 12: What is the cimg namespace?

`cimg` is the set of convenience images published by CircleCI. They are smaller and more predictable than general images from Docker Hub. Examples are `cimg/node:22.0` and `cimg/base:stable`. Pin a specific tag so builds do not change without notice.

## 13: What is the docker executor?

The `docker` executor runs a job inside one or more Docker containers. The first image in the list is the primary container where the steps run. Extra images in the list run as sidecar services, such as a database, and are reachable from the primary container over localhost.

## 14: What is the machine executor?

The `machine` executor runs a job in a full Linux virtual machine instead of a container. It is useful when you need to run Docker commands directly, use privileged features or install system packages. You choose an image such as `ubuntu-2204` with the `image` key.

## 15: What is the macos executor?

The `macos` executor runs a job on a macOS virtual machine. It is used for building iOS and macOS apps, or for tests that need Apple tooling. You select the Xcode version with the `xcode` key under `macos`.

## 16: What does resource_class do?

It sets how much CPU and memory the job gets. Examples are `small`, `medium`, `large` and `xlarge` for Docker jobs. A bigger class costs more credits per minute but can finish slow jobs sooner. Some executors have their own list of classes.

## 17: What is the parallelism key?

`parallelism` runs the same job on several containers at once. Each copy gets a node index and a total count through the `CIRCLE_NODE_INDEX` and `CIRCLE_NODE_TOTAL` variables. Tests can be split across the copies so a large test suite finishes faster.

## 18: What is a context in CircleCI?

A context is a named set of environment variables that belongs to an organization. A job opts in to a context with the `context` key in a workflow. Contexts keep secrets such as API tokens out of the config file and can be restricted to certain users or groups.

## 19: How do you add a context to a job?

Add the `context` key under the job in the workflow.

```yaml
workflows:
  deploy:
    jobs:
      - deploy:
          context: orders-api-production
```

The job then receives the variables defined in that context as environment variables.

## 20: What is the difference between a project environment variable and a context variable?

A project environment variable belongs to one project and is set in the project settings. A context variable belongs to an organization and can be shared by many projects. Use project variables for values that only one repository needs, and contexts for shared secrets such as deploy keys.

## 21: What is the requires key used for?

`requires` makes a job wait until the listed jobs finish successfully. Without it, jobs in the same workflow start at the same time. It is how you build an order such as "test runs after build, deploy runs after test".

```yaml
workflows:
  build-test-deploy:
    jobs:
      - build
      - test:
          requires:
            - build
      - deploy:
          requires:
            - test
```

## 22: What is the filters key in a workflow?

`filters` controls which branches or tags trigger a job. Under `filters`, use `branches` with `only` or `ignore`, or `tags` with `only` or `ignore`. A job with no filter runs on every branch but not on tags.

## 23: Does CircleCI run workflows for tags by default?

No. Tags do not start a workflow unless a tag filter is set on at least one job in it. Add `tags: only: /^v.*/` to the jobs that should run for release tags. Jobs that depend on those jobs need matching tag filters too.

## 24: What is an approval job?

An approval job is a workflow-only job with `type: approval`. It pauses the workflow until someone approves it in the CircleCI web app or through the API. Jobs that depend on the approval job wait for that decision. It is commonly used as a manual gate before production deploys.

```yaml
workflows:
  release:
    jobs:
      - build
      - hold:
          type: approval
          requires:
            - build
      - deploy:
          requires:
            - hold
```

## 25: What does the store_test_results step do?

It uploads JUnit XML test reports to CircleCI. The web app then shows test counts, failures and timings, and the timing data helps the test-splitting feature. The step takes a `path` to the folder that contains the XML files.

## 26: What does the store_artifacts step do?

It saves files from a job, such as coverage reports, build bundles or logs, so you can download them from the web app after the job finishes. The `path` key sets what to save, and `destination` sets the folder name in the artifacts list.

## 27: What is a cache in CircleCI?

A cache is a copy of files, such as `node_modules` or the npm download folder, that is saved after one job and restored in a later job or build. It makes installs faster. Caches are keyed, so a new key makes CircleCI store a fresh copy.

## 28: What are the save_cache and restore_cache steps?

`save_cache` stores the folders in `paths` under a `key`. `restore_cache` looks for a cache with a matching key and restores it. Put `restore_cache` before the install step and `save_cache` after it.

## 29: How do you build a cache key from a lock file?

Use the `checksum` template to hash the lock file. The key changes only when the file changes, so the cache is reused when dependencies stay the same.

```yaml
- restore_cache:
    keys:
      - npm-deps-v1-{{ checksum "package-lock.json" }}
      - npm-deps-v1-
- run: npm ci
- save_cache:
    key: npm-deps-v1-{{ checksum "package-lock.json" }}
    paths:
      - ~/.npm
```

## 30: What is a workspace?

A workspace passes files from one job to the jobs that run after it in the same workflow. A job saves files with `persist_to_workspace`, and a later job restores them with `attach_workspace`. Use workspaces for build output that later jobs need, not for dependency downloads.

## 31: What does persist_to_workspace need?

It needs a `root` folder and a list of `paths` relative to that folder. Everything listed is added to the workspace for the downstream jobs. Unlike cache paths, workspace paths can use globs.

## 32: What does attach_workspace do?

It downloads the workspace into the folder given by `at` (for example `.`). The files appear as if the upstream job had produced them. It runs before any steps that use the built files.

## 33: What is the difference between a cache and a workspace?

A cache is reused across builds and is keyed by something like a lock file checksum. A workspace only lives for one workflow run and hands files from one job to the next. Use caches for dependencies and workspaces for build output.

## 34: What is an environment variable set with the environment key?

The `environment` key sets variables for a job or a single step. The values are visible to every command in that scope. Do not put secrets in plain `environment` blocks because they are stored in the config file in the repository.

## 35: Which built-in environment variables does CircleCI provide?

Common ones include `CIRCLE_BRANCH`, `CIRCLE_SHA1`, `CIRCLE_BUILD_NUM`, `CIRCLE_WORKFLOW_ID`, `CIRCLE_JOB`, `CIRCLE_TAG`, `CIRCLE_PR_NUMBER` and `CI`. Scripts use them to decide what to do, such as deploying only on `main`.

## 36: How does a script check whether it runs on the main branch?

It reads `CIRCLE_BRANCH` and compares it to `main`.

```bash
if [ "$CIRCLE_BRANCH" = "main" ]; then
  echo "Deploying from main"
fi
```

## 37: What is the working_directory key?

It sets the folder where steps run. The default is `~/project` for most executors, where the repository is checked out. You can set it at the job level or on a single `run` step.

## 38: What is a CircleCI orb?

An orb is a reusable package of CircleCI config. It can contain jobs, commands and executors. Orbs are published to the Orb Registry and imported with a version number, so a team can reuse common setup without copying YAML.

## 39: How do you import an orb?

Add an `orbs` map under the top-level config and give each orb an alias, a namespace and a version. The `orbs` key needs `version: 2.1` at the top of the file.

```yaml
version: 2.1

orbs:
  node: circleci/node@5
```

## 40: How do you call a command from an orb?

Use the alias, a slash and the command name, such as `node/install-packages`. Pass parameters under the command name. The command adds its steps to the job at that position.

```yaml
steps:
  - checkout
  - node/install-packages:
      pkg-manager: npm
```

## 41: What does the commands key do?

It defines reusable steps inside the config file. Each command has a name, optional `parameters` and a list of `steps`. Jobs call it like a step. It removes repeated YAML from a config without publishing an orb.

## 42: What does the jobs key do at the top level of a config?

It defines jobs that workflows can run. Each job has an executor (or a `docker`, `machine` or `macos` block), steps and optional parameters. Workflows then list the jobs and set their order.

## 43: What does the executors key do?

It defines a reusable executor, such as a Docker image with a resource class, that jobs can reference by name. A job uses the `executor` key to point to it. This avoids repeating the same image and settings in several jobs.

## 44: What is a Docker Hub rate limit problem in CircleCI and how is it handled?

Docker Hub limits how many anonymous pulls an IP address can make in a time window. Busy builds can hit the limit and fail while pulling images. The fix is to log in to Docker Hub with a context that stores credentials, or to use images from the `cimg` namespace.

## 45: How do you set a Docker registry login for a private image?

Add an `auth` key under the image. Store the username and password in a context or project variables, not in the file.

```yaml
docker:
  - image: registry.example.com/orders/build-tools:1.4.0
    auth:
      username: $REGISTRY_USER
      password: $REGISTRY_PASSWORD
```

## 46: What is the when key in a step?

`when` runs a step only if a condition is true, for example `when: on_success` or `when: always`. The default is `on_success`. Use `always` for steps such as uploading test reports, which should run even when tests fail.

## 47: What are the values of the when key on steps?

The values are `on_success`, `on_fail` and `always`. `on_success` is the default. `on_fail` runs only after an earlier step failed. `always` runs no matter what happened before.

## 48: How do you run a command in the background so a later step can use it?

Use a `run` step with `background: true`. The command keeps running while the next steps execute. This is useful for starting a local API before running integration tests against it.

## 49: What is the difference between npm install and npm ci in a CI job?

`npm ci` installs exactly the versions listed in `package-lock.json`, and it deletes an existing `node_modules` folder first. `npm install` can change the lock file. CI jobs usually use `npm ci` so builds are repeatable.

## 50: What does a failing job mean in a workflow?

A failed job stops the workflow path that depends on it. Jobs that use `requires` do not start, and the workflow is marked as failed in the web app. Other independent jobs in the same workflow can still finish. Rerunning from failed reruns only the failed jobs and the ones after them.

# Moderate Questions (51-100)

## 51: How do parameters work in a reusable job?

A job can declare `parameters` with a `type` and optional `default`. Steps read them with `<< parameters.name >>`. Callers set them under the job's name in the workflow. One job definition can then serve several Node.js versions or environments.

```yaml
jobs:
  test:
    parameters:
      node-version:
        type: string
        default: "22.0"
    docker:
      - image: cimg/node:<< parameters.node-version >>
    steps:
      - checkout
      - run: npm ci
      - run: npm test
```

## 52: What parameter types does CircleCI support?

The common types are `string`, `boolean`, `integer`, `enum` (with a list of allowed `enum` values), `executor`, `steps` and `env_var_name`. Typing parameters catches mistakes early, because CircleCI rejects a value of the wrong type when the config is validated.

## 53: What is the difference between a job parameter and a pipeline parameter?

A job parameter belongs to one job and is set by the workflow that calls it. A pipeline parameter is declared at the top level with `parameters:` and is set when the pipeline starts, through the API, a schedule or a dynamic configuration step. Workflows read them with `<< pipeline.parameters.name >>`.

## 54: How do you trigger a pipeline with a parameter through the API?

Send a POST to the pipeline API with a `parameters` object in the body. CircleCI starts a pipeline with those values, and the config uses them in `when` clauses to choose which workflows run.

```bash
curl --request POST \
  --url https://circleci.com/api/v2/project/gh/my-org/orders-api/pipeline \
  --header "Circle-Token: $CIRCLE_TOKEN" \
  --header "content-type: application/json" \
  --data '{"branch":"main","parameters":{"run-load-tests":true}}'
```

## 55: What does when do in a workflow?

A `when` clause decides whether the whole workflow runs. It takes a condition, often built from pipeline parameters. `unless` is the opposite. Use it to run a workflow only for a scheduled build or a manual API trigger.

## 56: What are commands in the CircleCI config?

Commands are reusable step lists defined under `commands:`. They accept `parameters`. A command is useful when several jobs need the same setup, such as installing Node.js packages and restoring a cache.

## 57: What is an executor parameter?

An executor parameter lets a job or command accept a named executor as a value. It is declared with `type: executor` in `parameters`. Callers pass the name of an executor they defined, which lets one job run on different images or resource classes.

## 58: What is the purpose of the matrix key?

`matrix` runs one job definition many times with different parameter values. Each combination becomes its own job in the workflow, so `node-version: ["20.0", "22.0"]` creates two jobs. It keeps the workflow short while still covering several versions.

```yaml
workflows:
  test-matrix:
    jobs:
      - test:
          matrix:
            parameters:
              node-version: ["20.0", "22.0"]
```

## 59: How do you pass a value from one job to another job in a different workflow?

Jobs in different workflows do not share workspaces. Use a cache with a known key, or store the file with `store_artifacts` and download it through the API in a later job. Passing data between workflows is a common source of confusion, so keep the shared data small and clearly named.

## 60: What are pipeline values?

Pipeline values are read-only facts about the pipeline, such as `pipeline.git.branch`, `pipeline.git.revision`, `pipeline.number` and `pipeline.trigger_source`. They are used in `when` clauses and filter expressions. They are different from environment variables, which are read at run time in shell steps.

## 61: How do you run a workflow only on a schedule?

Add a `triggers` block to the workflow with a `schedule` that has a `cron` expression and a `filters` block for branches. The schedule uses UTC. A scheduled workflow runs only on the timer, so add a normal workflow too if commits should also trigger builds.

```yaml
workflows:
  nightly-audit:
    triggers:
      - schedule:
          cron: "0 3 * * *"
          filters:
            branches:
              only:
                - main
    jobs:
      - audit
```

## 62: What is the type: approval key on a job?

It marks a workflow job as a hold. Approval jobs must be defined in `workflows`, not in `jobs`, and they run no steps. The workflow pauses until someone approves it, and jobs that require the approval job wait for that approval.

## 63: How can you limit who can approve a deployment?

Put a restricted context on the job that runs after the approval. Only users who pass the context's security group or project restrictions can run that job, so approval alone does not give access to production secrets. Approval permissions themselves are controlled by project access in the web app.

## 64: What does the filters key support in a workflow job?

It supports `branches` and `tags`, each with `only` and `ignore`. Regex patterns use Java-style matching and must match the whole name. Use `tags` for release jobs, and remember that tagged builds need the same tag filter on every job in the chain.

## 65: What are the flexible requires options?

A `requires` entry can name a status for each upstream job, such as `failed`, `canceled` or `terminal`. `terminal` runs the job after the upstream job ends in any final state. This lets a cleanup or notification job run even when a deploy failed.

## 66: What is circleci config validate used for?

It checks a config file for syntax and schema errors from the command line. Run it locally or in a pre-commit hook before pushing. It catches bad keys and wrong indentation without using build minutes.

```bash
circleci config validate .circleci/config.yml
```

## 67: What is circleci local execute used for?

It runs one job from a config file on the local machine inside Docker, which helps debug steps without pushing. It does not support every feature, such as some orbs, contexts and remote executors, so treat it as a quick check.

## 68: How do you run a single job locally with the CLI?

Use `circleci local execute --job <job-name>`. The job needs Docker running locally. Use it to reproduce a failing step, then push the fix.

## 69: What does store_test_results need to show results correctly?

The test runner must write JUnit XML files, and the step must point to the folder with those files. Most test tools have a JUnit reporter. Without JUnit output, the web app cannot show test names or timings.

## 70: How does test splitting work in CircleCI?

With `parallelism` set above one, the `circleci tests split` command picks a subset of test files for each node. It uses past timing data from stored test results to balance the work. Without timing data, it splits by file name.

```yaml
- run:
    name: Run tests on this node
    command: |
      TESTS=$(circleci tests glob "test/**/*.test.js" | circleci tests split --split-by=timings)
      npx mocha $TESTS
```

## 71: What is the --split-by=timings option?

It tells `circleci tests split` to group test files by how long they took in earlier runs. Each node gets a similar total time, which shortens the slowest node. The option needs stored JUnit results from previous builds.

## 72: What is a dependency installed through an orb command used for?

It reduces repeated YAML. For example, `node/install-packages` handles lock file detection, caching and the right package manager for you. It is a good choice for common tasks, but read the orb's source or docs before relying on a behavior you cannot see in the config.

## 73: How do you pin an orb version safely?

Use an exact version such as `circleci/node@5.2.0` for full control. A major pin such as `@5` receives minor and patch updates. Avoid `volatile`, which always uses the newest published version and can break builds without a change in your repo.

## 74: What is the difference between a certified orb and a community orb?

Certified orbs are published under CircleCI-verified namespaces such as `circleci`, and they are supported by CircleCI. Community orbs come from other namespaces and are maintained by their authors. Review the source and the version history before adopting a community orb in production.

## 75: What is a private orb?

A private orb is published only to an organization's namespace and cannot be seen by other customers. Teams use private orbs to share internal deploy steps or company-specific build rules across many projects.

## 76: What is an inline orb?

An inline orb is defined directly in the `orbs` key of the project's config file. It has no version and is only used by that project. It is a good first step before publishing an orb to the registry.

## 77: What is a dev version of an orb?

A `dev:` version is a temporary version that lets you test an orb change from a branch. It is referenced as `namespace/orb@dev:name`. Dev versions are mutable and expire after a period, so they are for testing only.

## 78: How do you test changes to an orb before publishing it?

Publish a dev version with `circleci orb publish` using the `dev:` label, then reference it from a test project's config. Once the change works, publish a production version with a semantic version number. Orb tests are usually added with `circleci orb pack` and the orb's own CI jobs.

## 79: What does circleci orb pack do?

It combines the files of an orb source folder, such as `src/@orb.yml`, `src/jobs` and `src/commands`, into one YAML file. The packed output is what gets published. Use it to keep orb source split into smaller files.

## 80: What does the setup: true key do?

It marks a config as the setup phase of a dynamic configuration pipeline. CircleCI runs only the setup workflow first, which can generate a second config and hand it to the continuation step. The setup config must use `version: 2.1`.

## 81: How does dynamic configuration work step by step?

The setup config runs first. A job generates a new config file, often by reading the changed files in the commit. The `continuation/continue` step then sends that file and any pipeline parameters to CircleCI, which starts a new config as the continuation. Only one continuation is allowed per pipeline.

## 82: Why would a team use dynamic configuration?

It helps monorepos. The setup job can decide which services changed and generate a config with only the jobs they need. This cuts build time and cost compared with running every job for every commit.

## 83: What is the continuation orb?

`circleci/continuation` is the official orb used by setup workflows. It provides the `continuation/continue` command, which takes a `configuration_path` and optional JSON `parameters`. Without it, the setup job cannot hand off to another config.

## 84: What must you do in the project settings for dynamic configuration?

Projects created before December 1, 2023 must turn on dynamic configuration in the project's advanced settings. Newer projects have it enabled by default. A pipeline that does not start after `continue` often means this setting is off.

## 85: What is a common mistake with continuation/continue?

A common mistake is writing the parameters as a YAML object instead of a JSON string. Another is a wrong `configuration_path`, so the continuation file is not found. Also check that the continuation config declares every pipeline parameter it reads.

## 86: How do you use the job steps key with the when condition?

Put `when` in a step to skip it on some results, such as `when: on_fail` to upload logs only after a failure. Use `always` for cleanup steps. This keeps the job output useful without extra work on passing builds.

## 87: How do you upload logs only when a job fails?

Add a `store_artifacts` step with `when: on_fail` after the step that writes the logs. The logs are stored only for failed runs, which keeps storage use low.

## 88: What is a Docker layer cache in CircleCI?

Docker layer caching stores image layers between builds so Docker does not rebuild unchanged layers. It is a paid feature on some plans. Enable it with `setup_remote_docker` and `docker_layer_caching: true` when a job builds Docker images.

## 89: What does setup_remote_docker do?

It starts a separate remote Docker engine for a job that runs `docker build` or `docker run`. Use it with a `machine` or `docker` executor when the job needs the Docker CLI. The key `docker_layer_caching: true` turns on layer caching.

```yaml
steps:
  - checkout
  - setup_remote_docker:
      docker_layer_caching: true
  - run: docker build -t orders-api:$CIRCLE_SHA1 .
```

## 90: What is the difference between a remote Docker engine and running Docker in the job's container?

Running Docker inside a `docker` executor needs extra setup and privilege. `setup_remote_docker` gives the job its own engine, which is safer and easier. Ports from that engine are reached through the remote host, not localhost, so the config and test scripts must use the right address.

## 91: Why must a Node.js API test bind to all interfaces in some CircleCI setups?

When tests run against Docker containers started with `setup_remote_docker`, the service is reached through a remote host rather than `localhost`. The server should listen on `0.0.0.0` for those tests. Otherwise the test client cannot connect.

## 92: How do you run a database for integration tests in CircleCI?

Add a second image under the `docker` executor, such as `cimg/postgres`. It starts as a sidecar container, and the primary container reaches it on localhost at the default port. Set the database environment variables in the `environment` key of that image.

```yaml
jobs:
  integration:
    docker:
      - image: cimg/node:22.0
      - image: cimg/postgres:16.0
        environment:
          POSTGRES_USER: orders
          POSTGRES_PASSWORD: orders
          POSTGRES_DB: orders_test
    steps:
      - checkout
      - run: npm ci
      - run: npm run test:integration
```

## 93: Why might an integration test fail with connection refused right after the database starts?

The database container starts, but the database may not accept connections yet. Add a wait step that polls the port or runs a health check before the tests start. Without it, the first test often fails with a connection error that looks random.

## 94: How do you prevent a stuck job from running for hours?

Set `no_output_timeout` on a `run` step to stop a command that prints nothing for a while. Also use the project's build timeout setting. A job that waits on a stuck process will otherwise use credits until the default limit.

## 95: What is the environment key on the docker image useful for?

It sets variables for a sidecar container, such as the database user and password. The primary container can read the same values from its own environment, so both sides agree on the test database settings.

## 96: How do you run jobs on self-hosted runners?

Create a runner resource class in the organization, install the runner agent on your own machine, and set the job's `resource_class` to that class name. The job then runs on your hardware but is still orchestrated by CircleCI. Self-hosted runners help with private networks or special hardware.

## 97: What is the circleci_ip_ranges key?

It is a job key that gives the job a fixed set of outbound IP addresses for CircleCI. Use it when a firewall or cloud service allows traffic only from known addresses. It is available on supported executors and resource classes.

## 98: How do you store deploy keys or SSH keys for a job?

Add the private key in the project settings under SSH keys, which installs it on the job's machine for `git` or `ssh`. Or store the key in a context and write it to a file in a `run` step with restricted file permissions. Never commit keys to the repository.

## 99: What is the retention key used for?

It sets how long CircleCI keeps caches and artifacts for a job or the organization. The default is 15 days for caches and a set number of days for artifacts. Shorter retention lowers storage use, and the org default can be changed in the web app.

## 100: Why does a cache not update when a dependency changes?

The cache key is probably not using the lock file checksum, or the key was hard-coded. CircleCI does not overwrite an existing cache for the same key. Change the key prefix, such as from `v1` to `v2`, or use `checksum` on the lock file so a new key is created when dependencies change.

# Advanced Questions (101-150)

## 101: How does CircleCI decide which executor and machine runs a job?

Each job names exactly one executor, through `docker`, `machine`, `macos`, `windows` or an `executor` reference. The `resource_class` then picks the CPU and memory size within that executor family. The scheduler assigns the job to a free machine of that type, so queue time depends on the plan's concurrency limits.

## 102: How does concurrency affect pipeline throughput?

Each plan has a limit on how many jobs can run at the same time. When more jobs are queued than slots are free, they wait. Large matrices and high `parallelism` values can fill those slots quickly, which slows other projects in the same organization. Plan the matrix size against the concurrency limit.

## 103: How do you reduce build time for a large monorepo?

Use dynamic configuration with a setup job that reads `git diff` against the base branch and generates a config containing only the affected jobs. Combine it with caching, `parallelism` for slow suites and test splitting by timings. Also avoid rebuilding unchanged packages by using workspaces or Docker layer caching.

## 104: How would you design a deploy pipeline with staging and production?

Build and test once, store the artifact in a workspace or registry, then deploy the same artifact to staging. Put an approval job before production, and attach a restricted production context only to the production deploy job. Tag the release with the commit SHA so the exact build can be traced and rolled back.

## 105: Why should you build the artifact once and promote it, instead of rebuilding for each environment?

Rebuilding can produce a different artifact, even from the same commit, because of changed dependencies or timing. Promoting one tested artifact makes the production build the same one that passed staging tests. This is the same principle used by container registries and immutable image tags.

## 106: How do you make a workflow idempotent when a job is rerun?

Design each job so that running it twice gives the same result. Use exact versions in deploys, upsert in migrations and check whether a release already exists before creating it. Rerun from failed relies on this behavior, so a rerun must not double-deploy or double-charge.

## 107: What does "rerun from failed" do, and what is the risk?

It reruns only the failed jobs and the jobs that depend on them, reusing results from successful jobs. The risk is that the reused workspace or cache may be stale or that a partial deploy already happened. Make deploy jobs safe to repeat and avoid depending on side effects of earlier jobs.

## 108: How does max_auto_reruns help, and what should it be used for?

It sets how many times CircleCI reruns failed jobs in a workflow without a person clicking rerun. It can absorb a one-off infrastructure failure. It should not be used to hide flaky tests, because a test that passes on the third try still hides a real problem.

## 109: What is the risk of putting secrets in environment in the config file?

The config file is committed to the repository, so anyone with read access can see the secret, and it stays in git history after a change. Keep secrets in contexts or project variables. Rotate any value that was committed by mistake, because removing it from a later commit does not remove it from history.

## 110: How do contexts restrict access?

A context can have security groups, project restrictions and expression restrictions. All of them must pass before a job gets the context's variables. If the triggering user does not have access, the workflow stops with the `UNAUTHORIZED` state. These checks run when the job starts.

## 111: How do you protect production credentials from pull request builds?

Use a context with a branch or expression restriction, such as `pipeline.git.branch == "main"`, so only builds from that branch receive the values. Pull requests from forks should not be able to reach production secrets. Check that the restriction works, because a missing restriction exposes the context to any job in the org.

## 112: What is OIDC in CircleCI and why use it?

CircleCI can issue a signed OIDC token for each job. A cloud provider such as AWS can trust that token and return short-lived credentials for the job. This removes long-lived cloud access keys from contexts and reduces the damage if a key leaks.

## 113: How does the job's OIDC token get used with AWS?

The job reads the token from its environment and calls `AssumeRoleWithWebIdentity`, after the AWS IAM role trusts the CircleCI issuer and the project and branch claims. The role then grants temporary credentials that expire on their own. The trust policy should restrict the subject claim to one project.

## 114: What is a pipeline's trigger source and why does it matter?

`pipeline.trigger_source` tells you whether the pipeline came from a webhook, an API call, a schedule or a manual run. Security-sensitive jobs can check it and refuse to deploy when a pipeline was triggered by an untrusted source. It is useful when external systems can start pipelines.

## 115: How do you handle a forked pull request safely?

Forked PRs often run with reduced access by default, and the project setting controls whether their builds get secrets. Keep that setting off for public projects, and use approval jobs before any step that needs credentials. Avoid running arbitrary code from a fork with production tokens.

## 116: What is the difference between a pipeline and a workflow in terms of limits and state?

A pipeline is the whole event, and it can hold several workflows. Each workflow has its own status, rerun history and approval state. Pipeline parameters apply to the whole pipeline. Workflows share the commit but can succeed or fail on their own.

## 117: How does the circleci_ip_ranges option interact with self-hosted runners?

Self-hosted runners run on your own network, so their outbound address is already known and controlled by you. `circleci_ip_ranges` applies to CircleCI-hosted executors. For private targets, a self-hosted runner in a private subnet is usually a better fit than an IP allow list.

## 118: How do you debug a job that fails only on CircleCI and not locally?

Compare the image, Node.js version and environment variables with your local setup. Check the timezone, file paths and case-sensitive file names, since Linux is case-sensitive. Use SSH rerun to open a shell on the failed job's machine and reproduce the steps. Pin the image tag so the environment stops changing.

## 119: What does SSH rerun do?

It reruns a failed job with SSH enabled, so you can connect to the job's machine with the printed command and inspect it. Use it to check file layout, installed versions and environment variables. Remove the SSH access after debugging and never share the SSH command outside the team.

## 120: How does the run step's shell key matter in a Node.js job?

The default shell is `/bin/bash -eo pipefail` on Linux images, so a failing command stops the step. Some images have no `bash`, so set `shell: /bin/sh` or install bash. Using `set -e` inside multi-line commands is still needed when a block has several lines.

## 121: What happens when a job exceeds its timeout?

CircleCI stops the job and marks it as failed. `no_output_timeout` stops a single step that is silent for too long, and the maximum job runtime set by the plan caps the whole job. Set both so one stuck command does not hold a machine until the default limit.

## 122: How do you design config reuse across many repositories?

Publish a shared orb with commands, jobs and executors that encode company standards, and pin each repo to a version. Use semantic versioning so minor updates flow in and major changes are opted into. Keep project-specific steps in each repo's config, and review orb changes like library changes.

## 123: What is the cost of a large matrix build, and how do you control it?

Each matrix entry is a full job, so credits and concurrency grow with the product of the parameter values. Limit the matrix to the versions that matter, such as current LTS and the newest release. Move slower or optional combinations to a nightly scheduled workflow.

## 124: How does the cache key design affect hit rate and storage?

A key that includes the lock file checksum gives a high hit rate for stable dependencies and a new key on each change. A key with `epoch` never hits. Prefix fallbacks can restore an older cache for a related key, which helps but may leave stale files. Balance hit rate against storage by choosing keys that change only when dependencies change.

## 125: What is a trade-off between workspaces and artifacts for passing build output?

A workspace is fast and private to one workflow, and the next job attaches it directly. An artifact is stored for download in the web app or the API and is visible after the workflow ends. Use a workspace for build output needed by the next job, and artifacts for files people or other systems must read later.

## 126: How do you write a reusable orb job that accepts a Node.js version parameter?

Declare the parameter in the orb job and reference it in the executor image. Consumers set the version when they call the job. Keep the default at an LTS release so callers that do not set it still get a supported runtime.

```yaml
# src/jobs/test.yml in the orb source
description: Run the test suite for a Node.js service
parameters:
  node-version:
    type: string
    default: "22.0"
docker:
  - image: cimg/node:<< parameters.node-version >>
steps:
  - checkout
  - run: npm ci
  - run: npm test
```

## 127: What is a good way to test an orb's jobs before a release?

Add an orb test workflow in the orb's own repository. It uses the dev version of the orb in a sample project, runs the orb jobs against a sample Node.js API, and checks the result. Only publish a production version after that test passes. This catches breaking changes before consumers see them.

## 128: How do orb versions interact with breaking changes?

Breaking changes such as a renamed parameter or removed command need a new major version. Consumers pinned to the old major keep working. Minor versions add parameters with defaults, and patch versions fix bugs without changing the interface.

## 129: Why is volatile a risky orb version choice?

It always resolves to the newest published version of the orb. A new release can change behavior or break the parameters in use, and the config file does not change, so the failure looks unexplained. Pin at least a major version in production configs.

## 130: How do dynamic config and pipeline parameters combine for a monorepo?

The setup job reads changed paths and writes a continuation config. It can pass boolean pipeline parameters such as `api-changed` and `web-changed` through the continuation's JSON parameters. The continuation workflows then use `when` on those parameters to run only the needed jobs.

## 131: What are the limits of dynamic configuration?

Only one continuation is allowed per pipeline, so a continued config cannot start another continuation. Scheduled workflows are not compatible with dynamic configuration. The generated config must be valid YAML and `version: 2.1`. Debugging generated files takes extra steps, so print the generated config in the setup job.

## 132: How would you debug a generated continuation config?

Write the generated file to disk, print it with `cat` in the setup job and store it with `store_artifacts`. Then run `circleci config validate` on the generated file locally. Most failures come from an incorrect path, a bad parameter JSON string or an unknown key.

## 133: What does the circleci tests CLI do besides splitting?

It can list and glob test files, split them across nodes, and upload results. With `parallelism`, each node runs only its own subset, and the results combine in the web app. Teams combine this with `store_test_results` to keep timing data up to date.

## 134: How do you make parallel test runs consistent when test files depend on each other?

Splitting by file works only when files are independent, so shared state like a database can make tests fail on some nodes. Give each node its own database, or seed the database in a job that runs before the tests. Avoid tests that depend on execution order.

## 135: What is an alternative to parallelism for speeding up a single job?

Split the job into several jobs that run in parallel and share a workspace, for example lint, unit tests and integration tests. This gives clearer failure messages and lets each job use a smaller resource class. It works well when the work is different rather than a single large suite.

## 136: How do you compare build cost between a small and large resource class?

Measure the run time and credits for the job at each class over a few builds. A larger class may cut time enough to lower total credits, but only when the job is CPU-bound. An I/O-bound job often gains nothing from more CPU.

## 137: What is a blue-green or canary deployment, and how would CircleCI support it?

Blue-green switches traffic between two copies of the app, and canary sends a small share of traffic to the new version first. CircleCI runs the pipeline steps, such as a deploy job, a smoke test and a traffic shift. The traffic logic itself lives in the platform, such as a load balancer or Kubernetes controller.

## 138: How would you roll back a bad deploy from CircleCI?

Keep a job that deploys a previous known-good artifact version, usually from a tag or a registry image digest. Trigger it manually through an approval job or the API with the older version as a pipeline parameter. Rollback should use the same deploy job as a normal release so the steps stay tested.

## 139: How do you trigger a deploy through the CircleCI API with a specific version?

Start a pipeline with a `parameters` object that names the version, and have a `when` clause route to the rollback workflow. The pipeline request uses the project slug, and the token comes from a secret store. This keeps rollbacks in the same audit trail as normal releases.

## 140: What is the risk of using checkout in every job?

Each `checkout` clones the repository again, which adds time, and jobs can end up on different commits if a new push arrives mid-run. Jobs that need the same source can attach a workspace instead, and the pipeline's commit stays fixed for the whole run.

## 141: How do you keep a Node.js API's build reproducible across runners?

Pin the image tag, use `npm ci` with a committed lock file, pin orb versions and set the Node.js version as a parameter. Avoid reading the system clock or random values in the build. Run the same build on two machines in a test to confirm the artifact checksum matches.

## 142: How do you handle a CircleCI outage or a stuck queue during a release?

Know the status page and have a manual deploy runbook that uses the same artifact and steps. A release can be paused by holding the approval job. Avoid tying an urgent hotfix to a long queue, and keep the last good artifact ready to roll back.

## 143: What is the difference between secrets in a context and secrets in a secret manager like AWS Secrets Manager?

A context stores values inside CircleCI, and jobs read them as environment variables. A secret manager stores them outside CircleCI and jobs fetch them at run time with their own identity, often through OIDC. The second option gives central rotation, audit logs and fewer copies of the secret.

## 144: How do you make sure a deploy job can only run after tests on the same commit?

Use `requires` so the deploy waits for the test job in the same workflow, and deploy the artifact from that workflow. Avoid deploying from a separate workflow that rebuilds the code. Check `CIRCLE_SHA1` in the deploy job to confirm it matches the tested commit.

## 145: What are the security risks of the setup_remote_docker option?

The remote engine is separate from the job, which limits exposure, but any image pulled or built runs there with the job's permissions. Images from untrusted sources can run malicious code. Pull only trusted base images and do not push untrusted build contexts.

## 146: How do you audit who changed the CircleCI config or contexts?

Use the organization's audit logs and the project's version control history. Config changes are commits in the repository, so code review applies. Context changes and user access are recorded in the organization's audit log, which helps answer who approved or changed what.

## 147: How do you migrate from an older CircleCI config (version 2.0) to version 2.1?

Start with `version: 2.1`, move repeated job steps into `commands`, and replace duplicated jobs with `parameters` or `matrix`. Add orbs for common tasks, then test the migrated config on a branch. The 2.0 config still runs, but 2.1 features such as orbs and reusable commands need the new version.

## 148: What is a good scenario question about CircleCI pipeline design?

A team has 40 microservices in one repository, and a full build takes 90 minutes. A strong answer uses dynamic configuration to build only changed services, shares cache and Docker layers, uses a matrix only where versions matter and adds test splitting for the slow suites. It also explains how to keep the setup job itself fast, since it runs on every commit.

## 149: How would you troubleshoot a pipeline that never starts after a push?

Check that the config is valid with `circleci config validate`, that the branch filter matches the pushed branch and that the project is connected to the right repository. For dynamic config, check the setup flag and the project setting. Look at the pipeline's status in the web app, since queue or plan limits can also delay the start.

## 150: What tradeoffs do you weigh when choosing CircleCI over a self-hosted CI server?

CircleCI is managed, so there are no servers to patch and scaling is handled for you. The cost is per-credit pricing and less control over the machine image. A self-hosted server such as Jenkins gives full control and possibly lower cost at large scale, but it needs staff to run and secure it. Teams often pick CircleCI for speed of setup and use self-hosted runners for private network needs.
