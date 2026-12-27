# Mutation Testing (Stryker) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers mutation testing with StrykerJS, the JavaScript and TypeScript mutation testing tool. The answers target StrykerJS 9.x, the current major version, and use the `@stryker-mutator/core` package with its test runner and checker plugins.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is mutation testing?](#1-what-is-mutation-testing)
- [2: What is a mutant?](#2-what-is-a-mutant)
- [3: What is StrykerJS?](#3-what-is-strykerjs)
- [4: How do you install StrykerJS in a project?](#4-how-do-you-install-strykerjs-in-a-project)
- [5: What is a mutation score?](#5-what-is-a-mutation-score)
- [6: What is a killed mutant?](#6-what-is-a-killed-mutant)
- [7: What is a survived mutant?](#7-what-is-a-survived-mutant)
- [8: What is a no coverage mutant?](#8-what-is-a-no-coverage-mutant)
- [9: What is a timeout mutant?](#9-what-is-a-timeout-mutant)
- [10: What is an equivalent mutant?](#10-what-is-an-equivalent-mutant)
- [11: What is a mutator?](#11-what-is-a-mutator)
- [12: What are some common mutators?](#12-what-are-some-common-mutators)
- [13: How do you run Stryker?](#13-how-do-you-run-stryker)
- [14: What does the mutate option do?](#14-what-does-the-mutate-option-do)
- [15: What is the Stryker config file?](#15-what-is-the-stryker-config-file)
- [16: What is a test runner in Stryker?](#16-what-is-a-test-runner-in-stryker)
- [17: What is a checker in Stryker?](#17-what-is-a-checker-in-stryker)
- [18: Why does Stryker run the tests before it creates mutants?](#18-why-does-stryker-run-the-tests-before-it-creates-mutants)
- [19: What is the difference between a survived mutant and a no coverage mutant?](#19-what-is-the-difference-between-a-survived-mutant-and-a-no-coverage-mutant)
- [20: What do the thresholds options do?](#20-what-do-the-thresholds-options-do)
- [21: What is the default high threshold?](#21-what-is-the-default-high-threshold)
- [22: What is the break threshold used for?](#22-what-is-the-break-threshold-used-for)
- [23: What is a compile error mutant?](#23-what-is-a-compile-error-mutant)
- [24: What is a runtime error mutant?](#24-what-is-a-runtime-error-mutant)
- [25: What are reporters in Stryker?](#25-what-are-reporters-in-stryker)
- [26: What does the HTML report show?](#26-what-does-the-html-report-show)
- [27: Why are mutation tests slower than normal tests?](#27-why-are-mutation-tests-slower-than-normal-tests)
- [28: How do you limit Stryker to certain files?](#28-how-do-you-limit-stryker-to-certain-files)
- [29: What is the difference between a mutation score and code coverage?](#29-what-is-the-difference-between-a-mutation-score-and-code-coverage)
- [30: What is the concurrency option?](#30-what-is-the-concurrency-option)
- [31: What is the sandbox in Stryker?](#31-what-is-the-sandbox-in-stryker)
- [32: What does the incremental option do?](#32-what-does-the-incremental-option-do)
- [33: Which languages does StrykerJS support?](#33-which-languages-does-strykerjs-support)
- [34: What is the command test runner?](#34-what-is-the-command-test-runner)
- [35: How do you ignore a file on purpose?](#35-how-do-you-ignore-a-file-on-purpose)
- [36: What is the difference between the mutate and ignorePatterns options?](#36-what-is-the-difference-between-the-mutate-and-ignorepatterns-options)
- [37: What is the initial test run used for?](#37-what-is-the-initial-test-run-used-for)
- [38: Why should a mutation test run be part of your workflow?](#38-why-should-a-mutation-test-run-be-part-of-your-workflow)
- [39: What does the timeout mean for a mutant?](#39-what-does-the-timeout-mean-for-a-mutant)
- [40: What does the tsconfigFile option do?](#40-what-does-the-tsconfigfile-option-do)
- [41: Why would a TypeScript mutant fail to compile?](#41-why-would-a-typescript-mutant-fail-to-compile)
- [42: Can mutation testing find bugs in code that has no tests?](#42-can-mutation-testing-find-bugs-in-code-that-has-no-tests)
- [43: What exit code does Stryker return when the score is below the break threshold?](#43-what-exit-code-does-stryker-return-when-the-score-is-below-the-break-threshold)
- [44: What does the initial run count as in the mutant count?](#44-what-does-the-initial-run-count-as-in-the-mutant-count)
- [45: Why should you not try to fix every survived mutant?](#45-why-should-you-not-try-to-fix-every-survived-mutant)
- [46: What is a good first step when you start with mutation testing?](#46-what-is-a-good-first-step-when-you-start-with-mutation-testing)
- [47: What is the difference between killed and detected?](#47-what-is-the-difference-between-killed-and-detected)
- [48: Can you use Stryker with an existing Jest project?](#48-can-you-use-stryker-with-an-existing-jest-project)
- [49: How do you know that Stryker is running correctly?](#49-how-do-you-know-that-stryker-is-running-correctly)
- [50: What is the main benefit of mutation testing for a team?](#50-what-is-the-main-benefit-of-mutation-testing-for-a-team)

### Moderate Questions (51-100)

- [51: How do you set up Stryker with Jest?](#51-how-do-you-set-up-stryker-with-jest)
- [52: How do you set up Stryker with Vitest?](#52-how-do-you-set-up-stryker-with-vitest)
- [53: How do you set up Stryker with Mocha?](#53-how-do-you-set-up-stryker-with-mocha)
- [54: How do you turn on the TypeScript checker?](#54-how-do-you-turn-on-the-typescript-checker)
- [55: Why use the TypeScript checker?](#55-why-use-the-typescript-checker)
- [56: What does a typical StrykerJS config look like?](#56-what-does-a-typical-strykerjs-config-look-like)
- [57: How do you exclude test files from mutation?](#57-how-do-you-exclude-test-files-from-mutation)
- [58: How do you turn on incremental mode in a config file?](#58-how-do-you-turn-on-incremental-mode-in-a-config-file)
- [59: How do you reset incremental results?](#59-how-do-you-reset-incremental-results)
- [60: How do you set thresholds?](#60-how-do-you-set-thresholds)
- [61: How do you make CI fail when the score drops?](#61-how-do-you-make-ci-fail-when-the-score-drops)
- [62: How do you run Stryker in a CI pipeline?](#62-how-do-you-run-stryker-in-a-ci-pipeline)
- [63: How do you send results to the Stryker dashboard?](#63-how-do-you-send-results-to-the-stryker-dashboard)
- [64: How do you make a Stryker run faster?](#64-how-do-you-make-a-stryker-run-faster)
- [65: What does coverageAnalysis perTest do?](#65-what-does-coverageanalysis-pertest-do)
- [66: What does coverageAnalysis off mean?](#66-what-does-coverageanalysis-off-mean)
- [67: How does Stryker set the timeout for a mutant?](#67-how-does-stryker-set-the-timeout-for-a-mutant)
- [68: How do you exclude a mutator?](#68-how-do-you-exclude-a-mutator)
- [69: How do you ignore one mutant on purpose?](#69-how-do-you-ignore-one-mutant-on-purpose)
- [70: What is the difference between clear-text and progress reporters?](#70-what-is-the-difference-between-clear-text-and-progress-reporters)
- [71: How do you run Stryker on only the files that changed?](#71-how-do-you-run-stryker-on-only-the-files-that-changed)
- [72: What is a Stryker plugin?](#72-what-is-a-stryker-plugin)
- [73: How do you use Stryker with a test runner that Stryker does not support?](#73-how-do-you-use-stryker-with-a-test-runner-that-stryker-does-not-support)
- [74: How do you find out why a mutant survived?](#74-how-do-you-find-out-why-a-mutant-survived)
- [75: Why do error handling branches often have survivors?](#75-why-do-error-handling-branches-often-have-survivors)
- [76: How do you kill a conditional boundary mutant?](#76-how-do-you-kill-a-conditional-boundary-mutant)
- [77: How do you kill an arithmetic mutant?](#77-how-do-you-kill-an-arithmetic-mutant)
- [78: What mutation score do teams usually target?](#78-what-mutation-score-do-teams-usually-target)
- [79: How does Stryker work with async code?](#79-how-does-stryker-work-with-async-code)
- [80: Why does a test that only checks "does not throw" let mutants survive?](#80-why-does-a-test-that-only-checks-does-not-throw-let-mutants-survive)
- [81: How do you use Stryker in a monorepo?](#81-how-do-you-use-stryker-in-a-monorepo)
- [82: How do you run Stryker with a config file that has a different name?](#82-how-do-you-run-stryker-with-a-config-file-that-has-a-different-name)
- [83: How do you make mutation tests work with a TypeScript path alias?](#83-how-do-you-make-mutation-tests-work-with-a-typescript-path-alias)
- [84: What are flaky tests, and why do they matter for Stryker?](#84-what-are-flaky-tests-and-why-do-they-matter-for-stryker)
- [85: How do you use mutation testing to find weak tests?](#85-how-do-you-use-mutation-testing-to-find-weak-tests)
- [86: Which mutants survive most often?](#86-which-mutants-survive-most-often)
- [87: How do you handle a survived mutant in generated code?](#87-how-do-you-handle-a-survived-mutant-in-generated-code)
- [88: How do you use Stryker before a pull request is merged?](#88-how-do-you-use-stryker-before-a-pull-request-is-merged)
- [89: Can you set a different break threshold for each package?](#89-can-you-set-a-different-break-threshold-for-each-package)
- [90: How do you track the mutation score over time?](#90-how-do-you-track-the-mutation-score-over-time)
- [91: What does a mutation score of 100 percent mean?](#91-what-does-a-mutation-score-of-100-percent-mean)
- [92: How do you write a test that kills a boolean literal mutant?](#92-how-do-you-write-a-test-that-kills-a-boolean-literal-mutant)
- [93: How do you write a test that kills a logical operator mutant?](#93-how-do-you-write-a-test-that-kills-a-logical-operator-mutant)
- [94: How do you test a function that uses a default value?](#94-how-do-you-test-a-function-that-uses-a-default-value)
- [95: How do mocks affect the mutation score?](#95-how-do-mocks-affect-the-mutation-score)
- [96: How does Stryker handle files that tests import but that are not mutated?](#96-how-does-stryker-handle-files-that-tests-import-but-that-are-not-mutated)
- [97: How do you run a single mutant or a small set for debugging?](#97-how-do-you-run-a-single-mutant-or-a-small-set-for-debugging)
- [98: How should a team use a mutation score in code review?](#98-how-should-a-team-use-a-mutation-score-in-code-review)
- [99: What is the difference between mutation testing and property-based testing?](#99-what-is-the-difference-between-mutation-testing-and-property-based-testing)
- [100: How do you set up Stryker for a React project?](#100-how-do-you-set-up-stryker-for-a-react-project)

### Advanced Questions (101-150)

- [101: How does StrykerJS run a mutation test from start to finish?](#101-how-does-strykerjs-run-a-mutation-test-from-start-to-finish)
- [102: How does Stryker avoid writing a new file for every mutant?](#102-how-does-stryker-avoid-writing-a-new-file-for-every-mutant)
- [103: Why is mutant switching faster than rewriting files?](#103-why-is-mutant-switching-faster-than-rewriting-files)
- [104: How does perTest coverage analysis work internally?](#104-how-does-pertest-coverage-analysis-work-internally)
- [105: What is the cost model for a mutation run?](#105-what-is-the-cost-model-for-a-mutation-run)
- [106: How does Stryker set the timeout for each run?](#106-how-does-stryker-set-the-timeout-for-each-run)
- [107: Why is equivalence between mutants undecidable?](#107-why-is-equivalence-between-mutants-undecidable)
- [108: What are higher order mutants?](#108-what-are-higher-order-mutants)
- [109: What is mutant subsumption?](#109-what-is-mutant-subsumption)
- [110: What is mutant sampling?](#110-what-is-mutant-sampling)
- [111: How does the TypeScript checker work?](#111-how-does-the-typescript-checker-work)
- [112: How does a test runner plugin connect to Stryker?](#112-how-does-a-test-runner-plugin-connect-to-stryker)
- [113: How do you write a custom mutator?](#113-how-do-you-write-a-custom-mutator)
- [114: How do you tune Stryker for memory use?](#114-how-do-you-tune-stryker-for-memory-use)
- [115: How do you scale Stryker across many CI jobs?](#115-how-do-you-scale-stryker-across-many-ci-jobs)
- [116: How does incremental mode decide which mutants to rerun?](#116-how-does-incremental-mode-decide-which-mutants-to-rerun)
- [117: What are the risks of incremental mode?](#117-what-are-the-risks-of-incremental-mode)
- [118: Why do flaky tests cause wrong scores?](#118-why-do-flaky-tests-cause-wrong-scores)
- [119: How do you use Stryker for a shared library?](#119-how-do-you-use-stryker-for-a-shared-library)
- [120: How do you handle code that depends on the time or random numbers?](#120-how-do-you-handle-code-that-depends-on-the-time-or-random-numbers)
- [121: How do you test code that uses environment variables with mutation testing?](#121-how-do-you-test-code-that-uses-environment-variables-with-mutation-testing)
- [122: How does mutation testing relate to security testing?](#122-how-does-mutation-testing-relate-to-security-testing)
- [123: What are the security concerns when you run Stryker in CI?](#123-what-are-the-security-concerns-when-you-run-stryker-in-ci)
- [124: How does mutation testing differ from fuzzing?](#124-how-does-mutation-testing-differ-from-fuzzing)
- [125: What are the main limitations of mutation testing in JavaScript?](#125-what-are-the-main-limitations-of-mutation-testing-in-javascript)
- [126: How do you introduce mutation testing to a team that has never used it?](#126-how-do-you-introduce-mutation-testing-to-a-team-that-has-never-used-it)
- [127: What would you do if the mutation score dropped after a refactor?](#127-what-would-you-do-if-the-mutation-score-dropped-after-a-refactor)
- [128: How do you handle a CI run that times out on a large repository?](#128-how-do-you-handle-a-ci-run-that-times-out-on-a-large-repository)
- [129: A team wants a score of 100 percent. How do you respond?](#129-a-team-wants-a-score-of-100-percent-how-do-you-respond)
- [130: A module has passing tests but all its mutants survive. What do you do?](#130-a-module-has-passing-tests-but-all-its-mutants-survive-what-do-you-do)
- [131: How would you design a rollout plan for mutation testing in a company?](#131-how-would-you-design-a-rollout-plan-for-mutation-testing-in-a-company)
- [132: How do you prevent people from gaming the mutation score?](#132-how-do-you-prevent-people-from-gaming-the-mutation-score)
- [133: How do you set up a baseline for legacy code?](#133-how-do-you-set-up-a-baseline-for-legacy-code)
- [134: How do you handle dead code in mutation testing?](#134-how-do-you-handle-dead-code-in-mutation-testing)
- [135: How do you handle feature flags in mutation testing?](#135-how-do-you-handle-feature-flags-in-mutation-testing)
- [136: How do you deal with a mutant in code that is hard to test?](#136-how-do-you-deal-with-a-mutant-in-code-that-is-hard-to-test)
- [137: Why should mutation testing focus on changed code in pull requests?](#137-why-should-mutation-testing-focus-on-changed-code-in-pull-requests)
- [138: How do you choose which mutators to keep turned on?](#138-how-do-you-choose-which-mutators-to-keep-turned-on)
- [139: How do you check that a mutation test result is trustworthy?](#139-how-do-you-check-that-a-mutation-test-result-is-trustworthy)
- [140: What should you look for in the dashboard trend?](#140-what-should-you-look-for-in-the-dashboard-trend)
- [141: How do type-only changes affect mutation testing?](#141-how-do-type-only-changes-affect-mutation-testing)
- [142: How do you prioritize survivors when there are too many to fix?](#142-how-do-you-prioritize-survivors-when-there-are-too-many-to-fix)
- [143: How do you estimate the time a mutation run will take?](#143-how-do-you-estimate-the-time-a-mutation-run-will-take)
- [144: When should you not use mutation testing?](#144-when-should-you-not-use-mutation-testing)
- [145: How does StrykerJS compare with other mutation testing tools?](#145-how-does-strykerjs-compare-with-other-mutation-testing-tools)
- [146: A test suite passes, but a mutant survives in a function that the tests call. How do you investigate?](#146-a-test-suite-passes-but-a-mutant-survives-in-a-function-that-the-tests-call-how-do-you-investigate)
- [147: How would you design a mutation testing setup for a large monorepo with many teams?](#147-how-would-you-design-a-mutation-testing-setup-for-a-large-monorepo-with-many-teams)
- [148: How do you handle a mutant that is only killed by a slow end-to-end test?](#148-how-do-you-handle-a-mutant-that-is-only-killed-by-a-slow-end-to-end-test)
- [149: How do you explain the value of a mutation score to a manager?](#149-how-do-you-explain-the-value-of-a-mutation-score-to-a-manager)
- [150: What are the most important things to remember about mutation testing with StrykerJS?](#150-what-are-the-most-important-things-to-remember-about-mutation-testing-with-strykerjs)

---

# Easy Questions (1-50)

## 1: What is mutation testing?

Mutation testing checks how good your tests are. The tool makes small changes to your source code, one at a time, and runs your tests after each change. If the tests still pass, the tests did not notice the change, and that points to a gap in the test suite.

Code coverage only tells you which lines ran. Mutation testing tells you whether the tests would catch a wrong result on those lines.

## 2: What is a mutant?

A mutant is a copy of your code with one small change in it. For example, a `+` becomes a `-`, or a `<` becomes a `<=`. Each mutant represents a bug that a developer could make by accident.

A good test suite fails when it runs against a mutant. If it does not fail, the mutant survived.

## 3: What is StrykerJS?

StrykerJS is the JavaScript and TypeScript version of Stryker, an open source mutation testing framework. It creates mutants from your source files, runs your tests against each one, and reports the results. It works with test runners such as Jest, Vitest and Mocha, and it can also run any command that exits with a code.

## 4: How do you install StrykerJS in a project?

Install the core package and the plugin for your test runner as dev dependencies. Then run the init command to create a config file.

```bash
npm install --save-dev @stryker-mutator/core @stryker-mutator/vitest-runner
npx stryker init
```

The `init` command asks a few questions and writes a `stryker.config.mjs` file for you.

## 5: What is a mutation score?

The mutation score is the share of mutants that your tests detected. It is a percentage. A score of 80 means that the tests caught 80 out of every 100 mutants.

Stryker calculates it as detected divided by the total number of mutants that were tested. Detected means killed or timed out, and undetected means survived or had no coverage.

## 6: What is a killed mutant?

A killed mutant is a mutant where at least one test failed while the mutant was active. This is the result you want. It means the test suite noticed the change in behavior.

## 7: What is a survived mutant?

A survived mutant is a mutant where all tests passed while the mutant was active. The tests did not notice the change, so the test suite has a gap. A survived mutant is a hint to add a test with a better assertion.

## 8: What is a no coverage mutant?

A no coverage mutant is a mutant in code that no test runs. Stryker does not need to run the tests for it, because no test can ever fail because of it. It counts as undetected, the same as a survived mutant, so the fix is to add a test that reaches the code.

## 9: What is a timeout mutant?

A timeout mutant is a mutant where the test run took much longer than normal. This often happens when a mutant creates an infinite loop, for example by changing a loop condition. Stryker stops the run and counts the mutant as detected, because the change broke the code in a visible way.

## 10: What is an equivalent mutant?

An equivalent mutant is a mutant that changes the code but not its behavior. For example, changing `x * 1` to `x / 1` gives the same result for every input. No test can kill an equivalent mutant, so it will survive. Stryker does not detect equivalent mutants by itself, so a person has to review the survivors and decide.

## 11: What is a mutator?

A mutator is a rule that decides how to change the code. Each mutator knows one kind of change, such as swapping an operator or changing a boolean value. Stryker runs many mutators on your code to build the full list of mutants.

## 12: What are some common mutators?

Here are some examples of mutators in StrykerJS:

- Arithmetic operator: changes `+` to `-`, `*` to `/` and so on.
- Equality operator: changes `===` to `!==`.
- Conditional expression: changes the test in an `if` or ternary to `true` or `false`.
- Logical operator: changes `&&` to `||`.
- Boolean literal: changes `true` to `false`.
- String literal: changes a string to an empty string.
- Block statement: removes the body of a function or block.

## 13: How do you run Stryker?

Run the stryker command through npx from the project root. Stryker reads its config file, mutates the files you selected, and prints a report.

```bash
npx stryker run
```

## 14: What does the mutate option do?

The mutate option lists the files that Stryker is allowed to change. Files outside this list are still loaded when tests import them, but Stryker does not create mutants in them. A common setting is to include all source files and exclude the test files.

```js
// stryker.config.mjs
export default {
  mutate: ["src/**/*.js", "!src/**/*.test.js"],
};
```

## 15: What is the Stryker config file?

The config file is where you set the options for a Stryker run. Stryker looks for a file named `stryker.config.mjs` in the project root by default. You can also use other supported file names, such as `stryker.config.json`. Most teams keep the file in the repository, so every developer and the CI server run Stryker with the same settings.

## 16: What is a test runner in Stryker?

A test runner is the tool that runs your tests for each mutant. Stryker needs to know which one you use. The testRunner option takes a name like `jest`, `vitest`, `mocha` or `command`. Each runner has its own plugin package that you install separately.

## 17: What is a checker in Stryker?

A checker is a plugin that checks a mutant before the tests run. If the checker says the mutant is invalid, for example because it fails to compile, Stryker skips the test run for that mutant. The most common checker is the TypeScript checker, which is set with the checkers option.

## 18: Why does Stryker run the tests before it creates mutants?

Stryker runs the tests once with no changes first. This is called the initial test run. If the tests fail at this point, Stryker stops, because a failing suite gives no useful results. The initial run also records how long the tests take, which Stryker uses to set timeouts for the mutant runs.

## 19: What is the difference between a survived mutant and a no coverage mutant?

Both count as undetected, and both point to missing tests. A survived mutant is in code that a test runs, but the test did not check the result. A no coverage mutant is in code that no test runs at all. The fix for the first is a better assertion. The fix for the second is a test that calls the code.

## 20: What do the thresholds options do?

The thresholds option sets score levels for the report. It has three values: high, low and break. The high and low values decide the color of the score in the report. The break value sets the minimum score that the run must reach, and Stryker exits with an error if the score falls below it.

## 21: What is the default high threshold?

The default high threshold is 80, and the default low threshold is 60. A score at or above 80 is shown as good. A score below 60 is shown as dangerous, and a score in between is shown as a warning.

## 22: What is the break threshold used for?

The break threshold is the minimum score that the run must reach. If the score is below it, Stryker exits with a non zero code. This lets you fail a CI build when the test quality drops. The default value is null, which means the run never fails because of the score.

## 23: What is a compile error mutant?

A compile error mutant is a mutant that does not parse or compile. For example, a mutation might leave a syntax error behind. Stryker does not count these mutants in the score, because they say nothing about the tests. The TypeScript checker helps here, because it removes most of the invalid mutants before the tests run.

## 24: What is a runtime error mutant?

A runtime error mutant is a mutant where the code throws an error while the tests run, for example because a variable is now undefined. Stryker reports these separately and leaves them out of the score. If a lot of mutants show runtime errors, check your test setup or the mutators you have turned on.

## 25: What are reporters in Stryker?

Reporters control how Stryker shows the results. The clear-text reporter prints a short table in the terminal. The progress reporter shows a live progress bar while the run is going. The html reporter writes a report file that you can open in a browser. You set them with the reporters option.

## 26: What does the HTML report show?

The HTML report shows each file, the mutants in it and their status. You can click a mutant to see the code change in a diff view. This is the best place to start when you want to know why a mutant survived.

## 27: Why are mutation tests slower than normal tests?

Stryker runs your whole test suite, or part of it, once for every mutant. A project with 2,000 mutants and a test suite that takes 10 seconds can take hours to finish. This is why most teams use coverage data, incremental mode and a narrow mutate option to keep the run time down.

## 28: How do you limit Stryker to certain files?

You can change the mutate option in the config file, or pass a glob on the command line with the mutate flag. Narrowing the scope is the easiest way to make a run faster when you are checking one module.

```bash
npx stryker run --mutate "src/cart/**/*.js"
```

## 29: What is the difference between a mutation score and code coverage?

Code coverage counts the lines or branches that tests execute. Mutation score counts the bugs that tests detect when the code is changed. A project can have 100 percent coverage and still have a low mutation score, because the tests run the code without checking the results.

## 30: What is the concurrency option?

The concurrency option sets how many test runs Stryker does at the same time. Each run uses a separate worker with its own copy of the project. The default is based on your CPU core count. A higher value makes the run faster, but it also uses more memory and CPU.

## 31: What is the sandbox in Stryker?

The sandbox is a temporary copy of your project that Stryker builds for the mutation run. Stryker changes files in the sandbox, not in your real source folder. This is why your working files stay safe while the mutants run.

## 32: What does the incremental option do?

Incremental mode saves the results of each run to a file. The next run reads that file and only tests mutants that are new or whose code has changed. Stryker reuses the old results for the rest. You turn it on with the incremental option or the incremental flag.

```bash
npx stryker run --incremental
```

## 33: Which languages does StrykerJS support?

StrykerJS works with JavaScript and TypeScript code. It supports the common test runners for the Node.js and browser ecosystems. Because the command test runner can run any shell command, you can use Stryker with many other setups as well, but the mutators work on the JavaScript and TypeScript syntax.

## 34: What is the command test runner?

The command test runner runs a shell command for each mutant, and it counts a mutant as killed when the command exits with a non zero code. It is the fallback when there is no plugin for your test runner. You set it with the commandRunner option.

```js
// stryker.config.mjs
export default {
  testRunner: "command",
  commandRunner: {
    command: "npm test",
  },
};
```

## 35: How do you ignore a file on purpose?

Use the ignorePatterns option to list files that Stryker should not copy to the sandbox. Use the mutate option when you only want to skip mutating a file, but still need it loaded for the tests.

## 36: What is the difference between the mutate and ignorePatterns options?

The mutate option controls which files get mutants. The ignorePatterns option controls which files are copied into the sandbox at all. A generated file that tests never import can go in ignorePatterns, while a helper file that tests need should stay out of ignorePatterns and be excluded only from mutate.

## 37: What is the initial test run used for?

The initial test run checks that the tests pass without any mutants. Stryker uses its results for two things: it stops the process if the tests already fail, and it measures the run time to set the timeouts for the mutants.

## 38: Why should a mutation test run be part of your workflow?

It gives you a clear view of which bugs your tests would miss. It is most useful for business logic, such as pricing rules, validation and permission checks. Running it on every change would be too slow for most projects, so most teams run it on a schedule or on the code they changed.

## 39: What does the timeout mean for a mutant?

When a mutant runs longer than the allowed time, Stryker stops it and marks it as a timeout. The allowed time is based on the initial test run, so a slow test suite gets a longer limit. The mutant counts as detected, because the change broke the program in a visible way.

## 40: What does the tsconfigFile option do?

The tsconfigFile option tells Stryker which TypeScript config file to use. Stryker rewrites the paths in it for the sandbox, so the TypeScript checker can read the right settings. The default is `tsconfig.json` in the project root.

## 41: Why would a TypeScript mutant fail to compile?

A mutant can break the types in your code. For example, changing a return value from a number to a string can make a typed function invalid. Without the TypeScript checker, Stryker would run the tests for these mutants and waste time. With the checker, these mutants are removed early.

## 42: Can mutation testing find bugs in code that has no tests?

Not directly. Code with no tests gets no coverage mutants, and Stryker reports them as undetected. This is useful, because it shows you exactly which code has no tests yet, but mutation testing does not write the tests for you.

## 43: What exit code does Stryker return when the score is below the break threshold?

Stryker returns exit code 1 when the score is below the break threshold. This makes a CI job fail. If the break value is null, Stryker returns exit code 0 even when the score is low.

## 44: What does the initial run count as in the mutant count?

The initial run is not a mutant. It is only a check of the test suite before the mutants run. The mutant count in the report only includes the mutants that Stryker created from your code.

## 45: Why should you not try to fix every survived mutant?

Some survivors are equivalent mutants, so no test can kill them. Others are in code that does not matter, such as log messages. Chasing every survivor wastes time and can lead to tests that check details without a clear purpose. Start with the survivors in business logic and treat the rest as a review step.

## 46: What is a good first step when you start with mutation testing?

Pick one module that has clear rules, such as a pricing function or a validator. Run Stryker on that module only, read the survived mutants in the HTML report, and write tests that kill the ones that matter. Once the team understands the output, you can widen the scope.

## 47: What is the difference between killed and detected?

Killed is a single status for a mutant where a test failed. Detected is a group of statuses that includes killed and timeout. The mutation score uses detected, not killed, so a timeout counts toward the score.

## 48: Can you use Stryker with an existing Jest project?

Yes. Install the Jest runner plugin, set the testRunner option to jest, and run Stryker from the project root. Stryker uses your existing Jest setup, so tests that already pass in Jest will run for each mutant.

## 49: How do you know that Stryker is running correctly?

Check that the initial test run passes and that the report shows mutants in the files you expected. If the report shows zero mutants or every mutant as a compile error, your mutate option or your checker setup probably needs a change.

## 50: What is the main benefit of mutation testing for a team?

It shows where the test suite is weak, in a way that line coverage cannot. It gives the team a clear number to track and a list of exact code changes to think about. The team learns to write tests that check results, not just tests that run the code.

# Moderate Questions (51-100)

## 51: How do you set up Stryker with Jest?

Install the Jest runner plugin next to the core package, then point the testRunner option at jest.

```bash
npm install --save-dev @stryker-mutator/jest-runner
```

```js
// stryker.config.mjs
export default {
  testRunner: "jest",
  mutate: ["src/**/*.js", "!src/**/*.test.js"],
};
```

## 52: How do you set up Stryker with Vitest?

Install the Vitest runner plugin, then set testRunner to vitest. Stryker reads your existing Vitest setup, so the tests run the same way they do in your normal test command.

```bash
npm install --save-dev @stryker-mutator/vitest-runner
```

```js
// stryker.config.mjs
export default {
  testRunner: "vitest",
};
```

## 53: How do you set up Stryker with Mocha?

Install the Mocha runner plugin and set testRunner to mocha. Stryker loads the Mocha setup in your project, so keep your Mocha config file in the project root where Mocha can find it.

```bash
npm install --save-dev @stryker-mutator/mocha-runner
```

## 54: How do you turn on the TypeScript checker?

Install the TypeScript checker plugin, then add typescript to the checkers list. Stryker will check each mutant with the TypeScript compiler before it runs the tests.

```bash
npm install --save-dev @stryker-mutator/typescript-checker
```

```js
// stryker.config.mjs
export default {
  testRunner: "vitest",
  checkers: ["typescript"],
  tsconfigFile: "tsconfig.json",
};
```

## 55: Why use the TypeScript checker?

Without it, many mutants produce code that does not compile. Stryker would still run the full test suite for each of them, which wastes time and gives no useful signal. The checker removes these mutants early, so the test runs go to mutants that can actually change behavior.

## 56: What does a typical StrykerJS config look like?

A typical config sets the test runner, the files to mutate, the checker, the thresholds and the reporters. Here is an example that you could use as a starting point.

```js
// stryker.config.mjs
export default {
  testRunner: "vitest",
  checkers: ["typescript"],
  tsconfigFile: "tsconfig.json",
  mutate: ["src/**/*.ts", "!src/**/*.test.ts"],
  reporters: ["clear-text", "progress", "html"],
  coverageAnalysis: "perTest",
  thresholds: {
    high: 80,
    low: 60,
    break: 70,
  },
};
```

## 57: How do you exclude test files from mutation?

Add a negated pattern to the mutate option. A pattern that starts with an exclamation mark removes matching files from the list. Make sure the pattern also matches your test naming style, such as `.spec.ts` or files in a `__tests__` folder.

```js
// stryker.config.mjs
export default {
  mutate: ["src/**/*.ts", "!src/**/*.spec.ts", "!src/**/__tests__/**"],
};
```

## 58: How do you turn on incremental mode in a config file?

Set incremental to true. Stryker will then store the results in the incremental file and reuse them on the next run.

```js
// stryker.config.mjs
export default {
  incremental: true,
  incrementalFile: "reports/stryker-incremental.json",
};
```

## 59: How do you reset incremental results?

Delete the incremental file, then run Stryker again. The next run has no old results to reuse, so it tests every mutant and writes a new file. Teams often do this after a big refactor or when the test runner setup changes.

## 60: How do you set thresholds?

Put the thresholds object in the config. The high and low values control how the report colors the score. The break value controls whether the run passes.

```js
// stryker.config.mjs
export default {
  thresholds: {
    high: 85,
    low: 65,
    break: 75,
  },
};
```

## 61: How do you make CI fail when the score drops?

Set the break threshold to the minimum score you accept. When the score is lower, Stryker exits with code 1, and the CI job fails. Use an environment variable so the local runs stay quiet while CI enforces the rule.

```js
// stryker.config.mjs
export default {
  thresholds: {
    high: 80,
    low: 60,
    break: process.env.CI ? 75 : null,
  },
};
```

## 62: How do you run Stryker in a CI pipeline?

Install the dependencies, then run the stryker command in a job step. Save the HTML report as a build artifact, so the team can open it when the job fails. Use incremental mode with a cached incremental file if the suite is large.

```bash
npm ci
npx stryker run --incremental
```

Your CI tool needs a step that saves the `reports` folder as an artifact. Each CI system has its own way to do this.

## 63: How do you send results to the Stryker dashboard?

The dashboard is a web service that keeps mutation reports over time. Add the dashboard reporter to the reporters list, set the project and version in the dashboard options, and give the API key through the environment. Check the current docs for the exact key names, since the dashboard options change between releases.

```js
// stryker.config.mjs
export default {
  reporters: ["clear-text", "dashboard"],
  dashboard: {
    project: "github.com/your-org/your-repo",
    version: "main",
  },
};
```

## 64: How do you make a Stryker run faster?

Narrow the mutate option to the code that changed. Turn on incremental mode so old results get reused. Keep the coverage analysis set to perTest, so each mutant only runs the tests that reach it. Raise the concurrency if the machine has spare cores and enough memory.

## 65: What does coverageAnalysis perTest do?

With perTest, Stryker first records which tests run which lines. For each mutant, it then runs only the tests that reach that code. This cuts the number of test runs a lot. Mutants with no test that reaches them are reported as no coverage, without running any tests.

## 66: What does coverageAnalysis off mean?

With off, Stryker runs the full test suite for every mutant. It does not use any coverage data. This is slower, but it can help in rare cases where the coverage data is not accurate, for example when tests load code in a way that the recording does not catch.

## 67: How does Stryker set the timeout for a mutant?

Stryker uses the time of the initial test run as the base. The allowed time is the base multiplied by the timeoutFactor, plus the timeoutMS value. The default for timeoutFactor is 1.5, and the default for timeoutMS is 5000 milliseconds. If your tests are slow and the timeouts happen too often, increase these values.

```js
// stryker.config.mjs
export default {
  timeoutFactor: 2,
  timeoutMS: 10000,
};
```

## 68: How do you exclude a mutator?

Use the mutator.excludedMutations option. List the mutator names you want to skip. Use the names from the mutator list in the Stryker docs, since the names are case sensitive and can change between major releases.

```js
// stryker.config.mjs
export default {
  mutator: {
    excludedMutations: ["StringLiteral"],
  },
};
```

## 69: How do you ignore one mutant on purpose?

Add a Stryker comment above the line. The comment tells Stryker to skip the mutants on that line, or on the next line, for the mutator you name. Add a short reason in the comment, so the next developer knows why the mutant was ignored.

```js
// Stryker disable next-line StringLiteral: log text does not matter for this rule
console.log("checking cart");
```

## 70: What is the difference between clear-text and progress reporters?

The clear-text reporter prints a summary table at the end of the run. It is the one you read in the terminal to see the score. The progress reporter shows a live bar with the running count of mutants and their status. Use progress when you run Stryker by hand, and clear-text when you want clean logs in CI.

## 71: How do you run Stryker on only the files that changed?

Get the list of changed files from git, then pass the source files to the mutate option through a small script that writes the config, or pass them on the command line. Incremental mode is another option, because it skips mutants whose code has not changed since the last run.

## 72: What is a Stryker plugin?

A plugin is a Node package that extends Stryker. Test runners, checkers, reporters and mutators can all be plugins. Stryker loads the plugins that match the `@stryker-mutator/*` pattern by default. You can add your own with the plugins option.

## 73: How do you use Stryker with a test runner that Stryker does not support?

Use the command test runner. Stryker runs your command for each mutant, and a non zero exit code counts as killed. This works with runners such as Playwright or a custom script, but it is slow, because each mutant starts the full command.

## 74: How do you find out why a mutant survived?

Open the HTML report and look at the mutant diff. Read the tests that reach the line, and ask what result would change if the code worked wrong in the way the diff shows. Then write a test that checks that result. Run Stryker again on the file, and the mutant should now be killed.

## 75: Why do error handling branches often have survivors?

Most tests check the happy path. The catch blocks and error checks run only when a test sends bad input or forces a failure, so the mutants in those branches often survive. Add tests that trigger each error path and check the error type, the message or the result.

## 76: How do you kill a conditional boundary mutant?

A boundary mutant changes `<` to `<=` or `>` to `>=`. To kill it, test the exact boundary value, not only values far from it. For example, if the rule is "orders of 100 or more get a discount," test 99, 100 and 101.

```js
// src/discount.js
export function discountFor(total) {
  return total >= 100 ? 0.1 : 0;
}

// test
expect(discountFor(99)).toBe(0);
expect(discountFor(100)).toBe(0.1);
```

## 77: How do you kill an arithmetic mutant?

An arithmetic mutant swaps an operator such as `+` for `-`. A test kills it when the expected result uses a value where the two operators give different answers. Use inputs that are not zero and not equal, because zero and equal values can make two operators give the same result.

## 78: What mutation score do teams usually target?

There is no single right number. Many teams start around 60 to 70 percent on older code, and aim for 80 percent or more on core business logic. A score of 100 percent is rarely worth the effort on the whole codebase, because equivalent mutants and trivial code will always survive.

## 79: How does Stryker work with async code?

Stryker runs the tests the same way it does for sync code. The important part is that your tests wait for the async work to finish. If a test does not await a promise, the failure may happen after the test has ended, and the mutant can survive even though the code is wrong.

```js
// Weak: the assertion may run after the test finishes
test("saves the order", () => {
  saveOrder({ id: 1 }).then((result) => {
    expect(result.ok).toBe(true);
  });
});

// Better: the test waits for the promise
test("saves the order", async () => {
  const result = await saveOrder({ id: 1 });
  expect(result.ok).toBe(true);
});
```

## 80: Why does a test that only checks "does not throw" let mutants survive?

A "does not throw" test passes whenever the code runs without an error. Many mutants change the result but not the error behavior, so they survive. Add checks on the returned value or on the side effects, such as a saved record or a sent message.

## 81: How do you use Stryker in a monorepo?

Run Stryker inside each package that has its own tests, and give each package its own config file. Each package then uses its own test runner and mutate paths. This keeps the runs small and avoids mixing settings across packages that use different test setups.

## 82: How do you run Stryker with a config file that has a different name?

Pass the config file path as an argument to the run command. Stryker uses that file instead of looking for the default name.

```bash
npx stryker run stryker.ci.mjs
```

## 83: How do you make mutation tests work with a TypeScript path alias?

The TypeScript checker reads your tsconfig, so the path aliases must be set there. Stryker rewrites the tsconfig paths for the sandbox, but the aliases must still resolve. Check that the test runner also knows the same aliases, for example through a module name mapper in Jest or an alias in the Vitest config.

## 84: What are flaky tests, and why do they matter for Stryker?

A flaky test passes or fails by chance, even when the code has not changed. During a mutation run, a flaky test can kill a mutant by accident, which makes the report look better than the tests really are. It can also cause random timeouts. Fix or remove flaky tests before you trust the score.

## 85: How do you use mutation testing to find weak tests?

Look for files where the score is low but the coverage is high. Those files have tests that run the code without checking the results. Also look for tests that never kill any mutant. They may have assertions that always pass, or they may check only the type of the result.

## 86: Which mutants survive most often?

Boundary mutants, logging text, default values and branches in error handling often survive. Simple boolean changes in code that has no tests also survive, because no test checks them at all. Survivors in these areas are a good place to look for missing tests.

## 87: How do you handle a survived mutant in generated code?

Exclude generated files from the mutate option. Mutants in generated code change when the generator runs, so they waste time and the fixes do not last. Test the generator or the code that uses the generated output instead.

## 88: How do you use Stryker before a pull request is merged?

Run Stryker on the files the pull request changed. Look at the report for the changed code only, and add tests for survivors in new logic. Keep the run short, so it stays useful for the developer while they are still working on the change.

## 89: Can you set a different break threshold for each package?

Yes. In a monorepo, each package can have its own config file with its own thresholds. This is useful when one package has strong tests and another is still being improved. Give each package a break value that matches its current score, and raise it as the tests get better.

## 90: How do you track the mutation score over time?

Use the dashboard reporter, or save the JSON report from each CI run and compare the score over time. A stable score with a growing codebase is a good sign. A score that drops after a big change means new code is not well tested.

## 91: What does a mutation score of 100 percent mean?

It means every mutant that Stryker created was detected, either killed or timed out. It does not mean the code has no bugs. Mutation testing only checks against the kinds of changes that the mutators make. A bug outside those changes can still get through.

## 92: How do you write a test that kills a boolean literal mutant?

A boolean literal mutant changes `true` to `false` or the other way around. A test kills it when the result changes with the value. If a function returns a flag, check the flag value in each case, not only that the function returns something.

## 93: How do you write a test that kills a logical operator mutant?

A logical mutant changes `&&` to `||` or the other way around. Use inputs where one side is true and the other is false. A test that uses only inputs where both sides are true will not catch the change.

```js
// src/access.js
export function canEdit(user, doc) {
  return user.isAdmin && doc.locked === false;
}

// test: mixes true and false on each side
expect(canEdit({ isAdmin: true }, { locked: false })).toBe(true);
expect(canEdit({ isAdmin: false }, { locked: false })).toBe(false);
expect(canEdit({ isAdmin: true }, { locked: true })).toBe(false);
```

## 94: How do you test a function that uses a default value?

A default value mutant changes or removes the default. Call the function once without the argument, and check the result that depends on the default. Then call it with a value, and check that the value is used instead.

## 95: How do mocks affect the mutation score?

Mocks can hide mutations. If a test mocks the function that the code calls, a change inside the real function has no effect on the test. Stryker will show those mutants as survived. Use mocks for things that are slow or external, and let real code run where the logic matters.

## 96: How does Stryker handle files that tests import but that are not mutated?

Those files are copied into the sandbox and loaded normally. Your tests can use them, but Stryker does not change them. A helper that holds business logic should be mutated, so keep it in the mutate list.

## 97: How do you run a single mutant or a small set for debugging?

Narrow the mutate option to one file, and turn off the other reporters. Use the HTML report to find the mutant, then write the test that kills it. Once the test passes, run the full file again to confirm the score.

## 98: How should a team use a mutation score in code review?

Use it as a signal, not a gate for every change. A reviewer can ask for tests when a survivor is in new business logic. Avoid rules like "every file must hit 90 percent" because they push people to write tests that check nothing useful.

## 99: What is the difference between mutation testing and property-based testing?

Mutation testing changes the code and checks whether the tests fail. Property-based testing generates many inputs and checks that a rule holds for each one. They work well together. A property test can kill mutants that a few hand-written examples miss.

## 100: How do you set up Stryker for a React project?

Use the Jest or Vitest runner, depending on your test setup, and include the component files in the mutate list. Test the rendered output with a testing library, and check text, roles and events. Mutants in render logic only die when a test checks the rendered result, so a test that only renders the component will leave many survivors.

# Advanced Questions (101-150)

## 101: How does StrykerJS run a mutation test from start to finish?

Stryker first reads the config and runs the initial test run to check the suite. It then parses each file in the mutate list into a syntax tree, applies the mutators to find possible changes, and builds the mutant list. For each mutant, it uses the coverage data to pick the tests to run, runs them in a worker, and records the result. At the end, it collects all results and writes the reports.

## 102: How does Stryker avoid writing a new file for every mutant?

Stryker instruments the code once. It wraps each mutated spot in a check against a global value that holds the id of the active mutant. For each mutant, the worker only sets that global value, so the original code runs with the mutated branch. This is much faster than writing and compiling a new copy of the files for each mutant.

## 103: Why is mutant switching faster than rewriting files?

Rewriting files means the disk, the bundler and the module loader work for every mutant. Switching a global value costs almost nothing. A worker can run thousands of mutants without touching the file system, so the time goes into the tests, not the setup.

## 104: How does perTest coverage analysis work internally?

During the initial run, Stryker records which tests reach which mutated code. This map links each mutant to a list of tests. When it runs a mutant, it only runs the tests on that list. A mutant with an empty list is marked as no coverage, and no test run happens for it.

## 105: What is the cost model for a mutation run?

The rough cost is the number of mutants times the average time of the selected tests, divided by the number of workers. Coverage analysis lowers the number of tests per mutant. Incremental mode lowers the number of mutants. Both matter, but the test suite speed matters most, because the cost grows with it.

## 106: How does Stryker set the timeout for each run?

The timeout comes from the initial run time. Stryker multiplies that time by the timeoutFactor and adds the timeoutMS value. A slow test or a heavy setup can push the limit up. A timeout is only useful if the base time is stable, so noisy CI machines can produce false timeouts.

## 107: Why is equivalence between mutants undecidable?

Deciding if two programs always behave the same is an undecidable problem in general. A tool cannot prove a mutant is equivalent for every possible input. That is why equivalent mutants are a manual task. Heuristics can catch simple cases, such as a change to dead code, but they cannot catch every one.

## 108: What are higher order mutants?

A first order mutant changes the code once. A higher order mutant combines two or more changes in one mutant. Higher order mutants can model complex bugs, but the number of possible combinations grows fast. Most tools, including StrykerJS, use first order mutants by default.

## 109: What is mutant subsumption?

Subsumption means that if a test kills one mutant, it also kills another mutant that it implies. Some research tools use this idea to remove redundant mutants before they run. The benefit is fewer runs. The cost is that the analysis is complex, and a subsumed mutant may still show a gap that the report would have shown.

## 110: What is mutant sampling?

Sampling means choosing a random subset of mutants and testing only those. It gives a fast estimate of the score. The trade-off is accuracy, because a small sample can miss weak spots. Sampling is useful for very large codebases, where a full run would take too long for every commit.

## 111: How does the TypeScript checker work?

The checker uses the TypeScript compiler to check the mutated code before the tests run. If the compiler reports a type error, Stryker skips the mutant. The checker runs for each mutant, so it adds time. On large projects, the time saved by skipping invalid mutants is usually bigger than the cost of checking.

## 112: How does a test runner plugin connect to Stryker?

A runner plugin implements a small interface. Stryker calls it to start the runner, run the initial test pass, run each mutant with the right active mutant id, and shut down the runner at the end. The plugin is responsible for telling Stryker which tests passed or failed, and for reporting timeouts.

## 113: How do you write a custom mutator?

A mutator plugin is a Node package that exports a name and a way to find nodes in the syntax tree that can be changed. For each node, it returns one or more replacements. The mutator must produce valid code, or the checker must catch it. Keep each custom mutator small and test it on sample code, so you can see exactly what it changes.

## 114: How do you tune Stryker for memory use?

Each worker holds a copy of the project and the test runner. More workers use more memory, so lower the concurrency on a small CI machine. Keep the mutate list narrow, and exclude large generated folders with ignorePatterns, so each worker copies less data.

## 115: How do you scale Stryker across many CI jobs?

Split the project into packages or folders, and give each job its own config and its own mutate list. Run the jobs in parallel and collect the reports at the end. Use a cache for the incremental file, so each job reuses the results from the last run on its own files.

## 116: How does incremental mode decide which mutants to rerun?

Stryker saves the result of each mutant in the incremental file, together with enough information about the code and the tests to tell whether anything changed. On the next run, it checks each mutant against the saved data. If the code and the tests that matter have not changed, it reuses the old result. A change to a test file can make the results of the mutants that test covers run again.

## 117: What are the risks of incremental mode?

The main risk is stale results. If a change outside the mutated code affects behavior, such as a config file or an environment value, the old result can be reused even though it no longer applies. Run a full mutation run on a schedule, such as nightly, to catch those cases.

## 118: Why do flaky tests cause wrong scores?

A flaky test can fail for one mutant by chance, which marks that mutant as killed. It can also pass by chance, which marks a real killer as a survivor. Both make the score noisy. Run the suite several times without mutants to find flaky tests before you start a mutation run.

## 119: How do you use Stryker for a shared library?

Run Stryker against the public behavior of the library. Test the exports the way users call them, and include edge cases in the public API. Mutants in internal helpers should be killed through the public API, so the tests do not need to know the internal structure.

## 120: How do you handle code that depends on the time or random numbers?

Inject the clock and the random source. A function that calls the real clock inside itself is hard to test with exact values, so mutants in its logic often survive. When the time comes from a parameter, tests can pass fixed values and check the exact result.

## 121: How do you test code that uses environment variables with mutation testing?

Set the environment values in the test, and restore them after each test. Mutants that change an environment check need a test that sets the value to each branch. If a test leaves a value set, another test can change its result, which makes the run unreliable.

## 122: How does mutation testing relate to security testing?

Mutation testing can show that tests miss a change in an access check, such as a flipped role test. It does not look for attacks, such as injection or broken authentication. Use it as a way to check that security tests really assert the decision, alongside security tools that look for known flaws.

## 123: What are the security concerns when you run Stryker in CI?

Stryker runs your tests and any code they import, so a pull request from an untrusted author can run arbitrary code in your CI environment. Keep secrets out of the job for untrusted pull requests, and set the dashboard key only on trusted branches. Treat the test command as code that can be changed by anyone with write access.

## 124: How does mutation testing differ from fuzzing?

Fuzzing feeds random or guided inputs to the program and looks for crashes or broken invariants. Mutation testing changes the program and checks if the tests notice. Fuzzing finds bugs in the code, while mutation testing finds gaps in the tests. Both can be used together.

## 125: What are the main limitations of mutation testing in JavaScript?

The run time is the biggest problem, because each mutant needs a test run. Equivalent mutants add manual review work. Tests with side effects, shared state or flaky timing make results unreliable. Mutators only cover the syntax changes they know about, so a bug in a design choice will not show up. Mutation testing is best used on focused, fast unit tests.

## 126: How do you introduce mutation testing to a team that has never used it?

Start with a small pilot on one module with clear rules. Show the team a few survivors from the HTML report, and write the tests together so they see how a survivor becomes a killed mutant. Agree on the scope and the break value before the pilot ends, and keep the first run short, so people keep using it.

## 127: What would you do if the mutation score dropped after a refactor?

First check whether the drop comes from new mutants or from lost tests. Compare the number of mutants and the list of survivors with the last run. If the refactor moved logic into new files, those files may have no tests yet. If old tests were deleted or changed to check less, restore the checks and add tests for the new paths.

## 128: How do you handle a CI run that times out on a large repository?

Look at the logs to see where the time goes. Narrow the mutate option to the changed code, turn on incremental mode with a cached file, and split the project across parallel jobs. Check that the test suite itself is not slow, because a slow suite makes every mutant slow. Set the timeouts only after the base run time is stable.

## 129: A team wants a score of 100 percent. How do you respond?

Explain that a 100 percent score is rarely worth the cost on a full codebase. Equivalent mutants and trivial code will survive, and chasing them leads to brittle tests. Suggest a target for core business logic, and a lower target for the rest. Ask the team which bugs they most fear, and aim the effort there.

## 130: A module has passing tests but all its mutants survive. What do you do?

The tests probably run the code without checking the results. Read the tests and find the assertions. If there are none, or the assertions check only that a value exists, rewrite them to check exact results for a set of inputs, including edge cases. Run Stryker on that module again, and watch the score rise as the tests start to check real behavior.

## 131: How would you design a rollout plan for mutation testing in a company?

Start with a pilot on one team and one service. Measure the run time and the number of survivors. Set the break value to the current score, so the score can only go up. Give teams a guide on reading the report, and track the score on a dashboard. Expand to more teams once the pilot shows real value and the run time is acceptable.

## 132: How do you prevent people from gaming the mutation score?

Watch for large numbers of ignore comments, and check that each one has a real reason. Review changes to the mutate list and the thresholds, because lowering them is an easy way to hide a drop. Look for tests with no assertions, or with assertions that always pass. A reviewer should read the new tests, not only the score.

## 133: How do you set up a baseline for legacy code?

Run Stryker on the legacy code once and record the score. Set the break value a little below that score, so the build passes now but fails if the score drops. Raise the break value as the team adds tests. This is called a ratchet, and it makes sure the score only moves up over time.

## 134: How do you handle dead code in mutation testing?

Dead code is code that can never run. Mutants in dead code get no coverage, so they count as undetected and lower the score. The best fix is to delete the dead code. If you cannot delete it, exclude the file from the mutate option, with a comment that says why.

## 135: How do you handle feature flags in mutation testing?

Feature flags split the code into paths that a single test run may not reach. Test each flag state in its own test, so mutants on both paths can be killed. Keep the flag values set in the test, and reset them after each test, so one test does not affect another.

## 136: How do you deal with a mutant in code that is hard to test?

First check whether the design makes it hard. A function that mixes I/O and logic is hard to test, so split the logic into a pure function and test that. If the code must stay, write a test at the highest level that reaches it, or add a documented ignore comment for the mutant with a clear reason.

## 137: Why should mutation testing focus on changed code in pull requests?

Changed code is where new bugs are most likely to be introduced. A full run on a large project can take hours, while a run on the changed files gives fast feedback. The developer can fix the survivors while the change is still fresh in their mind.

## 138: How do you choose which mutators to keep turned on?

Start with the default mutators, and read the survivors for a few weeks. If a mutator produces many equivalent mutants or noise, such as string changes in log messages, exclude it with the excludedMutations option. Keep the mutators that find real gaps, such as boundary and boolean changes.

## 139: How do you check that a mutation test result is trustworthy?

Run the full suite several times without mutants to check for flakiness. Check that the mutant count matches what you expect for the files. Spot check a few killed mutants and survivors by hand, and make sure the reasons are right. A score is only as good as the tests and the setup behind it.

## 140: What should you look for in the dashboard trend?

Look for a steady rise or a stable score. A sudden drop after a big change means the new code is not well tested. A score that rises while the code grows is a sign of a healthy suite. Also watch the number of mutants over time, because a large jump can mean the mutate list changed.

## 141: How do type-only changes affect mutation testing?

Type-only changes, such as interface declarations, produce no runtime code, so they create no mutants. The TypeScript checker still checks the types of the mutated code. A type change that causes a compile error is a sign that your types catch bugs, not that your tests do.

## 142: How do you prioritize survivors when there are too many to fix?

Rank them by risk. Survivors in money, permission and data checks come first. Next come survivors in code that changes often, and code that users touch every day. Survivors in logging, formatting or dead code come last, or get ignored with a reason.

## 143: How do you estimate the time a mutation run will take?

Measure the time of one full test run, and multiply it by the number of mutants that will be tested. Divide by the number of workers. Coverage analysis lowers the number of tests per mutant, so the real time is often much less. Use a small sample run to get a better estimate before you commit to the setup.

## 144: When should you not use mutation testing?

Skip it for code that is mostly generated, for projects whose test suite is very slow, or for UI code that relies on snapshots and manual checks. It is also a poor fit for code with many side effects, such as database writes, unless you test the logic in isolation. Use it where the logic is clear and the tests are fast.

## 145: How does StrykerJS compare with other mutation testing tools?

PIT is the most common tool for Java, and mutmut and cosmic-ray are common for Python. cargo-mutants is used for Rust. The basic idea is the same in all of them: change the code, run the tests, and count the survivors. The differences are in the mutators, the speed tricks and how well each one fits its language and test runner. For JavaScript and TypeScript, StrykerJS is the usual choice.

## 146: A test suite passes, but a mutant survives in a function that the tests call. How do you investigate?

Read the mutant diff in the report and find the input that would show the difference. Check whether the test calls the function with that input. If it does, the assertion is missing or too weak. If it does not, add a test with that input. Then run Stryker again to confirm the mutant is killed.

## 147: How would you design a mutation testing setup for a large monorepo with many teams?

Give each package its own config and test runner setup. Run Stryker in CI only for the packages that changed, and use incremental mode with a cached file for each package. Set the break value per package, and keep the team owners in charge of their own thresholds. Send the reports to a shared dashboard, so the platform team can see the trends without forcing one rule on everyone.

## 148: How do you handle a mutant that is only killed by a slow end-to-end test?

Check whether the logic can be tested in a unit test instead. Move the logic into a function that you can call with simple inputs, and test it there. If the end-to-end test is the only way to reach the code, the command runner will be slow for that mutant, so consider running that module on a separate, scheduled job.

## 149: How do you explain the value of a mutation score to a manager?

Say that the score measures how many realistic bugs the tests would catch. Show a before and after example, where a survivor led to a test that caught a real bug. Avoid presenting the score as a quality guarantee. Describe it as one signal, and say that the team uses it to decide where to spend testing effort.

## 150: What are the most important things to remember about mutation testing with StrykerJS?

Mutation testing measures the strength of your tests, not just whether code runs. The score depends on the speed and quality of the tests, so keep the tests fast and their assertions exact. Keep the scope narrow, use incremental and coverage analysis, and set thresholds that ratchet up over time. Treat survivors as a guide for new tests, and accept that some survivors are equivalent mutants that need a human decision.
