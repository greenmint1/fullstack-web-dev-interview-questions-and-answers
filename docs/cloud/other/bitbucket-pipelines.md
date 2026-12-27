# Bitbucket Pipelines Interview Questions and Answers

_Last updated: December 9, 2026_

150 Bitbucket Pipelines interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers describe Bitbucket Cloud Pipelines as it works in 2026, including self-hosted runners and deployment environments. Examples use YAML for `bitbucket-pipelines.yml` and JavaScript with Node.js for the app itself, and the sample app is a Node.js API called `orders-api`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Bitbucket Pipelines?](#1-what-is-bitbucket-pipelines)
- [2: Where does the Pipelines configuration file go?](#2-where-does-the-pipelines-configuration-file-go)
- [3: What does a minimal bitbucket-pipelines.yml look like?](#3-what-does-a-minimal-bitbucket-pipelinesyml-look-like)
- [4: What is a pipeline in Bitbucket Pipelines?](#4-what-is-a-pipeline-in-bitbucket-pipelines)
- [5: What is a step?](#5-what-is-a-step)
- [6: What is the script section?](#6-what-is-the-script-section)
- [7: What does the image key do?](#7-what-does-the-image-key-do)
- [8: What is the name key for a step?](#8-what-is-the-name-key-for-a-step)
- [9: What are the pipelines sections you can use?](#9-what-are-the-pipelines-sections-you-can-use)
- [10: How does a branch pipeline get chosen?](#10-how-does-a-branch-pipeline-get-chosen)
- [11: What runs when a pull request is opened or updated?](#11-what-runs-when-a-pull-request-is-opened-or-updated)
- [12: What is the tags section for?](#12-what-is-the-tags-section-for)
- [13: What is a custom pipeline?](#13-what-is-a-custom-pipeline)
- [14: Can you start a pipeline by hand?](#14-can-you-start-a-pipeline-by-hand)
- [15: What are scheduled pipelines?](#15-what-are-scheduled-pipelines)
- [16: What is the default pipeline section?](#16-what-is-the-default-pipeline-section)
- [17: How do you run two steps at the same time?](#17-how-do-you-run-two-steps-at-the-same-time)
- [18: What does the artifacts key do?](#18-what-does-the-artifacts-key-do)
- [19: How long do artifacts stay available?](#19-how-long-do-artifacts-stay-available)
- [20: What is the caches key?](#20-what-is-the-caches-key)
- [21: How do you define a custom cache?](#21-how-do-you-define-a-custom-cache)
- [22: What is the definitions section?](#22-what-is-the-definitions-section)
- [23: What is a service in Pipelines?](#23-what-is-a-service-in-pipelines)
- [24: How do you add PostgreSQL for integration tests?](#24-how-do-you-add-postgresql-for-integration-tests)
- [25: What is the max-time key?](#25-what-is-the-max-time-key)
- [26: What are repository variables?](#26-what-are-repository-variables)
- [27: What are workspace variables?](#27-what-are-workspace-variables)
- [28: What are deployment variables?](#28-what-are-deployment-variables)
- [29: How do you read a variable in a script?](#29-how-do-you-read-a-variable-in-a-script)
- [30: What are the built-in Bitbucket variables?](#30-what-are-the-built-in-bitbucket-variables)
- [31: How do you mark a variable as secured?](#31-how-do-you-mark-a-variable-as-secured)
- [32: Where do pipeline secrets belong?](#32-where-do-pipeline-secrets-belong)
- [33: What is the main Pipelines setting for Docker builds?](#33-what-is-the-main-pipelines-setting-for-docker-builds)
- [34: What is the oidc key?](#34-what-is-the-oidc-key)
- [35: What is the deployment key used for?](#35-what-is-the-deployment-key-used-for)
- [36: What are the default deployment environments?](#36-what-are-the-default-deployment-environments)
- [37: How do you require someone to approve a deployment?](#37-how-do-you-require-someone-to-approve-a-deployment)
- [38: What can go wrong with a manual step?](#38-what-can-go-wrong-with-a-manual-step)
- [39: What is the difference between automatic and manual steps?](#39-what-is-the-difference-between-automatic-and-manual-steps)
- [40: What is a pipe?](#40-what-is-a-pipe)
- [41: Why should you pin a pipe version?](#41-why-should-you-pin-a-pipe-version)
- [42: How do you pass settings to a pipe?](#42-how-do-you-pass-settings-to-a-pipe)
- [43: What is a Linux Docker runner?](#43-what-is-a-linux-docker-runner)
- [44: What is a runner in Bitbucket Pipelines?](#44-what-is-a-runner-in-bitbucket-pipelines)
- [45: What is a self-hosted runner?](#45-what-is-a-self-hosted-runner)
- [46: How do you send a step to a self-hosted runner?](#46-how-do-you-send-a-step-to-a-self-hosted-runner)
- [47: What does the self.hosted label mean?](#47-what-does-the-selfhosted-label-mean)
- [48: What happens if no runner matches the labels?](#48-what-happens-if-no-runner-matches-the-labels)
- [49: What is the clone key used for?](#49-what-is-the-clone-key-used-for)
- [50: What does the condition key do on a step?](#50-what-does-the-condition-key-do-on-a-step)

### Moderate Questions (51-100)

- [51: How do you cache node_modules correctly?](#51-how-do-you-cache-node_modules-correctly)
- [52: Why should a pipeline use npm ci instead of npm install?](#52-why-should-a-pipeline-use-npm-ci-instead-of-npm-install)
- [53: How do you pass build output from one step to the next?](#53-how-do-you-pass-build-output-from-one-step-to-the-next)
- [54: Why is a file missing in the deploy step even though the build ran?](#54-why-is-a-file-missing-in-the-deploy-step-even-though-the-build-ran)
- [55: How do you split a slow test suite across parallel steps?](#55-how-do-you-split-a-slow-test-suite-across-parallel-steps)
- [56: What does the after-script key do?](#56-what-does-the-after-script-key-do)
- [57: How do you check that an API is up after a deploy?](#57-how-do-you-check-that-an-api-is-up-after-a-deploy)
- [58: How do you make a passing pipeline a requirement for merging?](#58-how-do-you-make-a-passing-pipeline-a-requirement-for-merging)
- [59: How do you run a pipeline only when one folder changes?](#59-how-do-you-run-a-pipeline-only-when-one-folder-changes)
- [60: How do you give each environment its own settings?](#60-how-do-you-give-each-environment-its-own-settings)
- [61: How do you run database migrations as part of a deploy?](#61-how-do-you-run-database-migrations-as-part-of-a-deploy)
- [62: How do you send a Slack message when a pipeline fails?](#62-how-do-you-send-a-slack-message-when-a-pipeline-fails)
- [63: How do you build and push a Docker image?](#63-how-do-you-build-and-push-a-docker-image)
- [64: Why tag an image with the commit hash?](#64-why-tag-an-image-with-the-commit-hash)
- [65: How do you publish a release from a tag?](#65-how-do-you-publish-a-release-from-a-tag)
- [66: How do you reuse a step in several pipelines?](#66-how-do-you-reuse-a-step-in-several-pipelines)
- [67: How do you give a heavy build more memory?](#67-how-do-you-give-a-heavy-build-more-memory)
- [68: What do the step sizes mean?](#68-what-do-the-step-sizes-mean)
- [69: How do you use a private Docker image for a step?](#69-how-do-you-use-a-private-docker-image-for-a-step)
- [70: How do you test the API against Redis?](#70-how-do-you-test-the-api-against-redis)
- [71: How do you run tests on several Node.js versions?](#71-how-do-you-run-tests-on-several-nodejs-versions)
- [72: How do you handle a flaky test in a pipeline?](#72-how-do-you-handle-a-flaky-test-in-a-pipeline)
- [73: How do you debug a step that fails only in Pipelines?](#73-how-do-you-debug-a-step-that-fails-only-in-pipelines)
- [74: How do you deploy to AWS without storing access keys?](#74-how-do-you-deploy-to-aws-without-storing-access-keys)
- [75: How do you keep secrets out of logs?](#75-how-do-you-keep-secrets-out-of-logs)
- [76: How do you run pipelines on every pull request but deploy only from main?](#76-how-do-you-run-pipelines-on-every-pull-request-but-deploy-only-from-main)
- [77: What is the difference between a branch pipeline and a pull request pipeline?](#77-what-is-the-difference-between-a-branch-pipeline-and-a-pull-request-pipeline)
- [78: How do you roll back a bad deployment?](#78-how-do-you-roll-back-a-bad-deployment)
- [79: What is the Deployments dashboard?](#79-what-is-the-deployments-dashboard)
- [80: How do you limit who can deploy to production?](#80-how-do-you-limit-who-can-deploy-to-production)
- [81: How do you run a pipeline with a different configuration file?](#81-how-do-you-run-a-pipeline-with-a-different-configuration-file)
- [82: How do you schedule a nightly security audit?](#82-how-do-you-schedule-a-nightly-security-audit)
- [83: How do you keep test reports after a run?](#83-how-do-you-keep-test-reports-after-a-run)
- [84: What happens to a global npm install in a pipeline?](#84-what-happens-to-a-global-npm-install-in-a-pipeline)
- [85: How do you install an operating system package in a step?](#85-how-do-you-install-an-operating-system-package-in-a-step)
- [86: How do you run Playwright end-to-end tests in Pipelines?](#86-how-do-you-run-playwright-end-to-end-tests-in-pipelines)
- [87: How do you split a monorepo build so each service builds on its own?](#87-how-do-you-split-a-monorepo-build-so-each-service-builds-on-its-own)
- [88: How do you stop two production deploys from running at the same time?](#88-how-do-you-stop-two-production-deploys-from-running-at-the-same-time)
- [89: How do you keep one configuration file readable for many environments?](#89-how-do-you-keep-one-configuration-file-readable-for-many-environments)
- [90: How do you see which pipeline ran for a commit?](#90-how-do-you-see-which-pipeline-ran-for-a-commit)
- [91: How do you trigger a pipeline through the Bitbucket REST API?](#91-how-do-you-trigger-a-pipeline-through-the-bitbucket-rest-api)
- [92: How do you use the default pipeline for a small Node.js API?](#92-how-do-you-use-the-default-pipeline-for-a-small-nodejs-api)
- [93: How do you start the API before running integration tests?](#93-how-do-you-start-the-api-before-running-integration-tests)
- [94: How do you read the app version inside a step?](#94-how-do-you-read-the-app-version-inside-a-step)
- [95: What should you do when a build gets close to the 120-minute limit?](#95-what-should-you-do-when-a-build-gets-close-to-the-120-minute-limit)
- [96: How do you find the slowest step in a pipeline?](#96-how-do-you-find-the-slowest-step-in-a-pipeline)
- [97: How do you rotate a secret used by a pipeline?](#97-how-do-you-rotate-a-secret-used-by-a-pipeline)
- [98: How do you clean up old images and artifacts?](#98-how-do-you-clean-up-old-images-and-artifacts)
- [99: How do you deploy only after the tests pass?](#99-how-do-you-deploy-only-after-the-tests-pass)
- [100: What is a good structure for a Pipelines file that deploys to three environments?](#100-what-is-a-good-structure-for-a-pipelines-file-that-deploys-to-three-environments)

### Advanced Questions (101-150)

- [101: How does a self-hosted runner reach Bitbucket?](#101-how-does-a-self-hosted-runner-reach-bitbucket)
- [102: What is the main risk of running pull request code on a self-hosted runner?](#102-what-is-the-main-risk-of-running-pull-request-code-on-a-self-hosted-runner)
- [103: Why use ephemeral runners?](#103-why-use-ephemeral-runners)
- [104: How do you scale self-hosted runners for busy periods?](#104-how-do-you-scale-self-hosted-runners-for-busy-periods)
- [105: How do Bitbucket caches decide whether they can be restored?](#105-how-do-bitbucket-caches-decide-whether-they-can-be-restored)
- [106: How do caches differ from artifacts?](#106-how-do-caches-differ-from-artifacts)
- [107: What is cache poisoning, and how do you reduce it?](#107-what-is-cache-poisoning-and-how-do-you-reduce-it)
- [108: Why pin an image by digest?](#108-why-pin-an-image-by-digest)
- [109: What are the supply chain risks of using pipes?](#109-what-are-the-supply-chain-risks-of-using-pipes)
- [110: How do you limit an OIDC role so only one branch can deploy?](#110-how-do-you-limit-an-oidc-role-so-only-one-branch-can-deploy)
- [111: How do you deploy to Kubernetes from Pipelines without a long-lived kubeconfig?](#111-how-do-you-deploy-to-kubernetes-from-pipelines-without-a-long-lived-kubeconfig)
- [112: How would you run a canary release from Pipelines?](#112-how-would-you-run-a-canary-release-from-pipelines)
- [113: How do you run database migrations with zero downtime?](#113-how-do-you-run-database-migrations-with-zero-downtime)
- [114: Why should a deploy use an immutable artifact?](#114-why-should-a-deploy-use-an-immutable-artifact)
- [115: Why build once and promote, instead of rebuilding for each environment?](#115-why-build-once-and-promote-instead-of-rebuilding-for-each-environment)
- [116: How do you run Terraform from Pipelines safely?](#116-how-do-you-run-terraform-from-pipelines-safely)
- [117: How do you control build minute costs?](#117-how-do-you-control-build-minute-costs)
- [118: How can you track deployment frequency and lead time with Pipelines?](#118-how-can-you-track-deployment-frequency-and-lead-time-with-pipelines)
- [119: How do you manage flaky tests across a large team?](#119-how-do-you-manage-flaky-tests-across-a-large-team)
- [120: How do you split tests by timing instead of by count?](#120-how-do-you-split-tests-by-timing-instead-of-by-count)
- [121: How do you check a Pipelines change before merging it?](#121-how-do-you-check-a-pipelines-change-before-merging-it)
- [122: How do you make a Node.js API deploy zero-downtime?](#122-how-do-you-make-a-nodejs-api-deploy-zero-downtime)
- [123: What do you do when a job cannot finish inside 120 minutes?](#123-what-do-you-do-when-a-job-cannot-finish-inside-120-minutes)
- [124: How do you audit who changed a pipeline or a variable?](#124-how-do-you-audit-who-changed-a-pipeline-or-a-variable)
- [125: How would you move a Jenkins pipeline to Bitbucket Pipelines?](#125-how-would-you-move-a-jenkins-pipeline-to-bitbucket-pipelines)
- [126: How do you choose between cloud runners and self-hosted runners?](#126-how-do-you-choose-between-cloud-runners-and-self-hosted-runners)
- [127: What changes when a step runs on a Windows or macOS runner?](#127-what-changes-when-a-step-runs-on-a-windows-or-macos-runner)
- [128: How do you keep the Node version the same in Pipelines and on developer machines?](#128-how-do-you-keep-the-node-version-the-same-in-pipelines-and-on-developer-machines)
- [129: How do you build a Node.js project with native modules in Pipelines?](#129-how-do-you-build-a-nodejs-project-with-native-modules-in-pipelines)
- [130: How do you check a Docker image before you deploy it?](#130-how-do-you-check-a-docker-image-before-you-deploy-it)
- [131: What is an SBOM and how do you produce one in a pipeline?](#131-what-is-an-sbom-and-how-do-you-produce-one-in-a-pipeline)
- [132: How do you sign container images in a pipeline?](#132-how-do-you-sign-container-images-in-a-pipeline)
- [133: How do you handle a secret that a tool needs as a file?](#133-how-do-you-handle-a-secret-that-a-tool-needs-as-a-file)
- [134: How do you catch secrets that were committed by mistake?](#134-how-do-you-catch-secrets-that-were-committed-by-mistake)
- [135: How do you use a secret scanner as a gate?](#135-how-do-you-use-a-secret-scanner-as-a-gate)
- [136: How do you handle a monorepo with shared libraries and separate versions?](#136-how-do-you-handle-a-monorepo-with-shared-libraries-and-separate-versions)
- [137: What does it mean for a deploy step to be idempotent?](#137-what-does-it-mean-for-a-deploy-step-to-be-idempotent)
- [138: How do you isolate test data for each pipeline run?](#138-how-do-you-isolate-test-data-for-each-pipeline-run)
- [139: How do you get the status of a pipeline run through the API?](#139-how-do-you-get-the-status-of-a-pipeline-run-through-the-api)
- [140: How do you run a hotfix through Pipelines?](#140-how-do-you-run-a-hotfix-through-pipelines)
- [141: How do you do a blue-green deploy with Pipelines?](#141-how-do-you-do-a-blue-green-deploy-with-pipelines)
- [142: How do you add a health gate between deploy stages?](#142-how-do-you-add-a-health-gate-between-deploy-stages)
- [143: Why can one large Pipelines file become a problem?](#143-why-can-one-large-pipelines-file-become-a-problem)
- [144: How do you handle a pipeline that waits on manual approval for days?](#144-how-do-you-handle-a-pipeline-that-waits-on-manual-approval-for-days)
- [145: How do you make a pipeline easy to recover when it breaks?](#145-how-do-you-make-a-pipeline-easy-to-recover-when-it-breaks)
- [146: What should you do when a pipe or base image update breaks the build?](#146-what-should-you-do-when-a-pipe-or-base-image-update-breaks-the-build)
- [147: How do you handle permissions across teams that share one workspace?](#147-how-do-you-handle-permissions-across-teams-that-share-one-workspace)
- [148: How do you test a deploy script without deploying to production?](#148-how-do-you-test-a-deploy-script-without-deploying-to-production)
- [149: How would you design the Pipelines setup for orders-api from pull request to production?](#149-how-would-you-design-the-pipelines-setup-for-orders-api-from-pull-request-to-production)
- [150: What is the most common mistake teams make with Bitbucket Pipelines?](#150-what-is-the-most-common-mistake-teams-make-with-bitbucket-pipelines)

---

# Easy Questions (1-50)

## 1: What is Bitbucket Pipelines?

Bitbucket Pipelines is the built-in CI/CD service in Bitbucket Cloud. You describe your build and deploy steps in a YAML file named `bitbucket-pipelines.yml` at the root of the repository. Bitbucket runs those steps in a Docker container for each pipeline run, triggered by pushes, pull requests, tags, schedules or a manual start.

## 2: Where does the Pipelines configuration file go?

The file is named `bitbucket-pipelines.yml` and it sits at the root of the repository, next to the code it builds. Bitbucket reads it from the commit that triggered the run, so a change to the file applies to the same commit that contains it.

## 3: What does a minimal bitbucket-pipelines.yml look like?

```yaml
image: node:20

pipelines:
  default:
    - step:
        name: Install and test
        caches:
          - node
        script:
          - npm ci
          - npm test
```

The top-level `image` sets the default Docker image for every step. The `pipelines` key holds the trigger rules, and `default` runs for every push that does not match a more specific rule.

## 4: What is a pipeline in Bitbucket Pipelines?

A pipeline is one run of the configuration file for a specific commit, branch, tag, pull request or custom trigger. It is made of one or more steps, and each step runs in its own clean container. Steps run in order unless you put them in a `parallel` block.

## 5: What is a step?

A step is a unit of work with its own Docker container, its own `script` section and its own resource limits. Steps are declared under the `step` key. Each step starts with a fresh copy of the repository, so anything the step needs from an earlier step must be passed on through artifacts or caches.

## 6: What is the script section?

The `script` section is a list of shell commands that Bitbucket runs in order inside the step's container. If one command exits with a non-zero code, the step stops and the pipeline fails. The commands run with `/bin/sh` on Linux Docker runners, so you can use normal shell syntax like `&&` and environment variables.

## 7: What does the image key do?

The `image` key picks the Docker image the step runs in, for example `node:20` or `python:3.12`. You can set it at the top of the file for all steps or on each step. If you do not set one, Bitbucket uses its default build image, which is fine for simple shell work but usually too limited for real app builds.

## 8: What is the name key for a step?

The `name` key gives the step a label that shows in the Pipelines UI. Named steps are easier to read in the logs and in failure notifications. Bitbucket does not require it, but a good name helps when you have many steps.

## 9: What are the pipelines sections you can use?

The main sections are `default`, `branches`, `tags`, `bookmarks`, `pull-requests` and `custom`. Each section holds the pipeline definitions for one kind of trigger. The `default` section runs for any push that no other section matches.

## 10: How does a branch pipeline get chosen?

Bitbucket looks at the branch name and runs the matching entry under `branches`. An exact name such as `main` is tried first, then patterns with a wildcard such as `feature/*`. If nothing matches, Bitbucket falls back to `default`.

## 11: What runs when a pull request is opened or updated?

The `pull-requests` section runs for pull requests. Under it, `default` runs for every pull request, and you can add patterns like `**` or a specific destination branch to narrow it down. This is the usual place to run tests and linters before a merge.

## 12: What is the tags section for?

The `tags` section defines pipelines that run when a tag is pushed. Teams often use it to build a release artifact or to deploy to production when a version tag such as `v1.4.0` appears. You can match tags with patterns, for example `v*`.

## 13: What is a custom pipeline?

A custom pipeline lives under `pipelines: custom:` and does not run automatically on a push. You start it by hand from the Pipelines page, on a schedule, or through the API. Custom pipelines suit tasks like database migrations, nightly reports or a manual release.

## 14: Can you start a pipeline by hand?

Yes. From the Pipelines page you can run a branch, a tag or a custom pipeline. The Run pipeline dialog lets you pick the branch or commit and, for custom runs, an alternate configuration file if the team uses more than one.

## 15: What are scheduled pipelines?

Scheduled pipelines run a pipeline at a set time or interval, for example every night at 02:00 UTC. You create them on the Schedules page under Pipelines in the repository sidebar, and they can target branch or custom pipelines. Use them for nightly builds, dependency checks or cleanup jobs.

## 16: What is the default pipeline section?

The `default` section is the catch-all. If a push happens on a branch that has no specific rule, Bitbucket uses `default`. Many small projects only need this section, while bigger ones add `branches` and `pull-requests` rules on top.

## 17: How do you run two steps at the same time?

Use a `parallel` block. Each item under it is a `step`, and Bitbucket starts them together on separate containers. Parallel steps save time when the jobs are independent, such as unit tests and a linter.

```yaml
pipelines:
  default:
    - parallel:
        - step:
            name: Unit tests
            image: node:20
            script:
              - npm ci
              - npm run test:unit
        - step:
            name: Lint
            image: node:20
            script:
              - npm ci
              - npm run lint
```

## 18: What does the artifacts key do?

The `artifacts` key saves files from a step so that later steps can use them. You list paths or glob patterns such as `dist/**`. Bitbucket uploads the matched files at the end of the step and restores them in the next step that runs.

## 19: How long do artifacts stay available?

Artifacts expire after 14 days. After that, a manual step that depends on them can no longer run with those files, so you have to re-run the build that produced them. Keep this in mind when you plan a manual deployment that might wait a long time for approval.

## 20: What is the caches key?

The `caches` key stores a directory between runs to speed up installs. Bitbucket has predefined caches such as `node`, `pip`, `maven`, `gradle` and `docker`. For the `node` cache, Bitbucket saves `node_modules` and the npm cache, so the next run skips most of the install work.

## 21: How do you define a custom cache?

Put a named cache under `definitions: caches:` and map the name to a path. Then reference the name under the step's `caches` key.

```yaml
definitions:
  caches:
    playwright: ~/.cache/ms-playwright

pipelines:
  default:
    - step:
        image: node:20
        caches:
          - playwright
        script:
          - npx playwright install chromium
```

## 22: What is the definitions section?

The `definitions` section is a place to declare reusable pieces of config. You can define `caches`, `services` and `steps` there, then reference them by name from any pipeline. This keeps long files shorter and avoids copy-paste mistakes.

## 23: What is a service in Pipelines?

A service is a helper container, such as PostgreSQL or Redis, that runs next to your step. You declare it under `definitions: services:` with an image and variables, then add its name to a step's `services` list. Your tests can then connect to it on `localhost`.

## 24: How do you add PostgreSQL for integration tests?

Declare the service in `definitions`, then attach it to the step. Services share the step's network, so the host is `localhost`.

```yaml
definitions:
  services:
    postgres:
      image: postgres:16
      variables:
        POSTGRES_USER: test
        POSTGRES_PASSWORD: test
        POSTGRES_DB: orders_test

pipelines:
  default:
    - step:
        name: Integration tests
        image: node:20
        services:
          - postgres
        script:
          - npm ci
          - npm run test:integration
```

## 25: What is the max-time key?

The `max-time` key sets how many minutes a step can run before Bitbucket stops it. Each step has a maximum build time of 120 minutes, and you can set a lower value with `max-time` to fail hung jobs early. A stopped step marks the pipeline as failed.

## 26: What are repository variables?

Repository variables are key and value pairs that belong to one repository. You set them under the repository settings in the Pipelines variables page, and every pipeline in that repository can read them as environment variables. Mark a variable as secured when it holds a password or token, so Bitbucket hides the value in the logs and in the UI.

## 27: What are workspace variables?

Workspace variables are shared by every repository in a Bitbucket workspace. Use them for values that many repos need, such as a shared Slack webhook or a company-wide registry name. A repository variable with the same name overrides the workspace value.

## 28: What are deployment variables?

Deployment variables belong to one deployment environment, such as `staging` or `production`. A step that sets `deployment: production` gets the production values, so the same script can deploy to different targets without any `if` checks. They are the right place for a production database URL or a production API key.

## 29: How do you read a variable in a script?

Pipelines variables are environment variables, so you read them with the usual shell syntax. In Node.js you read them with `process.env`.

```bash
echo "Deploying $BITBUCKET_BRANCH to $DEPLOY_TARGET"
```

```js
const port = Number(process.env.PORT || 3000);
```

## 30: What are the built-in Bitbucket variables?

Bitbucket sets variables such as `BITBUCKET_BRANCH`, `BITBUCKET_COMMIT`, `BITBUCKET_REPO_SLUG`, `BITBUCKET_WORKSPACE`, `BITBUCKET_BUILD_NUMBER`, `BITBUCKET_PR_ID`, `BITBUCKET_TAG` and `BITBUCKET_CLONE_DIR` for each run. Your scripts can use them to name images, tag releases or find the checked-out code. They are read-only, so you cannot change their values in a step.

## 31: How do you mark a variable as secured?

In the variables UI, tick the Secured box when you add the variable. Secured variables are encrypted at rest, and Bitbucket masks their values in the logs. You still need to avoid echoing them yourself, because a value printed in a modified form can leak.

## 32: Where do pipeline secrets belong?

Secrets belong in secured repository, workspace or deployment variables, never in `bitbucket-pipelines.yml` or in the code. The YAML file is committed to Git, so anything written there is in the history forever. Rotate a secret right away if it was ever committed.

## 33: What is the main Pipelines setting for Docker builds?

To build Docker images inside a step, add `docker` to that step's `services` list. Bitbucket then starts a Docker daemon next to the build container, so commands like `docker build` and `docker push` work. Without this service, the Docker CLI cannot reach a daemon.

```yaml
pipelines:
  default:
    - step:
        name: Build image
        image: node:20
        services:
          - docker
        script:
          - docker build -t orders-api:$BITBUCKET_BUILD_NUMBER .
```

## 34: What is the oidc key?

Setting `oidc: true` on a step gives the step a short-lived OpenID Connect token. Bitbucket puts it in the `BITBUCKET_STEP_OIDC_TOKEN` variable. Cloud providers such as AWS, Google Cloud and Azure can trust that token, so the step can get cloud credentials without storing a long-lived key in variables.

## 35: What is the deployment key used for?

The `deployment` key tags a step with an environment, such as `test`, `staging` or `production`. Bitbucket then records each run on the Deployments dashboard, with the commit and the time. The environment also decides which deployment variables the step can read.

## 36: What are the default deployment environments?

The three built-in environments are `test`, `staging` and `production`. You can use them as they come, and Bitbucket shows them in the Deployments view. When you use more than one environment, the file must list the test environment before staging, and staging before production.

## 37: How do you require someone to approve a deployment?

Add `trigger: manual` to the deployment step. Bitbucket pauses the pipeline at that step, and a user with write access to the repository clicks Run to continue. This is the usual pattern for a production release that needs sign-off.

```yaml
- step:
    name: Deploy to production
    deployment: production
    trigger: manual
    script:
      - ./scripts/deploy.sh
```

## 38: What can go wrong with a manual step?

A manual step only works while the artifacts from earlier steps are still stored, and those expire after 14 days. If the approval waits longer, the step can no longer run with the old files. A safer pattern is to rebuild from the tagged commit before the deployment.

## 39: What is the difference between automatic and manual steps?

An automatic step starts as soon as the earlier step finishes. A manual step waits until a person starts it. Steps are automatic unless you set `trigger: manual`, so you only need to add the key when you want a pause.

## 40: What is a pipe?

A pipe is a ready-made, versioned step that does one job, such as deploying to Amazon S3 or sending a Slack message. Atlassian and partners publish pipes, and you call them with `pipe:` followed by the name and version. You pass its settings as `variables`.

```yaml
- step:
    name: Upload to S3
    script:
      - pipe: atlassian/aws-s3-deploy:1.x.x
        variables:
          AWS_DEFAULT_REGION: us-east-1
          S3_BUCKET: orders-api-static
          LOCAL_PATH: dist
```

## 41: Why should you pin a pipe version?

A pipe version tells Bitbucket which release of the pipe to run. If you use a floating tag, a new release can change behavior in the middle of a sprint. Pin to a major version such as `1.x.x`, or to an exact version when a release must be reproducible.

## 42: How do you pass settings to a pipe?

Use the `variables` key under the `pipe` entry. Each key is the setting name that the pipe documents, and the value can be a plain string or a reference to a secured variable, such as `$AWS_SECRET_KEY`. Never write a secret directly in the YAML file.

## 43: What is a Linux Docker runner?

A Linux Docker runner is the default cloud runner. It starts a fresh container from the step's `image` and runs your script inside it. This is the right choice for almost every Node.js, Python or Java build.

## 44: What is a runner in Bitbucket Pipelines?

A runner is a machine that executes a step. Atlassian hosts cloud runners for you, and you can also register your own self-hosted runners. The `runs-on` key on a step picks which runner should take it.

## 45: What is a self-hosted runner?

A self-hosted runner is a machine that you run inside your own network, such as a Linux server, a Mac or a Windows machine. You install the Bitbucket runner software on it and register it to a workspace or repository. It is useful for builds that need private network access or special hardware.

## 46: How do you send a step to a self-hosted runner?

Add a `runs-on` list to the step. The list must include `self.hosted`, and you add labels that match your runner, such as `linux.shell` or a custom label.

```yaml
- step:
    name: Build on private network
    runs-on:
      - self.hosted
      - linux.shell
      - build-pool
    script:
      - npm ci
      - npm run build
```

## 47: What does the self.hosted label mean?

The `self.hosted` label tells Bitbucket that the step should run on a runner that you manage, not on Atlassian's cloud. Every `runs-on` list for a self-hosted runner must include it. The other labels narrow down which self-hosted runner can take the job.

## 48: What happens if no runner matches the labels?

If no online runner has all the labels you list, the step fails. If matching runners exist but are busy, the step waits in the queue until one is free. Check runner status in the settings before you blame the YAML.

## 49: What is the clone key used for?

The `clone` key controls how Bitbucket fetches the repository. For example, `clone: depth: full` fetches the whole history, which is needed when a tool reads Git tags or log data. The default is a shallow clone, which is faster for most builds.

## 50: What does the condition key do on a step?

The `condition` key runs a step only when the change matches a rule. Under `changesets`, you list `includePaths` or `excludePaths` globs, so a change that touches only the docs can skip a slow deploy. The step is skipped, not failed, when the rule does not match.

```yaml
- step:
    name: Deploy API
    condition:
      changesets:
        includePaths:
          - "services/orders-api/**"
    script:
      - ./scripts/deploy-api.sh
```

# Moderate Questions (51-100)

## 51: How do you cache node_modules correctly?

Use the predefined `node` cache on each step that installs packages, and run `npm ci` in the step. The cache keeps the npm download cache and the install results between runs. Keep the lock file committed, because the cache key and the install both depend on it being stable.

```yaml
pipelines:
  default:
    - step:
        name: Install
        image: node:20
        caches:
          - node
        script:
          - npm ci
```

## 52: Why should a pipeline use npm ci instead of npm install?

`npm ci` installs exactly the versions in `package-lock.json` and fails if the lock file and `package.json` disagree. It also deletes an existing `node_modules` folder first. That makes the build repeatable, which is what you want on a CI server.

## 53: How do you pass build output from one step to the next?

Add the output folder to the `artifacts` list of the first step, such as `dist/**`. The next step then gets those files at the same paths. Anything not listed under `artifacts` is gone when the first step ends.

## 54: Why is a file missing in the deploy step even though the build ran?

Each step starts in a new container with a fresh clone of the repository. Files that the build created are not carried over unless you list them in `artifacts`. Check the `artifacts` paths first when a later step says a file does not exist.

## 55: How do you split a slow test suite across parallel steps?

Create several parallel steps, each running a slice of the tests. The slices can be picked with a test runner option, or by passing an index that each step sets. Then gather the results in a final step that runs after the parallel block.

```yaml
- parallel:
    - step:
        name: Tests shard 1
        image: node:20
        caches:
          - node
        script:
          - npm ci
          - npx jest --shard=1/2
    - step:
        name: Tests shard 2
        image: node:20
        caches:
          - node
        script:
          - npm ci
          - npx jest --shard=2/2
```

## 56: What does the after-script key do?

The `after-script` key runs commands after `script`, even when `script` fails. It suits cleanup work, such as uploading a test report or stopping a local service. Its exit code does not decide the step result, so a failure in `after-script` does not turn a passing step red.

## 57: How do you check that an API is up after a deploy?

Run a small Node.js health check at the end of the deploy step. Use the global `fetch` in Node 20 with a timeout, and exit with a non-zero code when the response is not OK. A non-zero exit fails the step and marks the deployment as failed.

```js
// scripts/health-check.js
const url = process.env.HEALTH_URL;

async function check() {
  const res = await fetch(url, { signal: AbortSignal.timeout(5000) });
  if (!res.ok) {
    throw new Error(`Health check failed with status ${res.status}`);
  }
  console.log("Health check passed");
}

check().catch((err) => {
  console.error(err.message);
  process.exit(1);
});
```

## 58: How do you make a passing pipeline a requirement for merging?

Use branch restrictions on the target branch, such as `main`. Turn on the check that requires a successful build before merge, so the pull request cannot be merged while its pipeline is failing or still running. You can also require a set number of approvals in the same place.

## 59: How do you run a pipeline only when one folder changes?

Use a `condition` with `changesets` and `includePaths` on the steps that build that folder. In a monorepo, one configuration file can hold a separate step for each service, and each one runs only when its folder changed. This saves build minutes.

## 60: How do you give each environment its own settings?

Set the same variable name in each deployment environment, such as `API_URL` in `staging` and `production`. The deploy step uses `deployment: staging` or `deployment: production`, so it reads the matching value. The script stays the same, and only the variables change.

## 61: How do you run database migrations as part of a deploy?

Add a step before the app deploy that runs your migration script with the target database URL from a deployment variable. Keep the migration idempotent, so a retry does not break the schema. Run it with `trigger: manual` when a migration needs a person to check it first.

```yaml
- step:
    name: Migrate production database
    deployment: production
    trigger: manual
    image: node:20
    script:
      - npm ci
      - node scripts/migrate.js
```

## 62: How do you send a Slack message when a pipeline fails?

Add a step that uses the `atlassian/slack-notify` pipe with `after-script`, or a final step with a `condition` that checks the build status. Store the webhook URL as a secured variable. The message can include `BITBUCKET_BRANCH` and `BITBUCKET_BUILD_NUMBER` so people know which run broke.

## 63: How do you build and push a Docker image?

Use an image that includes the Docker CLI, add `docker` to `services`, log in with secured variables, then build and push. Pipe the password to `docker login` through `--password-stdin` so it stays out of the process list.

```yaml
- step:
    name: Build and push image
    image: docker:27
    services:
      - docker
    script:
      - echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
      - docker build -t myorg/orders-api:$BITBUCKET_COMMIT .
      - docker push myorg/orders-api:$BITBUCKET_COMMIT
```

## 64: Why tag an image with the commit hash?

A commit hash tag ties the image to one exact commit, so you can always find the source code behind a running container. The built-in `BITBUCKET_COMMIT` variable gives you that value. Pair it with a readable tag, such as a version, when you need one.

## 65: How do you publish a release from a tag?

Create a `tags` entry with a pattern such as `v*`. In that pipeline, build the code, run the tests, then build and push a versioned image or upload a package. Use `BITBUCKET_TAG` to read the version name inside the script.

## 66: How do you reuse a step in several pipelines?

Define the step once under `definitions: steps:` and give its `step` block a YAML anchor, such as `&build-step`. Each pipeline then reuses it with the alias `*build-step`. This avoids copy and paste, and a fix in one place applies to every pipeline that uses it.

## 67: How do you give a heavy build more memory?

Set `size: 2x` on the step. A larger size doubles the CPU and memory for that step, which helps with big webpack builds or heavy Docker layers. It costs more build minutes, so use it only for steps that need it.

## 68: What do the step sizes mean?

Sizes like `1x` and `2x` set how much CPU and memory a step gets. The larger sizes cost more build minutes per run. On self-hosted runners, the valid sizes are `1x`, `2x`, `4x` and `8x`, which map to 4 GB, 8 GB, 16 GB and 32 GB of memory.

## 69: How do you use a private Docker image for a step?

Write the `image` key as a map with `name`, `username` and `password`. Keep the password in a secured variable and reference it with `$`. Bitbucket then pulls the image with those credentials. Use a dedicated read-only registry token for this.

```yaml
- step:
    name: Use private image
    image:
      name: myorg/build-tools:2.4
      username: $REGISTRY_USER
      password: $REGISTRY_TOKEN
    script:
      - ./scripts/build.sh
```

## 70: How do you test the API against Redis?

Declare a Redis service under `definitions: services:` and add it to the step's `services` list. The test code connects to `localhost` on the default Redis port. This tests real Redis behavior instead of a mock.

## 71: How do you run tests on several Node.js versions?

Create one parallel step for each version, each with its own `image`, such as `node:18`, `node:20` and `node:22`. Each step runs the same `npm ci` and `npm test` commands. A failure in any version fails the pipeline.

## 72: How do you handle a flaky test in a pipeline?

Fix the cause first, such as a race condition or a shared database row. As a short-term measure, retry the test command in the script with a small shell loop, and record the flaky test in a tracker. Do not hide it with `|| true`, because that hides real failures too.

## 73: How do you debug a step that fails only in Pipelines?

Reproduce the step locally with the same image, for example `docker run -it node:20 bash`, and run the same commands. Check the Node version, the environment variables and the file paths, since the Linux container is often different from a laptop. Add `echo` lines or print `node -v` at the top of the script to see the real values.

## 74: How do you deploy to AWS without storing access keys?

Set `oidc: true` on the deploy step, and create an IAM role in AWS that trusts the Bitbucket OIDC identity. The step reads `BITBUCKET_STEP_OIDC_TOKEN`, and the AWS CLI or SDK exchanges it for short-lived credentials. This removes long-lived keys from repository variables.

## 75: How do you keep secrets out of logs?

Store the values as secured variables, so Bitbucket masks them in the logs. Avoid commands like `set -x` or `echo` on a secret, because a debug line can print a value that masking does not catch. Pass secrets to tools through environment variables, not as command line arguments.

## 76: How do you run pipelines on every pull request but deploy only from main?

Put the test and lint steps under `pull-requests`, and put the deploy steps under `branches: main`. Each pull request then gets fast checks, and only a merged commit on `main` reaches an environment. Keep the deploy steps out of the `pull-requests` section so a reviewer's branch never deploys.

## 77: What is the difference between a branch pipeline and a pull request pipeline?

A branch pipeline runs when a commit is pushed to a branch. A pull request pipeline runs for commits that belong to an open pull request. Both can match the same commit, so keep their jobs separate to avoid running the same tests twice.

## 78: How do you roll back a bad deployment?

The simplest way is to redeploy the previous good image or artifact, which you can find from the Deployments dashboard or from the commit hash tag. Some teams keep a manual pipeline named `rollback` that takes a version as input. Test the rollback path before you need it.

## 79: What is the Deployments dashboard?

The Deployments dashboard lists each environment, such as `test`, `staging` and `production`, with the commit and pipeline that last deployed there. It also shows the history of past deployments. Use it to answer the question "what is running in production right now?"

## 80: How do you limit who can deploy to production?

Use deployment permissions on the production environment to restrict who can run a deployment. Pair that with a manual trigger, so a person with the right access must start the step. Keep the list of users small and review it when people change roles.

## 81: How do you run a pipeline with a different configuration file?

From the Run pipeline dialog, choose an alternate file for a manual or API-triggered run. This is useful when a team keeps a separate file for a long migration job. Regular push and pull request runs always read the default `bitbucket-pipelines.yml`.

## 82: How do you schedule a nightly security audit?

Create a scheduled pipeline on a branch or a custom pipeline, and run `npm audit` in a step. Use `npm audit --audit-level=high` so only serious findings fail the run. Send the failure to Slack so someone sees it the next morning.

```yaml
pipelines:
  custom:
    nightly-audit:
      - step:
          name: Audit dependencies
          image: node:20
          script:
            - npm ci
            - npm audit --audit-level=high
```

## 83: How do you keep test reports after a run?

Save the report folder as an `artifacts` entry, such as `reports/**`. Bitbucket keeps the files for the artifact expiry period, and anyone with access can download them from the run. This gives reviewers a way to read failures without rerunning the job.

## 84: What happens to a global npm install in a pipeline?

Each step runs in a fresh container, so a global install in one step is gone in the next. Put `npm install -g` in the same step that uses the tool, or add the tool to `devDependencies` and call it through `npx`. The `npx` route also keeps the version pinned by the lock file.

## 85: How do you install an operating system package in a step?

Use `apt-get` in a Debian-based image, and run `apt-get update` before `apt-get install -y`. Choose an image that already has the tool when you can, since installs add time to every run. Pin the image tag so the package versions do not change under you.

## 86: How do you run Playwright end-to-end tests in Pipelines?

Use the official Playwright Docker image as the step's `image`, so the browsers are already installed. Run `npm ci` and then `npx playwright test`. Save the HTML report as an artifact so failing runs keep their screenshots and traces.

## 87: How do you split a monorepo build so each service builds on its own?

Create one step per service with a `condition` that checks its folder with `includePaths`. The steps can run in a `parallel` block, so independent services build at the same time. Shared code changes should list the shared folder in each affected service's `includePaths`.

## 88: How do you stop two production deploys from running at the same time?

Use a concurrency control for the deployment. Bitbucket supports concurrency groups that allow only one run at a time for a given group, which suits production deploys. Check the current setting in the docs before you copy a key, since this feature has changed over time.

## 89: How do you keep one configuration file readable for many environments?

Use YAML anchors for shared blocks, such as the Node image and the cache list. Give each environment its own deploy step with `deployment:` and a deployment variable set. The file stays short, and the differences between environments are easy to spot.

## 90: How do you see which pipeline ran for a commit?

Open the commit in Bitbucket, or look at the build status icon next to it. A pull request shows its pipeline status on the Overview page. The status icon links to the full run, with each step and its logs.

## 91: How do you trigger a pipeline through the Bitbucket REST API?

Send a POST request to the repository's pipelines endpoint with a target that names the branch. Authenticate with a repository access token or an API token that has pipeline write permission. Store the token as a secured variable in whatever system calls the API.

```js
const workspace = "myteam";
const repo = "orders-api";

async function runPipeline(branch) {
  const res = await fetch(
    `https://api.bitbucket.org/2.0/repositories/${workspace}/${repo}/pipelines/`,
    {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.BITBUCKET_TOKEN}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        target: {
          ref_type: "branch",
          type: "pipeline_ref_target",
          ref_name: branch,
        },
      }),
    },
  );
  if (!res.ok) throw new Error(`Trigger failed with status ${res.status}`);
  return res.json();
}

runPipeline("main").then((run) => console.log(run.build_number));
```

## 92: How do you use the default pipeline for a small Node.js API?

Use one `default` section with a `node` image, a `node` cache, and steps for install, lint, test and build. This is enough for a small API that deploys from every push to a single environment. Add branch and tag rules only when the project grows.

## 93: How do you start the API before running integration tests?

Start the server in the background with `npm start &`, then wait until the health endpoint responds. A small loop with `curl` can do the wait, and it should stop after a fixed number of tries. Stop the server in `after-script` so the step ends cleanly.

```yaml
- step:
    name: Integration tests
    image: node:20
    caches:
      - node
    script:
      - npm ci
      - npm start &
      - for i in $(seq 1 30); do curl -sf http://localhost:3000/health && break; sleep 1; done
      - npm run test:integration
```

## 94: How do you read the app version inside a step?

Read the `version` field from `package.json` with Node, for example `node -p "require('./package.json').version"`. Use the value in an image tag or a release name. This keeps the version in one place, which is the file the team already edits for a release.

## 95: What should you do when a build gets close to the 120-minute limit?

Split the job into smaller parallel steps, add caches for installs and build output, and remove work that repeats on every run. Use `max-time` to fail hung steps early. If a job is still too long, move it to a larger size or a self-hosted runner.

## 96: How do you find the slowest step in a pipeline?

Open the pipeline run and look at the duration for each step in the run view. Compare runs over time to see which step grew. Most slow runs come from install steps without a cache or from large test suites that could run in parallel.

## 97: How do you rotate a secret used by a pipeline?

Create the new secret in the target system, update the secured variable in Bitbucket, and run a pipeline to confirm the new value works. Then revoke the old secret. Doing it in that order avoids a gap where deploys fail.

## 98: How do you clean up old images and artifacts?

Artifacts expire on their own after 14 days, so you do not need to delete them. For container images, set a retention rule in the registry, because old tags stay there until someone removes them. Keep the tags you still need for rollbacks.

## 99: How do you deploy only after the tests pass?

Put the deploy step after the test step in the same pipeline, with no `parallel` block between them. Bitbucket runs steps in order, and a failed step stops the rest of the pipeline. Deployment steps that depend on tests should never sit in a parallel group with them.

## 100: What is a good structure for a Pipelines file that deploys to three environments?

Use one build step that creates an artifact or image, then a test step, then one deploy step per environment in order: test, staging, production. Each deploy step sets `deployment` to its environment. Put production behind `trigger: manual`, and reuse the same artifact or image for every environment.

# Advanced Questions (101-150)

## 101: How does a self-hosted runner reach Bitbucket?

The runner software opens outbound HTTPS connections to Bitbucket and asks for work. Because the runner starts the conversation, you do not have to open inbound ports on the runner's network. This helps when the runner sits behind a firewall, but the runner still needs outbound access to Bitbucket and to any registries it pulls from.

## 102: What is the main risk of running pull request code on a self-hosted runner?

Anyone who can open a pull request can run code on the runner, and that code can read files, use the network or reach internal services. If the runner holds secrets or sits on a private network, a malicious change can reach them. Limit the runner to trusted branches, or run untrusted work on isolated machines with no secrets.

## 103: Why use ephemeral runners?

An ephemeral runner takes one job and then is destroyed or reset, so no files or processes leak from one run to the next. This protects against a bad job leaving behind malware or stale credentials. It costs more setup time, but it makes runs more predictable.

## 104: How do you scale self-hosted runners for busy periods?

Register more runners with the same labels, so a step can use any of them. Steps wait in the queue when all matching runners are busy, which is the signal to add capacity. You can also split work across two label sets, such as one for builds and one for deploys, so deploys do not wait behind test runs.

## 105: How do Bitbucket caches decide whether they can be restored?

A cache is found by its name, and Bitbucket scopes caches to branches. A new branch can start with a cold cache when it has no earlier entry to restore. Read the current caching docs for the exact scope rules before you rely on a cache in a tight release window.

## 106: How do caches differ from artifacts?

Caches store data to speed up later runs, and they can be missing without breaking the build. Artifacts pass exact files from one step to the next within a run, and they expire after 14 days. Do not depend on a cache for a file that a deploy needs, because a cache miss does not fail the step.

## 107: What is cache poisoning, and how do you reduce it?

Cache poisoning happens when a bad or malicious build writes a bad file into a cache that later builds restore. Reduce the risk by keeping caches to package manager stores, not build output that runs in production. Keep cache writes on trusted branches, and clear a cache when you suspect it holds bad data.

## 108: Why pin an image by digest?

A tag such as `node:20` can point to a new image without warning. A digest, written as `node@sha256:...`, names one exact image and does not change. Pinning by digest makes builds repeatable and blocks a silent swap of the base image.

## 109: What are the supply chain risks of using pipes?

A pipe is code that runs inside your step with access to the step's variables. A compromised or badly written pipe could leak secrets or change the build output. Pin the pipe to a version, read its source before you rely on it, and give it only the variables it needs.

## 110: How do you limit an OIDC role so only one branch can deploy?

The OIDC token has claims about the repository, branch and deployment environment. The cloud role's trust policy can check those claims, so only a token from the `main` branch or the `production` environment is accepted. Writing the condition in the trust policy is more reliable than checking the branch name in the script.

## 111: How do you deploy to Kubernetes from Pipelines without a long-lived kubeconfig?

Use OIDC to get short-lived cloud credentials, then exchange them for cluster access through the cloud provider's auth flow. Give the role only the RBAC rights it needs in one namespace. Avoid storing a full admin kubeconfig in a variable, since it is valid until someone revokes it.

## 112: How would you run a canary release from Pipelines?

Deploy the new version to a small share of traffic, then run a health check and an error-rate check against the canary. Use a manual step to promote the canary to full traffic, or an automatic rollback when the check fails. The traffic split itself lives in the load balancer or service mesh, not in the pipeline.

## 113: How do you run database migrations with zero downtime?

Use the expand and contract pattern. First add new columns or tables that old and new code both accept, then deploy the code, then remove the old schema in a later release. Each migration should work with the code that is running before and after it.

## 114: Why should a deploy use an immutable artifact?

An immutable image or package cannot change after it is built, so the same bytes reach every environment. If a deploy goes wrong, you can roll back to a known image by its tag or digest. Mutable tags like `latest` make it unclear which code is running.

## 115: Why build once and promote, instead of rebuilding for each environment?

Rebuilding can pull newer dependencies or a different base image, so staging might test code that differs from production. Build one artifact, test it, and promote that exact artifact through each environment. The only differences should come from environment variables.

## 116: How do you run Terraform from Pipelines safely?

Run `terraform plan` in a step on pull requests, and save the plan output as an artifact for review. Run `terraform apply` only on the main branch, behind a manual trigger, and use a remote state backend with locking. Use OIDC for the cloud credentials rather than long-lived keys.

## 117: How do you control build minute costs?

Skip steps with `condition` when their inputs did not change, cache installs, and use parallel steps only where they save wall time. Size up only the heavy steps, and stop running full test suites on documentation-only changes. Review the minutes used per step each month.

## 118: How can you track deployment frequency and lead time with Pipelines?

Each deployment appears on the Deployments dashboard with its time and commit, so you can count deploys per week. Lead time is the gap between a commit and its production deploy, which you can compute from commit timestamps and the deploy record. The Bitbucket REST API can export this data for a dashboard.

## 119: How do you manage flaky tests across a large team?

Track each flaky test in a list with an owner, and move it to a quarantine job that runs but does not block merges. Set a time limit for the quarantine, so tests return to the main suite after they are fixed. Count retries separately, so flakiness does not hide inside a green build.

## 120: How do you split tests by timing instead of by count?

Save the duration of each test file as an artifact or in a file in the repository, then group files so each parallel step gets about the same total time. A splitter script reads the timing file and writes one list per shard. Equal counts often leave one shard much slower than the others.

## 121: How do you check a Pipelines change before merging it?

Run the change on a feature branch so its pipeline shows the result, and use the pipeline editor, which checks the YAML syntax. Keep a small set of steps that run only on the config file change. For a risky edit, run a custom pipeline that does a dry run, then merge.

## 122: How do you make a Node.js API deploy zero-downtime?

Start the new version alongside the old one, check its health endpoint, then shift traffic. Handle `SIGTERM` in the app so it finishes in-flight requests before it exits. Keep the health check honest, so it fails when the database or a required service is down.

```js
const server = app.listen(3000, () => {
  console.log("orders-api listening on port 3000");
});

process.on("SIGTERM", () => {
  server.close(() => process.exit(0));
});
```

## 123: What do you do when a job cannot finish inside 120 minutes?

Split the job into smaller steps that pass artifacts forward, which can each run within the limit. If one step still needs more time, move it to a self-hosted runner with a larger size, or run it on an external job runner and report the result back to Bitbucket. Do not raise the limit by hacking the file, since the platform limit is the real constraint.

## 124: How do you audit who changed a pipeline or a variable?

The `bitbucket-pipelines.yml` file has Git history, so every change shows an author and commit. Workspace audit logs record changes to settings and access. Review variable and permission changes on a regular schedule, and rotate any secret that a departing member could have read.

## 125: How would you move a Jenkins pipeline to Bitbucket Pipelines?

Map each Jenkins stage to a Pipelines step, and each agent label to an image or a runner label. Move credentials into secured variables or OIDC, and replace Jenkins plugins with pipes or plain shell commands. Run both systems in parallel for a few weeks and compare results before you turn Jenkins off.

## 126: How do you choose between cloud runners and self-hosted runners?

Cloud runners cost nothing to operate and update themselves, so they suit most teams. Self-hosted runners give you private network access, custom hardware and control over the machine image, but you must patch and scale them. Start with cloud runners, and move a job only when it needs something they cannot give.

## 127: What changes when a step runs on a Windows or macOS runner?

Paths use backslashes on Windows, shell syntax differs in PowerShell, and native modules must be built for that platform. A Node.js package with a native addon may need a compiler that the Linux image has but the Windows runner does not. Test the exact runner type you deploy from, not a similar one.

## 128: How do you keep the Node version the same in Pipelines and on developer machines?

Put the version in an `.nvmrc` file or in the `engines` field of `package.json`, and read the same value in the pipeline image tag. Pick the matching `node:<major>` image, then pin the full version if you need exact builds. A mismatch between laptop and pipeline is a common source of "works on my machine" bugs.

## 129: How do you build a Node.js project with native modules in Pipelines?

Use an image that includes Python, `make` and a C++ compiler, or install them in a setup step. Native addons such as `bcrypt` need `node-gyp` to build against the image's Node version. Pick a prebuilt package or a slim image where possible, since compiling adds minutes to every run.

## 130: How do you check a Docker image before you deploy it?

Run the image as a container in the pipeline, then call its health endpoint with `curl`. Scan the image with a tool such as Trivy and fail the step on high or critical findings. Only push the image to the registry after both checks pass.

## 131: What is an SBOM and how do you produce one in a pipeline?

An SBOM, or software bill of materials, lists every package and version in a build. A tool such as Syft can create one from a Docker image or a folder, and you save the file as an artifact. Keep it with the release, so you can answer which version of a library shipped.

## 132: How do you sign container images in a pipeline?

Sign the image with a tool such as Cosign after it is pushed, then verify the signature before a deploy. Keyless signing uses the pipeline's OIDC identity, so you avoid storing a private key. The deploy step checks the signature and refuses unsigned images.

## 133: How do you handle a secret that a tool needs as a file?

Write the file from a secured variable inside the step, set its permissions to owner-only, and remove it at the end in `after-script`. Do not commit the file or print its contents. Some tools accept the value through an environment variable, which is simpler and safer.

## 134: How do you catch secrets that were committed by mistake?

Run a secret scanner such as Gitleaks as the first step of a pull request pipeline. Fail the build when it finds a match, and make the check a required merge rule. If a secret slips through, rotate it and remove it from history, since deleting the latest commit is not enough.

## 135: How do you use a secret scanner as a gate?

Add a step that runs `gitleaks detect` on the repository, and let it exit non-zero when it finds a leak. Put the step at the top of the pull request pipeline, so the check finishes before the expensive steps. Tune the allowlist for known false positives, and keep the list short and reviewed.

## 136: How do you handle a monorepo with shared libraries and separate versions?

Use `includePaths` on each service, and include the shared library folder in every service that depends on it. Publish the shared library through its own tagged pipeline, then have the services pin the published version. This keeps a change in one library from silently breaking every service at once.

## 137: What does it mean for a deploy step to be idempotent?

Running the same deploy twice leaves the system in the same state as running it once. Use commands that compare desired and current state, like `kubectl apply` or `terraform apply`, rather than scripts that create resources blindly. Idempotent deploys make a retry after a timeout safe.

## 138: How do you isolate test data for each pipeline run?

Give each run its own database name, such as `orders_test_$BITBUCKET_BUILD_NUMBER`, or start a fresh service container for each step. Clean up the data in `after-script` when the database is shared. This stops two parallel runs from reading each other's rows.

## 139: How do you get the status of a pipeline run through the API?

Call the pipeline's endpoint with its UUID, and read the `state` object. The `state.name` field shows whether the run is still going or has completed, and the result is in the nested state. Poll with a backoff, and do not poll faster than you need to.

## 140: How do you run a hotfix through Pipelines?

Branch from the tag that is in production, fix the bug, and open a pull request against the hotfix branch. Run the normal tests, then deploy the hotfix from its own tag, with the manual approval step still in place. Merge the fix back into the main development line afterwards.

## 141: How do you do a blue-green deploy with Pipelines?

Deploy the new version to an idle environment, run health and smoke checks there, and then switch the load balancer or DNS record to point at it. The old environment stays up for a short window so you can switch back quickly. The pipeline runs the steps, but the traffic switch belongs to the infrastructure layer.

## 142: How do you add a health gate between deploy stages?

After each deploy, run a script that polls the health endpoint and checks a metric, such as error rate, for a set time. Fail the step when the check does not pass within the window. A failed gate stops the next environment from getting the release.

## 143: Why can one large Pipelines file become a problem?

A big file is hard to review, and small edits can break unrelated jobs. Shared anchors and definitions help, but at some point the logic belongs in scripts stored in the repository. Keep the YAML as a list of clear steps, and put the detail in tested scripts.

## 144: How do you handle a pipeline that waits on manual approval for days?

The artifacts that the manual step needs expire after 14 days, so a long wait can break the deploy. Rebuild from the tag just before the approval window, or move the artifact to a registry that you control. Tell the approver how long the run is valid, so they do not click Run too late.

## 145: How do you make a pipeline easy to recover when it breaks?

Keep the last known good version of the YAML in Git, so a revert restores the old behavior. Pin pipes and images, so an upstream change does not break you without warning. Write a short runbook for manual deploys in case the pipeline itself is down.

## 146: What should you do when a pipe or base image update breaks the build?

Revert the version pin to the last working one, and open a ticket for the upgrade. Test the new version on a branch before you change the main pin. Pinning by version and digest makes the rollback a one-line change.

## 147: How do you handle permissions across teams that share one workspace?

Give each team access only to the repositories it owns, and limit deployment permissions to the people who ship to that environment. Use separate runner groups for teams with different security needs. Review access when people move between teams.

## 148: How do you test a deploy script without deploying to production?

Run it against staging with the same code path, and add a dry-run flag that prints the actions without making them. Use a local container or a test account for the cloud calls. A deploy script should be tested in the same way as the app.

## 149: How would you design the Pipelines setup for orders-api from pull request to production?

On a pull request, run install, lint, unit tests, integration tests with PostgreSQL as a service, and a Gitleaks scan. On merge to `main`, build a Docker image tagged with `BITBUCKET_COMMIT`, scan and sign it, then deploy it to `test` and `staging` automatically. Deploy to `production` as a manual step with deployment permissions, reusing the same image, and run a health gate after each deploy.

## 150: What is the most common mistake teams make with Bitbucket Pipelines?

Teams often put secrets in the YAML file, use floating image tags, and rebuild the app for each environment. They also treat artifacts as permanent storage and forget that they expire after 14 days. A clean setup uses secured variables or OIDC, pinned versions, one immutable build promoted through each environment, and steps that depend on each other in the right order.
