# SonarQube Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 SonarQube interview questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target SonarQube Server 2026.x, SonarQube Community Build, SonarQube Cloud and SonarQube for IDE, as of late 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is SonarQube?](#1-what-is-sonarqube)
- [2: What is static analysis?](#2-what-is-static-analysis)
- [3: What is SonarQube Server?](#3-what-is-sonarqube-server)
- [4: What is SonarQube Community Build?](#4-what-is-sonarqube-community-build)
- [5: What is SonarQube Cloud?](#5-what-is-sonarqube-cloud)
- [6: What is SonarQube for IDE?](#6-what-is-sonarqube-for-ide)
- [7: What is an LTA release of SonarQube Server?](#7-what-is-an-lta-release-of-sonarqube-server)
- [8: What are the three software qualities in SonarQube?](#8-what-are-the-three-software-qualities-in-sonarqube)
- [9: What is a bug in SonarQube?](#9-what-is-a-bug-in-sonarqube)
- [10: What is a vulnerability in SonarQube?](#10-what-is-a-vulnerability-in-sonarqube)
- [11: What is a code smell?](#11-what-is-a-code-smell)
- [12: What is a security hotspot?](#12-what-is-a-security-hotspot)
- [13: What is the difference between a vulnerability and a security hotspot?](#13-what-is-the-difference-between-a-vulnerability-and-a-security-hotspot)
- [14: What are the issue severities in SonarQube?](#14-what-are-the-issue-severities-in-sonarqube)
- [15: What is an issue in SonarQube?](#15-what-is-an-issue-in-sonarqube)
- [16: What is a rule in SonarQube?](#16-what-is-a-rule-in-sonarqube)
- [17: What is a quality profile?](#17-what-is-a-quality-profile)
- [18: What is the Sonar way quality profile?](#18-what-is-the-sonar-way-quality-profile)
- [19: What is a quality gate?](#19-what-is-a-quality-gate)
- [20: What is the Sonar way quality gate?](#20-what-is-the-sonar-way-quality-gate)
- [21: What is new code in SonarQube?](#21-what-is-new-code-in-sonarqube)
- [22: What is overall code in SonarQube?](#22-what-is-overall-code-in-sonarqube)
- [23: What is technical debt in SonarQube?](#23-what-is-technical-debt-in-sonarqube)
- [24: What do the rating scales A to E mean?](#24-what-do-the-rating-scales-a-to-e-mean)
- [25: How is the reliability rating calculated?](#25-how-is-the-reliability-rating-calculated)
- [26: What is code coverage in SonarQube?](#26-what-is-code-coverage-in-sonarqube)
- [27: What are duplications in SonarQube?](#27-what-are-duplications-in-sonarqube)
- [28: Which languages does SonarQube support?](#28-which-languages-does-sonarqube-support)
- [29: What is a project in SonarQube?](#29-what-is-a-project-in-sonarqube)
- [30: What is a project key?](#30-what-is-a-project-key)
- [31: What is the SonarScanner CLI?](#31-what-is-the-sonarscanner-cli)
- [32: What is the sonar-project.properties file?](#32-what-is-the-sonar-projectproperties-file)
- [33: What does a basic sonar-project.properties file look like?](#33-what-does-a-basic-sonar-projectproperties-file-look-like)
- [34: What does sonar.projectKey do?](#34-what-does-sonarprojectkey-do)
- [35: What does sonar.sources do?](#35-what-does-sonarsources-do)
- [36: What does sonar.host.url do?](#36-what-does-sonarhosturl-do)
- [37: What does sonar.token do?](#37-what-does-sonartoken-do)
- [38: How do you run a basic scan with the SonarScanner CLI?](#38-how-do-you-run-a-basic-scan-with-the-sonarscanner-cli)
- [39: How do you pass scanner settings on the command line?](#39-how-do-you-pass-scanner-settings-on-the-command-line)
- [40: What is the SonarScanner for npm?](#40-what-is-the-sonarscanner-for-npm)
- [41: How do you run the SonarScanner for npm in JavaScript?](#41-how-do-you-run-the-sonarscanner-for-npm-in-javascript)
- [42: What are the Maven and Gradle scanners?](#42-what-are-the-maven-and-gradle-scanners)
- [43: What is the SonarScanner for .NET?](#43-what-is-the-sonarscanner-for-net)
- [44: What does the web dashboard show?](#44-what-does-the-web-dashboard-show)
- [45: Where do you see the list of issues?](#45-where-do-you-see-the-list-of-issues)
- [46: What does it mean to accept an issue?](#46-what-does-it-mean-to-accept-an-issue)
- [47: What is a false positive?](#47-what-is-a-false-positive)
- [48: How do you mark an issue as fixed?](#48-how-do-you-mark-an-issue-as-fixed)
- [49: What is the default admin account in SonarQube?](#49-what-is-the-default-admin-account-in-sonarqube)
- [50: How do you start SonarQube with Docker?](#50-how-do-you-start-sonarqube-with-docker)

### Moderate Questions (51-100)

- [51: How do you run a SonarQube scan in GitHub Actions against a self-hosted SonarQube Server?](#51-how-do-you-run-a-sonarqube-scan-in-github-actions-against-a-self-hosted-sonarqube-server)
- [52: How do you run a SonarQube scan in GitHub Actions against SonarQube Cloud?](#52-how-do-you-run-a-sonarqube-scan-in-github-actions-against-sonarqube-cloud)
- [53: How do you fail a GitHub Actions job when the quality gate fails?](#53-how-do-you-fail-a-github-actions-job-when-the-quality-gate-fails)
- [54: How do you run a SonarQube analysis in GitLab CI?](#54-how-do-you-run-a-sonarqube-analysis-in-gitlab-ci)
- [55: How do you run a SonarQube analysis in a Jenkins pipeline?](#55-how-do-you-run-a-sonarqube-analysis-in-a-jenkins-pipeline)
- [56: How do you set up SonarQube analysis in an Azure DevOps pipeline?](#56-how-do-you-set-up-sonarqube-analysis-in-an-azure-devops-pipeline)
- [57: How do you turn on pull request decoration, and which edition does it need?](#57-how-do-you-turn-on-pull-request-decoration-and-which-edition-does-it-need)
- [58: How do you analyze a branch in SonarQube, and why does Community Build not support it?](#58-how-do-you-analyze-a-branch-in-sonarqube-and-why-does-community-build-not-support-it)
- [59: How do you pass pull request details to the scanner when CI does not detect them?](#59-how-do-you-pass-pull-request-details-to-the-scanner-when-ci-does-not-detect-them)
- [60: How do you make the scanner wait for the quality gate with sonar.qualitygate.wait?](#60-how-do-you-make-the-scanner-wait-for-the-quality-gate-with-sonarqualitygatewait)
- [61: How do you change how long the scanner waits for the quality gate?](#61-how-do-you-change-how-long-the-scanner-waits-for-the-quality-gate)
- [62: How do you import JavaScript test coverage from Jest into SonarQube?](#62-how-do-you-import-javascript-test-coverage-from-jest-into-sonarqube)
- [63: How do you import TypeScript coverage from Vitest into SonarQube?](#63-how-do-you-import-typescript-coverage-from-vitest-into-sonarqube)
- [64: How do you handle coverage in a monorepo with several packages?](#64-how-do-you-handle-coverage-in-a-monorepo-with-several-packages)
- [65: How do you tell SonarQube which files are tests with sonar.tests?](#65-how-do-you-tell-sonarqube-which-files-are-tests-with-sonartests)
- [66: How do you narrow the test files with sonar.test.inclusions and sonar.test.exclusions?](#66-how-do-you-narrow-the-test-files-with-sonartestinclusions-and-sonartestexclusions)
- [67: How do you exclude files from the analysis with sonar.exclusions?](#67-how-do-you-exclude-files-from-the-analysis-with-sonarexclusions)
- [68: How do you exclude files from coverage only, without skipping the analysis?](#68-how-do-you-exclude-files-from-coverage-only-without-skipping-the-analysis)
- [69: How do you skip duplication checks for some files?](#69-how-do-you-skip-duplication-checks-for-some-files)
- [70: How do you limit the scan to a few folders with sonar.inclusions?](#70-how-do-you-limit-the-scan-to-a-few-folders-with-sonarinclusions)
- [71: How do you copy the built-in Sonar way profile and activate extra rules?](#71-how-do-you-copy-the-built-in-sonar-way-profile-and-activate-extra-rules)
- [72: How do you assign a custom quality profile to one project and not change the default?](#72-how-do-you-assign-a-custom-quality-profile-to-one-project-and-not-change-the-default)
- [73: How do you add a quality gate condition for coverage on new code?](#73-how-do-you-add-a-quality-gate-condition-for-coverage-on-new-code)
- [74: How do you add a quality gate condition on security hotspots?](#74-how-do-you-add-a-quality-gate-condition-on-security-hotspots)
- [75: What new code period options can you choose, and how do you pick one?](#75-what-new-code-period-options-can-you-choose-and-how-do-you-pick-one)
- [76: How do you set the new code period to a previous version?](#76-how-do-you-set-the-new-code-period-to-a-previous-version)
- [77: How do you set a specific analysis as the new code baseline?](#77-how-do-you-set-a-specific-analysis-as-the-new-code-baseline)
- [78: How do you create a project analysis token, and why use it instead of a user token?](#78-how-do-you-create-a-project-analysis-token-and-why-use-it-instead-of-a-user-token)
- [79: Which permissions does a CI token need to run an analysis?](#79-which-permissions-does-a-ci-token-need-to-run-an-analysis)
- [80: How do you rotate or revoke a SonarQube token?](#80-how-do-you-rotate-or-revoke-a-sonarqube-token)
- [81: How do you connect SonarQube for IDE to a server with connected mode?](#81-how-do-you-connect-sonarqube-for-ide-to-a-server-with-connected-mode)
- [82: How do you set up a monorepo with several projects in one SonarQube instance?](#82-how-do-you-set-up-a-monorepo-with-several-projects-in-one-sonarqube-instance)
- [83: How do you check that TypeScript files are actually analyzed?](#83-how-do-you-check-that-typescript-files-are-actually-analyzed)
- [84: How do you import ESLint results into SonarQube?](#84-how-do-you-import-eslint-results-into-sonarqube)
- [85: How do you import issues from other tools with the generic external issues format?](#85-how-do-you-import-issues-from-other-tools-with-the-generic-external-issues-format)
- [86: How do you review a security hotspot and set its status?](#86-how-do-you-review-a-security-hotspot-and-set-its-status)
- [87: How do you send SonarQube results to another service with a webhook?](#87-how-do-you-send-sonarqube-results-to-another-service-with-a-webhook)
- [88: How do you add a SonarQube quality gate badge to a README?](#88-how-do-you-add-a-sonarqube-quality-gate-badge-to-a-readme)
- [89: How do you decide between project settings and global settings?](#89-how-do-you-decide-between-project-settings-and-global-settings)
- [90: How do you mark an issue as a false positive without losing that decision?](#90-how-do-you-mark-an-issue-as-a-false-positive-without-losing-that-decision)
- [91: How do you use NOSONAR comments, and when should you avoid them?](#91-how-do-you-use-nosonar-comments-and-when-should-you-avoid-them)
- [92: How do you debug a failed scan?](#92-how-do-you-debug-a-failed-scan)
- [93: How do you choose between SonarQube Cloud and a self-hosted SonarQube Server?](#93-how-do-you-choose-between-sonarqube-cloud-and-a-self-hosted-sonarqube-server)
- [94: How do you upgrade a self-hosted SonarQube Server safely?](#94-how-do-you-upgrade-a-self-hosted-sonarqube-server-safely)
- [95: How do you set up PostgreSQL as the SonarQube database?](#95-how-do-you-set-up-postgresql-as-the-sonarqube-database)
- [96: How do you run SonarQube with Docker Compose?](#96-how-do-you-run-sonarqube-with-docker-compose)
- [97: How do you read the quality gate status from Node.js with the Web API?](#97-how-do-you-read-the-quality-gate-status-from-nodejs-with-the-web-api)
- [98: How do you fetch project measures with curl?](#98-how-do-you-fetch-project-measures-with-curl)
- [99: How do you fix an out-of-memory error in the scanner during CI?](#99-how-do-you-fix-an-out-of-memory-error-in-the-scanner-during-ci)
- [100: How do you handle a scanner that cannot find Java in CI?](#100-how-do-you-handle-a-scanner-that-cannot-find-java-in-ci)

### Advanced Questions (101-150)

- [101: What are the main components of a SonarQube Server installation, and what does each one do?](#101-what-are-the-main-components-of-a-sonarqube-server-installation-and-what-does-each-one-do)
- [102: What happens between running the scanner and seeing results in the UI?](#102-what-happens-between-running-the-scanner-and-seeing-results-in-the-ui)
- [103: How can a CI job wait until the Compute Engine has finished processing an analysis?](#103-how-can-a-ci-job-wait-until-the-compute-engine-has-finished-processing-an-analysis)
- [104: How do you diagnose and tune a growing Compute Engine queue?](#104-how-do-you-diagnose-and-tune-a-growing-compute-engine-queue)
- [105: Why can Elasticsearch be rebuilt, and what does that mean for backups?](#105-why-can-elasticsearch-be-rebuilt-and-what-does-that-mean-for-backups)
- [106: How is a Data Center Edition cluster laid out, and why are there two kinds of node?](#106-how-is-a-data-center-edition-cluster-laid-out-and-why-are-there-two-kinds-of-node)
- [107: What does Hazelcast do in a Data Center Edition cluster?](#107-what-does-hazelcast-do-in-a-data-center-edition-cluster)
- [108: In what order should a Data Center Edition cluster be started and stopped?](#108-in-what-order-should-a-data-center-edition-cluster-be-started-and-stopped)
- [109: How should you size search nodes compared with application nodes?](#109-how-should-you-size-search-nodes-compared-with-application-nodes)
- [110: How do you split JVM memory between the SonarQube processes?](#110-how-do-you-split-jvm-memory-between-the-sonarqube-processes)
- [111: Why does Elasticsearch need a higher vm.max_map_count, and how do you verify the host settings?](#111-why-does-elasticsearch-need-a-higher-vmmax_map_count-and-how-do-you-verify-the-host-settings)
- [112: How do you run SonarQube in Docker with a read-only root filesystem?](#112-how-do-you-run-sonarqube-in-docker-with-a-read-only-root-filesystem)
- [113: What should you check when running SonarQube against an external PostgreSQL database?](#113-what-should-you-check-when-running-sonarqube-against-an-external-postgresql-database)
- [114: What does a sound backup strategy for SonarQube look like?](#114-what-does-a-sound-backup-strategy-for-sonarqube-look-like)
- [115: How should you plan an upgrade of SonarQube Server?](#115-how-should-you-plan-an-upgrade-of-sonarqube-server)
- [116: What is the LTA release, and how long does an LTA receive patches?](#116-what-is-the-lta-release-and-how-long-does-an-lta-receive-patches)
- [117: How does MQR mode differ from Standard Experience mode?](#117-how-does-mqr-mode-differ-from-standard-experience-mode)
- [118: What changes when an existing instance switches from Standard Experience to MQR mode?](#118-what-changes-when-an-existing-instance-switches-from-standard-experience-to-mqr-mode)
- [119: How does taint analysis find a data flow vulnerability?](#119-how-does-taint-analysis-find-a-data-flow-vulnerability)
- [120: Why does taint analysis miss some real vulnerabilities?](#120-why-does-taint-analysis-miss-some-real-vulnerabilities)
- [121: How is cognitive complexity calculated?](#121-how-is-cognitive-complexity-calculated)
- [122: How does cognitive complexity differ from cyclomatic complexity?](#122-how-does-cognitive-complexity-differ-from-cyclomatic-complexity)
- [123: How does SonarQube detect duplicated code?](#123-how-does-sonarqube-detect-duplicated-code)
- [124: How does SonarQube decide that an issue on a new analysis is the same issue as before?](#124-how-does-sonarqube-decide-that-an-issue-on-a-new-analysis-is-the-same-issue-as-before)
- [125: Why does an issue sometimes show up as new after a refactor, even though nothing new was introduced?](#125-why-does-an-issue-sometimes-show-up-as-new-after-a-refactor-even-though-nothing-new-was-introduced)
- [126: How do new code periods work, and why do they matter?](#126-how-do-new-code-periods-work-and-why-do-they-matter)
- [127: How does the clean as you code approach work in practice?](#127-how-does-the-clean-as-you-code-approach-work-in-practice)
- [128: How should you design a quality gate for a large legacy codebase?](#128-how-should-you-design-a-quality-gate-for-a-large-legacy-codebase)
- [129: A quality gate is blocking a hotfix. What should you do?](#129-a-quality-gate-is-blocking-a-hotfix-what-should-you-do)
- [130: How can teams game SonarQube metrics, and how do you prevent it?](#130-how-can-teams-game-sonarqube-metrics-and-how-do-you-prevent-it)
- [131: How do you roll out SonarQube to more than 100 repositories?](#131-how-do-you-roll-out-sonarqube-to-more-than-100-repositories)
- [132: How do permission templates help governance across many projects?](#132-how-do-permission-templates-help-governance-across-many-projects)
- [133: What are portfolios, and when should you use them?](#133-what-are-portfolios-and-when-should-you-use-them)
- [134: How do you automate SonarQube checks with the Web API from Node.js?](#134-how-do-you-automate-sonarqube-checks-with-the-web-api-from-nodejs)
- [135: What kinds of tokens does SonarQube use, and how should scripts authenticate?](#135-what-kinds-of-tokens-does-sonarqube-use-and-how-should-scripts-authenticate)
- [136: How do SAML or LDAP integrations affect group membership and access?](#136-how-do-saml-or-ldap-integrations-affect-group-membership-and-access)
- [137: How do you put SonarQube behind an HTTPS reverse proxy correctly?](#137-how-do-you-put-sonarqube-behind-an-https-reverse-proxy-correctly)
- [138: How does secrets detection differ from the regular security rules?](#138-how-does-secrets-detection-differ-from-the-regular-security-rules)
- [139: What does Advanced Security add to SonarQube Server, and which edition is it in?](#139-what-does-advanced-security-add-to-sonarqube-server-and-which-edition-is-it-in)
- [140: What is AI CodeFix, and what should you know before enabling it?](#140-what-is-ai-codefix-and-what-should-you-know-before-enabling-it)
- [141: What is AI Code Assurance, and how does it use the quality gate?](#141-what-is-ai-code-assurance-and-how-does-it-use-the-quality-gate)
- [142: How do you write a custom rule for Java in SonarQube?](#142-how-do-you-write-a-custom-rule-for-java-in-sonarqube)
- [143: Why are custom JavaScript rules written in Java no longer possible, and what should you use instead?](#143-why-are-custom-javascript-rules-written-in-java-no-longer-possible-and-what-should-you-use-instead)
- [144: How does pull request analysis work internally?](#144-how-does-pull-request-analysis-work-internally)
- [145: How do you keep analysis fast in a large monorepo?](#145-how-do-you-keep-analysis-fast-in-a-large-monorepo)
- [146: Does SonarQube support incremental analysis, and how does caching help?](#146-does-sonarqube-support-incremental-analysis-and-how-does-caching-help)
- [147: A scan takes 40 minutes. How do you find the bottleneck?](#147-a-scan-takes-40-minutes-how-do-you-find-the-bottleneck)
- [148: Coverage dropped after moving from Jest to Vitest. What would you check?](#148-coverage-dropped-after-moving-from-jest-to-vitest-what-would-you-check)
- [149: How does SonarQube compare with CodeQL, Semgrep, and ESLint?](#149-how-does-sonarqube-compare-with-codeql-semgrep-and-eslint)
- [150: What are the main limits of static analysis, and how should you account for false negatives?](#150-what-are-the-main-limits-of-static-analysis-and-how-should-you-account-for-false-negatives)

---

# Easy Questions (1-50)

## 1: What is SonarQube?

SonarQube is a tool that checks source code for bugs, security problems, and bad coding habits. It reads your code, compares it against a set of rules, and shows the results in a web dashboard. Teams use it to keep code quality steady as a project grows. It does not run the code, so it finds problems by reading the source only.

## 2: What is static analysis?

Static analysis means checking code without running it. A tool reads the source files, looks for patterns that are likely to be wrong, and reports them. SonarQube is a static analysis tool, so it can catch a null dereference or an unused variable before the code ever runs. Tests check behavior at runtime, while static analysis checks the code itself.

## 3: What is SonarQube Server?

SonarQube Server is the self-hosted product that you install and run on your own machines or servers. It is the main product for companies that want to keep their code and analysis results inside their own network. It comes in paid editions, such as Developer, Enterprise, and Data Center. Each new release is published on the Sonar downloads page.

## 4: What is SonarQube Community Build?

SonarQube Community Build is the free, open source edition of SonarQube that you host yourself. It is a good choice for learning, personal projects, and small teams that do not need paid features. It has the core analysis, the dashboard, quality gates, and many languages. Some advanced features are only available in the paid editions.

## 5: What is SonarQube Cloud?

SonarQube Cloud is the hosted, software as a service version of SonarQube. Sonar runs the server for you, so you do not need to install or maintain anything. It was previously called SonarCloud, so you may still see that name in older posts and tutorials. It is often used with GitHub, GitLab, Bitbucket, or Azure DevOps repositories.

## 6: What is SonarQube for IDE?

SonarQube for IDE is a plugin for code editors such as IntelliJ IDEA, Visual Studio, VS Code, and Eclipse. It shows issues in your code while you type, so you can fix them before you commit. It was previously called SonarLint. It runs analysis on your machine and does not replace the server.

## 7: What is an LTA release of SonarQube Server?

LTA stands for Long-Term Active. An LTA is a release that gets patches for a longer period than the regular releases. Teams that want stability usually run an LTA version on their production servers. Sonar publishes new releases several times a year, and one of them is named as the current LTA.

## 8: What are the three software qualities in SonarQube?

SonarQube groups its rules under three software qualities: Security, Reliability, and Maintainability. Security covers issues that can be exploited by attackers. Reliability covers issues that can make the code behave wrongly or crash. Maintainability covers issues that make the code harder to read, change, and test.

## 9: What is a bug in SonarQube?

A bug is code that is wrong and will likely cause unexpected behavior at runtime. Examples include a condition that is always true, or a value that is read before it is set. Bugs are counted under the Reliability quality. SonarQube shows how many bugs a project has and rates the project based on them.

## 10: What is a vulnerability in SonarQube?

A vulnerability is code that can be exploited to attack the system, such as a SQL query built from unchecked user input. Vulnerabilities are counted under the Security quality. They are usually more serious than a bug that only affects behavior. Each vulnerability is shown as an issue that a developer should fix.

## 11: What is a code smell?

A code smell is code that works but is hard to understand, change, or maintain. Examples include a function that is too long, a variable that is never used, or duplicated logic. Code smells are counted under the Maintainability quality. They do not usually break the app today, but they make future changes slower and riskier.

## 12: What is a security hotspot?

A security hotspot is code that is sensitive from a security point of view and needs a human to review it. SonarQube cannot always tell if the code is safe or risky, so it asks a developer to check. Each hotspot has a status such as To review, Safe, or Fixed. A hotspot is not automatically a confirmed vulnerability.

## 13: What is the difference between a vulnerability and a security hotspot?

A vulnerability is an issue that SonarQube is confident is a real security problem and that needs to be fixed. A security hotspot is code that might be a problem, so a person must decide whether it is safe. Vulnerabilities appear in the issues list, while hotspots appear in their own Security Hotspots page. Both belong to the Security quality.

## 14: What are the issue severities in SonarQube?

Severity shows how serious an issue is. The levels are Blocker, High, Medium, Low, and Info. Blocker is the most serious and is used for things that can crash production or expose data. Info means the issue has no expected impact on the application.

## 15: What is an issue in SonarQube?

An issue is one problem that SonarQube found in your code. Each issue points to a specific file and line, and it has a rule, a severity, and a software quality. The list of issues is the main working area for developers. You can filter the list by type, severity, status, or new code.

## 16: What is a rule in SonarQube?

A rule is a check that SonarQube runs against your code. Each rule is written for one language and describes a specific kind of problem. When the check finds a match, it creates an issue. Rules have their own pages with a description and examples of good and bad code.

## 17: What is a quality profile?

A quality profile is a set of rules for one language that SonarQube uses during analysis. Each project uses one quality profile per language. You can turn rules on or off, or change their severity, in a profile. Profiles let different teams check different things for the same language.

## 18: What is the Sonar way quality profile?

Sonar way is the default quality profile that Sonar provides for each supported language. It is a good starting point because it contains the rules Sonar recommends. You can copy it and change it if your team needs different rules. Most new projects start with it.

## 19: What is a quality gate?

A quality gate is a set of conditions that a project must meet to pass. Examples include no new bugs, no new vulnerabilities, or test coverage above a value. After each analysis, SonarQube says whether the project passed or failed the gate. Teams often use the gate to block merges when code does not meet the standard.

## 20: What is the Sonar way quality gate?

Sonar way is the default quality gate that Sonar provides. It checks the new code for things like bugs, vulnerabilities, security hotspots, duplications, and coverage. It is a good default for most teams. You can create your own gate with different conditions if the default is too strict or too loose.

## 21: What is new code in SonarQube?

New code is the code that was added or changed during a period that you define. SonarQube measures new code separately from the whole project. This helps a team fix the quality of what they are writing now, even if the old code has many issues. The period can be based on a number of days, a previous version, or a reference branch.

## 22: What is overall code in SonarQube?

Overall code is the full code of the project, including all files that were analyzed. Metrics for overall code show the total state of the project. Overall code often has many old issues, so teams usually focus on new code first. Both new code and overall code are shown on the dashboard.

## 23: What is technical debt in SonarQube?

Technical debt is the estimated time it would take to fix all the maintainability issues in a project. SonarQube calculates it from the code smells it found. The value is shown in time units, such as minutes, hours, or days. It helps teams see how much cleanup work is waiting.

## 24: What do the rating scales A to E mean?

SonarQube gives each project ratings from A to E for reliability, security, and maintainability. A is the best rating and E is the worst. The rating is based on the most severe issue of that quality. For example, one Blocker bug can lower the reliability rating to E.

## 25: How is the reliability rating calculated?

The reliability rating is based on the bugs in the project. If there are no bugs, the rating is A. If the worst bug is Low, the rating is B, Medium gives C, High gives D, and Blocker gives E. The rating is shown on the project dashboard next to the other ratings.

## 26: What is code coverage in SonarQube?

Code coverage is the percentage of your code that is run by automated tests. SonarQube does not run the tests itself. Instead, it reads a coverage report that your test tool produces, and then shows the result on the dashboard. Coverage helps teams see which parts of the code are not tested.

## 27: What are duplications in SonarQube?

Duplications measure how much of your code is repeated in other places. SonarQube shows the percentage of duplicated lines and the blocks that are copied. Repeated code is harder to maintain because a fix must be made in several places. A low duplication percentage is usually a good sign.

## 28: Which languages does SonarQube support?

SonarQube supports many programming languages, including Java, C#, JavaScript, TypeScript, Python, PHP, Go, and Kotlin. The exact list depends on the product and the version. Some languages are available in all editions, and others need a paid edition. Check the supported languages page for your version before you plan a project.

## 29: What is a project in SonarQube?

A project is the container that holds the analysis results for one codebase. Each time you scan the code, the results are stored in the project. The project has its own dashboard, issues list, and quality gate. Most teams create one project for each repository or application.

## 30: What is a project key?

A project key is the unique identifier of a project in SonarQube. You set it in your scanner configuration, and the scanner uses it to decide which project to update. It should be stable, because changing the key makes SonarQube treat the code as a new project. Keys can contain letters, numbers, dashes, underscores, dots, and colons.

## 31: What is the SonarScanner CLI?

The SonarScanner CLI is the command line tool that reads your source code and sends the analysis results to the SonarQube server. You run it from the root folder of your project. It works with any language that SonarQube supports. Other scanners, such as those for Maven or npm, use the same analysis engine under the hood.

## 32: What is the sonar-project.properties file?

The sonar-project.properties file is a text file in the root of your project that stores scanner settings. The scanner reads it automatically when it starts. It keeps the settings in the repository, so every developer and the CI server use the same values. Each line is a key and a value separated by an equals sign.

## 33: What does a basic sonar-project.properties file look like?

A basic file needs the project key, the source folder, and the server URL. The example below uses a local server on port 9000. You can add more keys later, such as exclusions or test folders.

```properties
sonar.projectKey=my-web-app
sonar.projectName=My Web App
sonar.sources=src
sonar.host.url=http://localhost:9000
```

## 34: What does sonar.projectKey do?

The sonar.projectKey property sets the unique key of the project. The scanner sends this key to the server with every analysis. The server uses it to find or create the matching project. Use a short, stable key such as my-web-app, and keep it the same for the life of the project.

## 35: What does sonar.sources do?

The sonar.sources property tells the scanner which folders contain the source code to analyze. You can list one folder or several, separated by commas. Setting it to a dot means the scanner starts from the project root. Files outside these folders are not analyzed.

## 36: What does sonar.host.url do?

The sonar.host.url property sets the address of the SonarQube server. The scanner sends the analysis results to this address. For a local Docker install, the value is usually http://localhost:9000. For SonarQube Cloud, the scanner uses a different address that is shown in the project setup page.

## 37: What does sonar.token do?

The sonar.token property holds the token that authenticates the scanner with the server. A token is created in your user account on SonarQube. The user must have permission to run analysis on the project. Do not write the token into a file that is saved in git, and prefer the SONAR_TOKEN environment variable instead.

## 38: How do you run a basic scan with the SonarScanner CLI?

Open a terminal in the project root, make sure the sonar-project.properties file is there, and run the sonar-scanner command. The scanner uploads the results to the server when it finishes. Open the server URL and find your project to see the results. The command below works on macOS, Linux, and Windows terminals that have the scanner installed.

```bash
export SONAR_TOKEN=your-token-here
sonar-scanner
```

## 39: How do you pass scanner settings on the command line?

You can pass any scanner property with the -D flag. Values on the command line override the values in sonar-project.properties. This is useful when you want to change one setting without editing the file. Each property is written as a -D flag followed by the key and value.

```bash
sonar-scanner \
  -Dsonar.projectKey=my-web-app \
  -Dsonar.sources=src \
  -Dsonar.host.url=http://localhost:9000
```

## 40: What is the SonarScanner for npm?

The SonarScanner for npm is a package that lets you run a scan from a Node.js project. You install it as a dev dependency and call it from a script. It is handy in JavaScript and TypeScript projects because the scan runs in the same tool chain as the build. It needs the same server URL and token as the command line scanner.

```bash
npm install --save-dev sonarqube-scanner
```

## 41: How do you run the SonarScanner for npm in JavaScript?

You create a small script that calls the scanner with the server URL, the token, and the project options. Read the token from an environment variable so it is not stored in the code. Run the script with Node.js after the tests have finished. The example below keeps the settings in one place.

```js
const scanner = require("sonarqube-scanner").default;

scanner(
  {
    serverUrl: process.env.SONAR_HOST_URL || "http://localhost:9000",
    token: process.env.SONAR_TOKEN,
    options: {
      "sonar.projectKey": "my-web-app",
      "sonar.sources": "src",
    },
  },
  () => process.exit(0),
);
```

## 42: What are the Maven and Gradle scanners?

SonarScanner for Maven and SonarScanner for Gradle are plugins that run analysis as part of a Java build. You add the plugin to your build file, and then run the build tool with the Sonar task. They read the build settings, so you do not need a separate properties file for the basic setup. They are the usual choice for Java projects.

## 43: What is the SonarScanner for .NET?

SonarScanner for .NET is the tool that analyzes C# and Visual Basic projects. It wraps the build, so you start the analysis, build the solution, and then end the analysis. It is installed as a .NET global tool. It uses the same server URL and token as the other scanners.

## 44: What does the web dashboard show?

The project dashboard shows a summary of the latest analysis. It includes the quality gate status, the ratings for reliability, security, and maintainability, and the metrics such as coverage and duplications. You can switch between new code and overall code at the top of the page. Each number links to the issues or hotspots behind it.

## 45: Where do you see the list of issues?

You open the Issues page from the top menu or from a link on the project dashboard. The page lists every issue with its file, line, severity, and rule. You can filter the list to show only the issues in new code or only the issues of one type. Clicking an issue opens its code and an explanation of the problem.

## 46: What does it mean to accept an issue?

Accepting an issue means you agree that the problem exists but you choose not to fix it right now. The issue is marked as accepted and no longer counts as an open problem. This is useful when a fix is not worth the effort or when the code must stay as it is. The decision is stored in the server with the user who made it.

## 47: What is a false positive?

A false positive is an issue that SonarQube reported by mistake, because the code is actually correct. You mark an issue as a false positive in the issue details. The issue is then closed and will not show up again in the same place. Marking false positives keeps the results useful for the team.

## 48: How do you mark an issue as fixed?

SonarQube does not need you to mark an issue as fixed. Once you change the code and run a new analysis, the issue disappears from the list. If the issue is still there, the change did not fix the root problem. You can check the history of the issue to see when it was first found.

## 49: What is the default admin account in SonarQube?

The default admin account has the login admin and the password admin. SonarQube asks you to change this password the first time you sign in. Always change it before you share the server or expose it to a network. Create personal accounts for the rest of the team and avoid using the admin account for daily work.

## 50: How do you start SonarQube with Docker?

You can run the Community Build image with a single Docker command. The server listens on port 9000 inside the container, and the command maps it to port 9000 on your machine. It can take a minute or two to start. Once it is up, open http://localhost:9000 in your browser and sign in with admin and admin.

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

# Moderate Questions (51-100)

## 51: How do you run a SonarQube scan in GitHub Actions against a self-hosted SonarQube Server?

Add the official scan action to your workflow, after a checkout with full history. Store the analysis token as a repository secret named SONAR_TOKEN and the server URL as a variable named SONAR_HOST_URL. The action reads both from the environment, so you do not need a sonar-project.properties file for the URL or token.

```yaml
name: Build
on:
  push:
    branches: [main]
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  sonar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: SonarSource/sonarqube-scan-action@v8
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ vars.SONAR_HOST_URL }}
```

## 52: How do you run a SonarQube scan in GitHub Actions against SonarQube Cloud?

The workflow looks almost the same as the self-hosted setup. The main difference is that you only need the SONAR_TOKEN secret, because SonarQube Cloud has a fixed host. Keep fetch-depth at 0 so blame and new code data are correct.

```yaml
- uses: actions/checkout@v6
  with:
    fetch-depth: 0
- uses: SonarSource/sonarqube-scan-action@v8
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

Organization and project keys come from the Cloud setup, either through the GitHub integration or a sonar-project.properties file with sonar.organization and sonar.projectKey.

## 53: How do you fail a GitHub Actions job when the quality gate fails?

You have two options. The first is to set the scanner parameter sonar.qualitygate.wait to true, which makes the scan step poll the server and fail if the gate is red. The second is to add the separate quality gate action after the scan, which checks the result of the last analysis. The separate action is the cleaner choice when you want a clear extra step, and the wait flag is simpler when you want one step only.

```yaml
- uses: SonarSource/sonarqube-scan-action@v8
  with:
    args: -Dsonar.qualitygate.wait=true
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    SONAR_HOST_URL: ${{ vars.SONAR_HOST_URL }}
```

Waiting makes the job slower, so keep the timeout in mind (see the question on sonar.qualitygate.timeout).

## 54: How do you run a SonarQube analysis in GitLab CI?

The simplest way is to run the official scanner CLI Docker image in a job and pass the token and host URL as CI/CD variables. Set GIT_DEPTH to 0 so the scanner sees the full history. Mark SONAR_TOKEN as masked and protected in the GitLab settings.

```yaml
sonarqube:
  image:
    name: sonarsource/sonar-scanner-cli:latest
    entrypoint: [""]
  variables:
    GIT_DEPTH: "0"
  script:
    - sonar-scanner -Dsonar.qualitygate.wait=true
```

The job reads SONAR_HOST_URL and SONAR_TOKEN from the environment. Pull request and merge request decoration needs the DevOps platform integration set up in SonarQube as well.

## 55: How do you run a SonarQube analysis in a Jenkins pipeline?

Install the SonarQube Scanner plugin in Jenkins and add your server under Manage Jenkins, with a name such as SonarQube. Then wrap the scanner call in withSonarQubeEnv, which injects the URL and token. Follow it with waitForQualityGate, which pauses the pipeline until SonarQube reports the gate result.

```js
pipeline {
  agent any
  stages {
    stage('Analyze') {
      steps {
        withSonarQubeEnv('SonarQube') {
          sh 'sonar-scanner'
        }
      }
    }
    stage('Quality Gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
      }
    }
  }
}
```

The Jenkinsfile is Groovy, but the scanner is driven from the command line, so the properties file in your repo is still what sets the project key and sources.

## 56: How do you set up SonarQube analysis in an Azure DevOps pipeline?

Create a SonarQube service connection in Azure DevOps with the server URL and a token. The SonarQube tasks come from the SonarQube extension in the Visual Studio Marketplace. In the pipeline, a prepare task sets up the scanner, an analyze task runs it, and a publish task waits for the quality gate result.

```yaml
steps:
  - task: SonarQubePrepare@7
    inputs:
      SonarQube: "my-sonarqube-connection"
      scannerMode: "CLI"
      configMode: "manual"
      cliProjectKey: "my-project"
  - script: npm ci && npm test
  - task: SonarQubeAnalyze@7
  - task: SonarQubePublish@7
    inputs:
      pollingTimeoutSec: "300"
```

Check the marketplace for the current major version of these tasks, since the numbers change between releases.

## 57: How do you turn on pull request decoration, and which edition does it need?

Pull request decoration posts the analysis result and quality gate status onto the PR in your Git host. It needs SonarQube Server Developer Edition or higher, and SonarQube Cloud paid plans. You also need a DevOps platform integration, such as GitHub App or Azure DevOps, configured in the SonarQube admin area. After that, run the analysis in the PR pipeline so SonarQube can detect the pull request, and it will decorate the PR on each push.

Community Build does not provide PR decoration, so a Community Build install will only show results in the web UI.

## 58: How do you analyze a branch in SonarQube, and why does Community Build not support it?

Branch analysis lets you keep separate results for feature branches and release branches of the same project. You pass the branch name to the scanner, and SonarQube stores each branch under the same project key. Community Build only analyzes the main branch, so this feature is locked behind Developer Edition and above.

```bash
sonar-scanner \
  -Dsonar.projectKey=my-project \
  -Dsonar.branch.name=feature/login
```

Some teams try to get the same effect with a different project key per branch. That works for analysis, but you lose the branch view and PR decoration.

## 59: How do you pass pull request details to the scanner when CI does not detect them?

Most CI integrations detect the pull request for you. When detection fails, you can pass the details yourself with the scanner parameters sonar.pullrequest.key, sonar.pullrequest.branch and sonar.pullrequest.base. The key is the PR number, the branch is the source branch, and the base is the target branch. Use these only when auto-detection does not work, since wrong values will attach results to the wrong PR.

```bash
sonar-scanner \
  -Dsonar.projectKey=my-project \
  -Dsonar.pullrequest.key=42 \
  -Dsonar.pullrequest.branch=feature/login \
  -Dsonar.pullrequest.base=main
```

## 60: How do you make the scanner wait for the quality gate with sonar.qualitygate.wait?

Set sonar.qualitygate.wait to true, either in sonar-project.properties or on the command line. The scanner then polls the server until the analysis is processed and the gate is computed. If the gate fails, the scanner exits with an error, which fails the CI step. The default is false, so the scanner exits as soon as it uploads the report.

```properties
sonar.projectKey=my-project
sonar.qualitygate.wait=true
```

Use this when you want one step to both analyze and gate. If you want to run other steps between the two, use a separate gate check instead.

## 61: How do you change how long the scanner waits for the quality gate?

The scanner waits for up to 300 seconds by default before it gives up on the report. Change this with sonar.qualitygate.timeout, which takes a value in seconds. Raise it when the server is busy and reports take longer to process. Keep it short enough that a stuck server does not hold your pipeline for an hour.

```bash
sonar-scanner \
  -Dsonar.qualitygate.wait=true \
  -Dsonar.qualitygate.timeout=600
```

## 62: How do you import JavaScript test coverage from Jest into SonarQube?

Generate an LCOV report during the test run, then point SonarQube at it with sonar.javascript.lcov.reportPaths. Jest writes LCOV by default into the coverage folder, so the file is usually coverage/lcov.info. Run the tests before the scanner, because the scanner only reads the file and does not produce it.

```bash
npx jest --coverage
sonar-scanner -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
```

Paths can be relative to the project root. If the coverage is zero, check that the file names in the LCOV report match the source paths in the repo.

## 63: How do you import TypeScript coverage from Vitest into SonarQube?

Vitest does not always write LCOV by default, so add lcov to the coverage reporters in the config. Then use the same property as for JavaScript. SonarQube reads one property for both languages, so you do not need a separate TypeScript setting. The deprecated sonar.typescript.lcov.reportPaths property should not be used in new setups.

```js
// vitest.config.js
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    coverage: {
      reporter: ["text", "lcov"],
      reportsDirectory: "./coverage",
    },
  },
});
```

```bash
npx vitest run --coverage
sonar-scanner -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
```

## 64: How do you handle coverage in a monorepo with several packages?

Each package usually writes its own lcov.info, so you need one report path per package. Pass a comma-separated list to sonar.javascript.lcov.reportPaths. Paths in the report must match the paths of the files in the scan, so run the coverage tool from the repo root when you can. If the packages are separate SonarQube projects, give each one its own project key and its own report path.

```properties
sonar.javascript.lcov.reportPaths=packages/api/coverage/lcov.info,packages/web/coverage/lcov.info
```

## 65: How do you tell SonarQube which files are tests with sonar.tests?

The sonar.tests property takes the folders or files that hold your test code. Without it, SonarQube assumes there is no test code, and your tests count as production code. Test files are not checked for production issues and do not count toward coverage. Use plain folder paths here, because wildcards are not supported for this key.

```properties
sonar.sources=src
sonar.tests=test,src/__tests__
```

## 66: How do you narrow the test files with sonar.test.inclusions and sonar.test.exclusions?

These two properties act as filters on the set chosen by sonar.tests. Use sonar.test.inclusions to keep only matching test files, and sonar.test.exclusions to remove matching files from the test set. Both take wildcard patterns, and they only reduce the set, they never add files to it. Note that the key is singular: test, not tests.

```properties
sonar.tests=src
sonar.test.inclusions=**/*.test.ts,**/*.spec.ts
sonar.test.exclusions=**/fixtures/**
```

## 67: How do you exclude files from the analysis with sonar.exclusions?

Use sonar.exclusions for files you do not want SonarQube to analyze at all. Typical candidates are generated code, vendor code, and build output. The value is a comma-separated list of wildcard patterns that match paths relative to the project base directory.

```properties
sonar.exclusions=**/node_modules/**,**/dist/**,**/*.generated.ts
```

If you only need the files out of the coverage numbers, use sonar.coverage.exclusions instead. Excluded files then still get the usual issue checks.

## 68: How do you exclude files from coverage only, without skipping the analysis?

Set sonar.coverage.exclusions. Those files still get rule checks, but their lines are left out of the coverage calculation. This is useful for code like config files, entry points or thin wrappers that you cannot unit test in a sensible way.

```properties
sonar.coverage.exclusions=src/main.ts,src/config/**,src/**/*.d.ts
```

Check that the pattern matches the file paths in the scan, because a mismatch fails silently and the coverage number does not change.

## 69: How do you skip duplication checks for some files?

Duplication is measured by the copy and paste detector, and you control it with sonar.cpd.exclusions. Files listed there are skipped for duplicated blocks, but they are still analyzed for other rules. This is a good fit for generated clients, large data files, or test fixtures that repeat the same shape on purpose.

```properties
sonar.cpd.exclusions=src/generated/**,test/fixtures/**
```

## 70: How do you limit the scan to a few folders with sonar.inclusions?

Set sonar.inclusions when you want to analyze a smaller set of files than the default. The value is a list of wildcard patterns, and only matching files are analyzed. Use this when only part of a repo belongs to one SonarQube project, such as a single service in a larger monorepo.

```properties
sonar.sources=services/billing
sonar.inclusions=services/billing/**/*.ts
```

Keep sonar.sources and sonar.inclusions consistent, otherwise you can end up with an empty scan.

## 71: How do you copy the built-in Sonar way profile and activate extra rules?

You cannot edit the built-in profile, so start by copying it. Open Quality Profiles, find the built-in profile for your language, and choose Copy. Give the copy a new name, then open it and activate the extra rules you want. Use the filter to search by tag or severity so you can add the right set.

After you finish, set the copy as the default for the language if all projects should use it. Otherwise assign it to just one project, as described in the next question.

## 72: How do you assign a custom quality profile to one project and not change the default?

Open the project, go to Project Settings, then Quality Profiles, and pick your profile for the language. This only affects that one project, so other projects keep the default. Use this for a legacy codebase that needs a looser set, while new projects use the stricter default.

Profile changes apply on the next analysis, so run a scan after you change the setting to see the new issues.

## 73: How do you add a quality gate condition for coverage on new code?

Open Quality Gates, copy or create a gate, and add a condition on the metric Coverage on New Code. Choose "is less than" and set the threshold, such as 80 percent. This keeps the coverage rule focused on code written since the new code period began, so old untested code does not block every PR.

Attach the gate to the project under Project Settings, or make it the default gate for all projects.

## 74: How do you add a quality gate condition on security hotspots?

Create a condition on the metric Security Hotspots Reviewed, which is the share of hotspots marked with a final status. Set it to a value such as 100 percent on new code so every new hotspot has to be looked at before merge. The other common hotspot metric is the count of hotspots to review, which you can use as an alternative.

This works well with the review workflow in the security hotspot question, because a gate cannot pass while hotspots sit in To Review.

## 75: What new code period options can you choose, and how do you pick one?

The new code period decides which code counts as new for quality gates and PR checks. The common options are a number of days, a previous version, and a specific analysis. Set it under Administration, then New Code, for the global default, or under the project's own New Code page to override it.

Pick days for a rolling window if the team ships continuously. Pick previous version when releases are tagged and you want "what changed since the last release". Pick a specific analysis when you need to freeze a baseline for a planned change.

## 76: How do you set the new code period to a previous version?

Send the version string when you analyze, then choose the previous version option on the project's New Code page. The scanner passes the version with sonar.projectVersion, and SonarQube compares each analysis against the last one that had a different version.

```bash
sonar-scanner \
  -Dsonar.projectKey=my-project \
  -Dsonar.projectVersion=2.4.0
```

Bump the version when you release, otherwise the new code window keeps moving with each analysis and you lose the release baseline.

## 77: How do you set a specific analysis as the new code baseline?

Open the project's New Code page and choose the specific analysis option. Pick the analysis you want from the list, which is usually a release build. From then on, anything that changed after that analysis counts as new code. Use this when you plan a large refactor and want to track progress against a fixed point.

Changing the baseline changes the new code numbers right away, so tell your team before you switch.

## 78: How do you create a project analysis token, and why use it instead of a user token?

Open the project, go to Project Settings, then Analysis Method, or use the token page under My Account. Generate a project analysis token and copy it once, since it cannot be shown again. The project token only works for analysis of that one project, so if it leaks, the damage is limited.

A user token can analyze any project the user can access, which is far more than a CI job needs. Use project tokens for pipelines and keep personal tokens for local work.

## 79: Which permissions does a CI token need to run an analysis?

A project analysis token already has the rights it needs to analyze its project. A user token needs the Execute Analysis permission for the project, and it fails with a 403 error when this is missing. Give the least rights possible, and avoid admin users for CI.

Check the token's scope first if a pipeline fails with an authorization error, since a wrong token usually causes the error and not the scanner.

## 80: How do you rotate or revoke a SonarQube token?

Create the new token first, then update the secret in your CI system, such as a GitHub repository secret or a GitLab variable. Run one analysis to confirm it works. After that, revoke the old token under My Account or the project's analysis token list.

Doing it in this order avoids a window where the pipeline has no valid token. Keep a short note of when each token was created so rotation stays on schedule.

## 81: How do you connect SonarQube for IDE to a server with connected mode?

Install SonarQube for IDE in your editor, then open its settings and add a connection to your SonarQube Server or SonarQube Cloud. Use a user token generated for that purpose, and bind the open project to the matching project key. Connected mode shows the same issues and the quality profile of the server in your editor, so local results match what CI reports.

Do not share tokens across developers, because each developer's token then sees the server with that person's rights.

## 82: How do you set up a monorepo with several projects in one SonarQube instance?

Give each package its own project key, and run one analysis per package with its own base directory. Use sonar.projectBaseDir and sonar.sources to keep each analysis inside its folder. Analyses are separate, so the quality gate and coverage numbers stay separate too.

```bash
sonar-scanner -Dsonar.projectKey=api -Dsonar.projectBaseDir=packages/api -Dsonar.sources=src
sonar-scanner -Dsonar.projectKey=web -Dsonar.projectBaseDir=packages/web -Dsonar.sources=src
```

Avoid trying to model the whole monorepo as one project if teams own different parts, since the gate then blocks everyone for one team's problem.

## 83: How do you check that TypeScript files are actually analyzed?

Turn on verbose logging with sonar.verbose=true and look for the file count in the scanner output. If a folder is missing, check that its files are in sonar.sources and not in sonar.exclusions. Missing tsconfig files can also cause the analyzer to skip code, so confirm that the paths in your tsconfig cover the sources.

Then look at the project's file list in the web UI. A short list for a large project is a sign that a pattern is too broad.

## 84: How do you import ESLint results into SonarQube?

Run ESLint with the JSON formatter and save the output to a file, then point sonar.eslint.reportPaths at that file. SonarQube shows the ESLint findings as external issues next to its own results, so teams using both tools keep one dashboard.

```bash
npx eslint -f json -o eslint-report.json src
sonar-scanner -Dsonar.eslint.reportPaths=eslint-report.json
```

Duplicates are possible when SonarJS already covers the same rule, so turn off the overlapping ESLint rules to avoid double counting.

## 85: How do you import issues from other tools with the generic external issues format?

Use sonar.externalIssuesReportPaths for reports in the generic external issue JSON format. Each issue has a file, a line, a rule ID, a message and a severity. This is how you bring in results from tools like Semgrep, Trivy or a custom linter when there is no native SonarQube importer.

```properties
sonar.externalIssuesReportPaths=reports/custom-linter.json
```

Check the format in the current SonarQube docs before writing the converter, because older examples use field names that have changed.

## 86: How do you review a security hotspot and set its status?

Open Security Hotspots, select a hotspot, and read the explanation and the code around it. Decide if the code is safe, needs a fix, or is a real risk you accept. Set the status to Safe, Fixed or Acknowledged, and add a comment that explains the choice, since the comment is what an auditor will read later.

Hotspots are not bugs, so do not close them as false positives by default. Use the review status that matches your decision, and add a comment for each change.

## 87: How do you send SonarQube results to another service with a webhook?

Open Administration, then Webhooks for all projects, or Project Settings for one project, and add a URL. SonarQube sends a JSON POST to that URL after each analysis finishes, including the quality gate status and project key. Your receiver should return a 2xx status quickly and process the payload in the background.

```js
import express from "express";

const app = express();
app.use(express.json());

app.post("/sonar-webhook", (req, res) => {
  const status = req.body?.qualityGate?.status;
  console.log(`${req.body?.project?.key}: ${status}`);
  res.sendStatus(200);
});

app.listen(3000);
```

Keep the receiver free of long work, since SonarQube may retry or show the webhook as failed if the response is slow.

## 88: How do you add a SonarQube quality gate badge to a README?

Open the project, go to Project Information, and copy the badge markdown for the metric you want. You can also build the image URL yourself with the project_badges API. The quality gate badge uses the alert_status metric, and the server needs to be reachable from the viewer's browser.

```text
https://sonarqube.example.com/api/project_badges/measure?project=my-project&metric=alert_status
```

Public badges only work for public projects, so a private project shows a placeholder for outside visitors.

## 89: How do you decide between project settings and global settings?

Global settings hold defaults that every project inherits, such as the default quality gate, the default quality profile, and the default new code period. Project settings override these for one project, such as a different gate or a team-specific profile. Make a change global when it should apply to most projects, and make it local only when one project has a clear reason to differ.

Too many local overrides make the setup hard to reason about, so keep a short list of the ones that exist and why.

## 90: How do you mark an issue as a false positive without losing that decision?

Open the issue and choose Mark as False Positive, or Accept (Won't Fix) when the issue is real but you choose not to change it. Add a comment so the reason stays with the issue. SonarQube keeps the status across later analyses as long as the issue is still detected in the same place.

Do not use a false positive as a shortcut for a real problem, since the status hides it from your quality gate and reports.

## 91: How do you use NOSONAR comments, and when should you avoid them?

A NOSONAR comment on a line tells SonarQube to skip issues on that line. It is handy for a rare case where the rule is wrong and the fix is worse than the warning. Keep the comment short and always explain why in the same line or the line above.

```js
const id = legacyParse(input); // NOSONAR this input is validated upstream
```

Do not use it as the default answer to noisy results. Prefer the issue status in the web UI, because a comment hides the issue without any audit trail.

## 92: How do you debug a failed scan?

Start with the scanner log. Run it with verbose output by adding -Dsonar.verbose=true, or run the scanner with the -X flag for debug output. Look for the first error, not the last one, since later errors are often a result of the first one.

```bash
sonar-scanner -X -Dsonar.projectKey=my-project
```

The most common causes are a wrong host URL, a token without the Execute Analysis permission, a missing project key in the server, and a shallow clone that breaks blame data. Check each one before you change the code.

## 93: How do you choose between SonarQube Cloud and a self-hosted SonarQube Server?

SonarQube Cloud is a hosted service with less setup, automatic upgrades and a simple pricing model based on lines of code. A self-hosted SonarQube Server is the better choice when code cannot leave your network, when you need custom admin control, or when your team already runs other internal tools next to it. The Server option also needs your team to handle backups, upgrades and capacity.

Compare both on the features you need, such as branch analysis and PR decoration in the plan you would buy, before you decide. Plan costs change, so check the pricing page at purchase time.

## 94: How do you upgrade a self-hosted SonarQube Server safely?

Start with a full backup of the database and the data folder, then read the upgrade notes for every version between your current one and the target. SonarQube only supports upgrades along the documented path, so you may need to step through an intermediate version. Test the upgrade on a copy of the environment first if you can.

After the upgrade, check that analyses still run and that the quality gates and profiles look the same. Keep the old backup until you are sure the new version works.

## 95: How do you set up PostgreSQL as the SonarQube database?

Create an empty database and a user with full rights on it, then pass the connection details as environment variables. SonarQube creates its tables on first start. Use a PostgreSQL version listed in the compatibility matrix for your SonarQube release, since older or newer versions can be rejected at startup.

```bash
SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar
SONAR_JDBC_USERNAME=sonar
SONAR_JDBC_PASSWORD=change-me
```

Keep the password in a secret store rather than a file in the repo.

## 96: How do you run SonarQube with Docker Compose?

Use the official SonarQube image and a PostgreSQL service in the same compose file. Add the volumes for the data, logs and extensions folders so the state survives restarts. On Linux hosts, set vm.max_map_count to at least 524288 on the host, because the embedded search engine will not start without it.

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: change-me
      POSTGRES_DB: sonar
    volumes:
      - pgdata:/var/lib/postgresql/data

  sonarqube:
    image: sonarqube:community
    depends_on:
      - db
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: change-me
    ports:
      - "9000:9000"
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_logs:/opt/sonarqube/logs
      - sonarqube_extensions:/opt/sonarqube/extensions

volumes:
  pgdata:
  sonarqube_data:
  sonarqube_logs:
  sonarqube_extensions:
```

Check the PostgreSQL tag against the compatibility matrix before you copy the example, because supported versions change.

## 97: How do you read the quality gate status from Node.js with the Web API?

Call the project_status endpoint with the project key and a token. The response has a projectStatus object with a status field, which is OK or ERROR. Send the token as a Bearer token in the Authorization header. Node 18 and later include fetch, so you do not need an extra package.

```js
const host = process.env.SONAR_HOST_URL;
const token = process.env.SONAR_TOKEN;
const projectKey = "my-project";

const url = new URL("/api/qualitygates/project_status", host);
url.searchParams.set("projectKey", projectKey);

const res = await fetch(url, {
  headers: { Authorization: `Bearer ${token}` },
});

if (!res.ok) {
  throw new Error(`SonarQube API returned ${res.status}`);
}

const { projectStatus } = await res.json();
console.log(projectStatus.status);
if (projectStatus.status !== "OK") process.exitCode = 1;
```

Pass branch or pull request parameters to the same endpoint if you need the gate for one of those.

## 98: How do you fetch project measures with curl?

Use the measures component endpoint with the component key and a comma-separated list of metric keys. Send the token with the -u option, using the token as the username and an empty password. This works for the Web API on both the Server and Cloud.

```bash
curl -s -u "$SONAR_TOKEN:" \
  "$SONAR_HOST_URL/api/measures/component?component=my-project&metricKeys=coverage,bugs,vulnerabilities"
```

The response is JSON with a component object that lists each metric and its value. Store the output in a file if you want to compare numbers across runs.

## 99: How do you fix an out-of-memory error in the scanner during CI?

Raise the Java heap size for the scanner with the SONAR_SCANNER_OPTS environment variable. The default is often enough for small repos, but large JavaScript projects with big generated bundles can run out of memory. Set the value to fit the runner, leaving room for the rest of the job.

```bash
export SONAR_SCANNER_OPTS="-Xmx2048m"
sonar-scanner -Dsonar.projectKey=my-project
```

Before raising the heap, exclude generated folders such as dist and build, since scanning them costs memory and gives little value.

## 100: How do you handle a scanner that cannot find Java in CI?

The SonarScanner CLI runs on Java, so the runner needs a supported Java runtime. Check the scanner release notes for the required version, since some recent CLI builds ship with their own runtime and others need you to install one. Install the Java version the scanner asks for, and confirm it with java -version before the scan step.

```bash
java -version
sonar-scanner -Dsonar.projectKey=my-project
```

If the error mentions an unsupported version, the fix is usually to pin the scanner version or install a newer Java, not to change the SonarQube project settings.

# Advanced Questions (101-150)

## 101: What are the main components of a SonarQube Server installation, and what does each one do?

SonarQube Server runs as a few cooperating Java processes. The Web process serves the user interface and accepts requests from scanners, and it writes to the database and to Elasticsearch. The Compute Engine (CE) process picks up analysis reports from the queue and saves the results to the database. The Elasticsearch index is a searchable copy of the data, and the main database holds the real results and configuration. A supervising Sonar process starts these processes and monitors their availability.

## 102: What happens between running the scanner and seeing results in the UI?

The scanner runs locally or in CI, collects the source, and produces a set of report files. It uploads them to the server, which stores the report and creates a background task in the Compute Engine queue. The CE worker reads the report, builds the issues, measures, and coverage data, and writes them to the database. The Web process then updates the search index, so the project page and the quality gate show the new analysis. Until the CE task finishes, the UI still shows the previous analysis.

## 103: How can a CI job wait until the Compute Engine has finished processing an analysis?

The scanner returns before the server has finished, so a pipeline that reads results right away can see stale data. The usual approach is to read the task ID from the scanner's report-task file, then poll the Compute Engine task endpoint until the status is no longer pending or in progress. The scanner writes `.scannerwork/report-task.txt` with a `ceTaskId` value.

```javascript
// wait-for-ce.js
const fs = require("node:fs");

const serverUrl = process.env.SONAR_HOST_URL;
const token = process.env.SONAR_TOKEN;

const reportTask = fs.readFileSync(".scannerwork/report-task.txt", "utf8");
const taskId = reportTask.match(/^ceTaskId=(.+)$/m)[1].trim();

async function waitForTask(id, timeoutMs = 10 * 60 * 1000) {
  const started = Date.now();
  while (Date.now() - started < timeoutMs) {
    const res = await fetch(`${serverUrl}/api/ce/task?id=${id}`, {
      headers: { Authorization: `Bearer ${token}` },
    });
    const { task } = await res.json();
    if (task.status === "SUCCESS") return task;
    if (task.status === "FAILED" || task.status === "CANCELED") {
      throw new Error(`CE task ${id} ended with ${task.status}`);
    }
    await new Promise((r) => setTimeout(r, 5000));
  }
  throw new Error(`CE task ${id} timed out`);
}

waitForTask(taskId).then((t) => console.log("analysis ready:", t.analysisId));
```

## 104: How do you diagnose and tune a growing Compute Engine queue?

A queue that keeps growing means reports arrive faster than the CE workers can process them. First check the queue length and the age of pending tasks with the Web API, and see whether the CE process is busy on large projects or stuck on a single task. In commercial editions you can raise the number of parallel workers in Administration > Projects > Background Tasks, but more workers need more CPU and memory on the CE host, and they compete for the database. Often the better fix is to reduce the size of what gets analyzed, for example by excluding generated code and analyzing only the projects that changed.

## 105: Why can Elasticsearch be rebuilt, and what does that mean for backups?

Elasticsearch holds an index built from the database, not the source of truth. If the index is lost or corrupted, the Web process rebuilds it from the database during startup, which can take a long time on a large instance. So a backup strategy must protect the database and the data directory, and the search data is a performance concern rather than a data-loss concern. Plan for the rebuild time when you estimate downtime after a restore.

## 106: How is a Data Center Edition cluster laid out, and why are there two kinds of node?

A Data Center Edition cluster separates application nodes from search nodes. Application nodes run the Web and Compute Engine processes, and they serve users and process analysis reports. Search nodes form an Elasticsearch cluster and hold the index, and they are configured with the node type in `sonar.properties`. The current documented minimum is two application nodes and three search nodes behind a load balancer, with an external database that all nodes share.

## 107: What does Hazelcast do in a Data Center Edition cluster?

Hazelcast is the in-memory data grid that ships with SonarQube and lets the application nodes communicate with each other. It shares state such as user sessions and cached data across the application nodes, so a user can be served by any node. Hazelcast traffic runs between application nodes, which is why those nodes must be able to reach each other on the cluster ports. Search nodes use their own Elasticsearch discovery, so Hazelcast is not part of the search tier.

## 108: In what order should a Data Center Edition cluster be started and stopped?

Start the search nodes first so the Elasticsearch cluster is ready, then start the application nodes, and only then point the load balancer at the application nodes. Stopping goes in the reverse order: take the application nodes out of the load balancer, stop them, and then stop the search nodes. Starting application nodes before the search tier is ready leads to errors and failed index operations. Document this order in a runbook, because it is easy to get wrong during maintenance.

## 109: How should you size search nodes compared with application nodes?

Search nodes do the index work and serve search queries, so they need more resources than application nodes in most setups. The documentation points to more CPU and RAM for search nodes and recommends SSDs, since disk speed affects indexing and query time a lot. Search nodes can't be scaled by adding replicas the way application nodes can, so capacity planning for the search tier should happen before go-live. Measure index size and query latency first, then size the search nodes with headroom for growth.

## 110: How do you split JVM memory between the SonarQube processes?

Each main process has its own JVM, so memory is set per process rather than for the whole server. The Web, Compute Engine, and Search processes each take their own JVM options in `sonar.properties`, using properties such as `sonar.web.javaOpts`, `sonar.ce.javaOpts`, and `sonar.search.javaOpts`. The Compute Engine usually needs the most heap on large projects, since it builds in-memory models of the analyzed code. Set heap sizes with a fixed minimum and maximum, leave room for the operating system and the database, and check the logs for out-of-memory errors before raising limits.

## 111: Why does Elasticsearch need a higher vm.max_map_count, and how do you verify the host settings?

Elasticsearch memory-maps many index files, and the Linux default for `vm.max_map_count` is too low for it to start. SonarQube's Linux prerequisites require `vm.max_map_count` of at least 524288 and `fs.file-max` of at least 131072. The SonarQube user also needs to open at least 131072 file descriptors and 8192 threads. Check the values with the commands below, and persist the sysctl settings in a file under `/etc/sysctl.d/` so they survive a reboot.

```bash
sysctl vm.max_map_count fs.file-max
ulimit -n
ulimit -u
```

## 112: How do you run SonarQube in Docker with a read-only root filesystem?

A read-only root filesystem is a good hardening step, but SonarQube still needs a writable `/tmp`. You can keep the root filesystem read-only and mount a tmpfs at `/tmp`, which keeps the temporary data in memory and off the disk. The data, logs, and extensions directories must be on writable volumes, so mount those separately. Test the container after each image upgrade, because new versions can write to new paths.

## 113: What should you check when running SonarQube against an external PostgreSQL database?

The database is the main shared dependency, so check its connection settings, pool size, and resource limits first. The `sonar.jdbc.url`, `sonar.jdbc.username`, and `sonar.jdbc.password` properties point the server at the database, and `sonar.jdbc.maxActive` sets the connection pool size per process. Each Web and Compute Engine process uses its own pool, so the total connection count is larger than it looks. Keep the database close to the application nodes on the network, and watch for slow queries during large analyses.

## 114: What does a sound backup strategy for SonarQube look like?

A backup needs the database and the data directory taken at a consistent point, which usually means stopping the server or the cluster for the copy. Dump the external database with the database's own tool, such as `pg_dump`, and copy the SonarQube data directory and the extensions and configuration files. Elasticsearch data does not need to be backed up because it can be rebuilt, but a restore then includes the rebuild time. Test a restore on a separate host on a schedule, because a backup that has never been restored is not proven.

## 115: How should you plan an upgrade of SonarQube Server?

Plan upgrades along a supported path and never skip versions unless the documentation says it is allowed. On first start, the new version runs database migrations, which can take a long time on a large instance and can't be undone by simply starting the old version. Take a full backup, rehearse the upgrade on a copy of production, and check the plugins and the scanners you rely on for compatibility. Schedule the upgrade in a window where no analysis is running, and check the queue is empty before you start.

## 116: What is the LTA release, and how long does an LTA receive patches?

An LTA (Long-Term Active) release is a version that Sonar supports for a longer patch window than regular releases. The 2026.5 LTA was announced in late September 2026, and it is the first LTA to bring Sonar's agentic capabilities to SonarQube Server. Based on the current lifecycle rules, an LTA gets patches for 12 months from its release date, and up to 18 months for Enterprise and Data Center customers with Enterprise Support. Pick an LTA for production so you move only once or twice a year, and check the lifecycle page before you plan the next upgrade.

## 117: How does MQR mode differ from Standard Experience mode?

Standard Experience groups rules into bugs, vulnerabilities, and code smells, and each rule has a single type and a single severity. MQR mode replaces those types with three software qualities, Maintainability, Reliability, and Security, and each rule can affect several of them with a separate severity for each. The severity scale also changes to Blocker, High, Medium, Low, and Info. Only an instance administrator can switch the mode, under the general settings.

## 118: What changes when an existing instance switches from Standard Experience to MQR mode?

Switching modes changes how issues are classified, rated, and counted, so the numbers move even though the code did not change. Issue counts can go up because one rule may now be reported across several qualities. Quality profiles, quality gate conditions, and dashboards that use old metric names need a review, since some conditions may stop matching. Generic issue imports also need the latest report format, because older formats default to a single medium maintainability issue.

## 119: How does taint analysis find a data flow vulnerability?

Taint analysis tracks untrusted data from a source, such as an HTTP request parameter, through the code to a sink, such as a database query or a command execution. A sanitizer on the path, such as an escaping function, stops the flow from being reported. The analyzer builds a model of how values move through variables, function calls, and object properties, then reports a path when a source reaches a sink without a sanitizer. The result is shown as a data flow with each step, which makes the issue easier to review.

```javascript
const express = require("express");
const { exec } = require("node:child_process");

const app = express();

app.get("/ping", (req, res) => {
  const host = req.query.host; // source: untrusted input
  exec(`ping -c 1 ${host}`, (err, out) => {
    // sink: shell command
    res.send(out);
  });
});
```

## 120: Why does taint analysis miss some real vulnerabilities?

Taint analysis is a static model, so it can't follow every runtime path. Code that is loaded dynamically, values passed through reflection or serialized data, and framework behavior that is not modeled can break the chain from source to sink. Large call graphs also force the analyzer to limit how deep it follows calls, which creates false negatives. Treat a clean taint result as one signal, and add tests or a runtime check for code paths that matter most.

## 121: How is cognitive complexity calculated?

Cognitive complexity counts how hard code is to read by adding points for each break in linear flow. Each `if`, `else if`, `else`, loop, `switch`, `catch`, and ternary adds one point, and nested structures add an extra point for each level of nesting. Sequences of logical operators such as `&&` and `||` add a point for each change of operator, and recursion adds a point. Structures that are not read as a break in flow, such as a plain function call, add nothing.

```javascript
function classify(order) {
  // 0
  if (order.total > 0) {
    // +1 (if)
    if (order.isPaid) {
      // +2 (if, nested at level 1)
      return "paid";
    } else if (order.isRefunded) {
      // +1 (else if)
      return "refunded";
    }
  }
  return order.isDraft && order.items.length === 0 ? "empty" : "other";
  // ternary +2 (level 0 plus one for && sequence)
}
```

## 122: How does cognitive complexity differ from cyclomatic complexity?

Cyclomatic complexity counts the number of independent paths through a function, so it rises with every branch but treats all branches alike. Cognitive complexity focuses on how hard the code is to understand, so it punishes nesting and rewards flat structures that read top to bottom. Two functions can have the same cyclomatic score and very different cognitive scores. Use cognitive complexity to decide what to refactor for readability, and cyclomatic complexity when you need to estimate the number of test cases.

## 123: How does SonarQube detect duplicated code?

Duplication detection works on tokens rather than raw text, so renamed variables and changed spacing still match. The analyzer converts each file into a sequence of tokens, then looks for runs of tokens that repeat elsewhere in the project. A duplicated block is reported only when the match is long enough in both lines and tokens, which filters out short common patterns. The result is a list of duplicated blocks and a duplication percentage for each file and for the project.

## 124: How does SonarQube decide that an issue on a new analysis is the same issue as before?

SonarQube matches issues using a hash of the content of the first line of the issue, with whitespace removed. The strongest match is the same rule, the same line number, and the same hash. When that fails, the analyzer falls back to weaker evidence, such as the same rule and hash on a different line, or the same issue inside a block that moved within the file. Issues that match are kept with their history, and unmatched base issues are closed as fixed while unmatched new issues are counted as new.

## 125: Why does an issue sometimes show up as new after a refactor, even though nothing new was introduced?

Matching depends on the line content, so a change to the first line of the issue can break the match. Renaming a variable that appears in the flagged line, moving the code to a new file, or splitting a function can make the old issue look closed and a new one look open. This inflates the new code issue count and can fail a quality gate on code that was not really changed. Keep the refactor small and in the same file when you can, and check the issue list for the same message before you assume a regression.

## 126: How do new code periods work, and why do they matter?

A new code period defines which code counts as new for quality gate purposes. Common choices are a reference branch, a previous version, or a number of days since a fixed point. SonarQube measures new code by comparing against that baseline, so the new code issue count and the coverage on new code depend on the period you pick. Set the period once per project or per branch type, and document it, because a wrong baseline makes every quality gate result misleading.

## 127: How does the clean as you code approach work in practice?

Clean as you code means you hold new and changed code to a strict standard and let old code improve over time instead of blocking all work on a legacy codebase. The quality gate is written against new code only, so every change must pass for the lines it touches. Old issues stay visible but do not block merges. Over time the overall numbers improve without a large cleanup project, because each change leaves the files it touches in better shape.

## 128: How should you design a quality gate for a large legacy codebase?

Start with a gate that checks only new code, for example new code coverage, new duplication, and no new issues of high severity. Set the thresholds to what the team already meets on recent work, so the gate blocks regressions and does not block every pull request on day one. Avoid conditions on overall totals at first, because they fail on code nobody is touching. Tighten the gate in steps once the team trusts the results, and review it each quarter.

## 129: A quality gate is blocking a hotfix. What should you do?

First look at the failing condition, because a hotfix often fails only on new code it touched, such as a missing test or a new issue in a changed file. Fix the cause if it is small, such as adding a test for the changed path, since that is usually faster than a debate about the gate. If the gate itself is wrong for this kind of change, change it through the normal review process rather than turning it off during an incident. Record the decision and open a follow-up to fix the underlying issue after the hotfix ships.

## 130: How can teams game SonarQube metrics, and how do you prevent it?

Teams can game metrics by adding `NOSONAR` comments, excluding files from coverage, disabling rules in the quality profile, or writing tests that execute code without asserting anything. These changes pass the gate but hide real risk, and they are hard to spot in a single pull request. Track changes to exclusions, quality profiles, and `NOSONAR` usage as review items, and sample the tests that raise coverage. Reward the outcome, such as fewer escaped defects, rather than the metric alone.

## 131: How do you roll out SonarQube to more than 100 repositories?

Automate the rollout instead of configuring each repository by hand. Use one CI template that runs the scanner, waits for the analysis, and checks the quality gate, and create projects through the Web API from a script that reads an inventory of repositories. Start with a small pilot group, fix the problems it finds, and then roll out in waves with a clear owner per team. Keep the quality profiles and gates shared across projects so that a rule change applies everywhere at once.

## 132: How do permission templates help governance across many projects?

A permission template bundles the groups and permissions that a new project should get, so every project starts with the same access rules. When a project is created from a template, the groups receive the right roles without manual steps. Use templates for the default structure, such as developers getting browse and code-viewing rights, and keep administrator rights out of them. Review the templates when team structures change, since existing projects do not update when you change a template.

## 133: What are portfolios, and when should you use them?

Portfolios group several projects together to show an aggregated view of quality, such as a combined rating or a list of the riskiest projects. They are useful for managers who need to see a product area or a business unit at a glance without opening every project. Portfolios are a feature of the commercial editions, and they report on projects rather than changing how each project is analyzed. Define them around how the business reports on work, not around repository layout.

## 134: How do you automate SonarQube checks with the Web API from Node.js?

Use the Web API to list projects, read quality gate status, and collect issues for a report. Paginate with the `p` and `ps` parameters, because the server returns only a page of results per call. The example below lists all projects and reports the quality gate status for each one, using the Node.js `fetch` function available in current versions.

```javascript
const BASE = new URL(process.env.SONAR_HOST_URL);
const TOKEN = process.env.SONAR_TOKEN;

async function api(path, params = {}) {
  const url = new URL(path, BASE);
  Object.entries(params).forEach(([k, v]) => url.searchParams.set(k, v));
  const res = await fetch(url, {
    headers: { Authorization: `Bearer ${TOKEN}` },
  });
  if (!res.ok) throw new Error(`${res.status} ${url.pathname}`);
  return res.json();
}

async function allProjects() {
  const out = [];
  for (let p = 1; ; p++) {
    const { components, paging } = await api("/api/projects/search", {
      p,
      ps: 100,
    });
    out.push(...components);
    if (p * paging.pageSize >= paging.total) return out;
  }
}

(async () => {
  for (const project of await allProjects()) {
    const { projectStatus } = await api("/api/qualitygates/project_status", {
      projectKey: project.key,
    });
    console.log(project.key, projectStatus.status);
  }
})();
```

Note that `new URL(path, BASE)` drops any path prefix on the host URL, so use the root URL of the server or join the paths yourself if the server runs under a sub-path.

## 135: What kinds of tokens does SonarQube use, and how should scripts authenticate?

SonarQube supports user tokens, which act as the user who created them, and project analysis tokens, which can only run analyses for one project. Scripts and CI jobs should use tokens rather than a username and password, and the bearer scheme is the recommended way to send them. Create a dedicated service user for automation, give it only the permissions it needs, and rotate its tokens on a schedule. Store tokens in the CI secret store and never log them.

```bash
curl -s -H "Authorization: Bearer $SONAR_TOKEN" \
  "$SONAR_HOST_URL/api/system/status"
```

## 136: How do SAML or LDAP integrations affect group membership and access?

Both integrations let users sign in with an existing identity provider, but group membership is what drives permissions in SonarQube. Groups from the identity provider must be mapped to SonarQube groups, and permission templates and project roles then apply through those groups. Test deprovisioning explicitly, because a user removed from the directory may keep access until the next sync or sign-in. Keep at least one local administrator account for recovery when the identity provider is down.

## 137: How do you put SonarQube behind an HTTPS reverse proxy correctly?

Terminate TLS at a reverse proxy or load balancer and forward plain HTTP to the server on the internal network. Set the server base URL to the public HTTPS address, since SonarQube uses it to build links, emails, and pull request decoration links. Forward the original host and protocol headers so the server generates the right URLs, and set the server to require authentication for all pages if the instance is internal. Restrict access to the admin port and the Elasticsearch ports to the internal network only.

## 138: How does secrets detection differ from the regular security rules?

Regular security rules look for insecure code patterns, while secrets detection looks for values that look like credentials, such as API keys, tokens, and private keys. The check runs in CI/CD and also in the IDE through SonarQube for IDE, so developers can see the issue before they commit. Secrets detection depends on patterns, so it produces false positives on random-looking strings and misses secrets in formats it does not know. Organizations can add custom patterns for internal credential formats, and any leaked secret should be rotated, not only removed from the code.

## 139: What does Advanced Security add to SonarQube Server, and which edition is it in?

Advanced Security is a paid add-on built on the core security analysis, and it adds software composition analysis (SCA) for third-party dependencies. SCA reports known vulnerable dependencies, license compliance problems, and SBOM data, and it also flags malicious packages. It is offered in the Enterprise and Data Center editions, and the features and their entitlements can change, so check the current pricing and feature pages before you plan a rollout. Treat the SCA results as a list to review, since a vulnerable package may not be reachable from the code that runs.

## 140: What is AI CodeFix, and what should you know before enabling it?

AI CodeFix uses a large language model to suggest a fix for an issue found during analysis, and developers can apply the suggestion on their next pull request. It is available only in the Enterprise and Data Center editions, and an instance administrator must turn it on. Code sent for a fix goes to an LLM, and the documentation says service agreements prevent Sonar's models from training on that code. Organizations that need the model to stay in their own cloud can point the service at their own Azure OpenAI deployment.

## 141: What is AI Code Assurance, and how does it use the quality gate?

AI Code Assurance is a set of tools for labeling projects that contain AI-generated code and applying a gate to them. It includes a recommended quality gate named Sonar way for AI Code, which can be used without enabling AI CodeFix. Automatic detection of AI-generated code is deprecated and will be removed in a future release, so teams should label projects manually. Check the docs for the current behavior before you build a policy around it.

## 142: How do you write a custom rule for Java in SonarQube?

Custom Java rules are written as Java checks that run inside the Java analyzer plugin, using the SonarQube plugin API for the rule metadata. Each rule has a class with a rule annotation that holds its key and description, and a visitor that reports an issue on a syntax node. The rule is then added to a custom plugin, deployed to the server, and enabled in a quality profile. Keep a unit test for every rule, and check the plugin version against the server version before each upgrade, because plugin API changes can break builds.

## 143: Why are custom JavaScript rules written in Java no longer possible, and what should you use instead?

Custom rules for JavaScript that were written in Java were deprecated with the move to the ESLint-based analyzer, and the feature is gone now. The recommended path is to write the rule in ESLint, run it in CI, and import the results into SonarQube as an external issue report. Point the server at the ESLint JSON report with the `sonar.eslint.reportPaths` property, and the issues appear with their own rule keys. Sonar has said it plans to add ESLint-based custom rule support, but it has not given a date.

```bash
npx eslint . -f json -o eslint-report.json
sonar-scanner -Dsonar.eslint.reportPaths=eslint-report.json
```

## 144: How does pull request analysis work internally?

A pull request analysis runs on the pull request branch and compares its results with the target branch, using the reference branch as the baseline for new code. The scanner sends the report with the pull request key, and the server stores the issues against that pull request rather than a long-lived branch. The server then decorates the pull request in the platform, such as GitHub, GitLab, or Azure DevOps, with a status and inline comments. Pull request decoration needs an edition that supports it, and it depends on the platform integration being configured correctly.

## 145: How do you keep analysis fast in a large monorepo?

Scan only the parts of the repository that changed or that a team owns, instead of the full tree on every commit. Use exclusions for generated files, build output, and vendored dependencies, and set the source paths explicitly so the scanner does not walk the whole repository. Run full analysis on the main branch on a schedule and pull request analysis on changed projects. Track the analysis time over several weeks, so a slow change shows up before it becomes a problem.

## 146: Does SonarQube support incremental analysis, and how does caching help?

SonarQube does not offer full file-level incremental analysis, so the scanner sends a report that covers the files in scope for each run. The server then computes the new code and the issue changes from that report and the previous analysis. To go faster, narrow the scope, skip analysis on unchanged projects in CI, and keep the scanner work directory cached between runs where it helps. Measure where the time goes first, since the bottleneck is often the source collection or the server queue, not the scanner.

## 147: A scan takes 40 minutes. How do you find the bottleneck?

Split the time into three parts: the scanner work on the CI agent, the upload, and the wait in the Compute Engine queue. The scanner log shows the time for each analysis phase, and the Compute Engine task shows how long it waited and how long it ran. A slow scanner phase usually means too many files, large generated code, or a slow JavaScript analysis on bundled output. A long queue wait points to too few CE workers or a single very large report, and a long CE run points to the server's resources or the database.

## 148: Coverage dropped after moving from Jest to Vitest. What would you check?

Start by checking the coverage report that the scanner reads, because the Vitest coverage output path or format often differs from Jest. SonarQube reads LCOV reports through the `sonar.javascript.lcov.reportPaths` property, so make sure Vitest writes an LCOV report to that path. Check that the test run includes all the files, since a coverage configuration that only includes the files imported by tests will show lower coverage. Compare the LCOV file before and after the migration to find the files that lost coverage, and confirm the exclusions did not change.

## 149: How does SonarQube compare with CodeQL, Semgrep, and ESLint?

ESLint is a linter that runs in the editor and CI and is strong for code style and custom JavaScript rules, but it does not track history or give a project dashboard. CodeQL and Semgrep are security analyzers that find vulnerability patterns, and CodeQL has deep data flow queries that you write in its own query language. SonarQube combines rules across many languages with a dashboard, quality gates, and new code tracking, and it adds a security layer with taint analysis and, in the commercial editions, dependency analysis. Many teams run ESLint for developer feedback, CodeQL or Semgrep for focused security checks, and SonarQube as the shared record.

## 150: What are the main limits of static analysis, and how should you account for false negatives?

Static analysis reasons about code without running it, so it misses behavior that depends on runtime input, configuration, or external systems. It also reports false positives, and a rule that is noisy for one codebase may be useful for another. A clean report does not mean the code is secure, because false negatives are common in dynamic languages and with framework-specific code. Combine the scanner with tests, code review, dependency checks, and runtime monitoring, and measure a sample of real defects to see what the scanner missed.
