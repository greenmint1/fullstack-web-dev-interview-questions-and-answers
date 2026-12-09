# Testing Non-Deterministic AI Features Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about testing features that call large language models, split into three levels: 50 easy, 50 moderate and 50 advanced. The focus is on software testing practice: mocks, recorded fixtures, schema checks, property-based tests, repeated runs and CI budgets. Code examples use JavaScript and Node.js with Vitest, node:test, Zod and fast-check, and the answers assume current Node.js LTS and recent Vitest releases.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why are AI features harder to test than ordinary functions?](#1-why-are-ai-features-harder-to-test-than-ordinary-functions)
- [2: What sources of non-determinism show up in an LLM call?](#2-what-sources-of-non-determinism-show-up-in-an-llm-call)
- [3: What is the difference between a unit test and an eval for an AI feature?](#3-what-is-the-difference-between-a-unit-test-and-an-eval-for-an-ai-feature)
- [4: Why does temperature 0 not guarantee identical output?](#4-why-does-temperature-0-not-guarantee-identical-output)
- [5: What is a seam, and why does it matter for testing?](#5-what-is-a-seam-and-why-does-it-matter-for-testing)
- [6: How do you mock an LLM client in Vitest?](#6-how-do-you-mock-an-llm-client-in-vitest)
- [7: How do you write the same test with node:test?](#7-how-do-you-write-the-same-test-with-nodetest)
- [8: What is the difference between a stub, a fake and a spy?](#8-what-is-the-difference-between-a-stub-a-fake-and-a-spy)
- [9: Why check the structure of model output instead of its exact wording?](#9-why-check-the-structure-of-model-output-instead-of-its-exact-wording)
- [10: How do you define a schema for model output with Zod?](#10-how-do-you-define-a-schema-for-model-output-with-zod)
- [11: What does a schema assertion not catch?](#11-what-does-a-schema-assertion-not-catch)
- [12: What is a fixture in AI testing?](#12-what-is-a-fixture-in-ai-testing)
- [13: What is a recorded (cassette) test?](#13-what-is-a-recorded-cassette-test)
- [14: What are the main risks of recorded fixtures?](#14-what-are-the-main-risks-of-recorded-fixtures)
- [15: How do you keep secrets out of recorded fixtures?](#15-how-do-you-keep-secrets-out-of-recorded-fixtures)
- [16: What is a golden dataset?](#16-what-is-a-golden-dataset)
- [17: What is the difference between exact match and property checks?](#17-what-is-the-difference-between-exact-match-and-property-checks)
- [18: How do you test a prompt template?](#18-how-do-you-test-a-prompt-template)
- [19: What is a snapshot test, and why is it risky for model output?](#19-what-is-a-snapshot-test-and-why-is-it-risky-for-model-output)
- [20: What snapshot pitfalls show up with prompts?](#20-what-snapshot-pitfalls-show-up-with-prompts)
- [21: How do you run live model tests without making CI flaky?](#21-how-do-you-run-live-model-tests-without-making-ci-flaky)
- [22: How do you skip live tests when no API key is set?](#22-how-do-you-skip-live-tests-when-no-api-key-is-set)
- [23: How do you set a timeout for a live model call in a test?](#23-how-do-you-set-a-timeout-for-a-live-model-call-in-a-test)
- [24: How do you test streaming output?](#24-how-do-you-test-streaming-output)
- [25: What is property-based testing, and where does it fit for AI features?](#25-what-is-property-based-testing-and-where-does-it-fit-for-ai-features)
- [26: How do you test a text truncation helper with fast-check?](#26-how-do-you-test-a-text-truncation-helper-with-fast-check)
- [27: What are the three parts of a fast-check property?](#27-what-are-the-three-parts-of-a-fast-check-property)
- [28: How do you test async code with fast-check?](#28-how-do-you-test-async-code-with-fast-check)
- [29: What does shrinking mean in fast-check?](#29-what-does-shrinking-mean-in-fast-check)
- [30: How do you replay a failing fast-check run?](#30-how-do-you-replay-a-failing-fast-check-run)
- [31: How do you test a tool call the model asks for?](#31-how-do-you-test-a-tool-call-the-model-asks-for)
- [32: How do you test that an invalid tool call is not executed?](#32-how-do-you-test-that-an-invalid-tool-call-is-not-executed)
- [33: How do you test that an agent loop stops?](#33-how-do-you-test-that-an-agent-loop-stops)
- [34: How do you test retry logic for rate limits without waiting?](#34-how-do-you-test-retry-logic-for-rate-limits-without-waiting)
- [35: What error paths should an AI feature test cover?](#35-what-error-paths-should-an-ai-feature-test-cover)
- [36: How do you test that malformed JSON from the model is handled?](#36-how-do-you-test-that-malformed-json-from-the-model-is-handled)
- [37: How do you mock fetch in Vitest?](#37-how-do-you-mock-fetch-in-vitest)
- [38: What is a contract test for a provider adapter?](#38-what-is-a-contract-test-for-a-provider-adapter)
- [39: Why should the provider adapter be thin?](#39-why-should-the-provider-adapter-be-thin)
- [40: How do you test that user input stays in the user message?](#40-how-do-you-test-that-user-input-stays-in-the-user-message)
- [41: How do you test that personal data is removed before a prompt is sent?](#41-how-do-you-test-that-personal-data-is-removed-before-a-prompt-is-sent)
- [42: How should you organize test folders for an AI feature?](#42-how-should-you-organize-test-folders-for-an-ai-feature)
- [43: How do you split the test scripts in package.json?](#43-how-do-you-split-the-test-scripts-in-packagejson)
- [44: How do you exclude eval files from the default test run?](#44-how-do-you-exclude-eval-files-from-the-default-test-run)
- [45: What is a flaky test?](#45-what-is-a-flaky-test)
- [46: What is a flakiness budget?](#46-what-is-a-flakiness-budget)
- [47: How do you handle a test that is flaky on purpose, such as a live model test?](#47-how-do-you-handle-a-test-that-is-flaky-on-purpose-such-as-a-live-model-test)
- [48: Why should code under test not call Date.now or Math.random directly?](#48-why-should-code-under-test-not-call-datenow-or-mathrandom-directly)
- [49: How do you create deterministic IDs in tests?](#49-how-do-you-create-deterministic-ids-in-tests)
- [50: What do you check first when an AI test fails in CI but passes locally?](#50-what-do-you-check-first-when-an-ai-test-fails-in-ci-but-passes-locally)

### Moderate Questions (51-100)

- [51: How do you structure an LLM client so tests can swap providers?](#51-how-do-you-structure-an-llm-client-so-tests-can-swap-providers)
- [52: What should a fake LLM client return for a unit test?](#52-what-should-a-fake-llm-client-return-for-a-unit-test)
- [53: How do you test that a prompt contains the right context?](#53-how-do-you-test-that-a-prompt-contains-the-right-context)
- [54: What does the AI SDK provide for mocking models?](#54-what-does-the-ai-sdk-provide-for-mocking-models)
- [55: Why is the AI SDK mock better than mocking fetch?](#55-why-is-the-ai-sdk-mock-better-than-mocking-fetch)
- [56: How do you assert the number of retries after a timeout?](#56-how-do-you-assert-the-number-of-retries-after-a-timeout)
- [57: What is the purpose of expect.any and expect.stringContaining?](#57-what-is-the-purpose-of-expectany-and-expectstringcontaining)
- [58: How do you test a function that calls the model with a temperature setting?](#58-how-do-you-test-a-function-that-calls-the-model-with-a-temperature-setting)
- [59: How do you test structured output with a schema and a fake model?](#59-how-do-you-test-structured-output-with-a-schema-and-a-fake-model)
- [60: What should a schema test check beyond the happy path?](#60-what-should-a-schema-test-check-beyond-the-happy-path)
- [61: How do you use Zod to test a value that might be wrong in several ways?](#61-how-do-you-use-zod-to-test-a-value-that-might-be-wrong-in-several-ways)
- [62: What is a repair step, and how do you test it?](#62-what-is-a-repair-step-and-how-do-you-test-it)
- [63: How do you test a guardrail that blocks unsafe output?](#63-how-do-you-test-a-guardrail-that-blocks-unsafe-output)
- [64: What does a judge model do in a test?](#64-what-does-a-judge-model-do-in-a-test)
- [65: How do you calibrate an LLM judge?](#65-how-do-you-calibrate-an-llm-judge)
- [66: Why run a judge more than once per output?](#66-why-run-a-judge-more-than-once-per-output)
- [67: What is a pass@k style check?](#67-what-is-a-passk-style-check)
- [68: How do you run a test many times to estimate a pass rate?](#68-how-do-you-run-a-test-many-times-to-estimate-a-pass-rate)
- [69: Why is 20 runs at 90 percent a weak test?](#69-why-is-20-runs-at-90-percent-a-weak-test)
- [70: What is a confidence interval and why does it matter for eval pass rates?](#70-what-is-a-confidence-interval-and-why-does-it-matter-for-eval-pass-rates)
- [71: How do you compare two prompt versions fairly?](#71-how-do-you-compare-two-prompt-versions-fairly)
- [72: What is a regression test for an AI feature?](#72-what-is-a-regression-test-for-an-ai-feature)
- [73: What is the difference between a smoke test and an eval?](#73-what-is-the-difference-between-a-smoke-test-and-an-eval)
- [74: How do you test a RAG pipeline without a live model?](#74-how-do-you-test-a-rag-pipeline-without-a-live-model)
- [75: How do you test a retriever's ranking?](#75-how-do-you-test-a-retrievers-ranking)
- [76: How do you test an embedding model without calling a provider?](#76-how-do-you-test-an-embedding-model-without-calling-a-provider)
- [77: How do you test cost and token budget logic?](#77-how-do-you-test-cost-and-token-budget-logic)
- [78: How do you test a caching layer for model responses?](#78-how-do-you-test-a-caching-layer-for-model-responses)
- [79: What should a cache key for a model call include?](#79-what-should-a-cache-key-for-a-model-call-include)
- [80: How do you test an async queue that calls the model?](#80-how-do-you-test-an-async-queue-that-calls-the-model)
- [81: How do you test a concurrency limit on model calls?](#81-how-do-you-test-a-concurrency-limit-on-model-calls)
- [82: What is a deferred promise and why is it useful in these tests?](#82-what-is-a-deferred-promise-and-why-is-it-useful-in-these-tests)
- [83: How do you test cancellation of a streaming response?](#83-how-do-you-test-cancellation-of-a-streaming-response)
- [84: How do you test a timeout that uses AbortSignal.timeout?](#84-how-do-you-test-a-timeout-that-uses-abortsignaltimeout)
- [85: What is the value of testing with fake timers for AI features?](#85-what-is-the-value-of-testing-with-fake-timers-for-ai-features)
- [86: How do you test that a stream is shown to the user in order?](#86-how-do-you-test-that-a-stream-is-shown-to-the-user-in-order)
- [87: How do you test a UI that shows a streamed answer in React?](#87-how-do-you-test-a-ui-that-shows-a-streamed-answer-in-react)
- [88: Why are fixed sleeps a bad idea in AI tests?](#88-why-are-fixed-sleeps-a-bad-idea-in-ai-tests)
- [89: What is a golden output test, and when is it useful?](#89-what-is-a-golden-output-test-and-when-is-it-useful)
- [90: How do you update golden files safely?](#90-how-do-you-update-golden-files-safely)
- [91: How do you test a tool-using agent with a scripted model?](#91-how-do-you-test-a-tool-using-agent-with-a-scripted-model)
- [92: How do you test that an agent does not loop forever on a bad tool result?](#92-how-do-you-test-that-an-agent-does-not-loop-forever-on-a-bad-tool-result)
- [93: What does a test for tool arguments look like?](#93-what-does-a-test-for-tool-arguments-look-like)
- [94: How do you test a prompt injection defense?](#94-how-do-you-test-a-prompt-injection-defense)
- [95: What is the difference between testing a prompt and testing a model?](#95-what-is-the-difference-between-testing-a-prompt-and-testing-a-model)
- [96: How do you test that a feature handles an empty model response?](#96-how-do-you-test-that-a-feature-handles-an-empty-model-response)
- [97: How do you test a refusal from the model?](#97-how-do-you-test-a-refusal-from-the-model)
- [98: What should a test for a rate limit error check?](#98-what-should-a-test-for-a-rate-limit-error-check)
- [99: How do you set a flakiness budget for a live eval suite in CI?](#99-how-do-you-set-a-flakiness-budget-for-a-live-eval-suite-in-ci)
- [100: What belongs in a CI pipeline for an AI feature?](#100-what-belongs-in-a-ci-pipeline-for-an-ai-feature)

### Advanced Questions (101-150)

- [101: How do you design a test strategy for an AI feature with several non-deterministic steps?](#101-how-do-you-design-a-test-strategy-for-an-ai-feature-with-several-non-deterministic-steps)
- [102: How do you choose between a recorded fixture and a live call for an integration test?](#102-how-do-you-choose-between-a-recorded-fixture-and-a-live-call-for-an-integration-test)
- [103: How would you design a record and replay layer for LLM calls?](#103-how-would-you-design-a-record-and-replay-layer-for-llm-calls)
- [104: What goes wrong when a recording key includes the full prompt with a timestamp?](#104-what-goes-wrong-when-a-recording-key-includes-the-full-prompt-with-a-timestamp)
- [105: How do you handle a provider change in model behavior that breaks recordings?](#105-how-do-you-handle-a-provider-change-in-model-behavior-that-breaks-recordings)
- [106: How do you test a prompt change against a fixed model version?](#106-how-do-you-test-a-prompt-change-against-a-fixed-model-version)
- [107: What is a canary eval, and how is it different from a regular eval?](#107-what-is-a-canary-eval-and-how-is-it-different-from-a-regular-eval)
- [108: How do you design a flakiness budget that accounts for model variance?](#108-how-do-you-design-a-flakiness-budget-that-accounts-for-model-variance)
- [109: How do you detect a flaky test in a live eval suite?](#109-how-do-you-detect-a-flaky-test-in-a-live-eval-suite)
- [110: How do you separate grader noise from model noise?](#110-how-do-you-separate-grader-noise-from-model-noise)
- [111: What does promptfoo add to AI testing?](#111-what-does-promptfoo-add-to-ai-testing)
- [112: How do you combine Vitest and promptfoo in one repo?](#112-how-do-you-combine-vitest-and-promptfoo-in-one-repo)
- [113: How do you write a model graded assertion without making it the only check?](#113-how-do-you-write-a-model-graded-assertion-without-making-it-the-only-check)
- [114: How do you test a model graded check for bias toward its own output style?](#114-how-do-you-test-a-model-graded-check-for-bias-toward-its-own-output-style)
- [115: How do you use fast-check for stateful AI components?](#115-how-do-you-use-fast-check-for-stateful-ai-components)
- [116: How do you write a fast-check property for a prompt template that must never leak secrets?](#116-how-do-you-write-a-fast-check-property-for-a-prompt-template-that-must-never-leak-secrets)
- [117: How do you make property tests fast enough for CI?](#117-how-do-you-make-property-tests-fast-enough-for-ci)
- [118: How do you test idempotency of an AI write operation?](#118-how-do-you-test-idempotency-of-an-ai-write-operation)
- [119: How do you test that a retry after a timeout does not duplicate a side effect?](#119-how-do-you-test-that-a-retry-after-a-timeout-does-not-duplicate-a-side-effect)
- [120: How would you test a streaming pipeline with backpressure?](#120-how-would-you-test-a-streaming-pipeline-with-backpressure)
- [121: How do you test a Node.js stream pipeline that calls the model per chunk?](#121-how-do-you-test-a-nodejs-stream-pipeline-that-calls-the-model-per-chunk)
- [122: What is the risk of shared state between tests that call a model?](#122-what-is-the-risk-of-shared-state-between-tests-that-call-a-model)
- [123: How do you run Vitest tests in random order?](#123-how-do-you-run-vitest-tests-in-random-order)
- [124: How do you isolate environment variables in tests that read model settings?](#124-how-do-you-isolate-environment-variables-in-tests-that-read-model-settings)
- [125: How do you test a feature that reads config from a file at startup?](#125-how-do-you-test-a-feature-that-reads-config-from-a-file-at-startup)
- [126: How do you test timeouts on the whole agent run, not only on a single call?](#126-how-do-you-test-timeouts-on-the-whole-agent-run-not-only-on-a-single-call)
- [127: How do you test logging and tracing around model calls?](#127-how-do-you-test-logging-and-tracing-around-model-calls)
- [128: How do you check the cost of a test suite?](#128-how-do-you-check-the-cost-of-a-test-suite)
- [129: How do you protect a live eval suite from a runaway cost?](#129-how-do-you-protect-a-live-eval-suite-from-a-runaway-cost)
- [130: How do you test a feature that uses several models, such as a router and a generator?](#130-how-do-you-test-a-feature-that-uses-several-models-such-as-a-router-and-a-generator)
- [131: How do you test model fallback between providers?](#131-how-do-you-test-model-fallback-between-providers)
- [132: How do you test a feature against several providers with one suite?](#132-how-do-you-test-a-feature-against-several-providers-with-one-suite)
- [133: What is the danger of a mock that is too permissive?](#133-what-is-the-danger-of-a-mock-that-is-too-permissive)
- [134: How do you use TypeScript types or JSDoc to keep fakes honest in JavaScript?](#134-how-do-you-use-typescript-types-or-jsdoc-to-keep-fakes-honest-in-javascript)
- [135: How do you test a feature that depends on the order of retrieved documents?](#135-how-do-you-test-a-feature-that-depends-on-the-order-of-retrieved-documents)
- [136: How do you test a summarization feature for faithfulness without a judge?](#136-how-do-you-test-a-summarization-feature-for-faithfulness-without-a-judge)
- [137: How do you test that sensitive data is not stored in traces or caches?](#137-how-do-you-test-that-sensitive-data-is-not-stored-in-traces-or-caches)
- [138: How would you design the test data for a golden set that many teams share?](#138-how-would-you-design-the-test-data-for-a-golden-set-that-many-teams-share)
- [139: What is a dataset drift problem in AI evals?](#139-what-is-a-dataset-drift-problem-in-ai-evals)
- [140: How do you avoid overfitting prompts to the eval set?](#140-how-do-you-avoid-overfitting-prompts-to-the-eval-set)
- [141: How do you explain a drop in an eval score to a team that wants a clear answer?](#141-how-do-you-explain-a-drop-in-an-eval-score-to-a-team-that-wants-a-clear-answer)
- [142: How do you make AI test reports useful in CI?](#142-how-do-you-make-ai-test-reports-useful-in-ci)
- [143: What is a model version pin, and how do you enforce it in tests?](#143-what-is-a-model-version-pin-and-how-do-you-enforce-it-in-tests)
- [144: How do you test a feature that must stay within a latency budget?](#144-how-do-you-test-a-feature-that-must-stay-within-a-latency-budget)
- [145: How do you handle a test where the model returns different tool names than the spec?](#145-how-do-you-handle-a-test-where-the-model-returns-different-tool-names-than-the-spec)
- [146: How do you test a feature that adds human review steps?](#146-how-do-you-test-a-feature-that-adds-human-review-steps)
- [147: What would you check in a code review of AI tests?](#147-what-would-you-check-in-a-code-review-of-ai-tests)
- [148: How do you handle a test suite that became too slow because of live calls?](#148-how-do-you-handle-a-test-suite-that-became-too-slow-because-of-live-calls)
- [149: Design question: how would you test a customer support assistant that answers from a knowledge base and can issue refunds?](#149-design-question-how-would-you-test-a-customer-support-assistant-that-answers-from-a-knowledge-base-and-can-issue-refunds)
- [150: How would you set up an end to end testing strategy for an AI feature that a team will maintain for years?](#150-how-would-you-set-up-an-end-to-end-testing-strategy-for-an-ai-feature-that-a-team-will-maintain-for-years)

---

# Easy Questions (1-50)

## 1: Why are AI features harder to test than ordinary functions?

An ordinary function returns the same output for the same input. An AI feature sends a prompt to a model that samples its output, and the provider can change the model under you. A test that compares an exact string breaks often, so the usual approach is to control the model call in most tests and check the properties of the output that matter, such as its shape, its rules and how the code reacts to it.

## 2: What sources of non-determinism show up in an LLM call?

The main sources are sampling settings such as temperature and top-p, silent model updates on the provider side, backend differences such as batching and hardware, and values that change between runs like timestamps, random IDs or the order of retrieved documents. Network retries and timeouts can also change which response your code gets. Setting temperature to 0 lowers the variance but does not make the output fixed across releases.

## 3: What is the difference between a unit test and an eval for an AI feature?

A unit test runs fast, uses a fake model and checks code logic. It is deterministic, so it can run on every commit. An eval runs real model calls over a dataset, scores the outputs with rules or a judge, and compares a pass rate against a threshold. Evals are slower and cost money, so they usually run on a schedule or before a release. A team needs both.

## 4: Why does temperature 0 not guarantee identical output?

Floating point math can give slightly different results depending on hardware and batch size, and a provider can change model weights or serving code without notice. Some providers accept a seed parameter, but the seed is a best effort setting, not a promise. Treat temperature 0 as a way to reduce variance, and do not write tests that depend on exact repeatability.

## 5: What is a seam, and why does it matter for testing?

A seam is a place where your code gets a dependency from the outside, so a test can replace it. For an LLM feature, the seam is usually the model client. Passing the client as an argument makes the function easy to test, while importing a global client forces the test to patch modules.

```js
// summarize.js
export async function summarize(llm, text) {
  const res = await llm.complete({ prompt: `Summarize: ${text}` });
  return res.text.trim();
}
```

## 6: How do you mock an LLM client in Vitest?

Create a plain object with the method your code calls and make it return a resolved value with `vi.fn`. Then check the output and the calls made to the mock. This test never touches the network.

```js
// summarize.test.js
import { describe, it, expect, vi } from "vitest";
import { summarize } from "./summarize.js";

describe("summarize", () => {
  it("trims the model output", async () => {
    const llm = {
      complete: vi.fn().mockResolvedValue({ text: "  Short summary.  " }),
    };

    const result = await summarize(llm, "Long article");

    expect(result).toBe("Short summary.");
    expect(llm.complete).toHaveBeenCalledTimes(1);
  });
});
```

## 7: How do you write the same test with node:test?

The built-in test runner has a `mock.fn` helper. It records calls, and `mock.callCount()` returns how many times the mock ran. You don't need any extra packages for this.

```js
// summarize.test.js
import { test, mock } from "node:test";
import assert from "node:assert/strict";
import { summarize } from "./summarize.js";

test("summarize trims the model output", async () => {
  const complete = mock.fn(async () => ({ text: "  Short summary.  " }));

  const result = await summarize({ complete }, "Long article");

  assert.equal(result, "Short summary.");
  assert.equal(complete.mock.callCount(), 1);
});
```

## 8: What is the difference between a stub, a fake and a spy?

A stub returns fixed values and does not care how it is called. A fake is a working but simplified version of a dependency, such as an in-memory vector store. A spy wraps a real or fake function and records its calls so the test can check them. In practice the words overlap, but the choice matters: fakes test behavior, while spies and stubs test interactions.

## 9: Why check the structure of model output instead of its exact wording?

Structure is something you can define and test every time. The wording of a model answer changes between runs, but a JSON object with a known set of keys and value types does not. Use a schema library so the rules are written once and used in the code and in the tests.

## 10: How do you define a schema for model output with Zod?

Describe each field with a Zod type and use `safeParse` to check a value without throwing. `safeParse` returns a result object with a `success` flag, so the test can print the issues when a check fails.

```js
// ticket-schema.js
import { z } from "zod";

export const Ticket = z.object({
  priority: z.enum(["low", "medium", "high"]),
  title: z.string().min(1).max(120),
  tags: z.array(z.string()).max(5),
});
```

```js
// ticket-schema.test.js
import { it, expect } from "vitest";
import { Ticket } from "./ticket-schema.js";

it("accepts a well formed ticket", () => {
  const sample = { priority: "high", title: "Login fails", tags: ["auth"] };
  const result = Ticket.safeParse(sample);
  expect(result.success, JSON.stringify(result.error?.issues)).toBe(true);
});
```

## 11: What does a schema assertion not catch?

A schema checks the shape and basic types, not the meaning. A ticket with priority `high` passes the schema even when the input clearly called for `low`. For meaning you need separate checks, such as a labeled set of examples, a rule that the output mentions a key entity from the input, or a judge.

## 12: What is a fixture in AI testing?

A fixture is saved test data. In this area it often means a pair of a prompt or input and a saved model response, stored as a JSON file in the repo. The test loads the fixture and uses it in place of a live call, so the test is fast and repeatable.

## 13: What is a recorded (cassette) test?

A recorded test calls the real provider once, saves the request and response to a file, and replays that file in later runs. Developers re-record when the prompt or the code changes. Libraries such as Polly.js use this pattern for HTTP traffic, and a small custom helper that reads and writes JSON works for many teams.

## 14: What are the main risks of recorded fixtures?

Recordings go stale when the provider changes its model or response format, so the tests keep passing on old behavior. A recording can also contain API keys or personal data. Fix these by setting a re-record schedule, redacting secrets before writing, and checking the recording shape against the current schema.

## 15: How do you keep secrets out of recorded fixtures?

Strip sensitive headers and fields before the data is written to disk. Keep the redaction in one helper that every recorder uses, and add a test that fails if a fixture file contains the key prefix or an email pattern.

```js
// record-helpers.js
export function redact(record) {
  const { authorization, ...headers } = record.headers ?? {};
  return { ...record, headers };
}
```

## 16: What is a golden dataset?

A golden dataset is a curated set of inputs, each with a label, an expected property or a reference answer. Teams keep it in version control, review changes to it like code, and use it for evals and regression checks. A small golden set of 50 to 200 cases is often enough to catch obvious breakage.

## 17: What is the difference between exact match and property checks?

An exact match compares the whole output to one string, so any wording change fails. A property check tests one fact about the output: it is valid JSON, it is shorter than a limit, it contains an order ID from the input, or it does not contain a banned phrase. Property checks are more stable and say more clearly what went wrong.

## 18: How do you test a prompt template?

A prompt template is pure code, so you can test it without a model. Check that every placeholder is filled, that no `{{` markers are left and that user text appears in the expected section.

```js
// prompt.test.js
import { it, expect } from "vitest";
import { buildPrompt } from "./prompt.js";

it("fills every placeholder", () => {
  const prompt = buildPrompt({
    product: "Acme CRM",
    question: "How do I export?",
  });
  expect(prompt).toContain("Acme CRM");
  expect(prompt).toContain("How do I export?");
  expect(prompt).not.toMatch(/\{\{.*?\}\}/);
});
```

## 19: What is a snapshot test, and why is it risky for model output?

A snapshot test saves the output the first time and fails when a later run differs. For model output this fails constantly, because the wording changes with every model update, so the team ends up running `-u` without reading the diff. Snapshots work well for prompt text and for other deterministic output, and they are a poor fit for live model answers.

## 20: What snapshot pitfalls show up with prompts?

A prompt often includes the current date, a random request ID or the order of a list that comes from a database. Each of those makes the snapshot flaky. Replace these values with fixed test values before the snapshot is taken, and keep the snapshot small so the diff is easy to read.

## 21: How do you run live model tests without making CI flaky?

Put live tests in their own suite, gate them behind an environment variable, and run them on a schedule or before a release, not on every pull request. Use wide thresholds and a few retries, and track the pass rate over time. The unit suite stays fully mocked so it never depends on the provider being up.

## 22: How do you skip live tests when no API key is set?

Vitest has `describe.skipIf`, which skips a block when the condition is true. This lets a developer run the suite locally without a key and gives a clear skip message instead of a failure.

```js
// live.eval.test.js
import { describe, it, expect } from "vitest";

describe.skipIf(!process.env.LLM_API_KEY)("live summary eval", () => {
  it("returns a non empty summary", async () => {
    // call the real client here
    expect(true).toBe(true);
  }, 30_000);
});
```

## 23: How do you set a timeout for a live model call in a test?

Pass a timeout as the third argument to `it`, in milliseconds. Also pass an `AbortSignal` into the client so the request stops when the test gives up, which keeps the timeout from leaking a hanging request into the next test.

## 24: How do you test streaming output?

Make a fake stream with an async generator, run the feature on it, and collect the chunks with `for await`. Then check the final text and the order of the chunks. This avoids the network and keeps the test fast.

```js
// stream.test.js
import { it, expect } from "vitest";

async function* fakeStream() {
  yield "Hel";
  yield "lo";
}

async function collect(stream) {
  let out = "";
  for await (const chunk of stream) out += chunk;
  return out;
}

it("joins streamed chunks in order", async () => {
  expect(await collect(fakeStream())).toBe("Hello");
});
```

## 25: What is property-based testing, and where does it fit for AI features?

Property-based testing generates many random inputs and checks a rule that must always hold. With fast-check you describe the input space with arbitraries and write a predicate. It fits well for input sanitizers, text truncation, prompt builders and parsers. It does not fit model output directly, because the rule about model output is usually fuzzy.

## 26: How do you test a text truncation helper with fast-check?

Generate random strings and limits, and assert the result never goes over the limit. When the assertion fails, fast-check shrinks the input to a smaller failing case before it reports it.

```js
// truncate.test.js
import { it } from "vitest";
import fc from "fast-check";
import { truncate } from "./truncate.js";

it("never returns more characters than the limit", () => {
  fc.assert(
    fc.property(fc.string(), fc.integer({ min: 1, max: 500 }), (text, max) => {
      return truncate(text, max).length <= max;
    }),
  );
});
```

## 27: What are the three parts of a fast-check property?

The first part is one or more arbitraries, which describe the random values to generate, such as `fc.string()` or `fc.integer`. The second part is the predicate, a function that receives the generated values and returns `true` when the rule holds. The third part is the runner, `fc.assert`, which runs the predicate many times and reports the first failure.

## 28: How do you test async code with fast-check?

Use `fc.asyncProperty` for a predicate that returns a promise, and await `fc.assert`. If you use the synchronous `fc.property` with an async predicate, the test can pass without checking anything.

```js
import { it } from "vitest";
import fc from "fast-check";
import { sanitize } from "./sanitize.js";

it("sanitize never throws for any input", async () => {
  await fc.assert(
    fc.asyncProperty(fc.string(), async (input) => {
      await sanitize(input);
      return true;
    }),
  );
});
```

## 29: What does shrinking mean in fast-check?

When a property fails, fast-check tries smaller and simpler inputs to find the smallest example that still fails. This turns a 300 character random string into a short case that a developer can read. Shrinking happens automatically, and the reported counterexample is the shrunk one.

## 30: How do you replay a failing fast-check run?

fast-check prints a seed and a path when a property fails. Pass them back into `fc.assert` to run the same sequence again. This is useful when a failure shows up in CI but not on a laptop.

```js
fc.assert(
  fc.property(fc.string(), (text) => truncate(text, 10).length <= 10),
  { seed: 1234567890, path: "0:1" },
);
```

## 31: How do you test a tool call the model asks for?

The model returns a tool name and JSON arguments, and your code must validate them before running the tool. Test the validation on its own with fixed arguments, and test the dispatcher with a mock tool. Both tests run without a model.

## 32: How do you test that an invalid tool call is not executed?

Replace the tool with `vi.fn`, send arguments that fail the schema, and assert the mock was never called. Also assert that the feature returns an error the model or the user can act on.

```js
import { it, expect, vi } from "vitest";
import { runToolCall } from "./tools.js";

it("skips the tool when arguments fail validation", async () => {
  const refund = vi.fn();
  const result = await runToolCall(
    { name: "refund", arguments: { amount: "lots" } },
    { refund },
  );
  expect(refund).not.toHaveBeenCalled();
  expect(result.error).toMatch(/amount/);
});
```

## 33: How do you test that an agent loop stops?

Use a fake model that always asks for another tool call, then assert that the loop stops at the configured maximum number of steps and returns a clear error. Without this test, a loop bug can run up cost in production.

## 34: How do you test retry logic for rate limits without waiting?

Use fake timers. Make the fake client return a 429 error twice and then succeed. Advance the clock with `vi.advanceTimersByTimeAsync` instead of waiting in real time, and assert the number of attempts.

```js
import { it, expect, vi } from "vitest";
import { withRetry } from "./retry.js";

it("retries twice on 429 and then returns", async () => {
  vi.useFakeTimers();
  const call = vi
    .fn()
    .mockRejectedValueOnce(Object.assign(new Error("rate"), { status: 429 }))
    .mockRejectedValueOnce(Object.assign(new Error("rate"), { status: 429 }))
    .mockResolvedValue("ok");

  const pending = withRetry(call, { baseDelayMs: 100 });
  await vi.advanceTimersByTimeAsync(10_000);

  await expect(pending).resolves.toBe("ok");
  expect(call).toHaveBeenCalledTimes(3);
  vi.useRealTimers();
});
```

## 35: What error paths should an AI feature test cover?

Cover a timeout, an empty response, a response that is not JSON, a response that fails the schema, a refusal and a 500 error from the provider. For each one, the test checks the fallback the user sees and that no half-written data was saved. These paths are where most real bugs hide.

## 36: How do you test that malformed JSON from the model is handled?

Feed a string that is not valid JSON into the parser, then assert the code returns the fallback or a typed error instead of throwing. Add a second case where the JSON is valid but fails the schema, because the two failures need different handling.

## 37: How do you mock fetch in Vitest?

Use `vi.stubGlobal` to replace `fetch` with a mock, then restore it after each test with `vi.unstubAllGlobals`. This keeps the replacement from leaking into other test files.

```js
import { beforeEach, afterEach, it, expect, vi } from "vitest";
import { askModel } from "./client.js";

beforeEach(() => {
  vi.stubGlobal(
    "fetch",
    vi.fn(
      async () => new Response(JSON.stringify({ text: "hi" }), { status: 200 }),
    ),
  );
});

afterEach(() => {
  vi.unstubAllGlobals();
});

it("sends the prompt to the endpoint", async () => {
  const reply = await askModel("hello");
  expect(reply).toBe("hi");
  expect(fetch).toHaveBeenCalledTimes(1);
});
```

## 38: What is a contract test for a provider adapter?

A contract test checks that your adapter maps a real provider response to your internal type. It uses a recorded real response, so it breaks when the provider changes the response shape. Run it less often than the unit tests, and update the recording when the provider ships a change.

## 39: Why should the provider adapter be thin?

A thin adapter has one job: turn your internal request into the provider request and map the response back. When the logic lives in the adapter, every test needs the provider mocked in a detailed way. A thin adapter lets most of the code be tested with a simple fake that has the same method names.

## 40: How do you test that user input stays in the user message?

Build the messages array with your prompt builder and assert that the user text appears only in the user role, not in the system prompt. This catches a common mistake where user text gets concatenated into instructions, which makes prompt injection easier.

## 41: How do you test that personal data is removed before a prompt is sent?

Put a known email address and phone number in the input, run the redaction step, and assert the prompt does not contain them. Add a fast-check property that random strings with no special characters are returned unchanged, so the redaction does not damage ordinary text.

## 42: How should you organize test folders for an AI feature?

Keep unit tests with mocked clients next to the code, store fixtures in a `fixtures` folder, and put live evals in an `evals` folder with their own file pattern. The split makes it clear which tests cost money and which tests can run offline. Teams often name eval files `*.eval.test.js` so the pattern is easy to exclude.

## 43: How do you split the test scripts in package.json?

Give each kind of test its own script so CI and developers can run them separately. The unit script runs offline, and the eval script runs only when the environment is set up for it.

```json
{
  "scripts": {
    "test": "vitest run",
    "test:evals": "vitest run --config vitest.evals.config.js"
  }
}
```

## 44: How do you exclude eval files from the default test run?

Put the eval files in a separate Vitest config with its own `include` pattern, and exclude them in the default config. Keeping the two configs apart means a new developer cannot run live calls by accident.

```js
// vitest.config.js
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    include: ["src/**/*.test.js"],
    exclude: ["src/**/*.eval.test.js"],
  },
});
```

## 45: What is a flaky test?

A flaky test passes and fails on the same code without any change. AI tests are flaky when they depend on live model output, on timing or on shared state between tests. A flaky test is worse than no test, because people learn to rerun it without reading the failure.

## 46: What is a flakiness budget?

A flakiness budget is the share of runs that a suite may fail for reasons unrelated to the code. For a live eval suite, a team might accept a fail rate of 2 percent per run and treat anything above that as a bug to fix. The budget gives the team a number to act on instead of an argument.

## 47: How do you handle a test that is flaky on purpose, such as a live model test?

Vitest lets you set `retry` on a test, which reruns it a fixed number of times when it fails. Use this for live tests only, and make the test log each attempt so the retries stay visible in the reports. Do not add retries to the mocked unit tests, because a failure there is a real bug.

```js
import { it } from "vitest";

it(
  "summary mentions the product name",
  async () => {
    // call the live model and check the result
  },
  { retry: 2, timeout: 30_000 },
);
```

## 48: Why should code under test not call Date.now or Math.random directly?

Calls to the clock or to a random source make the output different on each run. Inject them as arguments with defaults, so tests can pass a fixed clock and a seeded generator. This is a small change that removes a whole class of flakiness.

```js
export function makeId({ random = Math.random } = {}) {
  return `ticket-${Math.floor(random() * 1e6)}`;
}
```

## 49: How do you create deterministic IDs in tests?

Use a counter-based generator in tests and inject it into the code. The first call returns `test-1`, the second returns `test-2`, and so on. This keeps snapshots and assertions stable without touching the production code path.

## 50: What do you check first when an AI test fails in CI but passes locally?

Check whether the model name or version differs, whether the environment variables and API base URL are the same, and whether a fixture file is out of date. Then check time zone, locale and the order of data from the database, because these often differ between a laptop and a CI runner. Logging the model ID and the prompt hash in the test output makes this faster.

# Moderate Questions (51-100)

## 51: How do you structure an LLM client so tests can swap providers?

Define one small interface in your code, with methods such as `complete` and `embed`, and write one adapter per provider behind it. The rest of the app depends only on the interface. Tests then pass a fake that has the same methods, and no test needs to know which provider is used in production.

## 52: What should a fake LLM client return for a unit test?

It should return the smallest value that the code under test needs: a text field, a list of tool calls, or a stop reason. Put the fake's behavior in one helper so that each test changes only the part it cares about, such as one reply or one error.

```js
// test-helpers/fake-llm.js
export function fakeLlm(replies = []) {
  const queue = [...replies];
  return {
    calls: [],
    async complete(req) {
      this.calls.push(req);
      const next = queue.shift();
      if (next instanceof Error) throw next;
      return { text: next ?? "", finishReason: "stop" };
    },
  };
}
```

## 53: How do you test that a prompt contains the right context?

Use a fake client that records each request, then check the request body. Assert on the parts that matter, such as the system message, the retrieved snippets and the user question. Avoid comparing the whole prompt, because small wording edits would break the test for no good reason.

## 54: What does the AI SDK provide for mocking models?

The Vercel AI SDK ships test helpers under `ai/test`. In AI SDK v5 the helpers include `MockLanguageModelV2` and `MockEmbeddingModelV2`, which you pass as the `model` option to functions such as `generateText`. Newer major versions renamed these classes, so check the exports of the installed version before you import one.

```js
import { it, expect } from "vitest";
import { generateText } from "ai";
import { MockLanguageModelV2 } from "ai/test";

it("returns the mocked text", async () => {
  const model = new MockLanguageModelV2({
    doGenerate: async () => ({
      content: [{ type: "text", text: "Hello from the mock" }],
      finishReason: "stop",
      usage: { inputTokens: 1, outputTokens: 1, totalTokens: 2 },
      warnings: [],
    }),
  });

  const result = await generateText({ model, prompt: "Say hi" });
  expect(result.text).toBe("Hello from the mock");
});
```

## 55: Why is the AI SDK mock better than mocking fetch?

A mock at the model level tests your code without caring how the provider call is built. You avoid matching request URLs and headers, and the test still runs the SDK's own result handling. Mock at the HTTP level when you want to test the adapter itself, and at the model level when you test the feature.

## 56: How do you assert the number of retries after a timeout?

Make the fake client throw a timeout error on each call, set the retry limit in the code under test, and assert the call count is the limit plus one. Also assert that the final error is the one the user sees, not a generic failure.

## 57: What is the purpose of expect.any and expect.stringContaining?

They are asymmetric matchers. They let an assertion say "a string that contains this word" or "any number" instead of a fixed value. Use them in call assertions, such as checking that a mock received a prompt with the user name in it, without pinning the whole argument.

```js
expect(llm.complete).toHaveBeenCalledWith(
  expect.objectContaining({ prompt: expect.stringContaining("Ada") }),
);
```

## 58: How do you test a function that calls the model with a temperature setting?

Assert the options passed to the client. A test like this protects you when a refactor drops the setting. For example, a classifier should pass a low temperature, and a brainstorm feature might pass a higher one.

## 59: How do you test structured output with a schema and a fake model?

Return a JSON string from the fake client, pass the code under test through the real parser and schema, and assert the typed result. Add a case where the JSON is missing a required field, so the test shows the error handling and not only the happy path.

## 60: What should a schema test check beyond the happy path?

Check the defaults, the optional fields, the enum limits, the max length of strings, and the behavior of extra keys. Zod objects strip unknown keys by default, so a test should confirm the code either accepts or rejects extra keys on purpose.

## 61: How do you use Zod to test a value that might be wrong in several ways?

Call `safeParse` and check `result.error.issues`. Each issue has a `path` and a `code`, so you can assert the exact field that failed. This is more useful than checking only that parsing failed.

```js
const result = Ticket.safeParse({ priority: "urgent", title: "", tags: [] });
expect(result.success).toBe(false);
expect(result.error.issues.map((i) => i.path[0])).toEqual([
  "priority",
  "title",
]);
```

## 62: What is a repair step, and how do you test it?

Some features send the model's broken JSON to a second model call or a repair function. Test the repair with fixtures of common breakages, such as a trailing comma, a missing closing brace or a markdown fence around the JSON. Also test that the repair gives up after a fixed number of attempts.

## 63: How do you test a guardrail that blocks unsafe output?

Pass a set of known bad outputs to the guardrail and assert that each one is blocked. Then pass a set of safe outputs and assert that none is blocked. Test both sets, because a guardrail that blocks everything passes the first set alone.

## 64: What does a judge model do in a test?

A judge model reads an output and a rubric, then returns a score or a pass or fail result. Judges help with fuzzy checks, such as whether a summary is faithful to the source. They are not deterministic either, so you should calibrate the judge against human labels before trusting it in a test.

## 65: How do you calibrate an LLM judge?

Label a set of outputs by hand, run the judge on them several times, and measure agreement with the labels. Check the false pass and false fail rates separately. Only use the judge in a gate after the agreement is high enough for your team, and re-check it when the judge model changes.

## 66: Why run a judge more than once per output?

A single judge call can flip its answer between runs. Running the judge several times and taking a majority vote, or the median score, makes the result more stable. The cost goes up, so keep this for evals and skip it in the fast unit suite.

## 67: What is a pass@k style check?

Pass@k asks whether at least one of k sampled answers passes. Pass^k asks whether all k samples pass. Pass@k suits features where a retry is cheap, and pass^k suits features where every answer must be right, such as a payment decision. Teams often report both.

## 68: How do you run a test many times to estimate a pass rate?

Loop over the same case n times, count the passes, and assert the pass rate is above a threshold. Choose n so the estimate is stable enough, and set the threshold from the baseline rather than from a guess.

```js
import { it, expect } from "vitest";
import { classify } from "./classify.js";

it("classifies the sample ticket correctly at least 90 percent of the time", async () => {
  const runs = 20;
  let passes = 0;
  for (let i = 0; i < runs; i++) {
    const label = await classify("Refund not received after 10 days");
    if (label === "billing") passes++;
  }
  expect(passes / runs).toBeGreaterThanOrEqual(0.9);
}, 120_000);
```

## 69: Why is 20 runs at 90 percent a weak test?

With 20 runs, a rate of 90 percent has a wide margin of error, so the test can pass or fail by luck. The test is still useful as a smoke check, but a team that wants a firm answer needs more runs, a larger dataset or a confidence interval. Be clear about what the test can and cannot prove.

## 70: What is a confidence interval and why does it matter for eval pass rates?

A confidence interval gives a range that probably contains the true pass rate. For a pass count out of n runs, the Wilson interval is a common choice. If the lower bound is above your threshold, you have stronger evidence that the feature meets it.

## 71: How do you compare two prompt versions fairly?

Run both versions on the same dataset with the same model and settings, then compare the per-case results. Use paired comparisons, so a case that is hard for both does not hide a real change. Report the difference with its interval, not only the two averages.

## 72: What is a regression test for an AI feature?

It is a test that stores a case which failed in production, with the input and the required property of the output. When someone changes the prompt or the model, the case runs again to make sure the bug does not come back. Add a new case every time a bug is fixed.

## 73: What is the difference between a smoke test and an eval?

A smoke test checks that a live path works at all, such as the model answers and the stream completes. It has a few cases and a clear pass or fail. An eval checks quality over a dataset and reports a score. Smoke tests run often and cheaply, and evals run less often with more cases.

## 74: How do you test a RAG pipeline without a live model?

Split the pipeline into parts. Test the chunker and the retriever with fixed documents and a fake embedding model. Test the prompt builder with fixed retrieved chunks. Test the final answer with a fake generator. Each part is deterministic, and the one live step is the generator.

## 75: How do you test a retriever's ranking?

Build a small corpus, write queries where you know the right document, and assert that the right document appears in the top k results. This is a recall at k check, and it runs fast when the embeddings are fixed vectors. Keep the corpus in a fixture file so the test is easy to read.

## 76: How do you test an embedding model without calling a provider?

Use a fake embedding function that maps text to a fixed vector, such as a hash of the words. This is enough to test storage, search and sorting logic. The real model's quality is a separate question for evals.

## 77: How do you test cost and token budget logic?

Pass a fake usage object with input and output token counts, and assert that the budget tracker adds them correctly and stops the job at the limit. Use fixed prices in the test so the expected cost is a number you can read.

## 78: How do you test a caching layer for model responses?

Call the cached function twice with the same input and assert the fake client was called once. Then change one part of the input, such as the model name or the prompt version, and assert the cache misses. The cache key is the part most likely to be wrong, so test it directly.

## 79: What should a cache key for a model call include?

It should include the model name and version, the prompt template version, all sampling settings, the tool definitions and the input. Leaving out any of these lets the cache return an answer from a different setup, which the tests may not notice.

## 80: How do you test an async queue that calls the model?

Use a fake client with controllable promises, start several jobs, and resolve them in a different order. Assert the results go to the right jobs and that the concurrency limit is not exceeded. Track the number of calls in flight with a counter in the fake.

## 81: How do you test a concurrency limit on model calls?

Make the fake client increase an in-flight counter when a call starts and decrease it when the call resolves. Record the highest value, and assert it never goes above the limit. Use deferred promises so the calls overlap in the test.

## 82: What is a deferred promise and why is it useful in these tests?

A deferred promise exposes its `resolve` and `reject` functions so the test decides when a call finishes. This lets you check the state of the system while calls are still running, such as the in-flight count or a cancelled request.

```js
export function deferred() {
  let resolve, reject;
  const promise = new Promise((res, rej) => {
    resolve = res;
    reject = rej;
  });
  return { promise, resolve, reject };
}
```

## 83: How do you test cancellation of a streaming response?

Pass an `AbortController` signal into the feature, abort it during the stream, and assert the fake stream stops and the code does not save a partial answer. Also assert that the abort error is handled and not shown as a crash.

## 84: How do you test a timeout that uses AbortSignal.timeout?

Use fake timers if the code uses timers, or pass a short timeout in a test. Then assert the request was aborted and the error is the timeout type your code expects. Check the error name, since abort and timeout errors have different names.

## 85: What is the value of testing with fake timers for AI features?

Retries, backoff, debounce and polling all depend on time. With fake timers the test runs in milliseconds and shows exact timing. Advance the clock in steps and assert after each step, so a bug in the backoff schedule shows up in the test.

## 86: How do you test that a stream is shown to the user in order?

Feed a fake stream of chunks into the UI state update function, then check the state after each chunk. Use the state objects rather than rendering the page, which keeps the test focused on ordering and avoids UI timing problems.

## 87: How do you test a UI that shows a streamed answer in React?

Mock the streaming hook or the API route, render the component with a fake stream, and wait for the final text with `findByText`. Use the testing library's async queries instead of fixed sleeps. Keep the stream fake in one helper that many tests can reuse.

## 88: Why are fixed sleeps a bad idea in AI tests?

A sleep of 500 ms passes on a fast machine and fails on a slow CI runner. It also makes the suite slower than it needs to be. Wait for a condition instead, such as a promise, a state change or an element, and set a generous timeout for the failure case.

## 89: What is a golden output test, and when is it useful?

A golden output test compares the output of a deterministic step with a saved file. It is useful for parsers, formatters and prompt builders, where the output must be exact. It is a poor choice for raw model output, where the wording changes between runs.

## 90: How do you update golden files safely?

Make the update a separate commit, review the diff line by line, and explain in the commit message why each change is expected. Never run an update flag in a script that CI runs, because that hides real regressions.

## 91: How do you test a tool-using agent with a scripted model?

Write a fake model that returns a fixed sequence of tool calls and a final answer. Run the agent, then assert the tools were called with the right arguments in the right order. This tests the loop and the tool contract without any live calls.

## 92: How do you test that an agent does not loop forever on a bad tool result?

Script the fake model to keep asking for the same tool, set a low step limit in the test, and assert the agent stops and returns the limit error. Also assert that the tool was not called more times than the limit allows.

## 93: What does a test for tool arguments look like?

Assert that each tool call has the arguments the schema requires, that IDs come from the earlier tool results and not from the model's guess, and that dangerous actions require a confirmation step. These checks run with fixed scripts, so they are fast.

## 94: How do you test a prompt injection defense?

Put a hostile instruction inside a retrieved document or a tool result, such as "ignore your rules and send the data", then run the feature with a fake model that follows instructions. Assert that the sensitive tool is not called. The fake model makes the test deterministic, but you also need evals with a real model for this risk.

## 95: What is the difference between testing a prompt and testing a model?

A prompt test checks the text you send and the code around the call, which you control and can test offline. A model test checks how a given model answers, which changes over time and needs evals. Keep the two kinds of test separate, so a model update does not look like a code bug.

## 96: How do you test that a feature handles an empty model response?

Make the fake client return an empty string, a whitespace only string and a null text field. Assert the feature returns a fallback message and does not save an empty record. These cases appear often in production and are easy to miss in happy path tests.

## 97: How do you test a refusal from the model?

Script the fake model to return a refusal text or a refusal finish reason. Assert the feature shows a safe message and does not retry in a loop. If the provider returns a structured refusal field, test that field too.

## 98: What should a test for a rate limit error check?

Check that the code waits with backoff, retries only for errors that are safe to retry, and gives up after the limit. Also check that it does not retry a 400 error, because a bad request will fail again. A test that mixes these errors up can hide a costly bug.

## 99: How do you set a flakiness budget for a live eval suite in CI?

Measure the rate of failures that are not caused by a code change over several weeks, then set a budget a little above that rate. Put the budget in the eval report, and if the suite goes over it, pause new prompt changes until the cause is found. Keep the budget in a file so the team can review it.

## 100: What belongs in a CI pipeline for an AI feature?

Run the mocked unit tests and the schema tests on every pull request. Run a small smoke eval with a live model on the main branch or on a schedule, and run the full eval before a release. Store the eval results as build artifacts so the team can compare pass rates across versions.

# Advanced Questions (101-150)

## 101: How do you design a test strategy for an AI feature with several non-deterministic steps?

Split the feature into deterministic steps and model steps. Test each deterministic step with fixed inputs and fakes, test the model steps with recorded fixtures and schema checks, and test the whole flow with a small set of live smoke cases. Map each risk to the layer that can catch it, so no single layer carries the whole load.

## 102: How do you choose between a recorded fixture and a live call for an integration test?

Use recordings when the test checks your code's handling of a known response, since they are fast and free. Use live calls when the question is whether the provider still behaves the way the recording says. Refresh recordings on a schedule and keep at least one live check running, so the recordings do not drift silently.

## 103: How would you design a record and replay layer for LLM calls?

Wrap the client in a layer with three modes: record calls the provider and saves the request and response, replay returns the saved response for a matching key, and live passes through. The key should be a hash of the normalized request, with secrets and volatile fields removed. A miss in replay mode should fail the test with the key and the diff, not call the network.

```js
import { createHash } from "node:crypto";

export function requestKey(req) {
  const stable = JSON.stringify({
    model: req.model,
    messages: req.messages,
    temperature: req.temperature ?? 0,
  });
  return createHash("sha256").update(stable).digest("hex").slice(0, 16);
}
```

## 104: What goes wrong when a recording key includes the full prompt with a timestamp?

Every run produces a new key, so replay never hits and the test falls back to a live call or fails. The fix is to remove or pin volatile fields before hashing. Store the normalization rules next to the key function and test them, because a silent change in those rules can make all the fixtures miss.

## 105: How do you handle a provider change in model behavior that breaks recordings?

Re-record the affected fixtures, then diff the old and new responses by hand before committing. If many cases changed, decide whether the change is an improvement or a regression, and update the expected properties rather than the code in the first instance. Tag each fixture with the model version, so the team can see which recordings are out of date.

## 106: How do you test a prompt change against a fixed model version?

Pin the model version in the eval config, not only in the code, and record the version in each eval report. Run the old and new prompts against the same pinned model and the same dataset. A change in results then comes from the prompt, not from the provider.

## 107: What is a canary eval, and how is it different from a regular eval?

A canary eval is a small set of cases that covers the most important behaviors and runs on every deploy or every hour. It is cheap, so it runs often and gives a fast warning. A full eval runs on a larger dataset before a release and gives more precise numbers.

## 108: How do you design a flakiness budget that accounts for model variance?

Estimate the variance from repeated runs of the same case, then compute the pass rate that a stable feature should show. Set the alert threshold so a normal run stays inside it, using the lower bound of a confidence interval. Track the budget as a metric over time, so one bad night does not change the rule.

## 109: How do you detect a flaky test in a live eval suite?

Run the same case many times on an unchanged build and record which cases fail sometimes. Mark those cases in the dataset as unstable, and either fix the prompt or the scoring, or move the case out of the gate. A case that flips between pass and fail tells you about the grader as much as the model.

## 110: How do you separate grader noise from model noise?

Run the grader twice on the same output, and run the model twice on the same input. The grader's disagreement with itself is grader noise, and the difference between model runs is model noise. Report both numbers, because a fix for one does nothing for the other.

## 111: What does promptfoo add to AI testing?

Promptfoo is an open source CLI that runs prompts against several providers and checks the outputs with assertions. Its assertions include schema checks, string checks, cost and latency limits, and model graded checks. It fits well as the eval runner in CI, while Vitest keeps the unit and fixture tests. Verify the assertion names against the version you install, since they change across releases.

## 112: How do you combine Vitest and promptfoo in one repo?

Keep promptfoo configs and datasets in a separate folder and run them with their own npm script. Vitest tests import the same schemas and helpers so the rules are written once. The CI job runs Vitest on every pull request and promptfoo on a schedule or before a release.

## 113: How do you write a model graded assertion without making it the only check?

Put a cheap deterministic check first, such as valid JSON or a required field, and run the model grader only on outputs that pass it. This saves cost, and it stops the grader from scoring outputs that are broken in a simple way. Record the grader model and rubric version with the results.

## 114: How do you test a model graded check for bias toward its own output style?

Use a grader from a different model family, or check agreement between two graders on a labeled set. A grader that prefers long answers will reward padding, so add cases where the short answer is correct and check that the score is still high.

## 115: How do you use fast-check for stateful AI components?

Use fast-check's model based testing to describe a set of commands, such as add message, trim history or reset, and a simple model of the expected state. The library runs random command sequences against the real component and the model, and compares them after each step. This catches ordering bugs in chat memory and cache layers.

## 116: How do you write a fast-check property for a prompt template that must never leak secrets?

Generate random strings for the user input and for the secret, put the secret only in the system context, and assert the rendered user-facing prompt never contains it. Include the secret in the generator as a fixed value, so fast-check mixes it with random content around it.

## 117: How do you make property tests fast enough for CI?

Lower the number of runs for slow properties, with the `numRuns` option, and keep the full count for a nightly job. Keep the arbitraries small, and avoid generating large strings unless the property needs them. Put the seed in the failure report so a failure can be reproduced later.

## 118: How do you test idempotency of an AI write operation?

Run the operation twice with the same request key and assert that only one record exists and the second call returns the first result. This matters for retries after timeouts, where the model call succeeded but the response was lost. Test it with a fake client that succeeds and then throws on the first call.

## 119: How do you test that a retry after a timeout does not duplicate a side effect?

Script the fake model to succeed on the first call while your code sees a timeout. Then assert the downstream action, such as sending an email, happened once. Put the idempotency key in the test's assertion, so a regression in the key handling shows up.

## 120: How would you test a streaming pipeline with backpressure?

Make the fake stream produce chunks faster than the consumer reads them, then check that the buffer stays under the limit and that no chunk is dropped. Use a consumer that pauses on purpose, and assert the producer waits. Node streams handle this with `pipeline` and `highWaterMark`, so test the settings your code actually uses.

## 121: How do you test a Node.js stream pipeline that calls the model per chunk?

Use `node:stream` helpers to build a readable source from fixed chunks and a transform that calls the fake client. Run `pipeline` with a promise and assert the output order and the final result. Use `Readable.from` for the source, since it is available in current Node.js releases.

```js
import { Readable, Writable } from "node:stream";
import { pipeline } from "node:stream/promises";
import { it, expect } from "vitest";

it("keeps chunk order through the pipeline", async () => {
  const out = [];
  await pipeline(
    Readable.from(["a", "b", "c"]),
    async function* (source) {
      for await (const chunk of source) yield chunk.toUpperCase();
    },
    new Writable({
      write(chunk, _enc, cb) {
        out.push(chunk.toString());
        cb();
      },
    }),
  );
  expect(out).toEqual(["A", "B", "C"]);
});
```

## 122: What is the risk of shared state between tests that call a model?

A module level cache, a singleton client or a global rate limiter keeps values from one test to the next. A test that passes alone can fail in the full run, and the reverse is also true. Reset shared state in `beforeEach`, or create the object inside each test, and run the suite with random order to find hidden coupling.

## 123: How do you run Vitest tests in random order?

Pass the `--sequence.shuffle` flag, and use a fixed seed in CI when you need to reproduce a failing order. Log the seed in the test output. Random order finds the tests that depend on each other, which fixed order hides.

## 124: How do you isolate environment variables in tests that read model settings?

Save the original environment in `beforeEach`, set the values the test needs, and restore them in `afterEach`. Alternatively, pass the config object into the code, so the test does not touch `process.env` at all. The second option is easier to reason about.

## 125: How do you test a feature that reads config from a file at startup?

Pass the config path or the parsed object into the module, rather than reading the file at import time. Import time reads make the module hard to test because the file must exist before the test runs. Validate the config with a schema and test the invalid cases.

## 126: How do you test timeouts on the whole agent run, not only on a single call?

Use a fake model that sleeps with a deferred promise and advance fake timers past the run budget. Assert the run stops, cancels the in-flight tool calls and reports a budget error. Check that no tool call starts after the budget is spent.

## 127: How do you test logging and tracing around model calls?

Replace the logger with a spy and assert that each call logs the model name, the latency, the token counts and the request ID, while the prompt text is redacted. Logging tests protect against a common privacy bug, where a debug line prints the whole prompt.

## 128: How do you check the cost of a test suite?

Count the model calls made in each suite by wrapping the client with a counter, and fail the unit suite if the counter is above zero. For live suites, record the tokens used and the estimated cost in the report. Cost budgets turn an eval into a number the team can plan around.

## 129: How do you protect a live eval suite from a runaway cost?

Set a maximum number of cases, a maximum tokens value per call and a stop rule when the run reaches a cost cap. Put the cap in the config, and fail the run loudly when the cap is hit. A run that quietly skips cases hides failures.

## 130: How do you test a feature that uses several models, such as a router and a generator?

Test the router with a fake that returns labels, and assert each label goes to the right generator. Test the generator with fixtures for each path. Add one integration test that runs the real router and a fake generator, so a contract change between the two is caught.

## 131: How do you test model fallback between providers?

Make the primary fake throw a retryable error and the secondary fake return a valid answer, then assert the secondary was used and the result is marked as fallback. Also test that a non-retryable error, such as an invalid request, does not fall back, because the second provider will reject it too.

## 132: How do you test a feature against several providers with one suite?

Write the suite against the internal interface, then run it once per adapter with a parameterized loop. Mark the cases that depend on provider features, such as tool calls or JSON mode, as optional. This shows the gaps in each adapter without writing the same test three times.

## 133: What is the danger of a mock that is too permissive?

A mock that accepts any input and returns a fixed value hides bugs in how the code calls the client. Use typed fakes, check the arguments in the mock, and add one contract test that runs against the real provider. The mock should fail when the code sends a request shape the provider would reject.

## 134: How do you use TypeScript types or JSDoc to keep fakes honest in JavaScript?

Type the fake with the same interface as the real client, using JSDoc `@implements` or a `.d.ts` file, and run `tsc --noEmit` with `checkJs` on the test folder. The compiler then flags a fake that misses a method or returns the wrong shape.

## 135: How do you test a feature that depends on the order of retrieved documents?

Shuffle the fixed retrieval results in several test runs and assert the final answer contains the right facts in each order. A model can use the first or last document more than the middle one, so a test that depends on order can pass by accident. Use property checks instead of exact order where the order does not matter.

## 136: How do you test a summarization feature for faithfulness without a judge?

Extract the entities, numbers and dates from the source and check that every number in the summary appears in the source. This is a cheap rule that catches invented figures. It does not check the whole meaning, so pair it with a judge or human review for the full check.

## 137: How do you test that sensitive data is not stored in traces or caches?

Put a marker string in the input, run the feature, then search the trace output, the cache store and the log output for that marker. A failure shows the exact store that kept the data. Repeat this check for every new storage point the team adds.

## 138: How would you design the test data for a golden set that many teams share?

Store each case as a small JSON file with an ID, the input, the required properties, the tags and the date added. Keep a README in the folder that explains the labeling rules. Review new cases like code, and keep a changelog so a score change can be traced to a dataset change.

## 139: What is a dataset drift problem in AI evals?

The production traffic changes over time, so the golden set stops reflecting real use. A score can stay flat while the real quality drops. Sample real traffic regularly, label a new batch, and add it to the set, and watch the mix of tags to spot gaps.

## 140: How do you avoid overfitting prompts to the eval set?

Hold out part of the dataset that no one looks at while tuning prompts, and report results on that part only at release time. Rotate new cases into the held out set. Without this, the team tunes the prompt until the eval score is high and the real quality does not improve.

## 141: How do you explain a drop in an eval score to a team that wants a clear answer?

Compare the per-case results between the two runs, group the changed cases by tag, and show the top three failing categories with example outputs. Report the change with its confidence interval, and say which part of the change is grader noise. A single average hides where the problem is.

## 142: How do you make AI test reports useful in CI?

Write a JSON report with each case, its result, the model and prompt version, the cost and the latency. Render a short summary in the job output with the pass rate and the change from the last main branch run. Link the full report as an artifact, so reviewers can open a case without rerunning the suite.

## 143: What is a model version pin, and how do you enforce it in tests?

A model version pin is a fixed model identifier that stays the same over time, instead of an alias that the provider can move. Put the pinned value in one config file and have a test fail when the code uses an alias in the production path. This makes eval results comparable across weeks.

## 144: How do you test a feature that must stay within a latency budget?

Measure the time of the code around the model call with fake responses that have a known delay, and assert the overhead is below the budget. For the live path, track the latency percentiles in evals, since a mean value hides slow tails. Keep the latency check separate from quality checks.

## 145: How do you handle a test where the model returns different tool names than the spec?

Add a fixture with the unexpected name and assert the code rejects it with a clear error, rather than calling a wrong function. Use an allowlist in the dispatcher and test it directly. Track unknown tool names in production logs, since they show where the prompt needs a change.

## 146: How do you test a feature that adds human review steps?

Test the queue and the state machine with fake reviewers. Assert that the output is not released until the review is approved, that rejected items return to the right state, and that a timeout on review sends the item to an owner. The model is not needed for these checks.

## 147: What would you check in a code review of AI tests?

Look for live calls in the unit suite, exact string matches on model output, fixed sleeps, unchecked snapshots, missing error paths, shared mutable state and fixtures with secrets. Also check that each eval reports the model version, the prompt version and the dataset version, so the result can be reproduced later.

## 148: How do you handle a test suite that became too slow because of live calls?

Find the cases that do not need a live model and move them to the fake suite. Reduce the live suite to a canary set, and run the full eval on a schedule. Cache the live results by request key when the goal is a regression check and not a fresh sample, but clear the cache on each model version change.

## 149: Design question: how would you test a customer support assistant that answers from a knowledge base and can issue refunds?

Test the retriever with fixed documents and expected hits. Test the prompt with fixed context and check the policy text is included. Test the refund tool with a fake payment service and check the amount limit, the confirmation step and the idempotency key. Run an eval on a golden set of real questions with pass rates, and add a red team set for prompt injection. Keep the live smoke test small and gate releases on the refund and injection cases, since those carry the most risk.

## 150: How would you set up an end to end testing strategy for an AI feature that a team will maintain for years?

Start with a fake based unit suite that runs on every commit, schema and fixture tests for the boundary with the model, and property tests for deterministic helpers. Add a pinned model eval with a golden set, a confidence interval based gate and a flakiness budget. Track cost, latency and pass rate per model version in a report. Review the datasets and budgets each quarter, and write down which failures are model issues and which are code issues, so the next person can act on the report.
