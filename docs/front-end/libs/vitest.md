# Vitest Interview Questions and Answers

_Last updated: December 9, 2026_

150 Vitest interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers target Vitest 5 (5.1.x), the current stable line at the time of writing. They assume Node.js 22.12 or newer and Vite 6.4 or newer. Where an older option still shows up in real projects, such as the `workspace` setting from Vitest 3.2 and earlier, the answer says so and names the newer replacement.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Vitest?](#1-what-is-vitest)
- [2: How do you install Vitest in a project?](#2-how-do-you-install-vitest-in-a-project)
- [3: What does the vitest command do when you run it with no arguments?](#3-what-does-the-vitest-command-do-when-you-run-it-with-no-arguments)
- [4: How do you write a basic test in Vitest?](#4-how-do-you-write-a-basic-test-in-vitest)
- [5: What file names does Vitest look for by default?](#5-what-file-names-does-vitest-look-for-by-default)
- [6: Where does Vitest read its configuration from?](#6-where-does-vitest-read-its-configuration-from)
- [7: What is the difference between test and it in Vitest?](#7-what-is-the-difference-between-test-and-it-in-vitest)
- [8: What is describe used for?](#8-what-is-describe-used-for)
- [9: What does expect do?](#9-what-does-expect-do)
- [10: What is the difference between toBe and toEqual?](#10-what-is-the-difference-between-tobe-and-toequal)
- [11: What are the common hooks in Vitest?](#11-what-are-the-common-hooks-in-vitest)
- [12: How do you run setup and teardown code around each test?](#12-how-do-you-run-setup-and-teardown-code-around-each-test)
- [13: What does test.skip do?](#13-what-does-testskip-do)
- [14: What does test.only do?](#14-what-does-testonly-do)
- [15: What does test.todo do?](#15-what-does-testtodo-do)
- [16: How do you run only some tests from the command line?](#16-how-do-you-run-only-some-tests-from-the-command-line)
- [17: How do you run Vitest once in CI?](#17-how-do-you-run-vitest-once-in-ci)
- [18: What does the --coverage flag do?](#18-what-does-the---coverage-flag-do)
- [19: What is the environment option in Vitest?](#19-what-is-the-environment-option-in-vitest)
- [20: What is the globals option?](#20-what-is-the-globals-option)
- [21: What are vi.fn() mocks used for?](#21-what-are-vifn-mocks-used-for)
- [22: What is vi.spyOn() and how is it different from vi.fn()?](#22-what-is-vispyon-and-how-is-it-different-from-vifn)
- [23: How do you undo a mock after a test?](#23-how-do-you-undo-a-mock-after-a-test)
- [24: What is the difference between mockClear, mockReset and mockRestore?](#24-what-is-the-difference-between-mockclear-mockreset-and-mockrestore)
- [25: How do you mock a module in Vitest?](#25-how-do-you-mock-a-module-in-vitest)
- [26: Why is vi.mock placed at the top of the file in examples?](#26-why-is-vimock-placed-at-the-top-of-the-file-in-examples)
- [27: What is vi.mock without a factory?](#27-what-is-vimock-without-a-factory)
- [28: What are fake timers and how do you use them?](#28-what-are-fake-timers-and-how-do-you-use-them)
- [29: How do you set the current date in a test?](#29-how-do-you-set-the-current-date-in-a-test)
- [30: What does toHaveBeenCalledWith check?](#30-what-does-tohavebeencalledwith-check)
- [31: How do you test that a function throws?](#31-how-do-you-test-that-a-function-throws)
- [32: How do you test async code?](#32-how-do-you-test-async-code)
- [33: What does test.each do?](#33-what-does-testeach-do)
- [34: What is toMatchObject and when do you use it?](#34-what-is-tomatchobject-and-when-do-you-use-it)
- [35: What is a snapshot test?](#35-what-is-a-snapshot-test)
- [36: What does toBeCloseTo do?](#36-what-does-tobecloseto-do)
- [37: What are the toBeTruthy and toBeDefined matchers?](#37-what-are-the-tobetruthy-and-tobedefined-matchers)
- [38: How do you check that an array contains a value?](#38-how-do-you-check-that-an-array-contains-a-value)
- [39: What does expect.assertions(n) do?](#39-what-does-expectassertionsn-do)
- [40: How do you skip a test based on a condition?](#40-how-do-you-skip-a-test-based-on-a-condition)
- [41: What is the difference between describe and test in terms of the report?](#41-what-is-the-difference-between-describe-and-test-in-terms-of-the-report)
- [42: How do you run a test that is expected to fail?](#42-how-do-you-run-a-test-that-is-expected-to-fail)
- [43: What is the --reporter flag?](#43-what-is-the---reporter-flag)
- [44: What is vitest list?](#44-what-is-vitest-list)
- [45: What does the --changed flag do?](#45-what-does-the---changed-flag-do)
- [46: What is vi.stubEnv used for?](#46-what-is-vistubenv-used-for)
- [47: What is vi.stubGlobal used for?](#47-what-is-vistubglobal-used-for)
- [48: How do you wait for a value to change in a test?](#48-how-do-you-wait-for-a-value-to-change-in-a-test)
- [49: What is a test file's default timeout?](#49-what-is-a-test-files-default-timeout)
- [50: Does Vitest need a separate tool for TypeScript?](#50-does-vitest-need-a-separate-tool-for-typescript)

### Moderate Questions (51-100)

- [51: How do you set up a test environment for React components?](#51-how-do-you-set-up-a-test-environment-for-react-components)
- [52: What does the setupFiles option do?](#52-what-does-the-setupfiles-option-do)
- [53: What is globalSetup and how is it different from setupFiles?](#53-what-is-globalsetup-and-how-is-it-different-from-setupfiles)
- [54: How do you control which files Vitest includes or excludes?](#54-how-do-you-control-which-files-vitest-includes-or-excludes)
- [55: How does Vitest use my Vite aliases?](#55-how-does-vitest-use-my-vite-aliases)
- [56: What is mergeConfig used for in Vitest?](#56-what-is-mergeconfig-used-for-in-vitest)
- [57: What are test projects, and what replaced workspace?](#57-what-are-test-projects-and-what-replaced-workspace)
- [58: How do you split unit and integration tests into projects?](#58-how-do-you-split-unit-and-integration-tests-into-projects)
- [59: What does test.retry do?](#59-what-does-testretry-do)
- [60: What does the bail option do?](#60-what-does-the-bail-option-do)
- [61: What is the pool option?](#61-what-is-the-pool-option)
- [62: What does isolate do?](#62-what-does-isolate-do)
- [63: How do you run tests in parallel within one file?](#63-how-do-you-run-tests-in-parallel-within-one-file)
- [64: What is the test context and how do you use it?](#64-what-is-the-test-context-and-how-do-you-use-it)
- [65: What does onTestFinished do?](#65-what-does-ontestfinished-do)
- [66: How do you mock fetch in a test?](#66-how-do-you-mock-fetch-in-a-test)
- [67: What is vi.hoisted and why is it needed?](#67-what-is-vihoisted-and-why-is-it-needed)
- [68: What does vi.mocked do?](#68-what-does-vimocked-do)
- [69: How do you partly mock a module and keep its other exports?](#69-how-do-you-partly-mock-a-module-and-keep-its-other-exports)
- [70: What is the difference between vi.mock and vi.doMock?](#70-what-is-the-difference-between-vimock-and-vidomock)
- [71: How do you test a dynamic import with a different mock in each test?](#71-how-do-you-test-a-dynamic-import-with-a-different-mock-in-each-test)
- [72: What is vi.waitFor used for?](#72-what-is-viwaitfor-used-for)
- [73: How do you test React components with user interactions?](#73-how-do-you-test-react-components-with-user-interactions)
- [74: What is the coverage.thresholds option?](#74-what-is-the-coveragethresholds-option)
- [75: What is the difference between the v8 and istanbul coverage providers?](#75-what-is-the-difference-between-the-v8-and-istanbul-coverage-providers)
- [76: How do you update snapshots after a deliberate change?](#76-how-do-you-update-snapshots-after-a-deliberate-change)
- [77: What is toMatchFileSnapshot?](#77-what-is-tomatchfilesnapshot)
- [78: What are obsolete snapshots?](#78-what-are-obsolete-snapshots)
- [79: What is expect.soft and when do you use it?](#79-what-is-expectsoft-and-when-do-you-use-it)
- [80: How do you add a custom matcher?](#80-how-do-you-add-a-custom-matcher)
- [81: What is describe.each?](#81-what-is-describeeach)
- [82: How do you test types in Vitest?](#82-how-do-you-test-types-in-vitest)
- [83: What is in-source testing?](#83-what-is-in-source-testing)
- [84: How do you configure Vitest Browser Mode?](#84-how-do-you-configure-vitest-browser-mode)
- [85: What is the difference between Browser Mode and jsdom?](#85-what-is-the-difference-between-browser-mode-and-jsdom)
- [86: How do you locate elements in Browser Mode?](#86-how-do-you-locate-elements-in-browser-mode)
- [87: How do you run only one browser project in Browser Mode?](#87-how-do-you-run-only-one-browser-project-in-browser-mode)
- [88: What does --shard do?](#88-what-does---shard-do)
- [89: How do you write a JUnit report for CI?](#89-how-do-you-write-a-junit-report-for-ci)
- [90: What is allowOnly used for?](#90-what-is-allowonly-used-for)
- [91: What does sequence.shuffle do?](#91-what-does-sequenceshuffle-do)
- [92: How do you test code that uses process.env?](#92-how-do-you-test-code-that-uses-processenv)
- [93: How do you mock a Node.js built-in module such as fs?](#93-how-do-you-mock-a-nodejs-built-in-module-such-as-fs)
- [94: Why can't you use vi.spyOn on an ES module export?](#94-why-cant-you-use-vispyon-on-an-es-module-export)
- [95: How do you test an Express API without a real port?](#95-how-do-you-test-an-express-api-without-a-real-port)
- [96: How does Vitest handle unhandled errors and promise rejections?](#96-how-does-vitest-handle-unhandled-errors-and-promise-rejections)
- [97: What does vi.resetModules do?](#97-what-does-viresetmodules-do)
- [98: How do you test a function that uses timers and promises together?](#98-how-do-you-test-a-function-that-uses-timers-and-promises-together)
- [99: What is the difference between vi.clearAllMocks and vi.resetAllMocks?](#99-what-is-the-difference-between-viclearallmocks-and-viresetallmocks)
- [100: How would you structure tests for a project with unit, integration and browser tests?](#100-how-would-you-structure-tests-for-a-project-with-unit-integration-and-browser-tests)

### Advanced Questions (101-150)

- [101: How does Vitest run a test file internally?](#101-how-does-vitest-run-a-test-file-internally)
- [102: What is the difference between the forks, threads and vmThreads pools?](#102-what-is-the-difference-between-the-forks-threads-and-vmthreads-pools)
- [103: How does isolate: false affect correctness and speed?](#103-how-does-isolate-false-affect-correctness-and-speed)
- [104: Why do mocks sometimes leak between test files?](#104-why-do-mocks-sometimes-leak-between-test-files)
- [105: What is the difference between globalSetup and setupFiles for sharing data?](#105-what-is-the-difference-between-globalsetup-and-setupfiles-for-sharing-data)
- [106: How does vi.mock work with ES modules and the module graph?](#106-how-does-vimock-work-with-es-modules-and-the-module-graph)
- [107: What is a common cause of "mock not applied" bugs?](#107-what-is-a-common-cause-of-mock-not-applied-bugs)
- [108: How do you test code that depends on the order of module-level side effects?](#108-how-do-you-test-code-that-depends-on-the-order-of-module-level-side-effects)
- [109: What are the trade-offs of vi.mock versus dependency injection?](#109-what-are-the-trade-offs-of-vimock-versus-dependency-injection)
- [110: How do you reduce the total run time of a large suite?](#110-how-do-you-reduce-the-total-run-time-of-a-large-suite)
- [111: How does the sequence.concurrent option interact with test.sequential?](#111-how-does-the-sequenceconcurrent-option-interact-with-testsequential)
- [112: What does test.concurrent change for mocks and vi.spyOn?](#112-what-does-testconcurrent-change-for-mocks-and-vispyon)
- [113: How do you test a function that uses AbortController and timeouts?](#113-how-do-you-test-a-function-that-uses-abortcontroller-and-timeouts)
- [114: How do you test code that runs in a Web Worker?](#114-how-do-you-test-code-that-runs-in-a-web-worker)
- [115: What is the difference between vi.useFakeTimers options toFake and the default?](#115-what-is-the-difference-between-viusefaketimers-options-tofake-and-the-default)
- [116: How do you test code that depends on Date and time zones?](#116-how-do-you-test-code-that-depends-on-date-and-time-zones)
- [117: What is a common problem with snapshots of large or unstable output?](#117-what-is-a-common-problem-with-snapshots-of-large-or-unstable-output)
- [118: How do custom serializers work for snapshots?](#118-how-do-custom-serializers-work-for-snapshots)
- [119: How do you make a flaky test easier to diagnose?](#119-how-do-you-make-a-flaky-test-easier-to-diagnose)
- [120: What does onTestFailed give you that afterEach does not?](#120-what-does-ontestfailed-give-you-that-aftereach-does-not)
- [121: How does the coverage provider decide which files to report?](#121-how-does-the-coverage-provider-decide-which-files-to-report)
- [122: Why does V8 coverage sometimes differ from Istanbul coverage?](#122-why-does-v8-coverage-sometimes-differ-from-istanbul-coverage)
- [123: How do you test a plugin or custom Vite config inside a Vitest project?](#123-how-do-you-test-a-plugin-or-custom-vite-config-inside-a-vitest-project)
- [124: What does expect.poll give you over vi.waitFor?](#124-what-does-expectpoll-give-you-over-viwaitfor)
- [125: How do you test an event emitter for a single event with a timeout?](#125-how-do-you-test-an-event-emitter-for-a-single-event-with-a-timeout)
- [126: How do you migrate a Jest suite to Vitest?](#126-how-do-you-migrate-a-jest-suite-to-vitest)
- [127: What is different about vi.mock hoisting compared with jest.mock?](#127-what-is-different-about-vimock-hoisting-compared-with-jestmock)
- [128: How do you test a Vue component's composable without mounting the component?](#128-how-do-you-test-a-vue-components-composable-without-mounting-the-component)
- [129: How do you test a server-side rendering function?](#129-how-do-you-test-a-server-side-rendering-function)
- [130: How do you use MSW (Mock Service Worker) with Vitest?](#130-how-do-you-use-msw-mock-service-worker-with-vitest)
- [131: What is toMatchScreenshot in Browser Mode?](#131-what-is-tomatchscreenshot-in-browser-mode)
- [132: How do you test a CLI tool written in Node.js?](#132-how-do-you-test-a-cli-tool-written-in-nodejs)
- [133: How do you test code that reads a file from disk?](#133-how-do-you-test-code-that-reads-a-file-from-disk)
- [134: How do you test a database repository without a live database?](#134-how-do-you-test-a-database-repository-without-a-live-database)
- [135: What does vitest related do?](#135-what-does-vitest-related-do)
- [136: What is the vitest bench command?](#136-what-is-the-vitest-bench-command)
- [137: How do you prevent test.only or skipped tests from reaching main?](#137-how-do-you-prevent-testonly-or-skipped-tests-from-reaching-main)
- [138: What is the risk of running tests against production services?](#138-what-is-the-risk-of-running-tests-against-production-services)
- [139: How do you keep secrets out of snapshots and test output?](#139-how-do-you-keep-secrets-out-of-snapshots-and-test-output)
- [140: What is the difference between vi.mock and vi.spyOn for testing side effects?](#140-what-is-the-difference-between-vimock-and-vispyon-for-testing-side-effects)
- [141: How do you design a custom reporter?](#141-how-do-you-design-a-custom-reporter)
- [142: What is a custom pool?](#142-what-is-a-custom-pool)
- [143: How would you test a library's public API and types?](#143-how-would-you-test-a-librarys-public-api-and-types)
- [144: How do you test a route handler in a framework that uses the Web Request and Response API?](#144-how-do-you-test-a-route-handler-in-a-framework-that-uses-the-web-request-and-response-api)
- [145: How do you handle a test that depends on a real clock and network timing?](#145-how-do-you-handle-a-test-that-depends-on-a-real-clock-and-network-timing)
- [146: What would you check first if a Vitest suite is slow in CI but fast locally?](#146-what-would-you-check-first-if-a-vitest-suite-is-slow-in-ci-but-fast-locally)
- [147: How do you structure a monorepo with Vitest?](#147-how-do-you-structure-a-monorepo-with-vitest)
- [148: How would you decide what to unit test, integration test and browser test?](#148-how-would-you-decide-what-to-unit-test-integration-test-and-browser-test)
- [149: What are the trade-offs of many mocks in a test suite?](#149-what-are-the-trade-offs-of-many-mocks-in-a-test-suite)
- [150: How would you explain Vitest's role in a team's testing strategy?](#150-how-would-you-explain-vitests-role-in-a-teams-testing-strategy)

---

# Easy Questions (1-50)

## 1: What is Vitest?

Vitest is a test runner for JavaScript and TypeScript projects. It is built on top of Vite, so it reuses your Vite config, plugins, aliases and transforms. Its API is close to Jest, so most Jest tests run with small changes. It is a common choice for projects that already use Vite, but it also works without Vite.

## 2: How do you install Vitest in a project?

Install it as a dev dependency with your package manager:

```bash
npm install -D vitest
```

Then add a test script to `package.json` and run `npx vitest` or `npm test`.

## 3: What does the vitest command do when you run it with no arguments?

In a terminal (TTY), it starts watch mode. It runs the tests related to the files you changed and keeps running until you quit. In CI, or when the `CI` environment variable is set, it runs once and exits. To force a single run, use `vitest run`.

## 4: How do you write a basic test in Vitest?

Import the test helpers from `vitest` (or use globals, covered later) and write a test with `test` or `it`:

```js
import { describe, expect, it } from "vitest";
import { sum } from "./math.js";

describe("sum", () => {
  it("adds two numbers", () => {
    expect(sum(1, 2)).toBe(3);
  });
});
```

## 5: What file names does Vitest look for by default?

By default, Vitest runs files that match `**/*.{test,spec}.?(c|m)[jt]s?(x)`. Files like `math.test.js`, `user.spec.ts` or `Button.test.tsx` are picked up. You can change this with the `include` and `exclude` options in the config.

## 6: Where does Vitest read its configuration from?

Vitest reads `vitest.config.js`, `vitest.config.ts` and other supported extensions first. If there is no Vitest config file, it reads `vite.config.*` and uses the `test` field in it. The Vitest settings go under the `test` key:

```js
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "node",
  },
});
```

## 7: What is the difference between test and it in Vitest?

They are the same function. `it` is an alias of `test`. Most teams pick one style and use it across the project. `test` is common in new code, while `it` reads well in behavior-style specs.

## 8: What is describe used for?

`describe` groups related tests under one name. It can be nested, and the names of all parent groups are joined in the test output. Hooks declared inside a `describe` only run for the tests in that group.

## 9: What does expect do?

`expect(value)` starts an assertion. You chain a matcher onto it, such as `toBe`, `toEqual` or `toThrow`. If the check fails, the test fails with a message that shows the expected and the actual value.

## 10: What is the difference between toBe and toEqual?

`toBe` checks identity with `Object.is`. It is the right matcher for primitives like numbers and strings. `toEqual` checks deep equality. It compares the contents of objects and arrays and ignores properties whose value is `undefined`. Use `toStrictEqual` when you also want to check undefined properties and class types.

```js
expect({ a: 1 }).toEqual({ a: 1 }); // passes
expect({ a: 1 }).toBe({ a: 1 }); // fails, different objects
```

## 11: What are the common hooks in Vitest?

Vitest has four hooks: `beforeAll`, `afterAll`, `beforeEach` and `afterEach`. `beforeAll` runs once before the tests in its block, `afterAll` runs once after them, and the `Each` versions run before or after every test.

## 12: How do you run setup and teardown code around each test?

Use `beforeEach` for setup and `afterEach` for cleanup. This keeps each test independent of the others:

```js
import { afterEach, beforeEach, expect, it } from "vitest";

let db;

beforeEach(() => {
  db = createTestDb();
});

afterEach(() => {
  db.close();
});

it("starts empty", () => {
  expect(db.count()).toBe(0);
});
```

## 13: What does test.skip do?

`test.skip` (or `it.skip`) marks a test as skipped. Vitest does not run it, and the report counts it as skipped. Use it to temporarily disable a test, and remove it once the problem is fixed.

## 14: What does test.only do?

`test.only` runs only that test in the file (and only the `.only` tests in the whole run, when several files use it). Everything else is skipped. It is useful while you debug one test, but you should not commit it, because it hides the rest of the suite.

## 15: What does test.todo do?

`test.todo('name')` writes a placeholder for a test you plan to write. It has no body and it does not run. It shows up in the report as a todo, so you can track missing coverage.

## 16: How do you run only some tests from the command line?

Pass a filter string after the command. Vitest matches it against file paths:

```bash
npx vitest run user
```

You can also filter by test name with `-t` (or `--testNamePattern`):

```bash
npx vitest run -t "adds two numbers"
```

## 17: How do you run Vitest once in CI?

Run `vitest run`. It executes the whole suite once, prints the report, and exits with a non-zero code if any test fails. Use this command in your CI pipeline, not the bare `vitest` command, which starts watch mode in a terminal.

## 18: What does the --coverage flag do?

It turns on code coverage reporting. You need a coverage provider package. For the default V8 provider, install `@vitest/coverage-v8`, then run `npx vitest run --coverage`. Coverage is also configurable under `test.coverage` in the config file.

## 19: What is the environment option in Vitest?

It sets the environment the tests run in. The default is `node`. Other values include `jsdom`, `happy-dom` and `edge-runtime`. Browser-like environments need their own package installed, for example `npm install -D jsdom`. You can also set the environment for one file by adding a comment at the top of the file:

```js
// @vitest-environment jsdom
```

## 20: What is the globals option?

When `globals` is `true`, Vitest adds `describe`, `test`, `it`, `expect`, `beforeEach` and the other helpers to the global scope, so you do not have to import them. The default is `false`. Many teams keep it off, because imported helpers make dependencies clear and give better editor and TypeScript support. If you turn it on for TypeScript, add `vitest/globals` to the `types` in your `tsconfig.json`.

## 21: What are vi.fn() mocks used for?

`vi.fn()` creates a mock function. It records every call, the arguments it received and the values it returned. You can assert on those records and give the mock a return value:

```js
import { expect, it, vi } from "vitest";

it("calls the callback once", () => {
  const callback = vi.fn()[(1, 2)].forEach(callback);

  expect(callback).toHaveBeenCalledTimes(2);
  expect(callback).toHaveBeenCalledWith(1, 0, [1, 2]);
});
```

## 22: What is vi.spyOn() and how is it different from vi.fn()?

`vi.spyOn(object, 'method')` watches a method that already exists on an object. By default it still calls the original method. You can then replace the behavior with `mockImplementation` or `mockReturnValue`. `vi.fn()` creates a new mock function from nothing.

```js
const spy = vi.spyOn(console, "log").mockImplementation(() => {});
```

## 23: How do you undo a mock after a test?

Call `vi.restoreAllMocks()` in an `afterEach` hook, or set `restoreMocks: true` in the config so Vitest restores every spy before each test. `mockRestore()` restores one spy. `vi.clearAllMocks()` only clears the recorded calls and keeps the implementations.

## 24: What is the difference between mockClear, mockReset and mockRestore?

`mockClear` removes the recorded calls and results. `mockReset` does the same and also removes any mocked implementation, so the mock returns `undefined`. For a spy, `mockRestore` does the same as `mockReset` and also puts back the original method.

## 25: How do you mock a module in Vitest?

Use `vi.mock` with the module path and an optional factory function that returns the fake exports:

```js
import { expect, it, vi } from "vitest";
import { fetchUser } from "./api.js";
import { getGreeting } from "./greeting.js";

vi.mock("./api.js", () => ({
  fetchUser: vi.fn(() => ({ name: "Ada" })),
}));

it("uses the mocked user", () => {
  expect(getGreeting(1)).toBe("Hello, Ada");
});
```

## 26: Why is vi.mock placed at the top of the file in examples?

Vitest hoists `vi.mock` calls to the top of the file, before the imports run. This is how the mocked module is in place when the code under test imports it. You do not have to write `vi.mock` above the imports yourself, but the code is easier to read when it appears there.

## 27: What is vi.mock without a factory?

When you call `vi.mock('./module.js')` without a factory, Vitest automocks the module. Every exported function becomes a mock that returns `undefined`, and classes and objects are replaced with mocked versions. If a `__mocks__` folder sits next to the module, Vitest uses the file there instead.

## 28: What are fake timers and how do you use them?

Fake timers replace `setTimeout`, `setInterval` and related functions with a clock that you control. This lets you test delays without waiting in real time:

```js
import { afterEach, expect, it, vi } from "vitest";

afterEach(() => {
  vi.useRealTimers();
});

it("runs after one second", () => {
  vi.useFakeTimers();
  const callback = vi.fn();

  setTimeout(callback, 1000);
  vi.advanceTimersByTime(1000);

  expect(callback).toHaveBeenCalledOnce();
});
```

## 29: How do you set the current date in a test?

Turn on fake timers, then call `vi.setSystemTime(new Date('2026-01-01'))`. Code that calls `new Date()` or `Date.now()` will see that date. Call `vi.useRealTimers()` afterwards to restore the clock.

## 30: What does toHaveBeenCalledWith check?

It passes when the mock was called at least once with exactly those arguments. The check compares arguments with deep equality. Use `toHaveBeenLastCalledWith` to check only the most recent call, and `toHaveBeenNthCalledWith` to check a specific call by its position.

## 31: How do you test that a function throws?

Wrap the call in an arrow function so Vitest can catch the error:

```js
expect(() => parseJson("{bad")).toThrow(SyntaxError);
```

If you only care about the message, pass a string or a regular expression: `toThrow(/Unexpected token/)`.

## 32: How do you test async code?

Make the test function `async` and `await` the promise. Vitest waits for the returned promise before it marks the test as passed or failed:

```js
it("loads the user", async () => {
  const user = await loadUser(1);
  expect(user.name).toBe("Ada");
});
```

You can also use `resolves` and `rejects`: `await expect(loadUser(1)).resolves.toMatchObject({ name: 'Ada' })`.

## 33: What does test.each do?

`test.each` runs the same test with a table of inputs. Each row becomes its own test. Use `%s` or `%d` in the name to put values in the title:

```js
it.each([
  [1, 1, 2],
  [2, 3, 5],
])("add(%i, %i) returns %i", (a, b, expected) => {
  expect(a + b).toBe(expected);
});
```

## 34: What is toMatchObject and when do you use it?

`toMatchObject` checks that an object contains at least the properties you list. Extra properties in the actual object are allowed. This is handy for large API responses where you only care about a few fields.

## 35: What is a snapshot test?

A snapshot test saves the output of a value on the first run and compares later runs against that saved output. Use `toMatchSnapshot()` to store the result in a `__snapshots__` folder, or `toMatchInlineSnapshot()` to store it inside the test file. When the output changes on purpose, update the snapshots with `vitest run -u`.

## 36: What does toBeCloseTo do?

It checks that a number is close to an expected value, within a number of decimal digits. It avoids floating-point surprises: `expect(0.1 + 0.2).toBeCloseTo(0.3)` passes, while `toBe(0.3)` fails.

## 37: What are the toBeTruthy and toBeDefined matchers?

`toBeTruthy` passes when the value is truthy in a boolean check. `toBeDefined` passes when the value is not `undefined`. For `null`, use `toBeNull`. Prefer the most specific matcher, because a vague check like `toBeTruthy` can hide bugs.

## 38: How do you check that an array contains a value?

Use `toContain` for arrays and strings, or `toContainEqual` when the item is an object and you want deep equality. Use `toHaveLength` to check the size.

## 39: What does expect.assertions(n) do?

It makes the test fail unless exactly `n` assertions ran during the test. It is useful in async tests, where an assertion inside a callback could be skipped without you noticing. `expect.hasAssertions()` checks that at least one assertion ran.

## 40: How do you skip a test based on a condition?

Use `test.skipIf(condition)` to skip the test when the condition is true, and `test.runIf(condition)` to run it only when the condition is true:

```js
const isWindows = process.platform === "win32";

it.skipIf(isWindows)("uses POSIX paths", () => {
  expect(joinPath("a", "b")).toBe("a/b");
});
```

## 41: What is the difference between describe and test in terms of the report?

Both produce entries in the report. A `describe` block is a group, and it does not count as a test. The test cases inside it are counted. If the same name appears in several groups, the full path of group and test names keeps them apart in the output.

## 42: How do you run a test that is expected to fail?

Use `test.fails` when a known bug exists and you want to keep the test in the suite. The test passes while its body throws, and it fails once the bug is fixed. This is a good way to track known issues without turning off the test.

## 43: What is the --reporter flag?

It chooses how results are printed. `default` prints a summary for each file, `verbose` lists every test, `dot` prints one symbol per test and `json` writes machine-readable output. You can pass more than one:

```bash
npx vitest run --reporter=verbose --reporter=json
```

## 44: What is vitest list?

It prints the test names that Vitest finds, without running them. It helps you check that a filter matches the tests you expect.

## 45: What does the --changed flag do?

It runs only the test files related to changes in git, based on the changed source files and the import graph. It is handy for quick local checks. Use the full suite in CI.

## 46: What is vi.stubEnv used for?

`vi.stubEnv('API_URL', 'https://test.example')` sets an environment variable for the test. Call `vi.unstubAllEnvs()` in an `afterEach` hook to restore the original values. Code that reads `import.meta.env` also sees the stubbed values.

## 47: What is vi.stubGlobal used for?

`vi.stubGlobal('fetch', fakeFetch)` replaces a global variable, such as `fetch`, `window` or `navigator`, with your own value. Call `vi.unstubAllGlobals()` afterwards to restore the originals.

## 48: How do you wait for a value to change in a test?

Use `expect.poll`. It calls a function again and again until the assertion passes or the timeout runs out. This suits values that update after a short delay, such as a counter that a background job fills in:

```js
import { expect, it } from "vitest";

it("eventually reaches three jobs", async () => {
  await expect
    .poll(() => queue.size(), { timeout: 2000, interval: 50 })
    .toBe(3);
});
```

## 49: What is a test file's default timeout?

Each test has a timeout of 5000 milliseconds by default. You can change it globally with `testTimeout` in the config, or for one test by passing a number as the last argument: `it('slow test', async () => { ... }, 20000)`. Hooks have their own `hookTimeout`, which is 10000 milliseconds by default.

## 50: Does Vitest need a separate tool for TypeScript?

No. Vitest transforms TypeScript files with esbuild or Vite's transform pipeline, so you can write `.ts` tests directly. It does not type-check them while running. Use a separate command, such as `tsc --noEmit`, or Vitest's typecheck mode, to check types.

---

# Moderate Questions (51-100)

## 51: How do you set up a test environment for React components?

Install `jsdom` (or `happy-dom`) and Testing Library, then set the environment in the config. A setup file can load the extra matchers from `@testing-library/jest-dom`:

```js
// vitest.config.js
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "jsdom",
    setupFiles: ["./test/setup.js"],
  },
});
```

```js
// test/setup.js
import "@testing-library/jest-dom/vitest";
```

## 52: What does the setupFiles option do?

`setupFiles` lists files that run before each test file. Use it for shared work, such as adding custom matchers, starting a mock server or setting up a DOM library. Code in these files runs once per test file, so keep it light.

## 53: What is globalSetup and how is it different from setupFiles?

`globalSetup` runs once for the whole test run, in the main process, before any test file starts. It exports a setup function and an optional teardown function. Use it for work that should happen once, such as starting a Docker database. `setupFiles` runs for each test file in the worker that runs it.

## 54: How do you control which files Vitest includes or excludes?

Set `test.include` and `test.exclude` in the config. Both take glob patterns. The default `exclude` already skips `node_modules` and build output, so you usually only add your own folders:

```js
export default defineConfig({
  test: {
    include: ["src/**/*.{test,spec}.js"],
    exclude: ["src/legacy/**"],
  },
});
```

## 55: How does Vitest use my Vite aliases?

Vitest reads `resolve.alias` from the Vite config, so `@/components/Button.js` resolves in tests the same way it does in the app. If you use a separate Vitest config file, copy the alias settings there, or merge the Vite config in with `mergeConfig`.

## 56: What is mergeConfig used for in Vitest?

It merges a base Vite config with the test-specific settings. This avoids duplicating plugins and aliases:

```js
import { defineConfig, mergeConfig } from "vitest/config";
import viteConfig from "./vite.config.js";

export default mergeConfig(
  viteConfig,
  defineConfig({
    test: { environment: "jsdom" },
  }),
);
```

## 57: What are test projects, and what replaced workspace?

Test projects let one Vitest run cover several setups. Each project can have its own `include`, environment or browser settings. Projects are set with the `test.projects` option. The older `workspace` option was deprecated in Vitest 3.2 and is replaced by `projects`. New code should use `projects` in the root config.

## 58: How do you split unit and integration tests into projects?

Give each project a name and a file pattern. A project can inherit the root config or opt out of it:

```js
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    projects: [
      {
        test: {
          name: "unit",
          include: ["src/**/*.unit.test.js"],
        },
      },
      {
        extends: false,
        test: {
          name: "integration",
          include: ["src/**/*.integration.test.js"],
        },
      },
    ],
  },
});
```

Run one project with `npx vitest run --project unit`.

## 59: What does test.retry do?

It re-runs a failed test up to the number of times you set. Retries can hide flaky tests, so most teams use them only in CI, or set them for one known flaky test: `it('flaky network call', { retry: 2 }, async () => { ... })`.

## 60: What does the bail option do?

`bail: 1` stops the run after the first failing test. This saves time in CI when you only need the first failure. Set it in the config, or pass `--bail 1` on the command line.

## 61: What is the pool option?

`pool` chooses how test files run. The default is `forks`, which runs each file in a child process. `threads` uses worker threads. `vmThreads` and `vmForks` run files inside separate VM contexts. Pick `forks` unless you have a reason to change it. The `poolOptions` setting tunes each pool.

## 62: What does isolate do?

With `isolate: true`, each test file gets a fresh module graph and a fresh environment. This prevents module state from one file leaking into another. It costs some speed. Turning it off can speed up large suites, but test files may then share state.

## 63: How do you run tests in parallel within one file?

Use `test.concurrent` (or `it.concurrent`). The tests in that group start together and wait for each other only when they await. Use `test.sequential` to force order when tests share state. Files already run in parallel by default, so concurrency inside a file is an extra step. Each concurrent test should avoid shared state, and it should use the `expect` from its test context, because the global `expect` may not know which test is running.

## 64: What is the test context and how do you use it?

The test function receives a context object. It includes `expect`, which is useful in concurrent tests, and `task`, which describes the test. You can also use `test.extend` to create fixtures, which are values set up before the test and cleaned up after it:

```js
import { test as base, expect } from "vitest";

const test = base.extend({
  user: async ({}, use) => {
    const user = { id: 1, name: "Ada" };
    await use(user);
  },
});

test("reads the fixture", ({ user }) => {
  expect(user.name).toBe("Ada");
});
```

## 65: What does onTestFinished do?

It registers a callback that runs after the current test ends, whether it passed or failed. It is useful for cleanup that belongs to one test, and it works inside helper functions that do not have access to the test's `afterEach` hook.

## 66: How do you mock fetch in a test?

Replace the global with `vi.stubGlobal`, then restore it afterwards:

```js
import { afterEach, expect, it, vi } from "vitest";

afterEach(() => {
  vi.unstubAllGlobals();
});

it("returns the parsed user", async () => {
  vi.stubGlobal(
    "fetch",
    vi.fn(async () => ({
      ok: true,
      json: async () => ({ name: "Ada" }),
    })),
  );

  const user = await loadUser(1);
  expect(user.name).toBe("Ada");
});
```

For more realistic tests, many teams use Mock Service Worker (MSW) to answer requests at the network level.

## 67: What is vi.hoisted and why is it needed?

`vi.mock` calls are hoisted above the imports. If a factory uses a variable declared in the test file, that variable does not exist yet when the factory runs. `vi.hoisted` runs its callback in the hoisted section, so the values it returns can be used safely in the factory:

```js
import { expect, it, vi } from "vitest";

const mocks = vi.hoisted(() => ({
  sendEmail: vi.fn(),
}));

vi.mock("./mailer.js", () => ({ sendEmail: mocks.sendEmail }));

it("sends a welcome email", async () => {
  await signUp("ada@example.com");
  expect(mocks.sendEmail).toHaveBeenCalledOnce();
});
```

## 68: What does vi.mocked do?

It is a type helper that tells TypeScript a value is a mock, so you can call `mockReturnValue` and similar methods with the right types. It does not change runtime behavior.

```ts
import { vi } from "vitest";
import { fetchUser } from "./api";

vi.mock("./api");
vi.mocked(fetchUser).mockResolvedValue({ id: 1, name: "Ada" });
```

## 69: How do you partly mock a module and keep its other exports?

Use `vi.importActual` inside the factory. It loads the real module, and you replace only the functions you need:

```js
vi.mock("./utils.js", async (importOriginal) => {
  const actual = await importOriginal();
  return {
    ...actual,
    getToday: () => "2026-01-01",
  };
});
```

`importOriginal` is the same as calling `vi.importActual('./utils.js')`.

## 70: What is the difference between vi.mock and vi.doMock?

`vi.mock` is hoisted to the top of the file, so it applies to every import in that file. `vi.doMock` is not hoisted. It affects only modules imported after the call, which makes it useful with dynamic `import()` inside a test. Pair it with `vi.resetModules()` to load a fresh copy of the module.

## 71: How do you test a dynamic import with a different mock in each test?

Call `vi.doMock` with the new factory, reset the module cache with `vi.resetModules()`, then import the module with `await import(...)`:

```js
it("uses the admin role", async () => {
  vi.resetModules();
  vi.doMock("./session.js", () => ({ role: () => "admin" }));

  const { canDelete } = await import("./permissions.js");
  expect(canDelete()).toBe(true);
});
```

## 72: What is vi.waitFor used for?

It repeatedly runs a callback until it stops throwing, or until the timeout ends. Use it when a result appears after an event, such as a DOM update or a timer, and you do not know exactly when:

```js
await vi.waitFor(() => {
  expect(screen.getByText("Saved")).toBeInTheDocument();
});
```

## 73: How do you test React components with user interactions?

Use `@testing-library/react` to render the component and query it by role or label. Use `@testing-library/user-event` to type and click, because it fires the same events a real user would:

```js
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import { Counter } from "./Counter.jsx";

it("increments on click", async () => {
  const user = userEvent.setup();
  render(<Counter />);

  await user.click(screen.getByRole("button", { name: "Add" }));
  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

Note that this file uses JSX, so it needs a `.jsx` extension or the React plugin in the Vite config.

## 74: What is the coverage.thresholds option?

It sets minimum coverage numbers. If coverage falls below a threshold, the run fails. This keeps coverage from dropping over time:

```js
export default defineConfig({
  test: {
    coverage: {
      provider: "v8",
      thresholds: {
        lines: 80,
        branches: 70,
      },
    },
  },
});
```

## 75: What is the difference between the v8 and istanbul coverage providers?

`v8` uses the coverage data that V8 (the JavaScript engine) collects, so it is fast and needs no code instrumentation. `istanbul` instruments the code before it runs. It can be more exact for some code, and it is slower. Install `@vitest/coverage-v8` or `@vitest/coverage-istanbul` to use one of them.

## 76: How do you update snapshots after a deliberate change?

Run `npx vitest run -u` (or `--update`). Vitest rewrites the snapshot files to match the current output. Review the diff in git before you commit, because an update can hide a bug if you accept it without reading it.

## 77: What is toMatchFileSnapshot?

It compares a value against a separate file that you name, such as `expect(html).toMatchFileSnapshot('./__snapshots__/page.html')`. It works well for large outputs like HTML, SQL or generated code, because you can open the file and read it with the right syntax highlighting.

## 78: What are obsolete snapshots?

An obsolete snapshot is a saved snapshot that no test uses anymore, usually because the test was deleted or renamed. Vitest reports them in the run summary. Running `vitest run -u` removes them, along with updating the snapshots that changed.

## 79: What is expect.soft and when do you use it?

`expect.soft` records a failed assertion but keeps running the rest of the test. The test still fails at the end. This is useful when you want to see several problems in one run, such as checking many fields of a response:

```js
it("returns a valid user", () => {
  const user = getUser();
  expect.soft(user.name).toBe("Ada");
  expect.soft(user.email).toContain("@");
  expect.soft(user.role).toBe("admin");
});
```

## 80: How do you add a custom matcher?

Use `expect.extend` with an object of functions. Each function returns `{ pass, message }`:

```js
import { expect } from "vitest";

expect.extend({
  toBeEven(received) {
    const pass = received % 2 === 0;
    return {
      pass,
      message: () => `expected ${received} ${pass ? "not " : ""}to be even`,
    };
  },
});

it("checks evenness", () => {
  expect(4).toBeEven();
});
```

For TypeScript, declare the new matcher in the `Assertion` interface so the editor knows about it.

## 81: What is describe.each?

It repeats a whole group of tests for each row of a table. It is like `test.each`, but it wraps several tests, which keeps shared setup for each case in one place:

```js
describe.each([
  { currency: "USD", symbol: "$" },
  { currency: "EUR", symbol: "€" },
])("formatting in $currency", ({ currency, symbol }) => {
  it("starts with the symbol", () => {
    expect(format(1, currency)).toMatch(new RegExp(`^${symbol}`));
  });
});
```

## 82: How do you test types in Vitest?

Use `expectTypeOf` or `assertType` inside a file, then run the type checker through Vitest's typecheck mode. Type test files usually end in `.test-d.ts`, and you enable them with `typecheck: { enabled: true }` in the config:

```ts
import { expectTypeOf, it } from "vitest";
import { getUser, type User } from "./user";

it("returns a Promise of a user", () => {
  expectTypeOf(getUser).returns.toEqualTypeOf<Promise<User>>();
});
```

Type tests do not run the code. They only check the types.

## 83: What is in-source testing?

In-source testing puts tests in the same file as the code, inside an `if (import.meta.vitest)` block. Vitest removes that block from production builds when you set up `define` and `includeSource` correctly. It suits small utility functions, but most teams keep tests in separate files because it mixes concerns.

## 84: How do you configure Vitest Browser Mode?

Install a provider package, then set `browser` in the config. Browser Mode runs your tests in a real browser:

```bash
npm install -D vitest @vitest/browser-playwright
```

```js
import { defineConfig } from "vitest/config";
import { playwright } from "@vitest/browser-playwright";

export default defineConfig({
  test: {
    browser: {
      enabled: true,
      provider: playwright(),
      instances: [{ browser: "chromium" }],
      headless: true,
    },
  },
});
```

## 85: What is the difference between Browser Mode and jsdom?

jsdom is a fake DOM written in JavaScript. It is fast but does not do layout, CSS, real focus rules or real events in the browser sense. Browser Mode runs tests in a real browser such as Chromium, so it can check layout, visibility and real user input. It is slower, so many teams use both: jsdom for most unit tests and Browser Mode for UI tests that depend on the browser.

## 86: How do you locate elements in Browser Mode?

Import `page` from `vitest/browser`, then use locators such as `page.getByRole`, `page.getByLabelText` or `page.getByText`. Locators wait for the element to appear, and they are preferred over query helpers because they retry automatically:

```js
import { expect, it } from "vitest";
import { page, userEvent } from "vitest/browser";

it("fills in the login form", async () => {
  await userEvent.fill(page.getByLabelText("Email"), "ada@example.com");
  await expect
    .element(page.getByRole("button", { name: "Log in" }))
    .toBeEnabled();
});
```

## 87: How do you run only one browser project in Browser Mode?

List every browser you want in `browser.instances`, then keep the run small during development by filtering with `--project` or by setting `headless` from the command line with `--browser.headless`. Each instance is a separate project in the run.

## 88: What does --shard do?

It splits the test files across several machines or jobs. `--shard=1/3` runs the first third of the files, `--shard=2/3` the second, and so on. Combine it with a CI matrix to cut the total run time. Each job should run the same Vitest version and config.

## 89: How do you write a JUnit report for CI?

Use the `junit` reporter and set an output file:

```bash
npx vitest run --reporter=junit --outputFile=./reports/junit.xml
```

Most CI systems can show these results as test summaries and failure details.

## 90: What is allowOnly used for?

`allowOnly` controls whether `test.only` and `describe.only` are allowed. It is `true` in local runs and `false` in CI, so a forgotten `.only` fails the build instead of skipping the rest of the suite. Set it explicitly in the config if you want the same rule everywhere.

## 91: What does sequence.shuffle do?

It runs the tests in a random order. This finds tests that depend on each other. You can repeat a run with the same order by setting a fixed `sequence.seed`. A stable order is the default, which keeps output easy to read.

## 92: How do you test code that uses process.env?

Stub the values with `vi.stubEnv` so the tests do not depend on the machine. For code that reads `import.meta.env`, `vi.stubEnv` works too. Reset the values in an `afterEach` hook with `vi.unstubAllEnvs()`.

## 93: How do you mock a Node.js built-in module such as fs?

Call `vi.mock` with the module name. Use the `node:` prefix to match how the code imports it:

```js
import { expect, it, vi } from "vitest";
import { readConfig } from "./config.js";

vi.mock("node:fs/promises", () => ({
  readFile: vi.fn(async () => '{"port":3000}'),
}));

it("reads the port", async () => {
  expect(await readConfig()).toEqual({ port: 3000 });
});
```

## 94: Why can't you use vi.spyOn on an ES module export?

ES module exports are read-only bindings. You cannot replace them on the module namespace object. Use `vi.mock` to replace the whole module, or move the function into an object that you export and spy on the object's method. Spying on a method of a class instance or a plain object works fine.

## 95: How do you test an Express API without a real port?

Use a test client such as Supertest, or start the app on port 0 so the operating system picks a free port, then call it with `fetch`:

```js
import { afterAll, beforeAll, expect, it } from "vitest";
import { createApp } from "./app.js";

let server;
let baseUrl;

beforeAll(async () => {
  server = createApp().listen(0);
  await new Promise((resolve) => server.once("listening", resolve));
  baseUrl = `http://localhost:${server.address().port}`;
});

afterAll(() => {
  server.close();
});

it("returns a health check", async () => {
  const res = await fetch(`${baseUrl}/health`);
  expect(res.status).toBe(200);
});
```

## 96: How does Vitest handle unhandled errors and promise rejections?

Vitest catches errors that happen outside a test, such as an unhandled promise rejection or an error in a timer. It marks the run as failed and reports the error. Fix the source of the error rather than turning off the check.

## 97: What does vi.resetModules do?

It clears Vitest's module cache, so the next `import()` loads a fresh copy of each module. Use it when a module keeps state at its top level and each test needs a clean version. It does not affect modules that were already imported by name at the top of the file.

## 98: How do you test a function that uses timers and promises together?

Use fake timers, then advance the clock and wait for pending promises to settle. `vi.advanceTimersByTimeAsync` does both steps, which avoids a common bug where the test checks the result before the promise chain finishes:

```js
it("retries after one second", async () => {
  vi.useFakeTimers();
  const task = vi
    .fn()
    .mockRejectedValueOnce(new Error("fail"))
    .mockResolvedValue("ok");

  const result = retry(task, { delay: 1000 });
  await vi.advanceTimersByTimeAsync(1000);

  await expect(result).resolves.toBe("ok");
  vi.useRealTimers();
});
```

## 99: What is the difference between vi.clearAllMocks and vi.resetAllMocks?

`vi.clearAllMocks` clears the call history of every mock but keeps their implementations. `vi.resetAllMocks` clears the history and removes the implementations, so mocks return `undefined` again. Use `clearAllMocks` in most `beforeEach` hooks, and reset only when you need a clean slate.

## 100: How would you structure tests for a project with unit, integration and browser tests?

Keep the test files near the code they check, and name them by type, such as `*.unit.test.js`, `*.integration.test.js` and `*.browser.test.js`. Define one project per type in `test.projects`, each with its own `include`, environment and browser settings. In CI, run the unit project on every commit, and run the integration and browser projects in a separate job, using `--project` to pick them. Share one base config with `extends` so the settings stay in one place.

---

# Advanced Questions (101-150)

## 101: How does Vitest run a test file internally?

Vitest asks Vite to transform each test file and its imports, so TypeScript, JSX, aliases and plugins all apply. The transformed modules run in a worker (a child process, thread or VM context, depending on the `pool`). Vitest provides the `describe`, `test` and `expect` runtime, collects the results, and sends them back to the main process, which prints the report. Because the module graph goes through Vite, a change to a source file can invalidate only the tests that import it.

## 102: What is the difference between the forks, threads and vmThreads pools?

`forks` starts a child process per worker. It isolates native code and global state well, and it is the default. `threads` uses Node.js worker threads, which start faster but share a process, so native addons and some globals can leak between tests. `vmThreads` runs each file in a separate `vm` context inside a thread. It is strong on isolation, but code runs in a VM, so some Node.js globals and modules can behave differently. Choose by checking your code and dependencies, not by guessing.

## 103: How does isolate: false affect correctness and speed?

With `isolate: false`, several test files can share one module instance and one environment. Startup cost drops, and large suites can run faster. The cost is that a mock, a timer or a module-level cache from one file can change another file's results. It is a reasonable choice only when each file restores everything it changes and the suite is stable under random order.

## 104: Why do mocks sometimes leak between test files?

With isolation on, each file gets its own module registry, so mocks should not leak. Leaks happen when state lives outside the module system, such as on `globalThis`, in `process.env`, on a shared singleton created by a native module, or in a `setupFiles` entry that mutates something. Fix the leak by restoring the global in `afterEach` (`vi.unstubAllGlobals()`, `vi.unstubAllEnvs()`, `vi.restoreAllMocks()`) or by moving the shared state into a fixture.

## 105: What is the difference between globalSetup and setupFiles for sharing data?

`globalSetup` runs in the main process, while the test files run in workers. It cannot pass values to the workers by assignment. It can use `provide` to publish a value, and each test reads it with `inject` from `vitest`. This lets a global setup start a database and hand its connection string to the tests safely, without relying on environment variables set at the wrong time.

## 106: How does vi.mock work with ES modules and the module graph?

`vi.mock` registers a mock for a resolved module path. Vitest resolves the path the same way Vite does, so an alias and a relative import that point to the same file share one mock. If the module is imported under two different specifiers that resolve to different files, the mock applies to only one. The mock is hoisted, so it is registered before the test file's own imports are evaluated.

## 107: What is a common cause of "mock not applied" bugs?

The most common cause is a mock path that does not resolve to the same file the code imports. Other causes are an import that happens before the mock is registered (for example, from a `setupFiles` entry), a `vi.mock` call that uses a variable not available when hoisted, or a module that is pulled in through a different alias. Checking the resolved path, and moving shared setup so it runs after the mock registration, usually fixes it.

## 108: How do you test code that depends on the order of module-level side effects?

Use `vi.resetModules()` and a dynamic `await import()` inside each test. This runs the module's top-level code again for every test, so you can check what happens on first load, on a second load, or after an error. Keep these tests few, because top-level side effects are hard to reason about.

## 109: What are the trade-offs of vi.mock versus dependency injection?

`vi.mock` lets you test code without changing it, which is useful for legacy code and third-party modules. It hides the real dependency, and it can break when the import path changes. Dependency injection makes the dependency explicit: the function takes a client as an argument, and the test passes a fake. Injection tests are simpler and more robust, so for new code, pass dependencies in and reserve `vi.mock` for modules you cannot change.

## 110: How do you reduce the total run time of a large suite?

Several steps help, and their effect depends on where the time goes. Run `vitest run --reporter=verbose` to see slow files and tests. Then:

- keep the default `forks` pool unless it is the bottleneck
- split the suite with `--shard` across CI jobs
- move slow browser or integration tests into their own projects
- avoid large fixtures and real network calls in unit tests
- use `vi.useFakeTimers` instead of real delays
- measure before and after each change

## 111: How does the sequence.concurrent option interact with test.sequential?

`sequence.concurrent: true` makes every test in every file start together by default. A `test.sequential` marks one test or group to run in order even when concurrency is on. Use this combination when most tests are independent but a few share a resource, such as a database table that must be reset in a fixed order.

## 112: What does test.concurrent change for mocks and vi.spyOn?

Concurrent tests in the same file overlap in time. A spy or stub set up by one test is visible to the other, so one test's `mockRestore` can break another. Avoid global mocks in concurrent tests. Use the per-test `expect` from the context, and prefer local objects and injected dependencies.

## 113: How do you test a function that uses AbortController and timeouts?

Use fake timers and check that the signal is aborted after the time passes. Then check that the function rejects with the abort reason:

```js
it("aborts after the timeout", async () => {
  vi.useFakeTimers();
  const pending = fetchWithTimeout("/slow", { timeout: 500 });
  const assertion = expect(pending).rejects.toThrow("aborted");

  await vi.advanceTimersByTimeAsync(500);
  await assertion;
  vi.useRealTimers();
});
```

Attach the `rejects` assertion before advancing the timers, so the rejection is handled and does not surface as an unhandled error.

## 114: How do you test code that runs in a Web Worker?

Use Browser Mode, where a real Worker exists, or split the code so the worker's logic is a plain function that the test imports and calls directly. In Node.js, you can mock the `Worker` class with `vi.stubGlobal`, but that tests the mock, not the message flow. Keep an integration test that uses the real Worker for the message protocol.

## 115: What is the difference between vi.useFakeTimers options toFake and the default?

By default, fake timers replace a standard set of timer functions, including `setTimeout`, `setInterval` and `Date`. The `toFake` option lets you choose the list, which matters when a library uses `performance.now()`, `queueMicrotask` or `nextTick` and you want those to stay real. Faking too much can stop promises or I/O from resolving, so fake only what the test needs.

## 116: How do you test code that depends on Date and time zones?

Set a fixed date with `vi.setSystemTime`, and set the time zone for the run with the `TZ` environment variable, for example `TZ=UTC vitest run`, or in the test script in `package.json`. Without this, the same test can pass on a developer machine and fail in CI. Set `TZ` in the environment that starts the test process, so every worker inherits it.

## 117: What is a common problem with snapshots of large or unstable output?

Snapshots fail when the output includes things that change on every run, such as random IDs, timestamps or the order of unordered data. Fix the source by injecting a fixed ID generator, using fake timers, or sorting the data before the snapshot. Snapshot tests are a poor fit for large unstable output. Use targeted assertions there.

## 118: How do custom serializers work for snapshots?

`expect.addSnapshotSerializer` (or the `snapshotSerializers` config option) registers a function that decides how a value appears in a snapshot. It has a `test` check and a `serialize` function. This is useful for types that print as noise, such as a DOM node tree that needs filtering or a class instance with private fields.

## 119: How do you make a flaky test easier to diagnose?

First, reproduce it by running the suite with `vitest run --sequence.shuffle` and a fixed `sequence.seed`, so the failing order can be repeated. Then check for shared state, real timers, real network calls and race conditions between `await`s. Use `onTestFailed` to print extra context on failure. Use `retry` only as a temporary guard while you fix the cause.

## 120: What does onTestFailed give you that afterEach does not?

`onTestFailed` runs only when the test fails, and it receives the failing result. `afterEach` runs after every test, pass or fail. Use `onTestFailed` for diagnostics such as dumping a DOM snapshot or logs, so a passing run stays quiet.

## 121: How does the coverage provider decide which files to report?

By default, coverage covers only files the tests import. Use `coverage.include` to name the files that count, so a source file that no test loads still shows up with 0 percent. Exclude generated code, test files and config files with `coverage.exclude`, because they distort the numbers.

## 122: Why does V8 coverage sometimes differ from Istanbul coverage?

V8 counts executed ranges in the transpiled code and maps them back with source maps, so the mapping can be less exact for some transforms, such as heavy TypeScript or JSX output. Istanbul instruments the source before it runs. Results can differ for branches and for code the transform removes. Compare both on one module before you trust a threshold, and keep the provider the same across the team.

## 123: How do you test a plugin or custom Vite config inside a Vitest project?

Import the plugin into the Vitest config and add it to `plugins`. For a plugin that transforms code, test its `transform` hook directly by calling it with a sample input, and check the output. For end-to-end behavior, run a small fixture project through Vite's build API in a `globalSetup` step, then assert on the output files.

## 124: What does expect.poll give you over vi.waitFor?

Both retry until a check passes. `expect.poll` reads a value and runs a matcher on it, which reads well for a single value that changes. `vi.waitFor` takes a whole callback, so it fits a group of assertions or a side effect, such as a DOM check. Either can hide a slow path if the timeout is too long, so set a timeout that matches the real expected delay.

## 125: How do you test an event emitter for a single event with a timeout?

Wrap the event in a promise that also rejects after a timeout, then `await` it in the test. This avoids a test that hangs for the full test timeout when the event never fires:

```js
function once(emitter, event, ms = 1000) {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(
      () => reject(new Error(`no ${event} in ${ms} ms`)),
      ms,
    );
    emitter.once(event, (value) => {
      clearTimeout(timer);
      resolve(value);
    });
  });
}

it("emits ready", async () => {
  const value = await once(server, "ready");
  expect(value).toBe("ok");
});
```

## 126: How do you migrate a Jest suite to Vitest?

Most tests move with small changes. Replace `jest.fn` with `vi.fn`, `jest.mock` with `vi.mock`, `jest.spyOn` with `vi.spyOn`, and the timer and date helpers with their `vi` versions. Move `moduleNameMapper` to `resolve.alias`, and replace the `transform` settings with Vite plugins if you need them. Import the globals explicitly or set `globals: true` during the move, then remove the global imports later. Run both suites side by side for a while so a change in behavior shows up early.

## 127: What is different about vi.mock hoisting compared with jest.mock?

Both are hoisted above imports, but Jest uses Babel to do it, and Vitest does it with its own transform. The practical rule is the same: a factory cannot use variables from the test file unless they come from `vi.hoisted`. Code written for Jest that relied on the factory seeing a `const` declared later in the file needs `vi.hoisted` after the migration.

## 128: How do you test a Vue component's composable without mounting the component?

Call the composable inside a small wrapper that runs it in a Vue scope, or use `effectScope` from Vue to keep reactive effects tied to the test. Then check the returned refs and computed values directly. Mount the component only when the test needs the template or events. This keeps the test focused on the logic.

## 129: How do you test a server-side rendering function?

Set `environment: 'node'` for the file, since SSR code often checks `typeof window`. Call the render function with a fixed request and compare the HTML to a snapshot or to assertions on key elements. Keep the SSR output deterministic by injecting IDs and dates, so the snapshot does not change between runs.

## 130: How do you use MSW (Mock Service Worker) with Vitest?

MSW intercepts requests at the network layer, so the code under test does not know it is mocked. In Node.js, use `setupServer` from `msw/node`, and start it in the test setup file. Reset the handlers after each test, so one test's overrides do not affect the next:

```js
import { setupServer } from "msw/node";
import { http, HttpResponse } from "msw";
import { afterAll, afterEach, beforeAll } from "vitest";

export const server = setupServer(
  http.get("https://api.example.com/users/:id", ({ params }) =>
    HttpResponse.json({ id: params.id, name: "Ada" }),
  ),
);

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

## 131: What is toMatchScreenshot in Browser Mode?

It is a matcher for visual regression testing. On the first run it saves a screenshot of an element or page as a reference image. On later runs it takes a new screenshot and compares it with the reference, and it fails if the difference is above the allowed threshold. Treat the reference images as test assets, review them when they change, and run them in a stable environment, because fonts and rendering differ between operating systems.

## 132: How do you test a CLI tool written in Node.js?

Run the CLI in a child process with `execa` or Node's `child_process`, then check the exit code, stdout and stderr. This tests the real entry point, including argument parsing. Keep the process short-lived, and set a timeout so a hang does not block the run. Use unit tests for the logic and a few process tests for the wiring.

## 133: How do you test code that reads a file from disk?

Use a temporary directory per test. Create the files you need with `fs.mkdtemp` in `beforeEach`, and remove the directory in `afterEach`. This avoids mocks that hide real path bugs. Mock the file system only when the test is about error handling and the real error is hard to trigger.

## 134: How do you test a database repository without a live database?

You have three main options. Use an in-memory database such as SQLite when the SQL is simple. Run a real database in Docker from `globalSetup`, and wrap each test in a transaction that rolls back. Or fake the repository interface for unit tests of code above it. Run the real-database tests in their own project, so unit tests stay fast.

## 135: What does vitest related do?

It runs the tests that depend on the files you pass in, based on the module graph. It is useful in pre-commit hooks, where you want to run only the tests for the staged files. It works well when the import graph is accurate, and it misses tests that depend on files by name or on runtime data.

## 136: What is the vitest bench command?

It runs benchmark files, which use `bench()` from `vitest` and have names like `*.bench.js`. Each benchmark reports operations per second and timing statistics. Benchmarks measure relative speed inside one machine and one run, so compare results on the same hardware, and repeat them before you draw conclusions.

## 137: How do you prevent test.only or skipped tests from reaching main?

Set `allowOnly: false` so the run fails on `.only`. For skipped tests, add a lint rule that flags `.skip` and `.todo`, or count them in the report and set a limit in CI. A forgotten skip is easy to miss, so make it visible in the review process.

## 138: What is the risk of running tests against production services?

Tests can change or delete real data, send real emails or charge real cards. Use separate test accounts, sandbox keys and local services. Load test credentials from the environment in CI, never from committed files, and fail fast if the URL points to production. Mock third-party services for most tests, and keep a small set of live checks that are clearly separate.

## 139: How do you keep secrets out of snapshots and test output?

Redact values before they reach a snapshot, such as tokens, emails or API keys, with a custom serializer or by replacing them in the test data with fixed placeholders. Check that the reporter output in CI logs does not print full request headers. Treat snapshot files as source code and review them for leaked values before a commit.

## 140: What is the difference between vi.mock and vi.spyOn for testing side effects?

`vi.mock` replaces a whole module before any code loads it, which is the right tool for third-party or hard-to-reach dependencies. `vi.spyOn` replaces a method on an object that already exists, which is good for a method on a shared object, such as `console` or a client instance. Spies are narrower and easier to restore, so prefer them when the object is in your hands.

## 141: How do you design a custom reporter?

A custom reporter is an object or class with lifecycle methods that Vitest calls during the run, such as when a test finishes or when the run ends. Implement only the methods you need, and keep output and side effects inside them. Pass it through the `reporters` option, and use a path or package name for a reporter in another file. Keep reporters free of heavy work, because they run in the main process during the whole run.

## 142: What is a custom pool?

A pool decides how test files are run in workers. Vitest lets you write a custom pool for special runtimes, such as a remote machine or a sandboxed environment. It is an advanced extension point, so use it only when none of the built-in pools fit, and test it against the full suite before relying on it.

## 143: How would you test a library's public API and types?

Write runtime tests that import the package through its public entry point, not the source files. Check that each export in `package.json` resolves and has the expected shape. Add type tests with `expectTypeOf` in `*.test-d.ts` files, and run them in CI. Build the package first and test the built output, because the published files are what consumers use.

## 144: How do you test a route handler in a framework that uses the Web Request and Response API?

Call the handler directly with a `Request` object and check the returned `Response`. This works in Node.js 18 and later and in edge runtimes, because both use the same Web API types. Set `environment: 'edge-runtime'` if the handler uses edge-only globals, and keep the handler free of framework objects so it is easy to test.

## 145: How do you handle a test that depends on a real clock and network timing?

Replace the clock with fake timers and the network with a mock server such as MSW, so the result does not depend on machine speed. When the timing itself is the thing under test, use generous timeouts with `expect.poll` or `vi.waitFor`, and keep the test in an integration project so it does not slow down unit runs.

## 146: What would you check first if a Vitest suite is slow in CI but fast locally?

Start with CPU and memory. CI machines often have fewer cores, so the default worker count may be too high or too low. Check the pool, whether `isolate` is on, whether tests use real timers or real network calls, and whether browser tests run in the same job as unit tests. Compare the verbose report from both environments to find the slow files, then fix the largest cost first.

## 147: How do you structure a monorepo with Vitest?

Keep a shared base config, and in each package add a small config that extends it or that is a project in the root `test.projects` list. Each package runs its own tests in its own environment. Use `--project` to run one package, and run only the packages affected by a change in CI. Keep shared test helpers in a private package, so the packages do not import each other's test files.

## 148: How would you decide what to unit test, integration test and browser test?

Unit tests cover pure logic, edge cases and error paths, and they should be the bulk of the suite. Integration tests check that modules work together, such as a route with a real database. Browser tests check things that only a browser shows, such as layout, focus, and real input events. Keep each layer small and focused, and move a test down to a faster layer whenever the behavior it checks does not need the layer above it.

## 149: What are the trade-offs of many mocks in a test suite?

Mocks make tests fast and isolated, but a suite full of mocks can pass while the real code is broken. Each mock encodes an assumption about how a dependency behaves, and these assumptions drift as the dependency changes. Keep mocks at the edges of the system, add a few integration tests against real dependencies, and update mocks when the real API changes.

## 150: How would you explain Vitest's role in a team's testing strategy?

Vitest is the fast, Vite-based runner for most tests, with one configuration shared across the project. The team writes unit tests for logic, integration tests for module boundaries and browser tests for UI behavior, each in its own project. CI runs the fast layers on every change and the slower layers on a schedule or on merge. Coverage thresholds, `allowOnly: false` and sharding keep the suite honest and fast as it grows.
