# CI Pipeline Speed Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about making continuous integration (CI) pipelines faster: 50 easy, 50 moderate and 50 advanced. The examples use GitHub Actions and, where it helps, GitLab CI. Action versions are the latest major releases checked in December 2026 (actions/cache v6, actions/setup-node v7, actions/checkout v7, docker/build-push-action v7). Node.js examples use plain JavaScript.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a CI pipeline?](#1-what-is-a-ci-pipeline)
- [2: Why does a slow CI pipeline matter?](#2-why-does-a-slow-ci-pipeline-matter)
- [3: What is the difference between a workflow, a job and a step in GitHub Actions?](#3-what-is-the-difference-between-a-workflow-a-job-and-a-step-in-github-actions)
- [4: Why are hosted CI runners often slow at the start of a job?](#4-why-are-hosted-ci-runners-often-slow-at-the-start-of-a-job)
- [5: What does npm ci do differently from npm install?](#5-what-does-npm-ci-do-differently-from-npm-install)
- [6: Why should you commit the lockfile for CI?](#6-why-should-you-commit-the-lockfile-for-ci)
- [7: What does actions/setup-node with cache: npm do?](#7-what-does-actionssetup-node-with-cache-npm-do)
- [8: What is the actions/cache action used for?](#8-what-is-the-actionscache-action-used-for)
- [9: What is a cache key?](#9-what-is-a-cache-key)
- [10: What are restore-keys in actions/cache?](#10-what-are-restore-keys-in-actionscache)
- [11: What does hashFiles do?](#11-what-does-hashfiles-do)
- [12: Does a cache saved on one branch help another branch?](#12-does-a-cache-saved-on-one-branch-help-another-branch)
- [13: How much space do GitHub Actions caches get?](#13-how-much-space-do-github-actions-caches-get)
- [14: What is a cache miss and why does it hurt?](#14-what-is-a-cache-miss-and-why-does-it-hurt)
- [15: What does the path input of actions/cache accept?](#15-what-does-the-path-input-of-actionscache-accept)
- [16: What is the difference between a job and a step for timing?](#16-what-is-the-difference-between-a-job-and-a-step-for-timing)
- [17: What does needs do in a workflow?](#17-what-does-needs-do-in-a-workflow)
- [18: What is a matrix strategy?](#18-what-is-a-matrix-strategy)
- [19: How do you run a job on several Node.js versions at once?](#19-how-do-you-run-a-job-on-several-nodejs-versions-at-once)
- [20: What does fail-fast do in a matrix?](#20-what-does-fail-fast-do-in-a-matrix)
- [21: What does max-parallel do?](#21-what-does-max-parallel-do)
- [22: What is concurrency in GitHub Actions?](#22-what-is-concurrency-in-github-actions)
- [23: Why should you cancel old runs on a pull request?](#23-why-should-you-cancel-old-runs-on-a-pull-request)
- [24: What are path filters?](#24-what-are-path-filters)
- [25: What is a drawback of workflow-level path filters?](#25-what-is-a-drawback-of-workflow-level-path-filters)
- [26: What does actions/checkout do by default?](#26-what-does-actionscheckout-do-by-default)
- [27: How does fetch-depth affect speed?](#27-how-does-fetch-depth-affect-speed)
- [28: What is the setup cost of a runner?](#28-what-is-the-setup-cost-of-a-runner)
- [29: What is a Docker layer?](#29-what-is-a-docker-layer)
- [30: Why should you copy package.json before the source code in a Dockerfile?](#30-why-should-you-copy-packagejson-before-the-source-code-in-a-dockerfile)
- [31: What is .dockerignore for?](#31-what-is-dockerignore-for)
- [32: What is BuildKit?](#32-what-is-buildkit)
- [33: What does docker/setup-buildx-action do?](#33-what-does-dockersetup-buildx-action-do)
- [34: What is a flaky test?](#34-what-is-a-flaky-test)
- [35: How do you measure how long a CI pipeline takes?](#35-how-do-you-measure-how-long-a-ci-pipeline-takes)
- [36: What is queue time?](#36-what-is-queue-time)
- [37: What is a timeout and why set one?](#37-what-is-a-timeout-and-why-set-one)
- [38: What is the default timeout for a GitHub Actions job?](#38-what-is-the-default-timeout-for-a-github-actions-job)
- [39: How do artifacts differ from caches?](#39-how-do-artifacts-differ-from-caches)
- [40: What version of actions/upload-artifact should you use?](#40-what-version-of-actionsupload-artifact-should-you-use)
- [41: What is a self-hosted runner?](#41-what-is-a-self-hosted-runner)
- [42: What does workflow_dispatch do?](#42-what-does-workflow_dispatch-do)
- [43: How can you skip CI for a commit that only changes docs?](#43-how-can-you-skip-ci-for-a-commit-that-only-changes-docs)
- [44: What is npm ci --omit=dev used for?](#44-what-is-npm-ci---omitdev-used-for)
- [45: Why might a fresh npm ci take a minute even with a cache?](#45-why-might-a-fresh-npm-ci-take-a-minute-even-with-a-cache)
- [46: What is pnpm and why is it fast in CI?](#46-what-is-pnpm-and-why-is-it-fast-in-ci)
- [47: What does pnpm/action-setup do?](#47-what-does-pnpmaction-setup-do)
- [48: What does --frozen-lockfile do in pnpm?](#48-what-does---frozen-lockfile-do-in-pnpm)
- [49: Should you run tests in parallel within one job?](#49-should-you-run-tests-in-parallel-within-one-job)
- [50: What is one quick win for most slow pipelines?](#50-what-is-one-quick-win-for-most-slow-pipelines)

### Moderate Questions (51-100)

- [51: How does the cache option in actions/setup-node decide the cache key?](#51-how-does-the-cache-option-in-actionssetup-node-decide-the-cache-key)
- [52: Why does setup-node caching fail with "Dependencies lock file is not found"?](#52-why-does-setup-node-caching-fail-with-dependencies-lock-file-is-not-found)
- [53: What is the difference between actions/cache and actions/cache/restore plus actions/cache/save?](#53-what-is-the-difference-between-actionscache-and-actionscacherestore-plus-actionscachesave)
- [54: Why cache the npm download folder and not node_modules?](#54-why-cache-the-npm-download-folder-and-not-node_modules)
- [55: What risks come with caching node_modules?](#55-what-risks-come-with-caching-node_modules)
- [56: How do you cache Playwright browser binaries?](#56-how-do-you-cache-playwright-browser-binaries)
- [57: How do you cache the TypeScript build output?](#57-how-do-you-cache-the-typescript-build-output)
- [58: What is Turborepo's remote cache?](#58-what-is-turborepos-remote-cache)
- [59: How do you run only the affected packages in Turborepo?](#59-how-do-you-run-only-the-affected-packages-in-turborepo)
- [60: How do you run only the affected projects in Nx?](#60-how-do-you-run-only-the-affected-projects-in-nx)
- [61: Why is affected-only testing risky?](#61-why-is-affected-only-testing-risky)
- [62: How does a remote cache differ from actions/cache?](#62-how-does-a-remote-cache-differ-from-actionscache)
- [63: What is test sharding?](#63-what-is-test-sharding)
- [64: How do you shard Vitest across CI jobs?](#64-how-do-you-shard-vitest-across-ci-jobs)
- [65: How do you shard Jest across CI jobs?](#65-how-do-you-shard-jest-across-ci-jobs)
- [66: How do you shard Playwright?](#66-how-do-you-shard-playwright)
- [67: How do you merge Playwright blob reports?](#67-how-do-you-merge-playwright-blob-reports)
- [68: Why does a shard count need to match the runner count?](#68-why-does-a-shard-count-need-to-match-the-runner-count)
- [69: How do you balance shards by test time?](#69-how-do-you-balance-shards-by-test-time)
- [70: What is the critical path in a pipeline?](#70-what-is-the-critical-path-in-a-pipeline)
- [71: How do you run lint and type checks in parallel with tests?](#71-how-do-you-run-lint-and-type-checks-in-parallel-with-tests)
- [72: What is a reusable workflow?](#72-what-is-a-reusable-workflow)
- [73: What is a composite action?](#73-what-is-a-composite-action)
- [74: How do you build once and reuse the output in later jobs?](#74-how-do-you-build-once-and-reuse-the-output-in-later-jobs)
- [75: What is the actions/download-artifact version to use?](#75-what-is-the-actionsdownload-artifact-version-to-use)
- [76: What is the Docker build cache type gha?](#76-what-is-the-docker-build-cache-type-gha)
- [77: What does mode=max do in cache-to?](#77-what-does-modemax-do-in-cache-to)
- [78: Show a Docker build job that uses the GitHub Actions cache.](#78-show-a-docker-build-job-that-uses-the-github-actions-cache)
- [79: What is a BuildKit cache mount?](#79-what-is-a-buildkit-cache-mount)
- [80: Does cache-from: type=gha work without buildx?](#80-does-cache-from-typegha-work-without-buildx)
- [81: What is a registry cache in Docker?](#81-what-is-a-registry-cache-in-docker)
- [82: What does type=inline do in cache settings?](#82-what-does-typeinline-do-in-cache-settings)
- [83: Why is the order of Dockerfile instructions important for caching?](#83-why-is-the-order-of-dockerfile-instructions-important-for-caching)
- [84: How do you speed up Docker builds for multiple CPU architectures?](#84-how-do-you-speed-up-docker-builds-for-multiple-cpu-architectures)
- [85: What is a concurrency group on a deploy job?](#85-what-is-a-concurrency-group-on-a-deploy-job)
- [86: How do path filters help a monorepo?](#86-how-do-path-filters-help-a-monorepo)
- [87: How does dorny/paths-filter work?](#87-how-does-dornypaths-filter-work)
- [88: What is the merge_group event?](#88-what-is-the-merge_group-event)
- [89: What is a merge queue and how does it affect speed?](#89-what-is-a-merge-queue-and-how-does-it-affect-speed)
- [90: How do you handle flaky tests without hiding real failures?](#90-how-do-you-handle-flaky-tests-without-hiding-real-failures)
- [91: What do retries do to pipeline time?](#91-what-do-retries-do-to-pipeline-time)
- [92: How do you configure Playwright retries?](#92-how-do-you-configure-playwright-retries)
- [93: What does Vitest do with failing tests on retry?](#93-what-does-vitest-do-with-failing-tests-on-retry)
- [94: How do you measure which tests are slowest?](#94-how-do-you-measure-which-tests-are-slowest)
- [95: How do you speed up a slow npm ci in a Docker build inside CI?](#95-how-do-you-speed-up-a-slow-npm-ci-in-a-docker-build-inside-ci)
- [96: What is GitLab CI's equivalent of actions/cache?](#96-what-is-gitlab-cis-equivalent-of-actionscache)
- [97: How do you set a GitLab cache key from the lockfile?](#97-how-do-you-set-a-gitlab-cache-key-from-the-lockfile)
- [98: What is the GitLab cache:policy option?](#98-what-is-the-gitlab-cachepolicy-option)
- [99: How do needs and parallel work in GitLab CI?](#99-how-do-needs-and-parallel-work-in-gitlab-ci)
- [100: How do you cancel old GitLab pipelines when a new commit arrives?](#100-how-do-you-cancel-old-gitlab-pipelines-when-a-new-commit-arrives)

### Advanced Questions (101-150)

- [101: How do you design a cache key for a monorepo with several lockfiles?](#101-how-do-you-design-a-cache-key-for-a-monorepo-with-several-lockfiles)
- [102: Why can a cache key that includes github.sha be a mistake?](#102-why-can-a-cache-key-that-includes-githubsha-be-a-mistake)
- [103: What are the security risks of caching in CI?](#103-what-are-the-security-risks-of-caching-in-ci)
- [104: How does GitHub isolate caches between branches?](#104-how-does-github-isolate-caches-between-branches)
- [105: How do you protect a release job from a poisoned cache?](#105-how-do-you-protect-a-release-job-from-a-poisoned-cache)
- [106: Why pin actions to a commit SHA?](#106-why-pin-actions-to-a-commit-sha)
- [107: How do ephemeral self-hosted runners improve speed and safety?](#107-how-do-ephemeral-self-hosted-runners-improve-speed-and-safety)
- [108: What does an autoscaling runner pool trade off?](#108-what-does-an-autoscaling-runner-pool-trade-off)
- [109: When are larger hosted runners worth the cost?](#109-when-are-larger-hosted-runners-worth-the-cost)
- [110: How do you decide the shard count for a test suite?](#110-how-do-you-decide-the-shard-count-for-a-test-suite)
- [111: Why does test sharding by file count give uneven results?](#111-why-does-test-sharding-by-file-count-give-uneven-results)
- [112: How does an Nx distributed task execution setup work?](#112-how-does-an-nx-distributed-task-execution-setup-work)
- [113: How does Turborepo's remote cache keep results safe?](#113-how-does-turborepos-remote-cache-keep-results-safe)
- [114: What can cause a cache hit that gives the wrong result?](#114-what-can-cause-a-cache-hit-that-gives-the-wrong-result)
- [115: What is an incremental build cache and where does it differ from a remote cache?](#115-what-is-an-incremental-build-cache-and-where-does-it-differ-from-a-remote-cache)
- [116: How do you use a Docker registry as a shared build cache?](#116-how-do-you-use-a-docker-registry-as-a-shared-build-cache)
- [117: What does the BuildKit remote driver do?](#117-what-does-the-buildkit-remote-driver-do)
- [118: How do you avoid leaking secrets into a Docker build cache?](#118-how-do-you-avoid-leaking-secrets-into-a-docker-build-cache)
- [119: How do you reuse dependencies across Docker builds with pnpm?](#119-how-do-you-reuse-dependencies-across-docker-builds-with-pnpm)
- [120: What is the cost of a cache that is always saved?](#120-what-is-the-cost-of-a-cache-that-is-always-saved)
- [121: How do you pre-warm caches on a schedule?](#121-how-do-you-pre-warm-caches-on-a-schedule)
- [122: How does cache eviction affect your pipeline?](#122-how-does-cache-eviction-affect-your-pipeline)
- [123: How do you measure the cache hit rate?](#123-how-do-you-measure-the-cache-hit-rate)
- [124: What is a critical path analysis for CI?](#124-what-is-a-critical-path-analysis-for-ci)
- [125: How do you detect the job that adds the most wait time?](#125-how-do-you-detect-the-job-that-adds-the-most-wait-time)
- [126: How do you reduce the time of the longest job without changing the tests?](#126-how-do-you-reduce-the-time-of-the-longest-job-without-changing-the-tests)
- [127: What is test impact analysis?](#127-what-is-test-impact-analysis)
- [128: How do you keep test impact analysis safe?](#128-how-do-you-keep-test-impact-analysis-safe)
- [129: How does a merge queue use batching to speed up the default branch?](#129-how-does-a-merge-queue-use-batching-to-speed-up-the-default-branch)
- [130: What is the cost of bisecting in a merge queue?](#130-what-is-the-cost-of-bisecting-in-a-merge-queue)
- [131: How do you measure the health of the pipeline itself?](#131-how-do-you-measure-the-health-of-the-pipeline-itself)
- [132: How do you model the cost of a pipeline change?](#132-how-do-you-model-the-cost-of-a-pipeline-change)
- [133: What is a dynamic child pipeline in GitLab CI?](#133-what-is-a-dynamic-child-pipeline-in-gitlab-ci)
- [134: How does rules:changes differ from only:changes in GitLab?](#134-how-does-ruleschanges-differ-from-onlychanges-in-gitlab)
- [135: Why is compare_to useful in GitLab change rules?](#135-why-is-compare_to-useful-in-gitlab-change-rules)
- [136: How do you keep a Docker build fast when the base image updates often?](#136-how-do-you-keep-a-docker-build-fast-when-the-base-image-updates-often)
- [137: What is the risk of building with latest base images in CI?](#137-what-is-the-risk-of-building-with-latest-base-images-in-ci)
- [138: How do you run expensive jobs only on the default branch?](#138-how-do-you-run-expensive-jobs-only-on-the-default-branch)
- [139: How do you handle a flaky job that depends on an external service?](#139-how-do-you-handle-a-flaky-job-that-depends-on-an-external-service)
- [140: How do you use statistics to find flaky tests?](#140-how-do-you-use-statistics-to-find-flaky-tests)
- [141: What is the danger of automatic test retries at the job level?](#141-what-is-the-danger-of-automatic-test-retries-at-the-job-level)
- [142: How do you make the pipeline reproducible?](#142-how-do-you-make-the-pipeline-reproducible)
- [143: How do you cache test results between runs?](#143-how-do-you-cache-test-results-between-runs)
- [144: How do you run jobs on pull request events with a secret that only trusted branches need?](#144-how-do-you-run-jobs-on-pull-request-events-with-a-secret-that-only-trusted-branches-need)
- [145: How do you speed up a checkout of a large monorepo?](#145-how-do-you-speed-up-a-checkout-of-a-large-monorepo)
- [146: What is a sparse checkout?](#146-what-is-a-sparse-checkout)
- [147: How do you design a pipeline for a monorepo with many teams?](#147-how-do-you-design-a-pipeline-for-a-monorepo-with-many-teams)
- [148: What do you do when a single slow test blocks the whole pipeline?](#148-what-do-you-do-when-a-single-slow-test-blocks-the-whole-pipeline)
- [149: How do you roll out a major change to the pipeline safely?](#149-how-do-you-roll-out-a-major-change-to-the-pipeline-safely)
- [150: What is the most useful first step to speed up a mature pipeline?](#150-what-is-the-most-useful-first-step-to-speed-up-a-mature-pipeline)

---

# Easy Questions (1-50)

## 1: What is a CI pipeline?

A CI pipeline is an automated series of steps that runs when code changes. Typical steps are installing dependencies, linting, running tests, building the app and sometimes deploying it. Each run is triggered by an event such as a push or a pull request, and it reports pass or fail back to the code host.

## 2: Why does a slow CI pipeline matter?

Slow pipelines delay code review, block merges and make developers switch tasks while they wait. Over a week, a 20 minute pipeline run many times a day costs real engineering hours. Slow runs also cost money on hosted runners because most providers bill by the minute.

## 3: What is the difference between a workflow, a job and a step in GitHub Actions?

A workflow is a YAML file under `.github/workflows/`. It contains one or more jobs. Each job runs on a runner (a fresh virtual machine or container), and each job has a list of steps that run in order on that runner. Jobs run in parallel by default, and steps inside one job run one after another.

```yaml
name: ci
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci
      - run: npm test
```

## 4: Why are hosted CI runners often slow at the start of a job?

Hosted runners start clean for each job. Nothing from a previous run is on disk, so the runner must download the repository, install tools and fetch dependencies again. Caching exists to reuse those downloads between runs.

## 5: What does npm ci do differently from npm install?

`npm ci` installs the exact versions in `package-lock.json`. It deletes `node_modules` first and fails if the lockfile and `package.json` do not match. It does not write changes back to the lockfile, so it is faster and more repeatable in CI than `npm install`.

## 6: Why should you commit the lockfile for CI?

The lockfile pins every transitive dependency to an exact version and integrity hash. Without it, each run may resolve different versions, which causes cache misses and sometimes breaks builds. Caching keys depend on the lockfile, so a stable lockfile is the basis of a useful dependency cache.

## 7: What does actions/setup-node with cache: npm do?

It sets up the Node.js version you ask for and stores the npm download cache between runs. It does not store `node_modules`. The cache key is based on the lockfile hash, so the cache is reused until the lockfile changes.

```yaml
- uses: actions/setup-node@v7
  with:
    node-version: 22
    cache: npm
- run: npm ci
```

## 8: What is the actions/cache action used for?

It saves a folder or set of files at the end of a job and restores them at the start of a later job or run. You give it a `key` and a `path`. If a saved entry matches the key exactly, the files are restored. Otherwise the step is a cache miss and the job starts without the files.

## 9: What is a cache key?

A cache key is a string that identifies one cache entry. Keys are exact matches. A common pattern is to include the operating system and a hash of the lockfile, for example `${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}`. When the lockfile changes, the key changes and a new entry is created.

## 10: What are restore-keys in actions/cache?

`restore-keys` are fallback prefixes. If no exact key matches, the action looks for the most recent entry that starts with one of these prefixes and restores it. This gives you a partly warm cache after a lockfile change, which is usually faster than starting empty.

```yaml
- uses: actions/cache@v6
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-
```

## 11: What does hashFiles do?

`hashFiles` is a function available in workflow expressions. It returns a SHA-256 hash of the contents of the files that match the given glob patterns. Use it in cache keys so the key changes only when the relevant files change.

## 12: Does a cache saved on one branch help another branch?

Yes, in some cases. A pull request can read caches from its base branch and from the default branch, but a branch cannot read caches created by unrelated branches. The default branch is the most useful source of shared caches, so save the main cache on pushes to the default branch.

## 13: How much space do GitHub Actions caches get?

GitHub limits cache storage per repository, and entries that have not been accessed for about seven days are evicted. Check the current limit in the GitHub docs, because it may change. Keep cached folders small: caching `node_modules` is often larger and slower to restore than caching the npm download cache.

## 14: What is a cache miss and why does it hurt?

A cache miss means no entry matched the key, so the job has to do the full work, such as downloading every package again. Misses make the job slower and can make the dependency install step take minutes instead of seconds.

## 15: What does the path input of actions/cache accept?

It accepts one or more file or folder paths, separated by new lines. Paths can use `~` for the home directory. Only list folders that are safe to share between runs. Dependency stores and build caches are common choices, while files that change every run are not.

## 16: What is the difference between a job and a step for timing?

A job has its own runner, so jobs run in parallel and each one pays its own setup cost. A step runs inside a job and shares the same runner and file system. Splitting work into jobs makes it parallel but adds setup time for each job. Splitting work into steps keeps setup costs low but makes it sequential.

## 17: What does needs do in a workflow?

`needs` makes a job wait for one or more other jobs to finish. Use it to order work, for example to run a deploy job only after tests pass. Jobs without `needs` start immediately, so unrelated jobs should not depend on each other.

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci
      - run: npm test
```

## 18: What is a matrix strategy?

A matrix runs the same job once for each combination of values, such as several Node.js versions or operating systems. Each combination is a separate job, so they run in parallel. A matrix speeds up total wall time only when runners are available, and it multiplies the cost of each job.

## 19: How do you run a job on several Node.js versions at once?

Use `strategy.matrix` with a list of versions and read the value in `setup-node`.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: [20, 22, 24]
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node }}
          cache: npm
      - run: npm ci
      - run: npm test
```

## 20: What does fail-fast do in a matrix?

By default, when one matrix job fails, GitHub cancels the other jobs in that matrix. Setting `fail-fast: false` lets every combination finish, which is useful when you need the full failure list. Setting it to true saves runner minutes when a failure is already certain to block the merge.

## 21: What does max-parallel do?

`max-parallel` limits how many matrix jobs run at the same time. It is useful when a shared resource, such as a test database, cannot handle many jobs at once. It can also make a pipeline slower, so set it only when you have a real limit.

## 22: What is concurrency in GitHub Actions?

`concurrency` makes sure only one run of a group is active at a time. Setting `cancel-in-progress: true` cancels the older run when a new one starts. This saves time on pull requests where many pushes arrive in a row.

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

## 23: Why should you cancel old runs on a pull request?

When a developer pushes three commits in ten minutes, only the last commit matters. Cancelling the first two runs frees runners for the run that counts and reduces queue time for everyone else. Do not cancel runs on the default branch, because each commit there may need to be tested.

## 24: What are path filters?

Path filters limit a workflow to run only when files in certain folders change. You set them with `paths` or `paths-ignore` under the `on` key.

```yaml
on:
  pull_request:
    paths:
      - "src/**"
      - "package.json"
      - "package-lock.json"
```

## 25: What is a drawback of workflow-level path filters?

A workflow that is skipped by a path filter does not report its status. If you make that workflow a required check in branch protection, the pull request can wait forever for a check that never appears. Use a job-level filter, or a check that always runs and reports success when nothing relevant changed.

## 26: What does actions/checkout do by default?

It clones the repository at the commit that triggered the run. By default it fetches only one commit (`fetch-depth: 1`). That is fast for builds, but tools such as `git log`, changelog generators and some monorepo tools need more history.

## 27: How does fetch-depth affect speed?

A shallow clone downloads much less data, so the checkout step is faster on large repositories. Set `fetch-depth: 0` only when a step needs the full history. For affected-only builds, you often need the commit range of the base branch, which is one of the common reasons to fetch more history.

## 28: What is the setup cost of a runner?

Setup cost is the time before your first real step, such as booting the image, preparing the workspace and checking out code. It is small per job but repeats for every job. A pipeline with ten small jobs can spend more time on setup than on actual work.

## 29: What is a Docker layer?

A Docker image is built from a series of layers, one for each instruction that changes the file system. Docker reuses a cached layer when the instruction and its inputs have not changed. Ordering instructions from least to most frequently changing gives the best reuse.

## 30: Why should you copy package.json before the source code in a Dockerfile?

If you copy the package files first and run the install, Docker can reuse the install layer until the dependencies change. Copying all source first means every source edit invalidates the install step.

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
CMD ["node", "server.js"]
```

## 31: What is .dockerignore for?

It lists files that Docker should not send to the build context. Excluding `node_modules`, `.git` and build output makes the context smaller and avoids cache misses caused by local files. A smaller context also speeds up the upload step in CI.

## 32: What is BuildKit?

BuildKit is the modern build engine behind `docker build` and `docker buildx build`. It builds steps in parallel where possible, skips unused stages, and supports cache mounts and remote cache exporters. It is the default builder in recent Docker versions.

## 33: What does docker/setup-buildx-action do?

It creates a BuildKit builder instance in the CI job. Many advanced cache features, such as exporting the cache to GitHub Actions storage, need a buildx builder. Run it before the build step.

## 34: What is a flaky test?

A flaky test sometimes passes and sometimes fails with the same code. Flaky tests waste time because developers re-run pipelines and wait again. They also reduce trust in the pipeline, so people start ignoring real failures.

## 35: How do you measure how long a CI pipeline takes?

Start with the timing shown for each job and step in the run summary. You can also list runs with the GitHub CLI, for example `gh run list --workflow ci.yml --limit 20`, and read `createdAt` and `updatedAt`. Track the median and the 90th percentile, not only the average, because occasional queue delays skew averages.

## 36: What is queue time?

Queue time is the wait between a job being requested and a runner starting it. It grows when many jobs share a limited pool of runners. Queue time is a different problem from slow steps, so measure it separately.

## 37: What is a timeout and why set one?

`timeout-minutes` stops a job that runs too long. Without it, a hung test or install can keep a runner busy for the default six hours. A tight timeout on each job makes hangs visible quickly and protects the shared runner pool.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
```

## 38: What is the default timeout for a GitHub Actions job?

The default is six hours for a job on a hosted runner. Use `timeout-minutes` to set a shorter limit that matches what the job should take.

## 39: How do artifacts differ from caches?

An artifact is a file produced by one job that another job or a person downloads, such as a build folder or a test report. A cache is a copy of files that is reused between runs to save work, and it can be missed without breaking the build. Use artifacts to pass build output between jobs and caches to skip repeated downloads.

## 40: What version of actions/upload-artifact should you use?

Use `actions/upload-artifact@v7`, or the latest major shown in the Marketplace. Older versions are deprecated and may be blocked by GitHub.

## 41: What is a self-hosted runner?

A self-hosted runner is a machine you manage that runs your jobs. It can have warm caches, more CPU and direct access to private networks. It also requires you to patch, secure and scale the machine yourself.

## 42: What does workflow_dispatch do?

It adds a manual Run workflow button and lets you start a workflow with inputs. It is useful for running a slow optional job, such as a full end-to-end suite, only when someone asks for it.

## 43: How can you skip CI for a commit that only changes docs?

Use a path filter so the workflow does not start when only Markdown files change. Some teams also add `[skip ci]` to a commit message, which GitHub Actions and GitLab CI both respect. Be careful with that: skipped runs do not report status, so it can block required checks.

## 44: What is npm ci --omit=dev used for?

It installs only production dependencies and skips devDependencies. Use it in a Docker image or deploy job that does not need tests, linters or build tools. It is faster and produces a smaller image.

## 45: Why might a fresh npm ci take a minute even with a cache?

The npm cache avoids the download, but npm still has to extract every package and run install scripts for some of them. Large dependency trees take time even when everything is local. Caching `node_modules` skips that work, but it has its own risks, which the later questions cover.

## 46: What is pnpm and why is it fast in CI?

pnpm is a package manager that stores each package once in a content-addressed store and links it into projects. This saves disk space and reduces install time, especially when the store is cached. In CI, run `pnpm install --frozen-lockfile` so the install fails when the lockfile is out of date.

## 47: What does pnpm/action-setup do?

It installs the pnpm version your project asks for. With the current major version, it reads the `packageManager` field in `package.json` when no version is given. Install it before `actions/setup-node`, so `cache: pnpm` can find the pnpm store.

```yaml
- uses: pnpm/action-setup@v6
- uses: actions/setup-node@v7
  with:
    node-version: 22
    cache: pnpm
- run: pnpm install --frozen-lockfile
```

## 48: What does --frozen-lockfile do in pnpm?

It makes `pnpm install` fail if `pnpm-lock.yaml` does not match `package.json`. This is the pnpm equivalent of `npm ci`. Without it, CI may quietly update the lockfile and install versions nobody reviewed.

## 49: Should you run tests in parallel within one job?

Test runners can run files in parallel inside one process or worker pool, and this is usually the default. Adding more workers than CPU cores often slows things down because workers compete for memory and CPU. Measure the worker count on your runner rather than guessing.

## 50: What is one quick win for most slow pipelines?

Cache the package manager download folder and stop installing dependencies more than once per run. Then look at the longest job in the run summary. Shortening the critical path, which is the chain of jobs that must run one after another, gives a bigger gain than tuning small steps.

# Moderate Questions (51-100)

## 51: How does the cache option in actions/setup-node decide the cache key?

It hashes the lockfile that matches the package manager, such as `package-lock.json` for npm or `pnpm-lock.yaml` for pnpm. In a monorepo the lockfile is not at the root of the checkout, so you set `cache-dependency-path` to a glob that points to the right file. Without it the step can fail or cache the wrong thing.

```yaml
- uses: actions/setup-node@v7
  with:
    node-version: 22
    cache: npm
    cache-dependency-path: apps/web/package-lock.json
```

## 52: Why does setup-node caching fail with "Dependencies lock file is not found"?

The default `cache-dependency-path` is the root lockfile. If the lockfile sits in a subfolder, or the job runs before the checkout step, the action cannot find it. Move `actions/checkout` above `setup-node`, and set the path explicitly.

## 53: What is the difference between actions/cache and actions/cache/restore plus actions/cache/save?

The combined action restores at the start and saves at the end of the job. Splitting it lets you restore early, save at a specific point, or save only on success. Use `save-always: true` on the combined action when you want the save to run even when the job fails.

## 54: Why cache the npm download folder and not node_modules?

The npm download folder is independent of the project layout, so it works across projects and lockfile changes with restore keys. `node_modules` includes build output from install scripts for the current platform, can be large, and can contain broken links after a restore. The download cache is the safer default.

## 55: What risks come with caching node_modules?

Native modules are compiled for one operating system and CPU architecture, so a restore on another runner can break. Symlinks may not survive a restore, and a stale tree can hide a missing dependency. If you cache it, key it on the runner OS, architecture, Node version and lockfile hash.

## 56: How do you cache Playwright browser binaries?

Cache the Playwright browsers folder, keyed on the Playwright version. This avoids a download of several hundred megabytes on each run. When the key hits, run `npx playwright install-deps` only for system packages, because those are not cached the same way.

```yaml
- uses: actions/cache@v6
  with:
    path: ~/.cache/ms-playwright
    key: playwright-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
- run: npx playwright install --with-deps chromium
```

## 57: How do you cache the TypeScript build output?

TypeScript supports incremental builds with the `incremental` option, which writes a `.tsbuildinfo` file. Cache that file with a key that includes the source hash, and restore it with a prefix key so partial results carry over. Make sure the output folder matches the one you cache, or the build can skip work it still needs.

## 58: What is Turborepo's remote cache?

Turborepo stores the outputs of each task keyed by a hash of its inputs, such as source files, dependencies and environment variables. When another machine or CI run has the same hash, Turborepo restores the outputs instead of running the task. Connect CI to a remote cache with an access token so that developers and CI share results.

## 59: How do you run only the affected packages in Turborepo?

Use the `--affected` flag, or a filter that uses a git range. The `--affected` flag compares against the default branch, and it works in CI when the checkout has enough history.

```yaml
- run: npx turbo run build test --affected
  env:
    TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}
    TURBO_TEAM: ${{ vars.TURBO_TEAM }}
```

## 60: How do you run only the affected projects in Nx?

Use `nx affected -t build test`. Nx compares the current commit with a base commit, and you set that base with `NX_BASE` and `NX_HEAD`, or with the `nrwl/nx-set-shas` action on pull requests. Without the base, Nx falls back to a full run, which is safe but slow.

## 61: Why is affected-only testing risky?

Affected analysis follows the dependency graph that the tool knows about. If a change affects something the graph does not see, such as a shared config file read at runtime, the tool may skip tests that should fail. Run a full suite on the default branch or on a nightly schedule to catch those gaps.

## 62: How does a remote cache differ from actions/cache?

`actions/cache` stores files in GitHub's cache service and is tied to the repository. A remote cache from Nx Cloud or Turborepo stores task outputs keyed by content hash, so it is shared across branches, machines and developers. It can skip whole tasks instead of only saving downloads.

## 63: What is test sharding?

Sharding splits one test suite into several parts, and each part runs on a separate job or runner. The total time drops close to the number of shards, minus setup costs. Each shard must run a different set of tests, or results are repeated and some tests never run.

## 64: How do you shard Vitest across CI jobs?

Use the `--shard` option. Each job passes its own index and the total number of shards. Vitest assigns test files to shards, so each file runs once.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npx vitest run --shard=${{ matrix.shard }}/4
```

## 65: How do you shard Jest across CI jobs?

Jest 28 and later support `--shard=<index>/<total>`. The shard index starts at 1. Keep the total in the matrix and in the command in sync. Jest splits by test file, so one very slow file can still be the bottleneck.

## 66: How do you shard Playwright?

Use `--shard=<index>/<total>`, which Playwright supports directly. Playwright splits tests across shards and runs each shard on its own runner. To see one combined report, have each shard write a blob report, upload it as an artifact, and merge them in a final job.

```yaml
- run: npx playwright test --shard=${{ matrix.shard }}/4 --reporter=blob
- uses: actions/upload-artifact@v7
  with:
    name: blob-report-${{ matrix.shard }}
    path: blob-report
```

## 67: How do you merge Playwright blob reports?

Download all blob report artifacts into one folder, then run `npx playwright merge-reports --reporter html ./all-blob-reports`. The merged HTML report is a single view of all shards. Run this step with `if: always()` so you get a report even when some shards fail.

## 68: Why does a shard count need to match the runner count?

If you have 8 shards and only 4 runners, the extra shards queue, and total time may not improve. If you have 2 shards and 8 runners, six runners sit idle. Pick the count by balancing the total test time against the setup cost of each shard.

## 69: How do you balance shards by test time?

Use timing data from past runs. Playwright and some other tools can read previous run timings and assign tests so each shard takes about the same time. Without timing data, the default split by file count can leave one shard much slower than the others.

## 70: What is the critical path in a pipeline?

The critical path is the longest chain of jobs that must run one after another, including their waits on `needs`. Reducing any other job does not shorten the run. Find the critical path in the run summary before you optimize.

## 71: How do you run lint and type checks in parallel with tests?

Put them in separate jobs without `needs` between them. Each job installs dependencies and runs one task. This costs a little more setup, but total wall time drops when the tasks are similar in length.

## 72: What is a reusable workflow?

A reusable workflow is a workflow file called from another workflow with `on: workflow_call` and `uses:`. It removes copy-paste, so you can change setup once. It does not make jobs faster by itself, but it helps you keep caching and setup consistent across repositories.

## 73: What is a composite action?

A composite action bundles several steps into one action that you reference with `uses:`. For example, you can wrap install, cache and setup steps into one action called `setup-project`. It reduces duplication in workflows and keeps cache settings in one place.

## 74: How do you build once and reuse the output in later jobs?

Run the build in one job, upload the output folder with `actions/upload-artifact`, and download it in test or deploy jobs with `actions/download-artifact`. Each test job then skips the build step. This avoids building the same code several times in one run.

```yaml
build:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v7
    - uses: actions/setup-node@v7
      with:
        node-version: 22
        cache: npm
    - run: npm ci
    - run: npm run build
    - uses: actions/upload-artifact@v7
      with:
        name: dist
        path: dist

test-e2e:
  needs: build
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v7
    - uses: actions/download-artifact@v8
      with:
        name: dist
        path: dist
    - run: npm ci
    - run: npx playwright test
```

## 75: What is the actions/download-artifact version to use?

Use `actions/download-artifact@v8`, or the latest major in the Marketplace. The artifact action pair must use compatible major versions, so upload and download should move together.

## 76: What is the Docker build cache type gha?

It is a BuildKit cache backend that stores layers in GitHub Actions cache storage. You enable it with `cache-from: type=gha` and `cache-to: type=gha,mode=max` in `docker/build-push-action`. It lets a fresh runner reuse layers from earlier builds.

## 77: What does mode=max do in cache-to?

By default, the exported cache has only the layers in the final image. `mode=max` exports every intermediate layer, including those from build stages. This is larger, but it makes multi-stage builds much faster on later runs.

## 78: Show a Docker build job that uses the GitHub Actions cache.

This job sets up buildx, logs in if needed, and builds an image with GitHub Actions cache import and export.

```yaml
jobs:
  image:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v7
      - uses: docker/setup-buildx-action@v4
      - uses: docker/build-push-action@v7
        with:
          context: .
          push: false
          tags: myapp:ci
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

## 79: What is a BuildKit cache mount?

A cache mount is a directory that BuildKit keeps between builds, even when the layer that uses it is rebuilt. It is set with `RUN --mount=type=cache,target=/root/.npm`. Package downloads stay cached while the layer still reruns on source changes, which avoids a full reinstall after a small edit.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build
```

## 80: Does cache-from: type=gha work without buildx?

No. The GitHub Actions cache exporter is part of buildx, so set up buildx first with `docker/setup-buildx-action`. The plain `docker build` command does not use this exporter.

## 81: What is a registry cache in Docker?

A registry cache stores build cache layers in a container registry, using `type=registry,ref=...` in `cache-from` and `cache-to`. It is shared across machines and survives long gaps, unlike a branch-scoped cache. It uses registry storage and bandwidth, so watch the cost.

## 82: What does type=inline do in cache settings?

It embeds cache metadata inside the pushed image, so later builds can use the image as a cache source. It works only with the image itself as the source and does not include intermediate stages unless you use `mode=max` with another backend. Prefer `gha` or `registry` backends for multi-stage builds.

## 83: Why is the order of Dockerfile instructions important for caching?

Docker invalidates a layer when its instruction or inputs change, and invalidates every layer after it. If you put a frequently changing `COPY . .` above the install step, every commit reinstalls packages. Put stable steps first and changing steps last.

## 84: How do you speed up Docker builds for multiple CPU architectures?

Build each architecture on a runner that matches it when possible, because QEMU emulation is much slower. For a combined multi-platform image, use `platforms: linux/amd64,linux/arm64` with buildx, and split the work into separate jobs if one platform is far slower than the other.

## 85: What is a concurrency group on a deploy job?

It is a `concurrency` setting on a job that makes deployments to one environment run one at a time. Set `cancel-in-progress: false` for deploys, because cancelling a deploy half way can leave the environment in a broken state.

## 86: How do path filters help a monorepo?

They let each package have its own workflow or job that runs only when its folder changes. Combined with a shared check that always runs, this keeps the pipeline short for small changes. Be careful that shared packages change which dependents run, so include them in the filter.

## 87: How does dorny/paths-filter work?

It is an action that compares changed files with patterns you give, and it outputs a true or false value for each filter name. A later job reads the output with `needs` and `if`. Unlike workflow-level path filters, the workflow always runs, so the status check is always reported.

```yaml
jobs:
  changes:
    runs-on: ubuntu-latest
    outputs:
      web: ${{ steps.filter.outputs.web }}
    steps:
      - uses: actions/checkout@v7
      - uses: dorny/paths-filter@v4
        id: filter
        with:
          filters: |
            web:
              - "apps/web/**"
              - "packages/ui/**"

  web-tests:
    needs: changes
    if: needs.changes.outputs.web == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci
      - run: npm test --workspace apps/web
```

## 88: What is the merge_group event?

It is the event GitHub sends when a pull request enters a merge queue. A workflow that runs only on `pull_request` does not run in the queue, so the final check may differ from the one the author saw. Add `merge_group:` to the `on` list for workflows that are required checks.

```yaml
on:
  pull_request:
  merge_group:
```

## 89: What is a merge queue and how does it affect speed?

A merge queue tests each pull request on top of the branch that would contain it, then merges them in order. This keeps the default branch green without each developer rebasing by hand. It adds waiting time, so keep the required checks fast and batch the queue only when your tests support it.

## 90: How do you handle flaky tests without hiding real failures?

Track each flaky test with its failure history, then quarantine the worst ones into a separate job that reports but does not block merges. Fix the cause, such as a race condition or a shared database row, and remove the quarantine when it is stable. Automatic retries help, but they also hide the cost of the flake.

## 91: What do retries do to pipeline time?

A retry runs the failed test again, which costs extra minutes each time. A few retries on a small set of flaky tests are cheap. Retries on the whole suite can double the run time when the failures are real, so limit them to the tests that need them.

## 92: How do you configure Playwright retries?

Set `retries` in `playwright.config.js`. You can set it to zero locally and two in CI with a condition on `process.env.CI`. This keeps local feedback strict while CI tolerates occasional network noise.

```js
// playwright.config.js
import { defineConfig } from "@playwright/test";

export default defineConfig({
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 2 : undefined,
});
```

## 93: What does Vitest do with failing tests on retry?

Vitest supports a `retry` option on tests and in the config. A test that fails and then passes on retry is reported as passed, so the flake is hidden unless you read the logs. Use retries for known flaky tests only, and track them.

## 94: How do you measure which tests are slowest?

Use the reporter in your test tool. Vitest has a `--reporter=verbose` output with durations, and Jest reports slow tests with `--verbose` and timing output. Playwright prints durations in its reporters. Sort by duration and fix the top few tests first.

## 95: How do you speed up a slow npm ci in a Docker build inside CI?

Use a BuildKit cache mount for the npm download cache, and cache the image layers with the GitHub Actions backend. Put the install layer before the source copy. Together these stop most reinstalls, and the cache mount avoids downloading packages again when the lockfile changes.

## 96: What is GitLab CI's equivalent of actions/cache?

It is the `cache` keyword in `.gitlab-ci.yml`. You set a `key`, often with `files: [package-lock.json]`, and a `paths` list. GitLab restores the cache at the start of each job that uses it and uploads it when the job ends.

## 97: How do you set a GitLab cache key from the lockfile?

Use `key: files:` with the lockfile path. GitLab builds a key from the file contents, so the cache changes when the lockfile changes. Add `prefix` if you need one key per job or branch.

```yaml
default:
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
```

## 98: What is the GitLab cache:policy option?

`policy: pull` restores the cache but does not upload it, which is useful for jobs that only read dependencies. `policy: push` uploads without reading. `policy: pull-push` is the default. Use `pull` on test jobs that run in parallel, so they do not overwrite each other's cache.

## 99: How do needs and parallel work in GitLab CI?

`needs` lets a job start as soon as its named jobs finish, without waiting for the whole stage. `parallel: N` runs one job N times and sets `CI_NODE_INDEX` and `CI_NODE_TOTAL` for sharding. Together they give you sharding and a short critical path in GitLab.

## 100: How do you cancel old GitLab pipelines when a new commit arrives?

Mark jobs with `interruptible: true`. When a new pipeline starts on the same branch and auto-cancel is enabled in project settings, GitLab cancels the older pipeline's interruptible jobs. Jobs that deploy should not be interruptible.

# Advanced Questions (101-150)

## 101: How do you design a cache key for a monorepo with several lockfiles?

Hash only the files that affect the cached output, such as the lockfile for the package manager and the runner OS and Node version. Add a manual version prefix such as `v3` so you can invalidate every entry at once. Avoid hashing the whole source tree, because the key would change on every commit and the cache would never hit.

```yaml
key: deps-v3-${{ runner.os }}-node22-${{ hashFiles('**/package-lock.json', 'pnpm-lock.yaml') }}
```

## 102: Why can a cache key that includes github.sha be a mistake?

It changes on every commit, so the exact key almost never matches. You then depend entirely on `restore-keys` for a warm start, and each run also saves a new entry that uses up cache space. Use `github.sha` only for artifacts that must be unique per commit.

## 103: What are the security risks of caching in CI?

Pull requests from forks can run code that writes to a shared cache, which a later run on the default branch may restore. This is cache poisoning, and it can lead to code running with a token that has write access. Keep release and deploy jobs free of restored caches from untrusted branches, and give fork workflows read-only permissions.

## 104: How does GitHub isolate caches between branches?

A cache written by a branch is scoped to that ref. A run can read its own branch cache and the base branch cache, but not a sibling branch's cache. This limits poisoning across branches, but it does not stop a malicious pull request from writing to the base branch's scope through a shared key, so keep keys specific.

## 105: How do you protect a release job from a poisoned cache?

Do not restore a dependency cache in the release job. Install from the lockfile with `npm ci` against a clean registry, or build from artifacts that the trusted build produced. Pin the action versions by commit SHA for release workflows so a changed tag cannot alter the build.

## 106: Why pin actions to a commit SHA?

A tag such as `v7` can be moved by the action's maintainer. A commit SHA is immutable, so the code you reviewed is the code that runs. The trade-off is that you must update the SHA on purpose, which tools such as Dependabot can do for you.

## 107: How do ephemeral self-hosted runners improve speed and safety?

An ephemeral runner takes one job and then is destroyed. It starts clean, which avoids cross-job contamination, and it can scale up and down with demand. Keep a warm image or a cache volume on the host to avoid cold starts, and rebuild that image on a schedule.

## 108: What does an autoscaling runner pool trade off?

It reduces queue time during peak hours and reduces idle cost at night. The cost is cold start time, the work of keeping images current, and the risk of hitting cloud quota during bursts. Measure queue time per hour to choose the minimum and maximum pool size.

## 109: When are larger hosted runners worth the cost?

A larger runner has more CPU and memory, so compile-heavy and test-heavy jobs finish faster. Cost is usually per minute at a higher rate, so the benefit depends on the speedup. If a job takes 20 minutes on a standard runner and 8 minutes on a 4x runner, the total cost can be similar while the wait is far shorter.

## 110: How do you decide the shard count for a test suite?

Measure the total serial time and the per-file times. Pick a count where each shard's expected time is close to the target wall time, and where the setup overhead of each shard is small compared with the test time. Recalculate as the suite grows, because a suite that doubles in size often needs more shards, not longer ones.

## 111: Why does test sharding by file count give uneven results?

Test files differ in cost. One integration suite can take ten minutes while most unit files take a second. Sharding by file count puts that suite in one shard and leaves the others idle. Sharding by recorded duration fixes the imbalance, and some tools support this directly.

## 112: How does an Nx distributed task execution setup work?

Nx splits the task graph across many agents, and a coordinator hands each task to an agent when its dependencies are done. Outputs are stored in a shared cache so later tasks can use them. It works well for large repositories where one runner is too slow for the full graph.

## 113: How does Turborepo's remote cache keep results safe?

Each cache artifact is identified by a hash of its inputs. Teams can enable artifact signing with a shared secret, so a restored output is accepted only when its signature matches. This stops a compromised or incorrect cache entry from being trusted silently.

## 114: What can cause a cache hit that gives the wrong result?

An input that is not in the hash can change the output while the hash stays the same. Common examples are environment variables used at build time, a generated file that is not tracked, or the Node version. List those inputs in the task config so they are part of the hash.

## 115: What is an incremental build cache and where does it differ from a remote cache?

An incremental build cache keeps intermediate state on the same machine, such as TypeScript build info or compiled bundler output, and reuses it on the next run. A remote cache shares whole task outputs between machines. Incremental state is quick but local, while remote outputs are portable but must be restored and verified.

## 116: How do you use a Docker registry as a shared build cache?

Export with `cache-to: type=registry,ref=registry.example.com/app:buildcache,mode=max` and import with `cache-from` of the same ref. Every runner and developer machine can then use the layers. Use a separate tag for the cache so it does not replace the image tag, and set a retention policy in the registry.

## 117: What does the BuildKit remote driver do?

It runs the build on a remote BuildKit daemon instead of the local Docker engine. The daemon keeps its own cache across builds, so many runners can share one warm cache without a registry round trip. It adds network latency and an operations burden, and it needs access control.

## 118: How do you avoid leaking secrets into a Docker build cache?

Pass secrets with `RUN --mount=type=secret,id=npmrc` rather than `ARG` or `ENV`, because values in `ARG` and `ENV` are stored in image metadata and can end up in the cache. The secret mount is available to one step and is not written to a layer.

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

## 119: How do you reuse dependencies across Docker builds with pnpm?

Mount the pnpm store as a BuildKit cache, and run `pnpm install --frozen-lockfile` inside the mount. Packages are fetched once into the store, and later builds link them from the store even when the layer reruns. This gives a fast rebuild after lockfile changes.

```dockerfile
RUN --mount=type=cache,id=pnpm,target=/pnpm/store \
    pnpm install --frozen-lockfile --store-dir /pnpm/store
```

## 120: What is the cost of a cache that is always saved?

Every run writes an entry, which takes storage and time at the end of the job. If the entry rarely helps, the save cost is wasted. Save only from the default branch, and restore from every branch, so one cache serves many runs.

## 121: How do you pre-warm caches on a schedule?

Run a scheduled workflow on the default branch that installs dependencies and saves the cache. Pull request runs then restore a fresh entry instead of building one. This avoids the cold start that happens after a weekend of no commits and after cache eviction.

## 122: How does cache eviction affect your pipeline?

Entries that have not been used for about a week are removed, and older entries are removed when the storage limit is reached. A nightly or weekly job that touches the caches keeps them alive. Watch the cache hit rate, because a sudden drop can mean eviction, not a code change.

## 123: How do you measure the cache hit rate?

Log whether each cache step hit, which `actions/cache` exposes as the `cache-hit` output. Send that to your metrics store, then compute the percentage of runs with an exact hit per key. A hit rate under about 80 percent on the default branch usually means the key is too specific.

```yaml
- id: deps
  uses: actions/cache@v6
  with:
    path: ~/.npm
    key: npm-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
- run: echo "cache-hit=${{ steps.deps.outputs.cache-hit }}"
```

## 124: What is a critical path analysis for CI?

It is a calculation of the longest path through the job graph, using each job's measured duration and its `needs`. The result shows the minimum possible run time with unlimited runners. Use it to decide which jobs to split, merge or move off the path.

## 125: How do you detect the job that adds the most wait time?

Compare each job's start time with the end of the job it depends on. The gap is queue or setup time, and the job's own duration is work time. A job with a long gap but short work time needs more runners, while a job with long work time needs a faster setup or a split.

## 126: How do you reduce the time of the longest job without changing the tests?

Check the setup steps first, since install and checkout often dominate small jobs. Then look at the work itself: parallel workers, sharding, a faster bundler, or moving slow setup out of the critical path. Keep test coverage the same while you measure each change.

## 127: What is test impact analysis?

It maps each test to the source files it covers, usually from coverage data. When a change arrives, only the tests that cover the changed files run. This is faster than folder-based path filters but needs regular coverage refreshes and a backstop full run.

## 128: How do you keep test impact analysis safe?

Run the full suite on the default branch, on a nightly schedule and at least once a day for large changes. Test impact maps can miss dynamic imports, environment files and build config, so add those to a rule that forces a full run.

## 129: How does a merge queue use batching to speed up the default branch?

A batch queue tests several pull requests together on one combined branch. If the batch passes, all of them merge at once. If it fails, the queue bisects to find the bad pull request. This saves runs when most pull requests pass, but it costs more when failures are common.

## 130: What is the cost of bisecting in a merge queue?

Bisecting runs the pipeline several more times on smaller groups. Each extra run adds queue time and runner cost. When failure rates are high, a smaller batch size often finishes sooner than a large batch that bisects several times.

## 131: How do you measure the health of the pipeline itself?

Track the median and 90th percentile run time, queue time, cache hit rate, flaky test rate, and the share of runs that fail for infrastructure reasons. Set a budget for the main branch and review it every sprint. Treat the pipeline as a product with its own metrics.

## 132: How do you model the cost of a pipeline change?

Multiply the minutes saved per run by runs per month, then convert minutes to money using the runner rate. Subtract the added cost of larger runners, extra matrix jobs and cache storage. A change that saves five minutes but doubles matrix jobs may cost more than it saves.

## 133: What is a dynamic child pipeline in GitLab CI?

A dynamic child pipeline is a pipeline generated by a job at run time. The generating job writes a YAML file that contains only the jobs needed for the changed code, and a `trigger:include` job runs it. This is a GitLab way to get affected-only builds without a separate tool.

```yaml
generate:
  stage: build
  script:
    - node scripts/generate-pipeline.js > child.yml
  artifacts:
    paths:
      - child.yml

run-child:
  stage: test
  trigger:
    include:
      - artifact: child.yml
        job: generate
    strategy: depend
```

## 134: How does rules:changes differ from only:changes in GitLab?

`rules:changes` is the modern form and works inside `rules`, so you can combine it with other conditions. `only:changes` is the older keyword and is deprecated in favor of `rules`. Use `rules:changes` with `compare_to` on merge request pipelines to compare with the target branch.

## 135: Why is compare_to useful in GitLab change rules?

By default, change detection compares with the previous commit, which can miss changes made earlier in the same branch. `compare_to` lets you compare with the target branch, so all changes in the merge request count. Use it on merge request pipelines and check the GitLab version that supports it.

## 136: How do you keep a Docker build fast when the base image updates often?

Pin the base image to a digest or a specific minor version so updates are intentional. Use a scheduled job to rebuild the base image and push it. Then application builds pull a stable layer, and cache keys do not change on every upstream patch.

## 137: What is the risk of building with latest base images in CI?

Each run may pull a different base image, so cache layers miss and builds are not reproducible. A failing build can also come from an upstream change rather than your code. Pin the base and update it on a schedule with a review step.

## 138: How do you run expensive jobs only on the default branch?

Add an `if` condition that checks `github.ref` for the default branch, or use a `push` event filter on that branch. Pull requests run the fast checks, and the default branch runs the slower suite after merge. This moves cost to after the merge, so the trade-off is that breakage can reach the default branch, which a merge queue can prevent.

## 139: How do you handle a flaky job that depends on an external service?

Put the external calls behind a test double or a local emulator for most tests, and keep a small set of contract tests against the real service. Run the contract tests on a schedule or as a non-blocking check. This removes the source of random failures without losing coverage.

## 140: How do you use statistics to find flaky tests?

Record the pass and fail result of each test for each commit. A test that fails on commits where its covered code did not change is a likely flake. Rank tests by failure rate over a rolling window, and quarantine those above a threshold.

## 141: What is the danger of automatic test retries at the job level?

A job-level retry reruns every test, not just the flaky one. It doubles the run time on real failures and can hide state bugs that only appear on the second run. Prefer test-level retries with a tight limit and track each retry so it does not become a habit.

## 142: How do you make the pipeline reproducible?

Pin the runner image, Node version, package manager version and base Docker image. Use lockfiles, and avoid network calls that return different data each run. A reproducible pipeline makes cache hits safe, because the same key always means the same output.

## 143: How do you cache test results between runs?

Some test runners store results or timing data in a cache directory. Vitest, for example, uses a cache folder for previous results, and Jest keeps a cache of transformed files. Cache these folders with a key based on the lockfile and the config, and restore them with a prefix key so partial results help.

## 144: How do you run jobs on pull request events with a secret that only trusted branches need?

Use the `pull_request_target` event with care, since it runs with secrets on the base branch code. Keep it away from untrusted checkout code, and never run the pull request's scripts in that context. For most builds, `pull_request` without secrets is the safe default.

## 145: How do you speed up a checkout of a large monorepo?

Use a shallow clone for most jobs, a sparse checkout for jobs that touch one folder, and a partial clone with `filter: blob:none` if the repository is very large. Skip submodules unless a step needs them. Measure the checkout step separately, since it can dominate the setup time.

## 146: What is a sparse checkout?

A sparse checkout downloads only the folders you name, instead of the full working tree. It cuts the checkout time when a job needs only part of a monorepo. Use it with care, because tools that read the whole tree can fail when files are missing.

## 147: How do you design a pipeline for a monorepo with many teams?

Give each team a set of path-filtered jobs, shared reusable workflows for setup and caching, and a small set of required checks that always run. Track each team's pipeline budget and set alerts on regressions. Keep the default branch's full suite as the backstop.

## 148: What do you do when a single slow test blocks the whole pipeline?

Find out why the test is slow, and fix the cause if it is cheap, such as a missing fake or a real network call. If it cannot be fixed quickly, move it to its own shard or job so it does not hold up the rest. Set a time budget per test so the slow test is flagged early.

## 149: How do you roll out a major change to the pipeline safely?

Make the change in a separate workflow file first, run it on a branch, and compare run time and pass rate with the current pipeline. Switch the required check only when the new path matches or beats the old one. Keep a rollback path, such as the previous workflow file, until the change has run on the default branch for a week.

## 150: What is the most useful first step to speed up a mature pipeline?

Measure before you change anything. Pull the last few hundred runs, compute the critical path, the queue time, the cache hit rate and the flaky test list, then fix the largest single cost first. Most mature pipelines gain more from removing duplicate installs, builds and slow tests than from new tools.
