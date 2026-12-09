# Jenkins Interview Questions and Answers

_Last updated: December 9, 2026_

Jenkins is an open source automation server that builds, tests and deploys software. This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target the current Jenkins LTS (long-term support) line and Declarative Pipeline syntax, and the code examples are for Node.js projects.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Jenkins?](#1-what-is-jenkins)
- [2: What is a Jenkins pipeline?](#2-what-is-a-jenkins-pipeline)
- [3: What is the difference between a freestyle job and a pipeline job?](#3-what-is-the-difference-between-a-freestyle-job-and-a-pipeline-job)
- [4: What is a Jenkinsfile?](#4-what-is-a-jenkinsfile)
- [5: What is the difference between declarative and scripted pipelines?](#5-what-is-the-difference-between-declarative-and-scripted-pipelines)
- [6: What is the controller and what is an agent?](#6-what-is-the-controller-and-what-is-an-agent)
- [7: What is the workspace?](#7-what-is-the-workspace)
- [8: What is a stage in a pipeline?](#8-what-is-a-stage-in-a-pipeline)
- [9: What does the agent directive do?](#9-what-does-the-agent-directive-do)
- [10: What goes inside a steps block?](#10-what-goes-inside-a-steps-block)
- [11: How do you run shell commands in a pipeline?](#11-how-do-you-run-shell-commands-in-a-pipeline)
- [12: What is the post block?](#12-what-is-the-post-block)
- [13: How do you set environment variables in a pipeline?](#13-how-do-you-set-environment-variables-in-a-pipeline)
- [14: Which built-in variables does Jenkins provide?](#14-which-built-in-variables-does-jenkins-provide)
- [15: How do you save build output so it can be downloaded later?](#15-how-do-you-save-build-output-so-it-can-be-downloaded-later)
- [16: What is a Jenkins plugin and how do you install one?](#16-what-is-a-jenkins-plugin-and-how-do-you-install-one)
- [17: What is the Jenkins home directory?](#17-what-is-the-jenkins-home-directory)
- [18: Where do you find the initial admin password on a new installation?](#18-where-do-you-find-the-initial-admin-password-on-a-new-installation)
- [19: What is a multibranch pipeline?](#19-what-is-a-multibranch-pipeline)
- [20: What does the when directive do?](#20-what-does-the-when-directive-do)
- [21: How do you start a build manually?](#21-how-do-you-start-a-build-manually)
- [22: Where do you read the output of a build?](#22-where-do-you-read-the-output-of-a-build)
- [23: What is a build queue?](#23-what-is-a-build-queue)
- [24: What is the difference between a job and a build?](#24-what-is-the-difference-between-a-job-and-a-build)
- [25: How do you store a secret such as an API token in Jenkins?](#25-how-do-you-store-a-secret-such-as-an-api-token-in-jenkins)
- [26: What does checkout scm do?](#26-what-does-checkout-scm-do)
- [27: How do you add parameters to a build?](#27-how-do-you-add-parameters-to-a-build)
- [28: How do you run stages at the same time?](#28-how-do-you-run-stages-at-the-same-time)
- [29: How do you schedule a build to run at a fixed time?](#29-how-do-you-schedule-a-build-to-run-at-a-fixed-time)
- [30: What does the H symbol mean in a cron trigger?](#30-what-does-the-h-symbol-mean-in-a-cron-trigger)
- [31: How do you stop a build that runs too long?](#31-how-do-you-stop-a-build-that-runs-too-long)
- [32: How do you keep only the last few builds?](#32-how-do-you-keep-only-the-last-few-builds)
- [33: How do you stop two builds of the same job from running at the same time?](#33-how-do-you-stop-two-builds-of-the-same-job-from-running-at-the-same-time)
- [34: How does Jenkins know that a commit was pushed?](#34-how-does-jenkins-know-that-a-commit-was-pushed)
- [35: How do you use Git to get the source code?](#35-how-do-you-use-git-to-get-the-source-code)
- [36: What is the input step used for?](#36-what-is-the-input-step-used-for)
- [37: How do you publish JUnit test results?](#37-how-do-you-publish-junit-test-results)
- [38: What does the result of a build mean?](#38-what-does-the-result-of-a-build-mean)
- [39: What is an executor?](#39-what-is-an-executor)
- [40: What is a node label and why do you use one?](#40-what-is-a-node-label-and-why-do-you-use-one)
- [41: How do you use a specific Node.js version in a pipeline?](#41-how-do-you-use-a-specific-nodejs-version-in-a-pipeline)
- [42: Why use npm ci instead of npm install on Jenkins?](#42-why-use-npm-ci-instead-of-npm-install-on-jenkins)
- [43: What is the Jenkins update center?](#43-what-is-the-jenkins-update-center)
- [44: How do you see a list of every job on the server?](#44-how-do-you-see-a-list-of-every-job-on-the-server)
- [45: What is a folder in Jenkins?](#45-what-is-a-folder-in-jenkins)
- [46: What does the Jenkins CLI do?](#46-what-does-the-jenkins-cli-do)
- [47: How do you send a notification when a build fails?](#47-how-do-you-send-a-notification-when-a-build-fails)
- [48: What is the difference between sh and bat?](#48-what-is-the-difference-between-sh-and-bat)
- [49: How do you show a build status badge in a README?](#49-how-do-you-show-a-build-status-badge-in-a-readme)
- [50: What is a Jenkins global tool configuration?](#50-what-is-a-jenkins-global-tool-configuration)

### Moderate Questions (51-100)

- [51: How do you build and test a Node.js app in a Declarative pipeline?](#51-how-do-you-build-and-test-a-nodejs-app-in-a-declarative-pipeline)
- [52: What does a docker agent do, and what is a common problem with it?](#52-what-does-a-docker-agent-do-and-what-is-a-common-problem-with-it)
- [53: How do you cache npm packages between builds?](#53-how-do-you-cache-npm-packages-between-builds)
- [54: What is a Jenkins shared library?](#54-what-is-a-jenkins-shared-library)
- [55: How do you load a shared library in a Jenkinsfile?](#55-how-do-you-load-a-shared-library-in-a-jenkinsfile)
- [56: What folders are used in a shared library repository?](#56-what-folders-are-used-in-a-shared-library-repository)
- [57: What is the when directive with the expression condition?](#57-what-is-the-when-directive-with-the-expression-condition)
- [58: How do you run a deployment only for pull requests?](#58-how-do-you-run-a-deployment-only-for-pull-requests)
- [59: What is the difference between the environment block and the withEnv step?](#59-what-is-the-difference-between-the-environment-block-and-the-withenv-step)
- [60: How do you handle a step that might fail without failing the whole build?](#60-how-do-you-handle-a-step-that-might-fail-without-failing-the-whole-build)
- [61: What does retry do, and when should you use it?](#61-what-does-retry-do-and-when-should-you-use-it)
- [62: How do you pass files from one stage to another that runs on a different agent?](#62-how-do-you-pass-files-from-one-stage-to-another-that-runs-on-a-different-agent)
- [63: How do you limit how many builds use a shared resource at the same time?](#63-how-do-you-limit-how-many-builds-use-a-shared-resource-at-the-same-time)
- [64: What does the milestone step do?](#64-what-does-the-milestone-step-do)
- [65: How do you clean the workspace at the start or end of a build?](#65-how-do-you-clean-the-workspace-at-the-start-or-end-of-a-build)
- [66: What is the difference between Jenkins Credentials types?](#66-what-is-the-difference-between-jenkins-credentials-types)
- [67: How do you use an SSH key stored in Jenkins?](#67-how-do-you-use-an-ssh-key-stored-in-jenkins)
- [68: What is the difference between the Jenkins controller and an agent when it comes to secrets?](#68-what-is-the-difference-between-the-jenkins-controller-and-an-agent-when-it-comes-to-secrets)
- [69: What is the Groovy sandbox in pipelines?](#69-what-is-the-groovy-sandbox-in-pipelines)
- [70: Why does a script step fail with a message about a method that needs approval?](#70-why-does-a-script-step-fail-with-a-message-about-a-method-that-needs-approval)
- [71: What does the @NonCPS annotation do?](#71-what-does-the-noncps-annotation-do)
- [72: How do you read a JSON file in a pipeline?](#72-how-do-you-read-a-json-file-in-a-pipeline)
- [73: What is a script block for?](#73-what-is-a-script-block-for)
- [74: How do you run the same stage across many versions of Node.js?](#74-how-do-you-run-the-same-stage-across-many-versions-of-nodejs)
- [75: How do you verify a Jenkinsfile before you commit it?](#75-how-do-you-verify-a-jenkinsfile-before-you-commit-it)
- [76: How do you build a Docker image in a pipeline and push it to a registry?](#76-how-do-you-build-a-docker-image-in-a-pipeline-and-push-it-to-a-registry)
- [77: Why are secrets written with single quotes in a sh step?](#77-why-are-secrets-written-with-single-quotes-in-a-sh-step)
- [78: How do you deploy to a Kubernetes cluster from Jenkins?](#78-how-do-you-deploy-to-a-kubernetes-cluster-from-jenkins)
- [79: What does kubectl rollout status do in a pipeline?](#79-what-does-kubectl-rollout-status-do-in-a-pipeline)
- [80: How do you run a pipeline on pods in Kubernetes?](#80-how-do-you-run-a-pipeline-on-pods-in-kubernetes)
- [81: Why does the Kubernetes agent need a container with the cat command and tty set?](#81-why-does-the-kubernetes-agent-need-a-container-with-the-cat-command-and-tty-set)
- [82: What is the difference between the Kubernetes agent and the docker agent?](#82-what-is-the-difference-between-the-kubernetes-agent-and-the-docker-agent)
- [83: What is Jenkins Configuration as Code (JCasC)?](#83-what-is-jenkins-configuration-as-code-jcasc)
- [84: How do you point Jenkins at a JCasC file?](#84-how-do-you-point-jenkins-at-a-jcasc-file)
- [85: Why set numExecutors to 0 on the controller?](#85-why-set-numexecutors-to-0-on-the-controller)
- [86: How do you keep the controller secure?](#86-how-do-you-keep-the-controller-secure)
- [87: What is the difference between a job's read access and a build's access to secrets?](#87-what-is-the-difference-between-a-jobs-read-access-and-a-builds-access-to-secrets)
- [88: How do you back up a Jenkins controller?](#88-how-do-you-back-up-a-jenkins-controller)
- [89: How do you upgrade Jenkins safely?](#89-how-do-you-upgrade-jenkins-safely)
- [90: What is the Java requirement for Jenkins?](#90-what-is-the-java-requirement-for-jenkins)
- [91: How does an inbound agent connect to the controller?](#91-how-does-an-inbound-agent-connect-to-the-controller)
- [92: What is the difference between an SSH agent and an inbound agent?](#92-what-is-the-difference-between-an-ssh-agent-and-an-inbound-agent)
- [93: How do you speed up a slow pipeline?](#93-how-do-you-speed-up-a-slow-pipeline)
- [94: What does a shallow Git clone do in Jenkins?](#94-what-does-a-shallow-git-clone-do-in-jenkins)
- [95: How do you run a build that needs a clean environment every time?](#95-how-do-you-run-a-build-that-needs-a-clean-environment-every-time)
- [96: How do you run the same pipeline for pull requests from forks?](#96-how-do-you-run-the-same-pipeline-for-pull-requests-from-forks)
- [97: What does the parallel block do when one branch fails?](#97-what-does-the-parallel-block-do-when-one-branch-fails)
- [98: How do you get build information into a Slack message?](#98-how-do-you-get-build-information-into-a-slack-message)
- [99: What is currentBuild?](#99-what-is-currentbuild)
- [100: How do you test a shared library or a complex Jenkinsfile?](#100-how-do-you-test-a-shared-library-or-a-complex-jenkinsfile)

### Advanced Questions (101-150)

- [101: How does the Jenkins controller schedule work across agents?](#101-how-does-the-jenkins-controller-schedule-work-across-agents)
- [102: How does a pipeline survive a controller restart?](#102-how-does-a-pipeline-survive-a-controller-restart)
- [103: What does the durability setting control?](#103-what-does-the-durability-setting-control)
- [104: How does CPS work in Jenkins Pipeline?](#104-how-does-cps-work-in-jenkins-pipeline)
- [105: What problems can come from the CPS transformation?](#105-what-problems-can-come-from-the-cps-transformation)
- [106: How do you design a shared library for many teams?](#106-how-do-you-design-a-shared-library-for-many-teams)
- [107: Why does a shared library need to be marked as trusted?](#107-why-does-a-shared-library-need-to-be-marked-as-trusted)
- [108: How do you pass credentials to a shared library safely?](#108-how-do-you-pass-credentials-to-a-shared-library-safely)
- [109: How does the Kubernetes plugin handle pod templates?](#109-how-does-the-kubernetes-plugin-handle-pod-templates)
- [110: What happens to Kubernetes agent pods when a build is aborted?](#110-what-happens-to-kubernetes-agent-pods-when-a-build-is-aborted)
- [111: How do you handle a Kubernetes cluster that runs out of capacity?](#111-how-do-you-handle-a-kubernetes-cluster-that-runs-out-of-capacity)
- [112: What is the difference between a pod template label and an agent name in Kubernetes?](#112-what-is-the-difference-between-a-pod-template-label-and-an-agent-name-in-kubernetes)
- [113: How do you keep Jenkins secure with an external identity provider?](#113-how-do-you-keep-jenkins-secure-with-an-external-identity-provider)
- [114: What does CSRF protection do in Jenkins?](#114-what-does-csrf-protection-do-in-jenkins)
- [115: How do you call the Jenkins REST API to start a build with parameters?](#115-how-do-you-call-the-jenkins-rest-api-to-start-a-build-with-parameters)
- [116: What is a webhook loop and how do you avoid one?](#116-what-is-a-webhook-loop-and-how-do-you-avoid-one)
- [117: How do you get the result of one pipeline inside another pipeline?](#117-how-do-you-get-the-result-of-one-pipeline-inside-another-pipeline)
- [118: What is the difference between build and an upstream and downstream trigger?](#118-what-is-the-difference-between-build-and-an-upstream-and-downstream-trigger)
- [119: How do you keep the pipeline definition consistent across hundreds of repositories?](#119-how-do-you-keep-the-pipeline-definition-consistent-across-hundreds-of-repositories)
- [120: How do you test a shared library with real pipeline behavior?](#120-how-do-you-test-a-shared-library-with-real-pipeline-behavior)
- [121: How do you handle secrets in the JCasC file for a Kubernetes install?](#121-how-do-you-handle-secrets-in-the-jcasc-file-for-a-kubernetes-install)
- [122: What does the Jenkins Configuration as Code plugin do with a setting that is removed from the YAML?](#122-what-does-the-jenkins-configuration-as-code-plugin-do-with-a-setting-that-is-removed-from-the-yaml)
- [123: How do you run Jenkins with multiple controllers for one large organization?](#123-how-do-you-run-jenkins-with-multiple-controllers-for-one-large-organization)
- [124: What is the Jenkins quiet mode and when do you use it?](#124-what-is-the-jenkins-quiet-mode-and-when-do-you-use-it)
- [125: How does Jenkins store build data on disk?](#125-how-does-jenkins-store-build-data-on-disk)
- [126: How would you design a Jenkins setup for a team of 200 developers building Node.js services?](#126-how-would-you-design-a-jenkins-setup-for-a-team-of-200-developers-building-nodejs-services)
- [127: How do you make Node.js builds reproducible in Jenkins?](#127-how-do-you-make-nodejs-builds-reproducible-in-jenkins)
- [128: What are the risks of running npm install scripts in CI?](#128-what-are-the-risks-of-running-npm-install-scripts-in-ci)
- [129: How do you publish an npm package from Jenkins without leaking the token?](#129-how-do-you-publish-an-npm-package-from-jenkins-without-leaking-the-token)
- [130: What is the risk of a failed rm step after a secret is written to a file?](#130-what-is-the-risk-of-a-failed-rm-step-after-a-secret-is-written-to-a-file)
- [131: How would you roll back a bad deployment from Jenkins?](#131-how-would-you-roll-back-a-bad-deployment-from-jenkins)
- [132: How do you set up blue-green or canary deployments in a Jenkins pipeline?](#132-how-do-you-set-up-blue-green-or-canary-deployments-in-a-jenkins-pipeline)
- [133: How do you make a pipeline stop if a secret shows up in the logs?](#133-how-do-you-make-a-pipeline-stop-if-a-secret-shows-up-in-the-logs)
- [134: How do you monitor a Jenkins controller in production?](#134-how-do-you-monitor-a-jenkins-controller-in-production)
- [135: What is a Jenkins agent that goes offline in the middle of a build?](#135-what-is-a-jenkins-agent-that-goes-offline-in-the-middle-of-a-build)
- [136: How do you scale the build agents during peak hours?](#136-how-do-you-scale-the-build-agents-during-peak-hours)
- [137: What is the difference between pipeline replay and a re-run?](#137-what-is-the-difference-between-pipeline-replay-and-a-re-run)
- [138: How do you handle flaky tests in a pipeline?](#138-how-do-you-handle-flaky-tests-in-a-pipeline)
- [139: What is a Jenkins build that spends most of its time waiting, and how do you find the cause?](#139-what-is-a-jenkins-build-that-spends-most-of-its-time-waiting-and-how-do-you-find-the-cause)
- [140: How do you protect against a pipeline that deletes production data by mistake?](#140-how-do-you-protect-against-a-pipeline-that-deletes-production-data-by-mistake)
- [141: How do you design an audit trail for deployments run through Jenkins?](#141-how-do-you-design-an-audit-trail-for-deployments-run-through-jenkins)
- [142: What is the risk of a job that uses a parameter directly in a shell command?](#142-what-is-the-risk-of-a-job-that-uses-a-parameter-directly-in-a-shell-command)
- [143: How do you test whether a Jenkinsfile change will break the pipeline before merging?](#143-how-do-you-test-whether-a-jenkinsfile-change-will-break-the-pipeline-before-merging)
- [144: How do you avoid storing large artifacts in the Jenkins home directory?](#144-how-do-you-avoid-storing-large-artifacts-in-the-jenkins-home-directory)
- [145: What is the trade-off between many small jobs and one large pipeline?](#145-what-is-the-trade-off-between-many-small-jobs-and-one-large-pipeline)
- [146: How do you migrate a freestyle job to a pipeline?](#146-how-do-you-migrate-a-freestyle-job-to-a-pipeline)
- [147: How do you stop a pipeline from using outdated plugin behavior after an upgrade?](#147-how-do-you-stop-a-pipeline-from-using-outdated-plugin-behavior-after-an-upgrade)
- [148: What do you check in an incident where Jenkins is slow for all users?](#148-what-do-you-check-in-an-incident-where-jenkins-is-slow-for-all-users)
- [149: How do you reduce the load of repository polling on a large Jenkins install?](#149-how-do-you-reduce-the-load-of-repository-polling-on-a-large-jenkins-install)
- [150: What is your approach to upgrading a Jenkins install that has hundreds of plugins?](#150-what-is-your-approach-to-upgrading-a-jenkins-install-that-has-hundreds-of-plugins)

---

# Easy Questions (1-50)

## 1: What is Jenkins?

Jenkins is an open source automation server written in Java. Teams use it to run build, test and deployment jobs every time code changes, or on a schedule. Its main strength is the plugin ecosystem, which connects it to most version control systems, cloud providers and build tools.

## 2: What is a Jenkins pipeline?

A pipeline is a set of steps that Jenkins runs in order, such as install, build, test and deploy. You describe the pipeline in code, usually in a file called Jenkinsfile that is stored in the project's repository. Because the pipeline lives next to the code, changes to the build process go through the same review as any other change.

## 3: What is the difference between a freestyle job and a pipeline job?

A freestyle job is configured through forms in the web UI, where you add build steps and post-build actions one by one. A pipeline job is defined in code, so it can be stored in Git, reviewed, and reused. Pipelines are the recommended choice for new projects, and freestyle jobs are kept mainly for old setups.

## 4: What is a Jenkinsfile?

A Jenkinsfile is a text file, written in a Groovy-based DSL, that defines a pipeline. Jenkins reads it from the root of the project's repository, or from a path you set in the job. Most teams commit the file to the same repo as the application code.

## 5: What is the difference between declarative and scripted pipelines?

Declarative pipelines use a fixed structure with a `pipeline` block, `agent`, `stages` and `steps`. Scripted pipelines are plain Groovy code inside a `node` block, which gives you more freedom but less structure. Declarative is the better default for most projects, and scripted is used when you need logic that the declarative syntax cannot express.

```groovy
// Declarative
pipeline {
  agent any
  stages {
    stage('Hello') {
      steps {
        echo 'Hello from a declarative pipeline'
      }
    }
  }
}
```

## 6: What is the controller and what is an agent?

The controller is the main Jenkins process. It serves the web UI, stores the configuration and schedules the work. An agent (also called a node) is a machine or container that runs the actual build steps the controller sends to it. Running the builds on agents keeps the controller light and lets you use different operating systems and tool versions for different jobs.

## 7: What is the workspace?

The workspace is a directory on an agent where Jenkins checks out the source code and runs the steps of a build. Each job has its own workspace, so builds do not overwrite each other's files. The workspace is kept between builds unless you clean it, which is why a build can see files left behind by an earlier run.

## 8: What is a stage in a pipeline?

A stage is a named group of steps, such as Install, Test or Deploy. Stages appear as separate columns in the pipeline view, which makes it easy to see where a build failed. Each stage must have a name, and it must contain a `steps` block.

## 9: What does the agent directive do?

The `agent` directive tells Jenkins where the pipeline, or a single stage, should run. The simplest form is `agent any`, which uses any free executor. Other forms select agents by label, run in a Docker container, or run in a pod on Kubernetes.

```groovy
pipeline {
  agent { label 'linux && docker' }
  stages {
    stage('Build') {
      steps {
        sh 'node --version'
      }
    }
  }
}
```

## 10: What goes inside a steps block?

The `steps` block holds the actions a stage performs, in the order they are written. Common steps are `sh` for shell commands on Linux and macOS, `bat` for Windows commands, `echo` for messages, and `archiveArtifacts` for saving files. If one step fails, the rest of that stage is skipped.

## 11: How do you run shell commands in a pipeline?

Use the `sh` step with a single-quoted string for one command, or with triple quotes for several lines. On Windows agents, use `bat` instead. Each `sh` call runs in a new shell, so environment changes made in one call do not carry over to the next.

```groovy
stage('Install') {
  steps {
    sh '''
      node --version
      npm ci
    '''
  }
}
```

## 12: What is the post block?

The `post` block runs after the stages finish, and it can be used to clean up or send notifications. It has conditions such as `always`, `success`, `failure`, `unstable` and `cleanup`. The `always` condition runs no matter what the result was.

```groovy
post {
  always {
    echo "Build finished with status ${currentBuild.currentResult}"
  }
  failure {
    echo 'The build failed, check the console output.'
  }
}
```

## 13: How do you set environment variables in a pipeline?

Add an `environment` block at the top of the pipeline or inside a stage. Each key becomes a variable for the steps that run in that scope. Values can refer to credentials and to other built-in variables.

```groovy
environment {
  NODE_ENV = 'test'
  APP_NAME = 'shop-api'
}
```

## 14: Which built-in variables does Jenkins provide?

Jenkins sets variables such as `BUILD_NUMBER`, `JOB_NAME`, `BUILD_URL`, `WORKSPACE` and `BRANCH_NAME` (for multibranch jobs). In a Groovy script they are available through the `env` object, for example `env.BUILD_NUMBER`. Use them to tag Docker images or to name release files.

## 15: How do you save build output so it can be downloaded later?

Use the `archiveArtifacts` step with a file pattern. Jenkins copies the matching files to the build record, so you can download them from the build page. Old artifacts are removed by the discard policy that the job uses.

```groovy
post {
  success {
    archiveArtifacts artifacts: 'dist/**', fingerprint: true
  }
}
```

## 16: What is a Jenkins plugin and how do you install one?

A plugin adds features to Jenkins, such as Git support, Docker support or a new notification channel. You install plugins from Manage Jenkins, then Plugins, then Available plugins. Install only the plugins you need, because each one adds updates and security risks to maintain.

## 17: What is the Jenkins home directory?

The Jenkins home directory, usually set by the `JENKINS_HOME` variable, holds everything the controller stores. That includes job configuration, build history, plugins, credentials and logs. Backing up this directory is the main way to protect a Jenkins instance.

## 18: Where do you find the initial admin password on a new installation?

On a new installation, Jenkins writes a one-time password to the file `secrets/initialAdminPassword` inside the Jenkins home directory. You paste it into the setup wizard the first time you open Jenkins in a browser. After you create the first admin user, the file is no longer needed.

## 19: What is a multibranch pipeline?

A multibranch pipeline job scans a repository, finds every branch or pull request that has a Jenkinsfile, and creates a pipeline for each one. New branches are picked up automatically, and deleted branches are removed. This is the usual setup for projects that use feature branches.

## 20: What does the when directive do?

The `when` directive lets a stage run only if a condition is true. Common conditions are `branch`, `environment`, `expression` and `changeRequest`. Use it to deploy only from the main branch, for example, and skip that stage for every other branch.

```groovy
stage('Deploy') {
  when {
    branch 'main'
  }
  steps {
    echo 'Deploying main'
  }
}
```

## 21: How do you start a build manually?

Open the job page and click Build Now, or Build with Parameters if the job has parameters. The build appears in the build history and the build queue until an executor picks it up. You can also start a build through the REST API or the Jenkins CLI.

## 22: Where do you read the output of a build?

Open the build in the build history, then choose Console Output. It shows every command that ran and everything the commands printed. When a build fails, the console output is the first place to look.

## 23: What is a build queue?

The build queue is the list of builds that are waiting for an executor. A build waits in the queue when all executors on the matching agents are busy, or when a label has no agent online. The queue page explains why each item is waiting.

## 24: What is the difference between a job and a build?

A job is the definition of work, such as "run tests for the shop API". A build is one run of that job, with its own number, logs and result. A job can have hundreds of builds in its history.

## 25: How do you store a secret such as an API token in Jenkins?

Store it in the Jenkins credentials store, under Manage Jenkins, then Credentials. Then reference it in the pipeline with the `withCredentials` step, so the value is available only inside that block. Jenkins masks the secret in the console output.

```groovy
withCredentials([string(credentialsId: 'npm-token', variable: 'NPM_TOKEN')]) {
  sh 'npm publish'
}
```

## 26: What does checkout scm do?

The `checkout scm` step downloads the source code for the branch or commit that started the build. It uses the repository settings that the job was created with. Declarative pipelines do this automatically when the job is loaded from SCM, but scripted pipelines often call it by hand.

## 27: How do you add parameters to a build?

Add a `parameters` block to the pipeline. Jenkins then shows a form before each build, and the values are available as `params.NAME`. Use parameters for values that change from run to run, such as the target environment.

```groovy
parameters {
  choice(name: 'ENVIRONMENT', choices: ['staging', 'production'], description: 'Where to deploy')
  booleanParam(name: 'RUN_E2E', defaultValue: true, description: 'Run end-to-end tests')
}
```

## 28: How do you run stages at the same time?

Put a `parallel` block inside a stage and list the branches as named stages. Jenkins runs them at the same time on the available agents. Set `failFast true` to stop the other branches when one of them fails.

```groovy
stage('Test') {
  parallel {
    stage('Unit') {
      steps { sh 'npm run test:unit' }
    }
    stage('Lint') {
      steps { sh 'npm run lint' }
    }
  }
}
```

## 29: How do you schedule a build to run at a fixed time?

Use the `triggers` block with a `cron` expression. The syntax follows the usual cron format, with five fields for minute, hour, day of month, month and day of week. A cron trigger runs the job even if nobody pushed a commit.

```groovy
triggers {
  cron('H 2 * * *')
}
```

## 30: What does the H symbol mean in a cron trigger?

The `H` symbol means a hashed value. Jenkins picks a stable, pseudo-random minute or hour for each job based on its name. This spreads jobs out so that many jobs with the same schedule do not all start at 02:00 at once.

## 31: How do you stop a build that runs too long?

Use the `timeout` option. When the time limit is reached, Jenkins aborts the build and marks it as failed or aborted. This keeps a stuck test or a hanging network call from holding an executor forever.

```groovy
options {
  timeout(time: 30, unit: 'MINUTES')
}
```

## 32: How do you keep only the last few builds?

Use the `buildDiscarder` option with `logRotator`. The `numToKeepStr` value sets how many builds to keep. Old build records and their artifacts are then deleted, which saves disk space.

```groovy
options {
  buildDiscarder(logRotator(numToKeepStr: '20'))
}
```

## 33: How do you stop two builds of the same job from running at the same time?

Add `disableConcurrentBuilds()` to the `options` block. A new build waits in the queue until the running one finishes. This is useful for deployments, where two runs at once could cause a conflict.

## 34: How does Jenkins know that a commit was pushed?

There are two common ways. A webhook from the Git host (GitHub, GitLab, Bitbucket) calls Jenkins right after a push, which is fast and efficient. Alternatively, Jenkins can poll the repository on a schedule to check for new commits, which is slower and uses more resources.

## 35: How do you use Git to get the source code?

In a pipeline job, the SCM setting in the job configuration points to the repository and branch. In a Declarative pipeline you can also write the step yourself with `git url: 'https://github.com/example/shop-api.git', branch: 'main'`. Credentials for private repositories are set with a credentials ID.

## 36: What is the input step used for?

The `input` step pauses the pipeline and waits for a person to approve it. The build shows a prompt, and it continues only after someone clicks Proceed. Teams use it before a production deployment.

```groovy
stage('Approve') {
  steps {
    input message: 'Deploy to production?', ok: 'Deploy'
  }
}
```

## 37: How do you publish JUnit test results?

Run the tests so they write their results as XML files, then use the `junit` step to publish them. Jenkins shows the number of passing and failing tests on the build page, and it creates a trend graph over time. The JUnit plugin must be installed.

```groovy
post {
  always {
    junit allowEmptyResults: true, testResults: 'reports/**/*.xml'
  }
}
```

## 38: What does the result of a build mean?

Each build ends with a result. SUCCESS means every step passed. UNSTABLE usually means tests failed but the build ran. FAILURE means a step failed, and ABORTED means someone or a timeout stopped the build. Notifications and deployments often depend on these values.

## 39: What is an executor?

An executor is one slot on an agent where one build can run at a time. The number of executors on an agent is set in the agent configuration. An agent with four executors can run four builds at once, as long as the machine has the resources.

## 40: What is a node label and why do you use one?

A label is a name you give to an agent, such as `linux`, `docker` or `arm64`. Pipelines use labels in the `agent` directive to pick a machine with the right tools or operating system. Labels keep jobs away from agents that cannot run them.

## 41: How do you use a specific Node.js version in a pipeline?

Install the NodeJS plugin, then define one or more Node.js installations under Global Tool Configuration. In the pipeline, use the `tools` block with the name you gave the installation. Jenkins puts that version on the PATH for the stages that run.

```groovy
pipeline {
  agent any
  tools {
    nodejs 'node-20'
  }
  stages {
    stage('Check') {
      steps {
        sh 'node --version'
      }
    }
  }
}
```

## 42: Why use npm ci instead of npm install on Jenkins?

The `npm ci` command installs exactly the versions in `package-lock.json`, and it deletes an existing `node_modules` folder first. This makes builds repeatable. It also fails if the lock file and `package.json` do not match, which catches mistakes early.

## 43: What is the Jenkins update center?

The update center is the list of plugins and updates that Jenkins downloads. It is reached from Manage Jenkins, then Plugins. Keep the plugins updated, but read the release notes first, because a plugin update can change how a job behaves.

## 44: How do you see a list of every job on the server?

Open the Jenkins dashboard, where the main list of jobs appears. You can group jobs into views or folders to keep long lists manageable. The REST API at `/api/json` also returns the jobs in JSON format.

## 45: What is a folder in Jenkins?

A folder groups related jobs together, and it can hold its own credentials and permissions. It is provided by the Folders plugin, which is part of the standard install in current Jenkins versions. Teams often use one folder per project or per team.

## 46: What does the Jenkins CLI do?

The Jenkins CLI is a command-line client that runs commands against a Jenkins server, such as starting a build or listing jobs. You download the `jenkins-cli.jar` file from the controller and run it with Java. For new automation, the REST API and the Jenkins Configuration as Code tools are also common choices.

## 47: How do you send a notification when a build fails?

Add a `failure` block to the `post` section and call a notification step, for example a Slack or email step from the matching plugin. You can also use the `mail` step, which is built into Jenkins. Keep the message short and include the build URL so people can open the logs.

```groovy
post {
  failure {
    mail to: 'team@example.com',
         subject: "Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
         body: "See ${env.BUILD_URL}"
  }
}
```

## 48: What is the difference between sh and bat?

The `sh` step runs commands with a POSIX shell, which is the default for Linux and macOS agents. The `bat` step runs commands with the Windows command interpreter on Windows agents. A pipeline that must run on both needs a separate command for each platform, or a tool that works on both, such as Node.js scripts.

## 49: How do you show a build status badge in a README?

Install a plugin that exposes badge images, such as the Embeddable Build Status plugin. The badge URL points to a job, and it shows the latest result as an image. Put the image in the README so visitors can see whether the main branch builds.

## 50: What is a Jenkins global tool configuration?

Global Tool Configuration is the page where you define tools that jobs can use, such as JDK, Maven, Git and NodeJS installations. Each tool gets a name, and pipelines refer to that name in the `tools` block. This keeps tool paths out of individual jobs.

# Moderate Questions (51-100)

## 51: How do you build and test a Node.js app in a Declarative pipeline?

Use a Node.js tool or a Docker agent so the right Node version is available. Then install dependencies with `npm ci`, run the linter and tests, and archive the build output. Keep each step in its own stage so failures are easy to find.

```groovy
pipeline {
  agent { docker { image 'node:20-alpine' } }
  stages {
    stage('Install') {
      steps { sh 'npm ci' }
    }
    stage('Lint') {
      steps { sh 'npm run lint' }
    }
    stage('Test') {
      steps { sh 'npm test' }
    }
    stage('Build') {
      steps { sh 'npm run build' }
    }
  }
}
```

## 52: What does a docker agent do, and what is a common problem with it?

The `docker` agent runs the whole stage, or the whole pipeline, inside a container from the image you name. The workspace is mounted into the container, so the code is available there. A common problem is file ownership: files created inside the container may belong to root, which can break later steps that run as a different user.

## 53: How do you cache npm packages between builds?

Keep the npm cache in a folder that survives between builds, and point npm at it with the `npm_config_cache` variable. You can also mount a shared volume into the Docker container. Caching makes installs faster, but a stale cache can hide problems, so clear it when dependencies change in a way that matters.

```groovy
environment {
  npm_config_cache = "${WORKSPACE}/.npm-cache"
}
```

## 54: What is a Jenkins shared library?

A shared library is a Git repository with reusable pipeline code, such as functions for deployment or notifications. Your Jenkinsfile loads it with the `@Library` annotation, and then calls its functions as if they were built in. Shared libraries stop copy and paste between many Jenkinsfiles.

## 55: How do you load a shared library in a Jenkinsfile?

Define the library once under Manage Jenkins, then Configure System, in the Global Trusted Pipeline Libraries section, or in Jenkins Configuration as Code. Then load it in the Jenkinsfile with `@Library('name@version') _`. The version can be a branch, a tag or a commit.

```groovy
@Library('shop-pipeline-lib@1.4.0') _

pipeline {
  agent any
  stages {
    stage('Deploy') {
      steps {
        deployToStaging(app: 'shop-api')
      }
    }
  }
}
```

## 56: What folders are used in a shared library repository?

The `vars` folder holds global variables, where each `.groovy` file becomes a step that you can call by its file name. The `src` folder holds Groovy classes in packages. The `resources` folder holds plain files, such as shell scripts or templates, that the library reads at run time.

## 57: What is the when directive with the expression condition?

The `expression` condition runs a Groovy block and continues only when the block returns true. It lets you write logic that the other conditions do not cover. Keep the expression simple, because complex logic is harder to read in a Jenkinsfile.

```groovy
when {
  expression { return env.BRANCH_NAME.startsWith('release/') }
}
```

## 58: How do you run a deployment only for pull requests?

Use the `changeRequest` condition in a `when` block. It is true when the build is for a pull request or merge request, which the multibranch pipeline detects from the branch source. You can combine it with `not` or `allOf` to narrow the rule.

## 59: What is the difference between the environment block and the withEnv step?

The `environment` block sets variables for the whole pipeline or a stage. The `withEnv` step sets variables only inside its block, which makes the scope smaller and easier to see. Both support the same variable values.

## 60: How do you handle a step that might fail without failing the whole build?

Wrap the step in `catchError`, and set the build result you want when the error happens. The rest of the stage continues, and the final result shows the problem. This is useful for optional checks, such as a lint warning report.

```groovy
catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
  sh 'npm run lint'
}
```

## 61: What does retry do, and when should you use it?

The `retry` block runs its steps again when they fail, up to the number of times you set. It is useful for flaky steps that depend on a network, such as downloading a package. Do not use it to hide real test failures, because that makes bugs harder to notice.

```groovy
retry(3) {
  sh 'npm ci'
}
```

## 62: How do you pass files from one stage to another that runs on a different agent?

Use `stash` to save files under a name in the first stage, and `unstash` to restore them in the later stage. Stashes are copied through the controller, so keep them small. For large files, upload them to an artifact store instead.

```groovy
stage('Build') {
  steps {
    sh 'npm run build'
    stash name: 'dist', includes: 'dist/**'
  }
}
stage('Deploy') {
  agent { label 'deploy' }
  steps {
    unstash 'dist'
    sh 'ls dist'
  }
}
```

## 63: How do you limit how many builds use a shared resource at the same time?

Use the Lockable Resources plugin. Wrap the steps in a `lock` block with a resource name. Jenkins makes other builds wait until the lock is released. This is common for test databases or a shared staging server.

```groovy
lock(resource: 'staging-db') {
  sh 'npm run test:integration'
}
```

## 64: What does the milestone step do?

The `milestone` step makes sure that an older build cannot finish after a newer one. When a newer build reaches the same milestone, Jenkins aborts the older build that is still behind. Teams use it to avoid deploying an old commit after a new one.

## 65: How do you clean the workspace at the start or end of a build?

Use the `cleanWs` step from the Workspace Cleanup plugin, or the `deleteDir` step, which is built in. Cleaning the workspace prevents leftover files from breaking a build. Many teams clean in the `post` block with the `always` condition.

```groovy
post {
  always {
    cleanWs()
  }
}
```

## 66: What is the difference between Jenkins Credentials types?

Jenkins supports several credential types. Username with password is used for basic logins. Secret text holds a single token or API key. SSH username with private key is used for Git over SSH and for servers. Secret file holds a whole file, such as a kubeconfig.

## 67: How do you use an SSH key stored in Jenkins?

Store the key as an SSH username with private key credential. Then use `sshagent` with the credential ID, and any `ssh` or `git` command inside the block can authenticate with it. The key is loaded only for that block.

```groovy
sshagent(credentials: ['deploy-ssh-key']) {
  sh 'ssh deploy@server.example.com "pm2 restart shop-api"'
}
```

## 68: What is the difference between the Jenkins controller and an agent when it comes to secrets?

Credentials are stored and encrypted on the controller. Agents receive a credential only when a step inside a `withCredentials` or `sshagent` block needs it. Keep builds on agents, and make sure untrusted code cannot read the controller's files.

## 69: What is the Groovy sandbox in pipelines?

The Groovy sandbox runs the script parts of a pipeline with a restricted set of methods. Methods that could harm the controller, such as reading arbitrary system properties, are blocked until an administrator approves them in the script approval page. Declarative pipelines also rely on this sandbox.

## 70: Why does a script step fail with a message about a method that needs approval?

The pipeline calls a method that is not on the approved list, so Jenkins blocks it for safety. An administrator can approve the signature under Manage Jenkins, then In-process Script Approval. Prefer a shared library function over approving many signatures, because a library runs with the permissions of its owner.

## 71: What does the @NonCPS annotation do?

Some Groovy methods, such as those using iterators or closures over lists, cannot be paused and saved by the pipeline engine. A method marked `@NonCPS` runs without that support, so it finishes in one go. Keep these methods small and do not call pipeline steps inside them.

```groovy
@NonCPS
def parseVersions(String text) {
  return text.split('\n').collect { it.trim() }
}
```

## 72: How do you read a JSON file in a pipeline?

Use the `readJSON` step from the Pipeline Utility Steps plugin. It returns a map or list that you can use in the pipeline. This is handy for reading the version from `package.json`.

```groovy
script {
  def pkg = readJSON file: 'package.json'
  echo "Version is ${pkg.version}"
}
```

## 73: What is a script block for?

The `script` block inside a declarative stage lets you write scripted Groovy code. Use it for logic that the declarative syntax cannot express, such as a loop over a list. Keep the blocks short, so most of the pipeline stays declarative and easy to read.

## 74: How do you run the same stage across many versions of Node.js?

Use the `matrix` block in a declarative pipeline. Each axis, such as `NODE_VERSION`, gets a list of values, and Jenkins runs one copy of the stage for each combination. This is a clear way to test a library on several runtimes.

```groovy
matrix {
  axes {
    axis {
      name 'NODE_VERSION'
      values '18', '20', '22'
    }
  }
  stages {
    stage('Test') {
      agent { docker { image "node:${NODE_VERSION}-alpine" } }
      steps { sh 'npm ci && npm test' }
    }
  }
}
```

## 75: How do you verify a Jenkinsfile before you commit it?

Use the Declarative Linter, which you can call on the controller through the CLI or the Jenkins REST API. It checks the syntax and reports errors with line numbers. You can also write unit tests for a Jenkinsfile with a test library, which runs the pipeline on a fake controller.

## 76: How do you build a Docker image in a pipeline and push it to a registry?

Build the image with `docker build`, tag it with the build number or the commit SHA, and push it after logging in with stored credentials. The agent needs access to the Docker daemon, or you can use a Docker-in-Docker setup. Tag with the commit SHA so you can trace each image back to its code.

```groovy
stage('Image') {
  steps {
    withCredentials([usernamePassword(credentialsId: 'registry', usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
      sh '''
        echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin
        docker build -t registry.example.com/shop-api:${GIT_COMMIT} .
        docker push registry.example.com/shop-api:${GIT_COMMIT}
      '''
    }
  }
}
```

## 77: Why are secrets written with single quotes in a sh step?

When you use double quotes in Groovy, Jenkins inserts the secret into the command text before the shell runs it, so the value can show up in the process list or the logs. Single quotes stop Groovy from interpolating the value, and the shell reads it from the environment instead. This is the safer pattern for secrets.

## 78: How do you deploy to a Kubernetes cluster from Jenkins?

Store the kubeconfig as a secret file credential, load it with `withCredentials`, and run `kubectl` or `helm` inside the block. Pin the image tag in the manifest so the deployment is repeatable. Use `kubectl rollout status` to wait until the deployment is healthy before the build finishes.

## 79: What does kubectl rollout status do in a pipeline?

It waits until a Deployment has finished its rollout, and it exits with an error if the rollout fails or times out. This makes the Jenkins stage fail when the new version does not start. Without it, the stage would finish as soon as the apply command ran, even if the pods crash.

## 80: How do you run a pipeline on pods in Kubernetes?

Install the Kubernetes plugin and configure a cloud that points to the cluster. Then use the `kubernetes` agent with a pod spec in YAML. Jenkins creates a pod for the build, runs the stages in its containers, and deletes the pod when the build ends.

```groovy
pipeline {
  agent {
    kubernetes {
      yaml '''
        apiVersion: v1
        kind: Pod
        spec:
          containers:
          - name: node
            image: node:20-alpine
            command: ["cat"]
            tty: true
      '''
    }
  }
  stages {
    stage('Test') {
      steps {
        container('node') {
          sh 'npm ci && npm test'
        }
      }
    }
  }
}
```

## 81: Why does the Kubernetes agent need a container with the cat command and tty set?

The Kubernetes plugin runs its agent process next to your containers, and the build steps run through `container('name')`. A container that runs `cat` with `tty: true` stays alive and waits, so Jenkins can send commands into it. Without this, the container would exit at once and the steps would fail.

## 82: What is the difference between the Kubernetes agent and the docker agent?

The `docker` agent runs on one machine that has the Docker daemon. The Kubernetes agent creates a new pod for each build, so it scales with the cluster and gives each build a clean environment. Use the Kubernetes agent when you already run a cluster and need several build tools in one place.

## 83: What is Jenkins Configuration as Code (JCasC)?

JCasC is a plugin that sets up Jenkins from YAML files instead of clicks in the web UI. You describe the system message, security, clouds, credentials and plugin settings in one file. The file goes into version control, so a new controller can be rebuilt in minutes.

## 84: How do you point Jenkins at a JCasC file?

Set the `CASC_JENKINS_CONFIG` environment variable to the path of the YAML file or to a folder that holds several files. The plugin reads the files at startup and applies them. Secrets can be read from environment variables with the `${VAR}` syntax, so the file itself holds no passwords.

```yaml
jenkins:
  systemMessage: "Build server for the shop team"
  numExecutors: 0
  securityRealm:
    local:
      allowsSignup: false
unclassified:
  location:
    url: "https://jenkins.example.com/"
```

## 85: Why set numExecutors to 0 on the controller?

With zero executors, the controller does not run builds itself. All work goes to agents, which keeps the controller free for its own tasks, such as the web UI and scheduling. It also reduces the damage a bad build can do to the controller.

## 86: How do you keep the controller secure?

Turn on the security realm and an authorization strategy, and do not allow anonymous users to read or change jobs. Keep Jenkins and its plugins up to date, and disable the agent-to-controller access control only if you have no other choice. Use a role-based strategy for teams that need different permissions.

## 87: What is the difference between a job's read access and a build's access to secrets?

Read access to a job lets a user see its configuration and logs. A build can use any credential that the job is allowed to use, and it can print secrets by mistake. For that reason, limit which jobs can use which credentials, and keep credentials in folders that only the right team can reach.

## 88: How do you back up a Jenkins controller?

Back up the Jenkins home directory on a schedule, excluding large build directories if you do not need them. Keep the `secrets` folder with the backup, because the credentials cannot be decrypted without the master key. Test restores regularly, not only when a disaster happens.

## 89: How do you upgrade Jenkins safely?

Read the changelog and the upgrade notes for the new version, then test the upgrade on a copy of the controller. Check that each plugin supports the new core version. Back up the Jenkins home directory before you upgrade, and keep the old WAR file so you can roll back.

## 90: What is the Java requirement for Jenkins?

Jenkins runs on a Java runtime, and each core release sets a minimum Java version. Current LTS releases need a recent long-term Java release, such as Java 21 or later. Check the Java Support Policy page on jenkins.io before you upgrade the controller or the agents.

## 91: How does an inbound agent connect to the controller?

The agent starts, then opens a connection to the controller using the WebSocket option or the older TCP option. The controller uses a secret and the agent name to authenticate the connection. Inbound agents are useful when the controller cannot reach the agent, for example behind a firewall.

## 92: What is the difference between an SSH agent and an inbound agent?

An SSH agent is one where the controller connects out to the machine over SSH and starts the agent process. An inbound agent connects back to the controller. Use SSH when you can reach the machine from the controller, and use inbound when the machine sits behind a firewall or NAT.

## 93: How do you speed up a slow pipeline?

Look at the stage timings first, then run independent stages in parallel, cache dependencies, and avoid full clones when a shallow clone is enough. Split tests across several agents, and use Docker images that already contain the tools. Measure again after each change so you know which change helped.

## 94: What does a shallow Git clone do in Jenkins?

A shallow clone fetches only the most recent commits of a branch, not the full history. It makes checkout faster on large repositories. You can set the depth in the Git SCM settings. Some steps, such as version tools that read the full history, need the full clone.

## 95: How do you run a build that needs a clean environment every time?

Use a fresh agent for each build, such as a Docker container or a Kubernetes pod, and clean the workspace in the `post` block. This prevents leftover files or global packages from one build changing the result of another. Fresh agents trade some speed for repeatable results.

## 96: How do you run the same pipeline for pull requests from forks?

Multibranch and GitHub Branch Source jobs can build forks, but forks are untrusted code. Restrict which contributors can run builds, and never give fork builds access to deployment secrets. Many teams run a separate, limited pipeline for forks, and run the full pipeline only after a maintainer approves it.

## 97: What does the parallel block do when one branch fails?

By default, the other parallel branches keep running until they end. When you set `failFast true` on the `parallel` block, Jenkins stops the other branches as soon as one fails. Use it when a failed test makes the other results less useful.

## 98: How do you get build information into a Slack message?

Call the Slack notification step from the Slack plugin in a `post` block, and pass the job name, the build number and the build URL. Use the result of the build, from `currentBuild.currentResult`, to pick the color or the text. Keep the message short so people can act on it.

## 99: What is currentBuild?

The `currentBuild` object gives you information about the run that is happening now. It has fields such as `number`, `result`, `currentResult` and `displayName`. You can change `currentBuild.displayName` to show a version number in the build list.

```groovy
script {
  currentBuild.displayName = "shop-api ${env.BUILD_NUMBER}"
  currentBuild.description = "Commit ${env.GIT_COMMIT?.take(7)}"
}
```

## 100: How do you test a shared library or a complex Jenkinsfile?

Use the Jenkins Pipeline Unit library with JUnit, which runs the Groovy code on a fake pipeline engine and lets you check which steps were called. Combine it with the Declarative Linter in CI. This catches mistakes before the pipeline runs on a real controller.

# Advanced Questions (101-150)

## 101: How does the Jenkins controller schedule work across agents?

The controller keeps a queue of build items. For each item, it checks the labels and the required resources, then picks an online agent with a free executor. The scheduler also considers the agent's load and the build's priority, and the build is assigned once a match is found. Understanding this helps you explain why a build waits even when some agents look idle.

## 102: How does a pipeline survive a controller restart?

Jenkins Pipeline writes its state to disk as the build runs. When the controller restarts, the pipeline resumes from the last saved point, if the durability setting allows it. The durability setting trades speed for safety: the most durable mode writes after every step, and the performance-optimized mode saves less often and runs faster.

## 103: What does the durability setting control?

The durability hint decides how often the pipeline state is written to disk. Max durability writes after each step and survives a crash without losing progress. Performance-optimized writes less often, which is faster for steps that run many times. Choose the mode by balancing the cost of re-running a build against the cost of slower steps.

## 104: How does CPS work in Jenkins Pipeline?

Jenkins Pipeline uses Continuation-Passing Style, a transformation that lets the engine pause and resume a Groovy script at any step. The script is rewritten at compile time so each step can save the state of the program. This is why some Groovy constructs, such as certain iterators, need `@NonCPS` to run without the transformation.

## 105: What problems can come from the CPS transformation?

Some Java and Groovy features, such as lambdas or some iterators, do not work well with CPS, because the engine cannot save their state. Code that does heavy computation in CPS can also slow the pipeline down. Move that work into `@NonCPS` methods or into a shell step.

## 106: How do you design a shared library for many teams?

Version the library with tags, so each team can pin a release. Keep the public functions small, with named parameters and a clear defaults map. Test the functions with a unit test library, and document the breaking changes in the changelog. Avoid global state, because each Jenkinsfile loads the library fresh.

## 107: Why does a shared library need to be marked as trusted?

Global trusted libraries run with the full permissions of the pipeline engine, so they are not sandboxed. Because of this, only administrators should add them. Untrusted libraries, loaded from a repository a project can change, run inside the Groovy sandbox with stricter rules.

## 108: How do you pass credentials to a shared library safely?

Let the library read the credential inside its own `withCredentials` block, and pass only the credential ID from the Jenkinsfile. Never pass the secret value as a parameter, because it can end up in logs or in a build record. Keep the secret inside the smallest block that needs it.

## 109: How does the Kubernetes plugin handle pod templates?

Each pod template defines the containers, volumes and labels for a kind of agent. The plugin creates a pod from the template when a build needs an agent with the matching label. You can inherit from a base template, which keeps the common containers and volumes in one place.

## 110: What happens to Kubernetes agent pods when a build is aborted?

When a build is aborted, Jenkins stops the steps and deletes the agent pod. If the controller goes down while a pod is running, the pod may stay behind, and an idle timeout or a cleanup job should remove it. Set limits on the number of agents and pods, so a runaway pipeline cannot take over the cluster.

## 111: How do you handle a Kubernetes cluster that runs out of capacity?

Set a cloud limit on the number of agents in the Kubernetes plugin, so Jenkins does not ask for more pods than the cluster can run. Use resource requests and limits in the pod spec, so the scheduler places the pods correctly. Builds queue while they wait, which is safer than failing with out-of-memory errors.

## 112: What is the difference between a pod template label and an agent name in Kubernetes?

The label is the name that pipelines use to ask for a pod template, and many pods can share one label. The agent name is unique for each running pod, and Jenkins generates it when it creates the pod. Pipelines should always ask for a label, never a specific agent name.

## 113: How do you keep Jenkins secure with an external identity provider?

Connect Jenkins to an identity provider with OpenID Connect or SAML, using a plugin for that protocol. Map the groups from the provider to Jenkins roles, and turn off the built-in admin login after you test the new setup. Keep one break-glass admin account, stored in a safe place, for emergencies.

## 114: What does CSRF protection do in Jenkins?

Cross-site request forgery protection makes Jenkins require a crumb, a token tied to the user's session, on every POST request. Without it, a malicious web page could trigger actions in a logged-in user's browser. Keep this protection on, and make scripts that call the REST API fetch a crumb first.

## 115: How do you call the Jenkins REST API to start a build with parameters?

Fetch a crumb from `/crumbIssuer/api/json`, then send a POST request to `/job/NAME/buildWithParameters` with the crumb in a header. Use an API token rather than a password. The response has a queue URL, and you can poll it to find the build number.

```bash
CRUMB=$(curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" \
  "$JENKINS_URL/crumbIssuer/api/json" | jq -r '.crumbRequestField + ":" + .crumb')

curl -s -X POST -u "$JENKINS_USER:$JENKINS_TOKEN" \
  -H "$CRUMB" \
  "$JENKINS_URL/job/shop-api/buildWithParameters?ENVIRONMENT=staging"
```

## 116: What is a webhook loop and how do you avoid one?

A webhook loop happens when a build pushes a commit that triggers another build, which pushes again. A common example is a job that updates a version file and commits it. Avoid it by skipping builds for commits made by the bot account, or by using a commit message marker that the trigger ignores.

## 117: How do you get the result of one pipeline inside another pipeline?

Use the `build` step with the job name and `wait: true`, then read the result from the returned object. The `propagate` option controls whether a failure in the downstream job fails the upstream one. For parts that must run on their own, a trigger job is simpler.

```groovy
script {
  def run = build job: 'shop-api-deploy', wait: true, propagate: false,
                  parameters: [string(name: 'ENVIRONMENT', value: 'staging')]
  echo "Downstream result: ${run.getResult()}"
}
```

## 118: What is the difference between build and an upstream and downstream trigger?

An upstream trigger starts a job when another job finishes, and the link appears in the build page of both jobs. The `build` step is a direct call from one pipeline to another, which can pass parameters and wait for the result. Use the `build` step when you need the result, and use triggers when the jobs are only loosely related.

## 119: How do you keep the pipeline definition consistent across hundreds of repositories?

Put the common pipeline into a shared library, and have each Jenkinsfile call one function, such as `standardNodePipeline()`. Teams then configure only the differences, such as the test command or the deploy target. This keeps changes in one place and lets you update every project at once.

## 120: How do you test a shared library with real pipeline behavior?

Run a test controller in a container, load the library, and run a small test pipeline against a Git repository that is part of the test. This checks the integration of the steps, which unit tests with a fake engine cannot. Run these tests in CI, not on the production controller.

## 121: How do you handle secrets in the JCasC file for a Kubernetes install?

Store the secret values in a Kubernetes Secret, mount them as environment variables or files, and refer to them in the YAML with `${VAR}` or the secrets file syntax. The YAML can then live in a ConfigMap or Git without the secret values. Rotate the Secret and restart the controller when the value changes.

## 122: What does the Jenkins Configuration as Code plugin do with a setting that is removed from the YAML?

It does not remove the setting from the running system by default. The plugin applies what the YAML says, but settings that were set through the UI and then dropped from the file can remain. Teams that want full control use the plugin's reload mode, and they test the change on a staging controller first.

## 123: How do you run Jenkins with multiple controllers for one large organization?

Split the work by team or product, with one controller per group, so an outage or a bad plugin affects only one group. Share the shared libraries and the configuration files through Git. Use central tooling to watch the controllers and to keep their plugin versions aligned.

## 124: What is the Jenkins quiet mode and when do you use it?

Quiet mode stops Jenkins from starting new builds, while it lets running builds finish. You turn it on before a restart or an upgrade, and then you restart the controller after the builds finish. This avoids cutting builds in the middle of a deploy.

## 125: How does Jenkins store build data on disk?

Each build has a folder under the job folder in Jenkins home, with a log file, the build XML and any archived artifacts. Old builds are removed by the discard policy. Large numbers of builds make the disk grow fast, so set a limit on the build history and move large artifacts to external storage.

## 126: How would you design a Jenkins setup for a team of 200 developers building Node.js services?

Start with one controller per trust boundary, not per team, and keep it free of executors. Put all builds on ephemeral Kubernetes agents with pinned Node.js images, and move common steps into a versioned shared library. Use JCasC for the setup, folders for team permissions, and a backup plan for the Jenkins home directory. Watch queue times and agent failures, and add capacity where the queue grows.

## 127: How do you make Node.js builds reproducible in Jenkins?

Pin the Node.js version with the image tag or the tool name, and commit the lock file. Install with `npm ci`, and avoid global installs that change between agents. Record the Node.js version and the commit SHA in the build description, so you can rebuild the same output later.

## 128: What are the risks of running npm install scripts in CI?

Packages can run install scripts, which can read environment variables and reach the network. A bad dependency could steal tokens that are in the environment. Use `npm ci --ignore-scripts` where possible, keep secrets out of the install stage, and restrict outgoing network access on the agents.

## 129: How do you publish an npm package from Jenkins without leaking the token?

Store the npm token as a secret text credential, and expose it only inside `withCredentials`. Write the token to a temporary `.npmrc` file in the workspace, and delete it afterward. Publish only from the main branch or from tags, and check that the version in `package.json` has not been published before.

```groovy
stage('Publish') {
  when { tag 'v*' }
  steps {
    withCredentials([string(credentialsId: 'npm-token', variable: 'NPM_TOKEN')]) {
      sh '''
        echo "//registry.npmjs.org/:_authToken=${NPM_TOKEN}" > .npmrc
        npm publish --access public
        rm -f .npmrc
      '''
    }
  }
}
```

## 130: What is the risk of a failed rm step after a secret is written to a file?

If a step fails before the cleanup runs, the file with the token remains in the workspace. Another job on the same agent could read it if the workspace is shared. Use a `post { always { } }` block to delete the file, or write the token to a file that lives only in a temporary directory.

## 131: How would you roll back a bad deployment from Jenkins?

Keep a rollback job that takes the previous image tag or release as a parameter, and redeploys it with the same steps as the normal deploy. Store the last known good version in a place the job can read, such as a Git tag or a config file. A rollback should be a normal, tested pipeline, not a manual command.

## 132: How do you set up blue-green or canary deployments in a Jenkins pipeline?

Jenkins runs the steps, but the traffic shift happens in the platform, such as the load balancer or the Kubernetes service. The pipeline deploys the new version next to the old one, runs smoke tests, and then switches traffic with a step or an API call. Use `input` for a manual approval before the switch.

## 133: How do you make a pipeline stop if a secret shows up in the logs?

Jenkins masks credentials that come from the credentials store, but it cannot mask values that the pipeline creates itself. Add a scanning step, such as a secret scanner, to the pipeline before the publish stage, and fail the build when it finds a match. Rotate any secret that appeared in the logs.

## 134: How do you monitor a Jenkins controller in production?

Expose the metrics with the Prometheus metrics plugin, and watch the queue length, the number of online agents, the executor use, the disk space, the garbage collection time and the heap size. Alert on a growing queue, offline agents and a disk that is nearly full. Keep the controller logs in a central log system.

## 135: What is a Jenkins agent that goes offline in the middle of a build?

The controller marks the agent as offline and the running steps fail or hang, depending on the connection. Pipeline steps that wait for a process can be stuck until the timeout. Use timeouts and retry around network-dependent steps, and set agents to reconnect automatically.

## 136: How do you scale the build agents during peak hours?

Use a cloud provider integration, such as the Kubernetes plugin or an EC2 plugin, that creates agents when the queue grows and removes them when they are idle. Set minimum and maximum limits. Pre-pull the images on the cluster nodes, so the first build does not wait for a large download.

## 137: What is the difference between pipeline replay and a re-run?

Replay opens the pipeline script of an earlier build, lets you edit it, and runs it again without committing a change. A re-run starts the same build again, with the same code and parameters. Replay is useful for debugging a pipeline change, but the change is not saved to the repository.

## 138: How do you handle flaky tests in a pipeline?

Mark the flaky tests clearly, and track how often they fail. Use a retry for the test command only if the cause is outside your control, such as a network service. Fix the root cause when you can, and remove the retry once the test is stable, so real failures are not hidden.

## 139: What is a Jenkins build that spends most of its time waiting, and how do you find the cause?

Look at the stage timings in the pipeline view and the console log. Waiting usually means the queue, a lock, an input step or a slow download. The Pipeline Graph view shows which stage is slow, and the timing report can show the time spent in each step.

## 140: How do you protect against a pipeline that deletes production data by mistake?

Keep destructive steps behind an `input` approval and a separate job with fewer permissions. Use a `when` condition so that only the right branch can run the step. Back up the data before the step runs, and test the restore so the backup is known to work.

## 141: How do you design an audit trail for deployments run through Jenkins?

Record who started each build, which commit and image were deployed, the parameters, and the approver of any `input` step. Store these in the build description or in an external log, and keep the build records for the time your policy needs. Limit who can change the deployment jobs, and log those changes too.

## 142: What is the risk of a job that uses a parameter directly in a shell command?

A user can enter a value that changes the command, for example a semicolon followed by another command. This is a command injection risk. Validate parameters with a list of allowed values, such as a `choice` parameter, and pass values as environment variables instead of building the command text.

## 143: How do you test whether a Jenkinsfile change will break the pipeline before merging?

Run the change on a branch with a multibranch job, or in a staging controller that has the same plugins. Use the Declarative Linter in pull request checks. Keep a test repository for the pipeline, where each change runs the full pipeline with fake deploy targets.

## 144: How do you avoid storing large artifacts in the Jenkins home directory?

Upload the build output to an external store, such as an object storage bucket or a package registry, in a post step. Keep only the link or the version in the build record. This keeps the controller disk small and makes the artifacts easy to share with other systems.

## 145: What is the trade-off between many small jobs and one large pipeline?

Many small jobs are easy to understand and can run in parallel, but they need more setup and can hide the full picture of a release. One large pipeline shows the whole flow in one place, but it is slower to change and a failure can block everything. Most teams use one pipeline per service, with shared steps in a library.

## 146: How do you migrate a freestyle job to a pipeline?

List each build step and post-build action, then map each one to a stage or a `post` block in the Jenkinsfile. Move the secrets into the credentials store, and test the pipeline on a branch. Run both jobs side by side for a short time, then disable the old freestyle job.

## 147: How do you stop a pipeline from using outdated plugin behavior after an upgrade?

Pin the plugin versions in the setup, and run the pipeline tests after each plugin update. Read the release notes for the plugins that your pipelines use, such as the Pipeline and Git plugins. Keep a staging controller that gets updates first, so breaking changes show up there.

## 148: What do you check in an incident where Jenkins is slow for all users?

Check the controller's heap and garbage collection, the disk space, and the number of threads. Look for a very large build history, a plugin that blocks the UI, or a large number of jobs that poll the repository at once. Use the thread dump from the controller to see where the time goes, then fix the cause and add monitoring for it.

## 149: How do you reduce the load of repository polling on a large Jenkins install?

Switch from polling to webhooks, so Jenkins runs a build only when the repository tells it to. Where polling is still needed, spread the schedule of the jobs with the `H` symbol, and limit the number of concurrent polls. Remove jobs that no longer have a repository.

## 150: What is your approach to upgrading a Jenkins install that has hundreds of plugins?

Start with a list of the installed plugins and their versions, and check which ones are still maintained. Upgrade the core on a staging controller, then upgrade the plugins in small groups, running the pipeline tests after each group. Keep the full backup and the old WAR file, so a failed upgrade can be rolled back quickly.
