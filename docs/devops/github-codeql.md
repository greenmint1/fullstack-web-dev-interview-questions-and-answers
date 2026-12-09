# GitHub CodeQL Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 GitHub CodeQL interview questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target the CodeQL CLI 2.2x, github/codeql-action v4 and the current CodeQL standard libraries, as of late 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is CodeQL?](#1-what-is-codeql)
- [2: What is semantic code analysis?](#2-what-is-semantic-code-analysis)
- [3: What does "code as data" mean in CodeQL?](#3-what-does-code-as-data-mean-in-codeql)
- [4: What is a CodeQL database?](#4-what-is-a-codeql-database)
- [5: What is the QL language?](#5-what-is-the-ql-language)
- [6: What is a CodeQL query?](#6-what-is-a-codeql-query)
- [7: What does the select clause do in a CodeQL query?](#7-what-does-the-select-clause-do-in-a-codeql-query)
- [8: What is a query pack?](#8-what-is-a-query-pack)
- [9: What is the CodeQL CLI used for?](#9-what-is-the-codeql-cli-used-for)
- [10: How do you create a CodeQL database with the CLI?](#10-how-do-you-create-a-codeql-database-with-the-cli)
- [11: How do you run queries against a database with the CLI?](#11-how-do-you-run-queries-against-a-database-with-the-cli)
- [12: What output formats can codeql database analyze produce?](#12-what-output-formats-can-codeql-database-analyze-produce)
- [13: What is SARIF?](#13-what-is-sarif)
- [14: What is code scanning on GitHub?](#14-what-is-code-scanning-on-github)
- [15: Where do you find CodeQL alerts on GitHub?](#15-where-do-you-find-codeql-alerts-on-github)
- [16: What is a code scanning alert?](#16-what-is-a-code-scanning-alert)
- [17: What is default setup for code scanning?](#17-what-is-default-setup-for-code-scanning)
- [18: What is advanced setup for code scanning?](#18-what-is-advanced-setup-for-code-scanning)
- [19: What does a basic CodeQL workflow file look like?](#19-what-does-a-basic-codeql-workflow-file-look-like)
- [20: What do the init, autobuild and analyze actions do?](#20-what-do-the-init-autobuild-and-analyze-actions-do)
- [21: Which languages does CodeQL support?](#21-which-languages-does-codeql-support)
- [22: Is CodeQL free for public repositories?](#22-is-codeql-free-for-public-repositories)
- [23: Do private repositories need a paid license for CodeQL?](#23-do-private-repositories-need-a-paid-license-for-codeql)
- [24: What is the difference between GitHub Code Security and GitHub Advanced Security?](#24-what-is-the-difference-between-github-code-security-and-github-advanced-security)
- [25: What are CodeQL query suites?](#25-what-are-codeql-query-suites)
- [26: What is the default query suite?](#26-what-is-the-default-query-suite)
- [27: What is the security-extended query suite?](#27-what-is-the-security-extended-query-suite)
- [28: What is the security-and-quality query suite?](#28-what-is-the-security-and-quality-query-suite)
- [29: What is a CWE and how are CodeQL queries tagged with it?](#29-what-is-a-cwe-and-how-are-codeql-queries-tagged-with-it)
- [30: What do the severity levels mean in CodeQL alerts?](#30-what-do-the-severity-levels-mean-in-codeql-alerts)
- [31: What is security-severity in a CodeQL result?](#31-what-is-security-severity-in-a-codeql-result)
- [32: How do you dismiss a code scanning alert?](#32-how-do-you-dismiss-a-code-scanning-alert)
- [33: What is Copilot Autofix for code scanning?](#33-what-is-copilot-autofix-for-code-scanning)
- [34: Who makes the final decision on an Autofix suggestion?](#34-who-makes-the-final-decision-on-an-autofix-suggestion)
- [35: What is the CodeQL extension for VS Code used for?](#35-what-is-the-codeql-extension-for-vs-code-used-for)
- [36: What is a source in CodeQL?](#36-what-is-a-source-in-codeql)
- [37: What is a sink in CodeQL?](#37-what-is-a-sink-in-codeql)
- [38: How is CodeQL different from ESLint?](#38-how-is-codeql-different-from-eslint)
- [39: What does it mean that CodeQL extracts interpreted languages?](#39-what-does-it-mean-that-codeql-extracts-interpreted-languages)
- [40: Why do compiled languages need a build for CodeQL?](#40-why-do-compiled-languages-need-a-build-for-codeql)
- [41: Why does a JavaScript project not need a build step for CodeQL?](#41-why-does-a-javascript-project-not-need-a-build-step-for-codeql)
- [42: What kinds of facts does CodeQL extract from code?](#42-what-kinds-of-facts-does-codeql-extract-from-code)
- [43: What is taint tracking in simple terms?](#43-what-is-taint-tracking-in-simple-terms)
- [44: What is a false positive in CodeQL?](#44-what-is-a-false-positive-in-codeql)
- [45: What is a false negative and why can it happen?](#45-what-is-a-false-negative-and-why-can-it-happen)
- [46: What does the codeql pack download command do?](#46-what-does-the-codeql-pack-download-command-do)
- [47: What does the on section of a CodeQL workflow control?](#47-what-does-the-on-section-of-a-codeql-workflow-control)
- [48: Why do many CodeQL workflows use a weekly schedule?](#48-why-do-many-codeql-workflows-use-a-weekly-schedule)
- [49: Which permissions does a CodeQL workflow need?](#49-which-permissions-does-a-codeql-workflow-need)
- [50: What does the matrix strategy do in a CodeQL workflow?](#50-what-does-the-matrix-strategy-do-in-a-codeql-workflow)

### Moderate Questions (51-100)

- [51: How do you write an advanced CodeQL workflow with a matrix of languages?](#51-how-do-you-write-an-advanced-codeql-workflow-with-a-matrix-of-languages)
- [52: How do you pick between build-mode none, autobuild and manual?](#52-how-do-you-pick-between-build-mode-none-autobuild-and-manual)
- [53: How do you point the init action at a shared config file?](#53-how-do-you-point-the-init-action-at-a-shared-config-file)
- [54: How do you exclude folders from CodeQL scanning?](#54-how-do-you-exclude-folders-from-codeql-scanning)
- [55: How do you limit CodeQL to specific folders with the paths key?](#55-how-do-you-limit-codeql-to-specific-folders-with-the-paths-key)
- [56: How do you enable the security-extended or security-and-quality query suites?](#56-how-do-you-enable-the-security-extended-or-security-and-quality-query-suites)
- [57: How do you add a custom query pack to the scan?](#57-how-do-you-add-a-custom-query-pack-to-the-scan)
- [58: How do you use query-filters to hide low-value results?](#58-how-do-you-use-query-filters-to-hide-low-value-results)
- [59: How do you run only your custom queries and turn off the default ones?](#59-how-do-you-run-only-your-custom-queries-and-turn-off-the-default-ones)
- [60: How do you schedule CodeQL scans on a fixed cron?](#60-how-do-you-schedule-codeql-scans-on-a-fixed-cron)
- [61: How do you skip CodeQL on pull requests that do not touch code?](#61-how-do-you-skip-codeql-on-pull-requests-that-do-not-touch-code)
- [62: What permissions does a CodeQL workflow need?](#62-what-permissions-does-a-codeql-workflow-need)
- [63: How do you run CodeQL on self-hosted runners?](#63-how-do-you-run-codeql-on-self-hosted-runners)
- [64: What is the category input and why does it matter?](#64-what-is-the-category-input-and-why-does-it-matter)
- [65: How do you set up CodeQL for a monorepo?](#65-how-do-you-set-up-codeql-for-a-monorepo)
- [66: How do you run the CodeQL CLI locally on a Node.js project?](#66-how-do-you-run-the-codeql-cli-locally-on-a-nodejs-project)
- [67: How do you analyze a local database with a query suite and export SARIF?](#67-how-do-you-analyze-a-local-database-with-a-query-suite-and-export-sarif)
- [68: How do you upload SARIF from a third-party tool?](#68-how-do-you-upload-sarif-from-a-third-party-tool)
- [69: How do you upload results from the CLI to GitHub?](#69-how-do-you-upload-results-from-the-cli-to-github)
- [70: How do you block merges when CodeQL finds new alerts?](#70-how-do-you-block-merges-when-codeql-finds-new-alerts)
- [71: How do you triage code scanning alerts?](#71-how-do-you-triage-code-scanning-alerts)
- [72: How do you dismiss an alert and record why?](#72-how-do-you-dismiss-an-alert-and-record-why)
- [73: How do you list open CodeQL alerts with the gh CLI?](#73-how-do-you-list-open-codeql-alerts-with-the-gh-cli)
- [74: How do you handle false positives without dismissing every alert?](#74-how-do-you-handle-false-positives-without-dismissing-every-alert)
- [75: How do you write a simple QL query with from, where and select?](#75-how-do-you-write-a-simple-ql-query-with-from-where-and-select)
- [76: How do you write a data flow query that connects a source to a sink?](#76-how-do-you-write-a-data-flow-query-that-connects-a-source-to-a-sink)
- [77: What do @kind and @id mean in query metadata?](#77-what-do-kind-and-id-mean-in-query-metadata)
- [78: How do @problem.severity and @security-severity change alerts?](#78-how-do-problemseverity-and-security-severity-change-alerts)
- [79: How do @tags work in a query?](#79-how-do-tags-work-in-a-query)
- [80: How do you use the VS Code CodeQL extension?](#80-how-do-you-use-the-vs-code-codeql-extension)
- [81: How do you create a database in VS Code and run a query against it?](#81-how-do-you-create-a-database-in-vs-code-and-run-a-query-against-it)
- [82: What are the basics of variant analysis?](#82-what-are-the-basics-of-variant-analysis)
- [83: How do you test a custom query with codeql test run?](#83-how-do-you-test-a-custom-query-with-codeql-test-run)
- [84: How do you write a qlpack.yml file for a custom query pack?](#84-how-do-you-write-a-qlpackyml-file-for-a-custom-query-pack)
- [85: How do you publish a custom query pack?](#85-how-do-you-publish-a-custom-query-pack)
- [86: How do you install pack dependencies in CI?](#86-how-do-you-install-pack-dependencies-in-ci)
- [87: How do you use a private registry for query packs?](#87-how-do-you-use-a-private-registry-for-query-packs)
- [88: How do you debug a failed autobuild?](#88-how-do-you-debug-a-failed-autobuild)
- [89: How do you debug a manual build that fails inside CodeQL?](#89-how-do-you-debug-a-manual-build-that-fails-inside-codeql)
- [90: How do you check what CodeQL actually analyzed?](#90-how-do-you-check-what-codeql-actually-analyzed)
- [91: How do you make CodeQL faster?](#91-how-do-you-make-codeql-faster)
- [92: How do you set a timeout for the CodeQL job?](#92-how-do-you-set-a-timeout-for-the-codeql-job)
- [93: How do you turn on Copilot Autofix for CodeQL alerts?](#93-how-do-you-turn-on-copilot-autofix-for-codeql-alerts)
- [94: How do you review a Copilot Autofix suggestion before you accept it?](#94-how-do-you-review-a-copilot-autofix-suggestion-before-you-accept-it)
- [95: What are the remote and local threat models in CodeQL?](#95-what-are-the-remote-and-local-threat-models-in-codeql)
- [96: How do you turn on CodeQL for many repositories at the organization level?](#96-how-do-you-turn-on-codeql-for-many-repositories-at-the-organization-level)
- [97: When do you use CodeQL instead of Dependabot or secret scanning?](#97-when-do-you-use-codeql-instead-of-dependabot-or-secret-scanning)
- [98: How do you move from default setup to an advanced workflow?](#98-how-do-you-move-from-default-setup-to-an-advanced-workflow)
- [99: How do you upgrade the CodeQL Action from v3 to v4?](#99-how-do-you-upgrade-the-codeql-action-from-v3-to-v4)
- [100: How do you run CodeQL on pull requests from forks?](#100-how-do-you-run-codeql-on-pull-requests-from-forks)

### Advanced Questions (101-150)

- [101: How does CodeQL extraction turn source code into a database?](#101-how-does-codeql-extraction-turn-source-code-into-a-database)
- [102: What are TRAP files and why does the extractor produce them?](#102-what-are-trap-files-and-why-does-the-extractor-produce-them)
- [103: What role does the dbscheme play in a CodeQL database?](#103-what-role-does-the-dbscheme-play-in-a-codeql-database)
- [104: How do build modes affect extraction for compiled languages?](#104-how-do-build-modes-affect-extraction-for-compiled-languages)
- [105: Why is build-mode none less accurate for Java and C/C++?](#105-why-is-build-mode-none-less-accurate-for-java-and-cc)
- [106: What is the difference between local and global data flow in CodeQL?](#106-what-is-the-difference-between-local-and-global-data-flow-in-codeql)
- [107: How do DataFlow and TaintTracking differ in the edges they follow?](#107-how-do-dataflow-and-tainttracking-differ-in-the-edges-they-follow)
- [108: What is the DataFlow::ConfigSig module and what does it require?](#108-what-is-the-dataflowconfigsig-module-and-what-does-it-require)
- [109: How do you instantiate TaintTracking::Global, and what is the legacy Configuration class?](#109-how-do-you-instantiate-tainttrackingglobal-and-what-is-the-legacy-configuration-class)
- [110: How does the PathGraph and flowPath pattern produce path alerts?](#110-how-does-the-pathgraph-and-flowpath-pattern-produce-path-alerts)
- [111: How do you write an Express req.query to child_process.exec taint query?](#111-how-do-you-write-an-express-reqquery-to-child_processexec-taint-query)
- [112: How would you adapt that path query to find SQL injection in an Express app?](#112-how-would-you-adapt-that-path-query-to-find-sql-injection-in-an-express-app)
- [113: How do barriers differ from sanitizers in the modern API?](#113-how-do-barriers-differ-from-sanitizers-in-the-modern-api)
- [114: How do barrier guards work, and when should you use them?](#114-how-do-barrier-guards-work-and-when-should-you-use-them)
- [115: What are additional flow steps, and when should you add one?](#115-what-are-additional-flow-steps-and-when-should-you-add-one)
- [116: What is flow state, and when is it useful?](#116-what-is-flow-state-and-when-is-it-useful)
- [117: How do models as data work, and what are the three main predicates?](#117-how-do-models-as-data-work-and-what-are-the-three-main-predicates)
- [118: What does a data extension YAML file look like for a custom sink?](#118-what-does-a-data-extension-yaml-file-look-like-for-a-custom-sink)
- [119: How do you use a summaryModel, and how is it different from a sink?](#119-how-do-you-use-a-summarymodel-and-how-is-it-different-from-a-sink)
- [120: How does recursion work in QL, and what is a fixpoint?](#120-how-does-recursion-work-in-ql-and-what-is-a-fixpoint)
- [121: Why does QL reject negation through recursion?](#121-why-does-ql-reject-negation-through-recursion)
- [122: How do exists and forall differ, and why does forall often need an implication?](#122-how-do-exists-and-forall-differ-and-why-does-forall-often-need-an-implication)
- [123: How do aggregates like count, min, and rank behave when the set is empty?](#123-how-do-aggregates-like-count-min-and-rank-behave-when-the-set-is-empty)
- [124: What do pragmas such as pragma[inline] and pragma[nomagic] do?](#124-what-do-pragmas-such-as-pragmainline-and-pragmanomagic-do)
- [125: How does join order affect query speed, and how do you avoid cartesian products?](#125-how-does-join-order-affect-query-speed-and-how-do-you-avoid-cartesian-products)
- [126: How do you use the evaluator log to find a slow predicate?](#126-how-do-you-use-the-evaluator-log-to-find-a-slow-predicate)
- [127: How do classes in QL act as sets, and what is a characteristic predicate?](#127-how-do-classes-in-ql-act-as-sets-and-what-is-a-characteristic-predicate)
- [128: What are the limits of points-to analysis in dynamic JavaScript?](#128-what-are-the-limits-of-points-to-analysis-in-dynamic-javascript)
- [129: How do API graphs help track library calls in JavaScript?](#129-how-do-api-graphs-help-track-library-calls-in-javascript)
- [130: How does call graph construction work in JavaScript, and when does it fail?](#130-how-does-call-graph-construction-work-in-javascript-and-when-does-it-fail)
- [131: Why do frameworks create false negatives, and how do you find them?](#131-why-do-frameworks-create-false-negatives-and-how-do-you-find-them)
- [132: How do you tune precision against recall for a query?](#132-how-do-you-tune-precision-against-recall-for-a-query)
- [133: How do you test a query with codeql test run and expected files?](#133-how-do-you-test-a-query-with-codeql-test-run-and-expected-files)
- [134: How do you suppress a false positive without hiding real problems?](#134-how-do-you-suppress-a-false-positive-without-hiding-real-problems)
- [135: How do you build a custom query pack for an organization?](#135-how-do-you-build-a-custom-query-pack-for-an-organization)
- [136: How do you publish and consume a CodeQL pack through GHCR?](#136-how-do-you-publish-and-consume-a-codeql-pack-through-ghcr)
- [137: How do you run a new variant analysis across many repositories with MRVA?](#137-how-do-you-run-a-new-variant-analysis-across-many-repositories-with-mrva)
- [138: What security risks does pull_request_target introduce in a CodeQL workflow?](#138-what-security-risks-does-pull_request_target-introduce-in-a-codeql-workflow)
- [139: What permissions should the CodeQL workflow have?](#139-what-permissions-should-the-codeql-workflow-have)
- [140: How do you scan GitHub Actions workflows with the actions language?](#140-how-do-you-scan-github-actions-workflows-with-the-actions-language)
- [141: How do SARIF partialFingerprints help track alerts across commits?](#141-how-do-sarif-partialfingerprints-help-track-alerts-across-commits)
- [142: How does alert tracking differ from a simple SARIF diff?](#142-how-does-alert-tracking-differ-from-a-simple-sarif-diff)
- [143: How does CodeQL compare to SonarQube for security work?](#143-how-does-codeql-compare-to-sonarqube-for-security-work)
- [144: How does CodeQL compare to Semgrep for finding bugs?](#144-how-does-codeql-compare-to-semgrep-for-finding-bugs)
- [145: How does incremental analysis work for CodeQL on pull requests?](#145-how-does-incremental-analysis-work-for-codeql-on-pull-requests)
- [146: What do the CodeQL licensing terms mean for private repositories?](#146-what-do-the-codeql-licensing-terms-mean-for-private-repositories)
- [147: How do you tune CodeQL CI performance on a large monorepo?](#147-how-do-you-tune-codeql-ci-performance-on-a-large-monorepo)
- [148: What do you do when a CodeQL analysis times out on a monorepo?](#148-what-do-you-do-when-a-codeql-analysis-times-out-on-a-monorepo)
- [149: The alert count jumped after a CodeQL upgrade. How do you investigate?](#149-the-alert-count-jumped-after-a-codeql-upgrade-how-do-you-investigate)
- [150: How do you block pull requests only on new high-severity alerts?](#150-how-do-you-block-pull-requests-only-on-new-high-severity-alerts)

---

# Easy Questions (1-50)

## 1: What is CodeQL?

CodeQL is a code analysis engine from GitHub that finds security bugs and some other mistakes in source code. You write or run queries against a model of your code, and each match is reported as a finding. GitHub runs it for you in code scanning, and you can also run it yourself with the CodeQL CLI or the VS Code extension. The key idea is that the queries look for patterns in the structure and data flow of the code, not just in plain text.

## 2: What is semantic code analysis?

Semantic code analysis looks at what the code means, not only how the text looks. The tool builds a model of the program with things like function calls, variables, types and how values move from one place to another. A rule can then ask questions such as "does user input reach this database call?" That is much more precise than matching a string or a regex.

## 3: What does "code as data" mean in CodeQL?

CodeQL treats your source code as a big set of data that you can query. The compiler-like front end turns each file into facts, such as "this function call has these arguments" or "this variable is assigned here." Those facts are stored in a database, and queries read the database the same way you would query a SQL table. This is why CodeQL can search for complex patterns across a whole project.

## 4: What is a CodeQL database?

A CodeQL database is a snapshot of one codebase at one point in time, stored in a special format. It holds the facts extracted from the source code, such as the syntax tree, the control flow and the data flow. You create it from a folder with the CodeQL CLI, and then you run queries against it. Each language gets its own database.

## 5: What is the QL language?

QL is the declarative query language that CodeQL uses. You describe what you want to find, and the engine works out how to find it. QL is object-oriented and logic-based, so it has classes, predicates and a few clauses like from, where and select. Most people learn it by reading the existing queries in the open source codeql repository.

## 6: What is a CodeQL query?

A CodeQL query is a small program written in QL that searches a database for a specific problem. It might look for SQL built from user input, or for a call to a dangerous function. When the query runs, each result it produces becomes one alert. Queries are stored in files with the .ql extension.

## 7: What does the select clause do in a CodeQL query?

The select clause decides what the query reports. It lists the element that is flagged and a message that explains the problem. Only the rows that the from and where clauses allow will reach the select. Here is a tiny example that finds calls to eval in JavaScript:

```ql
import javascript

from CallExpr call
where call.getCalleeName() = "eval"
select call, "Avoid calling eval with dynamic input."
```

## 8: What is a query pack?

A query pack is a package of CodeQL queries and their dependencies, published and versioned like a library. GitHub ships official packs for each language, such as codeql/javascript-queries and codeql/python-queries. You can also write your own pack with a qlpack.yml file to share custom queries across repositories. Packs are downloaded with the CodeQL CLI.

## 9: What is the CodeQL CLI used for?

The CodeQL CLI is a command line tool that lets you create databases, run queries, manage query packs and produce SARIF output. It is the same engine that GitHub uses in code scanning. Teams use it to run CodeQL on their own build servers or on code that is not hosted on GitHub. It is also the easiest way to test a new query before you add it to a project.

## 10: How do you create a CodeQL database with the CLI?

You use the codeql database create command and pass the language, the source folder and the output folder. For a JavaScript project the command looks like the one below. The CLI then extracts the code into the database folder you named.

```bash
codeql database create my-js-db --language=javascript --source-root=.
```

## 11: How do you run queries against a database with the CLI?

You use codeql database analyze with the database path and a query suite or query pack. The command runs all the queries in that suite and writes the results to a file. You can choose the output format with the --format flag. The example below uses the security suite for JavaScript and writes SARIF.

```bash
codeql database analyze my-js-db \
  codeql/javascript-queries:codeql-suites/javascript-security-extended.qls \
  --format=sarif-latest \
  --output=results.sarif
```

## 12: What output formats can codeql database analyze produce?

The analyze command can write several formats, including SARIF and CSV. SARIF is the one most tools use, because GitHub, IDEs and other scanners can all read it. CSV is handy when you want to open the results in a spreadsheet. The format is chosen with the --format flag.

## 13: What is SARIF?

SARIF stands for Static Analysis Results Interchange Format. It is a standard JSON format for reporting results from static analysis tools. A SARIF file lists each result with its rule, its location in the code, its message and its severity. GitHub accepts SARIF uploads, which is how third-party scanners and CodeQL both show alerts in the Security tab.

## 14: What is code scanning on GitHub?

Code scanning is the GitHub feature that runs static analysis on your repository and shows the results as alerts. CodeQL is the main engine behind it, and GitHub also accepts SARIF from other tools. Scans can run on pushes, pull requests and on a schedule. The results are stored with the repository so you can track them over time.

## 15: Where do you find CodeQL alerts on GitHub?

Open the repository on GitHub and click the Security tab. Then choose Code scanning from the left side menu. You will see a list of open alerts, and you can filter them by branch, tool, severity or rule. Clicking an alert shows the highlighted code and the path the data took through the program.

## 16: What is a code scanning alert?

An alert is one finding that code scanning reports for a specific line or path in the code. Each alert has a rule name, a severity, a location and a short explanation of the risk. Alerts are tracked across commits, so GitHub can tell whether a problem is new or was already there. An alert stays open until the code is fixed or someone dismisses it.

## 17: What is default setup for code scanning?

Default setup is the easiest way to turn on CodeQL for a repository. GitHub detects the languages in your code, picks a query suite and runs the scans for you, with no workflow file to write. You can turn it on in the repository settings under Code security. Default setup is a good starting point for most small projects.

## 18: What is advanced setup for code scanning?

Advanced setup means you write and maintain your own GitHub Actions workflow file that runs CodeQL. You control the triggers, the languages, the query suites, the build steps and the runner type. Teams pick advanced setup when they need custom queries, a specific build command or tighter control over what runs. It is the same engine as default setup, just configured by hand.

## 19: What does a basic CodeQL workflow file look like?

A CodeQL workflow is a normal GitHub Actions file in the .github/workflows folder. It runs the init action to create the database, then the analyze action to run the queries and upload the results. The example below is a minimal JavaScript setup.

```yaml
name: CodeQL

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  schedule:
    - cron: "0 6 * * 1"

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v4
        with:
          languages: javascript-typescript
          queries: security-extended
      - uses: github/codeql-action/analyze@v4
```

## 20: What do the init, autobuild and analyze actions do?

The init action sets up CodeQL and creates the database for the languages you list. The autobuild action tries to guess a build command and runs it, which is needed only for compiled languages. The analyze action runs the queries on the database and uploads the SARIF results to GitHub. Together they form the normal flow of a CodeQL job.

## 21: Which languages does CodeQL support?

CodeQL supports a fixed list of languages, and the list grows over time. The main ones are C and C++, C#, Go, Java and Kotlin, JavaScript and TypeScript, Python, Ruby, Swift, Rust and GitHub Actions workflows. In the codeql-action workflow you name them with identifiers such as javascript-typescript, java-kotlin, c-cpp and csharp. The current list is on the Supported languages and frameworks page in the CodeQL docs.

## 22: Is CodeQL free for public repositories?

Yes. Code scanning with CodeQL is free for public repositories on GitHub. You get the full set of default queries and can turn on default setup or advanced setup with no license. The results are visible to anyone who can see the repository, so public projects should be careful about what they publish in the alert text.

## 23: Do private repositories need a paid license for CodeQL?

Yes, code scanning in private repositories requires a GitHub license for security features. Today that is the GitHub Code Security product, which is billed per active committer. The exact pricing and plan names change, so check the GitHub pricing and billing docs before you roll it out. Organizations that already have the older GitHub Advanced Security license can use that instead.

## 24: What is the difference between GitHub Code Security and GitHub Advanced Security?

GitHub Advanced Security is the older bundle that includes code scanning, secret protection and dependency features. GitHub has since split these features into separate products, with Code Security covering code scanning and related vulnerability tools. Secret Protection covers secret scanning. Some plans still bundle them together, so the name you see depends on your plan. Ask your admin or check the billing page to see what your organization pays for.

## 25: What are CodeQL query suites?

A query suite is a named group of CodeQL queries that run together. Instead of picking each query by hand, you pick a suite, such as the default one or the security one. Suites are defined in .qls files that list the queries or the tags they include. GitHub's default setup and the codeql-action both accept suite names.

## 26: What is the default query suite?

The default suite is the group of queries that code scanning runs when you do not pick anything else. It is tuned for high precision, so it reports fewer false positives and focuses on the most reliable security checks. Most teams start with it and move to a broader suite later. The exact list of queries changes with each CodeQL release.

## 27: What is the security-extended query suite?

The security-extended suite is the default suite plus extra security queries. These extra queries have a little lower precision or a lower severity, so they can produce more alerts to review. Teams use it when they want broader coverage and are ready to triage more results. You select it in the workflow with queries: security-extended or in default setup from the settings page.

## 28: What is the security-and-quality query suite?

The security-and-quality suite adds code quality checks on top of the security-extended suite. These checks look for maintainability and reliability problems, such as dead code or confusing logic, not only vulnerabilities. It is useful for teams that want one tool to cover both areas. Because it produces more alerts, many teams keep it for pull request checks or for a separate quality workflow.

## 29: What is a CWE and how are CodeQL queries tagged with it?

CWE stands for Common Weakness Enumeration, a public list of common software weakness types maintained by MITRE. Each CodeQL security query is tagged with the CWE numbers it covers, such as CWE-79 for cross-site scripting. GitHub shows these tags on each alert, so you can see which weakness category it belongs to. You can also filter alerts by CWE in the Security tab.

## 30: What do the severity levels mean in CodeQL alerts?

Each alert has a severity such as critical, high, medium, low, warning or note. The levels show how serious the finding is, so teams can decide what to fix first. Critical and high usually mean a problem that could be exploited directly. Warnings and notes are often code quality findings or low-risk issues.

## 31: What is security-severity in a CodeQL result?

The security-severity value is a number from 0.0 to 10.0 attached to security queries. It is similar in scale to the CVSS scores used for published vulnerabilities. GitHub uses it to map an alert to a critical, high, medium or low label. It is set by the query author, so the value is an estimate of impact, not a measurement for your specific project.

## 32: How do you dismiss a code scanning alert?

You open the alert on the Security tab and choose the option to dismiss it. GitHub asks for a reason, such as false positive, won't fix or used in tests. The dismissal is recorded with the reason and the person who made it, so the team can review it later. Dismissed alerts stay in the history, and you can reopen them if the code changes.

## 33: What is Copilot Autofix for code scanning?

Copilot Autofix is a GitHub feature that suggests a code change to fix a CodeQL alert. It writes a proposed patch and a short explanation, and you can apply it from the alert page or in a pull request. It supports only some of the queries, so not every alert gets a suggestion. A developer still needs to review and test the fix before merging it.

## 34: Who makes the final decision on an Autofix suggestion?

The developer does. Autofix only proposes a change, so the person who owns the code reads the diff, runs the tests and decides whether to accept it. Treat an Autofix patch the same way you would treat a pull request from a teammate. It can be wrong, and it can fix the reported line without fixing the real issue.

## 35: What is the CodeQL extension for VS Code used for?

The CodeQL extension for Visual Studio Code lets you work with CodeQL inside your editor. You can create a database from an open project, run queries, browse results and write new queries with syntax highlighting. It is a good place to learn QL because you see the results right next to the code. It uses the CodeQL CLI in the background.

## 36: What is a source in CodeQL?

A source is a place where untrusted or interesting data enters the program. Examples include user input from an HTTP request, values read from a file or data from an environment variable. CodeQL tracks where these values go, which is how it finds risky flows. Queries usually define sources and sinks together.

## 37: What is a sink in CodeQL?

A sink is a place where data can cause harm if it is not safe. Examples include a SQL query call, a shell command call or writing HTML to a page. A query reports an alert when data from a source reaches a sink without being checked or cleaned. Here is a small JavaScript example with a source and a sink:

```js
const express = require("express");
const { exec } = require("child_process");
const app = express();

app.get("/run", (req, res) => {
  const cmd = req.query.cmd; // source: user input
  exec(cmd); // sink: runs a shell command
  res.send("done");
});
```

## 38: How is CodeQL different from ESLint?

ESLint checks code one file at a time against rules that look at the syntax and simple patterns in that file. CodeQL builds a database of the whole project and can follow values across functions and files. ESLint is great for style and common mistakes that you can spot locally, while CodeQL is built for deeper security analysis. Many teams run both, because they answer different questions.

## 39: What does it mean that CodeQL extracts interpreted languages?

Interpreted languages like JavaScript, Python and Ruby are not compiled before they run. CodeQL reads their source files directly and builds the database from the code as it is written. That is why a JavaScript database can be created without running a build. The extraction is still a parse and analysis step, just not a compile.

## 40: Why do compiled languages need a build for CodeQL?

Compiled languages like Java, C# and C++ need the compiler to see the real code that will run. Some code only exists after the build, such as generated files, and the build tells CodeQL which files and dependencies to include. CodeQL watches the build and records what the compiler saw. This is why these languages need a build command in the workflow, or the autobuild action.

## 41: Why does a JavaScript project not need a build step for CodeQL?

JavaScript and TypeScript are analyzed from the source files directly, so CodeQL does not need the project to be bundled or compiled. The extractor parses the files and records their structure and data flow. You may still need to install dependencies if your code depends on them for analysis. For most JavaScript projects, the init and analyze steps are enough.

## 42: What kinds of facts does CodeQL extract from code?

For each file, CodeQL extracts the syntax tree, the names and scopes of variables, the types where the language has them, and the call graph. It also builds control flow and data flow graphs, which show the order of execution and how values move. The queries combine these facts to answer questions about the program. All of this is stored in the database.

## 43: What is taint tracking in simple terms?

Taint tracking follows a value from a source to a sink through each step that changes or passes it along. The value is called tainted because it came from an untrusted place. If the tainted value reaches a sink without a sanitizer or check on the way, the query reports it. Many CodeQL security queries are built on this idea.

## 44: What is a false positive in CodeQL?

A false positive is an alert that is reported even though the code is actually safe. It can happen when the analysis cannot see a check that already protects the value, or when the code path is never used in practice. Teams review alerts to find these and dismiss them with a reason. Reporting feedback on false positives helps improve the queries over time.

## 45: What is a false negative and why can it happen?

A false negative is a real problem that CodeQL does not report. It can happen when the code uses a library or pattern that the queries do not model, or when the data flow is too complex to follow. CodeQL cannot find every bug, so it should be one part of a security process. Manual review and tests still matter.

## 46: What does the codeql pack download command do?

The codeql pack download command fetches query packs and their dependencies into your local cache. You need it before you run queries that come from a pack that is not already on your machine. Teams often run it in a CI job before the analyze step. It is a CLI command, not a GitHub Actions step.

## 47: What does the on section of a CodeQL workflow control?

The on section sets which events start the CodeQL job. Common choices are push and pull_request for branches like main, plus a schedule for regular scans. Push runs check the main branch after merges, and pull request runs check changes before they merge. A schedule catches new queries and new advisories even when no one has pushed code.

## 48: Why do many CodeQL workflows use a weekly schedule?

A scheduled scan runs the latest queries against the current code, even if there were no commits that day. New CodeQL releases and new queries can find problems in code that has not changed. A weekly cron run keeps the alert list fresh without flooding the team. The schedule is written as a cron expression in the workflow file.

## 49: Which permissions does a CodeQL workflow need?

The job needs security-events: write so it can upload SARIF results to the Security tab. It also needs contents: read so it can check out the code. Private repositories may need actions: read for some workflow features. Keep permissions as narrow as possible, because the job runs code from your repository.

## 50: What does the matrix strategy do in a CodeQL workflow?

A matrix runs the same job once for each value in a list, such as one run per language. In CodeQL workflows, you put the language names in the matrix so each language gets its own database and its own analysis. Each run uploads its results with a category, so the alerts stay separate. This keeps the setup simple when a repository has several languages.

# Moderate Questions (51-100)

## 51: How do you write an advanced CodeQL workflow with a matrix of languages?

Use the `init` and `analyze` sub-actions from `github/codeql-action` in a job with a matrix. Each matrix entry is one language, and the job runs once per language. Use `matrix.language` as the `languages` input and as the `category`, so each language's results stay separate.

```yaml
name: CodeQL
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: "23 3 * * 1"
permissions:
  contents: read
  security-events: write
  actions: read
jobs:
  analyze:
    name: Analyze (${{ matrix.language }})
    runs-on: ubuntu-latest
    timeout-minutes: 60
    strategy:
      fail-fast: false
      matrix:
        include:
          - language: javascript-typescript
            build-mode: none
          - language: python
            build-mode: none
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v4
        with:
          languages: ${{ matrix.language }}
          build-mode: ${{ matrix.build-mode }}
      - uses: github/codeql-action/analyze@v4
        with:
          category: "/language:${{ matrix.language }}"
```

Set `fail-fast: false` so one failing language does not cancel the others. Keep the `actions: read` permission if the repository is private, because the action reads workflow run data.

## 52: How do you pick between build-mode none, autobuild and manual?

Use `none` for interpreted languages like JavaScript, TypeScript and Python, because CodeQL reads the source directly and does not need a build. Use `autobuild` when the project has a standard build that CodeQL can guess, for example a simple Maven or Gradle project. Use `manual` when the build is custom, has several steps, or autobuild keeps failing, and put your own build command between the `init` and `analyze` steps.

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: java-kotlin
    build-mode: manual
- name: Build
  run: ./gradlew classes --no-daemon
- uses: github/codeql-action/analyze@v4
```

Only one language can be used per job when you set a build mode. Put each compiled language in its own matrix entry.

## 53: How do you point the init action at a shared config file?

Store the file in your repository, for example at `.github/codeql/codeql-config.yml`, and pass its path with the `config-file` input of the `init` action. The same config is then used by every job that uses that step. If you prefer to write the settings inline in the workflow, the `config` input takes the same format and wins over `config-file` when both are set.

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: javascript-typescript
    build-mode: none
    config-file: ./.github/codeql/codeql-config.yml
```

Keeping the config in one file makes it easy to review changes to scanning rules in a pull request.

## 54: How do you exclude folders from CodeQL scanning?

Add a `paths-ignore` list to the config file. Each entry is a path or glob, relative to the repository root. This is useful for vendored code, generated bundles and test fixtures that create noise in alerts.

```yaml
name: team-codeql-config
paths-ignore:
  - "**/node_modules/**"
  - "dist/**"
  - "vendor/**"
  - "**/*.test.js"
```

Excluding paths only affects what CodeQL extracts and reports for interpreted languages. Do not exclude code that you actually ship and want checked, because the alerts for that code will disappear quietly.

## 55: How do you limit CodeQL to specific folders with the paths key?

Use the `paths` key in the config file to list the folders you want analyzed. For interpreted languages, CodeQL then only extracts files under those folders. This is useful in a monorepo where only one service is security sensitive.

```yaml
name: payments-service-config
paths:
  - services/payments
paths-ignore:
  - services/payments/test
```

Do not confuse this with the `paths` filter under `on.pull_request` in the workflow file. That filter decides whether the workflow runs at all, while the config key decides what CodeQL scans inside the run.

## 56: How do you enable the security-extended or security-and-quality query suites?

Add a `queries` list to the config file and use the `uses` key with the suite name. The `security-extended` suite adds more security queries to the default set. The `security-and-quality` suite adds code quality queries as well, and those show up in the Security tab as quality findings.

```yaml
name: extended-config
queries:
  - uses: security-extended
```

Suites are additive by default, so the default security queries still run. If you want only the suite you choose, combine this with `disable-default-queries: true`, covered later in this set.

## 57: How do you add a custom query pack to the scan?

List the pack under the `packs` key in the config file, grouped by language. Use the `scope/name@version` format, where the scope is the owner of the pack on the registry. The pack must already be published to a registry that the action can reach.

```yaml
name: custom-pack-config
packs:
  javascript-typescript:
    - my-org/custom-js-queries@1.0.0
```

If you put `+` at the start of a `queries` or `packs` entry set in the workflow input, the value is added to the config file list instead of replacing it. Without the `+`, the input replaces the config value.

## 58: How do you use query-filters to hide low-value results?

Add a `query-filters` list to the config file. Each entry is an `exclude` or `include` rule that matches queries by `id`, `kind`, `precision`, `problem.severity`, `security-severity` or `tags`. The first rule decides the default: if the first rule is an `exclude`, every query is included except the matches.

```yaml
name: filtered-config
query-filters:
  - exclude:
      problem.severity: recommendation
  - exclude:
      id: js/unused-local-variable
```

Use filters for rules your team has agreed to ignore everywhere. For one-off findings, dismiss the alert in the UI so the decision has a reason and an author attached to it.

## 59: How do you run only your custom queries and turn off the default ones?

Set `disable-default-queries: true` in the config file, then add the queries or packs you want under `queries` or `packs`. Without the default queries, the scan is faster and only reports what you chose. Be careful, because a missing query pack means the scan reports nothing, which looks like a clean result.

```yaml
name: custom-only-config
disable-default-queries: true
queries:
  - uses: ./codeql/queries
packs:
  javascript-typescript:
    - my-org/custom-js-queries@1.0.0
```

Check the Tool status page or the action logs after the first run to confirm that your queries actually ran.

## 60: How do you schedule CodeQL scans on a fixed cron?

Add a `schedule` trigger with a cron expression in UTC. A scheduled scan picks up new CodeQL query releases and newly published advisories, even when no one has pushed code. Pick an odd minute, such as `23 3 * * 1`, to avoid the busy top-of-the-hour load on GitHub.

```yaml
on:
  schedule:
    - cron: "23 3 * * 1"
```

Scheduled runs always analyze the default branch. Scheduled alerts show up in the Security tab just like push alerts, so make sure someone checks them.

## 61: How do you skip CodeQL on pull requests that do not touch code?

Add a `paths` filter under `on.pull_request` so the workflow only runs when source files change. Include the workflow file and the config file in the list, so changes to the scanning setup also trigger a run. This saves runner minutes on documentation-only pull requests.

```yaml
on:
  pull_request:
    branches: [main]
    paths:
      - "src/**"
      - "package.json"
      - ".github/codeql/**"
      - ".github/workflows/codeql.yml"
```

If the CodeQL check is a required status check, a skipped workflow never reports a result, and the pull request can stay blocked. For required checks, use a path filter in a separate job or leave the trigger unfiltered.

## 62: What permissions does a CodeQL workflow need?

The job needs `security-events: write` so it can upload SARIF results to the code scanning API. Use `contents: read` for the checkout step. Add `actions: read` when the repository is private, because the action reads information about the workflow run. Setting these at the top level of the workflow keeps the token scope small.

```yaml
permissions:
  contents: read
  security-events: write
  actions: read
```

Avoid giving write access to contents or packages in this job, because the scan does not need it. Narrow permissions are also a good default for any workflow that runs on pull requests.

## 63: How do you run CodeQL on self-hosted runners?

Set `runs-on` to your runner label, such as `[self-hosted, linux, x64]`, and the rest of the workflow stays the same. The runner needs Git, enough disk space for the CodeQL database, and network access to download the CodeQL bundle, unless you point the `tools` input at a bundle you host yourself. Run the self-hosted job on a clean or ephemeral runner when possible, because the analysis writes a database to disk.

```yaml
jobs:
  analyze:
    runs-on: [self-hosted, linux, x64]
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v4
        with:
          languages: javascript-typescript
          build-mode: none
          tools: https://internal.example.com/codeql-bundle-linux64.tar.zst
```

Check the official requirements for your runner OS and architecture before rolling this out, because supported platforms change between releases.

## 64: What is the category input and why does it matter?

The `category` input on `analyze` labels the results from that run. GitHub stores the results per category, so two analyses in the same repository do not overwrite each other. Without a category, a second analysis of a different language or a different config can replace the first one's alerts.

```yaml
- uses: github/codeql-action/analyze@v4
  with:
    category: "/language:python"
```

Use a category that describes the analysis, such as `/language:python` or `/language:javascript-typescript/backend`. Keep the names stable, because a changed category starts a new history of alerts.

## 65: How do you set up CodeQL for a monorepo?

Use one workflow with a matrix that lists each language and its source root, then point `source-root` at the folder that holds that code. The `paths` key in the config file can narrow each run to a single service, if you want separate alert histories per team. Give each matrix entry its own category so the results stay separate.

```yaml
strategy:
  matrix:
    include:
      - language: javascript-typescript
        source-root: apps/web
        category: "/web"
      - language: python
        source-root: services/api
        category: "/api"
steps:
  - uses: github/codeql-action/init@v4
    with:
      languages: ${{ matrix.language }}
      source-root: ${{ matrix.source-root }}
      build-mode: none
```

Watch for runs that take a long time, because each matrix entry extracts its whole source root.

## 66: How do you run the CodeQL CLI locally on a Node.js project?

Install the CodeQL CLI, then create a database from the project folder with `codeql database create`. For JavaScript and TypeScript, use `--build-mode=none` because the CLI reads the source directly. The database is a folder that you can analyze as many times as you want, without rebuilding it.

```bash
codeql database create codeql-db \
  --language=javascript-typescript \
  --source-root=. \
  --build-mode=none \
  --overwrite
```

Run this from the root of your Node.js project. Add the database folder to `.gitignore`, because it can be large and should not be committed.

## 67: How do you analyze a local database with a query suite and export SARIF?

Run `codeql database analyze` with the database path, a query suite, and an output file. The suite name points to a pack that is already downloaded or installed on your machine. Use the SARIF output format so the file can be uploaded or read by other tools.

```bash
codeql database analyze codeql-db \
  codeql/javascript-queries:codeql-suites/javascript-security-extended.qls \
  --format=sarifv2.1.0 \
  --output=results.sarif
```

If the suite name is not found, run `codeql pack download codeql/javascript-queries` first. Open the SARIF file in VS Code with the SARIF Viewer extension to read the results.

## 68: How do you upload SARIF from a third-party tool?

Use the `upload-sarif` sub-action in your workflow, after the other tool has written its SARIF file. Pass the file path with the `sarif_file` input. You do not need `upload-sarif` for CodeQL itself, because `analyze` already uploads its results.

```yaml
- name: Run Semgrep
  run: semgrep scan --sarif --output semgrep.sarif
- uses: github/codeql-action/upload-sarif@v4
  with:
    sarif_file: semgrep.sarif
    category: semgrep
```

Give each tool its own category so its alerts do not mix with CodeQL alerts. Keep the `security-events: write` permission on this job.

## 69: How do you upload results from the CLI to GitHub?

Use `codeql github upload-results` after you create a SARIF file locally or in another CI system. Pass the repository, the ref, the commit SHA and the SARIF file. The command needs a token with `security-events` write access in the `GITHUB_TOKEN` environment variable.

```bash
export GITHUB_TOKEN="$(gh auth token)"
codeql github upload-results \
  --repository=my-org/my-repo \
  --ref=refs/heads/main \
  --commit="$(git rev-parse HEAD)" \
  --sarif=results.sarif
```

The ref and commit must match the code that was analyzed, or the alerts will not line up with the right commit in the Security tab. Check the CLI help for your installed version before you script this, because options change between releases.

## 70: How do you block merges when CodeQL finds new alerts?

Create a repository ruleset or a branch protection rule that requires the CodeQL check to pass. In a ruleset, add the "Require code scanning results" rule and choose the tool, which is CodeQL. You can set the alert severity threshold, so only alerts at or above that level block the merge. Then add the CodeQL job name as a required status check, so a failed or missing scan also stops the merge.

Rulesets are set in the repository settings or with the API, and an organization can apply the same ruleset to many repositories. Confirm the exact threshold labels in the current GitHub docs before you publish a policy, because the labels have changed over time.

## 71: How do you triage code scanning alerts?

Open the Security tab, choose Code scanning, and filter by tool, branch or severity. Open an alert to read the rule, the data flow path and the line where the problem starts. Decide whether it is a real issue, a false positive, or something that is used only in tests, then either fix the code or dismiss the alert with a reason.

Fix real issues in a pull request, because the alert closes when the code changes and the next scan confirms it. Triage new alerts quickly, because an open alert on the default branch is a signal that the code path is still reachable.

## 72: How do you dismiss an alert and record why?

Open the alert and choose Dismiss alert. Pick one of the reasons, such as false positive, won't fix or used in tests, and add a comment that explains the decision. The reason and comment are stored with the alert, so a reviewer can see why it was closed later.

A dismissal applies to that alert, so a similar finding in another file opens a new alert. If you see the same false positive many times, look at the query filter or the path filter in the config file instead of dismissing each alert by hand.

## 73: How do you list open CodeQL alerts with the gh CLI?

Call the code scanning alerts REST endpoint with `gh api` and filter the JSON with `--jq`. Use `--paginate` so you get every page, not only the first 30 alerts. The `state` field is `open`, `dismissed` or `fixed`.

```bash
gh api repos/my-org/my-repo/code-scanning/alerts \
  --paginate \
  --jq '.[] | select(.state == "open") | "\(.number) \(.rule.id) \(.most_recent_instance.location.path)"'
```

Use this in a scheduled job or a report, so the team can see open counts over time without opening the UI.

## 74: How do you handle false positives without dismissing every alert?

First find out why the query fires. If the rule is wrong for your codebase, exclude it with a `query-filters` entry in the config file, and record the reason in the config file comment. If the rule is right but one folder is a special case, use `paths-ignore` for that folder, with a comment that says what the folder contains.

```yaml
query-filters:
  - exclude:
      id: js/some-noisy-rule
paths-ignore:
  - "scripts/one-off-migrations/**"
```

Dismissing alerts by hand is best for single findings where the code is safe for a specific reason. Config changes are better for patterns that repeat across the repository.

## 75: How do you write a simple QL query with from, where and select?

Start the file with a metadata comment block, then import the JavaScript library and write a `from`, `where` and `select` clause. The `from` part declares the variables, the `where` part sets the conditions, and the `select` part chooses what appears in the results. This example flags calls to `eval` with an argument that is not a string literal.

```ql
/**
 * @name Call to eval with a non-literal argument
 * @description Calling eval on a value that is not a literal can run unexpected code.
 * @kind problem
 * @problem.severity warning
 * @id js/examples/eval-non-literal
 * @tags security
 */

import javascript

from CallExpr call
where
  call.getCalleeName() = "eval" and
  not call.getArgument(0) instanceof StringLiteral
select call, "Call to eval with a non-literal argument."
```

Save this in a `.ql` file inside a query pack, then run it against a database with `codeql query run` or from the VS Code extension.

## 76: How do you write a data flow query that connects a source to a sink?

Use the module form of the data flow and taint tracking configuration. Define a module that implements `DataFlow::ConfigSig`, with a `isSource` predicate and an `isSink` predicate. Then wrap that module with `TaintTracking::Global` to get the path query. This example reports when remote input reaches `eval`.

```ql
/**
 * @name Remote input reaches eval
 * @kind path-problem
 * @problem.severity error
 * @security-severity 9.0
 * @id js/examples/remote-to-eval
 * @tags security
 */

import javascript
import DataFlow::PathGraph

module EvalConfig implements DataFlow::ConfigSig {
  predicate isSource(DataFlow::Node source) {
    source instanceof RemoteFlowSource
  }

  predicate isSink(DataFlow::Node sink) {
    exists(CallExpr call |
      call.getCalleeName() = "eval" and
      sink = call.getArgument(0).flow()
    )
  }
}

module EvalFlow = TaintTracking::Global<EvalConfig>;

from EvalFlow::PathNode source, EvalFlow::PathNode sink
where EvalFlow::flowPath(source, sink)
select sink.getNode(), source, sink, "Remote input flows into eval."
```

Use the older `TaintTracking::Configuration` class only when you are maintaining old code, because the module form is the current pattern.

## 77: What do @kind and @id mean in query metadata?

`@kind` tells CodeQL how the query reports results. A `problem` query reports one location with a message, and a `path-problem` query reports a source and a sink with the path between them. `@id` is a unique name in the form `language/name`, used in SARIF output, config filters and alert rule names. Keep `@id` stable, because changing it looks like a removed rule and a new rule to the alert history.

```ql
 * @kind path-problem
 * @id js/examples/remote-to-eval
```

Choose a `path-problem` kind when a reviewer needs to see how data moved. Use `problem` for findings on a single line.

## 78: How do @problem.severity and @security-severity change alerts?

`@problem.severity` sets the severity of a quality or problem alert, with values such as `error`, `warning` and `recommendation`. `@security-severity` is a number from 0.0 to 10.0 that GitHub uses to label a security alert as low, medium, high or critical. Setting it on a security query makes the alert show the right label in the Security tab and in rulesets that use a severity threshold.

```ql
 * @problem.severity error
 * @security-severity 8.8
```

Pick the security number based on the impact of the bug, not on how often you expect it. Recheck the number when the query changes.

## 79: How do @tags work in a query?

Tags are a space-separated list of labels that group queries. Common tags include `security`, `correctness` and `maintainability`, and you can add your own, such as `team/payments`. Tags make it easy to select a set of queries in a suite or filter, and they show up in the results.

```ql
 * @tags security
 *       external/cwe/cwe-079
```

Use the `security` tag on queries that should appear as security alerts. Keep team tags consistent, so the filters in your config file keep working when someone adds a query.

## 80: How do you use the VS Code CodeQL extension?

Install the CodeQL extension from the VS Code marketplace. Open the CodeQL view from the activity bar, and install the query packs you need, such as the JavaScript queries. Open a `.ql` file to edit it with syntax highlighting, completion and a quick run button.

The extension also gives you a query results view, where you can click a result to jump to the code. Use it while writing a new query, because it reports syntax errors quickly without a full CLI run.

## 81: How do you create a database in VS Code and run a query against it?

Open the CodeQL view and choose the option to create a database from the current folder, then pick the language. For JavaScript and TypeScript, no build step is needed. When the database is ready, pick it as the current database and then run a query file or a suite against it.

The results appear in the results view and the output panel shows any errors. Keep the database for the project, so you can run a new query without extracting the code again.

## 82: What are the basics of variant analysis?

Variant analysis takes a vulnerability you already found and searches for other places in the same code or other repositories that have the same pattern. You write a query based on the first bug, run it across a set of repositories, and review the results. This is useful after an incident, because it shows where else the same mistake may exist.

In the GitHub interface, variant analysis runs the query across repositories you select, and the results list each match with its location. Treat each match as a lead to review, since many will be safe for local reasons.

## 83: How do you test a custom query with codeql test run?

Put the query in a folder with a `test` subfolder. Each test is a small source file with the code that should and should not trigger the query, plus an `.expected` file that lists the expected results. Run `codeql test run` on the query folder, and it compares the actual results with the expected file.

```bash
codeql test run ./queries/eval-non-literal
```

Write a test for each bad pattern and each safe pattern, so the query does not regress when someone edits it. Run the test before you publish a new pack version.

## 84: How do you write a qlpack.yml file for a custom query pack?

Create `qlpack.yml` in the root of the pack folder. Set a `name` in the `scope/name` format, a `version`, and the `dependencies` on the CodeQL libraries you need. Set `library: true` only for a pack that holds shared library code and no queries.

```yaml
name: my-org/custom-js-queries
version: 1.0.0
description: Custom JavaScript queries for our services
dependencies:
  codeql/javascript-all: "*"
```

Pin the dependency versions for real use, and commit the `codeql-pack.lock.yml` file that the CLI creates, so every run uses the same library versions.

## 85: How do you publish a custom query pack?

Log in to the GitHub Container Registry, then run `codeql pack publish` from the pack folder. The pack name must use your organization or user as the scope. Bump the `version` in `qlpack.yml` before each publish, because a published version cannot be replaced.

```bash
echo "$GITHUB_TOKEN" | docker login ghcr.io -u my-user --password-stdin
codeql pack publish ./queries
```

Make sure the token has `write:packages` access. After the publish, reference the new version in the config file's `packs` key.

## 86: How do you install pack dependencies in CI?

Run `codeql pack install` in the pack folder. The command reads `qlpack.yml`, and if `codeql-pack.lock.yml` is present, it installs the locked versions when they still match. Commit the lock file so CI and local runs get the same libraries.

```bash
codeql pack install ./queries
```

Use `codeql pack ci` in CI when you want a check that fails if the lock file does not match `qlpack.yml`. Avoid updating the lock file in CI, because that hides changes that need a review.

## 87: How do you use a private registry for query packs?

Use the `registries` input of the `init` action to give the action credentials for a container registry that hosts your packs. The input takes a YAML list with the registry URL, and the token comes from a secret. Store the token in a repository or organization secret, and never write it in the workflow file.

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: javascript-typescript
    registries: |
      - url: https://ghcr.io
        token: ${{ secrets.PACK_REGISTRY_TOKEN }}
    packs: my-org/custom-js-queries@1.0.0
```

Keep the pack version pinned, so a new publish does not change alerts without a review.

## 88: How do you debug a failed autobuild?

Open the failed `init` or `analyze` step and find the line that says which build command autobuild ran. Autobuild guesses the build from the project files, so it can pick a command that does not match your real setup, or miss a step like code generation. Reproduce the build locally with the same command, then switch to `build-mode: manual` and run the correct build yourself.

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: java-kotlin
    build-mode: manual
- run: ./mvnw -B -DskipTests package
```

If you still need autobuild, add the missing tool to the runner image, such as a JDK version or a code generator.

## 89: How do you debug a manual build that fails inside CodeQL?

Check that your build command runs between `init` and `analyze`, and that it runs in the same working directory as the source. Compilers often fail when a dependency is not installed or a generated file is missing, so run the same command in a fresh checkout. Turn on the `debug` input of the action to save more logs, and download the debug artifact that the action creates.

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: csharp
    build-mode: manual
    debug: true
```

Read the log for the lines that show the compiler errors, not only the final failure. A build that works on a developer machine can still fail on CI when it depends on a local file or a cached package.

## 90: How do you check what CodeQL actually analyzed?

Look at the action logs for the list of files and the languages that were extracted, and check the Tool status page in the repository's code scanning settings. If a language or folder is missing, the scan can look clean when it did not check the code at all. Compare the extracted file count with your expected source tree, especially after you add `paths` or `paths-ignore`.

A quick test is to add a deliberate bad pattern in a branch, push it, and confirm that the scan reports it. Delete the test change after you confirm the result.

## 91: How do you make CodeQL faster?

Use `build-mode: none` for interpreted languages, and limit the scan with `paths` or `paths-ignore` to skip generated or vendored code. Use path filters on the pull request trigger, so unrelated changes do not start a scan. Keep the `ram` and `threads` inputs at their defaults unless the runner is shared, because the defaults use the available machine resources.

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: javascript-typescript
    build-mode: none
    threads: 4
    ram: 6144
```

Cache build dependencies in manual builds, since the database extraction time is often small compared with a slow dependency install.

## 92: How do you set a timeout for the CodeQL job?

Set `timeout-minutes` on the job so a stuck analysis stops, and the check fails instead of holding the queue. Pick a value above the normal run time for your largest language, and check the duration of recent runs before you set it. A timeout is a failed run, so the check is still visible and the team knows to investigate.

```yaml
jobs:
  analyze:
    runs-on: ubuntu-latest
    timeout-minutes: 90
```

If a timeout happens often, look for a slow build step or a large folder that can be excluded from the scan.

## 93: How do you turn on Copilot Autofix for CodeQL alerts?

Autofix is turned on from the code scanning settings for the repository or the organization, once CodeQL alerts are already running. When Autofix is available for an alert, the alert page shows a suggested fix that you can review. Check the current docs for the languages and rule types that support Autofix, because the list grows over time.

Autofix does not change the code by itself. It gives you a suggested change that you accept by opening a pull request or by applying it in your editor.

## 94: How do you review a Copilot Autofix suggestion before you accept it?

Read the explanation and the diff, then check that the fix handles the same data path that the alert describes. Run the tests for that code, and add a test for the bad input if there is none. Treat the suggestion like a change from a new team member, because the model can miss edge cases such as a second source of input.

If the fix changes behavior, such as an error message or a return value, ask for a review from the owner of that code. Merge the fix only when the scan on the pull request is clean.

## 95: What are the remote and local threat models in CodeQL?

A threat model tells CodeQL which inputs to treat as untrusted. The remote threat model treats data from network sources, such as HTTP requests, as untrusted. The local threat model also includes sources that a local user controls, such as command-line arguments, local files and environment variables. Choose the model that matches how your software is used, because a wider model finds more alerts and more noise.

A library that only runs inside a trusted server may use the remote model, while a CLI tool that reads user files may need the local model. Check the current docs for how to set the threat model in your version of the action or the code scanning settings, because the exact setting has changed between releases.

## 96: How do you turn on CodeQL for many repositories at the organization level?

Use code security configurations in the organization settings. A configuration lists the features you want, such as code scanning with default setup, and you apply it to all repositories or to a selected group. This gives every new repository the same starting point, and it stops teams from turning scanning off by accident.

Apply the configuration to repositories that already exist, then check the coverage report to find repositories that are still missing it. Keep one configuration for public repositories and one for private ones if your policies differ.

## 97: When do you use CodeQL instead of Dependabot or secret scanning?

Use CodeQL when you need to find bugs in your own code, such as injection, unsafe deserialization or missing authorization checks. Use Dependabot when you need to find known vulnerabilities in third-party packages and get update pull requests. Use secret scanning when you need to find tokens or keys that were committed to the repository, and it can also block the push that contains them.

These tools overlap less than they look. A typical setup turns on all three, because each one covers a different kind of risk.

## 98: How do you move from default setup to an advanced workflow?

Turn off default setup in the code scanning settings first, because two configurations for the same repository cause a conflict. Then add your workflow file, with the languages, build mode and config file you want, and run it on a branch. Once the advanced workflow reports results, merge it to the default branch.

Check the Security tab after the switch, so the alerts are still there and the categories look right. Keep the old alerts, since they stay in the history under the previous setup.

## 99: How do you upgrade the CodeQL Action from v3 to v4?

Change the `@v3` tag to `@v4` on each `init`, `analyze` and `upload-sarif` step in every workflow file. Check that any workflow pinned to a commit SHA is updated too, because the SHA does not follow the tag. v4 runs on a newer Node.js runtime, so the runner needs to support it, which hosted GitHub runners already do.

```yaml
- uses: github/codeql-action/init@v4
- uses: github/codeql-action/analyze@v4
```

Run the workflow on a branch first, and check the logs for deprecation warnings about inputs you use.

## 100: How do you run CodeQL on pull requests from forks?

Use the `pull_request` trigger for fork pull requests. The token for a fork run is read-only, so the upload of SARIF results fails and the check shows an error. Do not switch to `pull_request_target` to get write access, because that runs code from the fork with secrets and is a common way to leak tokens.

For most projects, let the scan run in the fork for the check result, and treat the alerts from the default branch as the main record. If you need results on fork pull requests, review the workflow carefully with the security team before you change the trigger.

# Advanced Questions (101-150)

## 101: How does CodeQL extraction turn source code into a database?

Extraction is the first step of `codeql database create`. A language-specific extractor parses the source code (or observes the compiler or interpreter during a build) and writes out facts about the program, such as every function, call, variable, and expression, plus their locations. Those facts are stored as relations in a relational database that the query engine can join. Queries never read the source code directly; they only read these relations.

## 102: What are TRAP files and why does the extractor produce them?

TRAP files are the intermediate output of the extractor. Each one is a compressed text file (usually `.trap.gz`) that lists the tuples for one source file, with stable labels that identify entities such as a function or an expression. The TRAP format lets extraction run in parallel, because each file is written independently. When the database is finalized, the TRAP files are imported into the relational store and duplicate entities from different files are merged by their labels.

## 103: What role does the dbscheme play in a CodeQL database?

The dbscheme is the schema that defines every relation the extractor can write and the column types for each one. It is written in a small schema language and is shipped with each language's library pack. Because the schema is fixed per language version, a database built with one CodeQL CLI version can only be queried by a compatible library and CLI. When you upgrade the CLI, you may need to rebuild the database, and that is why old databases sometimes refuse to run newer queries.

## 104: How do build modes affect extraction for compiled languages?

For compiled languages such as Java, C#, C and C++, Go, Swift, and Kotlin, the extractor needs to observe the build to see the code that the compiler actually sees. The build mode controls how that happens: `autobuild` runs a guessed build command, `manual` runs the build you supply between the start and end of the database create step, and `none` skips the build. Full accuracy for compiled code depends on a build that resolves the same generated sources and dependencies as the real build. A broken build usually means missing files in the database rather than an error, so always check the extraction diagnostics after creating a database.

```bash
codeql database create my-db --language=java --build-mode=manual --command="./gradlew classes --no-daemon"
```

## 105: Why is build-mode none less accurate for Java and C/C++?

With build-mode none, the extractor reads the source files without the classpath, include paths, or generated code that the real build would provide. Types from external libraries become unknown, so calls on them cannot be resolved and data flow through them is lost. That produces both missed alerts and noisy alerts in the same project. Build-mode none is a good fit for JavaScript, Python, and Ruby, where there is no compile step, and a poor default for statically typed compiled code if you need reliable results.

## 106: What is the difference between local and global data flow in CodeQL?

Local data flow tracks how a value moves inside one function or one callable, using the intra-procedural flow graph. Global data flow stitches those local graphs together across calls, returns, fields, and captured variables, so it can follow a value from one function to another. Global analysis is much more expensive, and it is usually where most of the query time goes. Use local flow when you only need to check a single function, for example to see whether a variable reaches a sink in the same handler.

## 107: How do DataFlow and TaintTracking differ in the edges they follow?

DataFlow follows value-preserving edges, meaning the exact value that goes into an expression is the value that comes out. TaintTracking adds extra edges where the output is derived from the input even though it is not the same value, such as string concatenation, string methods like `trim` or `replace`, or a JSON parse of a tainted string. For injection bugs you almost always want TaintTracking, because an attacker can control the result of many transformations. Use DataFlow when precision matters more than coverage, for example when you need to prove that a specific object is the one that reaches a sink.

## 108: What is the DataFlow::ConfigSig module and what does it require?

The current way to write a query is to implement a module that satisfies the `DataFlow::ConfigSig` signature. The most important predicates are `isSource(DataFlow::Node source)` and `isSink(DataFlow::Node sink)`. Optional predicates include `isBarrier`, `isBarrierEdge`, `isAdditionalFlowStep`, and `observeDiffInformedIncrementalMode`, and the defaults are fine when you omit them. The signature is the style that the standard library documentation recommends for new queries.

```ql
module MyConfig implements DataFlow::ConfigSig {
  predicate isSource(DataFlow::Node source) {
    source instanceof RemoteFlowSource
  }

  predicate isSink(DataFlow::Node sink) {
    exists(API::CallNode call |
      call = API::moduleImport("child_process").getMember("exec").getACall() and
      sink = call.getArgument(0)
    )
  }
}
```

## 109: How do you instantiate TaintTracking::Global, and what is the legacy Configuration class?

You turn a configuration module into a usable analysis by instantiating the library with it, for example `module MyFlow = TaintTracking::Global<MyConfig>;`. The older way was to write `class MyConfig extends TaintTracking::Configuration` and override the predicates, with a `Config()` characteristic predicate that named the instance. That class is marked deprecated in the JavaScript library, and the migration path is to replace it with a module that implements `ConfigSig` and then use `TaintTracking::Global`. Old queries still compile, but new work should not start from the legacy class.

## 110: How does the PathGraph and flowPath pattern produce path alerts?

Path-problem queries have `@kind path-problem` in their metadata and import the `PathGraph` for the flow library. The flow module exposes `PathNode` values, and the predicate `flowPath(source, sink)` is true only when a complete path exists from a source to a sink. The `select` clause must output the sink node as the first column, and the remaining columns are the source and sink path nodes plus a message. GitHub renders each path step in the alert view, so the query should avoid returning intermediate paths that make no sense to a reviewer.

## 111: How do you write an Express req.query to child_process.exec taint query?

Start with the threat model: `RemoteFlowSource` covers request input such as `req.query`, and it can be widened or narrowed by threat model settings in the analysis configuration. The sink is the first argument of `exec`, which is an unsafe command string. The `from` clause pairs the source and sink path nodes, and the `where` clause asks the library whether a flow exists. This is a complete query you can run with the CLI against a database of an Express app.

```ql
/**
 * @name Command built from request input
 * @kind path-problem
 * @problem.severity error
 * @id js/example-express-exec
 */

import javascript
import DataFlow::PathGraph

module ExecConfig implements DataFlow::ConfigSig {
  predicate isSource(DataFlow::Node source) {
    source instanceof RemoteFlowSource
  }

  predicate isSink(DataFlow::Node sink) {
    exists(API::CallNode call |
      call = API::moduleImport("child_process").getMember("exec").getACall() and
      sink = call.getArgument(0)
    )
  }
}

module ExecFlow = TaintTracking::Global<ExecConfig>;

from ExecFlow::PathNode source, ExecFlow::PathNode sink
where ExecFlow::flowPath(source, sink)
select sink.getNode(), source, sink, "Command depends on $@.", source.getNode(), "user input"
```

## 112: How would you adapt that path query to find SQL injection in an Express app?

The structure stays the same, and only the sink changes. You need an API node for the database client, then a call to its query method, then the first argument as the sink. Many clients have the query method on an instance rather than on the module, so you usually reach it with `getInstance()` or through a constructed member, and you confirm the exact node path in the CodeQL model editor or with a small test before trusting it. Parameterized queries pass the SQL text as the first argument and the values as a separate array, so a good sink targets only the text argument. Otherwise the query flags safe parameter binding as an alert.

## 113: How do barriers differ from sanitizers in the modern API?

In the legacy class, a sanitizer was a node where taint stopped, and the predicate was called `isSanitizer`. The modern signature uses `isBarrier` for the same idea: a node that stops flow from passing through it. There is also `isBarrierEdge`, which blocks a specific step between two nodes instead of a whole node. Use barriers for things that truly neutralize the value, such as a strict allowlist lookup or a validated numeric conversion, and keep them narrow so a name check does not hide real flows.

## 114: How do barrier guards work, and when should you use them?

A barrier guard is a condition in the code, such as `if (isSafe(x)) { ... }`, that makes a value safe only on one branch. The library can model this with guard classes so that the flow is blocked on the path where the check failed and allowed where it passed. This is more precise than a plain barrier, because a plain barrier would also block the unsafe branch. Guards are the right tool when the code validates input and then uses it, and they reduce false positives in handlers that reject bad input early.

## 115: What are additional flow steps, and when should you add one?

Additional flow steps teach the analysis about edges that the standard library does not model. Examples include a custom helper that copies a field into a new object, a message bus that passes a payload between two functions, or a framework that stores data in a container the library does not know. In the ConfigSig style you add them with `isAdditionalFlowStep(DataFlow::Node node1, DataFlow::Node node2)`. Add them only for code that is in your own repository or in a library you control, because every extra edge increases the number of paths the solver must explore.

## 116: What is flow state, and when is it useful?

Flow state lets a configuration track a small label as the value moves, for example "has been URL-decoded" or "has passed a length check". A flow step can change the state, and a sink can require a particular state before it counts as an alert. It is useful when one source must be combined with an earlier transformation to be dangerous. It also multiplies the work the solver does, so use it only for a clear case and keep the number of states small.

## 117: How do models as data work, and what are the three main predicates?

Models as data move knowledge about library functions out of QL code and into YAML files that feed extensible predicates. Each library pack defines predicates such as `sourceModel`, `sinkModel`, and `summaryModel`, and the query engine reads every data extension that adds rows to them. A source marks data entering the program, a sink marks where data becomes dangerous, and a summary describes how data flows through a call from input to output. This approach lets you describe a private library without writing a new QL class for each function.

## 118: What does a data extension YAML file look like for a custom sink?

A data extension is a YAML file with a top-level `extensions` list. Each entry names the pack that receives the rows (`addsTo`), the extensible predicate, and a `data` list where each row is a tuple with the same number of columns as the predicate. The example below is Java, and the column order matches the shape documented for the Java and C/C++ libraries, so check the column list in the language guide before you rely on it. Rows that fail to match the column count cause the extension to be rejected.

```yaml
extensions:
  - addsTo:
      pack: my-org/java-models
      extensible: sinkModel
    data:
      - [
          "com.example.db",
          "QueryRunner",
          True,
          "run",
          "",
          "",
          "Argument[1]",
          "sql-injection",
          "manual",
        ]
```

## 119: How do you use a summaryModel, and how is it different from a sink?

A summary model tells the data flow engine that a call moves tainted data from one place to another, such as from the argument to the return value or from one argument to the receiver. Without it, the analysis may treat an unknown library call as a dead end and lose the flow. A sink, by contrast, ends the flow and reports an alert. When a summary is wrong, you can get false positives or false negatives, so review generated summaries before you trust them on a critical sink.

## 120: How does recursion work in QL, and what is a fixpoint?

A recursive predicate is one whose definition depends on itself, such as a transitive closure written with `+` or `*`. QL computes it by starting from the base case and repeatedly adding new tuples until nothing new appears, which is a fixpoint. The engine stops when the fixpoint is reached, so the result is finite as long as the set of possible tuples is finite. Deep recursion on a large graph is one of the main reasons some queries run for a long time.

## 121: Why does QL reject negation through recursion?

Negation is only well defined when the predicate being negated can be computed completely before the negation is applied. If a predicate depends on the negation of itself, there may be no single consistent answer, so QL requires the program to be stratified. The compiler gives an error when it finds a cycle that passes through a `not`. The fix is usually to split the logic into two predicates, where the first computes the positive set and the second applies the negation to it.

## 122: How do exists and forall differ, and why does forall often need an implication?

The `exists` formula is true when at least one variable binding makes its body true, and it introduces new local variables. The `forall` formula is true when every binding that matches its range also satisfies its body, so it is written as `forall(X x | range(x) | body(x))`. The implication form is what forall means, because it checks the body only for values that meet the range condition. Writing `forall` with a body that is always true can hide a bug, so check the range carefully.

## 123: How do aggregates like count, min, and rank behave when the set is empty?

Aggregates such as `count` return 0 for an empty set, while `min`, `max`, and `avg` have no value and make the predicate false, so the surrounding rule simply does not fire. Aggregate expressions over a set must be bound by other parts of the rule, or the engine has to enumerate a very large set. The `strictcount` and `rank` forms are useful for thresholds, for example to find the first statement in a function. When you aggregate over a flow relation, keep the input set small by adding bindings first, since aggregates force the engine to evaluate the full set.

## 124: What do pragmas such as pragma[inline] and pragma[nomagic] do?

Pragmas give the query optimizer hints about how to evaluate a predicate. `pragma[inline]` asks the engine to expand the predicate at each call site, which can help when the predicate is small and used once. `pragma[nomagic]` turns off the magic set rewriting for that predicate, which can help when the rewriting makes things worse. Pragmas are a tuning tool, so change one at a time and measure the effect with the evaluator log.

## 125: How does join order affect query speed, and how do you avoid cartesian products?

The engine evaluates the body of a rule from left to right in the order it chooses, and a predicate with few tuples should be bound early so later joins are small. A cartesian product happens when two parts of a rule share no variables, so the engine must pair every tuple of one with every tuple of the other. You fix it by linking the two parts through a shared variable or by moving one condition into a predicate with a pragma. A query that is slow even on small databases usually has one of these problems.

## 126: How do you use the evaluator log to find a slow predicate?

Run the analysis with `--evaluator-log` to write a machine-readable log of each predicate's evaluation time and tuple counts. Look for predicates that take the most time or produce a huge number of tuples, since those are usually the joins to fix. The log can be large, so keep it in the scratchpad or CI artifacts rather than in the repository.

```bash
codeql database analyze my-db codeql/javascript-queries \
  --format=sarif-latest --output=results.sarif \
  --evaluator-log=eval.log
```

## 127: How do classes in QL act as sets, and what is a characteristic predicate?

A QL class is a named set of values, and its characteristic predicate, written as a constructor with no name, defines which values belong to that set. For example, `class Handler extends Function { Handler() { this.getName().matches("%Handler") } }` describes the set of functions whose names end in "Handler". Classes are not object instances in the Java sense, so membership is a logical test that the engine evaluates. Good characteristic predicates are selective, because they decide how many tuples the rest of the query sees.

## 128: What are the limits of points-to analysis in dynamic JavaScript?

JavaScript objects can change shape at runtime, properties can be added through computed names, and functions can be passed around and called through `apply` or `call`. The points-to analysis approximates which object a variable may refer to, and it usually gives up on eval, dynamic property access, and reflection. When the analysis loses track, a flow may be missed, so the query has false negatives in code that uses those features heavily. Read the uncertain cases in the test output, and add models for the libraries that matter most rather than trying to model the whole runtime.

## 129: How do API graphs help track library calls in JavaScript?

API graphs model how a library is imported, how its members are accessed, and where its instances are created, without needing a full call graph. `API::moduleImport("child_process")` gives the node for the module, `getMember("exec")` gives the function, and `getACall()` gives each call site. The node can be followed across re-exports and common import styles, which makes queries shorter and more stable than matching on identifiers. Use API nodes for library surfaces, and fall back to data flow nodes for your own code.

## 130: How does call graph construction work in JavaScript, and when does it fail?

The JavaScript call graph links call expressions to the functions they might invoke, using static name resolution and a simple form of type tracking. It is accurate for direct function calls and imported modules, and it gets less precise for callbacks stored in objects, arrays, or event emitters. When the callee cannot be found, the analysis may skip the function body, so a flow through that function is lost. You can often recover the flow by adding a summary model for the wrapper.

## 131: Why do frameworks create false negatives, and how do you find them?

Frameworks such as Express, Koa, or Next.js route requests through middleware, decorators, and dynamic registration that the analysis cannot always see. A handler may be registered with a computed route name, or the request object may be copied into a new value before the handler reads it. To find these gaps, write a small test app with a known flow and check whether the query reports it. Then add a source, an additional flow step, or a model for the framework's entry point, and keep the test so the gap does not return after an upgrade.

## 132: How do you tune precision against recall for a query?

Precision is the share of alerts that are real, and recall is the share of real bugs that are found. Adding barriers, guards, and narrower sinks raises precision but can reduce recall, while adding sources, flow steps, and summaries does the reverse. Decide which error is worse for the team and tune toward it, then measure both on a labeled set of real findings. Keep the decision in the query metadata, such as `@precision` and `@problem.severity`, so people can filter by it later.

## 133: How do you test a query with codeql test run and expected files?

Each query has a test folder with small source files and a `.expected` file that lists the expected output lines. `codeql test run` evaluates the query on the test folder and compares the result with the expected file, and it fails when they differ. For JavaScript and most languages, you can also put inline expectation comments such as `// $ Alert` next to the code that should be reported, and the test runner checks those markers. After a change you can update the expected file with `codeql test accept` once you have reviewed each new result.

```bash
codeql test run path/to/test/dir
```

## 134: How do you suppress a false positive without hiding real problems?

For a single alert, dismiss it in the code scanning UI with a reason, such as "false positive" or "used in tests", so the decision is recorded and the alert stays in the list for audit. For a whole file or folder that should never be scanned, use the `paths-ignore` setting in the CodeQL configuration, and keep the list short and reviewed. Changing the query itself is the right fix when a pattern is wrong for the whole codebase. I am not sure about inline comment suppression for every language, so check the current docs before writing comment-based suppression into a team standard.

## 135: How do you build a custom query pack for an organization?

Create a pack with its own manifest file, a `qlpack.yml` or `codeql-pack.yml`, that lists the library packs it depends on and the version range it supports. Put queries in a folder, include a test folder for each query, and add a `.qls` query suite if you want to run a group of queries together. Give every release a version number, and run the test suite in CI before publishing so that a broken query does not reach the other repositories.

## 136: How do you publish and consume a CodeQL pack through GHCR?

Packs can be published to the GitHub Container Registry with `codeql pack publish`, which packages the query sources and pre-compiled representations. Other workflows install the pack by name and version with `codeql pack download`, or they reference it in a workflow setting. Authentication uses a token with package read access, and the pack must be published under an organization or user namespace that the consumers can read. Pin the exact version in CI, because a newer pack can change alert counts without any change to the repository being scanned.

## 137: How do you run a new variant analysis across many repositories with MRVA?

Multi-repository variant analysis runs one query against a list of repositories, and the results are collected in the VS Code extension. The usual flow is to write and test the query on one database, then pick a list of repositories that have CodeQL databases available, and start the run. The service runs the query in GitHub Actions in a controller repository, so the list and the query pack must be reachable from there. Because only repositories with an existing database are analyzed, check the coverage numbers before you tell the team that a class of bug does not exist in a repository.

## 138: What security risks does pull_request_target introduce in a CodeQL workflow?

The `pull_request_target` event runs with the base repository's secrets and a write-capable token, even when the code comes from a fork. If the workflow checks out the pull request head and then runs code from it, such as a build script or a test runner, an attacker can run code with those secrets. CodeQL analysis of a pull request does not need `pull_request_target`, so the safe choice is the normal `pull_request` event for scanning untrusted code. Use `pull_request_target` only for tasks that never execute code from the fork.

## 139: What permissions should the CodeQL workflow have?

Set a minimal `permissions` block at the top of the workflow, and grant `security-events: write` to the job that uploads SARIF. Give `contents: read` for the checkout, and add `actions: read` only if the workflow needs to read workflow run data. Do not grant `write` to contents or packages unless a step truly needs it, and use the default token rather than a broad personal token. Pin third-party actions to a full commit SHA, since a moved tag can change the code that runs with these permissions.

```yaml
permissions:
  contents: read

jobs:
  analyze:
    permissions:
      contents: read
      security-events: write
```

## 140: How do you scan GitHub Actions workflows with the actions language?

CodeQL has an `actions` language that analyzes workflow YAML and the composite actions they call. The queries look for dangerous patterns such as untrusted input in `run` steps, `pull_request_target` checkouts of the head, and unpinned actions. You enable it as a language in the analysis, and the database is built from the repository's workflow files rather than from a compiled program. Treat its findings as a review of your CI configuration, since the workflow is a trusted surface that most teams never test.

## 141: How do SARIF partialFingerprints help track alerts across commits?

A SARIF result can carry `partialFingerprints`, which are hashes that identify the same finding even when line numbers move. The most common key is `primaryLocationLineHash`, and it combines the rule, the code near the location, and the message so that a small edit above the code does not change its identity. GitHub uses these values to match alerts between runs and to decide which alerts are new, fixed, or still open. If you produce SARIF from your own tool, include stable fingerprints, or every run will look like a new set of alerts.

## 142: How does alert tracking differ from a simple SARIF diff?

A plain diff of two SARIF files compares the text of each result, so any reformatting or line shift looks like a fixed and a new alert. Code scanning tracking uses the fingerprints and the branch history, so an alert keeps its identity when code moves, and it is only closed when the fingerprint disappears from the default branch analysis. This is why the same alert can appear on a pull request without being counted as new. When you compare results yourself, match on fingerprints and not on line numbers.

## 143: How does CodeQL compare to SonarQube for security work?

SonarQube is built around code quality rules and code smells across many languages, and its security rules are mostly pattern-based with some taint analysis in its commercial editions. CodeQL models the program as a database and uses data flow queries that can follow values across files and frameworks, which gives deeper injection analysis for the languages it supports. SonarQube is usually easier to run as a server with a dashboard and quality gates, while CodeQL fits better in GitHub-native workflows and custom query work. The best choice depends on whether your main goal is maintainability or security depth.

## 144: How does CodeQL compare to Semgrep for finding bugs?

Semgrep matches code with syntax patterns, and it is quick to write and easy to read, so it is strong for simple rules and fast feedback on pull requests. CodeQL is a logic language over a full program model, so it is better for cross-function and cross-file flows, such as a source in one module and a sink in another. The cost is that CodeQL rules take longer to write, need a build for many compiled languages, and run slower on large repositories. Many teams use Semgrep for style and simple patterns and CodeQL for the flows that patterns cannot express.

## 145: How does incremental analysis work for CodeQL on pull requests?

Incremental analysis builds a database for the changed code and combines it with a cached analysis of the default branch, so a pull request does not repeat the full analysis every time. In GitHub's default setup and the CodeQL action it is enabled automatically for the supported languages, and it reports only alerts in the changed code. The CLI needs the overlay approach or diff-informed analysis set up by hand, and it is not the same as the default setup. Test the setup on a real pull request, since a misconfigured diff range can silently hide new alerts.

## 146: What do the CodeQL licensing terms mean for private repositories?

CodeQL is free for public repositories, and private repositories need a paid GitHub license that covers code security, as the current GitHub documentation describes. Older documents and the original license text refer to a GitHub Advanced Security license, so the exact name depends on the version you read. Without a paid license, the terms limit automated analysis of non-open-source code, which includes running it in CI. Confirm the current terms with your legal or procurement team before you automate scans across a private organization.

## 147: How do you tune CodeQL CI performance on a large monorepo?

Give the analysis enough memory and threads with `--ram` and `--threads`, and match them to the runner's real capacity so the machine does not swap. Split the analysis by language and by package directory where possible, and avoid scanning generated code or vendored folders. Use a cache for the CodeQL bundle and the dependency packs, and use a runner with more cores for the slow compiled languages. Check the evaluator log after each change, because a larger runner does not fix a single slow predicate.

## 148: What do you do when a CodeQL analysis times out on a monorepo?

First find out which step times out, since database creation and query evaluation fail in different ways. For database creation, speed up the build, exclude generated code, or split the repository into several databases with separate build commands. For query evaluation, check the evaluator log for the slowest predicate and either narrow the query or limit the scanned paths. Raising the timeout hides the cost, so treat it as the last step and not the first.

## 149: The alert count jumped after a CodeQL upgrade. How do you investigate?

First compare the query pack versions in the old and new runs, because a new library version can add sources, sinks, or flow steps that create new alerts. Next, check whether the change is in the query suite or in the threat model setting, since a broader threat model adds sources such as local input. Sample the new alerts and mark each as real, false positive, or unknown, and use the results to decide whether to pin the old version, dismiss a group of false positives with a reason, or accept the increase. Keep a record of the decision so the next upgrade is easier to review.

## 150: How do you block pull requests only on new high-severity alerts?

Use branch protection with the rule that requires code scanning results, and set the severity threshold to the level you want to block on, so that only alerts introduced by the pull request fail the check. Existing alerts on the default branch stay visible but do not block unrelated changes, which lets the team adopt the gate without fixing the whole backlog first. Pair the gate with the severity from the query metadata, and test it on a pull request that adds a known bug. Review the threshold each quarter, because a gate set too low will push developers to dismiss alerts without reading them.
