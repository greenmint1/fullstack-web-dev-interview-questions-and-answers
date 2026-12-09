# Testing Strategy (Unit, Integration, E2E, Contract) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The topic covers the test pyramid and testing trophy, what to test at each level, test doubles, flaky tests, test data, CI, coverage, contract tests and testing in production. Code examples use JavaScript and Node.js with tools such as Vitest, Jest, Supertest, Playwright, MSW and Pact, and the answers describe common practice as of late 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is software testing for?](#1-what-is-software-testing-for)
- [2: What is a unit test?](#2-what-is-a-unit-test)
- [3: What is an integration test?](#3-what-is-an-integration-test)
- [4: What is an end-to-end (E2E) test?](#4-what-is-an-end-to-end-e2e-test)
- [5: What is a contract test?](#5-what-is-a-contract-test)
- [6: What is the test pyramid?](#6-what-is-the-test-pyramid)
- [7: What is the testing trophy?](#7-what-is-the-testing-trophy)
- [8: What is the difference between the test pyramid and the testing trophy?](#8-what-is-the-difference-between-the-test-pyramid-and-the-testing-trophy)
- [9: What does the Arrange, Act, Assert pattern mean?](#9-what-does-the-arrange-act-assert-pattern-mean)
- [10: What is a test double?](#10-what-is-a-test-double)
- [11: What is a stub?](#11-what-is-a-stub)
- [12: What is a mock?](#12-what-is-a-mock)
- [13: What is a spy?](#13-what-is-a-spy)
- [14: What is a fake?](#14-what-is-a-fake)
- [15: What is the difference between mocks and fakes?](#15-what-is-the-difference-between-mocks-and-fakes)
- [16: When should you avoid mocking?](#16-when-should-you-avoid-mocking)
- [17: What is test isolation?](#17-what-is-test-isolation)
- [18: What is a flaky test?](#18-what-is-a-flaky-test)
- [19: What is code coverage?](#19-what-is-code-coverage)
- [20: What is branch coverage?](#20-what-is-branch-coverage)
- [21: What is Test-Driven Development (TDD)?](#21-what-is-test-driven-development-tdd)
- [22: What is Behavior-Driven Development (BDD)?](#22-what-is-behavior-driven-development-bdd)
- [23: What is a regression test?](#23-what-is-a-regression-test)
- [24: What is a smoke test?](#24-what-is-a-smoke-test)
- [25: What is a test runner?](#25-what-is-a-test-runner)
- [26: What do describe and it do in a test file?](#26-what-do-describe-and-it-do-in-a-test-file)
- [27: What is an assertion?](#27-what-is-an-assertion)
- [28: What is the difference between toBe and toEqual?](#28-what-is-the-difference-between-tobe-and-toequal)
- [29: What do beforeEach and afterEach do?](#29-what-do-beforeeach-and-aftereach-do)
- [30: What is a test fixture?](#30-what-is-a-test-fixture)
- [31: What is a test factory?](#31-what-is-a-test-factory)
- [32: What is the difference between a unit test and an integration test in terms of speed?](#32-what-is-the-difference-between-a-unit-test-and-an-integration-test-in-terms-of-speed)
- [33: What is Supertest?](#33-what-is-supertest)
- [34: What is Playwright?](#34-what-is-playwright)
- [35: How does a basic Playwright test look?](#35-how-does-a-basic-playwright-test-look)
- [36: Why should tests find elements by role and label?](#36-why-should-tests-find-elements-by-role-and-label)
- [37: What is React Testing Library?](#37-what-is-react-testing-library)
- [38: What is a page object?](#38-what-is-a-page-object)
- [39: What is a snapshot test?](#39-what-is-a-snapshot-test)
- [40: What is the difference between a test and a check in a CI pipeline?](#40-what-is-the-difference-between-a-test-and-a-check-in-a-ci-pipeline)
- [41: What is continuous integration (CI) testing?](#41-what-is-continuous-integration-ci-testing)
- [42: Why should tests be deterministic?](#42-why-should-tests-be-deterministic)
- [43: How do you test code that uses the current time?](#43-how-do-you-test-code-that-uses-the-current-time)
- [44: What is line coverage versus statement coverage?](#44-what-is-line-coverage-versus-statement-coverage)
- [45: What is a mutation test?](#45-what-is-a-mutation-test)
- [46: What is property-based testing?](#46-what-is-property-based-testing)
- [47: What is the difference between a test suite and a test case?](#47-what-is-the-difference-between-a-test-suite-and-a-test-case)
- [48: What is a skipped test?](#48-what-is-a-skipped-test)
- [49: What does test.only do?](#49-what-does-testonly-do)
- [50: Why should test names describe behavior?](#50-why-should-test-names-describe-behavior)

### Moderate Questions (51-100)

- [51: How do you write an integration test that uses a real database?](#51-how-do-you-write-an-integration-test-that-uses-a-real-database)
- [52: How do you keep database tests isolated from each other?](#52-how-do-you-keep-database-tests-isolated-from-each-other)
- [53: Why is a transaction rollback per test a good idea?](#53-why-is-a-transaction-rollback-per-test-a-good-idea)
- [54: How do you test an Express route with a mocked service?](#54-how-do-you-test-an-express-route-with-a-mocked-service)
- [55: What does vi.mock do?](#55-what-does-vimock-do)
- [56: What is the difference between vi.mock and vi.spyOn?](#56-what-is-the-difference-between-vimock-and-vispyon)
- [57: How do you mock fetch in a Node.js test?](#57-how-do-you-mock-fetch-in-a-nodejs-test)
- [58: How do you use Mock Service Worker (MSW) in Node tests?](#58-how-do-you-use-mock-service-worker-msw-in-node-tests)
- [59: Why is onUnhandledRequest set to error in MSW?](#59-why-is-onunhandledrequest-set-to-error-in-msw)
- [60: How do you test a function that uses timers?](#60-how-do-you-test-a-function-that-uses-timers)
- [61: How do you test code that retries on failure?](#61-how-do-you-test-code-that-retries-on-failure)
- [62: What is the Playwright auto-waiting behavior?](#62-what-is-the-playwright-auto-waiting-behavior)
- [63: Why should you avoid waitForTimeout in Playwright?](#63-why-should-you-avoid-waitfortimeout-in-playwright)
- [64: How do you reuse a logged-in session in Playwright?](#64-how-do-you-reuse-a-logged-in-session-in-playwright)
- [65: How do you configure Playwright to start your app before tests?](#65-how-do-you-configure-playwright-to-start-your-app-before-tests)
- [66: What is a flaky test, and how do you find its cause?](#66-what-is-a-flaky-test-and-how-do-you-find-its-cause)
- [67: Should you use test retries?](#67-should-you-use-test-retries)
- [68: What is quarantining a flaky test?](#68-what-is-quarantining-a-flaky-test)
- [69: What is trace viewing in Playwright?](#69-what-is-trace-viewing-in-playwright)
- [70: How do you test error handling in an async function?](#70-how-do-you-test-error-handling-in-an-async-function)
- [71: What is a contract test with Pact?](#71-what-is-a-contract-test-with-pact)
- [72: What does a consumer-side Pact test look like?](#72-what-does-a-consumer-side-pact-test-look-like)
- [73: What is a provider verification in contract testing?](#73-what-is-a-provider-verification-in-contract-testing)
- [74: What does can-i-deploy do?](#74-what-does-can-i-deploy-do)
- [75: What is an OpenAPI schema check in a test?](#75-what-is-an-openapi-schema-check-in-a-test)
- [76: What is coverage threshold and how do you set it?](#76-what-is-coverage-threshold-and-how-do-you-set-it)
- [77: What are the pitfalls of chasing a coverage number?](#77-what-are-the-pitfalls-of-chasing-a-coverage-number)
- [78: How do you choose what to cover first in a legacy codebase?](#78-how-do-you-choose-what-to-cover-first-in-a-legacy-codebase)
- [79: How do you test a React component that fetches data?](#79-how-do-you-test-a-react-component-that-fetches-data)
- [80: Why should you use user-event instead of fireEvent?](#80-why-should-you-use-user-event-instead-of-fireevent)
- [81: What is the difference between getBy, queryBy and findBy queries?](#81-what-is-the-difference-between-getby-queryby-and-findby-queries)
- [82: How do you test accessibility in an E2E test?](#82-how-do-you-test-accessibility-in-an-e2e-test)
- [83: What is visual regression testing?](#83-what-is-visual-regression-testing)
- [84: How do you handle animations and dynamic content in screenshot tests?](#84-how-do-you-handle-animations-and-dynamic-content-in-screenshot-tests)
- [85: How do you run E2E tests in CI in parallel?](#85-how-do-you-run-e2e-tests-in-ci-in-parallel)
- [86: How do you test a feature that depends on a feature flag?](#86-how-do-you-test-a-feature-that-depends-on-a-feature-flag)
- [87: How do you make test data realistic but safe?](#87-how-do-you-make-test-data-realistic-but-safe)
- [88: Why should test data be created inside each test?](#88-why-should-test-data-be-created-inside-each-test)
- [89: How do you test a cron job or scheduled task?](#89-how-do-you-test-a-cron-job-or-scheduled-task)
- [90: How do you test a message queue consumer?](#90-how-do-you-test-a-message-queue-consumer)
- [91: What is an idempotency test?](#91-what-is-an-idempotency-test)
- [92: How do you test a webhook endpoint?](#92-how-do-you-test-a-webhook-endpoint)
- [93: How do you test a third-party API client?](#93-how-do-you-test-a-third-party-api-client)
- [94: How do you test database migrations?](#94-how-do-you-test-database-migrations)
- [95: What is a smoke test after deploy?](#95-what-is-a-smoke-test-after-deploy)
- [96: How do you structure a test suite as a pyramid in a Node.js project?](#96-how-do-you-structure-a-test-suite-as-a-pyramid-in-a-nodejs-project)
- [97: What should run on every pull request versus nightly?](#97-what-should-run-on-every-pull-request-versus-nightly)
- [98: How do you speed up a slow CI test suite?](#98-how-do-you-speed-up-a-slow-ci-test-suite)
- [99: How do you test error responses from an API?](#99-how-do-you-test-error-responses-from-an-api)
- [100: How do you decide if a test is worth keeping?](#100-how-do-you-decide-if-a-test-is-worth-keeping)

### Advanced Questions (101-150)

- [101: How would you design a test strategy for a set of microservices?](#101-how-would-you-design-a-test-strategy-for-a-set-of-microservices)
- [102: When would you prefer the testing trophy over the pyramid for a back-end service?](#102-when-would-you-prefer-the-testing-trophy-over-the-pyramid-for-a-back-end-service)
- [103: What are the trade-offs of mocking the database in unit tests?](#103-what-are-the-trade-offs-of-mocking-the-database-in-unit-tests)
- [104: How do you design code so that it is easier to test?](#104-how-do-you-design-code-so-that-it-is-easier-to-test)
- [105: What are the risks of over-mocking?](#105-what-are-the-risks-of-over-mocking)
- [106: How do you keep fakes honest?](#106-how-do-you-keep-fakes-honest)
- [107: How do you approach flaky test management at scale?](#107-how-do-you-approach-flaky-test-management-at-scale)
- [108: What are common root causes of flakiness in E2E tests?](#108-what-are-common-root-causes-of-flakiness-in-e2e-tests)
- [109: How do you make E2E tests less dependent on a shared staging environment?](#109-how-do-you-make-e2e-tests-less-dependent-on-a-shared-staging-environment)
- [110: What is test impact analysis?](#110-what-is-test-impact-analysis)
- [111: How does remote caching help a large test suite?](#111-how-does-remote-caching-help-a-large-test-suite)
- [112: What is chaos testing and how does it relate to testing strategy?](#112-what-is-chaos-testing-and-how-does-it-relate-to-testing-strategy)
- [113: How would you test a retry and circuit breaker policy?](#113-how-would-you-test-a-retry-and-circuit-breaker-policy)
- [114: What is mutation testing and when is it worth the cost?](#114-what-is-mutation-testing-and-when-is-it-worth-the-cost)
- [115: How does property-based testing find bugs that example tests miss?](#115-how-does-property-based-testing-find-bugs-that-example-tests-miss)
- [116: What is the difference between consumer-driven and provider-driven contracts?](#116-what-is-the-difference-between-consumer-driven-and-provider-driven-contracts)
- [117: How do you version contracts safely?](#117-how-do-you-version-contracts-safely)
- [118: How do you test backward compatibility of an event schema?](#118-how-do-you-test-backward-compatibility-of-an-event-schema)
- [119: What is a golden file test and when is it useful?](#119-what-is-a-golden-file-test-and-when-is-it-useful)
- [120: How do you test non-deterministic code, such as randomness or external IDs?](#120-how-do-you-test-non-deterministic-code-such-as-randomness-or-external-ids)
- [121: How do you test eventual consistency?](#121-how-do-you-test-eventual-consistency)
- [122: How do you test multi-tenant data isolation?](#122-how-do-you-test-multi-tenant-data-isolation)
- [123: How do you test authentication and authorization flows?](#123-how-do-you-test-authentication-and-authorization-flows)
- [124: How should a team decide how many E2E tests to write?](#124-how-should-a-team-decide-how-many-e2e-tests-to-write)
- [125: What is the cost of a test and how do you measure its return?](#125-what-is-the-cost-of-a-test-and-how-do-you-measure-its-return)
- [126: How do you test a system that sends emails or SMS messages?](#126-how-do-you-test-a-system-that-sends-emails-or-sms-messages)
- [127: How do you test code that depends on the browser's storage or cookies?](#127-how-do-you-test-code-that-depends-on-the-browsers-storage-or-cookies)
- [128: What is the risk of testing private methods directly?](#128-what-is-the-risk-of-testing-private-methods-directly)
- [129: How do you test concurrency bugs such as race conditions?](#129-how-do-you-test-concurrency-bugs-such-as-race-conditions)
- [130: How do you handle test environment differences between local machines and CI?](#130-how-do-you-handle-test-environment-differences-between-local-machines-and-ci)
- [131: What is a test environment strategy with ephemeral environments?](#131-what-is-a-test-environment-strategy-with-ephemeral-environments)
- [132: How do you test in production safely?](#132-how-do-you-test-in-production-safely)
- [133: What is canary analysis?](#133-what-is-canary-analysis)
- [134: What is shadow testing or traffic mirroring?](#134-what-is-shadow-testing-or-traffic-mirroring)
- [135: What are the risks of testing in production?](#135-what-are-the-risks-of-testing-in-production)
- [136: How do you tag and clean up synthetic test data in production?](#136-how-do-you-tag-and-clean-up-synthetic-test-data-in-production)
- [137: How do you measure whether your test strategy is working?](#137-how-do-you-measure-whether-your-test-strategy-is-working)
- [138: How do you test a system that uses machine learning or LLM outputs?](#138-how-do-you-test-a-system-that-uses-machine-learning-or-llm-outputs)
- [139: How do you choose between Jest and Vitest for a new Node.js project?](#139-how-do-you-choose-between-jest-and-vitest-for-a-new-nodejs-project)
- [140: How do you avoid making tests depend on the order of execution?](#140-how-do-you-avoid-making-tests-depend-on-the-order-of-execution)
- [141: What are good practices for test naming and organization in a large monorepo?](#141-what-are-good-practices-for-test-naming-and-organization-in-a-large-monorepo)
- [142: What is the role of code review in a testing strategy?](#142-what-is-the-role-of-code-review-in-a-testing-strategy)
- [143: How do you handle secrets and credentials in E2E and integration tests?](#143-how-do-you-handle-secrets-and-credentials-in-e2e-and-integration-tests)
- [144: How do you test a feature that depends on the current date in a long-running job?](#144-how-do-you-test-a-feature-that-depends-on-the-current-date-in-a-long-running-job)
- [145: What is test data management for large integration suites?](#145-what-is-test-data-management-for-large-integration-suites)
- [146: How do you test security-sensitive input handling?](#146-how-do-you-test-security-sensitive-input-handling)
- [147: How do you test performance without making the CI slow?](#147-how-do-you-test-performance-without-making-the-ci-slow)
- [148: How do you handle a failing test that nobody understands?](#148-how-do-you-handle-a-failing-test-that-nobody-understands)
- [149: How do you grow a testing culture in a team that has few tests?](#149-how-do-you-grow-a-testing-culture-in-a-team-that-has-few-tests)
- [150: What is the most important principle of a testing strategy?](#150-what-is-the-most-important-principle-of-a-testing-strategy)

---

# Easy Questions (1-50)

## 1: What is software testing for?

Testing is how a team finds out whether code does what it should before users see it. It also protects against breaking existing behavior when someone changes the code later. Good tests give fast feedback, so developers can make changes with confidence instead of fear.

## 2: What is a unit test?

A unit test checks one small piece of code, such as a function or a class, on its own. It runs fast and does not touch the network, a real database or the file system. When a unit test fails, the problem is usually easy to find because only a small amount of code is involved.

```js
// pricing.js
export function applyDiscount(total, percent) {
  return total - (total * percent) / 100;
}

// pricing.test.js
import { describe, it, expect } from "vitest";
import { applyDiscount } from "./pricing.js";

describe("applyDiscount", () => {
  it("takes 10 percent off a 200 order", () => {
    expect(applyDiscount(200, 10)).toBe(180);
  });
});
```

## 3: What is an integration test?

An integration test checks that two or more parts work together. For example, it might check that a service writes a row to a real database, or that an HTTP route calls the right repository function. These tests are slower than unit tests but they catch problems at the seams between components, such as wrong SQL or a mismatched field name.

## 4: What is an end-to-end (E2E) test?

An E2E test runs the whole application the way a real user would. It opens a browser, clicks through pages and checks what appears on screen. E2E tests give the most confidence that a feature works, but they are the slowest and the most likely to fail for reasons unrelated to the code, so teams keep only a small number of them.

## 5: What is a contract test?

A contract test checks that two services agree on the shape of their messages. A consumer (the caller) records what it expects from a provider (the API), and the provider verifies that it still meets those expectations. Contract tests catch breaking API changes without needing to run both services together in a shared environment.

## 6: What is the test pyramid?

The test pyramid is a model that suggests many unit tests at the bottom, fewer integration tests in the middle and only a few E2E tests at the top. The idea is that lower-level tests are cheaper, faster and more stable, so you want most of your coverage there. The shape is a guideline, not a law, and each project should choose its own balance.

## 7: What is the testing trophy?

The testing trophy is a model popularized by Kent C. Dodds that puts integration tests at the widest part of the shape. The reasoning is that integration tests give the best balance of confidence and cost for front-end apps and many back-end services. Unit tests still matter for pure logic, and E2E tests still cover key user journeys, but most of the effort goes into integration tests.

## 8: What is the difference between the test pyramid and the testing trophy?

The pyramid puts most tests at the unit level, while the trophy puts most tests at the integration level. The pyramid came from an era when unit tests were the main tool, and it assumes that integration tests are slow and hard to keep stable. The trophy assumes modern tools make integration tests fast enough to be the main part of the test suite. Both models agree that E2E tests should be few.

## 9: What does the Arrange, Act, Assert pattern mean?

Arrange, Act, Assert (AAA) is a way to lay out a test in three clear steps. You first set up the data and objects you need, then run the code you want to test, and last check the result. Keeping these steps separate makes a test easy to read.

```js
it("adds an item to the cart", () => {
  // Arrange
  const cart = createCart();
  const item = { id: "sku-1", price: 25 };

  // Act
  cart.add(item);

  // Assert
  expect(cart.items).toEqual([item]);
});
```

## 10: What is a test double?

A test double is any stand-in object that replaces a real dependency in a test. The term covers several kinds: dummies, stubs, spies, mocks and fakes. Each one lets you control or observe a dependency so the test can focus on the code under test.

## 11: What is a stub?

A stub is a test double that returns fixed answers. If your code calls a payment gateway, a stub might always return `ok` so the test does not depend on the real service. A stub does not check how it was called, it only supplies data.

## 12: What is a mock?

A mock is a test double that records how it was called, and the test checks those calls. For example, you might assert that `sendEmail` was called once with the right address. Mocks are useful when the side effect is the thing you care about, such as sending a message or charging a card.

## 13: What is a spy?

A spy wraps a real function, records its calls and lets the real code run. In Vitest you can use `vi.spyOn` and in Jest you can use `jest.spyOn`. Spies are handy when you want to confirm that a function was called without replacing its behavior.

```js
import { vi, it, expect } from "vitest";
import * as clock from "./clock.js";

it("reads the current time once", () => {
  const spy = vi.spyOn(clock, "now");
  getGreeting();
  expect(spy).toHaveBeenCalledTimes(1);
});
```

## 14: What is a fake?

A fake is a working but simplified version of a real dependency. An in-memory database that keeps data in a `Map` is a common example. A fake behaves like the real thing for the features the test needs, so it is more realistic than a stub, but it is cheaper to run than a real database.

## 15: What is the difference between mocks and fakes?

A mock checks interactions, such as "was this method called with these arguments?". A fake provides real behavior in a simpler form, such as storing and reading records. Fakes let you test a flow that reads and writes data without caring about exact calls. Mocks are better when the call itself is the thing that matters.

## 16: When should you avoid mocking?

Avoid mocking code you own when a simple real object works just as well, because heavy mocking makes tests tied to implementation details. Also avoid mocking the thing you are trying to test. Mock things at the edges of your system, such as third-party APIs, clocks and random values, and let the rest run for real when it is fast and deterministic.

## 17: What is test isolation?

Test isolation means each test can run alone and in any order, without depending on what another test did. Isolated tests do not share global state, do not rely on leftover data and do not depend on the time they run. When tests are isolated, you can run them in parallel and debug failures one at a time.

## 18: What is a flaky test?

A flaky test passes and fails on the same code without any change. Common causes include timing issues, shared state between tests, real network calls, unstable test data and dependence on the current time. Flaky tests hurt a team because people start ignoring failures, and that means real bugs slip through.

## 19: What is code coverage?

Code coverage measures how much of your source code runs when the tests execute. Common types are line coverage, branch coverage, function coverage and statement coverage. Coverage tells you which code was never run, but it does not prove that the tests check the right results.

## 20: What is branch coverage?

Branch coverage counts whether each path through a decision, such as each side of an `if` statement, ran at least once. An `if` with no `else` can show full line coverage while one branch is never tested. Branch coverage gives a stricter view than line coverage.

## 21: What is Test-Driven Development (TDD)?

TDD is a workflow where you write a failing test first, then write the smallest amount of code to make it pass, and then clean up the code. The steps repeat in a short cycle often called red, green, refactor. TDD helps design code that is easy to test, but it is a working style and not a requirement for good testing.

## 22: What is Behavior-Driven Development (BDD)?

BDD is a practice that writes tests as plain-language examples of how the system should behave. Tools like Cucumber use the Given, When, Then format. The goal is to help developers, testers and business people agree on what the feature should do before it is built.

## 23: What is a regression test?

A regression test is a test that makes sure a bug you already fixed does not come back. The usual approach is to write a test that reproduces the bug, watch it fail, fix the code and keep the test in the suite. Regression tests protect the team from repeating old mistakes.

## 24: What is a smoke test?

A smoke test is a small, quick set of checks that confirms the most important parts of an app still work after a build or deployment. For example, it might load the home page, log in and check that the API responds. If smoke tests fail, the team stops and rolls back before running the full suite.

## 25: What is a test runner?

A test runner is the tool that finds your test files, runs them, reports results and handles things like parallel execution. Common JavaScript test runners include Vitest, Jest, Mocha and the built-in `node:test` module. The runner usually provides the `describe`, `it` or `test`, and `expect` functions that you use in your tests.

## 26: What do describe and it do in a test file?

`describe` groups related tests under one name, and `it` (or `test`) defines a single test case. Grouping makes the output easier to read and lets you share setup code with `beforeEach` or `beforeAll` inside the group. Test names should describe the behavior being checked.

```js
describe("login", () => {
  it("returns a token for valid credentials", async () => {
    /* ... */
  });
  it("rejects a wrong password", async () => {
    /* ... */
  });
});
```

## 27: What is an assertion?

An assertion is a line in a test that checks an expected result, such as `expect(total).toBe(42)`. If the assertion fails, the test fails and the runner reports the difference. Each test should have at least one meaningful assertion, or it does not prove anything.

## 28: What is the difference between toBe and toEqual?

`toBe` checks that two values are the same object or the same primitive value, using `Object.is` semantics. `toEqual` checks that two objects have the same structure and values, even when they are different objects. Use `toEqual` for objects and arrays and `toBe` for primitives.

## 29: What do beforeEach and afterEach do?

`beforeEach` runs a function before every test in its block, and `afterEach` runs a function after every test. They are useful for resetting state, creating fresh test data or closing connections. Keeping setup inside these hooks helps keep tests isolated.

## 30: What is a test fixture?

A test fixture is the fixed set of data or setup a test needs to run. It can be a JSON file, a function that builds an object or a database seed. Fixtures make tests repeatable because the same input is used every time.

## 31: What is a test factory?

A test factory is a function that creates test data with sensible defaults and lets you override only the fields a test cares about. This keeps tests short and avoids copying large objects. Libraries like `@faker-js/faker` can generate realistic values, but you should seed them so the output is the same on every run.

```js
function buildUser(overrides = {}) {
  return {
    id: "user-1",
    name: "Ana",
    email: "ana@example.com",
    isAdmin: false,
    ...overrides,
  };
}

const admin = buildUser({ isAdmin: true });
```

## 32: What is the difference between a unit test and an integration test in terms of speed?

Unit tests usually run in milliseconds because they do no I/O. Integration tests often take longer because they start a database, read files or make HTTP calls. Slow tests reduce how often developers run them, so teams try to keep the unit layer large and fast.

## 33: What is Supertest?

Supertest is a Node.js library that sends HTTP requests to an Express, Koa or other Node server and checks the response. You do not need to start the server on a port yourself, because Supertest handles it. It is a common choice for integration tests of REST APIs.

```js
import request from "supertest";
import { app } from "./app.js";

it("returns 404 for an unknown user", async () => {
  const res = await request(app).get("/users/does-not-exist");
  expect(res.status).toBe(404);
});
```

## 34: What is Playwright?

Playwright is a browser automation library from Microsoft with its own test runner, `@playwright/test`. It runs tests in Chromium, Firefox and WebKit, and it supports parallel runs, screenshots, traces and auto-waiting for elements. Most teams use it for E2E tests and some use it for component tests.

## 35: How does a basic Playwright test look?

A Playwright test opens a page, finds elements and checks their state. You use the `page` fixture and the `expect` function from the test package. The example below logs in and checks the dashboard heading.

```js
import { test, expect } from "@playwright/test";

test("a user can sign in", async ({ page }) => {
  await page.goto("/login");
  await page.getByLabel("Email").fill("ana@example.com");
  await page.getByLabel("Password").fill("correct-password");
  await page.getByRole("button", { name: "Sign in" }).click();

  await expect(page.getByRole("heading", { name: "Dashboard" })).toBeVisible();
});
```

## 36: Why should tests find elements by role and label?

Locators based on role, label and visible text match how people use the page, and they keep working when class names or layout change. Tests that depend on CSS classes or deep DOM paths break often and say little about the user experience. Playwright and Testing Library both push you toward role-based queries.

## 37: What is React Testing Library?

React Testing Library is a set of helpers for testing React components by rendering them and interacting with the DOM the way a user does. You find elements with queries like `getByRole` and click them with `user-event`. The philosophy is to test what the user sees and does, not the internal state of components.

## 38: What is a page object?

A page object is a class or module that wraps the selectors and actions for one page in an E2E test. Tests call methods like `loginPage.signIn(user)` instead of repeating low-level clicks. When the UI changes, you update the page object once instead of every test.

## 39: What is a snapshot test?

A snapshot test saves the output of a function or component to a file the first time it runs, and later runs compare the new output to the saved copy. If they differ, the test fails until someone approves the change. Snapshots are useful for stable output, but big snapshots are often approved without being read, so use them carefully.

## 40: What is the difference between a test and a check in a CI pipeline?

Most people use "test" for any automated check, but teams sometimes separate them. Tests verify behavior, such as unit or E2E tests. Checks verify code quality, such as linting, type checking or formatting. Both usually run in the same CI pipeline, and both should fail the build when they break.

## 41: What is continuous integration (CI) testing?

CI testing means the test suite runs automatically each time someone pushes code or opens a pull request. The goal is to catch problems early and block merges that break the build. A good CI pipeline runs fast checks first and slower E2E tests later, so developers get quick feedback.

## 42: Why should tests be deterministic?

A deterministic test gives the same result every time it runs with the same code. Tests that depend on random values, the current time or the order of network responses are not deterministic. Non-deterministic tests are the main cause of flaky test failures.

## 43: How do you test code that uses the current time?

Inject the clock instead of calling `Date.now()` directly, or use fake timers in the test runner. Vitest and Jest both provide `useFakeTimers` and `setSystemTime`, so you can set a fixed date for a test.

```js
import { vi, it, expect, beforeEach, afterEach } from "vitest";
import { isExpired } from "./token.js";

beforeEach(() => {
  vi.useFakeTimers();
  vi.setSystemTime(new Date("2026-01-01T00:00:00Z"));
});

afterEach(() => {
  vi.useRealTimers();
});

it("treats a token as expired after one hour", () => {
  const issued = new Date("2025-12-31T22:00:00Z");
  expect(isExpired(issued)).toBe(true);
});
```

## 44: What is line coverage versus statement coverage?

Line coverage counts whether each line of source code ran at least once. Statement coverage counts whether each statement ran. On most code they give almost the same result, but a single line can hold several statements, so the two numbers can differ. Most tools report line coverage by default.

## 45: What is a mutation test?

A mutation test changes your code on purpose, for example by swapping `>` with `>=`, and then runs your tests. If the tests still pass, the change survived and the tests did not check that behavior. Stryker is a popular mutation testing tool for JavaScript.

## 46: What is property-based testing?

Property-based testing generates many random inputs and checks that a rule always holds. Instead of writing one example, you write a property, such as "sorting twice gives the same result as sorting once." The fast-check library is a common JavaScript tool for this.

## 47: What is the difference between a test suite and a test case?

A test case checks one behavior, such as "returns 404 for a missing user." A test suite is a group of test cases, often all the tests for one file or module. The term suite is also used for all tests in a project.

## 48: What is a skipped test?

A skipped test is a test that the runner does not execute. In Vitest and Jest you can mark a test with `it.skip` or `test.skip`. Skipping is useful for a short time, but skipped tests should be tracked and fixed, because they quietly reduce coverage.

## 49: What does test.only do?

`test.only` tells the runner to run only that test in the file, and skip all others. It is useful while you debug one test, but you should remove it before committing. CI setups often fail the build when they find `.only` in the code.

## 50: Why should test names describe behavior?

A test name that says what the code should do, such as "rejects an expired coupon," makes failures easy to understand. A name like "test 3" does not tell anyone what broke. Good names also help the team see gaps in coverage when they read the list of tests.

# Moderate Questions (51-100)

## 51: How do you write an integration test that uses a real database?

Start a real database in a container for the test run, run your migrations, and clean the data between tests. Testcontainers is a common library for this, and it works with Node.js test runners. Starting the container once per file, and not once per test, keeps the suite reasonably fast.

```js
import { describe, it, beforeAll, afterAll, expect } from "vitest";
import { PostgreSqlContainer } from "@testcontainers/postgresql";
import pg from "pg";

let container;
let client;

beforeAll(async () => {
  container = await new PostgreSqlContainer("postgres:16").start();
  client = new pg.Client({ connectionString: container.getConnectionUri() });
  await client.connect();
  await client.query(
    "CREATE TABLE users (id serial PRIMARY KEY, email text UNIQUE)",
  );
});

afterAll(async () => {
  await client.end();
  await container.stop();
});

describe("users table", () => {
  it("rejects duplicate emails", async () => {
    await client.query("INSERT INTO users (email) VALUES ('a@example.com')");
    await expect(
      client.query("INSERT INTO users (email) VALUES ('a@example.com')"),
    ).rejects.toThrow();
  });
});
```

## 52: How do you keep database tests isolated from each other?

There are three common ways. You can wrap each test in a transaction and roll it back at the end, you can truncate the tables before each test, or you can give each test its own schema. Transaction rollback is the fastest, but it does not work when the code under test commits its own transactions. Truncation is slower but works in more cases.

## 53: Why is a transaction rollback per test a good idea?

Rolling back a transaction after each test removes every row the test wrote, and it is much faster than deleting data or rebuilding tables. It keeps tests independent because each one starts with the same database state. The limitation is that the code under test must use the same connection for the transaction to be seen.

## 54: How do you test an Express route with a mocked service?

Build the app, replace the service module with a fake, and send requests with Supertest. The test checks the status code, the response body and whether the service was called with the right input. This tests the route wiring without needing a real database.

```js
import { vi, it, expect } from "vitest";
import request from "supertest";

vi.mock("./services/orders.js", () => ({
  findOrder: vi.fn(async (id) =>
    id === "42" ? { id: "42", total: 30 } : null,
  ),
}));

const { createApp } = await import("./app.js");
const app = createApp();

it("returns an order that exists", async () => {
  const res = await request(app).get("/orders/42");
  expect(res.status).toBe(200);
  expect(res.body.total).toBe(30);
});
```

## 55: What does vi.mock do?

`vi.mock` replaces a module with a fake version for the whole test file. Vitest hoists the call to the top of the file, so it runs before the imports. You can pass a factory function to define the fake exports, or call it without a factory to use automatic mocks.

## 56: What is the difference between vi.mock and vi.spyOn?

`vi.mock` replaces a whole module before it loads, which is useful for third-party clients or modules with side effects. `vi.spyOn` replaces one method on an object that already exists, and you can restore it afterward. Use `vi.spyOn` for small changes and `vi.mock` when you need to control an entire dependency.

## 57: How do you mock fetch in a Node.js test?

You can replace the global `fetch` with a function that returns a fake `Response`, or use a library such as MSW to intercept requests at the network layer. Replacing `fetch` directly is simple but hides real request details. MSW lets the code under test run its real `fetch` calls, which gives more realistic tests.

## 58: How do you use Mock Service Worker (MSW) in Node tests?

Create a server with `setupServer`, define request handlers with `http` and `HttpResponse`, and start the server before tests run. Reset handlers after each test so one test's overrides do not leak into the next. MSW v2 uses the `http` and `HttpResponse` helpers.

```js
import { beforeAll, afterEach, afterAll, it, expect } from "vitest";
import { setupServer } from "msw/node";
import { http, HttpResponse } from "msw";
import { getRate } from "./rates.js";

const server = setupServer(
  http.get("https://api.example.com/rates/usd", () =>
    HttpResponse.json({ rate: 1.1 }),
  ),
);

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

it("reads the rate from the API", async () => {
  expect(await getRate("usd")).toBe(1.1);
});
```

## 59: Why is onUnhandledRequest set to error in MSW?

With `onUnhandledRequest: 'error'`, any request that does not match a handler fails the test. This stops tests from quietly calling a real API, which can be slow, costly or flaky. It forces the test author to declare every network call the code makes.

## 60: How do you test a function that uses timers?

Use fake timers so the test controls time instead of waiting. Call `vi.useFakeTimers()`, then `vi.advanceTimersByTime(ms)` to move the clock forward, and restore real timers at the end. This makes a 30 second retry test finish in milliseconds.

## 61: How do you test code that retries on failure?

Mock the dependency so it fails a set number of times and then succeeds. Check how many times it was called and that the final result is correct. Use fake timers if the retry uses delays, so the test does not wait for real backoff time.

## 62: What is the Playwright auto-waiting behavior?

Playwright waits for an element to be attached, visible, stable and enabled before it clicks or fills it. This removes most of the need for manual sleeps. Web-first assertions like `expect(locator).toBeVisible()` also retry until the condition is true or the timeout ends.

## 63: Why should you avoid waitForTimeout in Playwright?

`page.waitForTimeout` pauses for a fixed time, which makes tests slow on fast machines and still flaky on slow ones. Wait for a real condition instead, such as a locator becoming visible, a response arriving with `page.waitForResponse`, or a web-first assertion. Fixed sleeps hide the real problem.

## 64: How do you reuse a logged-in session in Playwright?

Log in once in a setup project, save the cookies and local storage with `storageState`, and load that file in other tests. This avoids repeating the login flow in every test and makes the suite faster. Keep the saved file out of version control because it contains session tokens.

```js
// auth.setup.js
import { test as setup, expect } from "@playwright/test";

setup("log in once", async ({ page }) => {
  await page.goto("/login");
  await page.getByLabel("Email").fill(process.env.E2E_USER);
  await page.getByLabel("Password").fill(process.env.E2E_PASSWORD);
  await page.getByRole("button", { name: "Sign in" }).click();
  await expect(page.getByRole("heading", { name: "Dashboard" })).toBeVisible();
  await page.context().storageState({ path: ".auth/user.json" });
});
```

## 65: How do you configure Playwright to start your app before tests?

Use the `webServer` option in `playwright.config.js`. Playwright starts the command, waits until the URL responds and then runs the tests. It also stops the server when the run ends, unless you reuse an existing server locally.

```js
// playwright.config.js
import { defineConfig } from "@playwright/test";

export default defineConfig({
  webServer: {
    command: "npm run start",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI,
  },
  use: { baseURL: "http://localhost:3000", trace: "on-first-retry" },
});
```

## 66: What is a flaky test, and how do you find its cause?

Start by rerunning the test many times to confirm it is flaky. Then check for shared state, real network calls, time-dependent code, race conditions and test order issues. Logs, screenshots and traces from CI help you see what happened at the moment of failure.

## 67: Should you use test retries?

Retries can keep a build green while a flaky test hides a real problem, so use them with care. A common pattern is to retry in CI only and to record the retried tests so the team can fix them. Retries should be a temporary safety net, not a fix.

```js
// playwright.config.js
export default defineConfig({
  retries: process.env.CI ? 2 : 0,
});
```

## 68: What is quarantining a flaky test?

Quarantining moves a flaky test out of the main pipeline, so it does not block merges, while the team keeps it running in a separate job and tracks it. Teams use this for a short time while they fix the cause. A quarantined test with no owner or deadline usually stays broken forever.

## 69: What is trace viewing in Playwright?

Playwright can record a trace that contains screenshots, DOM snapshots, network requests and console logs for each action. You open the trace file in the Trace Viewer to see exactly what the page looked like when a step failed. Setting `trace: 'on-first-retry'` in the config keeps trace files small.

## 70: How do you test error handling in an async function?

Use `await expect(promise).rejects.toThrow(...)` in Vitest or Jest. Forgetting the `await` is a common mistake because the test then passes before the promise settles. Also check the error type or message, so the test does not pass for the wrong reason.

## 71: What is a contract test with Pact?

Pact is a consumer-driven contract testing tool. The consumer test records the requests it sends and the responses it expects, and that record becomes a pact file. The provider then replays those requests against its real code to check that the responses still match.

## 72: What does a consumer-side Pact test look like?

The consumer uses a mock provider to record the interaction. In Pact JS, you describe the request and the expected response, then call your client code against the mock server. The generated pact file is published to a broker so the provider can verify it.

```js
import { PactV3, MatchersV3 } from "@pact-foundation/pact";
import { getUser } from "./user-client.js";

const provider = new PactV3({ consumer: "web-app", provider: "user-api" });

it("fetches a user by id", () => {
  provider
    .given("user 1 exists")
    .uponReceiving("a request for user 1")
    .withRequest({ method: "GET", path: "/users/1" })
    .willRespondWith({
      status: 200,
      body: { id: 1, name: MatchersV3.string("Ana") },
    });

  return provider.executeTest(async (mockServer) => {
    const user = await getUser(mockServer.url, 1);
    expect(user.id).toBe(1);
  });
});
```

## 73: What is a provider verification in contract testing?

The provider verification step loads the pact files, starts the real provider service in a test mode and sends each recorded request. It checks that the responses match what the consumer expects. A failing verification means the provider change would break that consumer.

## 74: What does can-i-deploy do?

`pact-broker can-i-deploy` checks the broker to see whether the version of a service you want to release is compatible with the versions of its partners that are in use. It returns a success or failure code, so you can use it as a gate in your CI pipeline. This stops a deploy before it breaks a consumer or provider.

## 75: What is an OpenAPI schema check in a test?

You can validate real responses against an OpenAPI document in your tests. This catches missing fields or wrong types without writing a Pact file for each endpoint. Ajv is a common JSON Schema validator that you can use with schemas extracted from the spec.

```js
import Ajv from "ajv";
import { it, expect } from "vitest";
import request from "supertest";
import { app } from "./app.js";

const userSchema = {
  type: "object",
  required: ["id", "email"],
  properties: { id: { type: "string" }, email: { type: "string" } },
};

const validate = new Ajv().compile(userSchema);

it("returns a user that matches the schema", async () => {
  const res = await request(app).get("/users/1");
  expect(validate(res.body), JSON.stringify(validate.errors)).toBe(true);
});
```

## 76: What is coverage threshold and how do you set it?

A coverage threshold makes the test run fail when coverage drops below a number you choose. In Vitest you set `coverage.thresholds`, and in Jest you set `coverageThreshold`. Thresholds stop coverage from slowly falling, but a high number does not prove the tests are good.

```js
// vitest.config.js
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    coverage: {
      provider: "v8",
      thresholds: { lines: 80, branches: 70 },
    },
  },
});
```

## 77: What are the pitfalls of chasing a coverage number?

Teams that chase a percentage often write tests that run code without checking results. The number goes up but bugs still get through. Coverage is best used to find untested code, not as a target to hit at any cost. Reviewing the tests themselves matters more than the percentage.

## 78: How do you choose what to cover first in a legacy codebase?

Start with code that changes often, code that causes production incidents and code that handles money, auth or data. Use version control history and incident reports to find hotspots. Adding tests to these areas gives the most value for the effort.

## 79: How do you test a React component that fetches data?

Render the component with a mocked API, using MSW for network calls, and wait for the loaded content with `findBy` queries. This checks what the user sees, including loading and error states. Avoid testing internal state variables.

```js
import { it, expect } from "vitest";
import { render, screen } from "@testing-library/react";
import { UserCard } from "./UserCard.jsx";

it("shows the user name after loading", async () => {
  render(<UserCard id="1" />);
  expect(await screen.findByText("Ana")).toBeInTheDocument();
});
```

## 80: Why should you use user-event instead of fireEvent?

`@testing-library/user-event` simulates a real user more closely than `fireEvent`. For example, typing triggers focus, key events and input events in the same order a browser does. This catches bugs that a single synthetic event would miss.

## 81: What is the difference between getBy, queryBy and findBy queries?

`getBy` returns the element or throws if it is missing, and it is used when the element must exist right away. `queryBy` returns the element or `null`, and it is used to assert that something is absent. `findBy` returns a promise and waits for the element to appear, which suits async updates.

## 82: How do you test accessibility in an E2E test?

Run an automated checker such as axe-core inside the test. The `@axe-core/playwright` package gives you an `AxeBuilder` that scans the page and returns violations. Automated checks catch many issues, but you still need manual testing for things like focus order and meaning.

```js
import { test, expect } from "@playwright/test";
import AxeBuilder from "@axe-core/playwright";

test("the login page has no detectable a11y violations", async ({ page }) => {
  await page.goto("/login");
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

## 83: What is visual regression testing?

Visual regression testing takes screenshots of pages or components and compares them with approved baseline images. Playwright includes `toHaveScreenshot`, which saves a baseline and reports pixel differences. It is useful for styling changes, but it needs stable fonts, fixed dates and disabled animations to avoid noise.

```js
await expect(page).toHaveScreenshot("dashboard.png", {
  animations: "disabled",
  maxDiffPixelRatio: 0.01,
});
```

## 84: How do you handle animations and dynamic content in screenshot tests?

Disable animations, freeze the clock, use fixed seed data and hide elements that change every time, such as timestamps or avatars. Running screenshot tests in the same container image as CI helps keep fonts and rendering the same. Without these steps the tests fail for reasons nobody cares about.

## 85: How do you run E2E tests in CI in parallel?

Playwright can run tests in parallel across workers in one machine, and it can shard tests across several machines with the `--shard` option. Each shard runs a slice of the suite, and the results are merged afterward. Make sure tests are isolated, or parallel runs will fail in confusing ways.

## 86: How do you test a feature that depends on a feature flag?

Set the flag in the test setup, either through a test-only config, a flag service mock or an environment variable. Test both the on and off states so you know the old path still works. Flags left in a permanent test matrix can multiply run time, so remove them after the rollout.

## 87: How do you make test data realistic but safe?

Use factories or anonymized snapshots of real data, and avoid copying production customer data into test environments. Generate fake names, emails and card numbers that follow the right format but point to no real person. Privacy rules such as GDPR apply to test data too.

## 88: Why should test data be created inside each test?

Tests that create their own data do not depend on a shared seed that another test may change. This makes them easier to read because the data is in front of you. Shared seed data is fine for read-only reference tables, such as country codes.

## 89: How do you test a cron job or scheduled task?

Pull the logic out of the scheduler and test it as a normal function with a fixed time. Then test the wiring with a fake scheduler to check that the job is registered with the right schedule. Avoid waiting for the real cron time in tests.

## 90: How do you test a message queue consumer?

Call the handler directly with a sample message, and check the database or side effects it should produce. For a stronger test, run a real broker in a container with Testcontainers and check the full path from publish to consume. Also test what happens when the same message is delivered twice.

## 91: What is an idempotency test?

An idempotency test sends the same request or message twice and checks that the result is the same as sending it once. For example, a payment endpoint should not charge the card twice when a client retries. These tests are important for systems that retry on failure.

## 92: How do you test a webhook endpoint?

Send a signed sample payload to the endpoint with Supertest, then check the response and the side effects. Test that an invalid signature is rejected, because accepting unsigned webhooks is a security problem. Store a few real payloads as fixtures so the tests match the provider's format.

## 93: How do you test a third-party API client?

Use a fake server such as MSW or a local stub for normal tests, and keep a small set of tests against the provider's sandbox for real-world checks. Sandbox tests can be slow and rate-limited, so run them on a schedule or on a merge to main, not on every commit.

## 94: How do you test database migrations?

Run the migration against a database that has the previous schema and some sample rows, then check that the data is correct afterward. Also test the rollback if your tool supports it. Run migrations in CI against a real database container so the test uses the same engine as production.

## 95: What is a smoke test after deploy?

After a deploy, a smoke test runs a few critical checks against the live or staging environment, such as the health endpoint, a login and one read request. If it fails, the release is rolled back or the traffic is held. Keep these tests read-only or use a dedicated test account, so they do not change real customer data.

## 96: How do you structure a test suite as a pyramid in a Node.js project?

Put pure logic tests in unit folders that run in milliseconds, API and database tests in an integration folder, and browser tests in an E2E folder. Set separate npm scripts for each layer, so CI can run the fast layer on every push and the slow layers later. Keep the naming clear, such as `*.unit.test.js` and `*.e2e.spec.js`.

## 97: What should run on every pull request versus nightly?

Run fast unit and integration tests on every pull request, plus linting and type checks. Run long E2E suites, load tests, mutation tests and third-party sandbox tests on a schedule or before release. This balances feedback speed with the depth of checks.

## 98: How do you speed up a slow CI test suite?

Run tests in parallel, shard across machines, cache dependencies and build outputs, and split slow tests from fast ones. Remove sleeps, use test doubles for slow services and start containers once per file. Measure the slowest tests first, because a few tests often take most of the time.

## 99: How do you test error responses from an API?

Send bad input or trigger a failure, then check the status code and the error body format. Test validation errors, not found errors, authentication errors and server errors separately. Make sure internal details, such as stack traces, are not in the response.

## 100: How do you decide if a test is worth keeping?

A test is worth keeping if it catches real bugs, runs reasonably fast and explains a behavior that matters. Tests that only repeat the implementation, always pass or break on every small refactor cost more than they give. Review the suite now and then and delete the tests that add noise.

# Advanced Questions (101-150)

## 101: How would you design a test strategy for a set of microservices?

Start by giving each service a strong unit and integration suite that runs against its own database in a container. Use contract tests between services so you do not need to run the whole system to catch breaking changes. Keep a small number of E2E journeys that cover the most important business flows, and run them against a shared staging environment. Measure the cost of each layer, because a full-system E2E suite across many services becomes slow and fragile quickly.

## 102: When would you prefer the testing trophy over the pyramid for a back-end service?

The trophy fits services where most of the risk sits in how code talks to the database, queues and other HTTP services. In those cases, integration tests with real dependencies catch more real bugs per minute than mocked unit tests. The pyramid still fits pure domain logic, such as pricing rules or parsers, where fast unit tests are the best tool. Most real projects end up with a mix of both.

## 103: What are the trade-offs of mocking the database in unit tests?

Mocking the database makes tests fast and simple, but it hides real problems such as wrong SQL, missing indexes, constraint violations and transaction behavior. A mock returns whatever the test says, so it cannot tell you that the query is wrong. Many teams mock the repository for service logic and then run a smaller set of tests against a real database to cover queries.

## 104: How do you design code so that it is easier to test?

Keep side effects at the edges, and keep the core logic as pure functions that take data in and return data out. Use dependency injection or ports and adapters so the core does not import the database or HTTP client directly. Small functions with clear inputs need fewer test doubles and produce clearer tests.

```js
// Pure logic, easy to unit test
export function totalWithTax(items, taxRate) {
  const subtotal = items.reduce((sum, item) => sum + item.price, 0);
  return subtotal * (1 + taxRate);
}

// Edge code that wires in the real dependencies
export function createOrderService({ repo, clock }) {
  return {
    async placeOrder(items) {
      const total = totalWithTax(items, 0.2);
      return repo.save({ items, total, createdAt: clock.now() });
    },
  };
}
```

## 105: What are the risks of over-mocking?

Over-mocking makes tests pass when the real system would fail, because the mocks behave the way the author assumed and not the way the dependency really does. Refactoring also breaks tests that check internal calls, even when behavior has not changed. The fix is to mock only at boundaries, use fakes for complex dependencies and check outcomes rather than call sequences.

## 106: How do you keep fakes honest?

Run the same test suite against the fake and the real implementation, which is sometimes called a contract test for the fake. If the fake passes tests that the real service fails, the fake is wrong. Keeping the fake small and close to the real interface also helps it stay correct over time.

## 107: How do you approach flaky test management at scale?

Track each test's failure rate in a dashboard, and mark tests that fail without a code change as flaky automatically. Quarantine flaky tests with an owner and a deadline, and treat repeated failures as a bug to fix. Teams that do this well keep flakiness below a small threshold and report it in their weekly engineering metrics.

## 108: What are common root causes of flakiness in E2E tests?

Common causes include waiting for fixed times instead of conditions, race conditions between UI updates and API calls, shared accounts that other tests modify, animations that move elements during clicks and dependence on data in a shared environment. Each one has a specific fix, such as web-first assertions, unique test users and stable seed data. Traces and logs from CI make it easier to tell which cause applies.

## 109: How do you make E2E tests less dependent on a shared staging environment?

Create test data through an API or a seeding script at the start of each test, and clean it up at the end. Give each parallel worker its own user or tenant so tests do not collide. Ephemeral environments created per pull request also help because each run gets a clean system.

## 110: What is test impact analysis?

Test impact analysis uses coverage data or a dependency graph to work out which tests touch the code that changed. CI then runs only those tests on each pull request and runs the full suite on a schedule or before merge. This makes large monorepos faster, but it depends on accurate coverage data, so it can miss tests that depend on indirect effects.

## 111: How does remote caching help a large test suite?

Remote caching stores the output of test tasks by a hash of their inputs. When the inputs have not changed, the build tool restores the result instead of running the tests again. Tools such as Nx and Turborepo support this, but the test must be deterministic and must not depend on the environment, or the cache will return wrong results.

## 112: What is chaos testing and how does it relate to testing strategy?

Chaos testing injects faults such as killed pods, slow networks or dropped messages to see how a system behaves under failure. It complements functional tests by checking resilience, timeouts and retries. Teams usually start with fault injection in staging and move to small, controlled experiments in production once monitoring and rollback are solid.

## 113: How would you test a retry and circuit breaker policy?

Use a fake dependency that fails in a controlled pattern, such as failing three times and then succeeding, or failing every time. Check how many attempts were made, how long the backoff was using fake timers and that the circuit opens after the threshold. Also test that the circuit closes again after the cool-down period.

## 114: What is mutation testing and when is it worth the cost?

Mutation testing makes small changes to code and checks whether the test suite catches each change. It shows where tests are weak even when coverage is high. It is slow, so it is best run on critical modules, on a schedule or on changed files only, not on every commit of a large repo.

```js
// stryker.config.mjs
export default {
  mutate: ["src/billing/**/*.js"],
  testRunner: "vitest",
  reporters: ["clear-text", "html"],
  thresholds: { high: 80, low: 60, break: 60 },
};
```

## 115: How does property-based testing find bugs that example tests miss?

Property-based tests generate many random inputs, including edge cases such as empty arrays, huge numbers and odd unicode strings. When a property fails, the library shrinks the input to a small example that still fails. This finds edge cases that a person writing examples by hand would not think of.

```js
import fc from "fast-check";
import { it, expect } from "vitest";
import { sortNumbers } from "./sort.js";

it("sorting is idempotent", () => {
  fc.assert(
    fc.property(fc.array(fc.integer()), (xs) => {
      const once = sortNumbers(xs);
      expect(sortNumbers(once)).toEqual(once);
    }),
  );
});
```

## 116: What is the difference between consumer-driven and provider-driven contracts?

In consumer-driven contracts, each consumer records what it needs, and the provider must satisfy all of those recordings. In provider-driven contracts, the provider publishes a spec, such as OpenAPI, and consumers test against it. Consumer-driven contracts show real usage and catch breaking changes for actual consumers, while provider-driven contracts are easier when there are many unknown consumers.

## 117: How do you version contracts safely?

Make additive changes that old consumers ignore, such as adding optional fields. For breaking changes, introduce a new version or endpoint and keep the old one until all consumers have moved. Contract verification in CI should block a provider change that breaks any consumer still on the old version.

## 118: How do you test backward compatibility of an event schema?

Store the schema for each published version in a registry and check that a new version can still read messages written with the old one. Run these checks in CI with the registry's compatibility rules, such as backward or forward compatibility. Also keep sample messages from each version and decode them with the new code.

## 119: What is a golden file test and when is it useful?

A golden file test compares the output of a function against a saved file that a person has reviewed and approved. It fits tasks that produce large structured output, such as report generation or code generation. The risk is approving bad output without reading it, so keep golden files small and review every change.

## 120: How do you test non-deterministic code, such as randomness or external IDs?

Inject the random source or the ID generator so the test can supply a fixed value. Seeded random generators give the same sequence every run. For code that calls a system clock or an external service, pass in the dependency rather than reaching for it directly.

## 121: How do you test eventual consistency?

Use polling assertions that wait up to a timeout for the expected state, instead of checking once right after a write. Playwright's `expect.poll` and the `waitFor` helpers in many test libraries follow this pattern. Keep the timeout short enough to catch real delays, and treat a timeout as a failure with a clear message.

```js
import { it, expect } from "vitest";
import { getProjection } from "./read-model.js";

it("the read model catches up after an order is placed", async () => {
  await placeOrder({ id: "o-1" });
  await expect
    .poll(() => getProjection("o-1"), { timeout: 5000 })
    .toEqual({ id: "o-1", status: "placed" });
});
```

## 122: How do you test multi-tenant data isolation?

Create at least two tenants in each integration test and check that tenant A cannot read or change tenant B's data through any endpoint. Test list endpoints, search, exports and background jobs, because leaks often happen outside the obvious paths. Run this as a dedicated security test suite that blocks merges.

## 123: How do you test authentication and authorization flows?

Test each role against each protected endpoint, including the expected deny cases. Use real signed tokens from a test issuer, and test expired tokens, wrong audiences and missing claims. Keep the test users and roles in fixtures so the matrix is easy to update.

## 124: How should a team decide how many E2E tests to write?

Start from the business journeys that lose money or trust if they break, such as sign-up, checkout and payment. Each E2E test costs time and maintenance, so cover the journey once at the E2E level and push the variations down to integration or component tests. Track the run time and flake rate of the E2E suite to know when it is too big.

## 125: What is the cost of a test and how do you measure its return?

The cost includes writing the test, running it in CI, investigating failures and fixing flakiness. The return is the number of real bugs it has caught, the speed of feedback it gives and the confidence it adds to releases. Looking at the bugs that escaped to production helps show which layers are missing tests.

## 126: How do you test a system that sends emails or SMS messages?

Replace the sender with a fake that stores messages in memory, and check the recipient, subject and key content in tests. For a more realistic check, run a local SMTP catcher in a container and read messages from its API. Never send real messages from automated tests, and check that sensitive data such as tokens appears only where it should.

## 127: How do you test code that depends on the browser's storage or cookies?

In unit tests, use a fake storage object or the jsdom or happy-dom environment that provides `localStorage`. In E2E tests, let Playwright manage the browser context, which starts each test with empty storage, and set cookies or storage state directly. Clearing state between tests avoids surprises from earlier runs.

## 128: What is the risk of testing private methods directly?

Testing private methods ties the test to internal details, so any refactor breaks the test even when behavior is the same. It also tends to hide the real public contract. Test private logic through the public functions that call it, and extract it into its own module if it needs direct coverage.

## 129: How do you test concurrency bugs such as race conditions?

Use a controlled scheduler or deferred promises to force a specific order of events, then check the result. Run the operation many times with random delays as a stress test, and repeat the most important cases in CI. Race tests should be deterministic when possible, because a random failure is hard to reproduce.

```js
import { it, expect } from "vitest";
import { createCounter } from "./counter.js";

it("two increments at the same time both count", async () => {
  const counter = createCounter();
  let releaseFirst;
  const first = new Promise((r) => (releaseFirst = r));

  const a = counter.incrementAfter(first);
  const b = counter.increment();
  releaseFirst();

  await Promise.all([a, b]);
  expect(counter.value()).toBe(2);
});
```

## 130: How do you handle test environment differences between local machines and CI?

Use the same container images, pin the Node.js version and browser versions, and set the time zone and locale explicitly in the test config. Differences in these settings cause tests to pass locally and fail in CI. Document the setup in one place so new developers can match it.

## 131: What is a test environment strategy with ephemeral environments?

Each pull request gets its own short-lived environment with its own database and services, created by the pipeline and removed when the PR closes. E2E tests run against that environment, so they do not collide with other work. The cost is build time and cloud spend, so teams often limit ephemeral environments to the services that changed.

## 132: How do you test in production safely?

Use synthetic monitoring with read-only checks, such as a login with a dedicated test account and a health endpoint. Use feature flags and canary releases so a new change reaches a small share of users first. Watch error rates, latency and business metrics, and roll back fast when they move.

## 133: What is canary analysis?

Canary analysis sends a small share of traffic to the new version and compares its metrics with the stable version. If the canary looks worse on errors or latency, the rollout stops automatically. It turns production traffic into a test, which catches problems that staging does not show.

## 134: What is shadow testing or traffic mirroring?

Shadow testing copies real requests to a new version of a service and compares its responses to the current version, without returning the new responses to users. It finds differences in behavior using real data. You must make sure the shadow path does not write to real systems, such as sending duplicate payments.

## 135: What are the risks of testing in production?

Tests in production can change real data, send real emails, charge real cards or fill up logs and quotas. They can also affect real users if they load the system. Use read-only checks, dedicated test accounts, clear data tags and strict limits, and get approval for any test that writes data.

## 136: How do you tag and clean up synthetic test data in production?

Give test accounts and records a clear marker, such as a test flag or a reserved email domain. Exclude them from analytics and billing where needed, and run a cleanup job that removes them on a schedule. This keeps production data trustworthy and makes it easy to find test records during an incident.

## 137: How do you measure whether your test strategy is working?

Track the escaped defect rate, which is the bugs found in production compared with bugs found by tests. Also track lead time from commit to merge, CI duration, flake rate and how often the team ignores failures. Numbers like these show whether the strategy is catching bugs and staying fast enough to use.

## 138: How do you test a system that uses machine learning or LLM outputs?

Test the code around the model with fakes that return fixed outputs, so the tests are deterministic. For the model itself, use an evaluation set of inputs and expected properties, such as valid JSON or a required field, and score the results rather than expecting exact text. Track these scores over time, because model updates can change behavior without any code change.

## 139: How do you choose between Jest and Vitest for a new Node.js project?

Vitest is a good default for new projects because it uses the Vite transform pipeline, supports ES modules and TypeScript without extra setup and has a Jest-compatible API. Jest is still widely used and has a large ecosystem, so an existing Jest suite is usually not worth moving just for speed. The choice should depend on the team's tools and existing tests more than on benchmarks.

## 140: How do you avoid making tests depend on the order of execution?

Make each test set up its own data, reset mocks and timers in `beforeEach`, and never rely on a variable set by an earlier test. Run the suite with random order enabled to catch hidden dependencies. Vitest supports `sequence.shuffle` in the config, and Jest supports `--randomize`.

```js
// vitest.config.js
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    sequence: { shuffle: true },
  },
});
```

## 141: What are good practices for test naming and organization in a large monorepo?

Put tests next to the code they cover, use a consistent suffix for each layer and keep shared test helpers in one package. Name tests after behavior, and group them by feature rather than by file type. Consistent names let CI filter by layer, for example running only `*.e2e.spec.js` in the browser job.

## 142: What is the role of code review in a testing strategy?

Reviewers check whether tests check behavior, cover edge cases and fail for the right reasons. They also look for tests that were deleted or skipped to make a build pass. A review checklist for tests catches weak tests that a coverage number would miss.

## 143: How do you handle secrets and credentials in E2E and integration tests?

Store test credentials in the CI secret store and read them from environment variables, never from committed files. Use short-lived tokens where the provider supports them, and give each environment its own test accounts with the smallest permissions needed. Rotate these credentials on a schedule.

## 144: How do you test a feature that depends on the current date in a long-running job?

Use an injected clock that the job reads through a function, and drive it in tests with a fixed date. Also test the boundaries, such as midnight, month end and daylight saving changes, since those are common sources of bugs. Avoid tests that only pass on a certain day of the week.

## 145: What is test data management for large integration suites?

Use migrations to build the schema, factories to create records, and a seeding step for shared reference data. Keep the data small, so each test is fast and easy to read. Snapshot the database after seeding when a suite needs the same base state in many tests, and restore it between files.

## 146: How do you test security-sensitive input handling?

Send known attack strings, such as SQL injection payloads, script tags and path traversal sequences, to the endpoints that accept user input, and check that they are rejected or escaped. Run dependency scanning and static analysis in the same pipeline. Keep these tests in a clear suite, so a failure is easy to read and act on.

## 147: How do you test performance without making the CI slow?

Keep a small set of benchmark tests that run on every release candidate with a fixed dataset, and check against a budget, such as a p95 latency limit. Run larger load tests in a separate environment on a schedule. Compare results against a baseline rather than a fixed number when the hardware changes.

## 148: How do you handle a failing test that nobody understands?

Find the commit that introduced the failure with `git bisect`, then read the test's history and the code it touches. If the test is correct, fix the code. If the expectation is outdated, update the test with a clear reason in the commit message. Do not delete the test just to get the build green.

## 149: How do you grow a testing culture in a team that has few tests?

Start with a small set of tests for the code that changes most, and make them part of the pull request process. Show the team how fast feedback helps them, and celebrate bugs caught before release. Set a simple rule, such as "every bug fix comes with a regression test", so tests grow with the code.

## 150: What is the most important principle of a testing strategy?

The most important principle is that tests should give fast, trustworthy feedback about the things that matter to users and the business. A strategy works when the team trusts a green build, understands a red one quickly and can change the code without fear. Every layer, tool and number should serve that goal, and the strategy should change as the system and team change.
