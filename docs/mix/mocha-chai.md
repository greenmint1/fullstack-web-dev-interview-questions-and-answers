# Mocha and Chai Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Mocha 12 (which needs Node.js 20.19 or newer, or 22.12 or newer), Chai 6 (ESM only) and Sinon 22. Code examples use ES modules (`"type": "module"` in package.json) unless a question says otherwise.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Mocha?](#1-what-is-mocha)
- [2: What is Chai?](#2-what-is-chai)
- [3: How do Mocha and Chai work together?](#3-how-do-mocha-and-chai-work-together)
- [4: How do you install Mocha and Chai?](#4-how-do-you-install-mocha-and-chai)
- [5: What does describe do in Mocha?](#5-what-does-describe-do-in-mocha)
- [6: What does it do in Mocha?](#6-what-does-it-do-in-mocha)
- [7: How do you run Mocha tests from the command line?](#7-how-do-you-run-mocha-tests-from-the-command-line)
- [8: Where does Mocha look for test files by default?](#8-where-does-mocha-look-for-test-files-by-default)
- [9: What is the BDD interface?](#9-what-is-the-bdd-interface)
- [10: What are the four Mocha hooks?](#10-what-are-the-four-mocha-hooks)
- [11: In what order do Mocha hooks run?](#11-in-what-order-do-mocha-hooks-run)
- [12: How do you nest describe blocks?](#12-how-do-you-nest-describe-blocks)
- [13: How do you skip a test in Mocha?](#13-how-do-you-skip-a-test-in-mocha)
- [14: How do you run only one test or suite?](#14-how-do-you-run-only-one-test-or-suite)
- [15: What is the default timeout for a Mocha test?](#15-what-is-the-default-timeout-for-a-mocha-test)
- [16: How do you write an async test with async and await?](#16-how-do-you-write-an-async-test-with-async-and-await)
- [17: Why should an async test return the promise?](#17-why-should-an-async-test-return-the-promise)
- [18: What is the done callback in Mocha?](#18-what-is-the-done-callback-in-mocha)
- [19: Why do arrow functions break this.timeout in Mocha?](#19-why-do-arrow-functions-break-thistimeout-in-mocha)
- [20: What does the expect equal assertion check?](#20-what-does-the-expect-equal-assertion-check)
- [21: What is the difference between equal and eql in Chai?](#21-what-is-the-difference-between-equal-and-eql-in-chai)
- [22: What is the difference between expect, should and assert in Chai?](#22-what-is-the-difference-between-expect-should-and-assert-in-chai)
- [23: How do you check that a value is true or truthy?](#23-how-do-you-check-that-a-value-is-true-or-truthy)
- [24: How do you check that an array contains a value?](#24-how-do-you-check-that-an-array-contains-a-value)
- [25: How do you check that an object has a property?](#25-how-do-you-check-that-an-object-has-a-property)
- [26: How do you check that a function throws an error?](#26-how-do-you-check-that-a-function-throws-an-error)
- [27: How do you check the type of a value in Chai?](#27-how-do-you-check-the-type-of-a-value-in-chai)
- [28: What does the not chain do?](#28-what-does-the-not-chain-do)
- [29: What does deep do in Chai?](#29-what-does-deep-do-in-chai)
- [30: How do you check numbers that are close, like floating point results?](#30-how-do-you-check-numbers-that-are-close-like-floating-point-results)
- [31: How do you check the length of an array or string?](#31-how-do-you-check-the-length-of-an-array-or-string)
- [32: How do you run only tests whose titles match a pattern?](#32-how-do-you-run-only-tests-whose-titles-match-a-pattern)
- [33: What does the bail option do?](#33-what-does-the-bail-option-do)
- [34: What does the exit flag do?](#34-what-does-the-exit-flag-do)
- [35: What is a pending test?](#35-what-is-a-pending-test)
- [36: Where can Mocha read its configuration from?](#36-where-can-mocha-read-its-configuration-from)
- [37: What is a common .mocharc.yml file?](#37-what-is-a-common-mocharcyml-file)
- [38: What does the spec setting do?](#38-what-does-the-spec-setting-do)
- [39: What is the default reporter in Mocha?](#39-what-is-the-default-reporter-in-mocha)
- [40: What does the dot reporter show?](#40-what-does-the-dot-reporter-show)
- [41: How do you write Mocha tests as ES modules?](#41-how-do-you-write-mocha-tests-as-es-modules)
- [42: Do you need to import describe and it in Mocha?](#42-do-you-need-to-import-describe-and-it-in-mocha)
- [43: What does the this keyword point to inside a describe callback?](#43-what-does-the-this-keyword-point-to-inside-a-describe-callback)
- [44: How do you compare two objects with deep equality?](#44-how-do-you-compare-two-objects-with-deep-equality)
- [45: What is assert.strictEqual in Chai?](#45-what-is-assertstrictequal-in-chai)
- [46: Why do test titles matter?](#46-why-do-test-titles-matter)
- [47: How do you organize test files in a project?](#47-how-do-you-organize-test-files-in-a-project)
- [48: What is the purpose of beforeEach?](#48-what-is-the-purpose-of-beforeeach)
- [49: What is Sinon used for alongside Mocha?](#49-what-is-sinon-used-for-alongside-mocha)
- [50: What is a test fixture?](#50-what-is-a-test-fixture)

### Moderate Questions (51-100)

- [51: How do you set a timeout for one test?](#51-how-do-you-set-a-timeout-for-one-test)
- [52: How do you set a timeout for a hook?](#52-how-do-you-set-a-timeout-for-a-hook)
- [53: What does this.slow do?](#53-what-does-thisslow-do)
- [54: How do you retry a flaky test in Mocha?](#54-how-do-you-retry-a-flaky-test-in-mocha)
- [55: Do retries apply to hooks as well as tests?](#55-do-retries-apply-to-hooks-as-well-as-tests)
- [56: Why are retries a poor fix for flaky tests?](#56-why-are-retries-a-poor-fix-for-flaky-tests)
- [57: What does watch mode do in Mocha?](#57-what-does-watch-mode-do-in-mocha)
- [58: How do you control which files watch mode monitors?](#58-how-do-you-control-which-files-watch-mode-monitors)
- [59: What is a root hook plugin?](#59-what-is-a-root-hook-plugin)
- [60: How do you load a root hook plugin?](#60-how-do-you-load-a-root-hook-plugin)
- [61: What does parallel mode do?](#61-what-does-parallel-mode-do)
- [62: What should you watch out for with parallel mode?](#62-what-should-you-watch-out-for-with-parallel-mode)
- [63: Which reporters come built into Mocha?](#63-which-reporters-come-built-into-mocha)
- [64: How do you produce JUnit XML reports for a CI system?](#64-how-do-you-produce-junit-xml-reports-for-a-ci-system)
- [65: Can you use more than one reporter at once?](#65-can-you-use-more-than-one-reporter-at-once)
- [66: Can you use top level await in a Mocha test file?](#66-can-you-use-top-level-await-in-a-mocha-test-file)
- [67: What does chai.use do?](#67-what-does-chaiuse-do)
- [68: How do you set up chai-as-promised?](#68-how-do-you-set-up-chai-as-promised)
- [69: What does eventually do in chai-as-promised?](#69-what-does-eventually-do-in-chai-as-promised)
- [70: What happens if you forget await with chai-as-promised?](#70-what-happens-if-you-forget-await-with-chai-as-promised)
- [71: How do you enable should syntax in an ES module?](#71-how-do-you-enable-should-syntax-in-an-es-module)
- [72: What are the chain words in Chai?](#72-what-are-the-chain-words-in-chai)
- [73: How do you check a value against a regular expression?](#73-how-do-you-check-a-value-against-a-regular-expression)
- [74: How do you check that one array has the same items as another in any order?](#74-how-do-you-check-that-one-array-has-the-same-items-as-another-in-any-order)
- [75: How do you check that a spy was called?](#75-how-do-you-check-that-a-spy-was-called)
- [76: How do you make a stub return a value or throw an error?](#76-how-do-you-make-a-stub-return-a-value-or-throw-an-error)
- [77: How do you stub a method on an object?](#77-how-do-you-stub-a-method-on-an-object)
- [78: What is a Sinon sandbox?](#78-what-is-a-sinon-sandbox)
- [79: How do you use fake timers with Sinon?](#79-how-do-you-use-fake-timers-with-sinon)
- [80: How do you test async code that uses timers with fake timers?](#80-how-do-you-test-async-code-that-uses-timers-with-fake-timers)
- [81: What is the difference between a spy, a stub and a fake in Sinon?](#81-what-is-the-difference-between-a-spy-a-stub-and-a-fake-in-sinon)
- [82: What is a Sinon mock?](#82-what-is-a-sinon-mock)
- [83: How do you test an Express route with Supertest?](#83-how-do-you-test-an-express-route-with-supertest)
- [84: Why should you export the Express app separately from calling listen?](#84-why-should-you-export-the-express-app-separately-from-calling-listen)
- [85: How do you send a JSON body and check a 201 status with Supertest?](#85-how-do-you-send-a-json-body-and-check-a-201-status-with-supertest)
- [86: How do you test a route that needs an auth token?](#86-how-do-you-test-a-route-that-needs-an-auth-token)
- [87: How do you keep cookies between requests in Supertest?](#87-how-do-you-keep-cookies-between-requests-in-supertest)
- [88: How do you measure code coverage with c8 and Mocha?](#88-how-do-you-measure-code-coverage-with-c8-and-mocha)
- [89: How do you measure code coverage with nyc and Mocha?](#89-how-do-you-measure-code-coverage-with-nyc-and-mocha)
- [90: What is the difference between c8 and nyc?](#90-what-is-the-difference-between-c8-and-nyc)
- [91: How do you fail a build when coverage is too low?](#91-how-do-you-fail-a-build-when-coverage-is-too-low)
- [92: How do you handle a real database in Mocha tests?](#92-how-do-you-handle-a-real-database-in-mocha-tests)
- [93: How do you change environment variables in a test and restore them?](#93-how-do-you-change-environment-variables-in-a-test-and-restore-them)
- [94: Why does module state carry over between tests in ESM?](#94-why-does-module-state-carry-over-between-tests-in-esm)
- [95: How do you test that an async function throws an error?](#95-how-do-you-test-that-an-async-function-throws-an-error)
- [96: How do you wait for an event in a test?](#96-how-do-you-wait-for-an-event-in-a-test)
- [97: How do you generate many tests from one table of data?](#97-how-do-you-generate-many-tests-from-one-table-of-data)
- [98: Should you test private functions directly?](#98-should-you-test-private-functions-directly)
- [99: How do you run Mocha tests written in TypeScript?](#99-how-do-you-run-mocha-tests-written-in-typescript)
- [100: How does Mocha signal results to CI?](#100-how-does-mocha-signal-results-to-ci)

### Advanced Questions (101-150)

- [101: How does Mocha run tests internally?](#101-how-does-mocha-run-tests-internally)
- [102: What are the Mocha interfaces, and can you write your own?](#102-what-are-the-mocha-interfaces-and-can-you-write-your-own)
- [103: How do you run Mocha from code instead of the command line?](#103-how-do-you-run-mocha-from-code-instead-of-the-command-line)
- [104: Why use loadFilesAsync instead of loadFiles?](#104-why-use-loadfilesasync-instead-of-loadfiles)
- [105: How do you listen for test results in your own reporter?](#105-how-do-you-listen-for-test-results-in-your-own-reporter)
- [106: How does Mocha handle uncaught exceptions and unhandled promise rejections?](#106-how-does-mocha-handle-uncaught-exceptions-and-unhandled-promise-rejections)
- [107: What does the allow-uncaught option do?](#107-what-does-the-allow-uncaught-option-do)
- [108: What happens when a before hook fails?](#108-what-happens-when-a-before-hook-fails)
- [109: Why do tests that finish late cause confusing failures?](#109-why-do-tests-that-finish-late-cause-confusing-failures)
- [110: How do shared mutable objects across tests cause order dependence?](#110-how-do-shared-mutable-objects-across-tests-cause-order-dependence)
- [111: How does file load order affect a Mocha run?](#111-how-does-file-load-order-affect-a-mocha-run)
- [112: How do you test a CommonJS and an ESM package in the same suite?](#112-how-do-you-test-a-commonjs-and-an-esm-package-in-the-same-suite)
- [113: How do you mock an ES module import without a test library?](#113-how-do-you-mock-an-es-module-import-without-a-test-library)
- [114: Why does sinon.stub on an imported function sometimes not work?](#114-why-does-sinonstub-on-an-imported-function-sometimes-not-work)
- [115: What does sinon.replace do?](#115-what-does-sinonreplace-do)
- [116: What does the toFake option do in Sinon fake timers?](#116-what-does-the-tofake-option-do-in-sinon-fake-timers)
- [117: How do you set a fixed date in a test with Sinon?](#117-how-do-you-set-a-fixed-date-in-a-test-with-sinon)
- [118: What is shouldAdvanceTime in Sinon?](#118-what-is-shouldadvancetime-in-sinon)
- [119: What are the pitfalls with fake timers and promises?](#119-what-are-the-pitfalls-with-fake-timers-and-promises)
- [120: How do you structure a Sinon sandbox across a large suite?](#120-how-do-you-structure-a-sinon-sandbox-across-a-large-suite)
- [121: How do you write a custom Chai assertion?](#121-how-do-you-write-a-custom-chai-assertion)
- [122: What are flags in Chai and why do they matter?](#122-what-are-flags-in-chai-and-why-do-they-matter)
- [123: How does Chai's deep equality handle Maps, Sets, Dates and cycles?](#123-how-does-chais-deep-equality-handle-maps-sets-dates-and-cycles)
- [124: Why can two objects that look different pass a deep equal check?](#124-why-can-two-objects-that-look-different-pass-a-deep-equal-check)
- [125: How do you make Chai show a full diff for big objects?](#125-how-do-you-make-chai-show-a-full-diff-for-big-objects)
- [126: What does chai.config.includeStack do?](#126-what-does-chaiconfigincludestack-do)
- [127: When should you use a stub, a fake or the real dependency in a test?](#127-when-should-you-use-a-stub-a-fake-or-the-real-dependency-in-a-test)
- [128: How do you test an Express error handler with Supertest?](#128-how-do-you-test-an-express-error-handler-with-supertest)
- [129: How do you upload a file in a Supertest request?](#129-how-do-you-upload-a-file-in-a-supertest-request)
- [130: How do you avoid leaked handles when testing an HTTP server with Supertest?](#130-how-do-you-avoid-leaked-handles-when-testing-an-http-server-with-supertest)
- [131: How do you test a WebSocket server in Mocha?](#131-how-do-you-test-a-websocket-server-in-mocha)
- [132: What goes wrong with c8 coverage and TypeScript?](#132-what-goes-wrong-with-c8-coverage-and-typescript)
- [133: Why do child processes show no coverage?](#133-why-do-child-processes-show-no-coverage)
- [134: How do you find out why a test is flaky?](#134-how-do-you-find-out-why-a-test-is-flaky)
- [135: How do you test code that depends on the current date?](#135-how-do-you-test-code-that-depends-on-the-current-date)
- [136: How do you test code that uses Promise.all and concurrency?](#136-how-do-you-test-code-that-uses-promiseall-and-concurrency)
- [137: How do you speed up a large Mocha suite?](#137-how-do-you-speed-up-a-large-mocha-suite)
- [138: How does Mocha differ from Jest?](#138-how-does-mocha-differ-from-jest)
- [139: How does Mocha compare with Vitest?](#139-how-does-mocha-compare-with-vitest)
- [140: How does node:test compare with Mocha?](#140-how-does-nodetest-compare-with-mocha)
- [141: When is Mocha still a good choice in 2026?](#141-when-is-mocha-still-a-good-choice-in-2026)
- [142: How do you move a Mocha suite to node:test or Vitest?](#142-how-do-you-move-a-mocha-suite-to-nodetest-or-vitest)
- [143: How do you type check Mocha tests with TypeScript?](#143-how-do-you-type-check-mocha-tests-with-typescript)
- [144: How do you test a CLI tool written in Node.js?](#144-how-do-you-test-a-cli-tool-written-in-nodejs)
- [145: How do you mock HTTP calls made by the code under test?](#145-how-do-you-mock-http-calls-made-by-the-code-under-test)
- [146: What is a test factory and why use one?](#146-what-is-a-test-factory-and-why-use-one)
- [147: How do you keep test helpers from becoming a second codebase?](#147-how-do-you-keep-test-helpers-from-becoming-a-second-codebase)
- [148: How do you handle flaky test reports in a large CI system?](#148-how-do-you-handle-flaky-test-reports-in-a-large-ci-system)
- [149: How do you diagnose a CI suite that takes too long?](#149-how-do-you-diagnose-a-ci-suite-that-takes-too-long)
- [150: A test passes on your laptop but fails in CI. What do you check?](#150-a-test-passes-on-your-laptop-but-fails-in-ci-what-do-you-check)

---

# Easy Questions (1-50)

## 1: What is Mocha?

Mocha is a test runner for Node.js and the browser. It finds your test files, runs the tests in order, and reports the results. It does not include an assertion library or a mocking library by default, so most projects pair it with Chai for assertions and Sinon for spies, stubs and fake timers.

## 2: What is Chai?

Chai is an assertion library. It gives you a way to say what a value should look like, for example `expect(total).to.equal(10)`. Chai has three styles: `expect`, `should` and `assert`. Chai 5 and later are ESM only, so a CommonJS project needs to load them with a dynamic import or stay on Chai 4.

## 3: How do Mocha and Chai work together?

Mocha runs the tests and decides which ones pass or fail. Chai checks the values inside each test. If a Chai assertion fails, it throws an error, and Mocha catches that error and marks the test as failed. Mocha does not care which assertion library you use, as long as the failing check throws.

## 4: How do you install Mocha and Chai?

You install them as dev dependencies:

```bash
npm install --save-dev mocha chai
```

Mocha is a command line tool, so you can run it with `npx mocha`. Chai is imported in your test files.

## 5: What does describe do in Mocha?

`describe` groups related tests into a named suite. The first argument is the suite title and the second is a function that holds the tests or nested suites. Mocha prints the titles as a tree in the report, so good titles make failures easy to read.

```js
describe("Cart", () => {
  it("starts empty", () => {
    // test body
  });
});
```

## 6: What does it do in Mocha?

`it` defines one test case. The first argument is the test title, and the second is the function that runs the test. If the function throws, or returns a promise that rejects, the test fails. If the function finishes without an error, the test passes.

## 7: How do you run Mocha tests from the command line?

You run `npx mocha` in the project folder. Without arguments, Mocha looks in the `./test` folder for `.js`, `.cjs` and `.mjs` files. You can also pass a file or a glob, for example `npx mocha test/cart.test.js` or `npx mocha "test/**/*.test.js"`.

## 8: Where does Mocha look for test files by default?

Mocha looks in the `./test` folder, and only in its top level by default. To include subfolders, set `recursive` to true in the config or use the `--recursive` flag. You can change the folder with the `spec` option.

## 9: What is the BDD interface?

BDD stands for behavior driven development. It is the default Mocha interface, and it uses `describe`, `it`, `before`, `after`, `beforeEach` and `afterEach`. Mocha also has a TDD interface with `suite` and `test`, which you turn on with `--ui tdd`.

## 10: What are the four Mocha hooks?

The hooks are `before`, `after`, `beforeEach` and `afterEach`. `before` runs once before all tests in its suite. `after` runs once after all tests in its suite. `beforeEach` runs before every test in its suite, and `afterEach` runs after every test. Hooks are the usual place to set up and clean up test data.

## 11: In what order do Mocha hooks run?

For a suite, `before` runs first, once. Then for each test, `beforeEach` runs, then the test, then `afterEach`. After the last test, `after` runs once. Hooks from outer suites run before hooks from inner suites, and `afterEach` hooks from inner suites run before outer ones.

## 12: How do you nest describe blocks?

You put a `describe` inside another `describe`. The inner suite inherits the hooks of the outer suite, which is a clean way to share setup code. Nesting also builds the titles in the report, so a test named `it('adds items')` inside `Cart` and `Checkout` shows as its full path.

## 13: How do you skip a test in Mocha?

Use `it.skip` or `describe.skip` to skip a test or suite. The skipped tests show up as pending in the report. Inside a test you can also call `this.skip()`, which marks the current test as skipped at runtime, for example when a required service is not available.

## 14: How do you run only one test or suite?

Use `it.only` or `describe.only`. Mocha then runs only the marked tests and skips the rest. This is handy while debugging. Do not commit `.only` to the repo. Use the `--forbid-only` flag in CI so Mocha fails the build if it finds one.

## 15: What is the default timeout for a Mocha test?

The default timeout is 2000 milliseconds. If a test or hook takes longer, Mocha fails it with a timeout error. You can change the limit with the `--timeout` flag, the `timeout` config option, or `this.timeout(ms)` inside a test function.

## 16: How do you write an async test with async and await?

Pass an async function to `it`. Mocha waits for the returned promise to settle. If the promise rejects, the test fails.

```js
import { expect } from "chai";
import { getUser } from "../src/users.js";

it("loads a user", async () => {
  const user = await getUser(1);
  expect(user.name).to.equal("Ada");
});
```

## 17: Why should an async test return the promise?

If you do not return or await the promise, Mocha finishes the test before the promise settles. A failing assertion inside the promise then becomes an unhandled rejection that Mocha may not attribute to the right test. Always `return` the promise, or use `async` with `await`.

## 18: What is the done callback in Mocha?

The test function can take a `done` argument. Mocha waits until you call `done()`. Call `done(err)` to fail the test. This style is for callback based code. For promises and async code, prefer returning the promise or using `async` functions, because mixing `done` with promises causes errors.

```js
it("reads a file", (done) => {
  fs.readFile("notes.txt", "utf8", (err, text) => {
    if (err) return done(err);
    expect(text).to.include("hello");
    done();
  });
});
```

## 19: Why do arrow functions break this.timeout in Mocha?

Mocha sets `this` to a context object inside regular functions, and that object has methods like `this.timeout`, `this.skip` and `this.retries`. An arrow function does not get its own `this`, so `this.timeout` is undefined inside it. Use `function () {}` when you need those methods.

## 20: What does the expect equal assertion check?

`.equal` uses strict equality, the same as `===`. This means `expect(1).to.equal('1')` fails. For objects and arrays, `.equal` checks whether both sides are the same object in memory, so two equal arrays do not pass.

## 21: What is the difference between equal and eql in Chai?

`.equal` checks strict equality with `===`. `.eql` does a deep comparison, so two separate arrays or objects with the same contents pass. Use `.eql` or `.deep.equal` when you compare objects or arrays.

```js
expect([1, 2]).to.eql([1, 2]); // passes
expect([1, 2]).to.equal([1, 2]); // fails
```

## 22: What is the difference between expect, should and assert in Chai?

All three are ways to write the same checks. `expect` is a function that takes a value and returns a chain, and it is the most common style. `should` adds a property to every object, so you write `value.should.equal(5)`, but it breaks on `null` and `undefined` and needs a call to `chai.should()` first. `assert` is a set of functions like `assert.equal(a, b)`, which reads like the older Node.js style.

## 23: How do you check that a value is true or truthy?

Use `.to.be.true` to check that a value is exactly `true`. Use `.to.be.ok` to check that a value is truthy. For `false`, use `.to.be.false`. Mixing these up is a common source of weak tests, so pick the one that matches what you mean.

## 24: How do you check that an array contains a value?

Use `.to.include(value)` on an array to check that it has the value. Use `.to.have.members([...])` to check that an array has exactly these values, in any order. Use `.to.have.ordered.members` when the order matters.

## 25: How do you check that an object has a property?

Use `.to.have.property('name')` to check that the property exists. You can also pass a value, as in `.to.have.property('name', 'Ada')`, to check that the property has that value. Use `.to.have.all.keys` when you want to check the complete list of keys.

## 26: How do you check that a function throws an error?

Wrap the call in a function and use `.to.throw`. Pass an error class or a message pattern to make the check stricter.

```js
expect(() => divide(1, 0)).to.throw(RangeError, "Cannot divide by zero");
```

The function must be wrapped, because Chai calls it to see whether it throws.

## 27: How do you check the type of a value in Chai?

Use `.to.be.a('string')`, `.to.be.an('array')` or `.to.be.an.instanceof(Date)`. The string form uses the `typeof` result or the internal type name, so `.to.be.an('array')` works for arrays while `typeof` alone would not.

## 28: What does the not chain do?

`.not` inverts the next assertion. `expect(3).to.not.equal(4)` passes, and `expect(3).to.not.equal(3)` fails. You can put `.not` in front of most Chai assertions, but reading long negative chains is hard, so keep them short.

## 29: What does deep do in Chai?

`.deep` changes the next assertion so it compares nested values by content instead of by reference. You see it in `.to.deep.equal`, `.to.deep.include` and `.to.have.deep.property`. Use it when you check nested objects or arrays that you did not build with the same references.

## 30: How do you check numbers that are close, like floating point results?

Use `.to.be.closeTo(expected, delta)`. This passes when the value is within `delta` of the expected number. It is the right tool for results such as `0.1 + 0.2`, which are not exactly `0.3` in JavaScript.

```js
expect(0.1 + 0.2).to.be.closeTo(0.3, 0.0001);
```

## 31: How do you check the length of an array or string?

Use `.to.have.lengthOf(3)`. It works on arrays, strings and any object with a `length` property. Chai also has `.to.have.length` as an alias.

## 32: How do you run only tests whose titles match a pattern?

Use the `--grep` flag with a string or a regular expression. For example, `npx mocha --grep "login"` runs only the tests with `login` in their full title. Use `--invert` with `--grep` to run every test that does not match.

## 33: What does the bail option do?

`--bail` stops the run after the first failing test. It is useful when a failure in one place makes the rest of the run noisy or slow. You can set it in the config file with `bail: true`.

## 34: What does the exit flag do?

By default Mocha waits for open handles, like database connections or servers, to close before it exits. If something stays open, the process hangs. The `--exit` flag makes Mocha exit as soon as the tests finish. It hides the leak, so it is better to close those handles in an `after` hook when you can.

## 35: What is a pending test?

A test with no function body is pending, for example `it('handles empty input')`. Mocha lists it in the report, but it does not run it and does not fail it. Pending tests are a quick way to write down test ideas you have not built yet.

## 36: Where can Mocha read its configuration from?

Mocha reads `.mocharc.js`, `.mocharc.cjs`, `.mocharc.mjs`, `.mocharc.yml`, `.mocharc.yaml`, `.mocharc.json`, or a `mocha` key in `package.json`. Command line flags override the config file. The file is read from the project root, the folder where you run Mocha.

## 37: What is a common .mocharc.yml file?

A simple config can look like this:

```yaml
spec: "test/**/*.test.js"
timeout: 3000
reporter: spec
recursive: true
```

Each key is the same as a command line flag, written in camel case, such as `spec` and `timeout`.

## 38: What does the spec setting do?

`spec` tells Mocha which files to load. It accepts a file path, a glob pattern or an array of them. If you set `spec` in the config and also pass files on the command line, Mocha uses the command line files, because those take priority over the config.

## 39: What is the default reporter in Mocha?

The default reporter is `spec`. It prints every suite and test as a nested list with a check mark or a cross mark, and it shows the duration of slow tests. Other built-in reporters include `dot`, `min`, `tap`, `json` and `progress`.

## 40: What does the dot reporter show?

The dot reporter prints one character per test, a dot for pass and a number for failure. It is short, which makes it good for large suites with a lot of output. You pick it with `--reporter dot`.

## 41: How do you write Mocha tests as ES modules?

Set `"type": "module"` in package.json, or use the `.mjs` extension. Then use `import` and `export` in your test files. Mocha loads ESM test files natively, so you do not need a transpiler for plain JavaScript.

```js
import { expect } from "chai";
import { add } from "../src/math.js";

describe("add", () => {
  it("adds two numbers", () => {
    expect(add(2, 3)).to.equal(5);
  });
});
```

## 42: Do you need to import describe and it in Mocha?

No. Mocha puts `describe`, `it`, the hooks and the other BDD functions in the global scope. You only import the assertion library and the code under test. Importing them from the `mocha` package is not how the BDD interface works.

## 43: What does the this keyword point to inside a describe callback?

Inside a `describe` callback, `this` points to the suite object. You can use it to set a timeout or retries for all tests in the suite with `this.timeout(5000)`. Use a regular function, not an arrow function, for this.

## 44: How do you compare two objects with deep equality?

Use `.to.deep.equal` or `.to.eql`. Both compare each key and value, recursively. The order of keys does not matter for the comparison.

```js
expect({ a: 1, b: { c: 2 } }).to.deep.equal({ b: { c: 2 }, a: 1 });
```

## 45: What is assert.strictEqual in Chai?

`assert.strictEqual(actual, expected)` checks that two values are the same with `===`. It is the assert style version of `.to.equal`. Chai's `assert` functions take the actual value first and the expected value second, which is the reverse of how `expect` reads.

## 46: Why do test titles matter?

Mocha prints the full path of a failing test, so a title like `it('works')` tells the reader nothing. A good title names the behavior and the condition, for example `it('returns 404 when the user does not exist')`. Clear titles also let you search for tests with `--grep`.

## 47: How do you organize test files in a project?

A common layout puts tests in a `test` folder, with one file per module, such as `test/users.test.js` for `src/users.js`. Group the suites by feature or by module. Keep helper code in its own file, such as `test/helpers/`, so Mocha does not treat it as a test file when it matches your `spec` pattern.

## 48: What is the purpose of beforeEach?

`beforeEach` runs before every test in its suite, so each test starts with a fresh setup. This keeps tests independent, because one test does not change the data the next test uses. Pair it with `afterEach` when the setup needs cleaning up.

## 49: What is Sinon used for alongside Mocha?

Sinon gives you spies, stubs, mocks and fake timers. A spy records calls to a function, a stub replaces a function with a fake one, and fake timers control the clock. You use Sinon when a test needs to check that a function was called or to stop real network or time calls from running.

## 50: What is a test fixture?

A fixture is the fixed data or setup a test needs, such as a sample user object, a seeded database or a temporary file. Fixtures make tests repeatable. You usually build them in `beforeEach` or as plain JavaScript objects at the top of the test file.

# Moderate Questions (51-100)

## 51: How do you set a timeout for one test?

Use a regular function and call `this.timeout(ms)` inside it. Arrow functions do not have Mocha's context, so this only works with `function`.

```js
it("calls the slow API", async function () {
  this.timeout(10000);
  await callSlowApi();
});
```

Pass `0` to turn the timeout off for that test. Only do this when you have a good reason, because a hung test then never finishes.

## 52: How do you set a timeout for a hook?

Call `this.timeout` inside the hook function, the same way you do for a test. This is common for `before` hooks that start a database container or a server, since those can take longer than the default 2000 milliseconds.

```js
before(async function () {
  this.timeout(30000);
  await startTestServer();
});
```

## 53: What does this.slow do?

`this.slow(ms)` sets the threshold after which Mocha marks a test as slow. The spec reporter shows slow tests in yellow with their duration. It does not fail the test. The default threshold is 75 milliseconds.

## 54: How do you retry a flaky test in Mocha?

Call `this.retries(n)` inside the suite or test function, or pass `--retries n` on the command line. Mocha runs the test again up to `n` times after a failure and passes it if a retry succeeds.

```js
describe("payments", function () {
  this.retries(2);

  it("charges the card", async () => {
    // a test that depends on a flaky remote service
  });
});
```

## 55: Do retries apply to hooks as well as tests?

No. Retries apply to test cases only. If a `beforeEach` hook fails, Mocha does not retry it, and the rest of the suite is skipped. Retries hide real bugs when used too often, so fix the cause of the flakiness when you can.

## 56: Why are retries a poor fix for flaky tests?

A retry hides the signal that something is unstable. A test that passes on the third try may be waiting on a timer, a shared resource or a race condition. Use retries as a short term measure, add a title or comment that explains the flakiness, and track the test until the root cause is fixed.

## 57: What does watch mode do in Mocha?

The `--watch` flag keeps Mocha running and reruns the tests when a watched file changes. Pass the files or glob to watch, for example `npx mocha --watch "test/**/*.js" "src/**/*.js"`. Watch mode is useful while you write code, but it is not a replacement for a full run in CI.

## 58: How do you control which files watch mode monitors?

By default, watch mode watches the files that Mocha loads as tests and their imports. The `--watch-files` option adds more glob patterns to watch, and `--watch-ignore` removes paths from the watch list. Use them when your tests load code from folders Mocha does not watch by default.

## 59: What is a root hook plugin?

A root hook plugin lets you add global `before`, `after`, `beforeEach` and `afterEach` hooks that apply to every test file. You export a `mochaHooks` object from a module. Each key is a hook name, and the value is a function or an array of functions.

```js
// test/root-hooks.js
import { startDb, stopDb } from "./helpers/db.js";

export const mochaHooks = {
  async beforeAll() {
    await startDb();
  },
  async afterAll() {
    await stopDb();
  },
};
```

## 60: How do you load a root hook plugin?

Load it with the `--import` flag for ESM, such as `npx mocha --import ./test/root-hooks.js`. For CommonJS files, use `--require`. You can also set the same module in the `import` or `require` key of the config file.

## 61: What does parallel mode do?

Parallel mode runs test files in separate worker processes at the same time. Turn it on with `--parallel`, and set the number of workers with `--jobs`, for example `npx mocha --parallel --jobs 4`. It helps large suites that spend most of their time waiting on I/O.

## 62: What should you watch out for with parallel mode?

Each file runs in its own worker, so tests in different files cannot share in-memory state. Root hooks run in each worker, which can mean a database starts several times. Tests that use the same database rows or ports can collide. Give each worker its own resources, or keep those tests in one file.

## 63: Which reporters come built into Mocha?

Mocha ships with reporters such as `spec`, `dot`, `min`, `progress`, `tap`, `json`, `landing`, `nyan`, `list` and `xunit`. Pick one with `--reporter`. Some reporters accept options through `--reporter-option`. For example, `xunit` can write its output to a file with `output=`.

## 64: How do you produce JUnit XML reports for a CI system?

Install a third party reporter such as `mocha-junit-reporter`, then run `npx mocha --reporter mocha-junit-reporter`. Most CI systems read JUnit XML, so the failures show up in the build page. The built-in `xunit` reporter also writes XML, but JUnit reporters are more common in modern CI tools.

## 65: Can you use more than one reporter at once?

Mocha accepts only one reporter in a run. To write the console output and an XML file at the same time, use a multi reporter package such as `mocha-multi-reporters`. Configure it with a `reporterOptions` setting that lists each reporter and its output file.

## 66: Can you use top level await in a Mocha test file?

Yes, in an ES module. Mocha loads ESM test files with `import`, so you can call `await` at the top level, for example to load a fixture before the suites run. Keep top level awaits small, because a failure there stops the whole file before Mocha reports its tests.

## 67: What does chai.use do?

`chai.use` adds a plugin to Chai. It takes a plugin function, which adds new assertions or chain words. You call it once in a setup file or at the top of the test file. Plugins such as `chai-as-promised` add methods like `.rejectedWith`.

## 68: How do you set up chai-as-promised?

Import Chai and the plugin, then call `chai.use(chaiAsPromised)` once. After that you can use `.eventually` and `.rejected` assertions on promises, and you must `await` or `return` the assertion.

```js
import chai, { expect } from "chai";
import chaiAsPromised from "chai-as-promised";

chai.use(chaiAsPromised);

it("rejects bad input", async () => {
  await expect(parseAge("abc")).to.be.rejectedWith(TypeError);
});
```

## 69: What does eventually do in chai-as-promised?

`.eventually` changes the next assertion so it runs against the value a promise resolves to. For example, `await expect(getCount()).to.eventually.equal(5)` waits for the promise, then checks the value. Without `await` or `return`, the test passes before the check runs.

## 70: What happens if you forget await with chai-as-promised?

The assertion runs later, after Mocha has already marked the test as passed. A failure may then show up in another test or be lost. Always `await` or `return` a chai-as-promised assertion. Many linters have a rule for this, and it is a common bug in code reviews.

## 71: How do you enable should syntax in an ES module?

Import Chai and call `chai.should()` once, usually in a setup file. After that, every object gets a `should` getter. This does not work well with `null` or `undefined`, because those values have no prototype, so use `expect` for code that may return them.

```js
import chai from "chai";
chai.should();

(5).should.equal(5);
```

## 72: What are the chain words in Chai?

Chai has many words that do nothing except make the sentence read well, such as `to`, `be`, `been`, `is`, `that`, `which`, `and`, `has`, `have` and `with`. Writing `expect(user).to.be.an('object').that.has.property('id')` is the same as checking each part on its own.

## 73: How do you check a value against a regular expression?

Use `.to.match(/pattern/)`. It checks that a string matches the regular expression. Use `.to.not.match` for the opposite. For custom checks, `.to.satisfy(fn)` takes a function that returns true or false.

## 74: How do you check that one array has the same items as another in any order?

Use `.to.have.members`. It checks that both arrays have the same items with the same counts, but not in the same order. Use `.to.include.members` when the actual array may have extra items. Use `.to.have.ordered.members` when the order matters.

## 75: How do you check that a spy was called?

Create a spy with `sinon.spy()` or wrap an existing function with `sinon.spy(obj, 'method')`. Then check `spy.calledOnce`, `spy.callCount`, or `spy.calledWith(...)`. Use `sinon.assert.calledOnceWith` if you want Sinon to throw a clear error instead of returning a boolean.

```js
import sinon from "sinon";
import { expect } from "chai";

const onSave = sinon.spy();
save("id-1", onSave);

expect(onSave.calledOnce).to.be.true;
expect(onSave.calledWith("id-1")).to.be.true;
```

## 76: How do you make a stub return a value or throw an error?

Use `.returns(value)` for a plain value, `.resolves(value)` for a promise that resolves, `.rejects(error)` for a promise that rejects, and `.callsFake(fn)` for custom logic.

```js
const stub = sinon.stub(api, "fetchUser");
stub.resolves({ id: 1, name: "Ada" });
stub.rejects(new Error("service down"));
stub.callsFake(async (id) => ({ id }));
```

Each call on the same stub replaces the earlier setup, so set the last behavior you need.

## 77: How do you stub a method on an object?

Pass the object and the method name to `sinon.stub`, for example `sinon.stub(api, 'fetchUser')`. Sinon replaces the method with the stub. Call `stub.restore()` afterward, or use a sandbox so that the restore happens in one place.

## 78: What is a Sinon sandbox?

A sandbox groups all the spies, stubs and fake timers you create, so you can restore them together. You create one in `beforeEach` and restore it in `afterEach`. This stops one test's stubs from leaking into the next test.

```js
let sandbox;

beforeEach(() => {
  sandbox = sinon.createSandbox();
});

afterEach(() => {
  sandbox.restore();
});

it("uses the stub", () => {
  const stub = sandbox.stub(api, "fetchUser").resolves({ id: 1 });
  // test code
});
```

## 79: How do you use fake timers with Sinon?

Call `sinon.useFakeTimers()` to replace the global timer functions with a controlled clock. Then call `clock.tick(ms)` to move time forward. Callbacks scheduled with `setTimeout` or `setInterval` run during the tick. Call `clock.restore()` after the test.

```js
let clock;

beforeEach(() => {
  clock = sinon.useFakeTimers();
});

afterEach(() => {
  clock.restore();
});

it("fires after one second", () => {
  const callback = sinon.spy();
  setTimeout(callback, 1000);
  clock.tick(1000);
  expect(callback.calledOnce).to.be.true;
});
```

## 80: How do you test async code that uses timers with fake timers?

Use `await clock.tickAsync(ms)`. It runs timers and lets pending promises resolve between each timer, so code that waits on a promise and then sets a new timer still works. A plain `tick` does not wait for promises, so the code after an `await` may not run in time.

## 81: What is the difference between a spy, a stub and a fake in Sinon?

A spy records calls and does not change behavior. A stub replaces a function and lets you set what it returns or throws. A fake is a function that acts as a stand in with behavior you choose, and `sinon.fake` creates one without attaching it to an object. Use spies to check calls, stubs to control results, and fakes when you need a function to pass around.

## 82: What is a Sinon mock?

A mock sets up expectations on an object, such as which methods should be called and how many times. You call `sinon.mock(obj)`, add `expects('method')`, run the code, then call `mock.verify()`. Mocks are older and stricter than stubs. Many teams use spies and stubs with explicit assertions instead, because the test reads more clearly.

## 83: How do you test an Express route with Supertest?

Import the Express app and pass it to `request`. Chain the HTTP method and the path, then the expected status. Supertest starts the server on a free port for the request, so you do not need to call `listen` yourself.

```js
import request from "supertest";
import { expect } from "chai";
import { app } from "../src/app.js";

it("GET /health returns ok", async () => {
  const res = await request(app).get("/health").expect(200);
  expect(res.body).to.deep.equal({ status: "ok" });
});
```

## 84: Why should you export the Express app separately from calling listen?

If the file that builds the app also calls `app.listen`, importing it in a test starts a server that may clash with others. Put the route setup in `src/app.js` and export `app`. Put `listen` in `src/server.js`, which imports the app and starts it. Supertest then works with the app without opening a fixed port.

## 85: How do you send a JSON body and check a 201 status with Supertest?

Use `.post(path).send(object)`. Supertest sets the JSON content type for you when you pass an object. Chain `.expect(201)` to check the status.

```js
const res = await request(app).post("/users").send({ name: "Ada" }).expect(201);

expect(res.body.id).to.be.a("number");
```

## 86: How do you test a route that needs an auth token?

Create the token in the test, usually with the same helper the app uses, then pass it in the `Authorization` header with `.set`. Test one protected route without a token and one with a token, so you know the guard works in both cases.

```js
const token = makeTestToken({ userId: 1 });

await request(app)
  .get("/me")
  .set("Authorization", `Bearer ${token}`)
  .expect(200);
```

## 87: How do you keep cookies between requests in Supertest?

Use `request.agent(app)`. The agent stores cookies from responses and sends them with later requests, so you can log in once and call protected routes after it.

```js
const agent = request.agent(app);

await agent
  .post("/login")
  .send({ email: "a@example.com", password: "secret" })
  .expect(200);
await agent.get("/dashboard").expect(200);
```

## 88: How do you measure code coverage with c8 and Mocha?

Install `c8` and put it in front of the Mocha command: `npx c8 mocha`. c8 uses the coverage data that V8 collects while the code runs, so you do not have to change the source files. Add `--reporter text` for a table in the terminal, or `--reporter lcov` for an HTML report.

## 89: How do you measure code coverage with nyc and Mocha?

Install `nyc` and run `npx nyc mocha`. nyc instruments your source code with Istanbul before the tests run, then writes a report. Settings go in a `.nycrc.json` file. nyc works well with CommonJS, but many teams have moved to c8 for newer ESM code.

## 90: What is the difference between c8 and nyc?

c8 reads V8's built in coverage, so it does not change the code and it works well with ESM. nyc rewrites the source with Istanbul instrumentation, which can change line mapping and is slower. Both produce the same kind of report. Choose c8 for new Node.js projects unless a tool in your stack needs nyc.

## 91: How do you fail a build when coverage is too low?

With c8, pass `--check-coverage` and a threshold, for example `npx c8 --check-coverage --lines 80 mocha`. The command exits with a non zero code when line coverage is below 80 percent, so CI marks the build as failed. Use the same idea with nyc through its `check-coverage` settings.

## 92: How do you handle a real database in Mocha tests?

Connect in a `before` or root hook, and clean up in `after`. In `beforeEach`, reset the data the tests need, either by truncating tables or by starting a transaction and rolling it back after each test. Keep the database schema the same as production, so the tests catch real query problems.

## 93: How do you change environment variables in a test and restore them?

Save the old value before the test, set the new one in `beforeEach`, and restore it in `afterEach`. Note that assigning `undefined` to `process.env` sets the string `'undefined'`, so delete the key instead when the original was not set.

```js
const original = process.env.API_URL;

beforeEach(() => {
  process.env.API_URL = "http://localhost:9999";
});

afterEach(() => {
  if (original === undefined) {
    delete process.env.API_URL;
  } else {
    process.env.API_URL = original;
  }
});
```

## 94: Why does module state carry over between tests in ESM?

ESM caches each module after the first import, so a counter or cache stored at the top of a module stays the same in every test that imports it. Reset that state with an exported reset function, or make the state live in an object you create per test. Changing the import URL with a query string also loads a fresh copy, but it is hard to read, so use it sparingly.

## 95: How do you test that an async function throws an error?

Use `await` with `try` and `catch`, store the error, then check it. If you use `expect` only inside the catch block, the test passes when no error is thrown. Fail the test in that case, or use chai-as-promised for a shorter form.

```js
it("throws for a missing id", async () => {
  let error;
  try {
    await getUser(null);
  } catch (err) {
    error = err;
  }
  expect(error).to.be.instanceOf(TypeError);
});
```

## 96: How do you wait for an event in a test?

Use `once` from `node:events`. It returns a promise that resolves with the event arguments the first time the event fires. Await it in the test, after the code that emits the event starts.

```js
import { once } from "node:events";

it("emits ready", async () => {
  const server = createServer();
  const [port] = await once(server, "ready");
  expect(port).to.be.a("number");
});
```

## 97: How do you generate many tests from one table of data?

Loop over the data and call `it` inside the loop. Each case gets its own test title, so a failure tells you which input broke.

```js
const cases = [
  [1, 2, 3],
  [2, 2, 4],
  [-1, 1, 0],
];

for (const [a, b, sum] of cases) {
  it(`adds ${a} and ${b} to get ${sum}`, () => {
    expect(add(a, b)).to.equal(sum);
  });
}
```

## 98: Should you test private functions directly?

Usually no. Test the public behavior of a module, which is what callers depend on. If a private function has complex logic that is hard to reach through the public API, consider moving it to its own module and exporting it. Exporting only for tests is a sign the code needs a better split.

## 99: How do you run Mocha tests written in TypeScript?

Use a loader such as `tsx`. Install it, then run `npx mocha --import tsx "test/**/*.test.ts"`. The loader compiles the TypeScript on the fly, so the tests run without a separate build step. Mocha itself does not compile TypeScript.

## 100: How does Mocha signal results to CI?

Mocha exits with code 0 when every test passes and with a non zero code when any test fails. Most CI systems stop the build on a non zero code. Combine this with a JUnit reporter if you want the test results shown in the CI interface, and with `--forbid-only` so that a stray `.only` fails the build.

# Advanced Questions (101-150)

## 101: How does Mocha run tests internally?

Mocha first loads every test file. Each `describe` creates a Suite object, and each `it` creates a Test object, all attached to a root suite. After loading, a Runner walks the tree in order, runs the hooks and tests, and emits events such as `test end`, `fail` and `end`. Reporters only listen to those events, so a reporter can be swapped without touching the runner.

## 102: What are the Mocha interfaces, and can you write your own?

An interface is the set of words used to build suites, such as BDD (`describe`, `it`) or TDD (`suite`, `test`). Mocha has built in interfaces named `bdd`, `tdd`, `qunit`, `exports` and `require`. You can write a custom interface as a function that receives the root suite and the Mocha instance, then defines the functions it wants on the global object. Custom interfaces are rare in real projects, so check whether a reporter or a helper library already gives you the syntax you need first.

## 103: How do you run Mocha from code instead of the command line?

Create a `Mocha` instance, add the files, load them, and run. This is useful for custom test runners or tools that need to pick tests at runtime.

```js
import Mocha from "mocha";

const mocha = new Mocha({ reporter: "spec", timeout: 3000 });
mocha.addFile("./test/cart.test.js");
await mocha.loadFilesAsync();

const failures = await new Promise((resolve) => mocha.run(resolve));
process.exitCode = failures ? 1 : 0;
```

The `run` callback receives the number of failures, so you can set the exit code yourself.

## 104: Why use loadFilesAsync instead of loadFiles?

`loadFilesAsync` waits for each file to load, including top level `await` in ES modules. Plain `loadFiles` is synchronous and cannot load ESM files that use top level await. Use `loadFilesAsync` with ESM projects.

## 105: How do you listen for test results in your own reporter?

The Runner is an event emitter. You can subscribe to events such as `pass`, `fail`, `test end` and `end` and read the test object. Use the constants on `Mocha.Runner.constants`, such as `EVENT_TEST_FAIL`, to avoid typos in the event names. A custom reporter is a class that receives the runner and attaches these listeners.

## 106: How does Mocha handle uncaught exceptions and unhandled promise rejections?

Mocha installs handlers for `uncaughtException` and `unhandledRejection` while tests run. When one fires, Mocha fails the test that was running, or the current hook. This gives a clear result, but it can blame the wrong test when a timer from an earlier test fires later. Fix the source of the stray error, rather than relying on the blame being right.

## 107: What does the allow-uncaught option do?

`--allow-uncaught` tells Mocha to stop installing its uncaught exception handler, so errors surface to the process. Use it when you need the default Node.js crash behavior, for example to debug a crash that Mocha hides. Most projects should keep the default.

## 108: What happens when a before hook fails?

Mocha marks the hook as failed and skips the remaining tests in that suite. The `after` hooks still run, which is what you want for cleanup. Tests in other suites still run. For a `beforeEach` failure, the rest of the suite is skipped in the same way.

## 109: Why do tests that finish late cause confusing failures?

If a test returns before a promise or callback finishes, an assertion that fails later throws after Mocha has moved on. The error may show up under a different test, or as an uncaught error during a hook. Always return or await the async work, and make timers finish before the test ends, for example by cancelling them in `afterEach`.

## 110: How do shared mutable objects across tests cause order dependence?

If one test changes an object defined in the outer scope, later tests see the change. Mocha runs tests in file and definition order, so the bug appears only in some orders, such as after a `.only` change. Build fresh data in `beforeEach`, and keep module level state small. To find these bugs, shuffle the test order with a plugin, or run each file on its own.

## 111: How does file load order affect a Mocha run?

Mocha loads files in the order the glob returns them, and it runs the suites in the order they were defined. Code at the top level of a test file runs at load time, before any test runs. If one file sets global state at load time, every file loaded later sees that state. Keep load time code free of side effects, and move setup into hooks.

## 112: How do you test a CommonJS and an ESM package in the same suite?

Run separate test commands for each module format, or use a single ESM test file that imports the CommonJS module with `import pkg from './file.cjs'`. ESM can import CommonJS, but CommonJS cannot `require` an ESM module that uses top level await. Check the package `exports` map, because a test that imports the wrong entry point can pass while the published package breaks.

## 113: How do you mock an ES module import without a test library?

ESM imports are live bindings, and you cannot reassign them from a test. Three options exist. You can use dependency injection, where the function takes its dependencies as arguments with sensible defaults. You can use Node.js loader hooks with `module.register` to swap a module for a fake. Or you can use a third party package such as `esmock`, which builds a fresh module graph with replacements. Injection is the simplest and fastest of the three.

## 114: Why does sinon.stub on an imported function sometimes not work?

A stub replaces a property on an object. Named ESM imports are not object properties, so stubbing the export name does nothing. Import the module as a namespace or call through an object, and stub that property. If the code under test calls the function directly through an import, refactor it to receive the dependency as an argument.

## 115: What does sinon.replace do?

`sinon.replace(object, 'method', replacement)` swaps a property with a value you pass, instead of a stub. It throws if the property does not exist, which protects you from typos. Use it when you want to put in a specific function, such as a fake class, and keep the check that the property exists.

## 116: What does the toFake option do in Sinon fake timers?

By default Sinon fakes several timer functions, including `setTimeout`, `setInterval`, `Date` and `performance`. The `toFake` option lets you choose the list. For example, `sinon.useFakeTimers({ toFake: ['setTimeout', 'Date'] })` leaves `setImmediate` and `process.nextTick` alone. Faking `nextTick` or `queueMicrotask` can stop promises from resolving, so leave them out unless you need them.

## 117: How do you set a fixed date in a test with Sinon?

Pass the `now` option to `useFakeTimers`. This sets the clock to a specific moment, and `new Date()` returns that time while the clock is in use.

```js
const clock = sinon.useFakeTimers({ now: new Date("2026-01-15T10:00:00Z") });
expect(new Date().toISOString()).to.equal("2026-01-15T10:00:00.000Z");
clock.restore();
```

## 118: What is shouldAdvanceTime in Sinon?

With `shouldAdvanceTime: true`, the fake clock moves forward on its own in real time, using a small step, for example every 20 milliseconds. This is useful when code waits on a timer and you want the test to continue without calling `tick`. It is less exact than manual ticks, so do not use it when you need precise timing checks.

## 119: What are the pitfalls with fake timers and promises?

Promise callbacks are microtasks, which a plain `tick` does not run in order with timers. Code that awaits a value and then sets a timer may stall, because the timer is set after the tick. Use `tickAsync` in this case. Also restore the clock in `afterEach`, or a failing test can leave every later test with fake time.

## 120: How do you structure a Sinon sandbox across a large suite?

Create a root hook that sets `sandbox` in a shared module, or a helper that returns a new sandbox each time. Restore it in `afterEach` every time, even when a test fails. Passing the sandbox to helper functions keeps all the fakes in one place, which makes leaks easy to find.

## 121: How do you write a custom Chai assertion?

Use `chai.Assertion.addMethod` for a method and `addProperty` for a chain word. Inside the function, get the target value with `chai.util.flag(this, 'object')` and call `this.assert` with a positive message and a negated message. Messages can use `#{this}` to show the value in the error.

```js
import chai from "chai";

chai.Assertion.addMethod("even", function () {
  const value = chai.util.flag(this, "object");
  this.assert(
    value % 2 === 0,
    "expected #{this} to be even",
    "expected #{this} to not be even",
  );
});
```

## 122: What are flags in Chai and why do they matter?

Flags are the internal state of an assertion chain, such as `negate`, `deep`, `object` and `message`. Each chain word sets a flag, and assertion methods read them. Custom plugins use `chai.util.flag` to read and set these values. Mixing up the flags is the usual cause of plugin bugs, for example reading `object` after a chain has replaced it.

## 123: How does Chai's deep equality handle Maps, Sets, Dates and cycles?

Chai's `deep-eql` checks the type first, then the content. Maps and Sets compare their entries, Dates compare their time values, and objects with circular references are handled without infinite loops. Values of different types, such as a Date and a string, are never equal. Use `.to.deep.equal` for these checks, and remember that class instances are compared by their own enumerable properties.

## 124: Why can two objects that look different pass a deep equal check?

Keys with `undefined` values count as present or absent depending on the check, and class prototypes are not compared by default. A test that expects `{ a: undefined }` may behave differently from one that expects `{}`. Use `.to.have.all.keys` or `.to.have.own.property` when the difference matters.

## 125: How do you make Chai show a full diff for big objects?

Chai truncates long values in error messages to keep the output short. You can change this with `chai.config.truncateThreshold`, where `0` removes the limit. The `showDiff` flag controls whether Chai shows a diff for `equal` and `eql` failures. Set these in a setup file, not in each test.

```js
import chai from "chai";
chai.config.truncateThreshold = 0;
```

## 126: What does chai.config.includeStack do?

When `includeStack` is true, Chai adds the stack trace to assertion errors. This is noisy, so it is off by default. Turn it on when you debug an assertion that fails inside helper code, and you need to know which helper called it.

## 127: When should you use a stub, a fake or the real dependency in a test?

Use the real dependency for pure functions and fast local resources such as an in memory store. Use a fake, such as an in memory repository that follows the same interface, when the logic depends on stored state. Use a stub when you only need to control one answer or check one call. Heavy stubbing makes tests tied to the implementation, so a refactor breaks many tests even when behavior stays the same.

## 128: How do you test an Express error handler with Supertest?

Add a route that throws, or pass an error from a handler with `next(err)`, then check the status and the body of the response. Make the error handler produce a consistent JSON shape, and test that shape.

```js
it("returns a 500 JSON body when a handler throws", async () => {
  const res = await request(app).get("/boom").expect(500);
  expect(res.body).to.deep.equal({ error: "Internal Server Error" });
});
```

The test route must be registered in a test only app, not in the production one.

## 129: How do you upload a file in a Supertest request?

Use `.attach(field, path)`. Supertest sends the file as multipart form data. Pass the file name and a buffer if you do not want to create a file on disk.

```js
await request(app)
  .post("/avatar")
  .attach("file", Buffer.from("fake image bytes"), "avatar.png")
  .expect(200);
```

## 130: How do you avoid leaked handles when testing an HTTP server with Supertest?

Pass the app to `request`, which starts and stops its own server for each call. If you pass an `http.Server` that you started yourself, close it in `after`. Otherwise Mocha waits for the open socket and the run never exits. Use `--exit` only as a last resort.

## 131: How do you test a WebSocket server in Mocha?

Start the server on port 0, so the operating system picks a free port, then read the port from `server.address()`. Connect a client, wait for the open event with `once`, send a message, and await the reply. Close the client and the server in `afterEach`. Keep each step under a timeout, so a broken handshake fails fast.

## 132: What goes wrong with c8 coverage and TypeScript?

Coverage is measured on the compiled JavaScript, so the report can point at lines that do not match your source. Source maps fix this when c8 can find them. Make sure the `.js.map` files are written, and point the reporter at the source folder. Exclude generated files and tests from the report with `--exclude`, so the numbers reflect the code you own.

## 133: Why do child processes show no coverage?

c8 and nyc rely on environment variables that tell Node.js to write coverage data. c8 sets `NODE_V8_COVERAGE`, and Node.js passes that variable to child processes it starts. If a child process resets the environment, its coverage is lost. Keep the environment when you spawn the process, and check that the coverage folder has files from the child.

## 134: How do you find out why a test is flaky?

Run the suite many times in a loop, then compare the failures. Look for timeouts that happen only under load, tests that share a port or a database row, and tests that use real time or random data. Turning on `--bail` helps you see the first failure in a long run. Log the seed or the input for random data, so the same failure can be reproduced.

## 135: How do you test code that depends on the current date?

Use Sinon's fake clock with a fixed `now`, so the code sees the same time on every run. Set the time zone as well, for example in the npm test script with `TZ=UTC`, because date formatting depends on the machine. Without both steps, a test can pass on your laptop and fail in CI on a different day or time zone.

## 136: How do you test code that uses Promise.all and concurrency?

Write the fake async functions so you control when each one resolves. Use deferred promises: create a promise and store its `resolve` function, then resolve them in the order you want. This shows whether the code handles a slow request that finishes after a fast one, without depending on real timing.

```js
function deferred() {
  let resolve;
  const promise = new Promise((r) => {
    resolve = r;
  });
  return { promise, resolve };
}
```

## 137: How do you speed up a large Mocha suite?

Measure first, with the spec reporter and its timings, and find the slow hooks. Start shared resources once in a root hook plugin, not in every file. Replace real network and disk calls with fakes where the test is about logic. Use `--parallel` when files are independent, and keep the database setup per worker. Avoid long `sleep` calls in tests.

## 138: How does Mocha differ from Jest?

Jest bundles the test runner, assertions, mocking, snapshots and coverage in one package, and it runs each test file in its own sandbox. Mocha is smaller and needs you to pick the other parts. Jest's `jest.mock` hoists module mocks automatically for CommonJS code, while ESM mocking in Jest needs extra steps. Choose Mocha when you want full control over the stack and already use Sinon and Chai.

## 139: How does Mocha compare with Vitest?

Vitest uses Vite to transform code, so it runs TypeScript and JSX without extra setup, and its API is close to Jest. It has built in mocking with `vi.mock`, fake timers with `vi.useFakeTimers`, and a watch mode that runs by default in a terminal. Mocha works with any Node.js code and any assertion library, but it needs more setup for TypeScript and mocking. Vitest is a better default for a new frontend or Vite based project.

## 140: How does node:test compare with Mocha?

`node:test` is built into Node.js, so it adds no dependencies. It has `describe`, `it`, hooks, `mock.method`, `mock.fn` and `mock.timers`, and you run it with `node --test`. Each test file runs in its own process. It has fewer reporters and plugins than Mocha, and fewer ways to customize the runner, so teams with large existing Mocha suites often keep Mocha. For a small library or a new service, `node:test` can remove two or three dev dependencies.

## 141: When is Mocha still a good choice in 2026?

Mocha fits when a project already uses it and the team knows it, when you need a mix of Chai, Sinon and custom reporters, or when you run tests in Node.js only and want control over every part. It has been stable for many years and works with most editors and CI systems. Its main cost is assembling the stack yourself, so the choice is about how much setup your team is willing to own.

## 142: How do you move a Mocha suite to node:test or Vitest?

Move one folder or one feature at a time, so both runners can run in the same repo for a while. Rename the imports, change `assert` calls to `node:assert` or `expect` calls, and replace Sinon stubs with `mock.method` or `vi.spyOn`. Keep the original test titles, so the history of failures still makes sense. Run both suites in CI until the old one is empty, then remove it.

## 143: How do you type check Mocha tests with TypeScript?

Install `@types/mocha` and the Chai types that match your Chai version, then add them to the `types` list in `tsconfig.json`. Run `tsc --noEmit` in CI so type errors in tests fail the build. Keep the test folder in its own tsconfig if it needs different settings from the source code.

## 144: How do you test a CLI tool written in Node.js?

Run the CLI in a child process with `execFile` or `spawn`, pass the arguments, and capture stdout, stderr and the exit code. Assert on each value. This tests the real entry point, including the shebang line and the argument parsing, which an imported function test would skip.

```js
import { execFile } from "node:child_process";
import { promisify } from "node:util";

const run = promisify(execFile);

it("prints the version", async () => {
  const { stdout } = await run("node", ["./bin/cli.js", "--version"]);
  expect(stdout.trim()).to.match(/^\d+\.\d+\.\d+$/);
});
```

## 145: How do you mock HTTP calls made by the code under test?

Use a request mocking tool such as `msw` with its Node.js server, or intercept requests at the HTTP client level, for example with a stubbed fetch wrapper. Mocking at the network layer tests more real code, such as headers and parsing, than stubbing the function that makes the call. Fail the test when an unexpected request is made, so no real network traffic leaks into the suite.

## 146: What is a test factory and why use one?

A factory is a function that builds test data with defaults and lets each test override a few fields. For example, `makeUser({ role: 'admin' })` returns a full user object with one changed field. Factories keep test data short, and they make the test show only the fields that matter for the case being tested.

## 147: How do you keep test helpers from becoming a second codebase?

Keep helpers small and specific, and give them a single job, such as creating a user or starting a server. Avoid helpers that take many flags and branch on each one, because those are hard to read. Put helpers in one folder, test them lightly, and remove any helper that only one test uses.

## 148: How do you handle flaky test reports in a large CI system?

Record the result of each test over time, then flag tests that fail and pass on the same commit. Quarantine those tests in a separate job that does not block merges, and give each one an owner and a deadline to fix it. Retries can keep the main build green, but the flaky list still needs review, or the problems pile up.

## 149: How do you diagnose a CI suite that takes too long?

Start with the reporter timing output and the Mocha JSON reporter, then sort the tests by duration. Check whether the slow time is in hooks, setup code or the test body. Look for real network calls, real timers and large fixtures that load for every test. Then decide whether to fix the test, move it to a separate job or run more workers.

## 150: A test passes on your laptop but fails in CI. What do you check?

Check the things that differ between the two environments. These include the time zone, the locale, the Node.js version, environment variables, the file system case sensitivity, the port numbers, the order in which files load, and whether the CI machine has the same database version. Print these values in a debug step, reproduce the CI setup locally with the same Node.js version and a clean install, and check for shared state between tests.
