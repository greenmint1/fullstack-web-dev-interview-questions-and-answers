# Contract Testing (Pact) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about contract testing with Pact: 50 easy, 50 moderate and 50 advanced. The answers use Pact JS (`@pact-foundation/pact`) with the V4 spec, the Pact Broker CLI, and the current Pact Broker and PactFlow features. Code examples are in JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is contract testing?](#1-what-is-contract-testing)
- [2: What is consumer-driven contract testing?](#2-what-is-consumer-driven-contract-testing)
- [3: What problem does Pact solve that end-to-end tests do not?](#3-what-problem-does-pact-solve-that-end-to-end-tests-do-not)
- [4: What are the consumer and the provider in Pact?](#4-what-are-the-consumer-and-the-provider-in-pact)
- [5: What is a pact file?](#5-what-is-a-pact-file)
- [6: What is an interaction in a pact?](#6-what-is-an-interaction-in-a-pact)
- [7: What does the Pact mock server do?](#7-what-does-the-pact-mock-server-do)
- [8: What does uponReceiving do in a Pact JS test?](#8-what-does-uponreceiving-do-in-a-pact-js-test)
- [9: What does given do in a Pact JS test?](#9-what-does-given-do-in-a-pact-js-test)
- [10: What is a provider state?](#10-what-is-a-provider-state)
- [11: How do you install Pact JS?](#11-how-do-you-install-pact-js)
- [12: What are matchers in Pact?](#12-what-are-matchers-in-pact)
- [13: What does Matchers.like do?](#13-what-does-matcherslike-do)
- [14: What does Matchers.eachLike do?](#14-what-does-matcherseachlike-do)
- [15: What does Matchers.regex do?](#15-what-does-matchersregex-do)
- [16: What does Matchers.integer do?](#16-what-does-matchersinteger-do)
- [17: How is a Pact test different from a unit test?](#17-how-is-a-pact-test-different-from-a-unit-test)
- [18: What is the Pact Broker?](#18-what-is-the-pact-broker)
- [19: What is a pacticipant?](#19-what-is-a-pacticipant)
- [20: What is a version in the Pact Broker?](#20-what-is-a-version-in-the-pact-broker)
- [21: What is a verification result?](#21-what-is-a-verification-result)
- [22: What is the Verifier class?](#22-what-is-the-verifier-class)
- [23: What does publishVerificationResult do?](#23-what-does-publishverificationresult-do)
- [24: What is can-i-deploy?](#24-what-is-can-i-deploy)
- [25: How is contract testing different from integration testing?](#25-how-is-contract-testing-different-from-integration-testing)
- [26: What does executeTest do?](#26-what-does-executetest-do)
- [27: What does the dir option do in the Pact constructor?](#27-what-does-the-dir-option-do-in-the-pact-constructor)
- [28: What are the Pact spec versions?](#28-what-are-the-pact-spec-versions)
- [29: How do you match query parameters in a request?](#29-how-do-you-match-query-parameters-in-a-request)
- [30: How do you match request headers?](#30-how-do-you-match-request-headers)
- [31: How do you run a local Pact Broker?](#31-how-do-you-run-a-local-pact-broker)
- [32: How do you publish a pact to the Pact Broker?](#32-how-do-you-publish-a-pact-to-the-pact-broker)
- [33: Why do consumer tests not call the real provider?](#33-why-do-consumer-tests-not-call-the-real-provider)
- [34: What is the difference between a consumer name and a provider name?](#34-what-is-the-difference-between-a-consumer-name-and-a-provider-name)
- [35: What does contract testing not check?](#35-what-does-contract-testing-not-check)
- [36: What format is a pact file in?](#36-what-format-is-a-pact-file-in)
- [37: How does a consumer test fail?](#37-how-does-a-consumer-test-fail)
- [38: What is a state handler?](#38-what-is-a-state-handler)
- [39: What is providerBaseUrl?](#39-what-is-providerbaseurl)
- [40: What is a pending pact?](#40-what-is-a-pending-pact)
- [41: What is a work in progress pact?](#41-what-is-a-work-in-progress-pact)
- [42: Why should contract tests be deterministic?](#42-why-should-contract-tests-be-deterministic)
- [43: What parts of an HTTP request does a Pact interaction describe?](#43-what-parts-of-an-http-request-does-a-pact-interaction-describe)
- [44: What is the difference between jsonBody and body in the response builder?](#44-what-is-the-difference-between-jsonbody-and-body-in-the-response-builder)
- [45: How is contract testing different from API mocking?](#45-how-is-contract-testing-different-from-api-mocking)
- [46: How do you tag a consumer version in the Pact Broker?](#46-how-do-you-tag-a-consumer-version-in-the-pact-broker)
- [47: What is the Pact specification?](#47-what-is-the-pact-specification)
- [48: Which main exports does @pact-foundation/pact provide?](#48-which-main-exports-does-pact-foundationpact-provide)
- [49: What does a consumer owe the provider after publishing a contract?](#49-what-does-a-consumer-owe-the-provider-after-publishing-a-contract)
- [50: What is a contract in Pact terms?](#50-what-is-a-contract-in-pact-terms)

### Moderate Questions (51-100)

- [51: How do you write a basic consumer test with Pact JS?](#51-how-do-you-write-a-basic-consumer-test-with-pact-js)
- [52: Why should the consumer use matchers for IDs in responses?](#52-why-should-the-consumer-use-matchers-for-ids-in-responses)
- [53: How do you match an array with a minimum size?](#53-how-do-you-match-an-array-with-a-minimum-size)
- [54: How do you match a timestamp in a Pact contract?](#54-how-do-you-match-a-timestamp-in-a-pact-contract)
- [55: How do you write a provider state that needs parameters?](#55-how-do-you-write-a-provider-state-that-needs-parameters)
- [56: How does fromProviderState work?](#56-how-does-fromproviderstate-work)
- [57: How do you configure the Verifier to use a Pact Broker?](#57-how-do-you-configure-the-verifier-to-use-a-pact-broker)
- [58: What are consumer version selectors?](#58-what-are-consumer-version-selectors)
- [59: What does the mainBranch selector do?](#59-what-does-the-mainbranch-selector-do)
- [60: What does the matchingBranch selector do?](#60-what-does-the-matchingbranch-selector-do)
- [61: What does the deployedOrReleased selector do?](#61-what-does-the-deployedorreleased-selector-do)
- [62: How do you record a deployment in the Pact Broker?](#62-how-do-you-record-a-deployment-in-the-pact-broker)
- [63: How do you run can-i-deploy in a CI pipeline?](#63-how-do-you-run-can-i-deploy-in-a-ci-pipeline)
- [64: What is the difference between can-i-deploy and verify?](#64-what-is-the-difference-between-can-i-deploy-and-verify)
- [65: Why does can-i-deploy sometimes return unknown?](#65-why-does-can-i-deploy-sometimes-return-unknown)
- [66: How do webhooks help with contract testing?](#66-how-do-webhooks-help-with-contract-testing)
- [67: How do you handle authentication headers in consumer tests?](#67-how-do-you-handle-authentication-headers-in-consumer-tests)
- [68: How do you match a query string where the order of parameters may change?](#68-how-do-you-match-a-query-string-where-the-order-of-parameters-may-change)
- [69: How do you test an error response such as 404?](#69-how-do-you-test-an-error-response-such-as-404)
- [70: How do you test optional fields in a response?](#70-how-do-you-test-optional-fields-in-a-response)
- [71: How do you use Pact with Jest?](#71-how-do-you-use-pact-with-jest)
- [72: How does the logLevel option help?](#72-how-does-the-loglevel-option-help)
- [73: How do you run consumer tests and publish pacts in CI?](#73-how-do-you-run-consumer-tests-and-publish-pacts-in-ci)
- [74: What do providerVersion and providerVersionBranch do?](#74-what-do-providerversion-and-providerversionbranch-do)
- [75: What does verifyProvider return?](#75-what-does-verifyprovider-return)
- [76: How do you make a breaking change safely with contracts?](#76-how-do-you-make-a-breaking-change-safely-with-contracts)
- [77: How should provider states be named?](#77-how-should-provider-states-be-named)
- [78: What is a pending pact used for?](#78-what-is-a-pending-pact-used-for)
- [79: How do you avoid overspecifying a contract?](#79-how-do-you-avoid-overspecifying-a-contract)
- [80: How do you match nested objects with matchers?](#80-how-do-you-match-nested-objects-with-matchers)
- [81: What is the difference between like and equal?](#81-what-is-the-difference-between-like-and-equal)
- [82: How do you test pagination in a contract?](#82-how-do-you-test-pagination-in-a-contract)
- [83: How do you handle date values that must be in the future?](#83-how-do-you-handle-date-values-that-must-be-in-the-future)
- [84: How do you use Pact with an Express provider?](#84-how-do-you-use-pact-with-an-express-provider)
- [85: How does requestFilter work?](#85-how-does-requestfilter-work)
- [86: How do you set up a provider state for an empty list?](#86-how-do-you-set-up-a-provider-state-for-an-empty-list)
- [87: How do you select only the production pacts for can-i-deploy?](#87-how-do-you-select-only-the-production-pacts-for-can-i-deploy)
- [88: How do you use the Pact Broker with a branch-based workflow?](#88-how-do-you-use-the-pact-broker-with-a-branch-based-workflow)
- [89: How do you deal with a path that has a dynamic ID?](#89-how-do-you-deal-with-a-path-that-has-a-dynamic-id)
- [90: How do you debug a failing verification?](#90-how-do-you-debug-a-failing-verification)
- [91: How do you organize consumer test files?](#91-how-do-you-organize-consumer-test-files)
- [92: How do you test a GraphQL query with Pact?](#92-how-do-you-test-a-graphql-query-with-pact)
- [93: How do you use Pact in a TypeScript project?](#93-how-do-you-use-pact-in-a-typescript-project)
- [94: How do you run provider verification in GitHub Actions?](#94-how-do-you-run-provider-verification-in-github-actions)
- [95: What happens when a consumer publishes a new pact to the broker?](#95-what-happens-when-a-consumer-publishes-a-new-pact-to-the-broker)
- [96: How do you handle several consumers for one provider?](#96-how-do-you-handle-several-consumers-for-one-provider)
- [97: How do you name pacticipants in the broker?](#97-how-do-you-name-pacticipants-in-the-broker)
- [98: How do you reduce flaky verifications?](#98-how-do-you-reduce-flaky-verifications)
- [99: What is the Pact Broker matrix?](#99-what-is-the-pact-broker-matrix)
- [100: How do you move from V3 to V4 pacts?](#100-how-do-you-move-from-v3-to-v4-pacts)

### Advanced Questions (101-150)

- [101: How do matching rules differ between request and response?](#101-how-do-matching-rules-differ-between-request-and-response)
- [102: What do the spec versions change internally?](#102-what-do-the-spec-versions-change-internally)
- [103: What are Pact plugins?](#103-what-are-pact-plugins)
- [104: How does Pact's mock server fit into the test process?](#104-how-does-pacts-mock-server-fit-into-the-test-process)
- [105: How does bi-directional contract testing differ from consumer-driven contract testing?](#105-how-does-bi-directional-contract-testing-differ-from-consumer-driven-contract-testing)
- [106: What are the trade-offs of consumer-driven contracts?](#106-what-are-the-trade-offs-of-consumer-driven-contracts)
- [107: How do you scale Pact across many microservices?](#107-how-do-you-scale-pact-across-many-microservices)
- [108: How should environments and deployments be modeled in the broker?](#108-how-should-environments-and-deployments-be-modeled-in-the-broker)
- [109: What security concerns apply to the Pact Broker?](#109-what-security-concerns-apply-to-the-pact-broker)
- [110: How should webhooks be designed for reliability?](#110-how-should-webhooks-be-designed-for-reliability)
- [111: How does the provider pipeline know which consumer versions to verify?](#111-how-does-the-provider-pipeline-know-which-consumer-versions-to-verify)
- [112: How do you handle provider data setup in a shared test database?](#112-how-do-you-handle-provider-data-setup-in-a-shared-test-database)
- [113: How do asynchronous message pacts differ from HTTP pacts?](#113-how-do-asynchronous-message-pacts-differ-from-http-pacts)
- [114: How do you write a message consumer test with Pact JS?](#114-how-do-you-write-a-message-consumer-test-with-pact-js)
- [115: How does a message provider get verified?](#115-how-does-a-message-provider-get-verified)
- [116: Why is metadata important in message pacts?](#116-why-is-metadata-important-in-message-pacts)
- [117: How do you handle versioning across consumer and provider branches?](#117-how-do-you-handle-versioning-across-consumer-and-provider-branches)
- [118: How do you clean up old branches and versions in the broker?](#118-how-do-you-clean-up-old-branches-and-versions-in-the-broker)
- [119: What role do pending and work in progress pacts play in the release flow?](#119-what-role-do-pending-and-work-in-progress-pacts-play-in-the-release-flow)
- [120: What race conditions can affect can-i-deploy?](#120-what-race-conditions-can-affect-can-i-deploy)
- [121: How do the selectors combine when a provider uses several of them?](#121-how-do-the-selectors-combine-when-a-provider-uses-several-of-them)
- [122: How do you test contracts across several branches of the same consumer?](#122-how-do-you-test-contracts-across-several-branches-of-the-same-consumer)
- [123: How do you test a GraphQL API where every request uses the same path?](#123-how-do-you-test-a-graphql-api-where-every-request-uses-the-same-path)
- [124: How should contract tests and OpenAPI schema tests be combined?](#124-how-should-contract-tests-and-openapi-schema-tests-be-combined)
- [125: How do contract tests differ from OpenAPI schema validation?](#125-how-do-contract-tests-differ-from-openapi-schema-validation)
- [126: How do you make a provider change backward compatible in a multi-consumer system?](#126-how-do-you-make-a-provider-change-backward-compatible-in-a-multi-consumer-system)
- [127: What is the tolerant reader pattern and how does it relate to contracts?](#127-what-is-the-tolerant-reader-pattern-and-how-does-it-relate-to-contracts)
- [128: How do Pact mocks compare with request stubs from libraries such as nock?](#128-how-do-pact-mocks-compare-with-request-stubs-from-libraries-such-as-nock)
- [129: How should provider states be designed to avoid coupling?](#129-how-should-provider-states-be-designed-to-avoid-coupling)
- [130: How do you monitor contract health over time?](#130-how-do-you-monitor-contract-health-over-time)
- [131: Can Pact be used with serverless providers such as AWS Lambda?](#131-can-pact-be-used-with-serverless-providers-such-as-aws-lambda)
- [132: How do you handle OAuth tokens in provider verification?](#132-how-do-you-handle-oauth-tokens-in-provider-verification)
- [133: Can Pact test gRPC services?](#133-can-pact-test-grpc-services)
- [134: How do you keep contract verification fast in CI?](#134-how-do-you-keep-contract-verification-fast-in-ci)
- [135: Who should own a contract?](#135-who-should-own-a-contract)
- [136: How do you cover error responses across the contract?](#136-how-do-you-cover-error-responses-across-the-contract)
- [137: How do you test a consumer that retries requests?](#137-how-do-you-test-a-consumer-that-retries-requests)
- [138: Can Pact help with webhook payloads from a provider to a consumer?](#138-can-pact-help-with-webhook-payloads-from-a-provider-to-a-consumer)
- [139: How do you test a multi-tenant API with Pact?](#139-how-do-you-test-a-multi-tenant-api-with-pact)
- [140: How do you move a team from end-to-end tests to contract tests?](#140-how-do-you-move-a-team-from-end-to-end-tests-to-contract-tests)
- [141: How do you find the cause of a deep JSON mismatch?](#141-how-do-you-find-the-cause-of-a-deep-json-mismatch)
- [142: How do you protect the Pact Broker from downtime?](#142-how-do-you-protect-the-pact-broker-from-downtime)
- [143: How do you build test data for provider states?](#143-how-do-you-build-test-data-for-provider-states)
- [144: Which metrics show that contract testing is working?](#144-which-metrics-show-that-contract-testing-is-working)
- [145: How do you prove that a new provider version is compatible with old consumers?](#145-how-do-you-prove-that-a-new-provider-version-is-compatible-with-old-consumers)
- [146: How do feature flags interact with contract tests?](#146-how-do-feature-flags-interact-with-contract-tests)
- [147: How would you detect that a provider changed a field from a string to a number?](#147-how-would-you-detect-that-a-provider-changed-a-field-from-a-string-to-a-number)
- [148: What do you do when the provider cannot run verification because its database is down?](#148-what-do-you-do-when-the-provider-cannot-run-verification-because-its-database-is-down)
- [149: How do you organize pacts in a monorepo with many services?](#149-how-do-you-organize-pacts-in-a-monorepo-with-many-services)
- [150: How would you introduce Pact to a team that has no contract tests yet?](#150-how-would-you-introduce-pact-to-a-team-that-has-no-contract-tests-yet)

---

# Easy Questions (1-50)

## 1: What is contract testing?

Contract testing checks that two services agree on the shape of the messages they send each other. Instead of starting every service and running a full end-to-end flow, each side tests against a written contract. The consumer says what it needs, and the provider checks that it still meets those needs. This catches breaking changes early and keeps the tests fast.

## 2: What is consumer-driven contract testing?

In consumer-driven contract testing, the consumer writes the contract. The consumer test records every request it makes and the response it expects. That recorded contract, called a pact, is then sent to the provider, which must prove it can satisfy each recorded interaction. The provider only has to support what its consumers actually use.

## 3: What problem does Pact solve that end-to-end tests do not?

End-to-end tests need every service running at the same time, which makes them slow, flaky and hard to set up. Pact lets each team test its own side in isolation. A consumer test runs against a local mock, and a provider test replays the recorded requests against the real provider code. Failures point to the exact interaction that broke.

## 4: What are the consumer and the provider in Pact?

The consumer is the service that makes a request, such as a web frontend or another API. The provider is the service that answers the request. A service can be a consumer for one API and a provider for another at the same time. Pact names each side with a string, for example `WebApp` and `UserService`.

## 5: What is a pact file?

A pact file is a JSON document that the consumer test writes to disk. It lists the consumer and provider names, the Pact spec version, and an array of interactions. Each interaction has a request and the expected response, and it may also have provider states and matching rules. The provider reads this file when it runs verification.

## 6: What is an interaction in a pact?

An interaction is one request and one expected response. It is the basic unit of a contract. A pact usually holds many interactions, one for each call the consumer makes. Each interaction has a description so that failures can be traced back to the test that created it.

## 7: What does the Pact mock server do?

When a consumer test runs, Pact starts a local HTTP server that acts as the provider. The consumer code sends its real request to this mock server, and the mock returns the response that was declared in the test. If the consumer sends a request that does not match any declared interaction, the test fails. This lets the consumer test run without the real provider.

## 8: What does uponReceiving do in a Pact JS test?

`uponReceiving` sets the description of the interaction. The description is what the provider uses to find the interaction when it verifies the pact, so it should be unique and clear. A good description says what the request is for, such as "a request for user 42". Two interactions in the same pact should not have the same description and state.

## 9: What does given do in a Pact JS test?

`given` sets a provider state. A provider state describes the data the provider must have before it handles the request, such as "a user with id 42 exists". The provider uses a state handler to create that data during verification. Without a state, the provider may return a different response from the one the consumer expects.

## 10: What is a provider state?

A provider state is a named condition on the provider side. It describes the data or system condition needed for an interaction to work. The consumer names the state in its test, and the provider implements a matching state handler that sets up the data. States let one contract cover many scenarios, such as a user that exists and a user that does not.

## 11: How do you install Pact JS?

You install the package as a development dependency:

```bash
npm install --save-dev @pact-foundation/pact
```

The package includes the consumer DSL, the matchers, and the verifier for the provider side. You also need Node.js and a test runner such as Jest, Mocha or Vitest.

## 12: What are matchers in Pact?

Matchers let a consumer say what kind of value it expects rather than one exact value. For example, a matcher can say "any string" or "an integer". This keeps the contract flexible, so the provider can return different data as long as the shape and types are right. Matchers are the main tool for avoiding brittle contracts.

## 13: What does Matchers.like do?

`Matchers.like(example)` matches any value with the same type as the example. The example value is also used as the expected value when the mock responds. If the consumer expects a string such as `"Ana"`, the provider can return any other string during verification. Use `like` when the type matters but the exact value does not.

```js
const { Matchers } = require("@pact-foundation/pact");
const { like } = Matchers;

const body = {
  id: like(42),
  name: like("Ana"),
};
```

## 14: What does Matchers.eachLike do?

`Matchers.eachLike(example, options)` matches an array in which every item has the same shape as the example. By default the array must have at least one item. You can set a minimum with `{ min: 3 }`. It is the right matcher for list responses where the consumer does not care about the number of items.

```js
const { eachLike, like } = require("@pact-foundation/pact").Matchers;

const body = eachLike({ id: like(1), title: like("Book") }, { min: 1 });
```

## 15: What does Matchers.regex do?

`Matchers.regex(pattern, example)` matches a string that fits a regular expression. The example string is used in the mock response, and the provider must return a value that matches the pattern. It is useful for IDs, codes and enums where only a small set of values is allowed.

```js
const { regex } = require("@pact-foundation/pact").Matchers;

const body = { status: regex("^(active|disabled)$", "active") };
```

## 16: What does Matchers.integer do?

`Matchers.integer(example)` matches any whole number. The example value is optional and defaults to a typical integer. It is a good choice for counts, IDs and page numbers when the consumer only needs an integer and not a particular value.

## 17: How is a Pact test different from a unit test?

A unit test checks one function or class in isolation, with its dependencies replaced by stubs. A Pact test checks the boundary between two services. The consumer part checks that the client code builds the right request and handles the response. The provider part checks that the real API returns what the contract says. Both kinds of test are needed.

## 18: What is the Pact Broker?

The Pact Broker is a server that stores pacts and their verification results. Consumers publish pacts to it, and providers download the pacts they must verify. It also answers the question "is it safe to deploy this version?" through the can-i-deploy command. Without a broker, teams have to share pact files by hand, which does not scale.

## 19: What is a pacticipant?

A pacticipant is any named application that takes part in contract testing. It can be a consumer, a provider, or both. The Pact Broker tracks each pacticipant by its name, and it keeps a list of versions for each one. Names must match exactly between the consumer tests, the provider verification, and the broker.

## 20: What is a version in the Pact Broker?

A version is a specific build of a pacticipant, usually identified by a Git commit SHA or a semantic version string. The consumer publishes a pact with its version, and the provider publishes verification results with its own version. The broker uses these versions to decide which pacts are compatible with which deployments.

## 21: What is a verification result?

A verification result is the outcome of running a provider against a pact. It says whether each interaction passed or failed for a given provider version. The provider publishes this result to the Pact Broker, so the broker knows the pact has been verified. Can-i-deploy uses these results to decide whether a version is safe to ship.

## 22: What is the Verifier class?

`Verifier` is the Pact JS class that runs provider verification. You give it the provider name, the base URL of the running provider, and either a pact file path or a Pact Broker URL. It then sends each recorded request to the provider and compares the real response with the contract. Calling `verifyProvider()` returns a promise that rejects when a check fails.

```js
const { Verifier } = require("@pact-foundation/pact");

await new Verifier({
  provider: "UserService",
  providerBaseUrl: "http://localhost:3001",
  pactUrls: ["./pacts/webapp-userservice.json"],
}).verifyProvider();
```

## 23: What does publishVerificationResult do?

`publishVerificationResult` tells the verifier whether to send the result back to the Pact Broker. When it is `true`, the broker records that this provider version passed or failed the pact. It is usually set to true in CI and false on a developer machine, so that local runs do not change shared data.

## 24: What is can-i-deploy?

`can-i-deploy` is a command in the Pact Broker CLI. It asks the broker whether a given version of an application is compatible with the versions currently in an environment, or with the versions it depends on. If the answer is no, the pipeline should stop. It is the main safety check that connects contract tests to deployment.

```bash
pact-broker can-i-deploy \
  --pacticipant WebApp \
  --version 1.4.0 \
  --to-environment production \
  --broker-base-url https://broker.example.com
```

## 25: How is contract testing different from integration testing?

Integration testing runs two or more real services together and checks the result of a full flow. Contract testing checks each side of one interface separately, using a shared written contract. Integration tests can find more kinds of bugs, but they are slower and harder to keep stable. Contract tests are narrower and run quickly in each team's own pipeline.

## 26: What does executeTest do?

`executeTest` runs the code under test against the Pact mock server. You pass it a function that receives the mock server object. Inside that function, you point your client at `mockServer.url` and call the method you want to test. Pact checks the requests the client sent and writes the pact file once the test passes.

```js
await provider
  .addInteraction()
  .given("a user with id 42 exists")
  .uponReceiving("a request for user 42")
  .withRequest("GET", "/users/42")
  .willRespondWith(200, (builder) => {
    builder.jsonBody({ id: Matchers.like(42), name: Matchers.like("Ana") });
  })
  .executeTest(async (mockServer) => {
    const client = new UserClient(mockServer.url);
    const user = await client.getUser(42);
    expect(user.name).toBe("Ana");
  });
```

## 27: What does the dir option do in the Pact constructor?

The `dir` option sets the folder where pact files are written. The default folder is `./pacts`. Keep the path consistent across test runs, because the provider and the publish step look for the files in that location. Some teams use a separate folder for each consumer when they run several test suites at once.

## 28: What are the Pact spec versions?

The Pact spec defines the JSON format of a pact file. V2 is the oldest format and is still supported. V3 added multiple provider states, and V4 added asynchronous messages, plugins and a richer set of matching rules. New code should use the V4 spec, which is set with `spec: SpecificationVersion.SPECIFICATION_VERSION_V4` in the Pact JS constructor.

## 29: How do you match query parameters in a request?

Use the `withRequest` builder function to set the query. The `builder.query` method accepts an object with the expected values. You can wrap a value in a matcher to allow a range of values. Query keys are compared by name, so a missing key counts as a failure.

```js
.withRequest('GET', '/users', (builder) => {
  builder.query({ page: '1', pageSize: '20' });
})
```

## 30: How do you match request headers?

Use `builder.headers` inside the `withRequest` function. Each key is a header name and each value is the expected string, or a matcher. Header names are case-insensitive in HTTP, so `Accept` and `accept` refer to the same header. Only list the headers the provider must receive, to keep the contract focused.

## 31: How do you run a local Pact Broker?

The Pact Foundation publishes a Docker image called `pactfoundation/pact-broker`. You can start it with Docker and point a browser at its port to view pacts. The broker uses a database to store data, so the Docker setup usually includes a Postgres container. Most teams run a hosted broker or PactFlow in production.

## 32: How do you publish a pact to the Pact Broker?

After the consumer tests pass, the pact files are published with the Pact Broker CLI. You give the folder of pact files, the consumer version, and the branch name. The broker then stores each pact and makes it available to providers.

```bash
pact-broker publish ./pacts \
  --consumer-app-version "$GIT_SHA" \
  --branch main \
  --broker-base-url https://broker.example.com \
  --broker-token "$PACT_BROKER_TOKEN"
```

## 33: Why do consumer tests not call the real provider?

Calling the real provider would make the consumer test depend on another team's service and its data. The test would fail whenever that service is down or its data changes. The mock lets the consumer test run in seconds with a known response. The real provider is checked later, during provider verification.

## 34: What is the difference between a consumer name and a provider name?

The consumer name identifies the side that sends the request, and the provider name identifies the side that answers it. Each pact has exactly one consumer and one provider. Names are plain strings chosen by the team, and they must match the names used in the provider verification. A mismatch is one of the most common reasons a verification finds no pact.

## 35: What does contract testing not check?

Contract testing does not check business logic, performance, or the full behavior of the provider. It only checks the parts of the interface that the consumer uses and records. A provider can pass every contract and still have bugs in code the consumer does not call. Keep unit tests and some end-to-end tests for those cases.

## 36: What format is a pact file in?

A pact file is plain JSON. It has a `consumer` and `provider` object, a `metadata` object with the spec version, and an `interactions` array. Each interaction holds a `request` and a `response`, and may hold `providerStates`. Because the format is plain JSON, you can read it in an editor when a test fails.

## 37: How does a consumer test fail?

A consumer test fails when the client code sends a request the mock does not expect. It also fails when the client does not handle the mocked response the way the test asserts. In both cases the mock writes nothing, so the pact file is not updated. Fix the client or the test, then run the test again.

## 38: What is a state handler?

A state handler is a function on the provider side that sets up the data for a provider state. The verifier calls it before it sends the matching request. For example, the handler for "a user with id 42 exists" inserts that user into the test database. Each state name in the pact must have a handler, or verification fails.

## 39: What is providerBaseUrl?

`providerBaseUrl` is the address of the running provider that the verifier sends requests to. It is usually a local server started in CI, such as `http://localhost:3001`. The verifier does not start the provider for you, so the provider must already be listening on this URL when verification runs.

## 40: What is a pending pact?

A pending pact is a pact that a consumer has just published for the first time, or one that has changed in a new version. The provider's verification does not fail the build for a pending pact, so a new consumer does not block the provider team. Once the provider verifies it, the pact becomes normal and counts in can-i-deploy checks.

## 41: What is a work in progress pact?

A work in progress pact is a pact from a consumer branch that the provider has not yet verified. It is shown in the Pact Broker so that the provider team can see what is being built. It does not block the provider's main pipeline. This lets teams change contracts on a feature branch without breaking the main branch.

## 42: Why should contract tests be deterministic?

A contract test should give the same result every time it runs with the same code. If it depends on the time of day, random data or a shared database, it may fail for no clear reason. Matchers help here because they avoid exact random values. Provider states should create the data each test needs rather than relying on what is already there.

## 43: What parts of an HTTP request does a Pact interaction describe?

An interaction describes the method, the path, the query string, the headers, and the body. It also describes the expected status code, response headers and response body. Pact compares these parts when the provider is verified. The consumer does not need to describe every header, only the ones the provider must receive.

## 44: What is the difference between jsonBody and body in the response builder?

`builder.jsonBody` sets a JSON response body and matchers inside it are processed. It also sets the content type to JSON. Use it for JSON APIs. `builder.body` sets a raw body and is used for text or binary responses. Choose the builder method that matches the content type of the real API.

## 45: How is contract testing different from API mocking?

A plain API mock, such as a stub with a mocking library, only returns the data the test author chose. It does not check that the real provider can produce that data. A Pact contract is recorded from the consumer's real requests and is later checked against the real provider. That check is what makes it a contract and not just a mock.

## 46: How do you tag a consumer version in the Pact Broker?

You can attach a tag to a consumer version with the Pact Broker CLI. Tags are names such as `prod`, `staging` or a branch name. Providers use tags in their verification configuration to decide which consumer versions to test against. Tags were the main way to select pacts before branches and environments were added.

```bash
pact-broker create-version-tag \
  --pacticipant WebApp \
  --version "$GIT_SHA" \
  --tag prod \
  --broker-base-url https://broker.example.com
```

## 47: What is the Pact specification?

The Pact specification is a written document that defines the pact file format, the matching rules, and how verification should work. Each Pact library follows the spec so that a consumer written in one language can be verified by a provider written in another. The spec has versions, such as V2, V3 and V4.

## 48: Which main exports does @pact-foundation/pact provide?

The package exports the consumer DSL, the `Matchers` helpers, the `Verifier` class for providers, and `MessageProviderPact` for message providers. It also exports `SpecificationVersion` for choosing the spec version. The consumer DSL is the part you use in tests, and the verifier is the part that runs in the provider's pipeline.

## 49: What does a consumer owe the provider after publishing a contract?

The consumer should keep its pacts small and honest. It should only record the fields it reads, use matchers where values may change, and remove interactions it no longer uses. A large contract that asks for many fields makes the provider harder to change. The provider team should be able to read the contract and know why each field is there.

## 50: What is a contract in Pact terms?

In Pact, a contract is the pact file generated by one consumer test suite for one provider. It captures the set of interactions the consumer depends on at a given version. The contract is versioned with the consumer's code. When the contract changes, the change is visible in the Pact Broker and can be reviewed like any other code change.

# Moderate Questions (51-100)

## 51: How do you write a basic consumer test with Pact JS?

You create a Pact object with the consumer and provider names, then add an interaction. The interaction sets the state, the description, the request and the expected response. Inside `executeTest` you call your real client, which talks to the mock server. The pact file is written when the test passes.

```js
const path = require("node:path");
const {
  Pact,
  Matchers,
  SpecificationVersion,
} = require("@pact-foundation/pact");

const provider = new Pact({
  consumer: "WebApp",
  provider: "UserService",
  dir: path.resolve(process.cwd(), "pacts"),
  spec: SpecificationVersion.SPECIFICATION_VERSION_V4,
});

describe("user client", () => {
  it("gets a user", async () => {
    await provider
      .addInteraction()
      .given("a user with id 42 exists")
      .uponReceiving("a request for user 42")
      .withRequest("GET", "/users/42", (builder) => {
        builder.headers({ Accept: "application/json" });
      })
      .willRespondWith(200, (builder) => {
        builder.headers({ "Content-Type": "application/json" });
        builder.jsonBody({
          id: Matchers.integer(42),
          name: Matchers.like("Ana"),
        });
      })
      .executeTest(async (mockServer) => {
        const client = new UserClient(mockServer.url);
        const user = await client.getUser(42);
        expect(user.id).toBe(42);
      });
  });
});
```

## 52: Why should the consumer use matchers for IDs in responses?

IDs in real systems change over time, and a contract should not fail just because a provider uses a different ID. Matchers such as `integer` or `like` say what kind of value the consumer needs. The example value is only used by the mock. The provider can then return any valid ID during verification.

## 53: How do you match an array with a minimum size?

Use `eachLike` with the `min` option. The example object defines the shape of each item. If the consumer needs at least two items to render a list, set `min` to 2. The provider must then return at least two items, which makes the contract stricter than a plain `eachLike`.

```js
const { eachLike, like } = Matchers;

builder.jsonBody({
  items: eachLike({ sku: like("A-100"), qty: Matchers.integer(1) }, { min: 2 }),
});
```

## 54: How do you match a timestamp in a Pact contract?

Use `Matchers.timestamp(format, example)` for values that are date and time strings. The format is a Java-style pattern such as `yyyy-MM-dd'T'HH:mm:ss.SSSXXX`. The example is the value the mock returns. The provider's real timestamp must match the format, but it can be any valid time.

```js
const { timestamp } = Matchers;

builder.jsonBody({
  createdAt: timestamp(
    "yyyy-MM-dd'T'HH:mm:ss.SSSXXX",
    "2026-01-15T10:00:00.000Z",
  ),
});
```

## 55: How do you write a provider state that needs parameters?

Pass the values as the second argument to `given`, as an object. The provider state handler receives those values and uses them to set up the data. This lets one state name cover many users, instead of one name per user. The parameters are sent to the provider in the pact file.

```js
.given('a user exists', { id: 42, name: 'Ana' })
```

On the provider side, the state handler reads `parameters.id` and `parameters.name`.

## 56: How does fromProviderState work?

`Matchers.fromProviderState(expression, example)` takes a value from the provider state at verification time. The consumer writes an expression such as `${userId}` and an example value for the mock. The provider replaces the value with the one that its state handler returns. This avoids hard-coding IDs that only exist in one test database.

```js
const { fromProviderState } = Matchers;

.given('a user exists', { userId: '42' })
.withRequest('GET', '/users/42')
.willRespondWith(200, (builder) => {
  builder.jsonBody({ id: fromProviderState('${userId}', '42') });
})
```

## 57: How do you configure the Verifier to use a Pact Broker?

Set `pactBrokerUrl` and a token, then list the provider name and base URL. The verifier downloads the pacts that match the consumer version selectors. Keep the token in an environment variable, not in the source code. The provider version and branch are also set so that the broker knows which build passed.

```js
const { Verifier } = require("@pact-foundation/pact");

await new Verifier({
  provider: "UserService",
  providerBaseUrl: "http://localhost:3001",
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: process.env.GIT_SHA,
  providerVersionBranch: process.env.GIT_BRANCH,
  publishVerificationResult: process.env.CI === "true",
}).verifyProvider();
```

## 58: What are consumer version selectors?

Consumer version selectors tell the provider which consumer pacts to fetch from the Pact Broker. Common selectors are `mainBranch`, `matchingBranch`, `deployedOrReleased`, `branch`, `tag` and `latest`. They let a provider verify the consumer versions that matter for each situation, rather than every pact in the broker.

## 59: What does the mainBranch selector do?

The `mainBranch` selector fetches the latest pact from each consumer's main branch. It is the basic safety check for a provider. If the provider passes all main branch pacts, it is compatible with what consumers have merged. The Pact docs recommend using it in most provider pipelines.

```js
consumerVersionSelectors: [{ mainBranch: true }],
```

## 60: What does the matchingBranch selector do?

`matchingBranch` fetches the consumer pact from a branch with the same name as the provider's branch. If a consumer and a provider both work on a feature branch called `add-email`, the provider verifies the consumer's `add-email` pact. This lets teams develop a change on both sides at the same time without editing configuration for each branch.

## 61: What does the deployedOrReleased selector do?

`deployedOrReleased` fetches the consumer versions that are currently deployed or released to an environment. This is useful for checking the provider against what is running in production. Those versions must have been recorded with `record-deployment` or `record-release`, otherwise the selector finds nothing.

## 62: How do you record a deployment in the Pact Broker?

After a consumer version is deployed, the pipeline records it with `record-deployment`. You give the pacticipant name, the version and the environment. The broker then knows which consumer versions are live, which powers the `deployedOrReleased` selector and can-i-deploy checks for that environment.

```bash
pact-broker record-deployment \
  --pacticipant WebApp \
  --version "$GIT_SHA" \
  --environment production \
  --broker-base-url https://broker.example.com \
  --broker-token "$PACT_BROKER_TOKEN"
```

## 63: How do you run can-i-deploy in a CI pipeline?

Run it as a step after the tests and before the deploy step. It exits with a non-zero code when the answer is no, which fails the pipeline. Pass the pacticipant name and version, plus the target environment or tag. Only deploy when the command succeeds, so an incompatible change never reaches production.

```bash
pact-broker can-i-deploy \
  --pacticipant WebApp \
  --version "$GIT_SHA" \
  --to-environment production
```

## 64: What is the difference between can-i-deploy and verify?

Verification runs a provider against pacts and reports the results to the broker. Can-i-deploy reads the broker and answers whether a version can be deployed, based on those results. The provider must verify first, and then the pipeline checks the answer before deploying. One step produces the data, and the other step uses it.

## 65: Why does can-i-deploy sometimes return unknown?

The answer is unknown when the broker has no verification result for a pact the version depends on. This usually happens right after a consumer publishes a new pact, before the provider's pipeline has run. The fix is to wait and retry, or to make the provider's pipeline run as soon as a pact changes. Webhooks help with the second option.

## 66: How do webhooks help with contract testing?

A webhook is an HTTP call the Pact Broker makes when an event happens, such as a new pact being published. A webhook can start the provider's CI pipeline so that it verifies the new pact straight away. This keeps the feedback loop short and avoids manual steps. Webhooks are configured in the broker's settings or with the CLI.

## 67: How do you handle authentication headers in consumer tests?

Add the header in `builder.headers` with a value, or with a matcher if the token differs between runs. Do not record a real token in the pact file. Use a fake value in the consumer test and have the provider state set up a token that the provider accepts. Keep real secrets out of the broker.

```js
.withRequest('GET', '/users/42', (builder) => {
  builder.headers({ Authorization: Matchers.regex('^Bearer .+$', 'Bearer test-token') });
})
```

## 68: How do you match a query string where the order of parameters may change?

Pact compares query parameters by key, not by their position in the URL. So the order does not matter. Use `builder.query` with the keys the consumer needs. If a value can take many forms, wrap it in a matcher. Avoid putting values into the path when they belong in the query.

## 69: How do you test an error response such as 404?

Write a separate interaction with its own provider state, such as "no user with id 99 exists". Set the expected status code in `willRespondWith` and describe the error body. The consumer test then checks that the client turns the response into the right error. Error interactions are as important as success interactions because clients must handle them.

```js
.given('no user with id 99 exists')
.uponReceiving('a request for a missing user')
.withRequest('GET', '/users/99')
.willRespondWith(404, (builder) => {
  builder.jsonBody({ error: Matchers.like('not found') });
})
```

## 70: How do you test optional fields in a response?

Only put fields in the contract that the consumer reads. An optional field that the consumer ignores should not appear in the pact. If the consumer uses the field only sometimes, write a separate interaction for each case, with and without the field. This keeps the provider free to omit it when the consumer does not need it.

## 71: How do you use Pact with Jest?

Pact JS works with Jest as a normal test. Write `describe` and `it` blocks, create the Pact object at the top, and call `addInteraction` inside each test. Jest runs the mock server during each test, so the setup is the same as with any other runner. Increase the Jest timeout for long tests, since the mock needs time to start.

```js
jest.setTimeout(20000);
```

## 72: How does the logLevel option help?

`logLevel` controls how much the Pact library prints. Set it to `debug` or `trace` when a test fails and you need to see the requests and responses. The levels include trace, debug, info, warn, error and fatal. Keep the level at info or error in CI, so the output stays readable.

## 73: How do you run consumer tests and publish pacts in CI?

Run the consumer tests first. If they pass, publish the generated pact files with the Pact Broker CLI, using the Git SHA as the consumer version and the branch name. Only publish from a clean build, because a pact from a failed run may hold partial data. The publish step should use a broker token stored as a CI secret.

## 74: What do providerVersion and providerVersionBranch do?

`providerVersion` tells the broker which build of the provider the verification ran against. `providerVersionBranch` tells the broker which branch that build came from. Without them, the broker cannot tell provider versions apart, and can-i-deploy cannot make a correct decision. Use the Git SHA for the version and the branch name for the branch.

## 75: What does verifyProvider return?

`verifyProvider()` returns a promise. It resolves when every interaction passes and rejects when any interaction fails. The rejection includes the list of failures, such as a missing state handler or a response that does not match. In a test runner, a rejected promise fails the test, so the CI step stops.

## 76: How do you make a breaking change safely with contracts?

Use an expand and contract approach. First the provider adds the new field or endpoint and keeps the old one. Then consumers move to the new field and publish their pacts. Once every consumer no longer uses the old field, the provider removes it. Can-i-deploy checks each step, so the removal only happens when no consumer depends on the old behavior.

## 77: How should provider states be named?

Use a short sentence that describes the data in plain words, such as "a user with id 42 exists". Use the same wording on both sides. Avoid names that describe the code, such as "call the database". A good state name makes the failure easy to read and lets two teams agree on the same condition.

## 78: What is a pending pact used for?

A pending pact lets a new consumer test start without blocking the provider's pipeline. The first time a consumer publishes a pact, the provider has no verified history for it, so the failure does not stop the build. Once the provider verifies it, the pact is no longer pending. This makes adoption gradual for teams that are new to contracts.

## 79: How do you avoid overspecifying a contract?

Keep the contract to what the consumer actually reads. Use matchers instead of exact values for anything that can change. Do not add fields the consumer ignores, and do not use exact ordering or formatting that the consumer does not need. An overspecified contract breaks when the provider makes harmless changes, which slows down everyone.

## 80: How do you match nested objects with matchers?

Put matchers at the leaves of the object, and keep the structure plain. Each value that needs a matcher is wrapped where it appears. The mock returns the example values, and the provider must return values of the same type. Nested arrays can use `eachLike` at any level.

```js
builder.jsonBody({
  user: {
    id: Matchers.integer(42),
    address: { city: Matchers.like("Tbilisi") },
    roles: Matchers.eachLike(Matchers.like("admin"), { min: 1 }),
  },
});
```

## 81: What is the difference between like and equal?

`like` matches any value of the same type as the example. `equal` matches exactly one value, and it is the same as writing the value without a matcher. Use `equal` only when the value is fixed by the business rules, such as a currency code. Most values should use `like` or a more specific matcher.

## 82: How do you test pagination in a contract?

Write one interaction for the first page and one for a later page. Use query parameters such as `page` and `pageSize`, and set the response body with `eachLike` for the items and matchers for the page metadata. Keep the page size small in the mock so that the pact stays readable. The provider state can create enough items for the pages.

## 83: How do you handle date values that must be in the future?

A matcher checks the type and format, but it does not check ordering or ranges. If a date must be in the future, use a provider state that creates a future date, or test the rule in the provider's own unit tests. Contracts are best at checking shape and types. Business rules belong in tests that run on the provider side.

## 84: How do you use Pact with an Express provider?

Start the Express app on a known port in the verification test, then pass its URL to the verifier as `providerBaseUrl`. Write the state handlers so that they set up the data the app reads. Use the `requestFilter` option to add headers that the app requires, such as a token. This keeps the provider code unchanged.

## 85: How does requestFilter work?

`requestFilter` is a middleware function that the verifier runs on each request before it reaches the provider. It has the shape of Express middleware: `(req, res, next)`. You can use it to add an authorization header or a tenant ID. Always call `next()` at the end, or the request will stop.

```js
requestFilter: (req, res, next) => {
  req.headers.Authorization = `Bearer ${process.env.TEST_TOKEN}`;
  next();
},
```

## 86: How do you set up a provider state for an empty list?

Create a state such as "no users exist" and make the state handler clear the table. The consumer test then expects an empty array in the response. Use `eachLike` only when at least one item is required. For an empty list, the example can show an empty array, and the verifier checks the response shape.

## 87: How do you select only the production pacts for can-i-deploy?

Use the `--to-environment` option with the environment name. The broker then checks the versions that are deployed there. Keep the environment name the same as the one used in `record-deployment`, so the broker can match the two. Without a matching environment, the check fails with unknown results.

## 88: How do you use the Pact Broker with a branch-based workflow?

Publish each consumer pact with its branch name, and have each provider verify with `matchingBranch` and `mainBranch` selectors. A feature branch on the consumer then gets verified against the matching provider branch, and against main. Once the feature merges, the main branch pact covers the change. This keeps feature work safe without blocking main.

## 89: How do you deal with a path that has a dynamic ID?

Use a concrete ID in the request path, and make the provider state create the record with that ID. Pact matches path segments exactly, so a random ID in the consumer test will not match. If the consumer test needs a different ID, use another interaction with its own state. Keep path values stable in each interaction.

## 90: How do you debug a failing verification?

Read the failure list from the verifier first. It shows which interaction failed, whether the state was missing, and which field differed. Run the provider locally with the same pact file and turn on debug logging. Compare the expected body in the pact with the real response, and check the state handler output.

## 91: How do you organize consumer test files?

Keep one test file per client module or API area, and give each interaction its own test. Put shared matchers and factory functions in a helper file. Use one Pact object per provider in each file, so the pact file name matches the provider. This structure makes it easy to find the test that created a given interaction.

## 92: How do you test a GraphQL query with Pact?

A GraphQL call is usually an HTTP POST with the query and variables in the body. You can record it as a normal Pact interaction with `withRequest('POST', '/graphql')`. Match the query string exactly or with `like`, and match the variables and the response data with matchers. Most teams use the same pact for each operation name.

## 93: How do you use Pact in a TypeScript project?

Install the package and its types, which ship with the library. Type the response body in the consumer code and use matchers that return values of the right type. Pact does not check your TypeScript types, so keep the types and the contract in step. Run the TypeScript compiler in CI to catch mismatches early.

## 94: How do you run provider verification in GitHub Actions?

Start the provider in a job step, wait until its port is open, and then run the verification test. Set the broker URL, token and provider version as secrets or environment variables. Publish the verification result only on main and on the branches you need. Stop the provider in a final step so the next job starts clean.

## 95: What happens when a consumer publishes a new pact to the broker?

The broker stores the pact under the consumer version and branch. It may then call any webhook that listens for that event. The provider's pipeline can be triggered to verify the new pact, and the result is stored in the broker. Can-i-deploy will use that result the next time either side asks whether a version is safe.

## 96: How do you handle several consumers for one provider?

Each consumer publishes its own pact, and the provider verifies all of them. The broker keeps each consumer's pact separate, so a failure names the consumer that broke. Use `mainBranch` and `deployedOrReleased` selectors to avoid running pacts for consumers that have been retired. Keep consumer names clear so the failures are easy to read.

## 97: How do you name pacticipants in the broker?

Use the same names as the services in your system, such as `WebApp` and `UserService`. Keep names stable, because changing a name creates a new pacticipant with no history. Use names that describe the service, not the team or the repo. Consistent names make can-i-deploy output easy to read across all pipelines.

## 98: How do you reduce flaky verifications?

Make each state handler create and clean up its own data, and do not rely on the order of tests. Use fixed seeds or fixed IDs for data the consumer uses, and avoid real clocks in the provider. Check that the provider starts fully before verifying. Most flakiness comes from shared test data, not from Pact itself.

## 99: What is the Pact Broker matrix?

The matrix is a table in the broker that shows which consumer and provider versions were verified together, and the result of each check. It helps answer the question "which versions of these services work together". The CLI command `pact-broker can-i-deploy` uses the same data. Teams check the matrix when they need to find the version that broke.

## 100: How do you move from V3 to V4 pacts?

Change the constructor to use the V4 spec and check the Pact JS changelog for the packages you use. Existing V3 pacts still work with the verifier, so you can roll the change out one consumer at a time. Update the provider after the consumers publish V4 pacts. Test the migration on a branch before you change main.

# Advanced Questions (101-150)

## 101: How do matching rules differ between request and response?

In a Pact interaction, matching rules apply to the request as the consumer sends it and to the response as the provider returns it. For requests, the rules check what the provider must accept, such as a query value that can vary. For responses, the rules check what the consumer must be able to read. A matcher in the request does not change what the mock returns to the consumer.

## 102: What do the spec versions change internally?

V2 is a simple request and response format with one state per interaction. V3 allows several provider states per interaction and adds richer matchers such as `eachKeyMatches`. V4 adds asynchronous and synchronous message interactions, plugin-based content types, and a clearer model of the mock behavior. Each version is a change to the JSON format, so the consumer and the verifier must both understand the version in use.

## 103: What are Pact plugins?

Plugins extend Pact to content types and protocols that the core library does not understand. For example, a plugin can handle Protocol Buffers or a custom binary format. The consumer loads the plugin, which then describes how to build and match the payload. The verifier loads the same plugin on the provider side. Plugins are part of the V4 model.

## 104: How does Pact's mock server fit into the test process?

The mock is a local HTTP server that the Pact library starts for each test. It runs in the same process as the test, which is why the consumer test can read its URL and stop it at the end. It records every request that arrives. When the test ends, the mock checks that every expected request was made, then writes the pact file.

## 105: How does bi-directional contract testing differ from consumer-driven contract testing?

In bi-directional contract testing, the consumer publishes its pact and the provider publishes its OpenAPI or Swagger spec. PactFlow then compares the two statically, without running either service. If the consumer expects a field the provider spec does not have, the check fails. This removes the need for the provider to run verification, but it only covers what the spec describes.

## 106: What are the trade-offs of consumer-driven contracts?

The main benefit is that the provider only has to support what consumers use, which keeps changes safe. The cost is that every consumer must write and maintain tests, and the provider must run verification for each one. Consumers that never publish pacts give the provider no protection. Teams also need a process for agreeing on changes when two consumers want different things from the same field.

## 107: How do you scale Pact across many microservices?

Use a single Pact Broker for the whole organization. Each service publishes its pacts from its own pipeline, and the broker stores the results in one place. Use selectors and environments to limit the checks each pipeline runs. Running all pacts for all services on every change does not scale, so the selectors matter.

## 108: How should environments and deployments be modeled in the broker?

Create one environment for each place a version can run, such as staging and production. Record a deployment every time a consumer or provider version reaches an environment. Can-i-deploy then checks the target environment, not a branch. This makes the check reflect what is actually running in each place.

## 109: What security concerns apply to the Pact Broker?

The broker holds the contracts of every service, so it should require authentication for reads and writes. Use tokens with the smallest permissions a pipeline needs. Webhook targets should be trusted URLs, and the webhook payload should be checked when possible. Keep the broker on a private network if your services are private, since contracts reveal internal API shapes.

## 110: How should webhooks be designed for reliability?

A webhook receiver should respond quickly and start the real work in a queue. It should be safe to call twice, because the broker may retry a webhook after a timeout. The receiver should log the event ID and the pacticipant so that failed triggers can be found and replayed. Treat the webhook as a trigger, not as the source of truth, and read the current state from the broker.

## 111: How does the provider pipeline know which consumer versions to verify?

The provider sets consumer version selectors in its verifier configuration. The broker resolves those selectors to a list of pacts, and the verifier downloads each pact. Selectors can use branches, tags, the main branch or deployments. The same provider can use different selectors on different branches to get the right coverage for each one.

## 112: How do you handle provider data setup in a shared test database?

Use one provider state per interaction, and let each state handler create the rows it needs with unique IDs. Clean up after each interaction, or run each verification in its own transaction. A shared database with leftover data makes verification results depend on order. Isolated data makes failures reproducible.

## 113: How do asynchronous message pacts differ from HTTP pacts?

A message pact has no request and response. Instead, the consumer declares the message it expects to receive, and the provider declares the message it can produce. The message has content and metadata such as a queue or topic name. Verification checks that the provider's message function returns content that matches the consumer's declared shape.

## 114: How do you write a message consumer test with Pact JS?

Use `addAsynchronousInteraction`, then `given`, then `expectsToReceive` with a description and a builder. The builder sets the JSON content and metadata. The `executeTest` handler receives the message and runs your consumer code on it. The handler is wrapped in a helper that extracts the body.

```js
const {
  Pact,
  Matchers,
  v4SynchronousBodyHandler,
} = require("@pact-foundation/pact");
const { like, regex } = Matchers;

const messagePact = new Pact({
  consumer: "AnimalConsumer",
  provider: "AnimalProducer",
});

await messagePact
  .addAsynchronousInteraction()
  .given("a dog named drover exists")
  .expectsToReceive("a dog event", (builder) => {
    builder
      .withJSONContent({
        id: like(1),
        name: like("drover"),
        type: regex("^(bulldog|sheepdog)$", "bulldog"),
      })
      .withMetadata({ queue: "animals" });
  })
  .executeTest(v4SynchronousBodyHandler(handleDogEvent));
```

## 115: How does a message provider get verified?

The provider uses `MessageProviderPact` and passes a `messageProviders` object. Each key is the description of an interaction, and each value is a function that returns the message content. The function is wrapped with `providerWithMetadata` so that the metadata, such as the queue name, is checked as well. The call to `verify` then replays each message against the functions.

```js
const {
  MessageProviderPact,
  providerWithMetadata,
} = require("@pact-foundation/pact");

const verifier = new MessageProviderPact({
  provider: "AnimalProducer",
  providerVersion: process.env.GIT_SHA,
  messageProviders: {
    "a dog event": providerWithMetadata(() => buildDogEvent(), {
      queue: "animals",
    }),
  },
  pactUrls: ["./pacts/animalconsumer-animalproducer.json"],
});

await verifier.verify();
```

## 116: Why is metadata important in message pacts?

Metadata carries information about how the message is delivered, such as a queue name, a topic or a key. Without it, a consumer that listens on one queue could accept a message that the provider sends to another. Including metadata in the contract catches routing mistakes that content checks would miss. It is an easy place for silent bugs to hide.

## 117: How do you handle versioning across consumer and provider branches?

Each branch of each service produces its own version in the broker, labeled by the Git SHA and branch name. Providers verify consumer branches with `matchingBranch`, and the main branch with `mainBranch`. When a branch merges, the main pact covers the change and the feature branch can be cleaned up. This avoids mixing unfinished changes into the main checks.

## 118: How do you clean up old branches and versions in the broker?

The broker can delete old branches and versions through its API and CLI. Plan a retention policy, for example keep the last versions deployed to each environment and all main branch versions. Deleting a version that is still deployed breaks the deployment history for that environment, so the policy should check deployments first. Clean-up should run on a schedule, not during a release.

## 119: What role do pending and work in progress pacts play in the release flow?

They let consumers and providers change a contract without blocking each other. A pending pact is new and has no verification yet, and a work in progress pact is on a branch that has not been verified. Both are reported in the broker, so the team can see what is waiting. Once the provider verifies them, they become normal pacts that block deployments when they fail.

## 120: What race conditions can affect can-i-deploy?

Two pipelines can run at the same time, one publishing a new consumer version and another checking deployment safety. The check may run before the new pact is verified, which returns unknown. Retrying with the retry flags, or waiting for the provider's webhook-triggered run, avoids a false answer. Serialize deployments to one environment so that two releases do not overwrite each other's records.

## 121: How do the selectors combine when a provider uses several of them?

When several selectors are listed, the broker returns the union of the pacts they match, without duplicates. This lets a provider verify mainBranch pacts, matchingBranch pacts and deployed pacts in one run. The verifier then reports each pact separately. Adding selectors widens the set of checks, so each one adds time to the run.

## 122: How do you test contracts across several branches of the same consumer?

Publish each branch's pact with the branch name, and have the provider verify with `matchingBranch`. A feature branch of the consumer then runs against the matching branch of the provider, which keeps feature work in step on both sides. Use `mainBranch` on both sides for the shared baseline. Remove the branch pacts after merge, so the broker does not fill with stale data.

## 123: How do you test a GraphQL API where every request uses the same path?

All GraphQL operations often use `POST /graphql`, so the path cannot tell them apart. Use the operation name and the query text in the request body to identify each interaction. Give each interaction a clear description with the operation name. Use a matcher for the variables and the response data. Use one interaction per operation so the broker shows which operation broke.

```js
.uponReceiving('a query for user by id')
.withRequest('POST', '/graphql', (builder) => {
  builder.jsonBody({
    operationName: 'GetUser',
    query: Matchers.like('query GetUser($id: ID!) { user(id: $id) { id name } }'),
    variables: { id: Matchers.like('42') },
  });
})
```

## 124: How should contract tests and OpenAPI schema tests be combined?

Schema tests check that a provider's responses follow its published spec, and contract tests check that the provider meets the real needs of each consumer. Schema tests catch drift from the spec, and contract tests catch breakage for real consumers. Use both when the provider has public clients that are not under your control. The schema tells you what is allowed, and the contract tells you what is used.

## 125: How do contract tests differ from OpenAPI schema validation?

An OpenAPI schema describes everything the API could return, which is a wide range. A contract describes the subset that one consumer actually reads, recorded from real requests. Schema validation can say a response is valid, but it cannot say a consumer will still work after a change. Contracts answer the second question, and schemas answer the first.

## 126: How do you make a provider change backward compatible in a multi-consumer system?

Run the new provider code against the pacts of every consumer, not only the main branch. Use `mainBranch` and `deployedOrReleased` together, so the check covers the versions that are live. If one consumer fails, the change is not compatible for that consumer, and the team must add a transition step. This check is what makes a change safe to release.

## 127: What is the tolerant reader pattern and how does it relate to contracts?

A tolerant reader ignores fields it does not need and does not fail when extra fields appear. The consumer should read only the fields in its contract. This lets the provider add fields without breaking consumers. Contracts should list only the fields the consumer reads, so that the tolerant reader design is matched by a narrow contract.

## 128: How do Pact mocks compare with request stubs from libraries such as nock?

Stubs return whatever the test author writes, with no link to the real provider. A Pact mock returns the same response that the contract records, and the contract is checked against the real provider later. Stubs are faster and simpler for unit tests, so use them inside a unit test. Use Pact for the boundary between two services, where the agreement matters.

## 129: How should provider states be designed to avoid coupling?

Each state should describe one business condition, not a database row or a code path. The state handler is the only place that knows how to create the data. Avoid states that depend on other states having run first, because they make the verification order matter. A clean set of states lets the provider team change its storage without rewriting the contracts.

## 130: How do you monitor contract health over time?

Track how often can-i-deploy blocks a release, how long verification takes, and how many pacts are pending or unknown. A rising count of blocks may mean the teams need to talk about a shared field. The broker's matrix and API can export this data. Use the numbers to decide where to invest, not as a score for individual teams.

## 131: Can Pact be used with serverless providers such as AWS Lambda?

Yes, if the handler can be called over HTTP or invoked directly by a test harness. Run the handler in a local emulator or with a small HTTP wrapper, and point `providerBaseUrl` at it. The state handlers can write to a local database or a mock of the service. The main challenge is making the test environment match the real function's permissions and configuration closely enough.

## 132: How do you handle OAuth tokens in provider verification?

Do not put real tokens in pacts. Use a `requestFilter` in the verifier to attach a token that the test environment accepts. The token can come from a test identity provider or a fixed test key that the provider trusts only in CI. Make sure the test key cannot be used in production, and rotate it on a schedule.

## 133: Can Pact test gRPC services?

Pact core supports HTTP well. For gRPC and Protocol Buffers, Pact uses a plugin that describes the message format. The plugin must be installed in the consumer and provider pipelines, and its version must match. Check the plugin documentation for the version of Pact JS you use before you rely on it.

## 134: How do you keep contract verification fast in CI?

Run verification in parallel with other provider tests, and cache the dependencies. Use selectors that match only the consumers that matter for the current branch. Keep state handlers quick by using a small seeded database. Avoid starting the full provider stack when the verifier only needs the HTTP layer.

## 135: Who should own a contract?

The consumer owns the pact it writes, and the provider owns the verification and the API it exposes. Changes to shared fields should be discussed by both teams before merge. Some teams use a review step in the pull request for contract changes. Clear ownership keeps contract changes from becoming a surprise for the provider.

## 136: How do you cover error responses across the contract?

List the status codes each consumer handles, such as 400, 401, 404 and 500, and write one interaction for each one. Use provider states that trigger the error, such as an invalid token or a missing record. Errors often change first, so they need coverage as much as success responses. A consumer that treats any non-200 response as a failure should have that behavior tested.

## 137: How do you test a consumer that retries requests?

Write an interaction for the request and one for the retry, if the retry is a separate request with its own response. The provider must handle the same request twice, so check that it is safe to repeat. Use an idempotency key header if the API supports it, and include it in the contract. The consumer test should confirm the retry stops after the expected number of attempts.

## 138: Can Pact help with webhook payloads from a provider to a consumer?

Yes, the direction can be reversed. The provider can act as the consumer of its own event contract, or the receiver can act as the consumer of the sender's events. Use a message pact or an HTTP pact for the payload, and let the sender verify it. This gives the team a contract for events, which is often missing from webhook integrations.

## 139: How do you test a multi-tenant API with Pact?

Include the tenant identifier in the header or path, and write interactions for each tenant type that matters. Use provider states that set up data for each tenant, and check that the response only includes that tenant's data. Do not record real tenant names in the contract. Use fake but realistic values so that the pact stays safe to share.

## 140: How do you move a team from end-to-end tests to contract tests?

Start with the boundaries that cause the most incidents, and write contracts for those first. Keep the end-to-end tests that cover critical user flows, and remove the ones that only check an API shape. Measure how many failures each approach catches before and after. The move is gradual, and the team should keep the old tests until the new ones prove useful.

## 141: How do you find the cause of a deep JSON mismatch?

Read the failure from the verifier, which names the path to the field. Compare the expected value in the pact with the real response, using a diff tool on both JSON documents. Check whether the field is missing, has a different type, or has a different value. A matcher may hide the problem if the type differs, so check the matcher type too.

## 142: How do you protect the Pact Broker from downtime?

Run the broker with a managed database and at least two instances behind a load balancer. Take regular backups of the database. Pipelines should fail with a clear message when the broker is unreachable, not silently pass. Plan a recovery process, because a broker outage blocks every deployment that uses can-i-deploy.

## 143: How do you build test data for provider states?

Use factory functions that create valid records with sensible defaults and allow overrides. The state handler then calls the factory with the parameters from the pact. This keeps state handlers short and makes the data easy to read. Factories also make it easier to add a new state without copying old code.

## 144: Which metrics show that contract testing is working?

Useful metrics include the number of pacts verified per provider version, the rate of can-i-deploy blocks, the time from consumer publish to provider verification, and the number of pending or unknown pacts. A healthy setup shows fast feedback and few blocks that come from real breaks. Watch for a rising number of pending pacts that never resolve.

## 145: How do you prove that a new provider version is compatible with old consumers?

Run the new provider code against the pacts from the consumers currently deployed. Use the `deployedOrReleased` selector so the verifier fetches exactly those versions. Record the result for the new provider version, then run can-i-deploy for the provider against the environment. A pass shows that the new version works with what is running now.

## 146: How do feature flags interact with contract tests?

A feature flag can change the response shape, so the contract must cover both states when both are live. Use a provider state for each flag value, and write interactions for both. When the flag is removed, remove the interaction for the old shape. Keep the flags' lifetime short, so the number of contract variants stays small.

## 147: How would you detect that a provider changed a field from a string to a number?

A consumer test with `like('42')` would reject a number at verification, because the matcher checks the type. The verifier then reports that the field type does not match. This is why the example value should have the correct type. If the matcher is `Matchers.integer` instead, a string would fail the same way.

## 148: What do you do when the provider cannot run verification because its database is down?

Mark the failure as an infrastructure problem and do not publish a passing result. Fix the database or use a local test database for the verifier. Do not turn off publishing for good, since the broker needs a result for the provider version to make can-i-deploy work. A short retry with a clear error is better than a silent skip.

## 149: How do you organize pacts in a monorepo with many services?

Give each service its own consumer and provider names, and publish each pact from the job that owns the service. Use path filters in CI so that only the changed services run their tests. The broker still tracks each pacticipant separately, so the monorepo does not blur the results. Shared client libraries should have their own pacts when they are used by several services.

## 150: How would you introduce Pact to a team that has no contract tests yet?

Pick one consumer and one provider that change often, and write a small set of interactions for the most used endpoint. Set up the broker, publish the first pact, and make verification a required CI step on the provider. Show the team the first can-i-deploy failure and what it caught. Then expand to more endpoints and services as the team sees the value.
