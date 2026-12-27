# Node.js Built-in Test Runner Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions with answers: 50 easy, 50 moderate and 50 advanced. The answers target Node.js 24 LTS and the `node:test` docs for that line. Where a feature is still experimental, such as `mock.module()`, watch mode and code coverage, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Node.js built-in test runner?](#1-what-is-the-nodejs-built-in-test-runner)
- [2: How do you import the test functions and the assertion library?](#2-how-do-you-import-the-test-functions-and-the-assertion-library)
- [3: How do you run the tests from the command line?](#3-how-do-you-run-the-tests-from-the-command-line)
- [4: Which files does node --test pick up by default?](#4-which-files-does-node---test-pick-up-by-default)
- [5: What is the difference between test and it?](#5-what-is-the-difference-between-test-and-it)
- [6: How do you group related tests?](#6-how-do-you-group-related-tests)
- [7: Why should you import node:assert/strict instead of node:assert?](#7-why-should-you-import-nodeassertstrict-instead-of-nodeassert)
- [8: What is the difference between assert.strictEqual() and assert.deepStrictEqual()?](#8-what-is-the-difference-between-assertstrictequal-and-assertdeepstrictequal)
- [9: How do you check that a function throws?](#9-how-do-you-check-that-a-function-throws)
- [10: How do you check that a promise rejects?](#10-how-do-you-check-that-a-promise-rejects)
- [11: How do you write an async test?](#11-how-do-you-write-an-async-test)
- [12: How do you skip a test?](#12-how-do-you-skip-a-test)
- [13: What is a todo test and when do you use it?](#13-what-is-a-todo-test-and-when-do-you-use-it)
- [14: What does test.only() do?](#14-what-does-testonly-do)
- [15: What is the t argument that the test callback receives?](#15-what-is-the-t-argument-that-the-test-callback-receives)
- [16: How do you write subtests?](#16-how-do-you-write-subtests)
- [17: What does t.plan() do?](#17-what-does-tplan-do)
- [18: How do you run only the tests whose names match a pattern?](#18-how-do-you-run-only-the-tests-whose-names-match-a-pattern)
- [19: What hooks does the test runner provide?](#19-what-hooks-does-the-test-runner-provide)
- [20: How do you set a timeout for a test?](#20-how-do-you-set-a-timeout-for-a-test)
- [21: What does the default reporter print?](#21-what-does-the-default-reporter-print)
- [22: How does the runner tell CI that tests failed?](#22-how-does-the-runner-tell-ci-that-tests-failed)
- [23: How do you run a single test file?](#23-how-do-you-run-a-single-test-file)
- [24: What is mock.fn() used for?](#24-what-is-mockfn-used-for)
- [25: How do you read the arguments of a mock call?](#25-how-do-you-read-the-arguments-of-a-mock-call)
- [26: Where should test files live in a project?](#26-where-should-test-files-live-in-a-project)
- [27: How do you skip a whole describe block?](#27-how-do-you-skip-a-whole-describe-block)
- [28: Can the test runner run ESM and CommonJS files?](#28-can-the-test-runner-run-esm-and-commonjs-files)
- [29: How do you assert that a promise resolves?](#29-how-do-you-assert-that-a-promise-resolves)
- [30: What does assert.fail() do?](#30-what-does-assertfail-do)
- [31: What do the test summary counts mean?](#31-what-do-the-test-summary-counts-mean)
- [32: What does assert.deepStrictEqual() check that deepEqual() does not?](#32-what-does-assertdeepstrictequal-check-that-deepequal-does-not)
- [33: How do you add your own message to an assertion?](#33-how-do-you-add-your-own-message-to-an-assertion)
- [34: What does assert.doesNotThrow() do?](#34-what-does-assertdoesnotthrow-do)
- [35: What does assert.match() check?](#35-what-does-assertmatch-check)
- [36: What does the --watch flag do?](#36-what-does-the---watch-flag-do)
- [37: How do you load a setup file before the tests start?](#37-how-do-you-load-a-setup-file-before-the-tests-start)
- [38: What does assert.ok() do?](#38-what-does-assertok-do)
- [39: What happens if a test never finishes?](#39-what-happens-if-a-test-never-finishes)
- [40: What is the default number of test files run in parallel?](#40-what-is-the-default-number-of-test-files-run-in-parallel)
- [41: How do you check that an array contains a value?](#41-how-do-you-check-that-an-array-contains-a-value)
- [42: What does describe.only() do?](#42-what-does-describeonly-do)
- [43: How do you check the output of a function that prints to the console?](#43-how-do-you-check-the-output-of-a-function-that-prints-to-the-console)
- [44: What is assert.ifError() for?](#44-what-is-assertiferror-for)
- [45: How do you test a function that uses process.exit?](#45-how-do-you-test-a-function-that-uses-processexit)
- [46: What does assert.notDeepStrictEqual() check?](#46-what-does-assertnotdeepstrictequal-check)
- [47: How do you run tests written in TypeScript?](#47-how-do-you-run-tests-written-in-typescript)
- [48: What does type stripping not do for tests?](#48-what-does-type-stripping-not-do-for-tests)
- [49: How do you see the full error for a failed assertion?](#49-how-do-you-see-the-full-error-for-a-failed-assertion)
- [50: Why is it a good idea to keep test files small and focused?](#50-why-is-it-a-good-idea-to-keep-test-files-small-and-focused)

### Moderate Questions (51-100)

- [51: How do you organize tests for a project that has both unit and integration tests?](#51-how-do-you-organize-tests-for-a-project-that-has-both-unit-and-integration-tests)
- [52: How do you run several name patterns at once?](#52-how-do-you-run-several-name-patterns-at-once)
- [53: What are test tags, and how are they different from name patterns?](#53-what-are-test-tags-and-how-are-they-different-from-name-patterns)
- [54: What does --test-only change in a CI pipeline?](#54-what-does---test-only-change-in-a-ci-pipeline)
- [55: How do you split a test run across several CI machines?](#55-how-do-you-split-a-test-run-across-several-ci-machines)
- [56: How do you produce a JUnit XML report for CI?](#56-how-do-you-produce-a-junit-xml-report-for-ci)
- [57: What does --test-timeout do?](#57-what-does---test-timeout-do)
- [58: What does --test-force-exit do and when is it a bad idea?](#58-what-does---test-force-exit-do-and-when-is-it-a-bad-idea)
- [59: How do you rerun only the tests that failed last time?](#59-how-do-you-rerun-only-the-tests-that-failed-last-time)
- [60: How do you collect code coverage with node:test?](#60-how-do-you-collect-code-coverage-with-nodetest)
- [61: How do you include or exclude files from coverage?](#61-how-do-you-include-or-exclude-files-from-coverage)
- [62: How do you fail the build when coverage is too low?](#62-how-do-you-fail-the-build-when-coverage-is-too-low)
- [63: How do you generate an LCOV file for a coverage tool?](#63-how-do-you-generate-an-lcov-file-for-a-coverage-tool)
- [64: What is a snapshot test?](#64-what-is-a-snapshot-test)
- [65: How do you create and update snapshots?](#65-how-do-you-create-and-update-snapshots)
- [66: Where does the runner store snapshot files?](#66-where-does-the-runner-store-snapshot-files)
- [67: How do you snapshot a file on disk?](#67-how-do-you-snapshot-a-file-on-disk)
- [68: How do you stop snapshots from changing because of dates or random IDs?](#68-how-do-you-stop-snapshots-from-changing-because-of-dates-or-random-ids)
- [69: How do you customize the snapshot file path?](#69-how-do-you-customize-the-snapshot-file-path)
- [70: How do you add a serializer for snapshots?](#70-how-do-you-add-a-serializer-for-snapshots)
- [71: What does mock.fn() return, and how do you give it a behavior?](#71-what-does-mockfn-return-and-how-do-you-give-it-a-behavior)
- [72: What is the difference between mock.fn() and mock.method()?](#72-what-is-the-difference-between-mockfn-and-mockmethod)
- [73: Why does a mock need to be restored?](#73-why-does-a-mock-need-to-be-restored)
- [74: What are mock.getter(), mock.setter() and mock.property() for?](#74-what-are-mockgetter-mocksetter-and-mockproperty-for)
- [75: How do you use mock.module() to replace an import?](#75-how-do-you-use-mockmodule-to-replace-an-import)
- [76: How do you test code that uses setTimeout without waiting?](#76-how-do-you-test-code-that-uses-settimeout-without-waiting)
- [77: How do you test code that depends on Date?](#77-how-do-you-test-code-that-depends-on-date)
- [78: What are the limits of timer mocking?](#78-what-are-the-limits-of-timer-mocking)
- [79: How do you test a debounce function with timers?](#79-how-do-you-test-a-debounce-function-with-timers)
- [80: What does t.waitFor() do?](#80-what-does-twaitfor-do)
- [81: When should you use before() and when should you use beforeEach()?](#81-when-should-you-use-before-and-when-should-you-use-beforeeach)
- [82: How do you clean up after a test even when it fails?](#82-how-do-you-clean-up-after-a-test-even-when-it-fails)
- [83: How do you run tests in a suite at the same time?](#83-how-do-you-run-tests-in-a-suite-at-the-same-time)
- [84: What is the risk of running tests concurrently?](#84-what-is-the-risk-of-running-tests-concurrently)
- [85: How does the runner isolate test files by default?](#85-how-does-the-runner-isolate-test-files-by-default)
- [86: When would you turn off process isolation?](#86-when-would-you-turn-off-process-isolation)
- [87: How do you start a database once for the whole run?](#87-how-do-you-start-a-database-once-for-the-whole-run)
- [88: How do test files get data from a global setup, since they run in separate processes?](#88-how-do-test-files-get-data-from-a-global-setup-since-they-run-in-separate-processes)
- [89: What does watch mode re-run, and how do you control it?](#89-what-does-watch-mode-re-run-and-how-do-you-control-it)
- [90: How do you test an HTTP server without a fixed port?](#90-how-do-you-test-an-http-server-without-a-fixed-port)
- [91: How do you run the test runner from your own script?](#91-how-do-you-run-the-test-runner-from-your-own-script)
- [92: How do you write a custom reporter?](#92-how-do-you-write-a-custom-reporter)
- [93: How do you test an error's code and not only its message?](#93-how-do-you-test-an-errors-code-and-not-only-its-message)
- [94: How do you add a custom assertion?](#94-how-do-you-add-a-custom-assertion)
- [95: How do you skip tests based on the environment?](#95-how-do-you-skip-tests-based-on-the-environment)
- [96: How do you track a known bug without failing CI?](#96-how-do-you-track-a-known-bug-without-failing-ci)
- [97: How do you test code that reads a stream?](#97-how-do-you-test-code-that-reads-a-stream)
- [98: How do you test a function that uses process.env?](#98-how-do-you-test-a-function-that-uses-processenv)
- [99: Why does a test pass locally and fail in CI?](#99-why-does-a-test-pass-locally-and-fail-in-ci)
- [100: What belongs in the CI step for the test runner?](#100-what-belongs-in-the-ci-step-for-the-test-runner)

### Advanced Questions (101-150)

- [101: How does process isolation work under the hood?](#101-how-does-process-isolation-work-under-the-hood)
- [102: Why does concurrency on a test not mean parallel execution?](#102-why-does-concurrency-on-a-test-not-mean-parallel-execution)
- [103: What changes when you use --test-isolation=none?](#103-what-changes-when-you-use---test-isolationnone)
- [104: How does the runner keep results in order when tests overlap?](#104-how-does-the-runner-keep-results-in-order-when-tests-overlap)
- [105: What happens to asynchronous work that outlives its test?](#105-what-happens-to-asynchronous-work-that-outlives-its-test)
- [106: How do you build a custom reporter that counts failures by suite?](#106-how-do-you-build-a-custom-reporter-that-counts-failures-by-suite)
- [107: How does code coverage get collected?](#107-how-does-code-coverage-get-collected)
- [108: How do you exclude a block of code from coverage?](#108-how-do-you-exclude-a-block-of-code-from-coverage)
- [109: Why can coverage look lower than expected in a process-isolated run?](#109-why-can-coverage-look-lower-than-expected-in-a-process-isolated-run)
- [110: How should a team set coverage thresholds?](#110-how-should-a-team-set-coverage-thresholds)
- [111: How does mock.module() change what an import returns?](#111-how-does-mockmodule-change-what-an-import-returns)
- [112: Should you use mock.module() or pass dependencies in?](#112-should-you-use-mockmodule-or-pass-dependencies-in)
- [113: How do mock timers replace the real clock?](#113-how-do-mock-timers-replace-the-real-clock)
- [114: Why do snapshot diffs sometimes point at the wrong test after an edit?](#114-why-do-snapshot-diffs-sometimes-point-at-the-wrong-test-after-an-edit)
- [115: When is fileSnapshot() better than snapshot()?](#115-when-is-filesnapshot-better-than-snapshot)
- [116: How do you find a flaky test in a large suite?](#116-how-do-you-find-a-flaky-test-in-a-large-suite)
- [117: What problems come with splitting tests across shards?](#117-what-problems-come-with-splitting-tests-across-shards)
- [118: Why does a test run hang after all tests have finished?](#118-why-does-a-test-run-hang-after-all-tests-have-finished)
- [119: How should global setup and teardown be designed?](#119-how-should-global-setup-and-teardown-be-designed)
- [120: What does watch mode actually track?](#120-what-does-watch-mode-actually-track)
- [121: How would you run different suites with different settings from one script?](#121-how-would-you-run-different-suites-with-different-settings-from-one-script)
- [122: How do you stop a test run that is still going?](#122-how-do-you-stop-a-test-run-that-is-still-going)
- [123: How do test runs integrate with tracing?](#123-how-do-test-runs-integrate-with-tracing)
- [124: How does a helper function get the current test without receiving t?](#124-how-does-a-helper-function-get-the-current-test-without-receiving-t)
- [125: How does randomized execution help, and how do you reproduce a failure?](#125-how-does-randomized-execution-help-and-how-do-you-reproduce-a-failure)
- [126: Why can module state leak between files when isolation is off?](#126-why-can-module-state-leak-between-files-when-isolation-is-off)
- [127: What does TypeScript type stripping not support?](#127-what-does-typescript-type-stripping-not-support)
- [128: What breaks when TypeScript tests use path aliases?](#128-what-breaks-when-typescript-tests-use-path-aliases)
- [129: Does node:test check types?](#129-does-nodetest-check-types)
- [130: How do you migrate tests from Jest to node:test?](#130-how-do-you-migrate-tests-from-jest-to-nodetest)
- [131: What do you lose when you move from Mocha and Chai to node:test?](#131-what-do-you-lose-when-you-move-from-mocha-and-chai-to-nodetest)
- [132: How does node:test compare with Vitest or Jest for a team?](#132-how-does-nodetest-compare-with-vitest-or-jest-for-a-team)
- [133: How do you make time-dependent code easy to test without mocking globals?](#133-how-do-you-make-time-dependent-code-easy-to-test-without-mocking-globals)
- [134: The suite was fast until someone turned on process isolation. What do you check?](#134-the-suite-was-fast-until-someone-turned-on-process-isolation-what-do-you-check)
- [135: A mock.module() call has no effect. What should you check?](#135-a-mockmodule-call-has-no-effect-what-should-you-check)
- [136: Coverage shows 0% for a source file. How do you debug it?](#136-coverage-shows-0-for-a-source-file-how-do-you-debug-it)
- [137: A test passes alone and fails in the full run. What is the likely cause?](#137-a-test-passes-alone-and-fails-in-the-full-run-what-is-the-likely-cause)
- [138: The CI job hangs and prints nothing. How do you find out why?](#138-the-ci-job-hangs-and-prints-nothing-how-do-you-find-out-why)
- [139: What are the security concerns when running tests in CI?](#139-what-are-the-security-concerns-when-running-tests-in-ci)
- [140: How do you keep secrets out of snapshot files and diagnostics?](#140-how-do-you-keep-secrets-out-of-snapshot-files-and-diagnostics)
- [141: How do you manage test data across many tests?](#141-how-do-you-manage-test-data-across-many-tests)
- [142: How do you test a CLI tool with node:test?](#142-how-do-you-test-a-cli-tool-with-nodetest)
- [143: How do you load fixture files relative to the test file in ESM?](#143-how-do-you-load-fixture-files-relative-to-the-test-file-in-esm)
- [144: Is node:test a good tool for performance benchmarks?](#144-is-nodetest-a-good-tool-for-performance-benchmarks)
- [145: What makes a test brittle, and how do you avoid it?](#145-what-makes-a-test-brittle-and-how-do-you-avoid-it)
- [146: How would you set up tests for a monorepo with several packages?](#146-how-would-you-set-up-tests-for-a-monorepo-with-several-packages)
- [147: How do you combine JUnit results from several shards?](#147-how-do-you-combine-junit-results-from-several-shards)
- [148: How do you debug a failing test on your machine?](#148-how-do-you-debug-a-failing-test-on-your-machine)
- [149: Why should tests avoid real waits such as setTimeout with a fixed delay?](#149-why-should-tests-avoid-real-waits-such-as-settimeout-with-a-fixed-delay)
- [150: A suite with 2,000 tests takes 15 minutes in CI. How do you speed it up?](#150-a-suite-with-2000-tests-takes-15-minutes-in-ci-how-do-you-speed-it-up)

---

# Easy Questions (1-50)

## 1: What is the Node.js built-in test runner?

It is a test framework that ships with Node.js, so there is nothing to install. You get it from the `node:test` module, and you run it with the `node --test` command. It supports async tests, subtests, hooks, mocks, snapshots, code coverage and several reporters. It became stable in Node.js 20.

## 2: How do you import the test functions and the assertion library?

Import the test helpers from `node:test` and the assertions from `node:assert/strict`. The strict entry point makes `assert.equal()` and `assert.deepEqual()` behave like their strict versions.

```js
import { describe, it, test, before, after } from "node:test";
import assert from "node:assert/strict";
```

## 3: How do you run the tests from the command line?

Run `node --test` with no arguments and Node.js searches the project for test files. To limit the run, pass one or more glob patterns. Quote the patterns so the shell does not expand them first.

```bash
node --test
node --test "test/**/*.test.js"
```

## 4: Which files does node --test pick up by default?

It matches files named `*.test.js`, `*-test.js`, `*_test.js`, `test-*.js` or `test.js`, with `.cjs` and `.mjs` variants. It also matches every `.js` file under a `test/` folder. TypeScript files with the same names are included too, unless you pass `--no-strip-types`.

## 5: What is the difference between test and it?

They are the same function. `it` is an alias of `test`, and `describe` is an alias of `suite`. Pick the style your team already uses and stay consistent within a project.

## 6: How do you group related tests?

Wrap them in a `describe` block. Nested `describe` blocks create nested groups in the output, and each group can have its own hooks.

```js
import { describe, it } from "node:test";
import assert from "node:assert/strict";
import { add } from "./math.js";

describe("add", () => {
  it("adds two positive numbers", () => {
    assert.equal(add(2, 3), 5);
  });

  it("handles negative numbers", () => {
    assert.equal(add(-2, 3), 1);
  });
});
```

## 7: Why should you import node:assert/strict instead of node:assert?

The legacy `node:assert` module uses loose comparison for `assert.equal()` and `assert.deepEqual()`, so `1` and `'1'` count as equal. The strict entry point maps those methods to `strictEqual()` and `deepStrictEqual()`. That catches type bugs that loose checks let through.

## 8: What is the difference between assert.strictEqual() and assert.deepStrictEqual()?

`strictEqual()` compares primitives with `Object.is()` semantics. `deepStrictEqual()` compares the structure of objects, arrays, Maps, Sets and Dates, and it also checks prototypes.

```js
assert.strictEqual(NaN, NaN); // passes
assert.deepStrictEqual({ a: 1 }, { a: 1 }); // passes
assert.deepStrictEqual([1, 2], [1, 2, 3]); // throws
```

## 9: How do you check that a function throws?

Use `assert.throws()` for synchronous code. You can pass a regular expression, a class, or an object that lists the properties the error must have.

```js
assert.throws(() => JSON.parse("{bad"), SyntaxError);
assert.throws(() => parseAge(-1), {
  name: "RangeError",
  message: /must be positive/,
});
```

## 10: How do you check that a promise rejects?

Use `assert.rejects()` and `await` it inside an async test. For the opposite case, `assert.doesNotReject()` fails when the promise rejects.

```js
it("rejects on a missing user", async () => {
  await assert.rejects(findUser("nobody"), { code: "NOT_FOUND" });
});
```

## 11: How do you write an async test?

Pass an `async` function as the test callback and `await` the work inside it. The test passes when the returned promise resolves and fails when it rejects. You do not need a `done` callback.

```js
test("reads a config file", async () => {
  const config = await loadConfig("./config.json");
  assert.equal(config.port, 3000);
});
```

## 12: How do you skip a test?

Pass `skip` in the options, either as `true` or as a message string. You can also call `test.skip()` or `describe.skip()`. Skipped tests are listed in the output but do not run.

```js
test(
  "uses the real database",
  { skip: !process.env.DATABASE_URL },
  async () => {
    // runs only when DATABASE_URL is set
  },
);
```

## 13: What is a todo test and when do you use it?

A todo test is marked with `todo` in the options, or with `test.todo()`. It runs, and if it fails, the failure is reported but the overall run still passes. Teams use todo tests to record known bugs or planned behavior without breaking CI.

## 14: What does test.only() do?

It marks a test so that it runs alone when you pass the `--test-only` flag. Without that flag, `only` is ignored. Use it while you debug one test, and remove it before you commit.

```bash
node --test --test-only
```

## 15: What is the t argument that the test callback receives?

It is the `TestContext` object for that test. It gives you `t.test()` for subtests, `t.plan()`, `t.diagnostic()`, `t.skip()`, `t.todo()`, `t.assert`, `t.mock`, `t.after()`, `t.afterEach()` and `t.waitFor()`. Use it instead of the global helpers when the code needs the current test.

## 16: How do you write subtests?

Call `t.test()` inside a test callback. The parent test does not finish until its subtests finish, and the reporter shows them nested under the parent.

```js
test("user service", async (t) => {
  await t.test("creates a user", async () => {
    const user = await createUser({ name: "Ada" });
    assert.equal(user.name, "Ada");
  });

  await t.test("rejects an empty name", async () => {
    await assert.rejects(createUser({ name: "" }));
  });
});
```

## 17: What does t.plan() do?

It tells the runner how many assertions or subtests the test should run. If the count does not match, the test fails. This helps with callback-based code where you need to prove that a callback ran.

```js
test("calls the callback twice", (t) => {
  t.plan(2);
  emitTwice((value) => assert.ok(value));
});
```

## 18: How do you run only the tests whose names match a pattern?

Pass `--test-name-pattern` with a regular expression. The runner matches it against full test names, including the names of the parent suites. You can repeat the flag to match several patterns. `--test-skip-pattern` does the opposite.

```bash
node --test --test-name-pattern="login"
node --test --test-skip-pattern="slow"
```

## 19: What hooks does the test runner provide?

There are four: `before()` runs once before the tests in a suite, `after()` runs once after them, `beforeEach()` runs before every test, and `afterEach()` runs after every test. Each one is also available on `t` inside a test as `t.before()` and so on.

## 20: How do you set a timeout for a test?

Pass a `timeout` option in milliseconds. If the test is still running when the timer expires, it fails. You can set a default for the whole run with `--test-timeout`.

```js
test("slow report", { timeout: 10_000 }, async () => {
  await generateReport();
});
```

## 21: What does the default reporter print?

The `spec` reporter prints a tree of suites and tests with pass and fail marks, durations, and error details for failures. It is the default for both terminals and pipes. You can switch with `--test-reporter`, for example to `tap`, `dot`, `junit` or `lcov`.

## 22: How does the runner tell CI that tests failed?

If any test fails, the process exits with a non-zero code, so CI marks the job as failed. A test file that crashes or exits with a non-zero code also counts as a failure. Coverage thresholds that are not met also exit with a non-zero code.

## 23: How do you run a single test file?

Pass its path after `--test`. The runner loads only that file.

```bash
node --test test/math.test.js
```

## 24: What is mock.fn() used for?

It creates a spy, which is a function that records its calls and can have its own implementation. Use it when you want to check that some code called a callback with the right arguments.

```js
import { mock, test } from "node:test";
import assert from "node:assert/strict";

test("notifies once", () => {
  const notify = mock.fn();
  saveOrder({ id: 1 }, notify);
  assert.equal(notify.mock.callCount(), 1);
});
```

## 25: How do you read the arguments of a mock call?

Each recorded call is in `mock.calls`. Each entry has an `arguments` array, a `result`, and the `this` value. Index into the array to check a specific call.

```js
const call = notify.mock.calls[0];
assert.deepEqual(call.arguments, [{ id: 1 }]);
```

## 26: Where should test files live in a project?

Two common layouts work. You can put each test next to its source file, such as `src/math.test.js`, or you can collect them under a `test/` folder. The default file patterns find both. Pick one layout and use the same one across the project so the glob patterns stay simple.

## 27: How do you skip a whole describe block?

Use `describe.skip()` or pass `skip` in the options of the `describe` call. Every test inside the block is reported as skipped.

```js
describe.skip("payment provider", () => {
  it("charges a card", async () => {});
});
```

## 28: Can the test runner run ESM and CommonJS files?

Yes. Files ending in `.mjs` are always ESM, and files ending in `.cjs` are always CommonJS. Plain `.js` files follow the `type` field in the nearest `package.json`. Use the `node:` prefix in the imports to make the built-in modules clear.

## 29: How do you assert that a promise resolves?

Use `assert.doesNotReject()` with `await`. It fails if the promise rejects, and it passes when the promise resolves. You can also `await` the promise directly, because a rejected promise already fails the test.

```js
await assert.doesNotReject(saveDraft({ title: "Hello" }));
```

## 30: What does assert.fail() do?

It throws an `AssertionError` right away with the message you pass. Use it when a branch of the test should never run, for example inside a `switch` or after an `await` that should have thrown.

```js
try {
  await submitForm();
  assert.fail("submitForm should have thrown");
} catch (error) {
  assert.equal(error.code, "INVALID_INPUT");
}
```

## 31: What do the test summary counts mean?

The summary shows how many tests ran, passed, failed, were cancelled or skipped, plus the total duration. A cancelled test is a subtest that was still running when its parent finished. The docs treat those as failures, so a non-zero cancelled count usually means a subtest was not awaited. Look at the failed count first, then the cancelled count.

## 32: What does assert.deepStrictEqual() check that deepEqual() does not?

The strict version checks that both sides have the same prototype, and it compares primitive values by type. The loose version ignores prototypes and lets `1` equal `'1'`. Use the strict version for almost all tests.

## 33: How do you add your own message to an assertion?

Most assertion methods take a message as the last argument. The message replaces the default text in the failure output, which makes failing tests easier to read.

```js
assert.equal(order.items.length, 3, "the cart should keep all three items");
```

## 34: What does assert.doesNotThrow() do?

It runs a function and fails if the function throws. It is useful for showing that a code path is safe, but a plain call in the test body already fails if it throws, so use `doesNotThrow()` mainly to make the intent clear.

## 35: What does assert.match() check?

It checks that a string matches a regular expression. The counterpart `assert.doesNotMatch()` checks that it does not match. These are shorter than checking a regex result by hand.

```js
assert.match(response.headers.get("content-type"), /^application\/json/);
```

## 36: What does the --watch flag do?

It runs the tests, then runs them again whenever a file they depend on changes. It is useful during development. Watch mode is still marked experimental in the Node.js 24 docs.

```bash
node --test --watch
```

## 37: How do you load a setup file before the tests start?

Pass `--import` with the path to the setup module. The module runs before the test files load, so you can register loaders or set up global state there. Use `--env-file` to load environment variables from a file.

```bash
node --import ./test/setup.js --env-file=.env.test --test
```

## 38: What does assert.ok() do?

It checks that a value is truthy and throws if it is not. It is the simplest assertion, but it says little about what went wrong, so prefer `equal`, `match` or `deepStrictEqual` when you can.

## 39: What happens if a test never finishes?

The test runner waits until the timeout expires. A test with a `timeout` option fails when that time passes. Without any timeout, a stuck promise can hang the whole run, so set `--test-timeout` in CI.

## 40: What is the default number of test files run in parallel?

With process isolation, Node.js runs up to `os.availableParallelism() - 1` test files at the same time. Use `--test-concurrency` to set the limit yourself. Setting it to `1` runs the files one after another.

```bash
node --test --test-concurrency=1
```

## 41: How do you check that an array contains a value?

Use `assert.ok(list.includes(value))` for a simple check. If you want a clearer failure message, assert on the array itself, for example `assert.deepEqual(list.filter(...), [...])`. Checking the whole array tells you more when the test fails, because the diff shows what was actually there.

## 42: What does describe.only() do?

It works like `test.only()`, but it marks a whole group. With `--test-only`, only the marked groups and tests run. Remove it before you commit, because a stray `only` hides the rest of the suite in CI runs that pass the flag.

## 43: How do you check the output of a function that prints to the console?

You can replace `console.log` with a spy using `mock.method(console, 'log')`. Then check the recorded calls and restore the original method. Restoring it matters, because the reporter also writes to the console.

## 44: What is assert.ifError() for?

It checks that a value is `null` or `undefined`, and it throws if the value is an error. It is useful in callback-style code, where the first argument is an error or `null`.

## 45: How do you test a function that uses process.exit?

Stub the call with `mock.method(process, 'exit', () => {})` so the process keeps running. Then check the recorded calls. Without the stub, the real exit would end the test process before the runner can report the results.

## 46: What does assert.notDeepStrictEqual() check?

It checks that two values are not deeply equal under the strict rules. Pair it with a positive check when the test should prove both that something changed and what it changed to, because a single "not equal" check passes for many wrong results.

## 47: How do you run tests written in TypeScript?

Node.js can run `.ts` files directly through type stripping, which is on by default in the Node.js 24 line. Import other files with their `.ts` extension, and write test files named `*.test.ts`. The runner finds them with the same patterns as JavaScript files.

## 48: What does type stripping not do for tests?

It removes type annotations but does not check the types. A test with a type error still runs. Run `tsc --noEmit` as a separate step if you want type checks, and avoid syntax that needs transforms, such as enums and namespaces.

## 49: How do you see the full error for a failed assertion?

The spec reporter prints the message, a diff of the expected and actual values, and the stack trace. For a long diff, read the expected and actual lines at the top of the block first. The stack trace points to the failing assertion line in your test file.

## 50: Why is it a good idea to keep test files small and focused?

Small files load faster and run in isolation with less shared state. They also make the test names clear in the output and make it easier to use `--test-name-pattern` to run one area. A single large file is harder to debug when one test fails.

# Moderate Questions (51-100)

## 51: How do you organize tests for a project that has both unit and integration tests?

Name the files by kind, such as `*.unit.test.js` and `*.integration.test.js`, or keep them in separate folders. Then run each group with its own glob in `package.json` scripts. This lets CI run the fast unit tests on every push and the slower integration tests less often.

```json
{
  "scripts": {
    "test:unit": "node --test \"src/**/*.unit.test.js\"",
    "test:integration": "node --test \"test/integration/**/*.test.js\""
  }
}
```

## 52: How do you run several name patterns at once?

Repeat `--test-name-pattern` once for each pattern. A test runs if its full name matches any of them. You can combine it with `--test-skip-pattern`, and when both are set, a test has to match the first and must not match the second.

```bash
node --test --test-name-pattern="login" --test-name-pattern="logout"
```

## 53: What are test tags, and how are they different from name patterns?

Tags are labels you attach to tests and suites, such as `db` or `slow`. You filter them with a boolean expression instead of matching names, which works better when a label cuts across many files. The feature was added in Node.js 24.19 and is still marked early development, so the flag name may change.

## 54: What does --test-only change in a CI pipeline?

With `--test-only`, the runner executes only tests and suites that were marked with `only`. It is a safety net: if someone commits an `only` by mistake, CI runs just that test and the failure is visible. Without the flag, `only` markers are ignored and the full suite runs.

## 55: How do you split a test run across several CI machines?

Use `--test-shard=<index>/<total>`. Each machine gets a different index, and the runner assigns test files to shards so that the work is split without overlap. Combine the shard results with a JUnit report that each job uploads.

```bash
node --test --test-shard=1/3
node --test --test-shard=2/3
node --test --test-shard=3/3
```

## 56: How do you produce a JUnit XML report for CI?

Pass the `junit` reporter and a destination. The destination flag takes the same position as the reporter flag, so the two line up in order. You can also send the spec output to the terminal at the same time by repeating both flags.

```bash
node --test \
  --test-reporter=spec \
  --test-reporter=junit \
  --test-reporter-destination=stdout \
  --test-reporter-destination=results/junit.xml
```

## 57: What does --test-timeout do?

It sets a default timeout, in milliseconds, for every test in the run. A test-level `timeout` option still wins over it. Use it in CI to stop a hung test from holding the job until the platform kills it.

```bash
node --test --test-timeout=30000
```

## 58: What does --test-force-exit do and when is it a bad idea?

It makes the process exit after the tests finish, even if handles such as servers, sockets or timers are still open. It hides resource leaks, so use it only as a temporary fix. The better fix is to close the handles in an `after()` hook or unref timers the test does not need.

## 59: How do you rerun only the tests that failed last time?

Pass `--test-rerun-failures` with a path to a state file. The runner records which tests passed and which failed, and the next run with the same file reruns only the failures. It is useful for slow suites, but it can also hide flaky tests, so track the reruns in your CI results.

```bash
node --test --test-rerun-failures=.test-state.json
```

## 60: How do you collect code coverage with node:test?

Start Node.js with `--experimental-test-coverage`. The runner prints a coverage table after the tests finish. The feature is still marked experimental in the Node.js 24 docs, so pin your Node.js version in CI when you depend on the numbers.

```bash
node --test --experimental-test-coverage
```

## 61: How do you include or exclude files from coverage?

Use `--test-coverage-include` and `--test-coverage-exclude`, each of which takes a glob. Test files are excluded by default, and `node_modules` and core modules are excluded unless you include them. If you set both flags, a file must match an include glob and must not match an exclude glob.

```bash
node --test --experimental-test-coverage \
  --test-coverage-include="src/**" \
  --test-coverage-exclude="src/generated/**"
```

## 62: How do you fail the build when coverage is too low?

Set a threshold with `--test-coverage-lines`, `--test-coverage-branches` or `--test-coverage-functions`. If the total for that metric is under the threshold, the process exits with code 1. These flags are experimental too, so check your Node.js version before you add them to CI.

```bash
node --test --experimental-test-coverage --test-coverage-lines=80
```

## 63: How do you generate an LCOV file for a coverage tool?

Add the `lcov` reporter and send its output to a file. Tools such as Codecov and many editor plugins read LCOV, so you can keep the default spec output in the terminal and write the coverage file at the same time.

```bash
node --test --experimental-test-coverage \
  --test-reporter=spec --test-reporter=lcov \
  --test-reporter-destination=stdout --test-reporter-destination=coverage/lcov.info
```

## 64: What is a snapshot test?

A snapshot test serializes a value to a string and compares it with a value stored in a snapshot file from an earlier run. Use it for output that is large and stable, such as a rendered HTML string or an API response shape. Snapshot testing is stable in the Node.js 24 line, so it no longer needs an experimental flag.

## 65: How do you create and update snapshots?

Call `t.assert.snapshot(value)` inside the test. The first run with `--test-update-snapshots` writes the snapshot file, and later runs without the flag compare against it. Review the snapshot file diff in code review, because a changed snapshot can also mean a real bug.

```js
import { test } from "node:test";

test("renders a summary", (t) => {
  t.assert.snapshot(renderSummary({ total: 3 }));
});
```

```bash
node --test --test-update-snapshots
```

## 66: Where does the runner store snapshot files?

It writes one file per test file, named after the test file with a `.snapshot` extension, such as `math.test.js.snapshot`. Each snapshot inside it is named after the test and a counter. Commit the snapshot files with the tests so every run compares against the same values.

## 67: How do you snapshot a file on disk?

Use `t.assert.fileSnapshot(value, path)`. It compares the value with the content of the file at that path, and the file is created or updated with `--test-update-snapshots`. This suits generated files, such as a config or a schema, that are meant to live in the repo.

```js
test("writes the openapi document", (t) => {
  t.assert.fileSnapshot(buildOpenApi(), "./snapshots/openapi.json");
});
```

## 68: How do you stop snapshots from changing because of dates or random IDs?

Replace the unstable values before you snapshot. You can pass a fixed clock, a seeded ID generator, or a custom serializer that masks the fields. Without this, every run writes a new snapshot, and the diff hides the real change.

## 69: How do you customize the snapshot file path?

Call `snapshot.setResolveSnapshotPath(fn)` once at the start of the run, for example in a setup module. The function receives the test file path and returns the snapshot path. Use it when you want all snapshots in one folder instead of next to the tests.

```js
import { snapshot } from "node:test";
import path from "node:path";

snapshot.setResolveSnapshotPath((testFile) =>
  path.join("snapshots", path.basename(testFile) + ".snap"),
);
```

## 70: How do you add a serializer for snapshots?

Call `snapshot.setDefaultSnapshotSerializers()` with an array of functions. Each serializer takes a value and returns a string that the snapshot stores. Serializers keep your snapshot files readable, for example by printing a `Date` as an ISO string.

## 71: What does mock.fn() return, and how do you give it a behavior?

It returns a function that records calls. With one argument, `mock.fn(original)` wraps an existing function in a spy. With two, `mock.fn(original, implementation)` replaces the behavior with the implementation. Use `mock.mockImplementationOnce()` on the `mock` property of the returned function to change the result of a single call.

```js
const fetchUser = mock.fn(async (id) => ({ id, name: "Ada" }));
fetchUser.mock.mockImplementationOnce(async () => {
  throw new Error("network down");
});
```

## 72: What is the difference between mock.fn() and mock.method()?

`mock.fn()` creates a new function. `mock.method(object, name)` replaces an existing method on an object and records its calls. Use `mock.method` for collaborators, such as a logger or a database client, that you call through an object.

```js
const logger = { warn() {} };
const warn = mock.method(logger, "warn");
handleBadInput(logger, "empty field");
assert.equal(warn.mock.callCount(), 1);
```

## 73: Why does a mock need to be restored?

A mocked method stays replaced until you restore it, and that can break later tests in the same file. Mocks made through `t.mock` are restored when the test ends. For mocks made with the top-level `mock` object, call `mock.restoreAll()` in an `afterEach()` hook.

## 74: What are mock.getter(), mock.setter() and mock.property() for?

They mock object properties instead of methods. `mock.getter()` and `mock.setter()` replace the accessor functions. `mock.property()` replaces the value of a plain property and lets you check how the code reads or writes it. Use them when code depends on a property and you need a controlled value.

## 75: How do you use mock.module() to replace an import?

Start Node.js with `--experimental-test-module-mocks`, then call `mock.module()` before you import the code under test. Pass the replacement in `exports`. Because static imports load first, import the code with `await import()` after the mock is set up.

```js
// node --experimental-test-module-mocks --test
import { mock, test } from "node:test";
import assert from "node:assert/strict";

mock.module("./db.js", {
  exports: { getUser: async () => ({ id: 1, name: "Ada" }) },
});

test("loads the user through the mocked db", async () => {
  const { loadProfile } = await import("./profile.js");
  assert.equal((await loadProfile(1)).name, "Ada");
});
```

## 76: How do you test code that uses setTimeout without waiting?

Enable the timer mock with `t.mock.timers.enable({ apis: ['setTimeout'] })` inside the test, then advance time with `t.mock.timers.tick(ms)`. The callback runs as soon as the fake clock reaches its due time. The timers mock is restored automatically when the test ends.

```js
test("retries after one second", (t) => {
  t.mock.timers.enable({ apis: ["setTimeout"] });
  const retry = mock.fn();
  setTimeout(retry, 1000);
  t.mock.timers.tick(999);
  assert.equal(retry.mock.callCount(), 0);
  t.mock.timers.tick(1);
  assert.equal(retry.mock.callCount(), 1);
});
```

## 77: How do you test code that depends on Date?

Enable the `Date` API in the mock, and pass a starting time with `now`. Use `setTime()` to jump to a specific moment. Moving the clock with `setTime()` does not run timers that were due in the past, so use `tick()` if you want them to fire.

```js
t.mock.timers.enable({ apis: ["Date"], now: new Date("2026-01-01T00:00:00Z") });
t.mock.timers.setTime(new Date("2026-06-01T00:00:00Z").getTime());
```

## 78: What are the limits of timer mocking?

Only the timers you list in `apis` are faked, and they are faked for `node:timers` and the global functions. Promise callbacks run on the microtask queue and are not controlled by `tick()`, so after you advance the clock you still need `await` to let them run. Fake only what the test needs, because a broad mock makes unrelated code hang.

## 79: How do you test a debounce function with timers?

Enable `setTimeout` (and `Date` if the code reads the clock), call the function several times, and then tick past the delay. Check that the target ran once, with the last arguments. This is faster and more reliable than sleeping in the test.

```js
test("debounce calls once with the last value", (t) => {
  t.mock.timers.enable({ apis: ["setTimeout"] });
  const save = mock.fn();
  const debounced = debounce(save, 300);
  debounced("a");
  t.mock.timers.tick(100);
  debounced("b");
  t.mock.timers.tick(299);
  assert.equal(save.mock.callCount(), 0);
  t.mock.timers.tick(1);
  assert.deepEqual(save.mock.calls[0].arguments, ["b"]);
});
```

## 80: What does t.waitFor() do?

It calls a function over and over until that function stops throwing, or until the timeout runs out. You can set `interval` and `timeout` in milliseconds. It is a good fit for checking eventually consistent state, such as a background job that writes a row, but you should avoid it when a direct signal, such as an event or promise, exists.

```js
await t.waitFor(
  () => {
    assert.equal(queue.size(), 0);
  },
  { interval: 20, timeout: 2000 },
);
```

## 81: When should you use before() and when should you use beforeEach()?

`before()` runs once for the whole suite, so it fits expensive setup such as starting a server or opening a database connection. `beforeEach()` runs before each test, so it fits setup that must be fresh for every test, such as resetting a fixture. Use `beforeEach()` for state and `before()` for resources.

## 82: How do you clean up after a test even when it fails?

Register the cleanup with `t.after()` inside the test, or use `afterEach()` at the suite level. Both run after the test body, whether it passed or failed. Doing cleanup at the end of the test body is not enough, because a failing assertion throws before it gets there.

```js
test("writes a temp file", async (t) => {
  const dir = await mkdtemp(path.join(os.tmpdir(), "svc-"));
  t.after(() => rm(dir, { recursive: true, force: true }));
  await writeReport(dir);
});
```

## 83: How do you run tests in a suite at the same time?

Pass `concurrency` as an option on the `describe` or `test` call. A number sets the maximum number of tests that run at once, and `true` lets all scheduled async tests run together. Tests inside that suite then overlap, which speeds up slow I/O tests. The default is one at a time, so the option is opt-in.

```js
describe("remote APIs", { concurrency: 4 }, () => {
  it("fetches users", async () => {});
  it("fetches orders", async () => {});
});
```

## 84: What is the risk of running tests concurrently?

Tests that share a port, a file path, a database row or a global variable can interfere with each other. A test that changes `process.env` while another reads it is a common cause of flaky failures. Give each test its own resources, such as a random port from `listen(0)` and a temp directory from `mkdtemp()`.

## 85: How does the runner isolate test files by default?

Each test file runs in its own child process, and a file passes if the process exits with code 0. This keeps globals, module state and timers from leaking between files. The trade-off is startup cost per file, which is why the runner limits how many run at once with `--test-concurrency`.

## 86: When would you turn off process isolation?

Use `--test-isolation=none` when startup cost dominates, for example with a very large number of small files, or when you need to debug in a single process. All files then share one process, so a global change in one file can affect the others. The runner also runs top-level tests one at a time in that mode.

```bash
node --test --test-isolation=none
```

## 87: How do you start a database once for the whole run?

Use a global setup module and pass it with `--test-global-setup`. It exports `globalSetup` and `globalTeardown` functions. The setup runs once before any test file starts, and the teardown runs once after the last one finishes.

```bash
node --test --test-global-setup=./test/global-setup.js
```

## 88: How do test files get data from a global setup, since they run in separate processes?

Global setup runs in a different process from each test file, so you cannot share objects or variables. Write the connection details to an environment variable with `process.env` before the tests start, or write them to a file that the tests read. Pick the approach that also works in CI.

## 89: What does watch mode re-run, and how do you control it?

Watch mode restarts the tests when files change. Use `--watch-path` to watch extra folders, such as a source folder that the tests import, and `--watch-preserve-output` to keep earlier output on screen. Watch mode is experimental, so it is best as a local dev tool and not as a CI step.

```bash
node --test --watch --watch-path=src --watch-preserve-output
```

## 90: How do you test an HTTP server without a fixed port?

Start the server on port `0`, which asks the OS for a free port, and read the port from `server.address()`. Close the server in an `after()` hook. This avoids clashes when several test files run at the same time.

```js
let server;
let baseUrl;

before(async () => {
  server = createApp().listen(0);
  await once(server, "listening");
  baseUrl = `http://127.0.0.1:${server.address().port}`;
});

after(() => new Promise((resolve) => server.close(resolve)));
```

## 91: How do you run the test runner from your own script?

Use `run()` from `node:test`. It returns a stream of test events, so you can pipe it to a reporter and control the options in code. Options include `files`, `concurrency`, `timeout`, `isolation`, `testNamePatterns` and `coverage`. This is how you build a custom test command.

```js
import { run } from "node:test";
import { spec } from "node:test/reporters";
import process from "node:process";

run({ files: ["./test/a.test.js", "./test/b.test.js"], concurrency: 2 })
  .compose(spec)
  .pipe(process.stdout);
```

## 92: How do you write a custom reporter?

A reporter is a function that receives the test event stream and yields text. You can write it as an async generator that loops over the events and handles types such as `test:pass` and `test:fail`. Pass it with `--test-reporter` and the path to the module.

```js
export default async function* customReporter(source) {
  for await (const event of source) {
    if (event.type === "test:fail") {
      yield `FAILED: ${event.data.name}\n`;
    }
  }
}
```

## 93: How do you test an error's code and not only its message?

Pass an object with `code` to `assert.throws()` or `assert.rejects()`. Messages change when someone rewords them, but codes are stable, so the code check is the more useful one. You can check several properties at once in the same object.

```js
await assert.rejects(login({ password: "" }), {
  name: "ValidationError",
  code: "EMPTY_PASSWORD",
});
```

## 94: How do you add a custom assertion?

Call `assert.register(name, fn)`. The function receives the arguments of the call, and it should throw an `AssertionError` when the check fails. If an assertion with the same name already exists, the new one replaces it, so pick a distinctive name.

## 95: How do you skip tests based on the environment?

Pass a boolean expression as the `skip` option. Use a string when you want a message in the output, such as the missing setting. This keeps the tests in the file but marks them as skipped when the dependency is not there.

```js
test(
  "sends email",
  { skip: !process.env.SMTP_HOST && "SMTP_HOST is not set" },
  async () => {
    await sendWelcome("ada@example.com");
  },
);
```

## 96: How do you track a known bug without failing CI?

Mark the test with `todo` and a short message. The test runs, the failure appears in the output as a todo, and the run still passes. When someone fixes the bug, the test starts passing, and you can remove the marker so it becomes a normal test.

## 97: How do you test code that reads a stream?

Collect the chunks with `for await` or with `stream/promises` helpers, then compare the result. Use `pipeline()` from `node:stream/promises` so that errors reject the promise and the test fails. Without it, an error inside the stream can slip past an unawaited assertion.

```js
import { pipeline } from "node:stream/promises";

test("transforms a CSV stream", async () => {
  const chunks = [];
  await pipeline(
    Readable.from(["a", "b"]),
    async function* (source) {
      for await (const chunk of source) yield chunk.toUpperCase();
    },
    async function (source) {
      for await (const chunk of source) chunks.push(chunk);
    },
  );
  assert.deepEqual(chunks, ["A", "B"]);
});
```

## 98: How do you test a function that uses process.env?

Save the original value, set the variable inside the test, and restore it in `t.after()`. Do the same for the whole `process.env` object if the code reads many keys. Setting it at the top of the file leaks into other tests, especially when tests run concurrently.

## 99: Why does a test pass locally and fail in CI?

Common causes are time zones, locale settings, file system order, a missing environment variable, a port that is already taken, and tests that depend on the order they run in. Print the environment that matters in a `t.diagnostic()` line, and run the suite with `--test-randomize` to find order-dependent tests early.

## 100: What belongs in the CI step for the test runner?

Run `node --test` with a clear reporter, a default timeout and the JUnit file for the CI viewer. Add coverage thresholds if the team uses them, and fail the job on any non-zero exit code. Keep the Node.js version pinned, because the test runner and its experimental flags change between releases.

```bash
node --test --test-timeout=60000 \
  --test-reporter=spec --test-reporter=junit \
  --test-reporter-destination=stdout --test-reporter-destination=junit.xml
```

# Advanced Questions (101-150)

## 101: How does process isolation work under the hood?

The parent process starts one child Node.js process per test file, with a concurrency limit. Each child runs the file as a normal script, and the parent collects the child's test output and exit code. A file passes when its child exits with code 0. This is why a file that does not use `node:test` still counts as a test if it exits cleanly.

## 102: Why does concurrency on a test not mean parallel execution?

Concurrency inside a file means overlapping async work on one event loop. It helps with I/O waits, such as network calls, but CPU-heavy code still runs one piece at a time. Parallel work across files needs separate processes, which is what the file-level `--test-concurrency` flag controls.

## 103: What changes when you use --test-isolation=none?

All test files are imported into the runner process, and the top-level tests run one at a time. Module state, globals, `process.env`, timers and `mock.module()` registrations are shared between files. The mode is faster, but a change made by one file can break another, so it needs more discipline in the test code.

## 104: How does the runner keep results in order when tests overlap?

The runner reports each result as soon as it is known, but it keeps the reporting order matching the order in which tests were declared. This means a slow early test can hold back the display of faster later results in the output, even though they have already finished. Keep that in mind when you read timing in a long run.

## 105: What happens to asynchronous work that outlives its test?

If a subtest is created after its parent test has finished, the subtest is marked as failed and reported later. An `uncaughtException` or `unhandledRejection` that comes from a finished test is marked as a failure and reported as a top-level diagnostic. Clean up timers, sockets and promises before the test returns, so the reporter does not see stray work.

## 106: How do you build a custom reporter that counts failures by suite?

Read the events from the `TestsStream`. Use `test:enqueue` and `test:dequeue` to track the queue, `test:pass` and `test:fail` for outcomes, and `test:summary` for totals. Keep a map of counts by the `file` or `nesting` value on each event, then print it at the end.

## 107: How does code coverage get collected?

Coverage uses V8 coverage data. When you pass `--experimental-test-coverage`, the runner collects the data for each child process and merges it into one report, and it emits a `test:coverage` event for the reporters. Source maps help when you run TypeScript or a bundled build, because the report must map back to the source lines that the team reads.

## 108: How do you exclude a block of code from coverage?

Use the `node:coverage` comment directives. A `/* node:coverage disable */` comment and a matching `/* node:coverage enable */` comment wrap a region, and `/* node:coverage ignore next */` skips the next line or a given number of lines. Use these sparingly. Teams often abuse them to hide untested branches, which defeats the purpose of the report.

## 109: Why can coverage look lower than expected in a process-isolated run?

Each test file is loaded in its own process, so a shared helper module is counted once per process and then merged. The merged report is still correct, but thresholds are computed on the totals. If you see missing files, check the include and exclude globs, because test files are excluded by default and files outside the test imports are never loaded.

## 110: How should a team set coverage thresholds?

Set the threshold a little below the current number, and raise it when the number goes up. This is a ratchet. A fixed high target, set on day one, often leads to tests written only to hit a number. Pair the threshold with a review of uncovered files, so the gate measures what matters.

## 111: How does mock.module() change what an import returns?

It registers a replacement for a module specifier, and later `import()` calls of that specifier receive the mock. Static imports are resolved before your test code runs, so only dynamic imports after the call see the mock unless you load them in a setup module. The `cache` option decides whether repeated imports share one mock object or create new ones.

## 112: Should you use mock.module() or pass dependencies in?

Prefer passing dependencies in as arguments, because it is simpler and needs no experimental flag. Use `mock.module()` when the code under test imports something you cannot change, such as a third-party client that is created at module load time. Treat it as an experimental tool and keep the number of module mocks small.

## 113: How do mock timers replace the real clock?

The mock swaps the global timer functions, and the `node:timers` exports, for fake versions that store callbacks in a queue. `tick()` advances the fake clock and runs due callbacks in order. Real I/O does not advance the fake clock, so a test that waits for a network reply under a fake timer will hang unless the test ticks or resolves the I/O itself.

## 114: Why do snapshot diffs sometimes point at the wrong test after an edit?

Snapshot keys combine the full test name and a counter of snapshot calls in that test. If you insert a snapshot call early in a test, every later key shifts, and the diff shows several changed snapshots that did not really change. Give each snapshot call a clear position, and keep one snapshot per test where you can.

## 115: When is fileSnapshot() better than snapshot()?

Use `fileSnapshot()` when the output is a real file in the repo, such as a generated config, a schema or a migration. The file is what code review sees, and the test keeps it in sync. Use `snapshot()` for values that only exist in memory, because they live inside the snapshot file and not as a separate artifact.

## 116: How do you find a flaky test in a large suite?

Run the suite several times with `--test-rerun-failures` or with a loop in CI, and record which tests fail only some of the time. Use JUnit output to compare durations, since a test that is near its timeout is often the flaky one. Move a confirmed flaky test to `todo` with a link to the ticket, instead of letting it block every merge.

## 117: What problems come with splitting tests across shards?

Shards split work by test file, not by test, so one slow file can keep a shard busy long after the others finish. Balance the load by splitting big files, or by adding a timing step that reorders the files. Make sure every shard runs the same set of files, or some tests will never run.

## 118: Why does a test run hang after all tests have finished?

An open handle such as a server, a socket, an interval timer or a database pool keeps the event loop alive, so the process does not exit. Close the handles in `after()` or `t.after()`, and call `unref()` on timers the test does not need. Use `--test-force-exit` only as a temporary fix, because it hides the leak.

## 119: How should global setup and teardown be designed?

Keep setup small and idempotent, and make sure teardown runs even when tests fail. Because the tests run in other processes, pass connection details through environment variables or files, not through objects. A broken setup usually fails every test, so log clear messages and keep the module fast.

## 120: What does watch mode actually track?

Watch mode restarts the run when files that the tests depend on change, and when files in any folder given with `--watch-path` change. Code that is loaded through paths the watcher does not see will not trigger a rerun. Add the source folders to `--watch-path`, and treat watch mode as a local tool, since it is still experimental.

## 121: How would you run different suites with different settings from one script?

Call `run()` once per suite, with its own `files`, `isolation`, `concurrency` and `timeout`. Pipe each run's stream into the same reporter, or into separate reporters, and keep a combined exit code. This is useful in a monorepo where unit tests can run in one process and integration tests need their own isolation.

## 122: How do you stop a test run that is still going?

Create an `AbortController` and pass its `signal` to `run()`, or to an individual `test()` or hook. Aborting cancels the work that is still running, and the runner reports those tests as cancelled. Use this when a CI job receives a shutdown signal, so the run does not keep going after the job is gone.

## 123: How do test runs integrate with tracing?

Node.js emits tracing events for test execution, and the docs describe how to connect them to OpenTelemetry-style tooling. Context propagation uses `bindStore()` so that spans created in a test keep their parent. This is useful when a slow end-to-end test should show each step in a trace view. Treat the feature as an advanced option and check its stability in your Node.js version.

## 124: How does a helper function get the current test without receiving t?

Call `getTestContext()` from `node:test`. It returns the `TestContext` of the test that is running. Use it in shared helpers for things such as adding diagnostics or registering cleanup, but prefer passing `t` explicitly when the helper is part of a public API, because the implicit context is harder to follow.

## 125: How does randomized execution help, and how do you reproduce a failure?

With `--test-randomize`, the runner shuffles the test files and the queued tests inside each file, which exposes order-dependent tests. The seed it used is printed in the test summary. Pass that seed to `--test-random-seed=<number>` to replay the exact order that failed. The `run()` API has matching `randomize` and `randomSeed` options.

## 126: Why can module state leak between files when isolation is off?

Node.js caches each module after the first import, so a file that changes a shared module, such as a config object or a singleton client, changes it for every later file in the same process. With process isolation, each file gets a fresh module cache. Without it, tests that rely on a clean cache need to reset the state themselves in `beforeEach()`.

## 127: What does TypeScript type stripping not support?

Type stripping only removes syntax that has no runtime effect, so it cannot handle constructs that need code generation. Enums, namespaces and parameter properties in classes are the usual problem cases. The `--experimental-transform-types` flag adds support for those, but it is still experimental, so most teams avoid them in test code.

## 128: What breaks when TypeScript tests use path aliases?

Type stripping does not rewrite imports, so an alias such as `@app/utils` from `tsconfig.json` `paths` fails at runtime. Use relative imports with the `.ts` extension, or set up a runtime resolver through `--import`. Also keep in mind that imports need the `.ts` extension for the runtime, even though editors often hide that detail.

## 129: Does node:test check types?

No. The runner executes the code after stripping the types, so a wrong type does not fail a test. Run `tsc --noEmit` as its own step in CI, and install `@types/node` so the `node:test` and `node:assert` declarations type-check in your test files.

## 130: How do you migrate tests from Jest to node:test?

Map the common pieces: `expect(x).toBe(y)` becomes `assert.equal(x, y)`, `jest.fn()` becomes `mock.fn()`, and `jest.useFakeTimers()` becomes `mock.timers`. `jest.mock()` is hoisted above imports, so the closest equivalent is `mock.module()` followed by a dynamic `import()`. Snapshot files will need to be regenerated, and DOM tests need a separate environment such as jsdom.

## 131: What do you lose when you move from Mocha and Chai to node:test?

Mocha's `describe` and `it` carry over almost unchanged. Chai's `expect` style has no direct match, so the checks become `node:assert` calls. You also lose plugins, such as Chai plugins and Mocha reporters that are not in the built-in list, so check each plugin you depend on before you move.

## 132: How does node:test compare with Vitest or Jest for a team?

`node:test` has no runtime dependency, starts quickly, and runs well in CI with JUnit and coverage support. It has fewer matchers, no built-in DOM environment, and fewer third-party plugins. Vitest and Jest give richer matchers, watch UIs and browser-like environments. A small Node.js service often fits `node:test`, while a large front-end project usually does not.

## 133: How do you make time-dependent code easy to test without mocking globals?

Pass the clock in. A function can accept a `now()` function with a default of `() => Date.now()`, and the test passes a fixed value. This is simpler and more reliable than replacing `Date`, and it works the same in every Node.js version and runner.

```js
export function isExpired(expiresAt, now = () => Date.now()) {
  return now() >= expiresAt;
}

test("expired at the boundary", () => {
  assert.equal(
    isExpired(1000, () => 1000),
    true,
  );
});
```

## 134: The suite was fast until someone turned on process isolation. What do you check?

Isolation adds a Node.js startup for each file, so many tiny files cost more than a few large ones. Check the per-file durations in the JUnit report, then merge tiny files or lower the per-file overhead, for example by avoiding heavy imports at the top of each file. Use `--test-concurrency` to match the number of CPU cores that the CI runner has.

## 135: A mock.module() call has no effect. What should you check?

Confirm that the run used `--experimental-test-module-mocks`, because without the flag the call does nothing useful. Then confirm that the code under test is loaded after the mock with a dynamic `import()`, and that no earlier file imported the same module in the same process. With isolation off, a module that was loaded by another file keeps its original binding.

## 136: Coverage shows 0% for a source file. How do you debug it?

Check that a test actually imports the file, because files that no test loads are not in the report unless you use `--test-coverage-include-all`. Then check the include and exclude globs, and confirm the file is not under `node_modules`. For TypeScript, confirm that source maps are available, so the coverage can map back to the source lines.

## 137: A test passes alone and fails in the full run. What is the likely cause?

Something earlier in the run left state behind, such as a changed `process.env` value, a mock that was not restored, a timer that was not cleared, or a port that another test still holds. Run the suite with `--test-randomize` and a fixed seed to reproduce the order, then find the test that leaves the state behind.

## 138: The CI job hangs and prints nothing. How do you find out why?

Run it with `--test-timeout` set, so the stuck test fails and prints its name. Look for open handles, such as a server or a database pool that is never closed, and check whether a test waits on a promise that never resolves. Use `--test-force-exit` only to unblock the job while you fix the cause.

## 139: What are the security concerns when running tests in CI?

Test files run arbitrary code with the same permissions as the job, so process isolation is not a sandbox. Do not run pull request code with production secrets in the environment, and be careful with workflows that check out untrusted code in a trusted context. Keep the secrets for integration tests in a separate job that only runs on protected branches.

## 140: How do you keep secrets out of snapshot files and diagnostics?

Add a serializer that masks token-like fields before the snapshot is written, and avoid passing raw config objects to `t.diagnostic()`. Snapshot files are committed to the repo, so anything that a test prints or snapshots can leak. Review new snapshot files in code review for this reason.

## 141: How do you manage test data across many tests?

Use small factory functions that build valid objects with overrides, and keep fixtures in one folder with clear names. Use fixed seeds for any random data, and use a unique ID for each test when data is written to a shared database. Factories keep each test readable, because only the fields that matter for that test are set.

## 142: How do you test a CLI tool with node:test?

Run the binary with `execFile` from `node:child_process`, using `promisify`, and check the exit code, stdout and stderr. Use a temp directory for any files the tool writes, and pass the arguments as an array, not as a shell string. This tests the tool the way users run it.

```js
import { execFile } from "node:child_process";
import { promisify } from "node:util";
import assert from "node:assert/strict";

const run = promisify(execFile);

test("prints the version", async () => {
  const { stdout } = await run(process.execPath, ["./bin/cli.js", "--version"]);
  assert.match(stdout, /^\d+\.\d+\.\d+/);
});
```

## 143: How do you load fixture files relative to the test file in ESM?

Use `import.meta.dirname` (available in Node.js 20.11 and later) or `new URL('./fixtures/x.json', import.meta.url)`. Relative paths based on `process.cwd()` break when the runner starts from another folder, which happens in monorepos and in watch mode.

```js
const fixturePath = new URL("./fixtures/user.json", import.meta.url);
const user = JSON.parse(await readFile(fixturePath, "utf8"));
```

## 144: Is node:test a good tool for performance benchmarks?

No. Timing checks in a test are noisy, especially on shared CI runners, and they often fail for reasons that have nothing to do with the code. Use a benchmark tool for numbers you track over time, and keep the test runner for correctness. If you must check speed in a test, use a generous limit and a check on relative work, such as the number of calls.

## 145: What makes a test brittle, and how do you avoid it?

Tests break when they check implementation details, such as the exact order of internal calls, or the exact text of a log line that is not part of the contract. Assert on observable results, use `t.plan()` when callbacks must run, and avoid `if` statements in tests because they can skip the assertions without anyone noticing.

## 146: How would you set up tests for a monorepo with several packages?

Give each package its own `test` script, and use the `cwd` option or `run()` in a root script to run them. Share one global setup module for expensive resources, and pass connection details through environment variables. Shard by package in CI, so a failing package shows up as its own job.

## 147: How do you combine JUnit results from several shards?

Each shard writes its own JUnit XML file, so CI needs a merge step. Upload every file as an artifact, then use a small script or a CI feature to join the `testsuite` elements into one report. Make the file names unique per shard, or the uploads overwrite each other.

## 148: How do you debug a failing test on your machine?

Filter to the test with `--test-name-pattern` and `--test-only` if needed, and use `--test-isolation=none` so everything runs in one process. Attach a debugger with `--inspect-brk` to that process. Use `t.diagnostic()` for values you want to see in the output without changing the assertion.

## 149: Why should tests avoid real waits such as setTimeout with a fixed delay?

Fixed delays make the suite slow and still flaky, because the machine may need more time than the delay allows. Wait for the actual signal instead, such as an event, a promise or `t.waitFor()`, and use mock timers when the code only needs the clock. A test that waits for a real event is usually more reliable than one that waits for a number of milliseconds.

## 150: A suite with 2,000 tests takes 15 minutes in CI. How do you speed it up?

Start with the JUnit durations and find the slowest files and tests. Replace real network calls and slow resources with fakes or a shared global setup, and use `concurrency` for suites that wait on I/O. Shard the run across several CI jobs, and check that process isolation and concurrency are set to match the runner's CPU count. Measure after each change so you know which step helped.
