# AI-Assisted Testing Tools Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about AI-assisted testing tools: test generation in IDE agents, the Playwright MCP server and Playwright test agents, Qodo, self-healing locators, visual AI testing, and mutation testing used to check AI-written tests. There are 50 easy, 50 moderate and 50 advanced questions. Code examples use JavaScript and Node.js with Vitest, Jest and Playwright, and the tool details reflect what was checked in December 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AI-assisted testing?](#1-what-is-ai-assisted-testing)
- [2: What kinds of AI-assisted testing tools are common today?](#2-what-kinds-of-ai-assisted-testing-tools-are-common-today)
- [3: What is an IDE agent and how does it help with tests?](#3-what-is-an-ide-agent-and-how-does-it-help-with-tests)
- [4: How do you ask an AI agent to write tests for one function?](#4-how-do-you-ask-an-ai-agent-to-write-tests-for-one-function)
- [5: Why should you review AI-generated tests before you commit them?](#5-why-should-you-review-ai-generated-tests-before-you-commit-them)
- [6: What is a tautological test?](#6-what-is-a-tautological-test)
- [7: What is a hallucinated import or assertion in a generated test?](#7-what-is-a-hallucinated-import-or-assertion-in-a-generated-test)
- [8: What is the difference between a unit test and an end-to-end test?](#8-what-is-the-difference-between-a-unit-test-and-an-end-to-end-test)
- [9: What is Vitest and how do you run it?](#9-what-is-vitest-and-how-do-you-run-it)
- [10: How is Jest different from Vitest at a basic level?](#10-how-is-jest-different-from-vitest-at-a-basic-level)
- [11: What is Playwright and what does it test?](#11-what-is-playwright-and-what-does-it-test)
- [12: What is a locator in Playwright?](#12-what-is-a-locator-in-playwright)
- [13: Why are role-based locators such as getByRole preferred?](#13-why-are-role-based-locators-such-as-getbyrole-preferred)
- [14: What is a flaky test?](#14-what-is-a-flaky-test)
- [15: What usually causes flaky browser tests?](#15-what-usually-causes-flaky-browser-tests)
- [16: What does self-healing mean for a test locator?](#16-what-does-self-healing-mean-for-a-test-locator)
- [17: What is visual testing?](#17-what-is-visual-testing)
- [18: What is mutation testing?](#18-what-is-mutation-testing)
- [19: What does it mean for a mutant to be killed?](#19-what-does-it-mean-for-a-mutant-to-be-killed)
- [20: What is a mutation score?](#20-what-is-a-mutation-score)
- [21: What is the Model Context Protocol (MCP)?](#21-what-is-the-model-context-protocol-mcp)
- [22: What is the Playwright MCP server?](#22-what-is-the-playwright-mcp-server)
- [23: What is an accessibility snapshot, and why does Playwright MCP use it?](#23-what-is-an-accessibility-snapshot-and-why-does-playwright-mcp-use-it)
- [24: What is Qodo?](#24-what-is-qodo)
- [25: What does the Playwright trace viewer show?](#25-what-does-the-playwright-trace-viewer-show)
- [26: What is a snapshot test, and why are AI-generated snapshots risky?](#26-what-is-a-snapshot-test-and-why-are-ai-generated-snapshots-risky)
- [27: What is a test double, and what is a mock versus a stub?](#27-what-is-a-test-double-and-what-is-a-mock-versus-a-stub)
- [28: How do you write assertions with Vitest?](#28-how-do-you-write-assertions-with-vitest)
- [29: How do you mock a module with Vitest?](#29-how-do-you-mock-a-module-with-vitest)
- [30: How do you create a mock function with Jest?](#30-how-do-you-create-a-mock-function-with-jest)
- [31: What is a test retry, and when is it a bad idea?](#31-what-is-a-test-retry-and-when-is-it-a-bad-idea)
- [32: What does npx playwright test do?](#32-what-does-npx-playwright-test-do)
- [33: How do you run one Playwright test file?](#33-how-do-you-run-one-playwright-test-file)
- [34: Why does Playwright auto-wait for expect(locator).toBeVisible()?](#34-why-does-playwright-auto-wait-for-expectlocatortobevisible)
- [35: What is the difference between a passing test and a meaningful test?](#35-what-is-the-difference-between-a-passing-test-and-a-meaningful-test)
- [36: Why should you not paste secrets or production data into an AI tool?](#36-why-should-you-not-paste-secrets-or-production-data-into-an-ai-tool)
- [37: What are rules files, and how do they help test generation?](#37-what-are-rules-files-and-how-do-they-help-test-generation)
- [38: What is code coverage, and what does it not tell you?](#38-what-is-code-coverage-and-what-does-it-not-tell-you)
- [39: How do you run Vitest with coverage?](#39-how-do-you-run-vitest-with-coverage)
- [40: What is a branch in coverage terms?](#40-what-is-a-branch-in-coverage-terms)
- [41: What is a Playwright fixture?](#41-what-is-a-playwright-fixture)
- [42: What does test.describe do in Playwright?](#42-what-does-testdescribe-do-in-playwright)
- [43: What is a test oracle?](#43-what-is-a-test-oracle)
- [44: What is the arrange, act, assert pattern?](#44-what-is-the-arrange-act-assert-pattern)
- [45: What is a deterministic test?](#45-what-is-a-deterministic-test)
- [46: How do you control time in a Vitest test?](#46-how-do-you-control-time-in-a-vitest-test)
- [47: How do you go to a page and check the title in Playwright?](#47-how-do-you-go-to-a-page-and-check-the-title-in-playwright)
- [48: What does --repeat-each do in Playwright?](#48-what-does---repeat-each-do-in-playwright)
- [49: What is a visual regression baseline?](#49-what-is-a-visual-regression-baseline)
- [50: What is the difference between a self-healing test and a test that just retries?](#50-what-is-the-difference-between-a-self-healing-test-and-a-test-that-just-retries)

### Moderate Questions (51-100)

- [51: What does the Playwright test agents setup add to a project?](#51-what-does-the-playwright-test-agents-setup-add-to-a-project)
- [52: What does the planner agent do in Playwright?](#52-what-does-the-planner-agent-do-in-playwright)
- [53: What does the generator agent do?](#53-what-does-the-generator-agent-do)
- [54: What does the healer agent do?](#54-what-does-the-healer-agent-do)
- [55: How do you check that a healer change is correct?](#55-how-do-you-check-that-a-healer-change-is-correct)
- [56: What is the Playwright MCP server's main job compared with the test agents?](#56-what-is-the-playwright-mcp-servers-main-job-compared-with-the-test-agents)
- [57: How do you add the Playwright MCP server to an MCP client?](#57-how-do-you-add-the-playwright-mcp-server-to-an-mcp-client)
- [58: What is a risk of running a browser MCP server for an AI agent?](#58-what-is-a-risk-of-running-a-browser-mcp-server-for-an-ai-agent)
- [59: Why is a snapshot-based browser tool cheaper than screenshots?](#59-why-is-a-snapshot-based-browser-tool-cheaper-than-screenshots)
- [60: What is Qodo Gen's /test command?](#60-what-is-qodo-gens-test-command)
- [61: What is Qodo Cover?](#61-what-is-qodo-cover)
- [62: How does an AI test generator choose what to test?](#62-how-does-an-ai-test-generator-choose-what-to-test)
- [63: What is self-healing in the context of UI tests?](#63-what-is-self-healing-in-the-context-of-ui-tests)
- [64: What are the drawbacks of self-healing locators?](#64-what-are-the-drawbacks-of-self-healing-locators)
- [65: How do you make locators easier to heal?](#65-how-do-you-make-locators-easier-to-heal)
- [66: What is the difference between a test id and a role locator?](#66-what-is-the-difference-between-a-test-id-and-a-role-locator)
- [67: What is visual AI testing?](#67-what-is-visual-ai-testing)
- [68: How do you reduce noise in a visual regression test?](#68-how-do-you-reduce-noise-in-a-visual-regression-test)
- [69: What does the toHaveScreenshot assertion do?](#69-what-does-the-tohavescreenshot-assertion-do)
- [70: Why can the same visual test pass on a laptop and fail in CI?](#70-why-can-the-same-visual-test-pass-on-a-laptop-and-fail-in-ci)
- [71: What is mutation testing, and how is it different from code coverage?](#71-what-is-mutation-testing-and-how-is-it-different-from-code-coverage)
- [72: What is Stryker?](#72-what-is-stryker)
- [73: How do you run mutation testing with Stryker and Vitest?](#73-how-do-you-run-mutation-testing-with-stryker-and-vitest)
- [74: Why use mutation testing to check AI-written tests?](#74-why-use-mutation-testing-to-check-ai-written-tests)
- [75: What is a survived mutant, and how do you fix it?](#75-what-is-a-survived-mutant-and-how-do-you-fix-it)
- [76: How do you find a flaky test in a Playwright suite?](#76-how-do-you-find-a-flaky-test-in-a-playwright-suite)
- [77: What does a flaky status mean in the Playwright report?](#77-what-does-a-flaky-status-mean-in-the-playwright-report)
- [78: How do you triage a flaky test step by step?](#78-how-do-you-triage-a-flaky-test-step-by-step)
- [79: How does a trace help with flaky test triage?](#79-how-does-a-trace-help-with-flaky-test-triage)
- [80: How do you fix a test that waits for a fixed timeout?](#80-how-do-you-fix-a-test-that-waits-for-a-fixed-timeout)
- [81: What is test isolation, and why does it matter for flaky tests?](#81-what-is-test-isolation-and-why-does-it-matter-for-flaky-tests)
- [82: How do you handle a test that depends on another test's result?](#82-how-do-you-handle-a-test-that-depends-on-another-tests-result)
- [83: What is the Playwright storage state feature?](#83-what-is-the-playwright-storage-state-feature)
- [84: What should you do with a test that is flaky and cannot be fixed quickly?](#84-what-should-you-do-with-a-test-that-is-flaky-and-cannot-be-fixed-quickly)
- [85: How do AI tools help with flaky test triage?](#85-how-do-ai-tools-help-with-flaky-test-triage)
- [86: What is the risk of asking an AI tool to make a failing test pass?](#86-what-is-the-risk-of-asking-an-ai-tool-to-make-a-failing-test-pass)
- [87: How do you keep AI-generated tests in a project's conventions?](#87-how-do-you-keep-ai-generated-tests-in-a-projects-conventions)
- [88: What lint rule helps stop bad waits in Playwright tests?](#88-what-lint-rule-helps-stop-bad-waits-in-playwright-tests)
- [89: How do you use an LLM to review AI-written tests?](#89-how-do-you-use-an-llm-to-review-ai-written-tests)
- [90: What is a golden file in testing?](#90-what-is-a-golden-file-in-testing)
- [91: How do you test code that calls an LLM?](#91-how-do-you-test-code-that-calls-an-llm)
- [92: What does it mean to mock an AI client in a unit test?](#92-what-does-it-mean-to-mock-an-ai-client-in-a-unit-test)
- [93: What is an eval in AI testing?](#93-what-is-an-eval-in-ai-testing)
- [94: What is an LLM judge?](#94-what-is-an-llm-judge)
- [95: How do you set up a CI job for AI-assisted tests?](#95-how-do-you-set-up-a-ci-job-for-ai-assisted-tests)
- [96: Why run mutation tests only on changed files?](#96-why-run-mutation-tests-only-on-changed-files)
- [97: How do you make AI test generation safe in a monorepo?](#97-how-do-you-make-ai-test-generation-safe-in-a-monorepo)
- [98: What is a test selection strategy?](#98-what-is-a-test-selection-strategy)
- [99: What is a good way to decide whether an AI testing tool is worth the cost?](#99-what-is-a-good-way-to-decide-whether-an-ai-testing-tool-is-worth-the-cost)
- [100: What is the most common mistake teams make with AI-assisted testing tools?](#100-what-is-the-most-common-mistake-teams-make-with-ai-assisted-testing-tools)

### Advanced Questions (101-150)

- [101: How would you design an AI test generation pipeline for a team of twenty engineers?](#101-how-would-you-design-an-ai-test-generation-pipeline-for-a-team-of-twenty-engineers)
- [102: Why keep a human review step even when the tests pass?](#102-why-keep-a-human-review-step-even-when-the-tests-pass)
- [103: How does an MCP client's tool list affect an agent's behavior?](#103-how-does-an-mcp-clients-tool-list-affect-an-agents-behavior)
- [104: What is a security risk of giving an agent write access to test files?](#104-what-is-a-security-risk-of-giving-an-agent-write-access-to-test-files)
- [105: How would you sandbox a browser MCP server for AI test work?](#105-how-would-you-sandbox-a-browser-mcp-server-for-ai-test-work)
- [106: What is the risk of letting an agent read production data while writing tests?](#106-what-is-the-risk-of-letting-an-agent-read-production-data-while-writing-tests)
- [107: How do you measure the quality of generated tests at scale?](#107-how-do-you-measure-the-quality-of-generated-tests-at-scale)
- [108: What is seeded bug evaluation for tests?](#108-what-is-seeded-bug-evaluation-for-tests)
- [109: How do you compare two AI test generators fairly?](#109-how-do-you-compare-two-ai-test-generators-fairly)
- [110: What is the cost model for AI-assisted testing?](#110-what-is-the-cost-model-for-ai-assisted-testing)
- [111: How do you control token use when an agent works on a large test suite?](#111-how-do-you-control-token-use-when-an-agent-works-on-a-large-test-suite)
- [112: What is the problem with self-healing across many pages?](#112-what-is-the-problem-with-self-healing-across-many-pages)
- [113: How do you design page objects so AI tools can maintain them?](#113-how-do-you-design-page-objects-so-ai-tools-can-maintain-them)
- [114: What is the risk of visual AI tools that group differences?](#114-what-is-the-risk-of-visual-ai-tools-that-group-differences)
- [115: How do you handle visual testing for dynamic content?](#115-how-do-you-handle-visual-testing-for-dynamic-content)
- [116: What is a bad trade-off in visual AI testing?](#116-what-is-a-bad-trade-off-in-visual-ai-testing)
- [117: How does mutation testing affect the cost of a CI run?](#117-how-does-mutation-testing-affect-the-cost-of-a-ci-run)
- [118: What are equivalent mutants?](#118-what-are-equivalent-mutants)
- [119: How do you use mutation testing on code that AI tools generated?](#119-how-do-you-use-mutation-testing-on-code-that-ai-tools-generated)
- [120: How do you deal with flaky tests in parallel sharded CI?](#120-how-do-you-deal-with-flaky-tests-in-parallel-sharded-ci)
- [121: How do you detect test drift?](#121-how-do-you-detect-test-drift)
- [122: What happens when an AI healer hides a real regression?](#122-what-happens-when-an-ai-healer-hides-a-real-regression)
- [123: How would you design a flaky test dashboard?](#123-how-would-you-design-a-flaky-test-dashboard)
- [124: What is the role of tracing in an AI-assisted pipeline?](#124-what-is-the-role-of-tracing-in-an-ai-assisted-pipeline)
- [125: How do you protect secrets in test traces and logs?](#125-how-do-you-protect-secrets-in-test-traces-and-logs)
- [126: How do you secure an MCP server that exposes a browser to an agent?](#126-how-do-you-secure-an-mcp-server-that-exposes-a-browser-to-an-agent)
- [127: What is the trust boundary when an agent reads a web page through MCP?](#127-what-is-the-trust-boundary-when-an-agent-reads-a-web-page-through-mcp)
- [128: How do you handle authentication for browser tests run by an agent?](#128-how-do-you-handle-authentication-for-browser-tests-run-by-an-agent)
- [129: Why might two runs of the same AI agent produce different tests?](#129-why-might-two-runs-of-the-same-ai-agent-produce-different-tests)
- [130: What is a good way to version prompts for test generation?](#130-what-is-a-good-way-to-version-prompts-for-test-generation)
- [131: How do you test the test generator itself?](#131-how-do-you-test-the-test-generator-itself)
- [132: What is the risk of a generator that copies the implementation?](#132-what-is-the-risk-of-a-generator-that-copies-the-implementation)
- [133: How do you handle a spec that is wrong or missing when an AI writes the tests?](#133-how-do-you-handle-a-spec-that-is-wrong-or-missing-when-an-ai-writes-the-tests)
- [134: What is the difference between testing behavior and testing implementation?](#134-what-is-the-difference-between-testing-behavior-and-testing-implementation)
- [135: How do you handle timing in tests that use LLM streaming output?](#135-how-do-you-handle-timing-in-tests-that-use-llm-streaming-output)
- [136: What is the advantage of a property-based test for AI-generated code?](#136-what-is-the-advantage-of-a-property-based-test-for-ai-generated-code)
- [137: How do you choose between an AI tool and a hand-written test for a critical path?](#137-how-do-you-choose-between-an-ai-tool-and-a-hand-written-test-for-a-critical-path)
- [138: What is an accessibility check in an AI-assisted test suite?](#138-what-is-an-accessibility-check-in-an-ai-assisted-test-suite)
- [139: How do you avoid a test that passes only because the page is empty?](#139-how-do-you-avoid-a-test-that-passes-only-because-the-page-is-empty)
- [140: How do you design an escalation path for a failing AI-healed test?](#140-how-do-you-design-an-escalation-path-for-a-failing-ai-healed-test)
- [141: What metrics would you report to a manager about AI-assisted testing?](#141-what-metrics-would-you-report-to-a-manager-about-ai-assisted-testing)
- [142: What is a regression that a healer can introduce in a Playwright test?](#142-what-is-a-regression-that-a-healer-can-introduce-in-a-playwright-test)
- [143: How do you keep AI-written tests readable for the next developer?](#143-how-do-you-keep-ai-written-tests-readable-for-the-next-developer)
- [144: What is the role of a test plan in an AI-assisted workflow?](#144-what-is-the-role-of-a-test-plan-in-an-ai-assisted-workflow)
- [145: What questions should you ask before adopting an AI testing tool in a regulated company?](#145-what-questions-should-you-ask-before-adopting-an-ai-testing-tool-in-a-regulated-company)
- [146: How do you handle a vendor change that breaks a generated test suite?](#146-how-do-you-handle-a-vendor-change-that-breaks-a-generated-test-suite)
- [147: What is a good strategy for AI tests in a legacy codebase with no tests?](#147-what-is-a-good-strategy-for-ai-tests-in-a-legacy-codebase-with-no-tests)
- [148: How do you evaluate whether a visual AI tool is accurate enough?](#148-how-do-you-evaluate-whether-a-visual-ai-tool-is-accurate-enough)
- [149: What is a scenario where AI-assisted testing should not be used?](#149-what-is-a-scenario-where-ai-assisted-testing-should-not-be-used)
- [150: How would you explain the value of AI-assisted testing tools to a team that is skeptical?](#150-how-would-you-explain-the-value-of-ai-assisted-testing-tools-to-a-team-that-is-skeptical)

---

# Easy Questions (1-50)

## 1: What is AI-assisted testing?

AI-assisted testing means using an AI model to help with some part of the testing work. The model can write test code, suggest assertions, find the right element on a page, repair a broken test, or pick which tests to run after a change. A person still decides what the tests should prove and reviews the result.

## 2: What kinds of AI-assisted testing tools are common today?

The main groups are IDE and terminal coding agents that write tests in your repo, test generators built into IDE plugins, browser agents that use the Model Context Protocol (MCP) to drive a real browser, self-healing locator tools, visual AI comparison tools, and mutation testing tools that check whether the tests catch bugs. Many teams use more than one group.

## 3: What is an IDE agent and how does it help with tests?

An IDE agent is an AI assistant inside your editor or terminal that can read files, edit code, and run commands. For tests, it can read the function under test, write a test file, run `vitest run`, see the failure, and try again. The loop is useful, but the agent only knows what it can read, so a small amount of context in the prompt often makes a big difference.

## 4: How do you ask an AI agent to write tests for one function?

Name the file and the function, describe the expected behavior and the edge cases, and tell the agent which test runner and helpers to use. Ask it to run the tests before it stops.

```text
Write Vitest tests for parseDuration in src/time/parse-duration.js.
Cover valid input ("1h30m"), empty string, negative values, and unknown units.
Use the existing helpers in test/helpers. Do not change the source file.
Run npx vitest run test/time and fix any failures in the tests only.
```

## 5: Why should you review AI-generated tests before you commit them?

An AI tool can write a test that passes but proves nothing. It can assert on values it just copied from the code, mock the code under test, or skip a case without saying so. A reviewer should check that each test fails when the behavior is broken, and that the test names match what the test checks.

## 6: What is a tautological test?

A tautological test checks something that is always true, so it can never fail. For example, it might compare a value to the same expression that produced it. AI tools sometimes write these when they copy the implementation into the expected value.

```js
import { test, expect } from "vitest";
import { add } from "./add.js";

// Tautology: the expected value is computed the same way as the code under test.
test("add works", () => {
  expect(add(2, 3)).toBe(2 + 3);
});

// Better: a fixed, independent expected value.
test("add returns the sum of two numbers", () => {
  expect(add(2, 3)).toBe(5);
});
```

## 7: What is a hallucinated import or assertion in a generated test?

A hallucinated import is a module, function or export that does not exist in the project, such as importing `formatCurrency` from a file that only has `formatMoney`. A hallucinated assertion checks an API that the test library does not provide. The test fails at once for these, so they are easy to spot, but they waste time when the agent keeps guessing. Running the test suite after each change catches most of them early.

## 8: What is the difference between a unit test and an end-to-end test?

A unit test checks one function or module in isolation, usually with fast in-memory calls. An end-to-end test runs the whole app, often in a real browser, and checks a user flow such as signing in. Unit tests are quick and pinpoint the cause of a failure. End-to-end tests cover more of the real system but are slower and more fragile.

## 9: What is Vitest and how do you run it?

Vitest is a test runner that uses Vite's transform pipeline and has an API that is close to Jest. You install it as a dev dependency, then run it from the project folder. The `run` command runs the tests once and exits, which is the right mode for CI and for AI agents that need a clear pass or fail.

```bash
npm install --save-dev vitest
npx vitest run
```

## 10: How is Jest different from Vitest at a basic level?

Jest is an older test runner from Meta that is widely used, especially with Create React App style projects and Node.js packages. Vitest is newer, reads the Vite config, and runs tests in parallel with a fast watch mode. The test syntax, `describe`, `it`, `test`, `expect`, is very similar, so many test files move between the two with small changes.

## 11: What is Playwright and what does it test?

Playwright is an end-to-end testing framework from Microsoft. It drives Chromium, Firefox and WebKit, and it can also send API requests. Tests are written in JavaScript or TypeScript with the `@playwright/test` package, and Playwright waits for elements to be ready before it acts on them.

```bash
npm init playwright@latest
npx playwright test
```

## 12: What is a locator in Playwright?

A locator is a description of how to find an element on the page. Locators are lazy: Playwright only looks up the element when an action or assertion runs, and it retries until the element matches or the timeout is reached. This retry behavior is a large part of why Playwright tests are less flaky than tests that query the DOM once.

## 13: Why are role-based locators such as getByRole preferred?

A role-based locator finds an element by its accessible role and name, such as a button labeled "Save". It is close to how a user or a screen reader sees the page, so it breaks less often when class names or layout change. AI tools often produce CSS selectors by default, so you should ask for role-based locators explicitly.

```js
import { test, expect } from "@playwright/test";

test("saves the profile", async ({ page }) => {
  await page.goto("/profile");
  await page.getByRole("textbox", { name: "Display name" }).fill("Ada");
  await page.getByRole("button", { name: "Save" }).click();
  await expect(page.getByRole("status")).toHaveText("Saved");
});
```

## 14: What is a flaky test?

A flaky test passes and fails on the same code without any change to the code or the test. Flaky tests are a problem because people stop trusting the suite and start to ignore failures. AI-written tests can be flaky too, for example when they rely on timing or on the order in which tests run.

## 15: What usually causes flaky browser tests?

The common causes are timing (the test reads a value before the page has updated), shared state (one test leaves data that another test reads), network calls that are slow or out of order, animations that move elements, and test data that depends on the current time or a random value. Fixing the cause is better than adding retries.

## 16: What does self-healing mean for a test locator?

A self-healing locator is one that the tool can change automatically when the page changes and the original locator stops matching. The tool keeps other ways to identify the element, such as its text, role, or position in the page, and uses one of them when the main locator fails. Some tools record the change so a person can review it.

## 17: What is visual testing?

Visual testing checks how a page looks by comparing a new screenshot with an approved baseline image. It can catch layout breaks, missing images and wrong colors that a functional test would not notice. The main problem is noise: fonts, dates and animations change the pixels even when nothing is wrong, so visual tests need settings that reduce that noise.

## 18: What is mutation testing?

Mutation testing changes the source code in small ways, such as turning `>` into `>=` or removing a `return`, then runs the tests. Each changed copy is called a mutant. If the tests still pass, the mutant survived and the tests missed that behavior. It checks the quality of the tests, not only the amount of coverage.

## 19: What does it mean for a mutant to be killed?

A mutant is killed when at least one test fails against the mutated code. That shows the tests noticed the change. A mutant that no test fails on is a survivor. Some tools also count mutants that caused a timeout or a crash as killed.

## 20: What is a mutation score?

The mutation score is the percentage of mutants that were killed, usually killed divided by the total number of valid mutants. Tools differ in how they count mutants that cannot be tested, so compare scores only between runs from the same tool and settings.

## 21: What is the Model Context Protocol (MCP)?

MCP is an open protocol that lets an AI client, such as an IDE agent, call tools and read data from outside servers in a standard way. An MCP server exposes tools with names, descriptions and input schemas. The client decides when to call them. For testing, an MCP server can expose browser actions, file access, or test runners to the agent.

## 22: What is the Playwright MCP server?

The Playwright MCP server is a package, `@playwright/mcp`, that exposes browser actions to an MCP client. The agent can navigate to a URL, click, type, and read the page. The server runs Playwright in the background, so the agent works with the same browser engine that the Playwright tests use.

## 23: What is an accessibility snapshot, and why does Playwright MCP use it?

An accessibility snapshot is a text tree of the page's elements with their roles, names and states. Playwright MCP sends this tree to the model instead of a screenshot by default, and gives each element a reference the model can use in the next action. Text is cheaper than images for the model to process, and the references make actions more predictable than guessing pixel positions.

## 24: What is Qodo?

Qodo is an AI code quality company. It was previously called CodiumAI and was renamed Qodo in 2024. Its IDE plugin, Qodo Gen, can generate tests for selected code in VS Code and JetBrains editors. The company also sells tools for code review and regression testing, so check the current product names in its docs before you describe them in an interview.

## 25: What does the Playwright trace viewer show?

The trace viewer shows a recording of a test run. It has the actions, screenshots, DOM snapshots at each step, console logs and network requests. It is the main tool for understanding a failure, and it is also what a human or an agent should read before changing a test. You can record traces with the `trace` option.

```js
// playwright.config.js
import { defineConfig } from "@playwright/test";

export default defineConfig({
  use: {
    trace: "on-first-retry",
  },
});
```

```bash
npx playwright show-trace test-results/some-test/trace.zip
```

## 26: What is a snapshot test, and why are AI-generated snapshots risky?

A snapshot test saves the output of a function or component to a file and fails when the output changes later. An AI tool can write a snapshot in one step, but the saved file just records whatever the code did on that day. If the code was already wrong, the snapshot locks in the bug. Review the snapshot content, not only the fact that it was created.

```js
import { test, expect } from "vitest";
import { renderInvoice } from "./invoice.js";

test("renders the invoice total", () => {
  const html = renderInvoice({ items: [{ price: 10, qty: 2 }] });
  // Use a specific assertion rather than a large snapshot when you can.
  expect(html).toContain("Total: 20.00");
});
```

## 27: What is a test double, and what is a mock versus a stub?

A test double is any fake object that stands in for a real dependency during a test. A stub returns fixed values. A mock or spy records how it was called so the test can check the calls. Tools often use the word "mock" for all of them, so be precise when you review an AI-written test.

## 28: How do you write assertions with Vitest?

Vitest uses an `expect` function with matchers such as `toBe`, `toEqual`, `toThrow` and `toHaveBeenCalledWith`. `toBe` checks identity for primitives, and `toEqual` checks deep equality for objects. Use the most specific matcher, because a weak matcher such as `toBeTruthy` passes for many wrong values.

```js
import { test, expect } from "vitest";
import { getUser } from "./users.js";

test("getUser returns the stored user", () => {
  const user = getUser(1);
  expect(user).toEqual({ id: 1, name: "Ada", active: true });
  expect(user.active).toBe(true);
});
```

## 29: How do you mock a module with Vitest?

Use `vi.mock` with the module path. Vitest hoists the call to the top of the file, so the mock is in place before the import runs. Mock only the boundary you need, such as a network client or a clock, and keep the real logic under test.

```js
import { test, expect, vi } from "vitest";
import { sendReceipt } from "./receipts.js";
import { mailer } from "./mailer.js";

vi.mock("./mailer.js", () => ({
  mailer: { send: vi.fn().mockResolvedValue({ ok: true }) },
}));

test("sendReceipt calls the mailer once", async () => {
  await sendReceipt("ada@example.com", 42);
  expect(mailer.send).toHaveBeenCalledTimes(1);
});
```

## 30: How do you create a mock function with Jest?

Use `jest.fn()` to create a mock function, and `jest.mock('./module')` for a whole module. Jest's API is close to Vitest's, but the globals come from the runner, so you do not import `vi` from a package. A CommonJS project often uses `jest.fn()` directly without any ESM setup.

```js
const send = jest.fn().mockResolvedValue({ ok: true });

test("calls send with the payload", async () => {
  await send({ id: 1 });
  expect(send).toHaveBeenCalledWith({ id: 1 });
});
```

## 31: What is a test retry, and when is it a bad idea?

A retry runs a failed test again. It can help a test that depends on a slow external service, but it can also hide a real race condition or a bug that appears only sometimes. Use retries as a short-term measure while you find the cause, and track which tests needed a retry so they do not disappear from view.

## 32: What does npx playwright test do?

It finds the test files that match the config, starts the web server if the config defines one, runs the tests in parallel workers, and prints a report. A non-zero exit code means at least one test failed, which is what CI and AI agents read to decide if the change works.

```bash
npx playwright test
npx playwright test --reporter=list
```

## 33: How do you run one Playwright test file?

Pass the file path, or a part of the name. Use `--grep` to match test titles, and `--project` to run one browser configuration from the config file.

```bash
npx playwright test tests/login.spec.js
npx playwright test --grep "signs in"
npx playwright test --project=chromium
```

## 34: Why does Playwright auto-wait for expect(locator).toBeVisible()?

Web pages change after the first render, so an element may exist but not be visible or enabled yet. Playwright retries assertions like `toBeVisible` until the condition is true or the timeout passes. This is safer than `waitForTimeout`, which waits a fixed time and is often either too short or wasteful.

```js
await expect(page.getByRole("alert")).toBeVisible();
await expect(page.getByRole("button", { name: "Pay" })).toBeEnabled();
```

## 35: What is the difference between a passing test and a meaningful test?

A passing test only shows that the current code meets the test's checks. A meaningful test would fail if the behavior it describes broke. AI tools can produce many passing tests that are not meaningful, so the review question is "what bug would this test catch?"

## 36: Why should you not paste secrets or production data into an AI tool?

Prompts, file contents and tool results can be sent to a model provider and may be logged by the tool. Test fixtures often contain real emails, tokens or customer records by accident. Use fake data, keep real credentials in environment variables, and check your team's policy for each tool before you grant it access to a repo.

## 37: What are rules files, and how do they help test generation?

Rules files, such as `AGENTS.md`, `CLAUDE.md`, or the rules folder used by some IDEs, hold project instructions that an agent reads before it works. For tests, they can name the runner, the helper folders, the naming style, and the rule that tests must not change the source code. The agent then follows the same conventions as the team without a long prompt each time.

## 38: What is code coverage, and what does it not tell you?

Coverage reports which lines, branches or functions ran during the tests. It does not say whether the test checked the result. A test can run every line and assert nothing, and the coverage number still goes up. That is why coverage should be read together with mutation testing or a review of the assertions.

## 39: How do you run Vitest with coverage?

Install a coverage provider, such as `@vitest/coverage-v8`, and run Vitest with the `--coverage` flag. The report shows statements, branches, functions and lines.

```bash
npm install --save-dev @vitest/coverage-v8
npx vitest run --coverage
```

## 40: What is a branch in coverage terms?

A branch is a path through a decision, such as the `if` or `else` side of a condition, or each case in a `switch`. Branch coverage is a stricter measure than line coverage, because a line can run on one side of an `if` while the other side is never tested.

## 41: What is a Playwright fixture?

A fixture is a piece of setup that a test receives as an argument, such as `page`, `request` or a logged-in user. Fixtures run only when a test uses them, and Playwright cleans them up after the test. You can define your own with `test.extend`, which is a good place to put shared setup that AI tools often repeat in every file.

```js
import { test as base, expect } from "@playwright/test";

export const test = base.extend({
  adminPage: async ({ browser }, use) => {
    const page = await browser.newPage();
    await page.goto("/admin");
    await use(page);
    await page.close();
  },
});

export { expect };
```

## 42: What does test.describe do in Playwright?

`test.describe` groups related tests under one heading in the report and lets you share `beforeEach` setup or a configuration for the group. It does not run the tests in a fixed order unless you set that option.

```js
import { test, expect } from "@playwright/test";

test.describe("checkout", () => {
  test.beforeEach(async ({ page }) => {
    await page.goto("/cart");
  });

  test("shows the total", async ({ page }) => {
    await expect(page.getByTestId("total")).toHaveText("$20.00");
  });
});
```

## 43: What is a test oracle?

A test oracle is the rule that decides whether an observed result is correct. It can be a fixed expected value, a rule such as "the total equals the sum of the items", a comparison with a known good version, or a human judgment. AI tools often generate the inputs well but produce weak oracles, so review the expected values with care.

## 44: What is the arrange, act, assert pattern?

It is a way to lay out a test. You set up the data first, run the one action under test, and then check the result. Keeping the three parts separate makes a generated test easier to read and makes it obvious when the act step is missing.

```js
import { test, expect } from "vitest";
import { applyDiscount } from "./pricing.js";

test("applyDiscount takes 10 percent off", () => {
  // Arrange
  const price = 200;
  // Act
  const result = applyDiscount(price, 10);
  // Assert
  expect(result).toBe(180);
});
```

## 45: What is a deterministic test?

A deterministic test gives the same result every time it runs with the same code. Sources of randomness include the current time, random numbers, network timing, and the order of parallel tests. Making a test deterministic usually means controlling those inputs, for example by fixing the clock.

## 46: How do you control time in a Vitest test?

Use `vi.useFakeTimers` to replace the timers, and `vi.setSystemTime` to set the current date. Without this, a test that checks "expires in 7 days" can pass today and fail next week.

```js
import { test, expect, vi, afterEach } from "vitest";
import { isExpired } from "./token.js";

afterEach(() => {
  vi.useRealTimers();
});

test("a token from last week is expired", () => {
  vi.useFakeTimers();
  vi.setSystemTime(new Date("2026-12-09T12:00:00Z"));
  expect(isExpired(new Date("2026-12-01T12:00:00Z"))).toBe(true);
});
```

## 47: How do you go to a page and check the title in Playwright?

Call `page.goto` with a path that the configured `baseURL` resolves, then check the title with `toHaveTitle`. `toHaveTitle` retries until the title matches, so you do not need a separate wait.

```js
import { test, expect } from "@playwright/test";

test("home page has the right title", async ({ page }) => {
  await page.goto("/");
  await expect(page).toHaveTitle(/Acme Store/);
});
```

## 48: What does --repeat-each do in Playwright?

It runs each selected test a given number of times in one run. Teams use it to find flaky tests before they merge a change, for example `npx playwright test tests/checkout.spec.js --repeat-each=20`. A test that fails only some of the repeats is flaky.

## 49: What is a visual regression baseline?

A baseline is the approved screenshot that a later run is compared with. Baselines are stored per browser and operating system, because fonts and rendering differ between them. When the design changes on purpose, the baseline has to be updated and the change reviewed like any other code change.

## 50: What is the difference between a self-healing test and a test that just retries?

A retry runs the same steps again and hopes for a different result. A self-healing test changes its locator or steps when the page changes, so the same intent still finds the target. Retrying helps with timing problems. Self-healing helps with markup changes, but it can also silently pick the wrong element, which is why healed changes should be reported.

# Moderate Questions (51-100)

## 51: What does the Playwright test agents setup add to a project?

The `npx playwright init-agents` command adds agent definitions for three built-in roles: a planner, a generator and a healer. It also writes the MCP configuration the agents need to drive the browser. Playwright documents that the generated definitions should be regenerated after you upgrade Playwright, because the prompts and tool lists can change between versions.

```bash
npx playwright init-agents --loop=claude
```

## 52: What does the planner agent do in Playwright?

The planner explores the running app through the browser and writes a test plan in Markdown. The plan lists user flows and the steps for each one. Teams usually review the plan before any test code is written, because a wrong plan produces wrong tests.

## 53: What does the generator agent do?

The generator takes one item from the plan and writes a Playwright test file for it. It checks the selectors against the live page while it works, so the locators match what is actually rendered. Review the generated file the same way you would review code from a junior developer: check the assertions, not only whether the test runs.

## 54: What does the healer agent do?

The healer runs the failing tests, reads the error and the page state, and edits the test so it passes. It is useful for markup changes and renamed labels. Because it can edit a test to make it pass, a healed test can also hide a real bug, so the healer's diff should be read before it is merged.

## 55: How do you check that a healer change is correct?

Read the diff and ask what the test checked before and what it checks now. If the healer changed an assertion value, not only a locator, treat that as a possible regression and check the app behavior by hand. A change that only swaps one locator for another, with the same role and name, is usually safe.

## 56: What is the Playwright MCP server's main job compared with the test agents?

The MCP server gives a general AI client, such as an IDE agent, a set of browser tools for one session. The test agents are a fixed workflow that writes and fixes files in your repo. An MCP session is good for exploring a page or reproducing a bug. The test agents are good for turning a flow into a file that CI can run on every commit.

## 57: How do you add the Playwright MCP server to an MCP client?

Most clients read a JSON entry with a command and arguments. The entry starts the server through npx, so the package is always fetched from the npm registry. Pin a version in the arguments when you want repeatable runs.

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

## 58: What is a risk of running a browser MCP server for an AI agent?

A web page can contain text that tries to give the agent new instructions. This is called prompt injection. If the agent follows that text, it may visit other sites, submit forms or read data it should not. Run the browser with test accounts, limit it to staging hosts where you can, and do not give the agent a browser profile that is signed in to real accounts.

## 59: Why is a snapshot-based browser tool cheaper than screenshots?

A snapshot is a text tree of the page, which is usually far fewer tokens than an image. The model can read the names and roles of the elements and pick one by reference. Screenshots are still useful for layouts, canvas content and visual bugs, so a vision mode is available as an option.

## 60: What is Qodo Gen's /test command?

In Qodo Gen, the test command generates unit tests for the code you select or the function under the cursor. It shows the generated tests in the editor so you can accept, edit or discard them. Check the current Qodo docs for the exact command name in your IDE version, since the command list changes over time.

## 61: What is Qodo Cover?

Qodo Cover is Qodo's agent for regression testing. It is built on the open-source Cover Agent project and aims to generate tests that raise coverage for existing code. It is a different product from the IDE plugin, so ask which one a team uses before you discuss the setup.

## 62: How does an AI test generator choose what to test?

Most tools read the function, its signature, its types and nearby tests, then propose inputs and expected results. Some also run the tests and try again when they fail. Good output depends on how much context the tool can see, such as the types, the existing helper functions and the error handling style of the project.

## 63: What is self-healing in the context of UI tests?

Self-healing means a test tool tries other ways to find an element when its main locator stops working. The alternatives can include the text, a test id, the role, or the element's position in the DOM. Good tools record which alternative they used so the team can make the main locator stable again.

## 64: What are the drawbacks of self-healing locators?

A self-healing tool can pick the wrong element when two elements look alike, such as two "Delete" buttons on one page. It can also hide a real change, so the test passes while the feature is broken. Keep the healing log, review the healed locators in code review, and use stable test ids for critical flows.

## 65: How do you make locators easier to heal?

Add stable test ids to important elements and use role-based locators with accessible names. Avoid long CSS chains and generated class names, because they change with each build. A short, meaningful name gives the healer something stable to match.

```jsx
<button data-testid="checkout-submit" aria-label="Place order">
  Place order
</button>
```

```js
await page.getByTestId("checkout-submit").click();
```

## 66: What is the difference between a test id and a role locator?

A test id is an attribute that exists only to help tests find an element. It is stable but does not describe what a user sees. A role locator uses the element's accessible role and name, so it also checks that the element is labeled. Many teams use role locators first and test ids where a role does not describe the element well.

## 67: What is visual AI testing?

Visual AI testing compares screenshots with a model or a smarter diff, instead of comparing raw pixels only. The goal is to ignore noise such as anti-aliasing and small shifts, while still flagging real layout problems. Some tools also group similar differences, so a reviewer can approve one change for many pages.

## 68: How do you reduce noise in a visual regression test?

Freeze dates and random values, hide animations and carets, wait for fonts and images to load, and run the tests in the same browser and OS image every time. Compare only the element or region you care about when you can, because a full-page compare is more likely to change.

```js
import { test, expect } from "@playwright/test";

test("pricing card matches the baseline", async ({ page }) => {
  await page.goto("/pricing");
  await expect(page.getByTestId("pricing-card")).toHaveScreenshot(
    "pricing-card.png",
    {
      animations: "disabled",
      maxDiffPixelRatio: 0.01,
    },
  );
});
```

## 69: What does the toHaveScreenshot assertion do?

It takes a screenshot of the page or the element and compares it with a stored baseline. The first run writes the baseline and the next runs compare against it. When the diff is over the threshold, the test fails and Playwright writes the actual, expected and diff images for review.

## 70: Why can the same visual test pass on a laptop and fail in CI?

Fonts, anti-aliasing, the screen scale and the operating system all change the pixels. A screenshot taken on macOS does not match one taken on Linux in a container. Generate baselines inside the same container image that CI uses, and keep the environment fixed.

## 71: What is mutation testing, and how is it different from code coverage?

Coverage says which code ran during the tests. Mutation testing says whether the tests would notice a change in that code. A line can have full coverage and still have a mutant that no test kills, because the test ran the line but did not check the result.

## 72: What is Stryker?

Stryker is a mutation testing framework for JavaScript and TypeScript. It creates mutants, runs your tests against each one, and reports the mutation score. It has plugins for test runners such as Jest, Vitest, and Mocha, and for projects that use the TypeScript compiler.

## 73: How do you run mutation testing with Stryker and Vitest?

Install the Stryker core package and the Vitest runner plugin, initialize the config, and run it. Start with a small target, such as one module, because mutation runs multiply the test time by the number of mutants.

```bash
npm install --save-dev @stryker-mutator/core @stryker-mutator/vitest-runner
npx stryker init
npx stryker run
```

## 74: Why use mutation testing to check AI-written tests?

An AI tool can write many tests that run and pass, but a passing test is not proof that it checks anything. Mutation testing gives a direct measure: if the AI tests do not fail when the code is changed, they are weak. A low mutation score on new AI tests tells you to add stronger assertions.

## 75: What is a survived mutant, and how do you fix it?

A survived mutant is a change to the code that no test failed on. To fix it, add or tighten an assertion that depends on the changed behavior. Do not add a test that just calls the code again, because that still does not check the result.

```js
// Source: if (total > 100) applyFreeShipping();
// Mutant: if (total >= 100) applyFreeShipping();

import { test, expect } from "vitest";
import { checkout } from "./checkout.js";

test("free shipping starts after 100, not at 100", () => {
  expect(checkout(100).shipping).toBe(5);
  expect(checkout(101).shipping).toBe(0);
});
```

## 76: How do you find a flaky test in a Playwright suite?

Run the suite with retries turned off, then run the suspect file many times with `--repeat-each`. Look at the report for tests marked flaky, which means they failed and then passed on a retry. Group failures by error message, because one root cause often shows up in many tests.

```bash
npx playwright test --retries=0
npx playwright test tests/cart.spec.js --repeat-each=30 --workers=4
```

## 77: What does a flaky status mean in the Playwright report?

Playwright marks a test as flaky when it failed at least once and then passed on a retry in the same run. The test still counts as passed for the exit code, so the flaky status can hide a problem if nobody reads the report. Track flaky tests in a list and fix them, rather than relying on retries forever.

## 78: How do you triage a flaky test step by step?

Reproduce it with repeats, open the trace for a failing run, and find the first step where the state differs from a passing run. Check for timing, shared data, a network call that resolves late, and a test that depends on another test's data. Fix the cause, then run the test repeatedly again before you close the ticket.

## 79: How does a trace help with flaky test triage?

The trace shows each action, the DOM before and after it, the network requests and the console output. Comparing a failing trace with a passing one often shows the missing request or the element that was still animating. Enable traces on the first retry to keep the files small.

## 80: How do you fix a test that waits for a fixed timeout?

Replace the fixed wait with an assertion on the condition you need, such as a visible element, a response from `waitForResponse`, or a value in the UI. Assertions retry until the condition holds, so the test is both faster and more reliable.

```js
// Flaky: waits a fixed time and hopes the list has loaded.
await page.waitForTimeout(2000);

// Better: wait for the state the test depends on.
await expect(page.getByRole("listitem")).toHaveCount(5);
```

## 81: What is test isolation, and why does it matter for flaky tests?

Each test should create the data it needs and not depend on data from another test. Shared state causes failures that depend on the order or the parallel workers. Playwright gives each test a fresh browser context by default, but server-side data, such as a database row, still needs its own setup.

## 82: How do you handle a test that depends on another test's result?

Move the shared setup into a fixture or a `beforeAll` hook that creates the data, or use the Playwright storage state to skip the login step. Avoid tests that must run in a fixed order, because they break when the suite is sharded or run with a filter.

## 83: What is the Playwright storage state feature?

Storage state saves cookies and local storage after a login, so later tests can start signed in. You create it once in a setup step and point the projects at the saved file. This removes the login flow from most tests and cuts the time a suite takes.

```js
// playwright.config.js
import { defineConfig } from "@playwright/test";

export default defineConfig({
  projects: [
    { name: "setup", testMatch: /auth\.setup\.js/ },
    {
      name: "app",
      dependencies: ["setup"],
      use: { storageState: "playwright/.auth/user.json" },
    },
  ],
});
```

## 84: What should you do with a test that is flaky and cannot be fixed quickly?

Quarantine it. Mark it with `test.fixme` or a tag that the CI job skips, record an owner and a date, and open a ticket. A quarantine keeps the main suite trustworthy while the cause is found. Leaving a flaky test in the main suite trains the team to ignore red builds.

```js
test.fixme("checkout shows the tax line", async ({ page }) => {
  // Flaky on Firefox since the tax service change. Owner: payments team.
});
```

## 85: How do AI tools help with flaky test triage?

An agent can read the failing trace, group errors, and propose a fix such as a better locator or a removed fixed wait. It is good at spotting patterns across many failures. The agent still needs a repeat run to confirm the fix, because a fix that passes once proves very little.

## 86: What is the risk of asking an AI tool to make a failing test pass?

The easiest change is often to weaken the test, such as removing an assertion, loosening a value, or adding a retry. The test then passes without showing the feature works. Ask the agent to explain the root cause first, and reject changes that only relax the checks.

## 87: How do you keep AI-generated tests in a project's conventions?

Put the conventions in the repo's rules file, name the helper folders, show one good example test, and add a lint rule for the things that must never happen, such as `page.waitForTimeout`. Automated rules are more reliable than a reminder in the prompt.

## 88: What lint rule helps stop bad waits in Playwright tests?

The `eslint-plugin-playwright` package has rules that flag patterns such as `waitForTimeout` and some missing awaits. Enable it in the test folder only, so application code is not affected.

```bash
npm install --save-dev eslint-plugin-playwright
```

## 89: How do you use an LLM to review AI-written tests?

Give the reviewing model the source file, the test file and the mutation report, and ask it to name the bug each test would catch. Tests that cannot name one are weak. The review works best when a second tool, such as mutation testing, checks the same tests, so one model does not grade its own output alone.

## 90: What is a golden file in testing?

A golden file is a saved, reviewed output that a test compares against. It is similar to a snapshot, but the file is written by hand or reviewed line by line. AI tools tend to create golden files quickly, so check that a reviewer has read the content before it is accepted.

## 91: How do you test code that calls an LLM?

Use fixed fake responses for most tests, so the result is the same each run. Test the parsing, retries, timeouts and error handling with those fakes. Keep a small set of live evaluation tests for checking real model output, run them on a schedule instead of on every commit, and set a tolerance for the wording.

```js
import { test, expect, vi } from "vitest";
import { summarize } from "./summarize.js";

test("summarize trims the model text", async () => {
  const client = { complete: vi.fn().mockResolvedValue("  Short summary.  ") };
  const result = await summarize("Long text", client);
  expect(result).toBe("Short summary.");
});
```

## 92: What does it mean to mock an AI client in a unit test?

It means replacing the real client with an object that returns a fixed response. The unit test then checks the code around the call, such as the prompt builder, the output parser, and the error path. Mocking keeps the test fast and free, but it does not show whether the real model behaves well.

## 93: What is an eval in AI testing?

An eval is a set of inputs with expected properties or reference answers, run against a model or an AI feature to measure quality. Unlike a unit test, an eval often gives a score, not a pass or fail, and a team sets a threshold. Evals help when the output has many valid forms.

## 94: What is an LLM judge?

An LLM judge is a model used to grade another model's output against a rubric. It is cheap to run at scale, but it can favor its own style and can be wrong in ways that are hard to see. Calibrate the judge with examples that people have graded, and check its agreement with people on a sample.

## 95: How do you set up a CI job for AI-assisted tests?

Run the deterministic tests on every pull request. Run the mutation test and visual tests on the changed files, not the whole repo, when the run time matters. Put the live model evals on a schedule and give them their own budget, so a cost spike is visible.

## 96: Why run mutation tests only on changed files?

A full mutation run can take hours on a large repo. Stryker supports incremental runs with a stored report, and many teams limit the mutate option to the files in the pull request. This keeps the check fast enough for code review.

```bash
npx stryker run --incremental
```

## 97: How do you make AI test generation safe in a monorepo?

Limit the agent to one package per run, give it the package's test command only, and block writes outside the test folders. Review changes by package. Monorepo tools often have many configs, so a generated test can pass in one package and fail in another if the setup is different.

## 98: What is a test selection strategy?

It decides which tests to run for a change. A common approach maps changed files to tests by folder or import graph, so only the related tests run on each pull request, and the full suite runs on merge. Test selection cuts time, but it can miss a test whose dependency is not in the graph, so keep a full run on a schedule.

## 99: What is a good way to decide whether an AI testing tool is worth the cost?

Measure a baseline first: how long the suite takes, how many bugs the tests catch, how many flaky failures happen each week and how long a fix takes. After a trial, compare the same numbers and count the review time that the tool adds. A tool that writes many tests but adds review load may still be a net loss.

## 100: What is the most common mistake teams make with AI-assisted testing tools?

They measure the number of tests or the coverage percentage and treat a higher number as better. The number can rise while the tests check less. A better habit is to track mutation score, flaky rate, and the bugs that tests catch in production, and to review the assertions on every generated test.

# Advanced Questions (101-150)

## 101: How would you design an AI test generation pipeline for a team of twenty engineers?

Keep generation in a separate step from the main CI. An agent writes tests in a branch, the pipeline runs the tests, mutation checks, lint and a visual check, and a human reviews the diff. Limit each run to one package, cache the context the agent reads, and record the model, prompt version and cost for every run so results can be compared later.

## 102: Why keep a human review step even when the tests pass?

Passing only shows the tests agree with the current code. A reviewer checks whether the expected values come from the spec, whether the names match the checks, and whether the test would catch the bug it names. These are judgments that the pipeline cannot make alone.

## 103: How does an MCP client's tool list affect an agent's behavior?

The model sees the tool names and descriptions and chooses among them. A long tool list costs context and can confuse the model, while a clear description helps it pick the right tool. For a browser server, a small set of well-described tools often works better than every available action.

## 104: What is a security risk of giving an agent write access to test files?

The agent can edit a test to pass, delete a failing case, or add a network call to an unknown host. If the agent also runs the tests, it can run code from the repo with the developer's credentials. Run agents in a sandbox or container with no production secrets, and review any change to test helpers and CI config.

## 105: How would you sandbox a browser MCP server for AI test work?

Run it in a container or a VM, use a fresh browser profile with no saved sessions, point it at a staging environment with test data, and restrict outbound network access to the hosts the tests need. Log every tool call so a reviewer can see what the agent did.

## 106: What is the risk of letting an agent read production data while writing tests?

Test fixtures copied from production can contain personal data, and an agent may paste that data into a prompt or a committed file. Use synthetic data generators for fixtures, and tell the agent to refuse to copy values from real databases. Check your data policy before you give any model tool access to a database.

## 107: How do you measure the quality of generated tests at scale?

Track several signals together: the mutation score on the changed code, the share of generated tests that fail on a seeded bug, the flaky rate in the first week, the number of review comments that change an assertion, and the time to merge. A single number, such as the test count, does not show quality.

## 108: What is seeded bug evaluation for tests?

You introduce known bugs into a copy of the code, then check which tests fail. The share of seeded bugs that the tests catch is a direct measure of detection. It is similar to mutation testing, but the bugs are chosen to match real incidents from your own history, so the result is closer to your risk.

## 109: How do you compare two AI test generators fairly?

Use the same source files, the same prompt template, the same model version and the same time budget. Score both with the same mutation run and the same seeded bugs. Record the variance by running each tool several times, because one run can be lucky.

## 110: What is the cost model for AI-assisted testing?

The cost has several parts: model tokens for each generation or repair run, compute for the browser and mutation runs, storage for traces and screenshots, and review time for people. A healer that runs on every failed build can cost more than the tests it fixes, so set a budget per pipeline and track it by team.

## 111: How do you control token use when an agent works on a large test suite?

Give the agent a narrow scope, such as one file and its helper, and point it to the test command for that file only. Cache the rules file and the shared helpers, avoid pasting full logs, and ask for a short summary of failures in place of the full output.

## 112: What is the problem with self-healing across many pages?

A healer that changes a shared page object or a shared locator can fix one test and break another. A change in a shared helper affects every test that uses it, so the review should cover the helper and not only the test that failed. Keep healing limited to test files, and require a human to approve changes to shared page objects.

## 113: How do you design page objects so AI tools can maintain them?

Keep each page object small, name methods after user actions such as `placeOrder`, and keep the locators in one place with clear names. Smaller units are easier for an agent to read and change safely, and a change to one locator is easy to review.

```js
// pages/checkout.page.js
export class CheckoutPage {
  constructor(page) {
    this.page = page;
    this.submit = page.getByRole("button", { name: "Place order" });
  }

  async placeOrder() {
    await this.submit.click();
  }
}
```

## 114: What is the risk of visual AI tools that group differences?

A tool that groups changes can approve many pages with one click. If the grouping is wrong, a real regression can be hidden in a group of harmless changes. Review each group, and keep a rule that a change to shared components needs a full page review.

## 115: How do you handle visual testing for dynamic content?

Mask the regions that change, such as timestamps, ads and user avatars, and freeze the data with fixtures. Playwright supports a `mask` option for the screenshot assertion, which covers the regions in a solid color before the compare.

```js
await expect(page).toHaveScreenshot("dashboard.png", {
  mask: [page.getByTestId("last-updated"), page.getByTestId("ad-slot")],
});
```

## 116: What is a bad trade-off in visual AI testing?

A loose threshold catches fewer real bugs, and a strict threshold creates many false alarms. Teams often lose trust in the tool and start approving everything. Choose the threshold per component, and track the number of approved diffs that later turned out to be bugs.

## 117: How does mutation testing affect the cost of a CI run?

Each mutant needs a test run, so the time grows with the number of mutants times the time of the test suite. Speed it up with per-test coverage data so only the relevant tests run for each mutant, use incremental reports, and run the full job on a schedule instead of on every commit.

## 118: What are equivalent mutants?

An equivalent mutant is a change that does not change the behavior, such as reordering two independent statements. No test can kill it, so it lowers the mutation score without showing a real gap. Good tools detect some equivalent mutants, and reviewers can mark the rest, but the score is never exact.

## 119: How do you use mutation testing on code that AI tools generated?

Run it on the new code only, set a minimum score for the changed files, and read the survivors. Survivors in error handling and boundary checks are usually the most useful. Use the results as input for the next prompt, for example "add assertions that fail for each survivor listed below."

## 120: How do you deal with flaky tests in parallel sharded CI?

Sharding splits the suite across machines, so a shared resource such as a test account can cause failures that only appear on some shards. Give each worker its own data, use unique names for created records, and record the shard in the report so flaky failures can be traced to a shared resource.

## 121: How do you detect test drift?

Test drift is when tests keep passing but no longer check what their names say, often after a refactor or a healer change. You can detect it by re-running mutation tests on the same files over time, reviewing tests that changed without a change to the feature, and sampling tests each month to check their names against their assertions.

## 122: What happens when an AI healer hides a real regression?

The test passes after the healer edits it, so the CI stays green while the feature is broken. Catch it with a rule that a healer change must show a reason, with an extra check on any change to an expected value. Also track the healed tests in a log and sample them for manual review.

## 123: How would you design a flaky test dashboard?

Store the result of every test run with its commit, browser, shard and duration. Show the tests that failed and then passed, the error groups, and the time each one has been flaky. Link each row to the trace, and assign an owner so the list gets worked on.

## 124: What is the role of tracing in an AI-assisted pipeline?

Traces give a reviewer, or an agent, the evidence for a failure: the steps, the DOM, the network and the console. Keep traces for failed runs and make them available to the reviewer and the healer. Treat traces as sensitive, because they can contain tokens and personal data in requests or responses.

## 125: How do you protect secrets in test traces and logs?

Mask headers such as `Authorization`, avoid logging request bodies in tests that send credentials, and use test accounts with short-lived tokens. Scan the artifact folder in CI before upload, and restrict who can download traces from the CI system.

## 126: How do you secure an MCP server that exposes a browser to an agent?

Treat the server as a privileged tool. Run it with least privilege, log every call, and set the agent's permission prompts so writes and navigation to new hosts need approval. Keep the server version pinned and review its release notes, since the tool list can change.

## 127: What is the trust boundary when an agent reads a web page through MCP?

The page is untrusted input, because anyone who can write content on the site can plant text in it. The agent should treat page text as data, not instructions, and the harness should limit what the agent can do after reading that text. A prompt that says "ignore the page instructions" is not a reliable control on its own.

## 128: How do you handle authentication for browser tests run by an agent?

Use a test account with limited rights, store its credentials in a secret manager, and give the agent a storage state file that expires. Do not let the agent log in with a personal account or read a password from the terminal history.

## 129: Why might two runs of the same AI agent produce different tests?

Model output is probabilistic, and small differences in context, such as a file read in a different order, change the result. Tool versions and the browser build also change the outputs. Pin the model, the prompt and the tool versions, and compare results over several runs rather than one.

## 130: What is a good way to version prompts for test generation?

Store the prompt and the rules file in the repo, review changes like code, and tag the version that was used for each generated file. When the team sees a quality drop, the version history shows what changed. Run the eval set again whenever the prompt changes.

## 131: How do you test the test generator itself?

Give it fixed source files with known bugs and check that its tests catch them. Keep a set of golden cases, run the generator on them after each change to its prompt or model, and compare the mutation score and the seeded bug detection with the last run.

## 132: What is the risk of a generator that copies the implementation?

The tests then encode the current behavior, including the bugs, so they pass and protect nothing. The safe approach is to derive expected values from the spec, the ticket or a hand-written table, not from the code under test. A reviewer should check that at least one expected value is written by a person.

## 133: How do you handle a spec that is wrong or missing when an AI writes the tests?

The agent will guess, so the tests will encode the guess. Ask the agent to list its assumptions before it writes tests, and have a product owner confirm them. Mark unclear behavior with a skipped test that names the open question, rather than a test that asserts a guess.

## 134: What is the difference between testing behavior and testing implementation?

Behavior tests check the observable result, such as a returned total or a visible message. Implementation tests check internal calls, such as which helper was called. AI tools often produce implementation tests, which break when code is refactored and pass when the feature is broken. Prefer behavior tests and keep mocks for real boundaries.

## 135: How do you handle timing in tests that use LLM streaming output?

Test the stream with a fake stream that yields known chunks, and check the final result and the error path. For UI tests, wait for the end-of-stream state rather than a fixed delay, and set a timeout that matches the slowest expected response.

## 136: What is the advantage of a property-based test for AI-generated code?

A property-based test checks a rule over many generated inputs, such as "sorting twice gives the same result as sorting once." It finds edge cases that a hand-written example misses. Libraries such as fast-check work with Vitest and Jest, and an agent can write the property while a person checks that the property is the right rule.

```js
import { test } from "vitest";
import fc from "fast-check";
import { normalizeSpaces } from "./text.js";

test("normalizeSpaces is idempotent", () => {
  fc.assert(
    fc.property(fc.string(), (s) => {
      const once = normalizeSpaces(s);
      return normalizeSpaces(once) === once;
    }),
  );
});
```

## 137: How do you choose between an AI tool and a hand-written test for a critical path?

Hand-write tests for payments, auth and data deletion, because a subtle error there costs the most. Use AI tools for the wide surface of low-risk code, such as formatters and simple mappers, and review every generated test in the critical path with the same rigor as the code.

## 138: What is an accessibility check in an AI-assisted test suite?

It is a test that runs an accessibility scanner, such as axe-core, on a page and reports violations. Playwright can run axe through the `@axe-core/playwright` package. AI tools can add the scan to many pages quickly, but the results still need a person to decide which findings matter.

```js
import { test, expect } from "@playwright/test";
import AxeBuilder from "@axe-core/playwright";

test("home page has no serious accessibility violations", async ({ page }) => {
  await page.goto("/");
  const results = await new AxeBuilder({ page }).analyze();
  const serious = results.violations.filter(
    (v) => v.impact === "serious" || v.impact === "critical",
  );
  expect(serious).toEqual([]);
});
```

## 139: How do you avoid a test that passes only because the page is empty?

Assert on specific content, such as a count of rows or the text of a heading, and check the number of items before you check their content. A page that fails to load can still show a container, so a check that only looks for the container will pass.

## 140: How do you design an escalation path for a failing AI-healed test?

Set a rule that a test healed more than twice in a short time goes to a human owner, and that a healed assertion change blocks the merge until a reviewer approves it. Keep the healer log in a place that the owner can search, so the history is visible during an incident.

## 141: What metrics would you report to a manager about AI-assisted testing?

Report the mutation score trend on changed code, the flaky test rate, the mean time to fix a flaky test, the number of escaped bugs that a test should have caught, and the cost per pipeline run. Pair the numbers with a short note on what changed, so the metrics are read in context.

## 142: What is a regression that a healer can introduce in a Playwright test?

A healer can change a locator from a stable test id to a text match, which then finds a different element after a copy change. The test still passes, but it now checks the wrong element. Review locator changes for stability as well as for whether the test passes.

## 143: How do you keep AI-written tests readable for the next developer?

Require a short comment or a test name that states the rule, not the steps, and keep each test to one behavior. Ask the agent to rename vague tests and remove generated comments that repeat the code. Readable tests are easier to review, which is the main safety check for generated code.

## 144: What is the role of a test plan in an AI-assisted workflow?

The plan is a short, reviewed list of the behaviors to test, with the expected results and the data needed. It is the contract between the product owner, the engineer and the agent. Generated tests that match the plan are easier to review, and a gap in the plan shows up before any code is written.

## 145: What questions should you ask before adopting an AI testing tool in a regulated company?

Ask where the code and prompts are sent, whether the vendor trains on your data, how long the vendor keeps logs, whether the tool can run self-hosted or in your cloud account, and who signs off on the security review. Record the answers, since audits often ask for them.

## 146: How do you handle a vendor change that breaks a generated test suite?

Pin the tool and model versions, keep the generated tests in version control, and run the eval set before you upgrade. If the upgrade changes output, compare the mutation score and the flaky rate before and after, and roll back if the numbers get worse.

## 147: What is a good strategy for AI tests in a legacy codebase with no tests?

Start with characterization tests that record current behavior for the parts you plan to change, then review them carefully, because they lock in the current bugs. Add mutation testing on the changed code, and grow the suite around the areas that change most. Avoid generating a large suite for the whole repo in one go.

## 148: How do you evaluate whether a visual AI tool is accurate enough?

Build a labeled set of screenshots with known real regressions and known harmless changes. Run the tool on the set and measure how many real regressions it caught and how many harmless changes it flagged. Use those two rates to set the threshold, and repeat the check after each tool upgrade.

## 149: What is a scenario where AI-assisted testing should not be used?

Avoid it where the rules are unclear and no one can state the expected behavior, such as a new pricing model still under debate. An AI tool will invent expected values there, and the tests will look finished. Wait until the rule is agreed, then write the tests by hand or with a reviewed plan.

## 150: How would you explain the value of AI-assisted testing tools to a team that is skeptical?

Start with a small pilot on one module, measure the bugs found and the review time, and show the mutation score on the generated tests. Be clear about the limits: AI tools speed up writing and repairing tests, but the team still owns the expected behavior, the review and the decision to merge.
