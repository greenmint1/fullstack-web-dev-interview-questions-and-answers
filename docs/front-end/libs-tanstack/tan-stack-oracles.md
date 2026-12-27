# TanStack Oracles Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions: 40 easy, 40 moderate and 40 advanced. The answers target TanStack Oracles `@tanstack/oracles` version 0.0.1, the first npm release, which is in alpha. The API may change before a stable release, so check the docs before you copy code into a project.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Oracles?](#1-what-is-tanstack-oracles)
- [2: What does "oracle" mean in this project?](#2-what-does-oracle-mean-in-this-project)
- [3: What is the status of TanStack Oracles?](#3-what-is-the-status-of-tanstack-oracles)
- [4: What npm package do you install to use TanStack Oracles?](#4-what-npm-package-do-you-install-to-use-tanstack-oracles)
- [5: Which packages must sit next to TanStack Oracles in a project?](#5-which-packages-must-sit-next-to-tanstack-oracles-in-a-project)
- [6: What is a law in TanStack Oracles?](#6-what-is-a-law-in-tanstack-oracles)
- [7: What is an authority, and why does a law need one?](#7-what-is-an-authority-and-why-does-a-law-need-one)
- [8: What do the statement, authority and limits fields of a law mean?](#8-what-do-the-statement-authority-and-limits-fields-of-a-law-mean)
- [9: How is an example test different from a property?](#9-how-is-an-example-test-different-from-a-property)
- [10: What is property-based testing?](#10-what-is-property-based-testing)
- [11: What is fast-check, and what role does it play in Oracles?](#11-what-is-fast-check-and-what-role-does-it-play-in-oracles)
- [12: Why does TanStack Oracles run on Vitest?](#12-why-does-tanstack-oracles-run-on-vitest)
- [13: What is a history?](#13-what-is-a-history)
- [14: What is an independent model?](#14-what-is-an-independent-model)
- [15: Why must the model stay simple?](#15-why-must-the-model-stay-simple)
- [16: What is a driver?](#16-what-is-a-driver)
- [17: What is an observation?](#17-what-is-an-observation)
- [18: What is a checkpoint?](#18-what-is-a-checkpoint)
- [19: What does the check function do in an oracle property?](#19-what-does-the-check-function-do-in-an-oracle-property)
- [20: What is a verdict?](#20-what-is-a-verdict)
- [21: What does pass mean?](#21-what-does-pass-mean)
- [22: What does the violation function return?](#22-what-does-the-violation-function-return)
- [23: What does the differs function do?](#23-what-does-the-differs-function-do)
- [24: What is OracleViolation?](#24-what-is-oracleviolation)
- [25: What does oracleProperty do?](#25-what-does-oracleproperty-do)
- [26: What are the main parts of one oracle property?](#26-what-are-the-main-parts-of-one-oracle-property)
- [27: What does the id field do in an oracle property?](#27-what-does-the-id-field-do-in-an-oracle-property)
- [28: What is the owns field for?](#28-what-is-the-owns-field-for)
- [29: What is the oracle-gaps command?](#29-what-is-the-oracle-gaps-command)
- [30: How do you run the gap check?](#30-how-do-you-run-the-gap-check)
- [31: Why does the seed matter?](#31-why-does-the-seed-matter)
- [32: What is a replay command?](#32-what-is-a-replay-command)
- [33: What does exit code 0 from oracle-gaps mean?](#33-what-does-exit-code-0-from-oracle-gaps-mean)
- [34: What does configureOracles do?](#34-what-does-configureoracles-do)
- [35: What is the ORACLE environment prefix for?](#35-what-is-the-oracle-environment-prefix-for)
- [36: What is shrinking?](#36-what-is-shrinking)
- [37: What is a calibration?](#37-what-is-a-calibration)
- [38: What is a gap in the Oracles sense?](#38-what-is-a-gap-in-the-oracles-sense)
- [39: What does the oracles-explore skill do?](#39-what-does-the-oracles-explore-skill-do)
- [40: What is the origin of TanStack Oracles?](#40-what-is-the-origin-of-tanstack-oracles)

### Moderate Questions (41-80)

- [41: How do you add TanStack Oracles to an existing project?](#41-how-do-you-add-tanstack-oracles-to-an-existing-project)
- [42: How do you pick the first behavior to cover?](#42-how-do-you-pick-the-first-behavior-to-cover)
- [43: What is a constructed history?](#43-what-is-a-constructed-history)
- [44: What is an enumerated history?](#44-what-is-an-enumerated-history)
- [45: When do you use a fixed history?](#45-when-do-you-use-a-fixed-history)
- [46: How do generated histories differ from fixed seeds?](#46-how-do-generated-histories-differ-from-fixed-seeds)
- [47: What are the states and measured fields in a history source?](#47-what-are-the-states-and-measured-fields-in-a-history-source)
- [48: What is a declared state?](#48-what-is-a-declared-state)
- [49: What does a calibration check for?](#49-what-does-a-calibration-check-for)
- [50: What is the difference between a corrupt function and a mutant driver in a calibration?](#50-what-is-the-difference-between-a-corrupt-function-and-a-mutant-driver-in-a-calibration)
- [51: Why should a check compare the full sequence and not just the length?](#51-why-should-a-check-compare-the-full-sequence-and-not-just-the-length)
- [52: What happens when a model throws an error?](#52-what-happens-when-a-model-throws-an-error)
- [53: What is OracleDataError?](#53-what-is-oracledataerror)
- [54: What is useOracleClock for?](#54-what-is-useoracleclock-for)
- [55: What is scheduleFrom?](#55-what-is-schedulefrom)
- [56: What does withinTurns do?](#56-what-does-withinturns-do)
- [57: What is forwardCut used for?](#57-what-is-forwardcut-used-for)
- [58: How do you limit which oracle ids are allowed?](#58-how-do-you-limit-which-oracle-ids-are-allowed)
- [59: What does the retiredVariables option do?](#59-what-does-the-retiredvariables-option-do)
- [60: What is the reached option in oracleProperty?](#60-what-is-the-reached-option-in-oracleproperty)
- [61: What does the timeout option control?](#61-what-does-the-timeout-option-control)
- [62: What does the work option do?](#62-what-does-the-work-option-do)
- [63: How does oracleRuns decide how many runs to do?](#63-how-does-oracleruns-decide-how-many-runs-to-do)
- [64: How do you replay a failing oracle?](#64-how-do-you-replay-a-failing-oracle)
- [65: What is oracleRandomParameters?](#65-what-is-oraclerandomparameters)
- [66: What does withOracleFixedHistories do?](#66-what-does-withoraclefixedhistories-do)
- [67: What is the purpose of the failure fidelity feature?](#67-what-is-the-purpose-of-the-failure-fidelity-feature)
- [68: What are oracleRoute and oracleFixedSeed?](#68-what-are-oracleroute-and-oraclefixedseed)
- [69: When should you keep an oracle instead of writing a unit test?](#69-when-should-you-keep-an-oracle-instead-of-writing-a-unit-test)
- [70: How do you migrate an existing test suite to oracles?](#70-how-do-you-migrate-an-existing-test-suite-to-oracles)
- [71: What is the oracles-setup skill?](#71-what-is-the-oracles-setup-skill)
- [72: What does the oracles-design skill do?](#72-what-does-the-oracles-design-skill-do)
- [73: What is the oracles-review skill for?](#73-what-is-the-oracles-review-skill-for)
- [74: How do you read the summary report from oracle-gaps?](#74-how-do-you-read-the-summary-report-from-oracle-gaps)
- [75: What are the three outcome types in a gap report?](#75-what-are-the-three-outcome-types-in-a-gap-report)
- [76: What should you do when the oracle and the production code disagree?](#76-what-should-you-do-when-the-oracle-and-the-production-code-disagree)
- [77: What does it mean that a failing law is excluded from judging?](#77-what-does-it-mean-that-a-failing-law-is-excluded-from-judging)
- [78: What does "reach" mean in an oracle?](#78-what-does-reach-mean-in-an-oracle)
- [79: Why must the model not reuse production code?](#79-why-must-the-model-not-reuse-production-code)
- [80: How do you keep an oracle file organized?](#80-how-do-you-keep-an-oracle-file-organized)

### Advanced Questions (81-120)

- [81: Why does TanStack Oracles combine several testing methods?](#81-why-does-tanstack-oracles-combine-several-testing-methods)
- [82: Explain the chain from formal verification to production code.](#82-explain-the-chain-from-formal-verification-to-production-code)
- [83: How does a gap investigation work?](#83-how-does-a-gap-investigation-work)
- [84: Why does finite testing limit what an oracle proves?](#84-why-does-finite-testing-limit-what-an-oracle-proves)
- [85: Why is an empty result a special risk for an oracle?](#85-why-is-an-empty-result-a-special-risk-for-an-oracle)
- [86: Why observe intermediate publications and not only the final state?](#86-why-observe-intermediate-publications-and-not-only-the-final-state)
- [87: How do design decisions become part of an oracle?](#87-how-do-design-decisions-become-part-of-an-oracle)
- [88: How do you keep a model independent but still correct?](#88-how-do-you-keep-a-model-independent-but-still-correct)
- [89: How do you stop an oracle from drifting when production changes?](#89-how-do-you-stop-an-oracle-from-drifting-when-production-changes)
- [90: How do you connect oracles to CI?](#90-how-do-you-connect-oracles-to-ci)
- [91: How does useOracleClock help with timer code?](#91-how-does-useoracleclock-help-with-timer-code)
- [92: How do virtual timers and scheduleFrom work together?](#92-how-do-virtual-timers-and-schedulefrom-work-together)
- [93: How does shrinking work with the seed and the replay line?](#93-how-does-shrinking-work-with-the-seed-and-the-replay-line)
- [94: What are the trade-offs of using oracles instead of unit tests?](#94-what-are-the-trade-offs-of-using-oracles-instead-of-unit-tests)
- [95: What does the owns field help you track?](#95-what-does-the-owns-field-help-you-track)
- [96: What does the shipped ratchet actually enforce?](#96-what-does-the-shipped-ratchet-actually-enforce)
- [97: How would you use oracles when an agent refactors a module?](#97-how-would-you-use-oracles-when-an-agent-refactors-a-module)
- [98: What problem can an envPrefix collision cause in a monorepo?](#98-what-problem-can-an-envprefix-collision-cause-in-a-monorepo)
- [99: Why does the failure report include the exact counterexample?](#99-why-does-the-failure-report-include-the-exact-counterexample)
- [100: What do the entered and notEntered probe histories do?](#100-what-do-the-entered-and-notentered-probe-histories-do)
- [101: When should you choose enumerated histories over generated ones?](#101-when-should-you-choose-enumerated-histories-over-generated-ones)
- [102: Why is an unnoticed fault treated as a gap and not a waiver?](#102-why-is-an-unnoticed-fault-treated-as-a-gap-and-not-a-waiver)
- [103: What should you do when a gap reveals an undecided behavior?](#103-what-should-you-do-when-a-gap-reveals-an-undecided-behavior)
- [104: How do you structure a history generator with fast-check?](#104-how-do-you-structure-a-history-generator-with-fast-check)
- [105: When should a check compare results in order and when should it ignore order?](#105-when-should-a-check-compare-results-in-order-and-when-should-it-ignore-order)
- [106: Why does the alpha status matter for a production codebase?](#106-why-does-the-alpha-status-matter-for-a-production-codebase)
- [107: How would the oracle help a team that adds a cache to a query layer?](#107-how-would-the-oracle-help-a-team-that-adds-a-cache-to-a-query-layer)
- [108: Which part of a large library should you cover first with oracles?](#108-which-part-of-a-large-library-should-you-cover-first-with-oracles)
- [109: How do oracles differ from snapshot tests?](#109-how-do-oracles-differ-from-snapshot-tests)
- [110: How do oracles differ from mutation testing alone?](#110-how-do-oracles-differ-from-mutation-testing-alone)
- [111: How would you explain oracles to a manager?](#111-how-would-you-explain-oracles-to-a-manager)
- [112: What does the TypeScript requirement mean for a team?](#112-what-does-the-typescript-requirement-mean-for-a-team)
- [113: Where does TanStack Oracles fit in the TanStack family?](#113-where-does-tanstack-oracles-fit-in-the-tanstack-family)
- [114: Why does a verdict compare observed values with owed values?](#114-why-does-a-verdict-compare-observed-values-with-owed-values)
- [115: What is a regression history, and how do you keep one after a fix?](#115-what-is-a-regression-history-and-how-do-you-keep-one-after-a-fix)
- [116: How would you write a calibration that catches a swapped result?](#116-how-would-you-write-a-calibration-that-catches-a-swapped-result)
- [117: What is the trade-off between generated and constructed histories?](#117-what-is-the-trade-off-between-generated-and-constructed-histories)
- [118: What should a reviewer look for in an oracle pull request?](#118-what-should-a-reviewer-look-for-in-an-oracle-pull-request)
- [119: Who decides what a law says?](#119-who-decides-what-a-law-says)
- [120: What direction does the TanStack Oracles author describe for the future?](#120-what-direction-does-the-tanstack-oracles-author-describe-for-the-future)

---

# Easy Questions (1-40)

## 1: What is TanStack Oracles?

TanStack Oracles is a framework for defining how software should behave and then testing the real implementation against that definition. It is built for coding agents, which can write code faster than people can review it. The framework helps agents find bugs, keep design decisions in executable form, and improve the checks over time. The package is `@tanstack/oracles`.

## 2: What does "oracle" mean in this project?

In software testing, a test oracle is the judgment about what the correct result is. In TanStack Oracles, an oracle is the set of rules, histories, model and check that decide whether the real code behaves as intended. The project's own docs say an oracle "supplies a judgment about correct behavior." It is more than a single assertion.

## 3: What is the status of TanStack Oracles?

The project is in alpha. The npm package has one release, 0.0.1, and the `latest` tag points to it. The blog post calls it an early preview. Expect the API and the CLI flags to change, so pin the exact version in your lock file.

## 4: What npm package do you install to use TanStack Oracles?

You install `@tanstack/oracles`. The package is MIT licensed and lives in the `packages/oracles` folder of the `TanStack/oracles` GitHub repository. The project's setup skill adds it as a dev dependency with `pnpm add -D @tanstack/oracles@latest`.

## 5: Which packages must sit next to TanStack Oracles in a project?

The package lists two peer dependencies: `vitest` (version 4 or 5) and `fast-check` (version 4). Vitest runs the oracle files as tests. fast-check generates the random inputs, called histories, that explore the rules. The project's explore skill also names `vitest@^4.1` and `fast-check@^4` as the packages an agent should install.

## 6: What is a law in TanStack Oracles?

A law is a rule the system must always satisfy. The docs use the example "The header must never cover the page content." Laws are written in plain language first. Then the oracle turns them into checks. A law is the unit that a check passes or fails against.

## 7: What is an authority, and why does a law need one?

An authority is the source that says the law is correct. It might be a product decision, a spec, a bug report or a design note. The `OracleLaw` interface has an `authority` field for this. Without an authority, nobody can tell whether a failing law points to a bug in the code or a bad rule in the oracle.

## 8: What do the statement, authority and limits fields of a law mean?

The `OracleLaw` interface has three fields. `statement` is the rule in plain words. `authority` is where the rule comes from. `limits` describes what the law does not cover. Writing the limits down stops people from reading a passing oracle as proof of more than it checks.

## 9: How is an example test different from a property?

An example test records the expected answer for one input. A property states a rule for a whole range of inputs, and a generator produces many inputs to test it. TanStack Oracles uses properties so that one law can check many histories, not just the cases that a developer thought of.

## 10: What is property-based testing?

Property-based testing means you describe the rules a function must follow, then let a tool generate many inputs and check the rules on each one. When a case fails, the tool shrinks the input to a smaller one that still fails. This finds edge cases that hand-written examples often miss.

## 11: What is fast-check, and what role does it play in Oracles?

fast-check is a property-based testing library for JavaScript and TypeScript. Oracles uses it to generate histories and to shrink failing ones. The `oracleProperty` options take generated histories built from fast-check arbitraries, so the rules run against many random sequences.

## 12: Why does TanStack Oracles run on Vitest?

Vitest is the test runner used by the project. Oracle files are normal test files, so they run with the same command as the rest of your suite. The helpers `oracleReplayTest` and `oracleCalibrationTest` take a registration object that has a `skip` field, and they return that same object type. This lets them wrap a normal test registration.

## 13: What is a history?

A history is a sequence of edits or events applied to the system under test. For example, a task list might get a series of add, update and delete calls. Each history is a complete run from start to finish. Oracles checks the system after each relevant step of the history.

## 14: What is an independent model?

The model is a plain, slow version of the behavior. It skips production tricks such as indexes, caches and incremental updates. For a task list, the model might keep tasks in an array, apply each batch of edits, then filter and sort the array from scratch. The model must not reuse the production code, or both can share the same bug.

## 15: Why must the model stay simple?

A simple model is easy to read and easy to trust. If the model is as complex as the production code, you have to test the model too, and the problem grows. The docs advise starting with the simplest model that captures the behavior you want to check.

## 16: What is a driver?

The driver runs a history against the real production code. It takes the events from a history and calls the public API in the right order. The driver also gathers what the system publishes, so the check has something to compare with the model.

## 17: What is an observation?

An observation is one public fact that the system exposes at a checkpoint. The `Observation` interface has a `checkpoint` field and a `value` field. Observations are the values that the check compares. Observing only the final state can hide bugs, so the docs suggest recording intermediate results as well.

## 18: What is a checkpoint?

A checkpoint is a named point in a history where the contract says a value is owed. A checkpoint name appears in each verdict, so a failure tells you which step went wrong. Good checkpoint names make failure reports easy to read.

## 19: What does the check function do in an oracle property?

The check compares the observations from the driver with the expected values from the model at each checkpoint. It returns a verdict for each history. If every comparison matches, the check returns `pass`. If one differs, it returns a violation that names the checkpoint and the difference.

## 20: What is a verdict?

A verdict is the judgment that a check returns for one history. The type `Verdict` is either `{ kind: 'pass' }` or a violation. A violation has a `checkpoint`, a `difference` and optional `law`, `values` and `cause` fields. Every check ends by returning one of these two shapes.

## 21: What does pass mean?

`pass` is an exported constant with the verdict `{ kind: 'pass' }`. A check returns it when the observations match what the model owes at every checkpoint. A pass only covers the histories that ran. It says nothing about inputs the generator never produced.

## 22: What does the violation function return?

The `violation` function builds a violation verdict. Its signature is `violation(checkpoint, difference, law?, values?)`. The `values` argument holds the `actual` and `expected` values so that a report can show a diff. You use it when your own check code finds a mismatch.

## 23: What does the differs function do?

`differs` compares two values exactly. Its signature is `differs(checkpoint, law, actual, expected, difference?)`. It returns a violation when the values differ and `undefined` when they match. Because it returns `undefined` on a match, several checks can run one after another in the same function.

```ts
import { differs } from "@tanstack/oracles";

const verdict = differs(
  "top ten",
  "the top ten stays sorted",
  actual,
  expected,
);
// verdict is undefined when actual equals expected
```

## 24: What is OracleViolation?

`OracleViolation` is an error class that marks a law broken by a history's observations. It has optional `actual` and `expected` fields and a `showDiff` field for reporting. You see it in test output when a check fails, so it is the error that tells you the law itself was broken.

## 25: What does oracleProperty do?

`oracleProperty` registers one oracle property. You pass it an options object, and it sets up the law, the histories, the model, the driver and the check, then adds the result to the test run. Each oracle property lives in one file, so one call to `oracleProperty` usually sits at the bottom of that file.

## 26: What are the main parts of one oracle property?

The options object takes an `id`, a `law`, `histories`, a `model`, a `driver` and a `check`. There are also optional fields such as `label`, `calibrations`, `reached`, `timeout` and `owns`. Together these parts cover the rule, the inputs, the expected answers, the real calls and the comparison.

## 27: What does the id field do in an oracle property?

The `id` names the oracle property. The gap check, the replay command and the environment variables all refer to it. The registry option in `configureOracles` can list the allowed ids, so a typo in an id gets caught early.

## 28: What is the owns field for?

The `owns` field lists the production source or functions that the oracle judges. Tracking this helps you see which code a given oracle protects. It also shows gaps, such as production functions that no oracle covers yet.

## 29: What is the oracle-gaps command?

`oracle-gaps` is the gap CLI. It runs your oracle files against copies of the production code that have small faults added, which the docs call mutants. If an oracle still passes a mutant, the tool reports a gap, which means the oracle missed a real change in behavior.

## 30: How do you run the gap check?

You run it with `pnpm exec oracle-gaps`. The flags named in the docs are `--package` (the package folder), `--source` (the source file to check) and `--seed` (a number that makes the run repeatable). A `--config` flag also exists for a custom config file.

```bash
pnpm exec oracle-gaps --package packages/tasks --source src/tasks.ts --seed 42
```

The paths in this example are placeholders for your own layout.

## 31: Why does the seed matter?

The seed sets the random choices that the generator makes. Using the same seed gives the same histories on every run. This makes a failure reproducible, so you can debug it on your machine the same way it failed in CI.

## 32: What is a replay command?

A replay command is the exact line that reruns one failing case. The gap check prints it in each test file's report. The docs say to copy this line before you change any expectation, so you know the failure is real and reproducible.

## 33: What does exit code 0 from oracle-gaps mean?

Exit 0 means the run finished. It does not mean the oracles found no gaps. The docs state that gaps may remain even when the exit code is 0. So you have to read the report to know what the run found.

## 34: What does configureOracles do?

`configureOracles` sets the shared settings for all oracle files. Its options are `envPrefix`, `registry` and `retiredVariables`. The defaults are that `envPrefix` is `ORACLE`, the registry accepts every property id if you leave it out, and no variables are retired.

```ts
import { configureOracles } from "@tanstack/oracles";

configureOracles({ envPrefix: "ORACLE" });
```

## 35: What is the ORACLE environment prefix for?

The prefix is the start of the environment variable names that control oracle runs. The default is `ORACLE`. You can change it with `configureOracles` if another tool in your repo already uses that prefix. The gap check reads these variables when it runs.

## 36: What is shrinking?

Shrinking is the process of taking a failing input and trying smaller versions of it until it stops failing. The result is the smallest history that still breaks the law. A short history is much easier to read and debug than a long random one.

## 37: What is a calibration?

A calibration is a deliberately wrong answer that the oracle must reject. It proves the oracle can notice the kind of mistake it is meant to catch. Each calibration names the law that must reject it, and the docs call this a check that the oracle would recognize a failure.

## 38: What is a gap in the Oracles sense?

A gap is a fault that the oracle did not notice. The gap check finds gaps by running mutants against the oracle. The docs say gaps are not waived. You fix them by improving the histories, the model, the observations or the comparison, then running again.

## 39: What does the oracles-explore skill do?

It is an agent skill that helps a coding agent add an oracle to a repo. It installs the latest `@tanstack/oracles` release, picks an area, runs small probes against the unchanged code, and proposes laws for the developer to approve. Then it writes the oracle file and runs the gap check.

## 40: What is the origin of TanStack Oracles?

The project grew out of work on TanStack DB 1.0 RC1. A test subscriber accepted invalid updates, which exposed a production bug in how optimistic mutations and sync interacted. The team then strengthened the checker, and the stronger checks made some existing cases fail without any new histories.

# Moderate Questions (41-80)

## 41: How do you add TanStack Oracles to an existing project?

Install the package as a dev dependency with `pnpm add -D @tanstack/oracles@latest`. Then add the test peers `vitest` and `fast-check` if the project does not have them. Write one oracle file for one behavior, and run it with the normal test command. Pin the version, because the project is in alpha.

## 42: How do you pick the first behavior to cover?

Start with one behavior that matters to users and that has a clear rule. The adoption guide suggests starting with one important behavior and treating that oracle as a trial. A good first target has pure inputs and outputs, a known bug history, and a rule that a developer can state in one sentence.

## 43: What is a constructed history?

A constructed history starts from a generated history and adds steps so that it reaches a state the laws depend on. The `ConstructedHistory` interface has a `name`, an `enters` field that names the target state, and a `build` function. Use one when random generation rarely reaches the case you care about.

## 44: What is an enumerated history?

An enumerated history is a fixed list of every legal history in a small domain. The `EnumeratedHistories` shape holds the list in an `enumerated` field and the states in a `states` field. Use it when the domain is small enough to list every case, because then nothing is left to chance.

## 45: When do you use a fixed history?

Use a fixed history for a named case, such as a past regression. The `FixedHistory` shape has a `name`, a `history` and an optional `enters` field. Keeping the bug case as a fixed history means the oracle always checks it, even when the random seed changes.

## 46: How do generated histories differ from fixed seeds?

Generated histories come from a `GeneratedHistories` source with an `arbitrary` field, a campaign budget called `runs` and a list called `fixedSeeds`. The fixed seeds always run, so known hard cases are tested on each run. The random runs explore new inputs each time the seed changes.

## 47: What are the states and measured fields in a history source?

The `states` field names the states that the laws depend on, so the generator knows what to reach. The `measured` field records states that the driver measures during a run. Together they let the oracle tell whether a history actually reached the situation it was meant to test.

## 48: What is a declared state?

A declared state is a state that you name, either by a string or by an object with a `name` and a `probe`. The probe is a production function that marks when the system is in that state. Declared states make it possible to check reach without guessing from the outside.

## 49: What does a calibration check for?

A calibration checks that the oracle would reject a specific wrong answer. You give it a `name`, the `law` it must break, and either a `corrupt` function or a mutant `driver`. If the oracle accepts the wrong answer, the calibration fails, and the oracle is not strong enough.

## 50: What is the difference between a corrupt function and a mutant driver in a calibration?

A `corrupt` function changes the trace of observations after the driver runs. A mutant `driver` replaces the real driver with one that behaves wrongly. A mutant driver tests more of the path, but a corrupt function is quicker to write when the fault is in the observed values.

## 51: Why should a check compare the full sequence and not just the length?

A length check passes when two results have the same size but different order. For example, `[A, B]` and `[B, A]` both have length two. The docs use this exact case: a check that compares only length misses a swap. A full comparison with `differs` catches it.

## 52: What happens when a model throws an error?

The `OracleModelError` class marks the case where the model throws on a trace cut short by a driver error or a clock spin. The docs say this is a defect in the model, not in production code. Fix the model before you judge the production code.

## 53: What is OracleDataError?

`OracleDataError` is an error for a value outside the data domain. It names the value by its path in the trace. You get this error when a generator produces something the oracle does not allow, so the fix is in the generator or in the domain definition.

## 54: What is useOracleClock for?

`useOracleClock` runs the rest of a driver's history on a controlled clock. It replaces timers and `Date` with virtual versions, and it stops after `maxTimers` timers, which defaults to 1000. It returns an object with a `release` function that you call to restore the real clock.

## 55: What is scheduleFrom?

`scheduleFrom` takes a list of numbers and returns a `DataScheduler`. The scheduler uses those numbers to order pending promises. Because the schedule is plain data, a failing order can be saved, replayed and shrunk.

## 56: What does withinTurns do?

`withinTurns(promise, turns)` returns a promise that resolves to `true` if the given promise settles within that many event loop turns. Otherwise it resolves to `false`. Use it to check that an operation finishes quickly without waiting on real timers.

## 57: What is forwardCut used for?

`forwardCut` finds the index of the first allowed cut at or after a starting index that matches an observed state. It returns -1 when no allowed cut matches. You use it when the system can pass through several valid intermediate states and you need to match the right one.

## 58: How do you limit which oracle ids are allowed?

Pass a `registry` to `configureOracles`. It takes an iterable of property ids. If you leave it out, every id is accepted. The helper `validateOraclePropertyRegistry` checks a list of ids, and `assertRegisteredOracleProperty` checks one id.

## 59: What does the retiredVariables option do?

`retiredVariables` lists environment variable names that the project no longer uses. You pass them to `configureOracles` so the tool knows they are retired. This matters when you rename a variable and want to track the old name.

## 60: What is the reached option in oracleProperty?

`reached` is a field in the oracle property options. The docs group reach checks under the sensitivity features, which test whether an oracle really exercises the states its laws depend on. An oracle that never reaches a state cannot judge that state.

## 61: What does the timeout option control?

The `timeout` option is a time limit for an oracle run. It stops a hung driver from blocking the whole suite. Set it high enough for a normal run, and low enough that a stuck run shows up quickly.

## 62: What does the work option do?

The `work` option sets a bound on how much work a single oracle run can do. The docs list work bounds among the sensitivity features. Use it to keep an expensive oracle from making the CI run too long.

## 63: How does oracleRuns decide how many runs to do?

`oracleRuns(baseRuns)` returns the number of runs for an oracle, based on the base count and the run settings in the environment. The helper `readOracleRunConfig` reads those settings, and it includes a `multiplier` value. Set a higher multiplier when you want a deeper search, for example in a nightly job.

## 64: How do you replay a failing oracle?

Copy the replay command from the gap check report. The helper `oracleReplayRequested` tells the test whether a replay was asked for. The helper `oracleReplayTest` wraps a test registration and takes the property names it covers. The helper `oracleReplaySkips` takes the same names and reports whether they should be skipped.

## 65: What is oracleRandomParameters?

`oracleRandomParameters` builds the random run settings for one property. It takes the number of runs, a replay value and the property id. It can also take a list of examples, which it adds to the run settings. This lets one function produce the same settings the gap check uses.

## 66: What does withOracleFixedHistories do?

`withOracleFixedHistories` adds a list of fixed example histories to an existing set of run parameters. The result contains the examples, so those cases run on every pass. It is the usual way to keep a known regression in the oracle file.

## 67: What is the purpose of the failure fidelity feature?

Failure fidelity means the failure report shows the real problem, with the counterexample, the law and the replay line. The docs say this is one of the sensitivity features. A report that shows the exact law and the smallest history saves time during debugging.

## 68: What are oracleRoute and oracleFixedSeed?

They are helpers that the package re-exports from its route module. The docs do not describe them in detail, so this guide does not rely on how they work. Check the package source for their exact behavior before you use them.

## 69: When should you keep an oracle instead of writing a unit test?

Keep an oracle when a behavior has many inputs and rules that interact, such as ordering, caching or concurrency. Unit tests are still fine for simple, fixed cases. The adoption guide says that if you keep the oracle, you should keep its rules, test cases and the evidence that it caught real bugs.

## 70: How do you migrate an existing test suite to oracles?

For each test or group, find the obligation it enforces. Write that obligation as an approved law, with suitable histories and observations. Then show that the new oracle catches the original defect or another meaningful violation. Remove an old test only after its obligation is covered by the oracle.

## 71: What is the oracles-setup skill?

It is the agent skill for shipping an oracle into a repo. It handles pinning packages, the test runner and gap check config, lint presets and the agent instructions. It also wires the workflow into CI. The explore skill points to it when the developer wants to keep the oracle.

## 72: What does the oracles-design skill do?

The design skill helps with design decisions before code is written. It uses a design grammar card when certain triggers fire. The docs describe it as the place where new features are treated as design questions, so the agent can explore each option before the behavior is set.

## 73: What is the oracles-review skill for?

It gives a second opinion on an oracle. It is offered at the end of the explore skill, after the developer has seen what was found and what was built. Use it when you want another check of the laws and the histories before you ship.

## 74: How do you read the summary report from oracle-gaps?

The run writes a `summary.md` file and some structured results. The summary lists each test file with its result, any failing law, a counterexample and a replay command. Start with the failing laws, then the gaps, and then the diagnostic logs if the run stopped early.

## 75: What are the three outcome types in a gap report?

The docs separate outcomes into setup refusal, oracle disagreement and production defect. A setup refusal means the oracle could not start, often because of config. An oracle disagreement means the model and the oracle do not match. A production defect means the real code broke the law.

## 76: What should you do when the oracle and the production code disagree?

Diagnose before you change the expected behavior. Check whether the model is wrong, whether the generator reaches the case, and whether the driver sees the right observations. Only after you know which side is wrong should you change the oracle or the code.

## 77: What does it mean that a failing law is excluded from judging?

When a law fails in a file, the gap check stops using that law to judge mutants. Passing tests in the same file still judge mutants. A broken owner file judges nothing at all. So a report with failing laws is provisional until those laws pass.

## 78: What does "reach" mean in an oracle?

Reach means the run got to the state that a law depends on. An oracle that never reaches the case cannot judge it, even when the law is correct. The docs describe reach checks as part of the sensitivity features, along with calibration and work bounds.

## 79: Why must the model not reuse production code?

If the model calls the same helper as the production code, a bug in that helper gets into both sides. The check then compares the bug with itself and passes. The docs say each model should stay independent, so it can disagree with production when production is wrong.

## 80: How do you keep an oracle file organized?

Keep one behavior per oracle file. Put the law, the authority, the owned source, the histories, the model, the driver, the check and the calibration in that file. The docs say the code shown in the docs must stay in sync with the executable source, so keep examples in the file and test them.

# Advanced Questions (81-120)

## 81: Why does TanStack Oracles combine several testing methods?

Each method finds a different kind of bug. Property-based testing explores many inputs. Model-based testing compares the real code with a simple model. Fuzzing pushes unusual inputs. Mutation testing checks whether the tests notice small changes. The project combines them so that a single oracle covers the rule, the inputs, the answers and the test strength.

## 82: Explain the chain from formal verification to production code.

The docs describe a chain: formal verification, then a model, then production code. Tools such as TLA+ or Lean prove properties of a model. An implementation oracle then checks the same properties against the production code over generated histories. The link between the model and the proof is what lets the production check reuse a result that was already proven.

## 83: How does a gap investigation work?

You change a copy of the production code to add a fault, then run the oracle against it. If the oracle does not notice, you have a gap. You then check whether the histories reach the fault, whether the driver observes its effect and whether the comparison catches it. After one of those is fixed, you run the check again.

## 84: Why does finite testing limit what an oracle proves?

Generated and fixed histories cover only the cases they reach. A passing run shows that the tested histories behave as the law says. It does not show the law holds for every possible history. The docs make this point, so a passing oracle is evidence, not a proof.

## 85: Why is an empty result a special risk for an oracle?

An empty result can pass the filtering, ordering and size checks. If the query returns nothing when it should return ten items, each check still passes. The docs warn about this case. The fix is to add a check that the expected items exist, or to make sure the histories always produce results.

## 86: Why observe intermediate publications and not only the final state?

Final state can hide defects that happen in the middle of a run. For example, a system might publish a wrong value and then fix it before the end. If you only check the end state, the bad value goes unnoticed. Observing the published values at each checkpoint catches it.

## 87: How do design decisions become part of an oracle?

Each design decision becomes a law with an authority and limits. The docs say captured decisions become executable, so they show up when code breaks them. This is the core idea of the project: the team writes down what the software should do in a form that the tools can enforce.

## 88: How do you keep a model independent but still correct?

Keep the model free of production code and production optimizations. Write it in the simplest form that matches the law. Then review the model separately, because the docs warn that a model can also be wrong. When the model and production disagree, you diagnose which one is wrong before you change either.

## 89: How do you stop an oracle from drifting when production changes?

Track the owned code for each oracle with the `owns` field, and review the oracle when that code changes. Keep the laws and the model next to the checks, so a change to one is visible in the same diff. The adoption guide suggests recording design decisions beside the checks for this reason.

## 90: How do you connect oracles to CI?

The adoption guide says to connect the validated workflow to CI, with replayable failures and clear ownership. In practice, that means running the oracle tests on each pull request, printing the replay command when a run fails, and naming the owner of each oracle file. Pin the package version so CI results stay stable during the alpha.

## 91: How does useOracleClock help with timer code?

It swaps timers and `Date` for virtual versions, so a driver can run time-based logic in a fixed order. This removes flaky results that depend on the real clock. The `maxTimers` option, which defaults to 1000, caps how many virtual timers a run can create. Call `release` when you are done so the real clock comes back.

## 92: How do virtual timers and scheduleFrom work together?

`useOracleClock` controls time, and `scheduleFrom` controls the order of pending promises. Together they let a test explore many interleavings in a fixed, repeatable way. Because a schedule is plain data, a failing order can be saved and replayed exactly.

## 93: How does shrinking work with the seed and the replay line?

The generator produces a failing history from a seed. The shrinker then tries smaller versions of that history until it finds the smallest one that still fails. The replay line keeps the seed, the property and the unit selection, so the same failure can be run again after the fix.

## 94: What are the trade-offs of using oracles instead of unit tests?

Oracles cost more to write and run than simple unit tests. They also need a clear model and a clear law. In return, they cover many inputs and expose gaps that unit tests miss. For simple, stable functions, unit tests are usually the better choice.

## 95: What does the owns field help you track?

It lists which production source or functions each oracle judges. This gives you a map of protected code. Over time, the map shows the parts of the system with no oracle, which is where the next oracle should go.

## 96: What does the shipped ratchet actually enforce?

The docs say the shipped preset enforces discipline only inside oracle files, including how tests register. A broader rule against new ordinary unit tests is a separate repo decision with its own setup. Do not assume repo-wide enforcement unless you have set up a config or CI recipe for it.

## 97: How would you use oracles when an agent refactors a module?

Write the oracle before the refactor, so the rules come from the old behavior and the design decisions. Then let the agent change the code and run the gap check. If the oracle fails, the refactor changed behavior, and you decide whether that change was intended. This is the main use case the docs describe.

## 98: What problem can an envPrefix collision cause in a monorepo?

If two packages in one repo use the same environment prefix, their settings can mix. Both packages would read settings from the same variable names. Give each package its own prefix with `configureOracles` to keep the settings apart.

## 99: Why does the failure report include the exact counterexample?

A counterexample is the concrete history that broke the law. With it, a developer can see the sequence of steps that caused the bug. Without it, the report only says that a law failed, which is hard to act on. The docs treat failure fidelity as one of the core sensitivity features.

## 100: What do the entered and notEntered probe histories do?

The `ProbeHistories` interface holds two clean inputs: one that enters a declared state and one that does not. The docs describe them as clean premises for two automatic forced-probe controls. Clean inputs keep those controls from depending on random data.

## 101: When should you choose enumerated histories over generated ones?

Choose enumerated histories when the input space is small enough to list in full. Then every legal history runs, and no random case can be missed. Choose generated histories when the space is large, and use fixed seeds to keep known hard cases in every run.

## 102: Why is an unnoticed fault treated as a gap and not a waiver?

The docs say gaps are not waived. An unnoticed fault means the oracle is weaker than the rule it claims to enforce. Waiving the gap would hide that weakness, so the fix goes into the histories, the model, the observations or the comparison.

## 103: What should you do when a gap reveals an undecided behavior?

Stop and settle the design question before you add a rule. The adoption guide says that if the diagnosis points to an undecided behavior, you decide it first. Then you update the rules, the model and the checks together, so none of them lags behind the decision.

## 104: How do you structure a history generator with fast-check?

Build a fast-check arbitrary for the events, and wrap it as the `arbitrary` field of the generated histories. Keep each event small and valid, so shrinking produces readable histories. Use constructed histories for states that random events rarely reach, instead of making the arbitrary more complex.

## 105: When should a check compare results in order and when should it ignore order?

Compare in order when the rule says the order matters, such as a sorted list. Ignore order only when the rule is about membership, and say so in the law. A check that ignores order when the law needs it will miss swaps, which is the case the docs use to explain calibrations.

## 106: Why does the alpha status matter for a production codebase?

The API and the CLI flags can change between releases. The package is at 0.0.1, so a minor change could break your oracle files. Pin the exact version, read the release notes, and keep the oracle files small enough to update quickly.

## 107: How would the oracle help a team that adds a cache to a query layer?

The team writes laws for what the cache must never change, such as the result returned after a write. The model stays simple and skips the cache. The driver runs writes and reads in many orders. Any stale read shows up as a violation at a checkpoint, which is easier to debug than a wrong value in the UI.

## 108: Which part of a large library should you cover first with oracles?

Start with the part that has the most subtle rules and the most past bugs. The explore skill looks at the fix history with `git log` to find these areas. Choose one function or feature with a clear rule, then expand one behavior at a time.

## 109: How do oracles differ from snapshot tests?

A snapshot test saves one output and fails when it changes, even when the change is correct. An oracle states a rule and compares against an independent model, so it can tell a correct change from a broken one. Snapshots are easy to write but say little about intent.

## 110: How do oracles differ from mutation testing alone?

Mutation testing shows whether your tests notice small code changes. Oracles use mutation as one of the checks, but they also test against a model and a law. A mutation score alone does not tell you whether the rules are right. The oracle gives both the rule and the proof that the rule is enforced.

## 111: How would you explain oracles to a manager?

Say that coding agents can write code faster than people can review it. Oracles turn the team's expectations into rules and tests that run on every change. The result is fewer surprises when code changes, and a record of why each rule exists. Note that the project is in alpha.

## 112: What does the TypeScript requirement mean for a team?

The package and its skills target JavaScript and TypeScript. The explore skill runs a typecheck with `tsc --noEmit` when TypeScript 5 or later is present. A team using another language cannot use this package as it is, so plan for that before you start.

## 113: Where does TanStack Oracles fit in the TanStack family?

It is a separate tool for testing behavior, and it is not a library your app calls at runtime. Its origin is TanStack DB, where it found a real sync bug. It runs its oracle files as Vitest tests and uses fast-check for generated inputs. Treat it as a testing layer that sits beside your libraries.

## 114: Why does a verdict compare observed values with owed values?

The check needs to know what the system should show and what it actually showed. The observed value is what the driver recorded. The owed value is what the model or the law says must happen. Naming the two sides makes a failure easy to read, and the `differs` helper uses this same pattern.

## 115: What is a regression history, and how do you keep one after a fix?

A regression history is a named fixed history that reproduces a past bug. After you fix the bug, you keep the history as a fixed entry in the oracle file. The `FixedHistory` shape holds its `name`, its `history` and the states it must enter. This keeps the bug from coming back.

## 116: How would you write a calibration that catches a swapped result?

Take a history where two results have a clear order, such as `[A, B]`. Write a corrupt function that swaps them to `[B, A]`, and name the ordering law as the one that must reject it. If the oracle still passes, the comparison is too weak, and you fix it before you trust the oracle.

## 117: What is the trade-off between generated and constructed histories?

Generated histories explore many cases with little effort, but they may rarely reach a rare state. Constructed histories reach the rare state on purpose, but they follow a path that you chose. Use both: generated histories to explore, and constructed ones to guarantee that the important states are covered.

## 118: What should a reviewer look for in an oracle pull request?

Check that each law has a clear authority and limits. Check that the model does not call production code. Check that the histories reach the states the laws depend on, and that each calibration fails for the wrong answer. A missing authority or a weak calibration is a more serious problem than a missing unit test.

## 119: Who decides what a law says?

The developer does. The explore skill asks the developer to approve the laws before it builds the oracle. The agent can propose laws and show the evidence from probes, but the developer owns the decision, especially when a rule is still open.

## 120: What direction does the TanStack Oracles author describe for the future?

The blog post describes a longer goal of an agent-powered optimizing compiler. In that model, a trusted set of oracles lets the implementation be replaced without changing what the software must do. The post also mentions a research effort planned for 2027. Treat these as the author's stated plans, not as released features.
